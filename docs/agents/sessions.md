# Sessions, Short-Term & Long-Term Memory

This is the most critical subsystem for agent continuity. Sessions provide **short-term memory** (the current conversation context window), while the memory system provides **long-term memory** (searchable knowledge persisted across conversations).

## Typical Session Flow (End to End)

```
User sends message (via any channel)
  ↓
Gateway validates, parses attachments, resolves sessionKey
  ↓
Session Store lookup (from 45s cache or disk)
  ├─ Existing session → load SessionEntry
  └─ New session → create UUID, allocate JSONL transcript file
  ↓
acquireSessionWriteLock() → file-based PID lock on {sessionFile}.lock
  ↓
SessionManager.open(sessionFile)
  ├─ Parse JSONL header + all message lines
  ├─ Build in-memory DAG via parentId chain
  └─ Track leafId for next append
  ↓
prepareSessionManagerForRun()
  └─ Reset stale sessions (header-only, no assistant message yet)
  ↓
Append user message to transcript (JSONL)
  ↓
Context Assembly Pipeline (see below)
  ↓
Build system prompt (base + agent config + bootstrap files + skills)
  ↓
agent.start(messages) → stream to model API
  ↓
Model generates response (text + tool calls)
  ↓
For each tool call:
  ├─ Execute tool
  ├─ Append tool result to transcript (as user-role message)
  └─ Feed result back into context for next model turn
  ↓
Append final assistant message to transcript
  ↓
Release write lock
  ↓
Update SessionEntry (updatedAt, totalTokens, compactionCount)
  ↓
Save session store to disk + update cache
  ↓
Return formatted response to channel
```

## Session Store & Persistence

### Store Structure

All sessions for an agent stored in a single JSON dictionary at `~/.openclaw/agents/{agentId}/sessions/sessions.json`, keyed by normalized sessionKey (lowercased, trimmed).

Each `SessionEntry` contains:

| Field | Purpose |
|-------|---------|
| `sessionId` | UUID |
| `updatedAt` | Last activity timestamp |
| `sessionFile` | Path to JSONL transcript |
| `channel`, `lastChannel` | Creation and last-active channel (for cross-channel routing) |
| `lastTo`, `lastAccountId` | Last recipient + account (for response routing) |
| `lastThreadId` | Last thread/topic ID |
| `label` | User-friendly name |
| `model`, `modelProvider` | Selected LLM |
| `thinkingLevel` | Extended thinking config |
| `compactionCount` | Times compacted |
| `totalTokens` | Token usage estimate |

### 45-Second TTL Cache

The session store is read from disk frequently. To avoid I/O overhead:

- Cache keyed by store file path
- **Hit condition**: file mtime + size unchanged AND cache age < 45s
- **Write-through**: after saving, both object cache and serialized JSON cache updated
- Configurable via `OPENCLAW_SESSION_CACHE_TTL_MS`
- Race window: multiple processes can see stale data for up to 45s; write lock guards actual mutations

### Write Lock

File-based lock at `{sessionFile}.lock`:

- Exclusive create via `fs.open(..., "wx")` — atomic on all OSes
- Lock file contains `{pid, createdAt, starttime}` for stale detection
- **Stale threshold**: 30 minutes (detects dead PIDs via `/proc/pid/stat` starttime comparison)
- **Re-entrant**: same PID can acquire multiple times (refcount)
- **Watchdog**: 60s interval checks for hung locks, force-releases if held >5min
- Signal handlers (SIGINT/SIGTERM) release locks on exit

## JSONL Transcript Format

Each session is a `.jsonl` file with one JSON object per line:

**Header (line 1)**:
```json
{"type":"session","version":4,"id":"uuid","timestamp":"2026-03-12T...","cwd":"/path"}
```

**Message lines**:
```json
{"type":"message","id":"msg-uuid","parentId":"parent-uuid","message":{"role":"user","content":[...],"timestamp":1234567890}}
{"type":"message","id":"msg-uuid2","parentId":"msg-uuid","message":{"role":"assistant","content":[...],"stopReason":"stop"}}
```

**Compaction markers**:
```json
{"type":"compaction","id":"compact-uuid","timestamp":"...","reason":"overflow"}
```

**Critical invariant**: the `parentId` chain forms a DAG. Every message must link to its parent via `SessionManager.appendMessage()`. Breaking the chain severs compaction/history traversal. Tool results are stored as **user-role messages** with `parentId` pointing to the assistant's tool-call message.

### Session Key Derivation

Canonical format: `agent:{agentId}:{rest}`

| Scope | Key Format |
|-------|-----------|
| DM | `agent:{agentId}:{provider}:direct:{userId}` |
| Group | `agent:{agentId}:{provider}:group:{groupId}` |
| Channel | `agent:{agentId}:{provider}:channel:{channelId}` |
| Thread | `...:{base}:thread:{threadId}` |
| Topic | `...:{base}:topic:{topicId}` |
| Cron | `agent:{agentId}:cron:{jobId}:run:{uuid}` |
| Subagent | `agent:{agentId}:subagent:{childRunId}:...` |
| ACP | `agent:{agentId}:acp:...` |

Utilities: `parseAgentSessionKey()`, `deriveSessionChatType()`, `isCronSessionKey()`, `isSubagentSessionKey()`, `getSubagentDepth()`.

### Expiry & Cleanup

- **Cron sessions**: reaped by `session-reaper.ts`, default 24h retention, sweep throttled to every 5 minutes
- **Disk budget**: `enforceSessionDiskBudget()` removes oldest transcripts when space runs low
- **Manual**: sessions can be explicitly reset or forked

---

## Short-Term Memory: Context Window & Compaction

Short-term memory is the conversation history that fits within the model's context window. When it overflows, **compaction** summarizes older turns to make room.

### Context Assembly Pipeline

Before every model invocation, the raw transcript is transformed into the final messages array:

1. **Load messages** — `SessionManager.open()` reads JSONL, builds in-memory DAG, extracts ordered message array from parentId chain

2. **Repair** — `repairSessionFileIfNeeded()` validates JSONL structure, fixes truncation. `repairToolResultPairing()` fixes orphaned tool-use/tool-result pairs after history truncation

3. **History limiting** — `limitHistoryTurns()` keeps only the last N user turns + their responses
   - DM sessions: `channels[provider].dmHistoryLimit`
   - Channel sessions: `channels[provider].historyLimit`
   - Per-agent overrides possible

4. **Context engine assembly** — `contextEngine.assemble()` for pluggable processing (default: `LegacyContextEngine` delegates to Pi SDK; optional: QMD backend)

5. **Message sanitization**:
   - Strip directive tags
   - Truncate oversized single messages (>128KB)
   - Drop silent-token-only assistant messages
   - Provider-specific: Anthropic consecutive-role validation, Gemini empty-content removal, Google HTML sanitization

6. **Tool result truncation** — results >8KB truncated; oversized results (>50% of context) replaced with placeholders

7. **System prompt assembly** — base prompt + agent customizations + bootstrap file injections + skills prompt + tool definitions

8. **Token budget check** — model context window (explicit or default 128K), minus system prompt reservation, minus ~10% safety margin

### Compaction: When Context Overflows

**Trigger**: model returns a context overflow error (detected by `isLikelyContextOverflowError()` — matches patterns like `"context window"`, `"prompt is too long"`, `"request_too_large"`, plus Chinese equivalents). Also triggered manually via `/compact`.

**Overflow recovery loop** in `pi-embedded-runner/run.ts`:

```
Attempt 1: Run compaction → retry prompt
Attempt 2: Run compaction again → retry prompt
Attempt 3: Run compaction again → retry prompt
If still overflowing: try tool result truncation → retry
If still overflowing: give up, return error
```

Max `MAX_OVERFLOW_COMPACTION_ATTEMPTS = 3`. Each compaction has a 5-minute safety timeout.

### Compaction Flow (in `compact.ts`)

1. **Setup** — resolve compaction model (can differ from primary), validate auth, load skills/bootstrap context

2. **Session load** — acquire write lock, repair transcript, open SessionManager, create AgentSession, validate turn structure

3. **Pre-compaction hooks** — fire `session:compact:before` event, run `before_compaction` plugin hook

4. **Execute compaction** — `session.compact(customInstructions)` via Pi SDK:
   - Splits messages at a cut point (recent N turns preserved verbatim, older turns summarized)
   - LLM generates structured summary of older turns
   - Old messages replaced with single summary user message in transcript
   - Returns `{summary, firstKeptEntryId, tokensBefore, tokensAfter}`

5. **Post-compaction hooks** — fire `session:compact:after`, run `after_compaction` plugin hook

6. **Cleanup** — flush pending tool results, release lock

### Compaction Safeguard Extension

The compaction-safeguard extension ([`pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/compaction-safeguard.ts)) hooks `session_before_compact` to enforce summary quality.

**Recent turn preservation**:
- Config: `recentTurnsPreserve` (0–12, default 3)
- Splits by most recent N **user messages** — these appear verbatim in the summary under `## Recent turns preserved verbatim`
- All messages before the boundary get summarized

**Required summary sections** (hardcoded):
```
## Decisions
## Open TODOs
## Constraints/Rules
## Pending user asks
## Exact identifiers
```

Plus optional: `## Tool Failures`, `<read-files>`, `<modified-files>`, `<workspace-critical-rules>` (extracted from AGENTS.md "Session Startup" / "Red Lines" sections, max 2000 chars).

**Identifier preservation policies**:
- `"strict"` (default) — extract identifiers from last 10 messages (hex strings 8+ chars, URLs, file paths, port numbers, 6+ digit numbers; max 12 identifiers), verify each appears in summary
- `"custom"` — operator-defined preservation rules
- `"off"` — relaxed

**Quality guard** (optional retry loop):
- Enabled via `qualityGuardEnabled` config flag
- Runs `auditSummaryQuality()` after each summarization attempt
- Checks: all 5 sections present? identifiers preserved? latest user ask reflected?
- On failure: constructs feedback with missing items, retries (max `qualityGuardMaxRetries`, capped at 3)
- On final failure: keeps last successful summary

**Token budget for history**:
- `maxHistoryShare` (default 0.5 = 50% of context window)
- Adaptive chunk ratio: 40% of context normally, reduced to 15% minimum when average message is large
- Safety margin: 1.2× (20% buffer)
- Summarization overhead: 4096 tokens reserved for the summarization prompt itself
- If new content exceeds budget: prune oldest message chunks first, summarize pruned messages separately as `previousSummary`

---

## Long-Term Memory: Persistent Knowledge Across Sessions

Long-term memory persists information across conversations via a hybrid search system backed by SQLite. The agent uses `memory_search` and `memory_get` tools to retrieve it.

### What Gets Indexed

Two source categories, tracked separately:

| Source | Files | Tag |
|--------|-------|-----|
| **Memory files** | `MEMORY.md` + `memory/*.md` in agent workspace | `source="memory"` |
| **Session transcripts** | `~/.openclaw/agents/{agentId}/sessions/*.jsonl` | `source="sessions"` |

Extra paths can be added via config (any `.md` files or directories).

### File Structure

```
workspace/
  MEMORY.md              # Main evergreen knowledge base (no temporal decay)
  memory/
    2026-03-12.md        # Dated memories (subject to temporal decay)
    topics.md            # Topic index (evergreen)
    decisions.md         # Decision log (evergreen)
    ...
```

Dated files (matching `YYYY-MM-DD.md`) are detected and subject to temporal decay scoring. Other files are treated as evergreen.

### SQLite Schema

| Table | Purpose |
|-------|---------|
| `meta` | Key-value config (embedding model, provider, vector dimensions) |
| `files` | Tracked source files: path, source, hash, mtime, size |
| `chunks` | Core storage: id, path, source, start_line, end_line, hash, model, text, embedding (JSON), updated_at |
| `chunks_fts` (FTS5) | Full-text search index on chunk text, with unindexed metadata columns |
| `chunks_vec` (sqlite-vec) | Dense vector embeddings for cosine similarity search |
| `embedding_cache` | Cached embeddings keyed by (provider, model, provider_key, hash) — avoids re-embedding identical content |

### Chunking

Markdown files split via `chunkMarkdown()`:
- Token-based window: ~256-token max with ~64-token overlap
- Each chunk maps to exact source line numbers (1-indexed) for citation
- Session transcripts: extract "message" type records, normalize whitespace, maintain lineMap back to JSONL source lines

### Embedding Pipeline

**Supported providers**: OpenAI (`text-embedding-3-small` default), Gemini (`embedding-2`, configurable dimensions: 768/1536/3072), Voyage (`voyage-3`), Mistral (`mistral-embed`), Ollama (local), node-llama-cpp (local with HuggingFace fallback)

**Batching**:
- Max 8000 UTF-8 bytes per batch
- 4 files indexed in parallel
- Vendor-specific batch APIs: OpenAI Batch API (async, cheaper), Gemini batched requests
- Retry: up to 3 attempts with exponential backoff (500ms → 8s)

**Caching**:
- Embedding cache keyed by (provider, model, provider_key, content_hash)
- Avoids re-embedding identical text across sessions
- LRU eviction at configurable limit (default 10,000 entries)

**Query embedding**: inline (not batched), 60s timeout for remote providers, 5min for local. Falls back to FTS-only if embedding fails.

### MemoryIndexManager

Singleton per agent+workspace (cached in `INDEX_CACHE`). Manages indexing, watching, and searching.

**File watching**:
- Monitors `MEMORY.md` and `memory/` directory via chokidar
- Ignores `.git`, `node_modules`, `.venv`, `__pycache__`
- Sets dirty flag on change → re-indexes on next search (or after 5–30s debounce)

**Session listening**:
- Subscribes to session transcript events
- Tracks deltas (bytes added, messages appended) separately from full re-index
- 5s debounce before re-sync

**Background sync**:
- Periodic sync interval (configurable, default ~5–30min)
- Can be triggered proactively on session start or before search (via `config.memory.sync.onSessionStart` / `onSearch`)

### Search Pipeline (Hybrid BM25 + Vector)

When the agent calls `memory_search(query)`:

```
Query
  ↓
extractKeywords() — tokenize, remove multilingual stop words (EN/ES/PT/AR/KO/JA/ZH),
                    handle CJK n-grams, strip particles
  ↓
┌─────────────────────────────┐  ┌──────────────────────────────┐
│ Vector Search (parallel)    │  │ Keyword Search (parallel)    │
│                             │  │                              │
│ Embed query → cosine sim    │  │ FTS5 MATCH → BM25 ranking   │
│ via sqlite-vec or in-memory │  │ score = rank / (1 + rank)    │
│ Score range: [0, 1]         │  │ Score range: [0, 1]          │
└─────────────┬───────────────┘  └──────────────┬───────────────┘
              ↓                                  ↓
        mergeHybridResults()
          ├─ Deduplicate by chunk ID
          ├─ Weighted score: 0.7 × vectorScore + 0.3 × textScore
          ├─ Apply temporal decay (if enabled)
          ├─ Apply MMR re-ranking (if enabled)
          └─ Sort by final score descending
              ↓
        Return top K results (path, startLine, endLine, score, snippet)
```

If no embedding provider is available, falls back to FTS-only search with keyword expansion.

### Temporal Decay

Exponential decay for dated memory files:

- **halfLifeDays** (default 30): score multiplier = `exp(-ln(2)/halfLifeDays × ageDays)`
- 0 days old → multiplier 1.0
- 30 days old → multiplier 0.5
- 60 days old → multiplier 0.25
- **Evergreen files** (MEMORY.md, non-dated files) → no decay (multiplier always 1.0)
- Timestamp source: filename date (`YYYY-MM-DD.md`), falls back to file mtime

### MMR Deduplication (Maximal Marginal Relevance)

Prevents near-duplicate chunks from dominating results:

- Lambda parameter (default 0.7): balances relevance (70%) vs diversity (30%)
- Iteratively selects items maximizing `λ × relevance - (1-λ) × max_similarity_to_already_selected`
- Similarity computed via Jaccard distance on tokenized snippets (alphanumeric tokens, lowercased)

### Memory Tools

**`memory_search`** — Takes query string, optional maxResults (default 10), minScore (0–1). Returns array of `{path, startLine, endLine, score, snippet}`. Handles quota errors (429) with actionable messages.

**`memory_get`** — Reads specific file content with optional line range. Validates paths to allow only `MEMORY.md`, `memory/*.md`, and configured `extraPaths`. Protects against directory traversal.

Typical usage pattern: agent calls `memory_search` to find relevant chunks → calls `memory_get` to read full context from matched files.

---

## How Memory Fits Into the Session Flow

Putting it together — here's how short-term and long-term memory interact during a typical prompt:

```
User message arrives
  ↓
SHORT-TERM: Load transcript → history limit → sanitize → assemble context
  ↓
LONG-TERM: If agent decides to search memory (tool call):
  ├─ memory_search(query) → hybrid search → top K chunks
  ├─ memory_get(path, lines) → full content retrieval
  └─ Results returned as tool results → added to context
  ↓
Model generates response using both:
  ├─ Short-term: recent conversation history (in context window)
  └─ Long-term: retrieved memory chunks (via tool results in context)
  ↓
If context overflows:
  ├─ Compaction summarizes old turns (short-term memory compression)
  ├─ But long-term memory remains searchable (persisted in SQLite)
  └─ After compaction, key facts survive in structured summary sections
```

Key distinction:
- **Short-term** = context window contents. Volatile. Lost on compaction (but summarized).
- **Long-term** = SQLite index of memory files + session transcripts. Persistent. Survives across sessions.

The compaction safeguard extension bridges the gap: by enforcing structured summaries with identifier preservation, critical short-term context survives compaction in a compact form, reducing the need to re-retrieve from long-term memory.

---

## Cross-Session Context

### Thread/Topic Sessions

Parent session key + `:thread:{threadId}` suffix. Child created via `forkSessionFromParent()`:
- Copies parent transcript into new JSONL (branched)
- Max parent fork tokens: 100K
- Forking only happens once (`forkedFromParent` flag prevents re-fork)

### Subagent Sessions

Parent spawns child with nested session key. Child inherits parent context (optionally trimmed). Parent waits for child response as tool result. Depth tracked via `getSubagentDepth()`.

### Context Engine Hooks

- `prepareSubagentSpawn()` — prepare context before child launch
- `onSubagentEnded()` — clean up when child completes

---

## Key Files

| Component | File |
|-----------|------|
| Session store | [`src/config/sessions/store.ts`](../../openclaw-snapshots/20260405/src/config/sessions/store.ts) |
| Session store cache | [`src/config/sessions/store-cache.ts`](../../openclaw-snapshots/20260405/src/config/sessions/store-cache.ts) |
| Write lock | [`src/agents/session-write-lock.ts`](../../openclaw-snapshots/20260405/src/agents/session-write-lock.ts) |
| Transcript I/O | [`src/config/sessions/transcript.ts`](../../openclaw-snapshots/20260405/src/config/sessions/transcript.ts) |
| JSONL reading | [`src/gateway/session-utils.fs.ts`](../../openclaw-snapshots/20260405/src/gateway/session-utils.fs.ts) |
| SessionManager init | [`src/agents/pi-embedded-runner/session-manager-init.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/session-manager-init.ts) |
| History limiting | [`src/agents/pi-embedded-runner/history.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/history.ts) |
| Context assembly | [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run/attempt.ts) |
| Compaction orchestrator | [`src/agents/pi-embedded-runner/compact.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/compact.ts) |
| Compaction safeguard | [`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/compaction-safeguard.ts) |
| Compaction timeout | [`src/agents/pi-embedded-runner/compaction-safety-timeout.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/compaction-safety-timeout.ts) |
| Overflow detection | [`src/agents/pi-embedded-helpers/errors.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-helpers/errors.ts) |
| Context engine types | [`src/context-engine/types.ts`](../../openclaw-snapshots/20260405/src/context-engine/types.ts) |
| Context engine registry | [`src/context-engine/registry.ts`](../../openclaw-snapshots/20260405/src/context-engine/registry.ts) |
| Memory manager | [`src/memory/manager.ts`](../../openclaw-snapshots/20260405/src/memory/manager.ts) |
| Memory schema | [`src/memory/memory-schema.ts`](../../openclaw-snapshots/20260405/src/memory/memory-schema.ts) |
| Hybrid search | [`src/memory/hybrid.ts`](../../openclaw-snapshots/20260405/src/memory/hybrid.ts) |
| Query expansion | [`src/memory/query-expansion.ts`](../../openclaw-snapshots/20260405/src/memory/query-expansion.ts) |
| Temporal decay | [`src/memory/temporal-decay.ts`](../../openclaw-snapshots/20260405/src/memory/temporal-decay.ts) |
| MMR re-ranking | [`src/memory/mmr.ts`](../../openclaw-snapshots/20260405/src/memory/mmr.ts) |
| Embedding ops | [`src/memory/manager-embedding-ops.ts`](../../openclaw-snapshots/20260405/src/memory/manager-embedding-ops.ts) |
| Sync/watching | [`src/memory/manager-sync-ops.ts`](../../openclaw-snapshots/20260405/src/memory/manager-sync-ops.ts) |
| Memory tools | [`src/agents/tools/memory-tool.ts`](../../openclaw-snapshots/20260405/src/agents/tools/memory-tool.ts) |
| Session reaper | [`src/agents/session-reaper.ts`](../../openclaw-snapshots/20260405/src/agents/session-reaper.ts) |
