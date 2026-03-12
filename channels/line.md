# LINE

## Library

**@line/bot-sdk** — LINE Messaging API SDK. Components: `MessagingApiClient` (standard messaging), `MessagingApiBlobClient` (media downloads). Rich message types: FlexMessage, TemplateMessage, QuickReply.

## Authentication

- **Channel Access Token**: long-lived credential for API calls
- **Channel Secret**: HMAC-SHA256 signature validation for webhooks

Token resolution (per account): account config → token file → base config → env var `LINE_CHANNEL_ACCESS_TOKEN`. Same pattern for secret. Webhook signature validated via `X-Line-Signature` header (constant-time comparison).

## Message Types

| Type | Inbound | Outbound |
|------|---------|----------|
| Text | Yes | Yes (5000 char limit) |
| Images | Yes (JPEG, PNG, GIF, WebP) | Yes (original + preview URLs) |
| Video | Yes (MP4) | Yes (with preview image) |
| Audio | Yes (M4A) | Yes |
| Stickers | Yes (ID + package) | Yes |
| Location | Yes (lat/lng) | Yes (title, address, lat, lng) |
| Flex Messages | No | Yes (JSON bubble/carousel) |
| Template Messages | No | Yes (confirm, buttons, carousel) |
| Quick Replies | No | Yes (up to 13 buttons) |

Template limits: confirm text 240 chars, button title 40 chars, button text 60–160 chars, carousel 5 columns max, 4 actions per buttons/carousel column.

Markdown tables → Flex bubble conversion. `altText` limit: 400 characters.

## Media Handling

- **Download**: streamed via `MessagingApiBlobClient.getMessageContent()`, chunked with size validation. Default max 10 MB.
- **Content-type detection**: magic byte analysis (JPEG, PNG, GIF, WebP, MP4, M4A with ftyp box/major brand)
- **Storage**: random temp file paths (prevents directory traversal), auto extension from MIME type
- **Upload**: provided as URLs in outbound messages (no direct upload; uses pre-hosted URLs)

## Rate Limiting

No explicit per-message rate limiting. Webhook replay protection: 10-minute window, max 4096 cache entries, 1-second prune interval. Loading animation keepalive: 18-second intervals with 20-second display.

## Group / DM Support

- **DM**: `source.type === "user"` (userId)
- **Groups**: `source.type === "group"` (userId + groupId)
- **Rooms**: `source.type === "room"` (shared spaces like LINE Communities)
- **DM policy**: `"open"` | `"allowlist"` | `"pairing"` | `"disabled"`
- **Group policy**: `"open"` | `"allowlist"` | `"disabled"`
- Per-group config: `allowFrom`, `requireMention`, `systemPrompt`, `skills`
- **No reactions, no threads**

## Connection Management

Entirely webhook-based (push, no polling). Webhook handler with signature validation. Configurable path (default `/line/webhook`).

**Reply token**: one-time, valid ~1 minute. Used for `replyMessage` API. If reply fails, auto-fallback to `pushMessage` (proactive, no token needed).

**Loading animation**: non-blocking keep-alive shown while processing (helps UX on slow AI responses).

## Key Config

```yaml
channels.line:
  channelAccessToken: "..."
  channelSecret: "..."
  enabled: true
  webhookPath: "/line/webhook"
  mediaMaxMb: 10
  dmPolicy: "open"
  groupPolicy: "allowlist"
  allowFrom: []
  groupAllowFrom: []
  groups:
    "C1234567890":
      enabled: true
      requireMention: true
      allowFrom: []
      systemPrompt: null
      skills: []
```

## Platform Quirks

- **Reply token expiry**: one-time use, ~1 minute window; auto-fallback to push if expired
- **Webhook verification**: empty events array `POST {"events":[]}` → returns 200 immediately
- **Block streaming**: responses not streamed; delivered as complete blocks
- **User display name caching**: 5-minute TTL to avoid repeated API calls
- **Markdown → Flex**: tables converted to Flex bubbles; links preserved; code blocks detected
- **Multi-account**: per-account tokens, secrets, and group configs
