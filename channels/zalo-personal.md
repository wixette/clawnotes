# Zalo Personal (User Account)

## Library

**zca-js** — Zalo Client API wrapper for user account login. Custom typed wrapper in `zca-client.ts`.

## Authentication

- **QR code login** (primary): `loginQR()` with callback. QR events: Generated → Expired → Scanned → Declined → GotLoginInfo.
- **Credentials-based**: `login(Credentials)` with stored imei/cookie
- **Credential persistence**: `~/.openclaw/credentials/zalouser/` — stores imei, userAgent, language, cookie
- **Multi-profile**: separate credentials per profile
- **QR timeout**: 3 minutes (180 seconds)

This is a **user's own account** channel — the agent sends as the user's Zalo identity.

## Message Types

- Text messages
- Image/photo (with width/height metadata)
- Voice messages
- Link messages
- Attachment messages
- Typing events
- Reactions: HEART, LIKE, HAHA, WOW, CRY, ANGRY, NONE
- Delivery & seen acknowledgments

## Media Handling

- **Inbound**: images, videos, voice, attachments
- **Outbound**: `uploadAttachment()` with Buffer or file path
- **Voice**: TTL-based temporary URLs (`voiceUrl`, `ttl`)
- **Multiple**: attachment upload in single call
- Local root paths configurable: `mediaLocalRoots`

## Rate Limiting

Not explicitly coded. Listener watchdog: 30-second check interval, 35-second max gap. Auto-retry on connection loss.

## Group / DM Support

- **DMs**: `ThreadType.User` (0) — threadId = userId
- **Groups**: `ThreadType.Group` (1) — threadId = groupId
- **Group auto-discovery**: `autoDiscoverChannels` flag
- Per-group config: `allow`, `enabled`, `requireMention`, `tools`
- Group context cached (5-min TTL, 500-entry limit)

## Connection Management

Listener-based WebSocket connection. States: message, error, closed. Watchdog monitors for connection gaps. Auto-restart on close. Member info fetched during group init (chunks of 80).

## Key Config

```yaml
channels.zalouser:
  profile: null
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  historyLimit: 20
  groups:
    "group-123":
      allow: true
      enabled: true
      requireMention: true
      tools: { allow: [], deny: [] }
  messagePrefix: null
  responsePrefix: null
```

## Platform Quirks

- **Credentials format**: imei, userAgent, language, cookie (JSON serializable)
- **Group member fetch**: chunks at 80 members max
- **Message type**: numeric enum
- **Emoji reactions**: icon field (icon object or string)
- **Profile-based isolation**: separate API instances per profile
- **Member list**: `currentMems[]` with id, dName, zaloName, avatar
