# Tools

## Overview

Tools are the agent's interface to the outside world — file operations, shell commands, web access, messaging, browser automation, etc. ~25 built-in tools plus plugin tools, organized via a multi-level policy pipeline.

## Tool Definition & Registration

Tools use TypeBox schemas for parameter validation. Each tool has `name`, `description`, `parameters` schema, and `execute` function. Factory functions (e.g., `createBrowserTool()`, `createWebFetchTool()`) take configuration and return `AnyAgentTool`.

`createOpenClawTools()` in [`src/agents/openclaw-tools.ts`](../../openclaw-snapshots/20260605/src/agents/openclaw-tools.ts) assembles all built-in tools. Plugin tools loaded via `resolvePluginTools()` from [`src/plugins/tools.ts`](../../openclaw-snapshots/20260605/src/plugins/tools.ts), marked with `pluginId` and `optional` flag.

## Built-in Tool Catalog

| Category | Tools |
|----------|-------|
| **File Operations** | `read`, `write`, `edit`, `apply_patch` |
| **Runtime** | `exec` (shell), `process` (background management) |
| **Web** | `web_search` (provider-routed: Brave, DDG, Exa, Perplexity, Tavily, Searxng, Gemini, Grok, Kimi), `web_fetch` (provider-routed: curl, wget, native, Firecrawl) |
| **Memory** | `memory_search`, `memory_get` |
| **Sessions/Multi-Agent** | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `subagents` |
| **Messaging** | `message` (send to channels) |
| **UI/Browser** | `browser` (Playwright), `canvas` (A2UI) |
| **Media (analysis)** | `image` (vision analysis), `pdf` (PDF extraction + vision), `tts` (text-to-speech) |
| **Media (generation)** | `image_generate` (+ background variant), `video_generate` (+ background variant), `music_generate` (+ background variant) |
| **Automation** | `cron` (scheduling), `gateway` (control), `nodes` (device mgmt) |
| **Other** | `agents_list`, `session_status` |

Channel-specific action tools: `telegram-actions`, `discord-actions`, `slack-actions`, `whatsapp-actions`.

### Generation Tools

`image_generate`, `video_generate`, and `music_generate` are provider-routed tools backed by `src/image-generation/`, `src/video-generation/`, and `src/music-generation/` respectively. Provider extensions register their capability via the plugin SDK; the tool definition is generated dynamically based on which providers are configured. Each supports a background variant (`image_generate_background`) for async generation with task-based status tracking.

## Execution Pipeline

1. Model emits tool call → `execute(toolCallId, params, signal, onUpdate)` invoked
2. Parameters processed: camelCase + snake_case fallback, `required`/`trim`/`allowEmpty` validation
3. `before_tool_call` plugin hook runs (can block or modify)
4. Loop detection check (see below)
5. Tool executes with combined abort signal (session + model level)
6. Result sanitized: images resized (max 1200px, 5MB), large results truncated
7. Provider-specific schema cleaning (Gemini strips unsupported keywords, xAI removes constraints, OpenAI enforces `type: "object"`)
8. Result returned to model as `AgentToolResult` (text/image content blocks)

## Tool Policy Pipeline

Eight-level policy hierarchy applied in sequence by `applyToolPolicyPipeline()`:

1. **Profile Policy** — tool preset (`minimal`, `coding`, `messaging`, `full`)
2. **Provider Profile Policy** — by message provider (e.g., voice)
3. **Global Allow/Deny** — `tools.allow`, `tools.deny`
4. **Global Provider Policy** — `tools.byProvider.allow/deny`
5. **Agent Policy** — `agents[agentId].tools.allow/deny`
6. **Agent Provider Policy** — `agents[agentId].tools.byProvider.allow/deny`
7. **Group Policy** — group-level `tools.allow` from channel config
8. **Sandbox Policy** — `tools.sandbox.tools.allow/deny`

Glob patterns supported: `web_*`, `exec`, `*fetch*`. Tool groups expand via `expandToolGroups()`:

| Group | Tools |
|-------|-------|
| `group:fs` | read, write, edit, apply_patch |
| `group:runtime` | exec, process |
| `group:web` | web_search, web_fetch |
| `group:memory` | memory_search, memory_get |
| `group:sessions` | sessions_*, subagents |
| `group:ui` | browser, canvas |
| `group:messaging` | message |
| `group:automation` | cron, gateway |
| `group:nodes` | nodes |
| `group:agents` | agents_list |
| `group:media` | image, pdf, tts |
| `group:generate` | image_generate, video_generate, music_generate (and background variants) |
| `group:plugins` | all plugin tools |

## Owner-Only Tools

Default restricted: `cron`, `gateway`, `nodes`, `whatsapp_login`. `applyOwnerOnlyToolPolicy()` filters these if `senderIsOwner === false`.

## Sub-Agent Tool Restrictions

**Always denied for sub-agents**: `gateway`, `agents_list`, `whatsapp_login`, `session_status`, `cron`, `memory_search`, `memory_get`, `sessions_send`.

**Also denied for leaf sub-agents** (depth >= maxSpawnDepth): `subagents`, `sessions_list`, `sessions_history`, `sessions_spawn`.

## Exec Approval System

Shell commands go through an approval flow ([`src/infra/exec-approvals.ts`](../../openclaw-snapshots/20260605/src/infra/exec-approvals.ts)):

- **Security modes**: `deny` (blocked), `allowlist` (safe-bin check), `full` (allow all)
- **Ask modes**: `off` (no prompt), `on-miss` (ask if not in allowlist), `always`
- **Safe binaries**: stdin-only binaries allowed without approval (e.g., `tr`, `base64`)
- Approval requests sent via JSONL socket to approval daemon
- Shell variable injection detection in Python/Node scripts (preflight)

## Loop Detection

Detectors in [`pi-tools.before-tool-call.ts`](../../openclaw-snapshots/20260605/src/agents/pi-tools.before-tool-call.ts):

| Detector | What it catches |
|----------|----------------|
| `genericRepeat` | Identical tool call with same params |
| `knownPollNoProgress` | Polling loops without progress |
| `pingPong` | Alternating tool patterns |

**Thresholds**: warning at 10 calls, critical (blocks) at 20, global circuit breaker at 30. History size: 30 entries.

## Timeouts & Caching

- Per-tool timeout via `ExecToolDefaults.timeoutSec`
- Auto-background threshold: `backgroundMs`
- Progress notice after 10s default
- Web tools: response cache with configurable TTL, `withTimeout()` wrapper for fetch
- Cache key: normalized URL with hash salt

## Error Handling

- `ToolInputError` (400) — bad parameters
- `ToolAuthorizationError` (403) — policy blocked
- Hook/policy blocks raise standard errors with context
- Results > 8KB default truncated before returning to model
