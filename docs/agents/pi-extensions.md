# Pi SDK & Extensions

## What is Pi?

Pi is **Anthropic's agentic AI framework** for Claude models. It consists of npm packages:

- `@mariozechner/pi-agent-core` (v0.57.1) — core agent execution
- `@mariozechner/pi-ai` (v0.57.1) — AI/model integration
- `@mariozechner/pi-coding-agent` (v0.57.1) — coding agent capabilities
- `@mariozechner/pi-tui` (v0.57.1) — terminal UI

OpenClaw **embeds Pi directly** into its agent runtime (hence "pi-embedded-runner"). Pi is not a separate process or persona — it's the execution engine inside every embedded agent.

## Pi ↔ Agent Relationship

- **Agent** (from config) = identity, workspace, model, tools, skills, sandbox, bindings
- **Pi runner** = the execution engine that implements agent behavior
- **Agent scope** resolves config properties → Pi runner executes them

```
Agent Config → resolveAgentConfig() → Pi Embedded Runner → Model API
```

Runtime types:
- `{ type: "embedded" }` — uses Pi embedded runner (default, most agents)
- `{ type: "acp" }` — external runtime via Agent Communication Protocol

## Extension System

Pi provides an **ExtensionAPI** event-driven system. Extensions hook into agent lifecycle events via `api.on(eventName, handler)`.

Extension context (`ctx`) includes: `sessionManager`, `model` (current LLM metadata), `modelRegistry` (API keys + capabilities).

### Compaction Safeguard Extension

**File**: [`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/compaction-safeguard.ts)

Hooks `session_before_compact` to customize how conversation history is summarized before compression.

**What it does**:
- Splits recent turns to preserve verbatim in summaries
- Enforces structured summary sections:
  - Decisions made
  - Open TODOs
  - Constraints/Rules
  - Pending user asks
  - Exact identifiers (file paths, URLs, IDs)
- Audits summary quality (optional retry loop via `qualityGuard`)
- Injects workspace critical rules from AGENTS.md
- Prunes old history if new content exceeds context budget (max 50% of window)

**Identifier preservation policies**:
- `"strict"` — enforce literal preservation of identifiers
- `"custom"` — operator-defined preservation rules
- `"off"` — relaxed (may lose identifiers)

### Context Pruning Extension

**File**: [`src/agents/pi-extensions/context-pruning/extension.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/context-pruning/extension.ts)

Hooks `context` event to prune old tool results during request-time context building. Lightweight per-request optimization (unlike compaction which rewrites disk history).

**Modes**: `"off"`, `"cache-ttl"` (prune when last API call + TTL elapsed).

**Configuration**: tool allowlist/denylist, soft trim (max chars per result), hard clear (replace with placeholder).

Reduces token usage for repeated tool calls without touching disk.

## Embedded Runner Architecture

**File**: [`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run.ts)

The main orchestration loop that:

1. Resolves workspace, agent config, model, auth profile
2. Runs plugin hooks (`before_model_resolve`, `before_agent_start`)
3. Manages model fallback chain (retry on failure)
4. Handles auth profile rotation and cooldown
5. Runs the actual API attempt via `runEmbeddedAttempt()`
6. Manages compaction on context overflow
7. Returns payloads, metadata, and usage stats

### Attempt Execution (`run/attempt.ts`)

Single API call + tool-use loop:

1. Create/initialize Pi Agent session
2. Resolve tools (SDK + OpenClaw + plugin tools)
3. Build system prompt with context injection
4. Manage session history and compaction
5. Subscribe to session events (`subscribeEmbeddedPiSession()`)
6. Stream model response, execute tool calls, insert results
7. Handle reasoning/thinking blocks
8. Collect messaging tool sends and cron triggers

### Streaming & Callbacks (`pi-embedded-subscribe.ts`)

Event subscription model:

| Event | When |
|-------|------|
| `onAssistantMessageStart()` | Assistant begins responding |
| `onPartialReply(text)` | Text stream chunks |
| `onToolResult(payload)` | Tool executed with result |
| `onBlockReply(payload)` | Tool result block ready |
| `onBlockReplyFlush()` | Flush before next tool |
| `onReasoningStream(text)` | Extended thinking chunks |
| `onReasoningEnd()` | Reasoning block closed |
| `onAgentEvent(evt)` | Internal lifecycle events |

State management: buffers text chunks, handles inline code span awareness, tracks thinking/final tag boundaries across chunk boundaries, deduplicates messaging tool sends.

## Key Types

### `RunEmbeddedPiAgentParams`
```typescript
{
  sessionId, sessionKey, agentId,
  messageChannel, messageProvider, accountId, peer,
  prompt, images, provider, model, thinkLevel,
  config, skillsSnapshot, clientTools,
  callbacks: { onPartialReply, onBlockReply, onToolResult, onReasoningStream },
  sandbox, execution, timeout
}
```

### `EmbeddedPiRunResult`
```typescript
{
  payloads: Array<{text?, mediaUrl?, replyToId?, isError?}>,
  meta: {durationMs, agentMeta, aborted, error, stopReason},
  didSendViaMessagingTool, messagingToolSentTexts,
  successfulCronAdds
}
```

### `EmbeddedPiAgentMeta`
```typescript
{
  sessionId, provider, model, compactionCount,
  usage: {input, output, cacheRead, cacheWrite, total},
  promptTokens
}
```

## Key Files

| File | Purpose |
|------|---------|
| [`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run.ts) | Main orchestrator (fallback, compaction) |
| [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run/attempt.ts) | Single API attempt + tool loop |
| [`src/agents/pi-embedded-runner/extensions.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/extensions.ts) | Extension factory builder |
| [`src/agents/pi-embedded-runner/compact.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/compact.ts) | Compaction trigger + extension invocation |
| [`src/agents/pi-embedded-runner/model.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/model.ts) | Model resolution |
| [`src/agents/pi-embedded-runner/system-prompt.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/system-prompt.ts) | System message construction |
| [`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/compaction-safeguard.ts) | History summarization quality |
| [`src/agents/pi-extensions/context-pruning/extension.ts`](../../openclaw-snapshots/20260405/src/agents/pi-extensions/context-pruning/extension.ts) | Per-request context optimization |
| [`src/agents/pi-embedded-subscribe.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-subscribe.ts) | Streaming event subscription |
| [`src/agents/pi-embedded-messaging.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-messaging.ts) | Messaging tool identification |
