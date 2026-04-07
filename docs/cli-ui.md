# CLI & UI

Three alternative frontends to the same WebSocket RPC gateway:

```
CLI (Commander.js)    TUI (pi-tui)    Web Control UI (Lit)
       │                   │                  │
       └───────────┬───────┴──────────────────┘
                   │
           WebSocket RPC (port 18789)
                   │
            Gateway Server
         (RPC method handlers)
```

All three are stateless clients. The gateway is the single source of truth.

## CLI (`src/cli/`)

Built with **Commander.js**, uses lazy-loading command imports for startup performance.

### Core Commands

| Command | Purpose |
|---------|---------|
| `setup` | Initialize local config and agent workspace |
| `onboard` | Interactive onboarding wizard (new user entry point) |
| `configure` | Interactive setup for credentials, channels, gateway, agent defaults |
| `config` | Non-interactive config helpers: `get`, `set`, `unset`, `file`, `validate` |
| `agent` | Run one agent turn via the gateway |
| `agents` | Manage isolated agents (workspaces, auth, routing) |
| `message` | Send, read, and manage messages |
| `memory` | Search and reindex memory files |
| `sessions` | List stored conversation sessions |
| `status` | Show channel health and recent session recipients |
| `health` | Fetch health from running gateway |
| `doctor` | Health checks + quick fixes for gateway and channels |
| `dashboard` | Open the control UI with current auth token |
| `browser` | Manage OpenClaw's dedicated browser |
| `backup` | Create and verify local backup archives |
| `reset` | Reset local config/state (keeps CLI installed) |
| `uninstall` | Uninstall gateway service + local data |

### Sub-CLI Commands (registered in `register.subclis.ts`)

| Sub-CLI | Purpose |
|---------|---------|
| `gateway` | Run, inspect, and query the WebSocket gateway (daemon management) |
| `daemon` | Gateway service (legacy alias) |
| `logs` | Tail gateway file logs via RPC |
| `tui` | Open terminal UI connected to the gateway |
| `models` | Discover, scan, and configure models |
| `approvals` | Manage exec approvals |
| `nodes` | Manage gateway-owned node pairing and commands |
| `devices` | Device pairing + token management |
| `node` | Run and manage headless node host service |
| `sandbox` | Manage sandbox containers |
| `system` | System events, heartbeat, and presence |
| `acp` | Agent Communication Protocol tools |

### Agent Command Detail

```
openclaw agent --message <text> [--to <number>] [--session-id <id>]
  [--agent <id>] [--thinking <level>] [--verbose on|off]
  [--channel <channel>] [--reply-to <target>] [--reply-channel <channel>]
  [--deliver] [--json] [--local]
```

Supports both gateway-based execution and local embedded execution (`--local`). Session-based conversation state management across invocations.

## TUI (`src/tui/`)

Interactive terminal chat interface built on **@mariozechner/pi-tui** (Pi SDK's terminal UI library).

### Components

| Component | Purpose |
|-----------|---------|
| `ProcessTerminal` | Terminal input handling |
| `CustomEditor` | Message editor with history navigation |
| `ChatLog` | Chat history rendering with message formatting |
| `CombinedAutocompleteProvider` | Slash command + model/agent autocomplete |

### Slash Commands

| Command | Purpose |
|---------|---------|
| `/help` | Show available commands |
| `/status` | Gateway status summary |
| `/agent` | Switch active agent |
| `/session` | Switch session |
| `/model` | Pick model (fuzzy searchable) |
| `/think` | Set thinking level (on/minimal/low/medium/high) |
| `/verbose` | Toggle verbose mode (on/off) |
| `/reasoning` | Toggle reasoning display |
| `/usage` | Usage footer mode (off/tokens/full) |
| `/elevated` | Toggle elevated permissions |

Also supports `!command` for local shell execution (with bash mode detection for Windows Git Bash paste fallback).

### Editor Features

- Message history navigation (up/down arrow)
- Input burst coalescing for paste detection (macOS iTerm/Terminal, Windows Git Bash)
- Real-time tool execution streaming display

## WebSocket RPC Gateway API (`src/gateway/`)

### Protocol

- **Frame types**: `req` (request), `res` (response), `event` (server push)
- **Request**: `{ id, method, params }`
- **Response**: `{ id, ok, payload, error }`
- **Events**: state version tracking (presence, health broadcasts)

### RPC Methods

**Agent & Execution**:
- `agent` — run agent turn with thinking level, session key, delivery routing
- `agent.wait` — wait for agent job completion (with deduplication)
- `agents.*` — list, add, delete, bind agents
- `chat.send` — send chat message with session/attachment support
- `chat.abort` — abort running chat
- `chat.history` — fetch chat history with pagination
- `chat.inject` — inject assistant messages into transcript

**Channels & Communication**:
- `channels.status` — channel runtime status
- `channels.logout` — logout from channel
- `send` — send message to external channel
- `send.poll` — send poll

**Sessions & Memory**:
- `sessions.*` — list, patch, delete sessions
- `memory.*` — search memory

**Configuration**:
- `config.*` — get/patch config, apply updates
- `wizard.*` — run onboarding wizard steps

**Health & System**:
- `health` — full health snapshot
- `system.*` — system events, heartbeat, presence
- `doctor` — run diagnostics
- `logs` — tail live gateway logs

**Devices & Nodes**:
- `devices.*` — pair/approve/reject/revoke device tokens
- `nodes.*` — mobile/desktop node pairing and commands

**Models & Tools**:
- `models.*` — discover, list, configure models
- `tools.catalog` — get available tools

**Scheduling & Skills**:
- `cron.*` — manage scheduled jobs
- `skills.*` — install, enable/disable skills, set API keys

**Audio**:
- `talk.*` — text-to-speech config
- `tts.*` — TTS generation
- `voicewake.*` — wake word settings

**Admin & Control**:
- `exec-approvals.*` — tool execution approval management
- `update.run` — update OpenClaw
- `usage.*` — usage tracking/analytics
- `push.*` — push notification management
- `browser.*` — manage OpenClaw browser
- `web.*` — web provider operations

### Authentication

- **Device auth**: Ed25519 signing (primary mechanism for all clients)
- **Token auth**: session tokens
- **Password auth**: optional (deprecated)
- **Authorization**: role-based (operator, node, admin) with scope-based method access
- **Rate limiting**: on control-plane writes

## Web Control UI (`ui/`)

### Technology Stack

- **Framework**: Lit (Web Components with signals via `@lit-labs/signals`)
- **Build**: Vite → outputs to `dist/control-ui`
- **Markdown**: Marked + DOMPurify (XSS protection)
- **State**: Signal-polyfill for reactive state management
- **I18n**: Translation key framework (English primary)
- **Base path**: configurable via `OPENCLAW_CONTROL_UI_BASE_PATH`

### Architecture

Main app is a `LitElement` component (`app.ts`) with modular state handlers:

| Module | Responsibility |
|--------|---------------|
| `app-chat.ts` | Message sending, abort, queuing |
| `app-gateway.ts` | Gateway WebSocket connection |
| `app-settings.ts` | Tab navigation, theme, cron loading |
| `app-render.ts` | Main render function |
| `app-events.ts` | Event logging |
| `app-polling.ts` | Periodic health/status polling |
| `app-scroll.ts` | Chat scroll management |
| `app-tool-stream.ts` | Tool execution streaming display |

### Pages / Tabs

| Tab | What it shows |
|-----|---------------|
| **Overview** | Dashboard with status summary |
| **Chat** | Main chat interface (message rendering, tool execution display) |
| **Agents** | Agent management and configuration |
| **Channels** | Channel config and connection status |
| **Config** | Global configuration forms |
| **Cron** | Scheduled jobs management |
| **Devices** | Device pairing and token management |
| **Sessions** | Session history browser |
| **Skills** | Skill/plugin management |
| **Logs** | Real-time log viewer |
| **Nodes** | Mobile/desktop node management |
| **Debug** | Debug tools (admin only) |

### Gateway Connection (`gateway.ts`)

WebSocket client with device auth (Ed25519 signing), error handling with retry logic, client mode detection (control-ui vs webchat vs mobile).

## Terminal Rendering (`src/terminal/`)

Shared terminal output utilities used by CLI and TUI:

- Table rendering for structured data display
- ANSI-safe text wrapping (handles escape sequences correctly)
- Color palette (`palette.ts`) for consistent styling
- Progress spinners (`progress.ts`) for long-running operations

## Key Files

| File | Purpose |
|------|---------|
| [`src/cli/program/build-program.ts`](../openclaw-snapshots/20260405/src/cli/program/build-program.ts) | Commander.js program builder |
| [`src/cli/program/command-registry.ts`](../openclaw-snapshots/20260405/src/cli/program/command-registry.ts) | Core command registration |
| [`src/cli/program/register.subclis.ts`](../openclaw-snapshots/20260405/src/cli/program/register.subclis.ts) | Sub-CLI command registration |
| [`src/cli/program/register.agent.ts`](../openclaw-snapshots/20260405/src/cli/program/register.agent.ts) | Agent command definition |
| [`src/cli/deps.ts`](../openclaw-snapshots/20260405/src/cli/deps.ts) | CLI dependency injection |
| [`src/tui/tui.ts`](../openclaw-snapshots/20260405/src/tui/tui.ts) | TUI entry point |
| [`src/tui/commands.ts`](../openclaw-snapshots/20260405/src/tui/commands.ts) | Slash command definitions |
| [`src/tui/tui-command-handlers.ts`](../openclaw-snapshots/20260405/src/tui/tui-command-handlers.ts) | Command execution logic |
| [`src/tui/components/`](../openclaw-snapshots/20260405/src/tui/components/) | Chat log, editor, message components |
| [`src/gateway/server-methods.ts`](../openclaw-snapshots/20260405/src/gateway/server-methods.ts) | RPC handler aggregation |
| [`src/gateway/server-methods/`](../openclaw-snapshots/20260405/src/gateway/server-methods/) | Individual RPC method implementations |
| [`src/gateway/protocol/`](../openclaw-snapshots/20260405/src/gateway/protocol/) | Wire protocol schema and validation |
| [`src/gateway/server/ws-connection.ts`](../openclaw-snapshots/20260405/src/gateway/server/ws-connection.ts) | WebSocket connection handling |
| [`ui/src/ui/app.ts`](../openclaw-snapshots/20260405/ui/src/ui/app.ts) | Web UI main component |
| [`ui/src/ui/gateway.ts`](../openclaw-snapshots/20260405/ui/src/ui/gateway.ts) | Web UI gateway client |
| [`ui/src/ui/views/`](../openclaw-snapshots/20260405/ui/src/ui/views/) | Page/tab components |
| [`src/terminal/palette.ts`](../openclaw-snapshots/20260405/src/terminal/palette.ts) | ANSI color palette |
| [`src/terminal/progress.ts`](../openclaw-snapshots/20260405/src/terminal/progress.ts) | Progress spinners |
