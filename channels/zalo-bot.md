# Zalo Bot

## Library

Custom REST client against official **Zalo Bot API** (`https://bot-api.zaloplatforms.com`). No external SDK.

## Authentication

- **Bot token**: from Zalo Bot Creator platform
- **Sources**: config `botToken`, env `ZALO_BOT_TOKEN`, file `tokenFile`
- **Webhook secret**: 8–256 characters for webhook verification

## Message Types

- Text messages (max 2000 characters per message)
- Photo/image messages with optional caption
- Stickers (inbound only)
- Chat action typing indicators
- Delivery/read status events

No reactions, no threads, no rich formatting.

## Media Handling

- **Inbound**: photos, images, stickers
- **Outbound**: photos with captions via `sendPhoto` API
- **Default max**: 5 MB (`mediaMaxMb`)

## Rate Limiting

No explicit implementation. Relies on Zalo API's native rate limiting (error code based). Long-polling timeout: 30 seconds.

## Group / DM Support

- **DMs**: `chat_type: "PRIVATE"`
- **Groups**: `chat_type: "GROUP"` — always requires @mention
- No threading support

## Connection Management

- **Webhook** (push): requires HTTPS, path configurable, secret token verification
- **Long-polling** (pull): 30-second timeout, development/testing oriented
- Graceful disconnect via abort controller. Webhook cleanup timeout: 5 seconds.

## Key Config

```yaml
channels.zalo:
  botToken: "..."
  webhookUrl: null
  webhookSecret: null
  webhookPath: null
  mediaMaxMb: 5
  dmPolicy: "pairing"
  groupPolicy: "open"
  allowFrom: []
  groupAllowFrom: []
  proxy: null
```

## Platform Quirks

- Single update per polling call (unlike Telegram)
- Photo is string URL, not separate object
- Error code 408 = polling timeout (not a real error)
- Message ID returned as string in response
- Numeric chat IDs
- Requires trimming on token/chatId
- Zalo user ID format: numeric (can have `_suffix` removed)
- Text chunk limit: 2000 characters (hardcoded)
