# Synology Chat

## Library

**Native HTTP/HTTPS** — Node.js `http`/`https` modules directly. Form-urlencoded payloads. No external SDKs.

## Authentication

- **Token-based**: single shared secret per account
- **Sources**: config `token`, env `SYNOLOGY_CHAT_TOKEN`
- **Validation**: constant-time HMAC-SHA256 comparison (prevents timing attacks)

## Message Types

- **Text only**: no markdown, no rich formatting
- **File URLs**: can attach files via URL (NAS downloads, max 32 MB)
- **Link syntax**: `<URL|display text>`
- No buttons, cards, interactive elements, or message editing
- Trigger word stripping, prompt injection filtering, truncation to 4000 chars

## Media Handling

- **Outbound**: `sendFileUrl()` sends URL to NAS (NAS downloads and attaches)
- **Inbound**: cannot receive files from webhook
- **Limit**: implicit 32 MB (NAS limitation)

## Rate Limiting

**Fixed window rate limiter**: per-user, per-minute.
- Default: 30 requests/minute per user
- Window: 60 seconds fixed
- Max tracked users: 5000 per account
- Cache TTL: 5 minutes for user list
- 429 Too Many Requests when exceeded
- **Internal send interval**: 500ms minimum between sends (hardcoded)
- **Retry**: 3 attempts with exponential backoff (300ms base)

## DM Support

**DM only** — `chatTypes: ["direct"]`. No group support, no threads, no reactions, no edit/unsend.

## Connection Management

Webhook-based (passive). Registers webhook path (default `/webhook/synology`). ACKs immediately (204 No Content), delivers async (120s timeout). Route collision handling: deregisters stale routes before re-registering.

## Key Config

```yaml
channels.synology:
  token: "..."
  incomingUrl: "..."          # Synology Chat incoming webhook URL
  nasHost: "localhost"
  webhookPath: "/webhook/synology"
  dmPolicy: "allowlist"
  allowedUserIds: []
  rateLimitPerMinute: 30
  botName: "OpenClaw"
  allowInsecureSsl: false     # for self-signed certs
  enabled: true
```

## Platform Quirks

- **User ID mismatch**: webhook sends per-integration user_id, but Chat API requires global Chat API user_id. Resolution: `resolveChatUserId()` fetches user list via `user_list` API and matches by nickname. Cached 5-min TTL. Falls back to webhook user_id.
- **Self-signed certificates**: common on local NAS; `allowInsecureSsl: true`
- **Form-urlencoded**: both incoming and outgoing payloads
- **Min send interval**: 500ms hardcoded between sends
- **Async delivery**: ACKs webhook immediately, delivers response asynchronously
