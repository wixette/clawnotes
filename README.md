# clawnotes

Tech notes about the [OpenClaw](https://github.com/openclaw/openclaw) codebase — an open-source personal AI assistant gateway.

**[简体中文版](README.zh-CN.md)**

## Documentation

**[docs/](docs/)** — All tech notes, organized by subsystem.

| Doc | Covers |
|-----|--------|
| [System Flow](docs/system-flow.md) | End-to-end message lifecycle diagram (Mermaid) |
| [Overview](docs/) | Codebase structure, terminology, key architectural patterns |
| [Agents](docs/agents/) | Agent config, lifecycle, tools, model routing, sessions/memory, skills, sandbox, Pi extensions |
| [Channels](docs/channels/) | 20+ messaging platform integrations |
| [Gateway Channels](docs/gateway-channels.md) | Gateway ↔ channel architecture, bot vs user account modes |
| [Gateway Internals](docs/gateway-internals.md) | WebSocket server, wire protocol, auth, connection management |
| [CLI & UI](docs/cli-ui.md) | CLI commands, TUI, web control UI, RPC API surface |
| [Content Processing](docs/content-processing.md) | Media pipeline, image/audio/PDF, TTS/STT, markdown rendering |
| [Auto-Reply](docs/auto-reply.md) | Message queuing, broadcast groups, 300+ slash commands |
| [Plugins](docs/plugins.md) | Plugin discovery, 24-hook system, SDK |
| [ACP](docs/acp.md) | Agent Control Protocol, inter-agent communication |
| [Infrastructure](docs/infra.md) | Exec approvals, outbound messaging, SSRF prevention, updates |
| [Secrets & Security](docs/secrets-security.md) | Credential management, crypto, prompt injection prevention |
| [Browser Automation](docs/browser-automation.md) | Playwright integration, authenticated browsing |

## Source Snapshots

**[openclaw-snapshots/](openclaw-snapshots/)** — Read-only source snapshots for reference.

| Snapshot | Date |
|----------|------|
| [20260312](openclaw-snapshots/20260312/) | 2026-03-12 |
