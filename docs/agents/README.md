# Agents Subsystem

The largest subsystem. Manages AI agent instances, model routing, tool/skill execution, sandboxing, and session context. Built on the **Pi SDK** (`@mariozechner/pi-coding-agent`, `pi-ai`, `pi-agent-core`), which OpenClaw embeds directly into its runtime.

## Architecture Overview

```
User Message (via Channel)
    ↓
Route Resolution (src/routing/resolve-route.ts)
    → determines agentId, sessionKey, binding match
    ↓
Agent Command (src/commands/agent.ts)
    ↓
runEmbeddedPiAgent() [src/agents/pi-embedded-runner/run.ts]
    ├─ Plugin hooks (before_model_resolve, before_agent_start)
    ├─ Model resolution + auth profile loading
    ├─ Workspace setup
    └─ Model Fallback Loop:
        └─ runEmbeddedAttempt() [run/attempt.ts]
            ├─ Session creation/loading
            ├─ System prompt building (context + tools + skills)
            ├─ Tool resolution (SDK + OpenClaw + plugin tools)
            ├─ Pi Agent session.stream()
            └─ subscribeEmbeddedPiSession()
                ├─ Parse text / tool calls
                ├─ Tool execution + result insertion
                ├─ Streaming callbacks (partial reply, block reply, reasoning)
                └─ Compaction retry on context overflow
    ↓
EmbeddedPiRunResult (payloads, metadata, usage)
    ↓
Delivery (messaging tools → channel, or direct reply)
    ↓
Session Update (persist to sessions.json + JSONL transcript)
```

## Entry Points

- [`src/commands/agent.ts`](../../openclaw-snapshots/20260405/src/commands/agent.ts) — main agent command handler
- [`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run.ts) — core execution orchestrator
- [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260405/src/agents/pi-embedded-runner/run/attempt.ts) — single API attempt + tool loop
- [`src/agents/cli-runner.ts`](../../openclaw-snapshots/20260405/src/agents/cli-runner.ts) — external CLI agent runner (Claude CLI etc.)
- [`src/commands/agent-via-gateway.ts`](../../openclaw-snapshots/20260405/src/commands/agent-via-gateway.ts) — gateway-based invocation

## Agent Configuration & Schema

Agents are declared in YAML config (`~/.openclaw/config.yml`):

```yaml
agents:
  defaults:
    model: "anthropic/claude-opus-4-6"
    workspace: ~/my-workspace
    # ... shared defaults for all agents

  list:
    - id: "main"
      default: true
      name: "Primary Agent"
      model: "anthropic/claude-opus-4-6"
      workspace: ~/workspace
      skills: ["nano-pdf", "coding-agent"]
      sandbox:
        mode: "non-main"
      tools:
        allow: ["group:fs", "group:web", "exec"]

    - id: "coding"
      model: "anthropic/claude-sonnet-4-6"
      workspace: ~/code-workspace
      sandbox:
        mode: "all"
```

### Key Agent Fields

| Field | Purpose |
|-------|---------|
| `id` | Identifier (normalized lowercase) |
| `default` | Is this the default agent for routing? |
| `workspace` | Working directory |
| `model` | Primary + fallback models (`{primary, fallback: [...]}`) |
| `skills` | Allowlist of skills (undefined = all) |
| `tools` | Tool allow/deny lists |
| `sandbox` | Docker sandbox config |
| `identity` | Avatar, name, system instructions |
| `subagents` | Which agents can be spawned, sub-model config |
| `runtime` | `"embedded"` (Pi runner, default) or `"acp"` (external) |
| `heartbeat` | Periodic ping settings |
| `params` | Stream params (temperature, etc.) |

### Inheritance Chain

```
agents.defaults (global defaults)
  → agents.list[*] (agent-specific overrides)
    → CLI flags (--model, --workspace)
      → session-level settings (/think directive)
```

### Schema Validation

Zod-based validation in `src/config/zod-schema.agents.ts`. Custom `superRefine` rules enforce: ACP bindings require concrete peer IDs, ACP only supports Discord/Telegram, model format validation (`provider/model`). Plugin/extension configs merged at runtime via `applyPluginSchemas()`.

## Agent Binding & Routing

Config-driven routing rules bind agents to channels/groups/peers:

```yaml
bindings:
  - agentId: "coding"
    match:
      channel: "discord"
      peer: { kind: "group", id: "123456" }
      roles: ["developer"]
```

**Binding match order** (first wins):
1. Peer + role match
2. Guild/Team + role match
3. Guild/Team match
4. Account match
5. Channel match
6. Default agent

### DM Session Scoping

| Scope | Behavior |
|-------|----------|
| `main` | All DMs share one session |
| `per-peer` | Separate session per peer |
| `per-channel-peer` | Per channel + peer |
| `per-account-channel-peer` | Full isolation |

## Agent Lifecycle

### Phase 1: Initialization
- Validate agent ID and workspace
- Load agent config and skill snapshot
- Load session file from `~/.openclaw/agents/{agentId}/sessions/`

### Phase 2: Pre-Execution Hooks
- `before_model_resolve` — plugin can override provider/model
- `before_agent_start` — legacy model override
- `before_prompt_build` — modify session messages
- `before_agent_reply` — intercept/modify reply before delivery (new in 20260405)

### Phase 3: Streaming & Tool Execution
- Stream model response via Pi SDK session
- Handle reasoning/thinking blocks
- Execute tools, insert results back into session
- Deduplicate messaging tool sends
- Track cron.add calls

### Phase 4: Completion
- Collect final usage stats
- Update session file with new messages
- Deliver payloads to channel
- Emit transcript update events

### Error Handling & Failover

Failure classification: `auth`, `rate_limit`, `overloaded`, `timeout`, `billing`, `context_overflow`, `model_not_found`, `image_size`, `session_expired`, `unknown`.

**Retry strategy**:
1. Auth profile rotation (try next profile for same provider)
2. Provider fallback (try next provider in chain)
3. Compaction retry (summarize session, retry with reduced context)
4. Thinking level downgrade (reduce reasoning cost)

## Per-Agent Storage

```
~/.openclaw/agents/{agentId}/
    agent/
        models.json         # auto-generated model catalog
        auth.jsonl          # auth profile store
    sessions/
        sessions.json       # session index
        {sessionId}.jsonl   # conversation transcripts
```

## System Prompt Assembly

Components injected into the system prompt:

1. Machine/channel context (hostname, channel labels, timezone)
2. Owner/sender info (identity, role policies)
3. Workspace bootstrap (README, GUIDELINES, ARCHITECTURE files from `.claude/`)
4. Tool catalog (available tools with schemas)
5. Skills prompt (installed skill descriptions)
6. Model hints (provider capabilities, reasoning support)
7. Thinking level guidance
8. Heartbeat prompt (periodic run instructions)

## MCP Integration

Agents can consume external MCP servers as additional tool sources. Configuration loaded via `loadEmbeddedPiMcpConfig()` in `src/agents/embedded-pi-mcp.ts`. Stdio and HTTP transports supported (`mcp-stdio.ts`, `mcp-http.ts`). See [mcp.md](../mcp.md) for full details.

## Detailed Subsystem Notes

- [Tools](tools.md) — tool definitions, execution pipeline, policies, approval flow, loop detection
- [Model Routing](model-routing.md) — provider abstraction, model selection, fallback, streaming
- [Sessions & Context](sessions.md) — session lifecycle, context engine, memory, compaction
- [Skills](skills.md) — skill definitions, discovery, invocation
- [Sandbox](sandbox.md) — Docker-based execution isolation
- [Pi Extensions](pi-extensions.md) — Pi SDK integration, extension points, embedded runner
