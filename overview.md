# OpenClaw Source Code Overview

A structural guide to the OpenClaw codebase (snapshot 2026-03-12). OpenClaw is a personal AI assistant gateway that routes messages between messaging channels and AI model providers, with companion apps on macOS, iOS, and Android.

## Core Runtime (`src/`)

The gateway is a Node.js 22+ TypeScript (ESM) process. Entry point: `src/entry.ts` → `src/cli/program/build-program.ts` (Commander.js CLI).

### Agents (`src/agents/`, ~539 files) — the largest subsystem

The AI execution engine. Manages agent instances, model routing, tool/skill execution, sandboxing, and session context. Sub-areas:

- `tools/` — built-in tool definitions and execution policy
- `pi-extensions/` — Pi (the assistant persona) extension points
- `pi-embedded-runner/` — embedded agent runner
- `sandbox/` — execution sandboxing for untrusted code
- `schema/` — agent configuration schemas
- `skills/` — bundled skill definitions (new skills go to ClawHub)

### Gateway (`src/gateway/`, ~240 files)

WebSocket protocol hub. Handles all client connections (apps, web UI, CLI), authentication, rate limiting, and message dispatch. Key file: `server.impl.ts`.

- `server/` — WebSocket server lifecycle
- `protocol/` — wire protocol schema and validation
- `server-methods/` — RPC method handlers

### Channels (`src/channels/`)

Unified abstraction over messaging platforms. Each built-in channel has its own directory under `src/`:

- `src/telegram/`, `src/discord/`, `src/slack/`, `src/signal/`, `src/imessage/`, `src/web/` (WhatsApp), `src/line/`
- `src/channels/` — shared transport layer, allowlist/blocklist filtering, channel plugin interface
- `src/routing/` — account resolution, session key derivation, message routing between channels and agents

### Providers (`src/providers/`)

AI model provider integrations (Anthropic, OpenAI, Google, DeepSeek, etc.). Abstracted behind a common interface so agents are model-agnostic.

### Config & State

- `src/config/` — config file loading, validation, channel capabilities, auth modes
- `src/sessions/` — session state and lifecycle
- `src/memory/` (~103 files) — embedding-based retrieval, context persistence (LanceDB backend)
- `src/context-engine/` — context retrieval and augmentation for agent prompts

### Content Processing

- `src/media/` — file type detection, image/document processing
- `src/media-understanding/` — vision/image analysis
- `src/markdown/` — HTML/Markdown conversion
- `src/link-understanding/` — URL metadata extraction

### CLI & UI

- `src/cli/` — command parsing, interactive prompts, progress spinners (`progress.ts`)
- `src/commands/` — CLI command implementations (agent, channels, onboarding, status, config)
- `src/tui/` — terminal UI
- `src/terminal/` — table rendering, ANSI-safe wrapping, color palette (`palette.ts`)

### Other Notable Subsystems

| Directory | Purpose |
|-----------|---------|
| `src/acp/` | Agent Control Protocol — inter-agent communication |
| `src/plugins/` | Plugin discovery, loading, hook system |
| `src/plugin-sdk/` | Public API surface for extension authors (40+ exports) |
| `src/pairing/` | Device pairing flow |
| `src/canvas-host/` | A2UI — live canvas surface rendered by the assistant |
| `src/browser/` | Browser automation |
| `src/node-host/` | Sandboxed Node.js execution |
| `src/tts/` | Text-to-speech |
| `src/auto-reply/` | Offline/batch reply, broadcast groups |
| `src/hooks/` | Plugin hook definitions |
| `src/security/` | Security utilities |
| `src/secrets/` | Credential management |
| `src/i18n/` | Internationalization |
| `src/logging/` | Structured logging |
| `src/infra/` | Port management, networking, process lifecycle |

## Extensions (`extensions/`, ~37 packages)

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

**Messaging extensions:** slack, discord, telegram, msteams, signal, whatsapp, imessage, irc, matrix, mattermost, googlechat, synology-chat, feishu, line, nextcloud-talk, zalo, zalouser, tlon, nostr, twitch, bluebubbles

**Feature extensions:** voice-call, talk-voice, phone-control, memory-core, memory-lancedb, copilot-proxy, llm-task, acpx, device-pair, diagnostics-otel, diffs, open-prose, thread-ownership, lobster

**Auth extensions:** google-gemini-cli-auth, qwen-portal-auth, minimax-portal-auth

**Shared:** `extensions/shared/` provides common test helpers.

## Companion Apps (`apps/`)

### Shared SDK (`apps/shared/OpenClawKit/`)

A Swift package (iOS 18+, macOS 15+) exporting three libraries used by both mobile and desktop apps:

- **OpenClawProtocol** — IPC wire format
- **OpenClawKit** — core client SDK (gateway discovery, connection, auth)
- **OpenClawChatUI** — SwiftUI chat components

Dependencies: ElevenLabsKit (voice), Textual (UI rendering).

### macOS (`apps/macos/`)

Xcode project with modular targets:

- **OpenClaw** — menubar app (~230 files), hosts the gateway process
- **OpenClawDiscovery** — Bonjour/mDNS network discovery
- **OpenClawIPC** — inter-process communication daemon
- **OpenClawMacCLI** — `openclaw-mac` command-line bridge
- **OpenClawProtocol** — shared protocol definitions

### iOS (`apps/ios/`)

SwiftUI app organized by feature domain: Calendar, Camera, Chat, Contacts, Device, Gateway, LiveActivity, Location, Media, Motion, Onboarding, Reminders, Screen, Settings, Status, Voice. Includes WatchApp/WatchExtension, ShareExtension, and ActivityWidget. Uses `@Observable` (Observation framework), not legacy `ObservableObject`.

### Android (`apps/android/`)

Kotlin app (`ai.openclaw.app`). Key components: `MainActivity`, `MainViewModel`, `NodeRuntime` (embedded Node.js), `GatewaySession`, `GatewayDiscovery` (mDNS), `ChatController`, `CameraCaptureManager`. Runs the Node.js gateway as a foreground service (`NodeForegroundService`).

## Swabble (`Swabble/`)

Standalone Swift 6.2 package — on-device wake-word daemon using macOS 26 Speech.framework.

Three products:
- **Swabble** (library, `Sources/SwabbleCore/`) — speech pipeline: `AVAudioEngine` → `BufferConverter` → `SpeechAnalyzer`/`SpeechTranscriber`
- **SwabbleKit** (library, `Sources/SwabbleKit/`) — wake-word gate utilities, multi-platform (iOS 17+/macOS 15+)
- **swabble** (CLI, `Sources/swabble/`) — `serve`, `transcribe`, `test-hook`, `mic`, `setup`, `doctor`, `status`, `service` commands

Config at `~/.config/swabble/config.json`. Hook protocol: on wake-word match, runs configured command with `SWABBLE_TEXT` env var.

## Key Architectural Patterns

1. **Message flow:** Channel receives inbound message → routing resolves account/session → agent processes with model provider → response routed back through channel.

2. **Plugin isolation:** Extensions are workspace packages with their own `package.json`. They register via the `openclaw.extensions` field and are loaded dynamically. Plugin-only deps never pollute the root.

3. **Gateway as hub:** All clients (apps, web, CLI) connect via WebSocket to the gateway. The gateway is the single source of truth for state, config, and message routing.

4. **Companion app connectivity:** Native apps discover the gateway via mDNS (Bonjour), authenticate with mutual TLS device pairing, and communicate over the gateway WebSocket protocol.

5. **Control UI:** Web-based Lit components with legacy decorators. Served by the gateway for browser-based interaction.
