# Agent Control Protocol (ACP)

Machine-to-machine agent communication protocol built on `@agentclientprotocol/sdk`. Enables IDE integration, external agent automation, and bidirectional streaming between ACP clients and OpenClaw agents.

## Architecture

Three layers:

```
ACP Client (IDE / external agent)
    ↕ ndjson over stdio (Web Streams API)
ACP Server (translator.ts)
    ↕ WebSocket RPC
OpenClaw Gateway
```

The ACP server bridges the ACP protocol to the gateway's native WebSocket RPC. Each ACP server instance authenticates to the gateway with a single token and accepts client connections on stdio.

## Protocol

**Transport**: bidirectional ndjson stream over stdio.

### Request / Response Types

| Operation | Purpose |
|-----------|---------|
| `Initialize` | Handshake — advertise capabilities (image support, session list, load/resume) |
| `NewSession` | Create fresh ACP session with UUID |
| `LoadSession` | Resume existing gateway session by key or label |
| `Prompt` | Send user text/attachments, await stop reason |
| `SetMode` | Change thinking level, reasoning mode |
| `SetConfig` | Adjust verbose level, usage detail, elevation |
| `Cancel` | Stop active run immediately (async notification) |
| `ListSessions` | Enumerate available gateway sessions |

### Server → Client Notifications

Streamed as `SessionNotification` with tags:

| Tag | Content |
|-----|---------|
| `agent_message_chunk` | Streaming text |
| `agent_thought_chunk` | Streaming reasoning |
| `tool_call` | Tool invocation + result |
| `available_commands_update` | Slash command list |
| `current_mode_update` | Mode change |
| `config_option_update` | Config change |

### Session Config Options

Exposed to ACP clients for runtime control:

- `thought_level`: off / minimal / low / medium / high / xhigh / adaptive
- `verbose_level`: off / on / full
- `reasoning_level`: off / on / stream
- `response_usage`: off / tokens / full
- `elevated_level`: off / on / ask / full

## ACP Sessions vs Regular Sessions

| Aspect | ACP Session | Regular Session |
|--------|-------------|-----------------|
| Lifetime | 24h idle TTL, LRU eviction at 5000 | Persistent until deleted |
| Storage | In-memory (UUID → gateway session key) | Disk (JSONL per agent) |
| Ownership | ACP client process | User / channel |
| Modes | `persistent` (long-lived) or `oneshot` (single turn) | Interactive |

The ACP session store maps ACP session UUIDs to gateway session keys. Gateway sessions hold the actual history, model state, and token usage.

## Bindings (Channel → ACP Routing)

Bindings map channel conversations to ACP agent sessions:

```yaml
acp:
  bindings:
    - match:
        channel: discord | telegram
        accountId: "account-1" | "*"    # wildcard = default account
        peer:
          id: "conversation-id"
      agentId: "mybot"
      acp:
        agent: "harness-agent"          # ACP runtime backend agent
        mode: "persistent" | "oneshot"
        cwd: "/path"
        backend: "acpx"
        label: "my-session"
```

**Resolution priority**: exact accountId + conversationId → wildcard accountId → no match (use default route).

**Session key format**: `agent:{agentId}:acp:binding:{channel}:{accountId}:{hash}` where hash = `sha256(channel:accountId:conversationId)[0:16]`.

## ACP Runtime

Pluggable backend that executes ACP sessions. Registered globally via `registerAcpRuntimeBackend()`.

```typescript
interface AcpRuntime {
  ensureSession(input): Promise<AcpRuntimeHandle>
  runTurn(input): AsyncIterable<AcpRuntimeEvent>
  cancel(input): Promise<void>
  close(input): Promise<void>
  // Optional: getCapabilities, getStatus, setMode, setConfigOption
}
```

Runtime events streamed during a turn: `text_delta`, `status`, `tool_call`, `done`, `error`.

## Slash Commands

Available in ACP sessions: `/help`, `/commands`, `/status`, `/context`, `/whoami`, `/id`, `/subagents`, `/config`, `/debug`, `/usage`, `/stop`, `/restart`, `/dock-telegram`, `/dock-discord`, `/dock-slack`, `/activation`, `/send`, `/reset`, `/new`, `/think`, `/verbose`, `/reasoning`, `/elevated`, `/model`, `/queue`, `/bash`, `/compact`.

## Security

**Authentication**: gateway token or password. ACP server warns against CLI `--token` (visible in `ps`); recommends `--token-file` or env var.

**Tool permissions**: ACP client receives `RequestPermissionRequest` per tool call:
- **Auto-approved**: `read`, `search`, `web_search`, `memory_search`
- **Always prompt**: `exec`, `spawn`, `shell`, `sessions_spawn`, `sessions_send`, `gateway`, `fs_write`, `fs_delete`, `fs_move`, `apply_patch`
- `read` tool scoped to session CWD (prevents path escape)

**Policy gates**:
- `acp.enabled` — disable entire ACP subsystem
- `acp.dispatch.enabled` — disable channel → ACP dispatch
- `acp.allowedAgents` — restrict which agents can run via ACP

**Rate limiting**: 120 session creates per 10 seconds. Max 2 MB per prompt (CWE-400 mitigation).

**Provenance tracking** (optional): `off`, `meta` (tracks origin session + channel), `meta+receipt` (appends human-readable receipt block to prompt with bridge name, hostname, CWD, ACP session ID).

## Key Files

| File | Purpose |
|------|---------|
| [`src/acp/server.ts`](../openclaw-snapshots/20260312/src/acp/server.ts) | ACP server — gateway WebSocket + stdio listener |
| [`src/acp/client.ts`](../openclaw-snapshots/20260312/src/acp/client.ts) | ACP client spawner with tool permission handling |
| [`src/acp/translator.ts`](../openclaw-snapshots/20260312/src/acp/translator.ts) | Protocol translation (ACP ↔ gateway RPC) |
| [`src/acp/session.ts`](../openclaw-snapshots/20260312/src/acp/session.ts) | In-memory ACP session store (UUID map, idle reaping) |
| [`src/acp/session-mapper.ts`](../openclaw-snapshots/20260312/src/acp/session-mapper.ts) | Session key/label resolution via gateway |
| [`src/acp/commands.ts`](../openclaw-snapshots/20260312/src/acp/commands.ts) | Slash command definitions |
| [`src/acp/policy.ts`](../openclaw-snapshots/20260312/src/acp/policy.ts) | ACP policy gates (enabled, allowedAgents) |
| [`src/acp/persistent-bindings.resolve.ts`](../openclaw-snapshots/20260312/src/acp/persistent-bindings.resolve.ts) | Binding matching (channel → session) |
| [`src/acp/persistent-bindings.route.ts`](../openclaw-snapshots/20260312/src/acp/persistent-bindings.route.ts) | Binding route application |
| [`src/acp/persistent-bindings.lifecycle.ts`](../openclaw-snapshots/20260312/src/acp/persistent-bindings.lifecycle.ts) | Binding session creation/reuse |
| [`src/acp/runtime/types.ts`](../openclaw-snapshots/20260312/src/acp/runtime/types.ts) | AcpRuntime interface |
| [`src/acp/runtime/registry.ts`](../openclaw-snapshots/20260312/src/acp/runtime/registry.ts) | Runtime backend registration |
| [`src/acp/control-plane/manager.core.ts`](../openclaw-snapshots/20260312/src/acp/control-plane/manager.core.ts) | Control-plane session + turn orchestration |
