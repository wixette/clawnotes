# OpenClaw Source Code Overview

A structural guide to the OpenClaw codebase. OpenClaw is a personal AI assistant gateway that routes messages between messaging channels and AI model providers, with companion apps on macOS, iOS, and Android.

See also: **[System Flow](system-flow.md)** — end-to-end message lifecycle diagram.

This overview reflects the **20260605 snapshot**. Key new additions since 20260405: packages monorepo (22 packages extracted from `src/`), new channels (QQ Bot, SMS, WeChat, Yuanbao, ClickClack), additional LLM providers (Cerebras, DeepInfra, LM Studio, Novita), config format migrated to `openclaw.json`.

## Core Runtime ([`src/`](../openclaw-snapshots/20260605/src/))

The gateway is a Node.js 22.19+ TypeScript (ESM) process (Node 24 recommended). Entry point: [`src/entry.ts`](../openclaw-snapshots/20260605/src/entry.ts) → [`src/cli/program/build-program.ts`](../openclaw-snapshots/20260605/src/cli/program/build-program.ts) (Commander.js CLI).

### Agents ([`src/agents/`](../openclaw-snapshots/20260605/src/agents/)) — the largest subsystem

The AI execution engine. Manages agent instances, model routing, tool/skill execution, sandboxing, and session context. Sub-areas:

- [`tools/`](../openclaw-snapshots/20260605/src/agents/tools/) — built-in tool definitions and execution policy
- [`pi-extensions/`](../openclaw-snapshots/20260605/src/agents/pi-extensions/) — Pi (the assistant persona) extension points
- [`pi-embedded-runner/`](../openclaw-snapshots/20260605/src/agents/pi-embedded-runner/) — embedded agent runner
- [`sandbox/`](../openclaw-snapshots/20260605/src/agents/sandbox/) — execution sandboxing for untrusted code
- [`schema/`](../openclaw-snapshots/20260605/src/agents/schema/) — agent configuration schemas
- [`skills/`](../openclaw-snapshots/20260605/src/agents/skills/) — bundled skill definitions (new skills go to ClawHub)

### Gateway ([`src/gateway/`](../openclaw-snapshots/20260605/src/gateway/))

WebSocket protocol hub. Handles all client connections (apps, web UI, CLI), authentication, rate limiting, and message dispatch. Key file: [`server.impl.ts`](../openclaw-snapshots/20260605/src/gateway/server.impl.ts).

- [`server/`](../openclaw-snapshots/20260605/src/gateway/server/) — WebSocket server lifecycle
- [`protocol/`](../openclaw-snapshots/20260605/src/gateway/protocol/) — wire protocol schema and validation
- [`server-methods/`](../openclaw-snapshots/20260605/src/gateway/server-methods/) — RPC method handlers

### Channels ([`src/channels/`](../openclaw-snapshots/20260605/src/channels/))

Unified abstraction over messaging platforms. Each built-in channel has its own directory under `src/`:

- [`src/telegram/`](../openclaw-snapshots/20260605/src/telegram/), [`src/discord/`](../openclaw-snapshots/20260605/src/discord/), [`src/slack/`](../openclaw-snapshots/20260605/src/slack/), [`src/signal/`](../openclaw-snapshots/20260605/src/signal/), [`src/imessage/`](../openclaw-snapshots/20260605/src/imessage/), [`src/web/`](../openclaw-snapshots/20260605/src/web/) (WhatsApp), [`src/line/`](../openclaw-snapshots/20260605/src/line/)
- [`src/channels/`](../openclaw-snapshots/20260605/src/channels/) — shared transport layer, allowlist/blocklist filtering, channel plugin interface
- [`src/routing/`](../openclaw-snapshots/20260605/src/routing/) — account resolution, session key derivation, message routing between channels and agents

### Providers ([`src/providers/`](../openclaw-snapshots/20260605/src/providers/))

AI model provider integrations (Anthropic, OpenAI, Google, DeepSeek, etc.). Abstracted behind a common interface so agents are model-agnostic.

### Config & State

- [`src/config/`](../openclaw-snapshots/20260605/src/config/) — config file loading, validation, channel capabilities, auth modes. Config lives at `~/.openclaw/openclaw.json` (JSON5 format)
- [`src/sessions/`](../openclaw-snapshots/20260605/src/sessions/) — session state and lifecycle
- [`src/memory/`](../openclaw-snapshots/20260605/src/memory/) — embedding-based retrieval, context persistence (LanceDB backend)
- [`src/context-engine/`](../openclaw-snapshots/20260605/src/context-engine/) — context retrieval and augmentation for agent prompts
- [`src/model-catalog/`](../openclaw-snapshots/20260605/src/model-catalog/) — provider/model capability registry; drives model picker UI and routing decisions
- [`src/provider-runtime/`](../openclaw-snapshots/20260605/src/provider-runtime/) — provider runtime abstraction (auth, credential resolution, model routing)

### Content Processing

- [`src/media/`](../openclaw-snapshots/20260605/src/media/) — file type detection, image/document processing
- [`src/media-understanding/`](../openclaw-snapshots/20260605/src/media-understanding/) — vision/image analysis
- [`src/markdown/`](../openclaw-snapshots/20260605/src/markdown/) — HTML/Markdown conversion
- [`src/link-understanding/`](../openclaw-snapshots/20260605/src/link-understanding/) — URL metadata extraction

### CLI & UI

- [`src/cli/`](../openclaw-snapshots/20260605/src/cli/) — command parsing, interactive prompts, progress spinners
- [`src/commands/`](../openclaw-snapshots/20260605/src/commands/) — CLI command implementations (agent, channels, onboarding, status, config)
- [`src/tui/`](../openclaw-snapshots/20260605/src/tui/) — terminal UI
- [`src/terminal/`](../openclaw-snapshots/20260605/src/terminal/) — table rendering, ANSI-safe wrapping, color palette

### Tasks ([`src/tasks/`](../openclaw-snapshots/20260605/src/tasks/))

Durable task/flow orchestration system. Tracks async work (subagent runs, cron jobs, ACP operations) with SQLite-backed state. See [tasks.md](tasks.md).

- `TaskRegistry` — lifecycle management: queued → running → succeeded/failed/cancelled
- `TaskFlowRegistry` — multi-step flows with blocking dependencies and revision control
- Delivery runtime: pushes status updates to messaging channels based on notify policy
- Plugin access via `PluginRuntimeTasks`, `BoundTaskRunsRuntime`, `BoundTaskFlowsRuntime`

### MCP ([`src/mcp/`](../openclaw-snapshots/20260605/src/mcp/))

Model Context Protocol server support. See [mcp.md](mcp.md).

- Exposes OpenClaw tools (memory, channels) to external MCP clients (e.g., Claude Code)
- Stdio and HTTP (SSE / streamable-http) transports
- `channel-bridge.ts` — bidirectional Claude ↔ OpenClaw message routing
- Config: `mcpServers` map in `~/.openclaw/config.yml`

### Media Generation

Unified generation APIs with pluggable providers, each exposed as an agent tool:

| Directory | Tool | Providers (via extensions) |
|-----------|------|---------------------------|
| [`src/image-generation/`](../openclaw-snapshots/20260605/src/image-generation/) | `image_generate` | OpenAI DALL-E, xAI, Fal, ComfyUI |
| [`src/video-generation/`](../openclaw-snapshots/20260605/src/video-generation/) | `video_generate` | Runway, Alibaba Wan, Google, Haiper |
| [`src/music-generation/`](../openclaw-snapshots/20260605/src/music-generation/) | `music_generate` | Google Lyria, MiniMax, Udio, ComfyUI |

All three follow the same pattern: provider registry → capability check → generation request → fallback on failure. Supports generate and edit (image) modes, resolution/aspect-ratio/duration controls.

### Web Tools ([`src/web-fetch/`](../openclaw-snapshots/20260605/src/web-fetch/), [`src/web-search/`](../openclaw-snapshots/20260605/src/web-search/))

Provider-routed web access tools. Both live as standalone modules that the tool system queries at definition time:

- `web_fetch` — curl/wget/native fetch, credential-gated per provider
- `web_search` — Brave (priority), DuckDuckGo, Exa, Perplexity, Tavily, Searxng, Gemini, Grok, Kimi

### Realtime Capabilities

| Directory | Purpose |
|-----------|---------|
| [`src/realtime-voice/`](../openclaw-snapshots/20260605/src/realtime-voice/) | Bidirectional voice conversations (ElevenLabs, etc.) — provider interface for audio streaming, tool call events, mark-based sync |
| [`src/realtime-transcription/`](../openclaw-snapshots/20260605/src/realtime-transcription/) | Streaming speech-to-text — partial/final transcript callbacks, speech detection |

### Other Notable Subsystems

| Directory | Purpose |
|-----------|---------|
| [`src/acp/`](../openclaw-snapshots/20260605/src/acp/) | Agent Control Protocol — inter-agent communication |
| [`src/llm/`](../openclaw-snapshots/20260605/src/llm/) | LLM utilities and model helpers (extracted from providers; shared across agent and realtime paths) |
| [`src/plugins/`](../openclaw-snapshots/20260605/src/plugins/) | Plugin discovery, loading, hook system |
| [`src/plugin-sdk/`](../openclaw-snapshots/20260605/src/plugin-sdk/) | Public API surface for extension authors (300+ exports) |
| [`src/flows/`](../openclaw-snapshots/20260605/src/flows/) | Declarative UI flow contributions for onboarding wizards (channel setup, provider picker, model picker, health) |
| [`src/interactive/`](../openclaw-snapshots/20260605/src/interactive/) | Interactive UI elements (buttons, select menus) for channel messages |
| [`src/bindings/`](../openclaw-snapshots/20260605/src/bindings/) | Session binding records — conversation-to-session associations across channels |
| [`src/memory-host-sdk/`](../openclaw-snapshots/20260605/src/memory-host-sdk/) | Memory management SDK: embeddings (Voyage, Mistral, Bedrock, Ollama, Gemini), vector search, dreaming (light/deep/REM consolidation) |
| [`src/bootstrap/`](../openclaw-snapshots/20260605/src/bootstrap/) | Node.js startup: TLS env setup, system CA certificate detection |
| [`src/pairing/`](../openclaw-snapshots/20260605/src/pairing/) | Device pairing flow |
| [`src/canvas-host/`](../openclaw-snapshots/20260605/src/canvas-host/) | A2UI — live canvas surface rendered by the assistant |
| [`src/browser/`](../openclaw-snapshots/20260605/src/browser/) | Browser automation |
| [`src/node-host/`](../openclaw-snapshots/20260605/src/node-host/) | Sandboxed Node.js execution |
| [`src/tts/`](../openclaw-snapshots/20260605/src/tts/) | Text-to-speech |
| [`src/auto-reply/`](../openclaw-snapshots/20260605/src/auto-reply/) | Offline/batch reply, broadcast groups |
| [`src/hooks/`](../openclaw-snapshots/20260605/src/hooks/) | Plugin hook definitions |
| [`src/security/`](../openclaw-snapshots/20260605/src/security/) | Security utilities |
| [`src/secrets/`](../openclaw-snapshots/20260605/src/secrets/) | Credential management |
| [`src/i18n/`](../openclaw-snapshots/20260605/src/i18n/) | Internationalization |
| [`src/logging/`](../openclaw-snapshots/20260605/src/logging/) | Structured logging |
| [`src/infra/`](../openclaw-snapshots/20260605/src/infra/) | Port management, networking, process lifecycle |
| [`src/talk/`](../openclaw-snapshots/20260605/src/talk/) | Conversation management utilities |
| [`src/trajectory/`](../openclaw-snapshots/20260605/src/trajectory/) | Agent trajectory and run tracking |
| [`src/transcripts/`](../openclaw-snapshots/20260605/src/transcripts/) | Transcript storage and management (JSONL, SQLite-backed) |

## Extensions ([`extensions/`](../openclaw-snapshots/20260605/extensions/))

Channel and feature plugins, each a pnpm workspace package scoped as `@openclaw/<name>`. Pattern:

```json
{
  "name": "@openclaw/slack",
  "version": "2026.3.11",
  "type": "module",
  "openclaw": { "extensions": ["./index.ts"] }
}
```

Single `index.ts` entry point, loaded dynamically at runtime. Runtime deps go in `dependencies`; the core `openclaw` package goes in `peerDependencies` (resolved via jiti alias).

The extensions directory now contains ~136 packages (+37 since 20260405). AI model providers are bundled as extensions rather than baked into `src/providers/`.

**Messaging extensions:** slack, discord, telegram, msteams, signal, whatsapp, imessage, irc, matrix, mattermost, googlechat, synology-chat, feishu, line, nextcloud-talk, zalo, zalouser, tlon, nostr, twitch, qqbot, sms, clickclack, yuanbao

**Feature extensions:** voice-call, talk-voice, phone-control, memory-core, memory-lancedb, copilot-proxy, llm-task, acpx, device-pair, diagnostics-otel, diffs, open-prose, thread-ownership, lobster, canvas, workboard

**AI provider extensions:** anthropic, openai, google, amazon-bedrock, amazon-bedrock-mantle, microsoft, microsoft-foundry, mistral, groq, fireworks, together, deepseek, qwen, alibaba, byteplus, moonshot, minimax, stepfun, venice, xai, ollama, litellm, sglang, openrouter, vllm, perplexity, huggingface, deepgram, elevenlabs, fal, nvidia, xiaomi, kimi-coding, kilocode, cerebras, deepinfra, lmstudio, novita, arcee

**Search provider extensions:** brave, duckduckgo, exa, searxng, tavily, firecrawl

**Generation extensions:** comfy (ComfyUI workflows), runway (video), synthetic, pixverse (video)

**Infrastructure extensions:** cloudflare-ai-gateway, vercel-ai-gateway, opencode, opencode-go, openshell, bonjour (mDNS discovery), admin-http-rpc (admin API), policy (access policy engine), tokenjuice (rate/token budgeting), webhooks (outbound webhook delivery)

**QA/testing extensions:** qa-channel (synthetic QA channel), qa-lab (QA automation + debugger UI), qa-matrix (cross-channel QA matrix), diagnostics-prometheus

**Auth extensions:** google-gemini-cli-auth, qwen-portal-auth, minimax-portal-auth

**Shared:** [`extensions/shared/`](../openclaw-snapshots/20260605/extensions/shared/) provides common test helpers.

## Packages ([`packages/`](../openclaw-snapshots/20260605/packages/))

Core protocol and runtime libraries extracted from `src/` into standalone workspace packages. This extraction (new in 20260605) enables SDK distribution and cleaner dependency graphs.

| Package | Purpose |
|---------|---------|
| `acp-core` | ACP protocol types and serialization |
| `agent-core` | Agent runtime core (runner, session management) |
| `gateway-client` | TypeScript client SDK for connecting to the gateway |
| `gateway-protocol` | Gateway wire protocol schemas and validation |
| `llm-core` | LLM provider interface and routing |
| `llm-runtime` | LLM execution and streaming runtime |
| `markdown-core` | Markdown processing utilities |
| `media-core` | Media type handling and format detection |
| `media-generation-core` | Unified media generation interface |
| `media-understanding-common` | Shared media understanding utilities |
| `model-catalog-core` | Model catalog and capability registry |
| `net-policy` | Network policy enforcement |
| `normalization-core` | Input normalization utilities |
| `plugin-sdk` | Public plugin authoring SDK |
| `sdk` | Root client SDK |
| `speech-core` | Speech processing interface (STT/TTS) |
| `terminal-core` | Terminal UI components |
| `tool-call-repair` | Tool call error correction and retry |
| `web-content-core` | Web content extraction utilities |

## Companion Apps ([`apps/`](../openclaw-snapshots/20260605/apps/))

### Shared SDK ([`apps/shared/OpenClawKit/`](../openclaw-snapshots/20260605/apps/shared/OpenClawKit/))

A Swift package (iOS 18+, macOS 15+) exporting three libraries used by both mobile and desktop apps:

- **OpenClawProtocol** — IPC wire format
- **OpenClawKit** — core client SDK (gateway discovery, connection, auth)
- **OpenClawChatUI** — SwiftUI chat components

Dependencies: ElevenLabsKit (voice), Textual (UI rendering).

### macOS ([`apps/macos/`](../openclaw-snapshots/20260605/apps/macos/))

Xcode project with modular targets:

- **OpenClaw** — menubar app, hosts the gateway process
- **OpenClawDiscovery** — Bonjour/mDNS network discovery
- **OpenClawIPC** — inter-process communication daemon
- **OpenClawMacCLI** — `openclaw-mac` command-line bridge
- **OpenClawProtocol** — shared protocol definitions

### iOS ([`apps/ios/`](../openclaw-snapshots/20260605/apps/ios/))

SwiftUI app organized by feature domain: Calendar, Camera, Chat, Contacts, Device, Gateway, LiveActivity, Location, Media, Motion, Onboarding, Reminders, Screen, Settings, Status, Voice. Includes WatchApp/WatchExtension, ShareExtension, and ActivityWidget. Uses `@Observable` (Observation framework), not legacy `ObservableObject`.

### Android ([`apps/android/`](../openclaw-snapshots/20260605/apps/android/))

Kotlin app (`ai.openclaw.app`). Key components: `MainActivity`, `MainViewModel`, `NodeRuntime` (embedded Node.js), `GatewaySession`, `GatewayDiscovery` (mDNS), `ChatController`, `CameraCaptureManager`. Runs the Node.js gateway as a foreground service (`NodeForegroundService`).

## Swabble ([`Swabble/`](../openclaw-snapshots/20260605/Swabble/))

Standalone Swift 6.2 package — on-device wake-word daemon using macOS 26 Speech.framework.

Three products:
- **Swabble** (library, `Sources/SwabbleCore/`) — speech pipeline: `AVAudioEngine` → `BufferConverter` → `SpeechAnalyzer`/`SpeechTranscriber`
- **SwabbleKit** (library, `Sources/SwabbleKit/`) — wake-word gate utilities, multi-platform (iOS 17+/macOS 15+)
- **swabble** (CLI, `Sources/swabble/`) — `serve`, `transcribe`, `test-hook`, `mic`, `setup`, `doctor`, `status`, `service` commands

Config at `~/.config/swabble/config.json`. Hook protocol: on wake-word match, runs configured command with `SWABBLE_TEXT` env var.

## Terminology

Terms that have OpenClaw-specific meanings, or pairs that are easy to confuse.

| Term | Meaning in OpenClaw |
|------|---------------------|
| **Pi** | Anthropic's agentic AI framework (`@mariozechner/pi-agent-core`, `pi-ai`, `pi-coding-agent`). The execution engine embedded inside every agent — not a persona, not the number. |
| **Agent** | A config-driven AI identity (model, workspace, tools, skills, sandbox, bindings). Not the execution engine itself — that's the Pi runner. Multiple agents can coexist with different configs. |
| **Skill** vs **Tool** | A **skill** is a markdown instruction set (SKILL.md) injected into the system prompt — the model reads it and decides how to act. A **tool** is an executable function the model can invoke directly. Skills teach; tools do. |
| **Channel** vs **Provider** | A **channel** is a messaging platform integration (Telegram, Discord, WhatsApp). A **provider** is an AI model backend (Anthropic, OpenAI, Google). Both are "integrations" but at different layers. |
| **Extension** vs **Plugin** | An **extension** is a workspace package in `extensions/` (e.g., `@openclaw/slack`). **Plugin** is the broader runtime concept — extensions are one type of plugin. The code sometimes uses these interchangeably. |
| **Node** | A companion device (iOS, Android, macOS app) connected to the gateway. Not a Node.js reference or DOM node. Tracked in `NodeRegistry` with capabilities and pending invocations. |
| **Binding** | A routing rule that maps a channel conversation (peer, group, guild) to a specific agent. Resolved in priority tiers: peer → parent → guild+roles → account → channel → default. |
| **Compaction** | Summarization of older conversation turns when the context window overflows. Rewrites the JSONL transcript on disk. Not compression or archiving — it's an LLM-driven rewrite with structured sections and quality guards. |
| **Context Pruning** | Per-request removal of stale tool results from the context window. Lightweight, doesn't touch disk. Distinct from compaction (which rewrites history) and history limiting (which caps turn count). |
| **Block** / **Block Reply** | A streaming response chunk from the agent. Not related to "blocking" (synchronous waiting). The block coalescer merges adjacent chunks before delivery. |
| **Profile** | Overloaded: **auth profile** = credential set for a model provider (API key, OAuth token). **Browser profile** = independent Chrome instance with its own CDP port and user data dir. |
| **Session** | Overloaded: usually means a conversation transcript (JSONL file with parentId DAG). But **ACP session** = in-memory UUID→gateway mapping (24h TTL). **Cron session** = ephemeral per-job transcript. Always check which kind. |
| **Subagent** | A child agent spawned by a parent during a conversation. Returns its result as a tool result to the parent. Depth-tracked to prevent infinite nesting. Not a backup/fallback agent. |
| **Lane** | A semaphore-style concurrency slot. Three independent lanes (Main, Subagent, Cron) each with configurable concurrent run limits. Excess requests queue until a slot opens. |
| **Heartbeat** | Periodic prompt sent to an agent on a schedule — not a health check ping. Used for proactive agent activity (e.g., checking RSS feeds). Runs on a separate smaller model. |
| **A2UI** | Assistant-to-UI. A live canvas surface where the agent renders HTML/CSS/JS on connected display nodes. |
| **ACP** | Agent Control Protocol. ndjson-over-stdio protocol for machine-to-machine agent communication (IDE integration, external automation). |
| **FS-Bridge** | Sandbox file I/O layer that translates host↔container paths and enforces boundary safety. Not a generic filesystem abstraction — it's a security component for sandboxed tool execution. |
| **Safe Binary** vs **Skill Binary** | A **safe binary** is a hardcoded allowlisted executable (rm, cp, ls) with per-binary argument validation. A **skill binary** is any CLI wrapped by a skill, auto-approved when `autoAllowSkills=true`. Both bypass approval prompts, but for different reasons. |
| **Bot Account** vs **User Account** | **Bot account**: agent has its own identity (Telegram/Discord bot token). **User account**: agent logs in as the user (WhatsApp QR, Signal, iMessage) — messages come from the user's number. Same `ChannelPlugin` interface handles both. |
| **Task** vs **Flow** | A **task** is a single unit of async work with a lifecycle (queued → running → terminal). A **flow** is an ordered collection of tasks with a shared goal. Flows can block on tasks; tasks can belong to exactly one flow. Both are persisted in SQLite. |
| **TaskRuntime** | The execution context of a task: `"subagent"` (spawned agent), `"acp"` (external protocol), `"cli"` (command-line), or `"cron"` (scheduled job). Determines delivery and retry policy. |
| **Dreaming** | Background memory consolidation job that runs while the assistant is idle. Three modes: Light (daily summary), Deep (extract structured memories), REM (synthesize long-term patterns). Cron-scheduled; uses a separate smaller model. |
| **MCP** | Model Context Protocol. An open protocol for tool/resource exposure. OpenClaw can act as an MCP server (exposing plugin tools and channel operations) so external clients like Claude Code can call them. |

## Key Architectural Patterns

1. **Message flow:** Channel receives inbound message → routing resolves account/session → agent processes with model provider → response routed back through channel.

2. **Plugin isolation:** Extensions are workspace packages with their own `package.json`. They register via the `openclaw.extensions` field and are loaded dynamically. Plugin-only deps never pollute the root.

3. **Gateway as hub:** All clients (apps, web, CLI) connect via WebSocket to the gateway. The gateway is the single source of truth for state, config, and message routing.

4. **Companion app connectivity:** Native apps discover the gateway via mDNS (Bonjour), authenticate with mutual TLS device pairing, and communicate over the gateway WebSocket protocol.

5. **Control UI:** Web-based Lit components with legacy decorators. Served by the gateway for browser-based interaction.
