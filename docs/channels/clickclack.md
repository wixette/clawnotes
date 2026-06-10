# ClickClack

## Overview

ClickClack connects OpenClaw to a self-hosted ClickClack workspace through first-class ClickClack bot tokens. Supports independent service bots and user-owned bots; user-owned bots keep an `owner_user_id` and receive only the token scopes granted at creation.

## Library

No external SDK. Uses ClickClack's native bot API with a realtime connection per account.

## Authentication

- **Bot token**: created via `clickclack admin bot create`; prefix `ccb_...`
- **Sources**: config `channels.clickclack.token`, env `CLICKCLACK_BOT_TOKEN`, SecretRef
- **Token scopes**: `bot:read`, `bot:write` (sufficient for agent chat), `bot:admin`

## Quick Setup

Create a bot token:

```bash
clickclack admin bot create \
  --workspace <workspace_id_or_slug> \
  --name "OpenClaw" \
  --handle openclaw \
  --scopes bot:write \
  --plain
```

Add `--owner <user_id>` for a user-owned bot.

Minimal config:

```json5
{
  plugins: {
    entries: {
      clickclack: {
        llm: { allowAgentIdOverride: true },
      },
    },
  },
  channels: {
    clickclack: {
      enabled: true,
      baseUrl: "https://app.clickclack.chat",
      token: { source: "env", provider: "default", id: "CLICKCLACK_BOT_TOKEN" },
      workspace: "default",
      defaultTo: "channel:general",
      agentId: "clickclack-bot",
      replyMode: "model",
    },
  },
}
```

```bash
export CLICKCLACK_BOT_TOKEN="ccb_..."
openclaw gateway
```

## Multiple Accounts

Each account opens its own realtime connection and uses its own bot token.

```json5
{
  channels: {
    clickclack: {
      enabled: true,
      baseUrl: "https://app.clickclack.chat",
      defaultAccount: "service",
      accounts: {
        service: {
          token: { source: "env", provider: "default", id: "CLICKCLACK_SERVICE_BOT_TOKEN" },
          workspace: "default",
          defaultTo: "channel:general",
          agentId: "service-bot",
          replyMode: "model",
        },
        peter: {
          token: { source: "env", provider: "default", id: "CLICKCLACK_PETER_BOT_TOKEN" },
          workspace: "default",
          defaultTo: "dm:usr_...",
          agentId: "peter-bot",
          replyMode: "model",
        },
      },
    },
  },
}
```

`replyMode: "model"` uses `api.runtime.llm.complete` directly for short bot replies. When an account sets `agentId`, the explicit `plugins.entries.clickclack.llm.allowAgentIdOverride` trust bit is required.

## Message Targets

| Format | Description |
|--------|-------------|
| `channel:<name-or-id>` | Workspace channel (bare targets default to `channel:`) |
| `dm:<user_id>` | Direct conversation with a user |
| `thread:<message_id>` | Reply in an existing thread |

```bash
openclaw message send --channel clickclack --target channel:general --message "hello"
openclaw message send --channel clickclack --target dm:usr_123 --message "hello"
openclaw message send --channel clickclack --target thread:msg_123 --message "following up"
```

## Token Scopes

- `bot:read` — read workspace/channel/message/thread/DM/realtime/profile data
- `bot:write` — `bot:read` plus channel messages, thread replies, DMs, and uploads
- `bot:admin` — `bot:write` plus channel creation

Normal agent chat requires `bot:write` only.

## Platform Quirks

- Workspace and token must be on the same ClickClack instance (multi-instance not automatic)
- `agentId` override requires `allowAgentIdOverride: true` in plugin config
- No mention required — the bot receives all messages in channels it's a member of

## Troubleshooting

- `ClickClack is not configured`: set `channels.clickclack.token` or `CLICKCLACK_BOT_TOKEN`
- `workspace not found`: set `workspace` to the workspace id or slug
- No inbound replies: confirm the token has realtime read access and the bot is not replying to its own messages
- Channel sends fail: verify the bot is a member of the workspace and has `bot:write`
