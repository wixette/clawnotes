# iMessage / BlueBubbles

## Library

**BlueBubbles Server** — macOS app providing HTTP REST API (`/api/v1/*`) for iMessage access. Alternative: legacy `imsg` CLI tool (less maintained).

Requires macOS machine with iMessage access.

## Authentication

Password-based: BlueBubbles server protected by password parameter (plaintext, stored as secret input). No OAuth/token. Timing-safe comparison (`timingSafeEqual`) for password verification.

This is a **user's own account** channel — the agent sends messages as the user's iMessage account.

**Private API gating**: some features (reactions, effects, new chat creation) require Private API enabled on BlueBubbles server. Status cached after first probe.

## Message Types

| Type | Inbound | Outbound |
|------|---------|----------|
| Text | Yes (markdown stripped) | Yes |
| Images | Yes | Yes |
| Video | Yes | Yes |
| Audio | Yes (MP3, CAF) | Yes |
| Attachments | Yes | Yes |
| Reactions/Tapbacks | Yes (6 types + emoji) | Yes (requires Private API) |
| Message Effects | No | Yes (requires Private API) |
| Stickers | Yes (via balloonBundleId) | No |
| Read Receipts | Yes | Yes |
| Typing Indicators | Yes | Yes |

Tapback types: `love`, `like`, `dislike`, `laugh`, `emphasize`, `question`. Also supports emoji aliases.

Message effects: Apple's bubble/screen effects (e.g., `slam`, `balloons`, `confetti`).

Text chunk limit: 4000 characters (configurable).

## Media Handling

- **Inbound**: downloaded via `/api/v1/attachment/{guid}/download`. Size limit: 8 MB default. Content-type preserved. CAF audio may require conversion.
- **Outbound**: via `/api/v1/message/attach` (multipart form data). Max 16 MB default. Filename sanitization (CWE-93 prevention).
- **Message debouncer**: collects rapid text-only messages and sends as combined message

## Rate Limiting

No built-in rate limit. Relevant controls:
- Webhook in-flight limiter prevents concurrent overload
- Message debouncer: configurable window per conversation
- Request timeout: 10s default for REST calls

## Group / DM Support

- **Chat GUID format**: `service;(+|-);identifier` — `+` for group, `-` for DM
- **Services**: `iMessage`, `SMS`, etc.
- **Group metadata**: name, avatar, member list
- **Per-group config**: `requireMention`, tool policies
- **DM policy**: `"pairing"` | `"open"`
- **Group policy**: `"open"` | `"disabled"` | `"allowlist"`

## Connection Management

Webhook-based: BlueBubbles pushes JSON to configured webhook path. Token in header (`x-guid`, `x-password`, `authorization`). Health check via `/api/v1/server/info`.

Chat discovery: query `/api/v1/chat/query` to find chat by handle/ID/identifier (paginated in batches of 500).

## Key Config

```yaml
channels.imessage:
  serverUrl: "http://localhost:1234"
  password: "..."
  webhookPath: null
  sendReadReceipts: true
  includeAttachments: true
  dmPolicy: "pairing"
  groupPolicy: "open"
  mediaMaxMb: 16
  textChunkLimit: 4000
  groups:
    "iMessage;+;chat123":
      requireMention: true
  actions:
    reactions: true
    edit: false
    unsend: false
    sendWithEffect: true
    sendAttachment: true
```

## Platform Quirks

- **Chat GUID format**: `service;(+|-);identifier` requires parsing for DM vs group detection
- **Handle vs Chat ID vs Identifier**: BlueBubbles supports multiple targeting methods; falls back through them
- **Private API requirement**: reactions, effects, new chat creation all require it; operations fail gracefully if disabled
- **Markdown stripping**: text stripped of markdown before sending (Apple doesn't support rich text via API)
- **Reply threading**: uses temporary GUID + message GUID + part index
- **Attachment download caching**: avoids re-downloading same attachment twice
- **Outbound message tracking**: short ID mapping to avoid echoing own sent messages
- **Self-chat cache**: recognizes messages from self to prevent bot self-reply loops
- **macOS only**: requires BlueBubbles server running on a Mac with iMessage access
