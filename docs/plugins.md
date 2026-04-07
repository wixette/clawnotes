# Plugin System

Plugin discovery, loading, lifecycle, and SDK. Implementation spans `src/plugins/`, `src/plugin-sdk/`, and `src/hooks/`.

## Plugin Discovery

Scans 4 origins in precedence order (highest wins on name collision):

| Origin | Location |
|--------|----------|
| `config` | Paths specified in config |
| `workspace` | `<workspace>/.openclaw/extensions/` |
| `global` | `~/.openclaw/extensions/` |
| `bundled` | Shipped with OpenClaw |

Discovery finds:
- Direct extension files (`.ts`, `.js`, `.mts`, `.mjs`, `.cjs`)
- Package directories with `package.json` containing `openclaw.extensions` entry points
- Default entries: `index.ts`, `index.js`, `index.mjs`

**Security checks**: validates path safety (no escaping plugin root), ownership validation on non-bundled plugins, no world-writable directories. 1-second discovery cache collapses bursty reloads.

## Plugin Manifest

Each plugin requires `openclaw.plugin.json`:

```json
{
  "id": "my-plugin",
  "configSchema": {},
  "kind": "memory",
  "channels": ["discord"],
  "providers": ["my-provider"],
  "skills": ["my-skill"],
  "name": "My Plugin",
  "description": "...",
  "version": "1.0.0",
  "uiHints": {
    "apiKey": { "label": "API Key", "sensitive": true }
  }
}
```

Package metadata in `package.json`:
```json
{
  "openclaw": {
    "extensions": ["./index.ts"],
    "channel": { ... },
    "install": { ... }
  }
}
```

## Plugin Loading

Uses **Jiti** (just-in-time TypeScript loader) for dynamic imports. Load sequence:

1. Discover candidates across all origins
2. Load manifests (cached in manifest registry)
3. Validate plugin config against manifest schema
4. Boundary-check source paths
5. Load module via Jiti (with path aliasing for `openclaw/plugin-sdk/*` imports)
6. Execute `register()` or `activate()` function
7. Record in plugin registry

**No hot-reload** — plugins loaded once at startup.

## Plugin Module Format

```typescript
// Function export
export default (api: OpenClawPluginApi) => {
  api.registerTool(myTool);
  api.on("before_tool_call", handler);
};

// Or object export
export default {
  id: "my-plugin",
  register(api: OpenClawPluginApi) {
    api.registerChannel(myChannel);
  }
};
```

## Plugin SDK (300+ Exports)

### Registration Methods

| Method | Registers |
|--------|-----------|
| `registerTool(tool, opts)` | Agent tools (static or factory) |
| `registerHook(events, handler)` | Event handlers |
| `registerChannel(plugin)` | Chat channel implementation |
| `registerProvider(provider)` | Auth/model provider |
| `registerImageGenerationProvider(provider)` | Image generation provider |
| `registerVideoGenerationProvider(provider)` | Video generation provider |
| `registerMusicGenerationProvider(provider)` | Music generation provider |
| `registerWebSearchProvider(provider)` | Web search provider |
| `registerWebFetchProvider(provider)` | Web fetch provider |
| `registerCommand(command)` | Plugin slash commands |
| `registerService(service)` | Background services |
| `registerCli(registrar)` | CLI subcommands |
| `registerHttpRoute(params)` | HTTP routes on gateway |
| `registerGatewayMethod(method, handler)` | Gateway RPC methods |
| `registerContextEngine(id, factory)` | Memory/context engine |
| `on(hookName, handler)` | Typed hook registration |

### Runtime Utilities

Available via `api.runtime`:

| Property | Access to |
|----------|-----------|
| `runtime.config` | Configuration |
| `runtime.system` | OS operations |
| `runtime.media` | Media transcoding |
| `runtime.tts` | Text-to-speech |
| `runtime.stt` | Speech-to-text |
| `runtime.tools` | Memory/search tools |
| `runtime.channel` | Channel operations |
| `runtime.logging` | Logging |
| `runtime.modelAuth` | Model credential access |
| `runtime.subagent` | Subagent spawn/control (gateway-only) |
| `runtime.tasks` | Task and flow runtime (see below) |

### Task Runtime API

Plugins can create and track tasks/flows via `api.runtime.tasks`:

```typescript
const tasks: PluginRuntimeTasks = api.runtime.tasks;
// BoundTaskRunsRuntime — create, cancel, list task runs for current agent
// BoundTaskFlowsRuntime — create/manage multi-step flows
```

Key types exported from the SDK: `TaskRunDetail`, `TaskFlowDetail`, `TaskFlowView`, `TaskRunView`, `TaskStatus`, `TaskNotifyPolicy`.

### Channel SDK Helpers

40+ channel helper exports: `ChannelPlugin`, `ChannelCapabilities`, `ChannelMeta`, auth/messaging/gateway adapters, account list helpers, channel-specific config schemas.

## Hook System (24 Hooks)

### Agent Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `before_model_resolve` | pre-agent | Override model/provider selection |
| `before_prompt_build` | pre-agent | Inject system/context prompts |
| `before_agent_start` | agent | Legacy combined hook (model + prompt) |
| `before_agent_reply` | agent | Intercept/modify reply before delivery (can block or modify) |
| `reply_dispatch` | agent | Post-reply dispatch hook for bundled plugin delivery (e.g., ACPX) |
| `llm_input` | agent | Inspect LLM input (read-only, observability) |
| `llm_output` | agent | Inspect LLM output/usage (read-only) |
| `agent_end` | agent | Agent run completed |

### Session Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `session_start` | session | Session created/resumed |
| `session_end` | session | Session ended |
| `before_compaction` | session | Before message compaction |
| `after_compaction` | session | After compaction (stats) |
| `before_reset` | session | Before `/new` or `/reset` |
| `before_message_write` | session | Before JSONL write (can block/modify) |

### Tool Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `before_tool_call` | tool | Can block, modify params, or pass through |
| `after_tool_call` | tool | Read-only: result, error, duration |
| `tool_result_persist` | tool | Modify message before JSONL write |

### Message Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `message_received` | message | Inbound message (read-only) |
| `message_sending` | message | Before sending — can modify/cancel |
| `message_sent` | message | After sent (read-only) |

### Subagent Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `subagent_spawning` | subagent | Validate or reject spawn |
| `subagent_delivery_target` | subagent | Customize delivery target |
| `subagent_spawned` | subagent | After spawned (read-only) |
| `subagent_ended` | subagent | Subagent completed (read-only) |

### Gateway Lifecycle

| Hook | Phase | Purpose |
|------|-------|---------|
| `gateway_start` | gateway | Server started (read-only) |
| `gateway_stop` | gateway | Server stopping (read-only) |

**Security**: `before_prompt_build` and `before_agent_start` require explicit `allowPromptInjection: true` in config to enable prompt injection. Default: disabled.

## Plugin Isolation

- **Module-level**: each plugin loaded independently via Jiti, own module scope
- **Config-level**: plugins receive filtered context (agentId, sessionId, messageChannel, requesterSenderId), not full internal state
- **File-level**: boundary checks prevent escaping plugin root directory
- **Auth-level**: model auth wrapped to prevent cross-provider credential access
- **No true sandbox**: plugins are trusted code (loaded from user-controlled locations); isolation is logical, not cryptographic

## Enable / Disable

```yaml
plugins:
  enabled: true
  allow: ["discord", "telegram"]    # allowlist (empty = all)
  deny: ["experimental-plugin"]     # denylist
  slots:
    memory: "memory-lancedb"        # only one memory plugin active
  entries:
    discord:
      enabled: true
      config: { ... }
```

Bundled plugins enabled by default: `device-pair`, `phone-control`, `talk-voice`.

## Service Lifecycle

```typescript
type OpenClawPluginService = {
  id: string;
  start: (ctx) => void | Promise<void>;
  stop?: (ctx) => void | Promise<void>;
};
```

Started in order after registry loads. Stopped in reverse order on shutdown. Context includes: `config`, `workspaceDir`, `stateDir`, `logger`.

## Extension Package Structure

~106 bundled extensions in `extensions/` (up from ~42 in the March 2026 snapshot). Each extension is a pnpm workspace package:

```
extensions/discord/
  ├── openclaw.plugin.json     # Manifest
  ├── package.json             # Dependencies + openclaw metadata
  ├── index.ts                 # Entry point
  └── src/
      ├── channel.ts           # ChannelPlugin implementation
      ├── runtime.ts           # Runtime hooks
      └── ...
```

**Plugin kinds**: channel (Discord, Telegram, Slack...), memory (core, LanceDB), auth provider (Gemini, Qwen), feature (diffs, diagnostics, device-pair), integration (Teams, Matrix), model-provider (Anthropic, OpenAI, Google, etc. — new), image-generation (DALL-E, xAI, Fal), video-generation (Runway, Alibaba), music-generation (Lyria, MiniMax), web-search (Brave, DDG, Exa), web-fetch (Firecrawl, native), qa (qa-channel, qa-lab).

### MCP Bundling

Plugins can bundle MCP server configurations via `src/plugins/bundle-mcp.ts`. Bundled MCP servers are loaded from plugin manifests and merged into the gateway's MCP config. This enables plugins to expose their own tools to external MCP clients without manual config.

## Key Files

| File | Purpose |
|------|---------|
| [`src/plugins/discovery.ts`](../openclaw-snapshots/20260405/src/plugins/discovery.ts) | Candidate scanning across 4 origins |
| [`src/plugins/loader.ts`](../openclaw-snapshots/20260405/src/plugins/loader.ts) | Jiti-based module loading |
| [`src/plugins/manifest.ts`](../openclaw-snapshots/20260405/src/plugins/manifest.ts) | Manifest parsing + validation |
| [`src/plugins/types.ts`](../openclaw-snapshots/20260405/src/plugins/types.ts) | Plugin API types + hook event types |
| [`src/plugins/registry.ts`](../openclaw-snapshots/20260405/src/plugins/registry.ts) | Central plugin registry |
| [`src/plugins/hooks.ts`](../openclaw-snapshots/20260405/src/plugins/hooks.ts) | Hook execution runner |
| [`src/plugins/tools.ts`](../openclaw-snapshots/20260405/src/plugins/tools.ts) | Plugin tool resolution |
| [`src/plugins/manifest-registry.ts`](../openclaw-snapshots/20260405/src/plugins/manifest-registry.ts) | Manifest dedup cache |
| [`src/plugin-sdk/index.ts`](../openclaw-snapshots/20260405/src/plugin-sdk/index.ts) | Public SDK exports |
| [`src/hooks/internal-hooks.ts`](../openclaw-snapshots/20260405/src/hooks/internal-hooks.ts) | Core internal hook pipeline |
