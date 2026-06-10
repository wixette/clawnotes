# Yuanbao

## Overview

Tencent Yuanbao is Tencent's AI assistant platform. The OpenClaw channel plugin connects Yuanbao bots to OpenClaw over WebSocket so they can interact with users through direct messages and group chats. Status: production-ready. Requires OpenClaw 2026.4.10 or above.

## Library

WebSocket connection to Tencent Yuanbao platform. Built-in bundled plugin; no separate install required.

## Authentication

- **App Key + App Secret**: from Yuanbao app (create a robot in application settings)
- **Token format**: `appKey:appSecret` (colon-separated)
- Config: `channels.yuanbao.accounts.<id>.appKey` + `channels.yuanbao.accounts.<id>.appSecret`
- Alternatively, a pre-signed token via `channels.yuanbao.accounts.<id>.token`

## Quick Setup

```bash
openclaw channels add --channel yuanbao --token "appKey:appSecret"
openclaw gateway restart
```

Interactive wizard:

```bash
openclaw channels login --channel yuanbao
```

## Message Types

### Receive
- Text, images, files, audio/voice, video, stickers/custom emoji, custom elements (link cards)

### Send
- Text (with markdown support), images, files, audio, video, stickers
- Quote replies (`replyToMode`): `"off"`, `"first"` (default), `"all"`
- No thread replies (not supported by platform)

## Access Control

### Direct Messages

`channels.yuanbao.dm.policy`:
- `"pairing"` — unknown users receive a pairing code; approve via CLI
- `"allowlist"` — only users listed in `allowFrom` can chat
- `"open"` (default) — allow all users
- `"disabled"` — disable all DMs

```bash
openclaw pairing list yuanbao
openclaw pairing approve yuanbao <CODE>
```

### Group Chats

`channels.yuanbao.requireMention` (default: `true`). Replying to the bot's message counts as an implicit mention.

## Rate Limiting / Message Limits

- `maxChars`: max characters per message (default: 3000)
- `mediaMaxMb`: media upload/download limit (default: 20 MB)
- `overflowPolicy`: `"split"` (default) or `"stop"` when message exceeds limit

## Connection Management

WebSocket only. No long-polling or webhook mode.

## Key Config

```yaml
channels.yuanbao:
  enabled: true
  defaultAccount: "default"
  dm:
    policy: "open"
    allowFrom: []
  requireMention: true
  outboundQueueStrategy: "merge-text"   # or "immediate"
  minChars: 2800
  maxChars: 3000
  idleMs: 5000
  mediaMaxMb: 20
  historyLimit: 100
  disableBlockStreaming: false
  replyToMode: "first"                  # "off" | "first" | "all"
  markdownHintEnabled: true
  fallbackReply: "暂时无法解答，你可以换个问题问问我哦"
  debugBotIds: []
```

## Multi-Account

```json5
{
  channels: {
    yuanbao: {
      defaultAccount: "main",
      accounts: {
        main: {
          appKey: "key_xxx",
          appSecret: "secret_xxx",
          name: "Primary bot",
        },
        backup: {
          appKey: "key_yyy",
          appSecret: "secret_yyy",
          name: "Backup bot",
          enabled: false,
        },
      },
    },
  },
}
```

## Multi-Agent Routing

```json5
{
  bindings: [
    {
      agentId: "agent-a",
      match: {
        channel: "yuanbao",
        peer: { kind: "direct", id: "user_xxx" },
      },
    },
    {
      agentId: "agent-b",
      match: {
        channel: "yuanbao",
        peer: { kind: "group", id: "group_zzz" },
      },
    },
  ],
}
```

## Built-in Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/status` | Show bot status |
| `/new` | Start a new session |
| `/stop` | Stop the current run |
| `/restart` | Restart OpenClaw |
| `/compact` | Compact the session context |

Yuanbao supports native slash-command menus; commands are synced to the platform automatically on gateway start.

## Platform Quirks

- Group history context: `historyLimit` (default: 100) non-mention group messages are included as context for the next mentioned turn
- Streaming: block-level streaming enabled by default (`disableBlockStreaming: false`); set `true` to send complete reply in one message
- Markdown hint injection: enabled by default to prevent AI from wrapping entire replies in code blocks
- `outboundQueueStrategy: "merge-text"` buffers output until `minChars` or `idleMs` timeout; `"immediate"` sends each chunk as received

## Troubleshooting

- **Bot does not respond in group chats**: ensure bot is added to the group; ensure @mention is used (required by default)
- **Bot does not receive messages**: verify `appKey` and `appSecret`; check gateway is running; check logs with `openclaw logs --follow`
- **Bot sends empty or fallback replies**: check model is returning valid content; customize fallback via `channels.yuanbao.fallbackReply`
- **App Secret leaked**: reset in Yuanbao app, update config, restart gateway
