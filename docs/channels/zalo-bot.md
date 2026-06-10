# Zalo Bot

Status: experimental. DMs are supported. Group support is not available for Marketplace bots (see Capabilities below).

## Library

Custom REST client against official **Zalo Bot API** (`https://bot-api.zaloplatforms.com`). No external SDK. Bundled plugin — normal packaged builds do not need a separate install.

## Authentication

- **Bot token**: from Zalo Bot Creator platform (`https://bot.zaloplatforms.com`)
- **Sources**: config `channels.zalo.accounts.default.botToken`, env `ZALO_BOT_TOKEN`
- **Token format**: `numeric_id:secret`

## Quick Setup

1. Go to [https://bot.zaloplatforms.com](https://bot.zaloplatforms.com) and sign in
2. Create a new bot and copy the full bot token
3. Set the token:
   - Env: `ZALO_BOT_TOKEN=...`
   - Or config: `channels.zalo.accounts.default.botToken: "12345689:abc-xyz"`
4. Restart the gateway

Minimal config:

```json5
{
  channels: {
    zalo: {
      enabled: true,
      accounts: {
        default: {
          botToken: "12345689:abc-xyz",
          dmPolicy: "pairing",
        },
      },
    },
  },
}
```

## Message Types

- Text messages (max 2000 characters per message, chunked automatically)
- Photo/image messages with optional caption
- Stickers (inbound; Marketplace-bot behavior varies — see Capabilities)
- Chat action typing indicators
- Delivery/read status events

No reactions, no threads, no rich formatting.

## Media Handling

- **Inbound**: photos, images, stickers (Marketplace-bot behavior varies)
- **Outbound**: photos with captions via `sendPhoto` API
- **Default max**: 5 MB (`channels.zalo.mediaMaxMb`)

## Rate Limiting

No explicit implementation. Relies on Zalo API's native rate limiting. Long-polling timeout: 30 seconds.

## Access Control (DMs)

`channels.zalo.dmPolicy`: `pairing` (default), `allowlist`, `open`, `disabled`.

- With `pairing`: unknown senders receive a pairing code; messages are ignored until approved (codes expire 1 hour)
- Approve via: `openclaw pairing list zalo` / `openclaw pairing approve zalo <CODE>`
- `channels.zalo.allowFrom` accepts numeric user IDs

## Access Control (Groups)

For **Zalo Bot Creator / Marketplace bots**, group support was not available in practice because the bot cannot be added to a group. The group-related config keys (`groupPolicy`, `groupAllowFrom`) exist in the schema but were not usable for Marketplace bots.

If you use a different Zalo bot surface where groups are available:
- `groupPolicy: "open"` | `"allowlist"` | `"disabled"` (default: `"allowlist"` for safety)
- `groupAllowFrom`: sender ID allowlist; falls back to `allowFrom` when unset

## Connection Management

- **Webhook** (push): requires HTTPS, path configurable, secret token verification (8-256 chars). Header: `X-Bot-Api-Secret-Token`. Events: `Content-Type: application/json`. Duplicate events ignored for short replay window.
- **Long-polling** (pull): 30-second timeout, development/testing oriented. Mutually exclusive with webhook.

## Capabilities (Marketplace Bot)

| Feature | Status |
|---------|--------|
| Direct messages | ✅ Supported |
| Groups | ❌ Not available for Marketplace bots |
| Media (inbound images) | ⚠️ Limited / verify in your environment |
| Media (outbound images) | ⚠️ Not re-tested for Marketplace bots |
| Plain URLs in text | ✅ Supported |
| Link previews | ⚠️ Unreliable for Marketplace bots |
| Reactions | ❌ Not supported |
| Stickers | ⚠️ No agent reply for Marketplace bots |
| Voice notes / audio / video | ⚠️ No agent reply for Marketplace bots |
| File attachments | ⚠️ No agent reply for Marketplace bots |
| Threads | ❌ Not supported |
| Streaming | ⚠️ Blocked (2000 char limit) |

## Key Config

```yaml
channels.zalo:
  enabled: true
  botToken: "..."                # or accounts.default.botToken
  tokenFile: null                # symlinks rejected
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  mediaMaxMb: 5
  webhookUrl: null
  webhookSecret: null            # 8-256 chars
  webhookPath: null
  proxy: null
```

Multi-account uses `channels.zalo.accounts.<id>.*` with per-account tokens, dmPolicy, allowFrom, groupPolicy, groupAllowFrom, webhookUrl, webhookSecret, webhookPath, proxy.

## Delivery Targets

Use chat id as the target:

```bash
openclaw message send --channel zalo --target 123456789 --message "hi"
```

## Platform Quirks

- Single update per polling call (unlike Telegram's batch)
- Photo is string URL, not separate object
- Error code 408 = polling timeout (not a real error)
- Message ID returned as string in response
- Numeric chat IDs; text chunk limit hardcoded at 2000 characters
- Flat top-level keys (`channels.zalo.botToken`, `channels.zalo.dmPolicy`) are a legacy single-account shorthand; prefer `channels.zalo.accounts.<id>.*` for new configs

## Troubleshooting

- **Bot doesn't respond**: check token validity via `openclaw channels status --probe`; verify sender is approved; check logs with `openclaw logs --follow`
- **Webhook not receiving events**: ensure URL uses HTTPS; verify secret is 8-256 chars; confirm gateway HTTP endpoint is reachable; polling and webhook are mutually exclusive
