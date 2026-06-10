# Auto-Reply System

Handles asynchronous message processing, queue management, broadcast groups, slash commands, and reply delivery. This is the layer between "message arrives" and "agent runs" — it decides *when*, *how*, and *whether* the agent should respond.

## Pipeline Overview

```
Inbound Message
  ↓
Finalize context (sanitize, normalize newlines, strip system tags)
  ↓
Media/link understanding (if attachments)
  ↓
Pre-agent hooks
  ↓
Session state (load/create sender session)
  ↓
Model override (if /reset-model)
  ↓
Resolve model + fallback chain
  ↓
Extract directives (/queue, /think, /reason, /send)
  ↓
Route decision: DIRECT REPLY vs. QUEUE
  ├── Direct: agent busy = false → run immediately
  └── Queue: agent busy = true → enqueue, drain later
  ↓
Run agent (with directives applied)
  ↓
Emit payloads (text, audio, media, reasoning blocks)
  ↓
Drain followup queue (if items pending)
  ↓
Deliver reply to channel
```

## Queue System (`reply/queue/`)

### Queue Modes

| Mode | Behavior |
|------|----------|
| `steer` | Inject queued message as steering input to running agent |
| `followup` | Run as separate agent turn after current completes |
| `collect` | Combine all queued messages into one prompt |
| `steer-backlog` | Steer + replay backlog on next turn |
| `interrupt` | Abort current run, start new with queued message |
| `queue` | Simple FIFO queue |

### Configuration

Via inline directive or config:
```
/queue steer debounce:500ms cap:10 drop:old
```

- **debounceMs**: wait before draining (coalesce rapid messages)
- **cap**: max items in queue
- **dropPolicy**: `old` (drop oldest), `new` (reject new), `summarize` (collapse old into summary)

### Deduplication

- **Message ID**: provider-assigned ID (TTL cache: 5 min, max 10K entries)
- **Prompt**: content hash fallback when no message ID
- **None**: skip dedup

### Drain Loop

```
beginQueueDrain() → lock queue, set draining=true
  while queue.items.length > 0:
    wait debounce interval
    if mode=collect:
      combine all prompts → run once
    else:
      drain next item → run agent
  finally:
    draining = false
    reschedule if new items arrived during drain
```

Cross-channel detection: if queued items span multiple groups/channels, process individually.

## Broadcast Groups

### Activation Modes

| Mode | Behavior |
|------|----------|
| `mention` (default) | Reply only when explicitly @mentioned or commanded |
| `always` | Reply to all messages in group |

Controlled per-channel/per-group via config or `/activation mention|always` command.

### Group Context Injection

On each turn in a group, system prompt gets:
```
You are in the Telegram group 'Engineering'. Participants: Alice, Bob, Claire.
Your replies are automatically sent to the group.
```

First turn in a group triggers an intro prompt to prevent DM-style greetings.

### Group Routing

- Track originating channel, destination, thread ID, account ID
- Route replies back to same group/thread
- Support native threading (Telegram topic IDs, Slack thread_ts, Matrix thread events)

## Slash Commands (~300+)

Registered in `commands-registry.ts` + `commands-registry.data.ts` (21 KB).

**Categories**: session control (`/reset`, `/new`, `/stop`), model (`/think`, `/reason`, `/model`, `/verbose`), policy (`/send allow|deny`, `/activation`, `/elevated`), info (`/status`, `/context`, `/whoami`, `/usage`), agent control (`/subagents`, `/queue`, `/compact`, `/bash`), routing (`/dock-telegram`, `/dock-discord`, `/dock-slack`), plugin commands.

**Authorization**: per-command auth level (owner, DM, group), feature gates (config flags, debug mode, bash enabled).

## Model Fallback

When primary model fails, auto-switches to fallback chain:

- Track attempts with provider/model/code/error
- Generate user notice: `"↪️ Model Fallback: claude-3-5-sonnet (selected gpt-4; unavailable)"`
- Clear notice when fallback resolved
- Failure reasons: rate_limit, unauthorized, unavailable, timeout, cost_limit

## DM / Send Policy

Controls whether auto-reply is allowed:

- `messages.sendPolicy.allow` (bool) — global default
- Per-agent / per-channel overrides
- Per-session override via `/send allow|deny|inherit`
- Checked before delivering every reply

## Abort Handling

Detects "stop" in 20+ languages (78+ trigger phrases including "stop", "esc", "停止", "やめて"):

1. Stop subagents immediately
2. Persist abort cutoff timestamp (ignore older messages)
3. Clear session queues
4. Mark Pi run as aborted

## Concurrency Model

- **Single agent per session**: only one run at a time; subsequent messages queue
- **Multiple sessions in parallel**: different senders = different sessions = concurrent runs
- **Non-blocking drain**: enqueue returns immediately; drain runs async in background
- **Tool parallelism**: pending tool tasks tracked in `Set<Promise>`, awaited before finalize

## Reply Delivery & Streaming

- **Block streaming**: chunk large responses into smaller "blocks" for streaming UI
- **Block coalescer**: merge multiple payloads when possible
- **Reply threading**: resolve reply-to mode (native thread, direct reply, first message)
- **Audio tags**: format audio as voice messages vs file attachments per channel
- **Origin routing**: extract/apply originating channel metadata for cross-channel replies

## Message Sanitization (`inbound-text.ts`)

- Strip `[System Message]` → `(System Message)`
- Neutralize `System:` line prefixes (prompt injection prevention)
- Normalize newlines (CRLF/CR → LF)

## Key Files

| File | Purpose |
|------|---------|
| [`src/auto-reply/reply/get-reply.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/get-reply.ts) | Main pipeline entry point |
| [`src/auto-reply/reply/get-reply-run.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/get-reply-run.ts) | Execute reply with directives |
| [`src/auto-reply/reply/agent-runner.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/agent-runner.ts) | Agent execution orchestrator |
| [`src/auto-reply/reply/agent-runner-execution.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/agent-runner-execution.ts) | Fallback retry loop |
| [`src/auto-reply/reply/queue/types.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/queue/types.ts) | QueueMode, QueueSettings, FollowupRun |
| [`src/auto-reply/reply/queue/enqueue.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/queue/enqueue.ts) | Enqueue with dedup + drop policy |
| [`src/auto-reply/reply/queue/drain.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/queue/drain.ts) | Async queue drain loop |
| [`src/auto-reply/reply/groups.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/groups.ts) | Group context, activation, mention detection |
| [`src/auto-reply/reply/abort.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/abort.ts) | Abort trigger detection + execution |
| [`src/auto-reply/reply/reply-delivery.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/reply-delivery.ts) | Route reply to channel |
| [`src/auto-reply/reply/block-reply-pipeline.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/block-reply-pipeline.ts) | Streaming payload builder |
| [`src/auto-reply/commands-registry.ts`](../openclaw-snapshots/20260605/src/auto-reply/commands-registry.ts) | 300+ command definitions |
| [`src/auto-reply/commands-registry.data.ts`](../openclaw-snapshots/20260605/src/auto-reply/commands-registry.data.ts) | Command metadata |
| [`src/auto-reply/reply/session.ts`](../openclaw-snapshots/20260605/src/auto-reply/reply/session.ts) | Session state init/load |
| [`src/auto-reply/fallback-state.ts`](../openclaw-snapshots/20260605/src/auto-reply/fallback-state.ts) | Fallback attempt tracking |
| [`src/auto-reply/send-policy.ts`](../openclaw-snapshots/20260605/src/auto-reply/send-policy.ts) | Send policy parsing |
