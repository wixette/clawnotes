# Nextcloud Talk

## Library

**REST API via fetch()** — Nextcloud OCS API v2.0. Endpoint: `/ocs/v2.php/apps/spreed/api/v1/bot/{roomToken}/message`. Activity Streams 2.0 JSON payload format.

## Authentication

- **Shared secret**: bot secret from `occ talk:bot:install` output
- **Sources**: config `botSecret`, file `botSecretFile`, env `NEXTCLOUD_TALK_BOT_SECRET`
- **Signature**: HMAC-SHA256 over `random + messageBody` (bitwise constant-time comparison)
- **Backend validation**: optional `X-Nextcloud-Talk-Backend` header check against allowlist
- **API auth**: optional separate user/password for room type detection

## Message Types

- Text (plain or markdown)
- Reply-to specific message ID
- Mentions
- Reactions
- Media as markdown links
- Markdown tables (custom conversion, configurable mode: `"length"` or `"newline"`)
- HTML formatting (depending on Nextcloud config)
- Block streaming enabled

## Media Handling

- Media sent as markdown links (`[label](url)`)
- Upload via `resolveOutboundMediaUrls()`
- Configurable `mediaMaxMb`
- No direct file upload; uses markdown-style links

## Rate Limiting

No built-in rate limiter. Relies on Nextcloud instance-level limits.

## Room / DM Support

- **Both**: `chatTypes: ["direct", "group"]`
- **DM policy**: `"pairing"` (default) with allowlist
- **Group policy**: `"allowlist"` (default), supports `"open"`
- **Room detection**: resolves via optional API credentials to distinguish DM vs group
- **Per-room config**: `rooms` config field with `requireMention`, `tools`, `skills`, `enabled`, `allowFrom`, `systemPrompt`
- **Mention requirement**: `requireMention` (default true) for groups

## Connection Management

- **Own webhook server**: HTTP on port 8788 default, bind `0.0.0.0`
- **Health endpoint**: `/healthz` for readiness checks
- **Replay guard**: prevents duplicate processing (10-min window, 10K-entry cache)
- **Graceful shutdown**: stops server on account disable

## Key Config

```yaml
channels.nextcloud-talk:
  baseUrl: "https://cloud.example.com"
  botSecret: "..."
  apiUser: null               # optional, for room type detection
  apiPassword: null
  webhookPort: 8788
  webhookHost: "0.0.0.0"
  webhookPath: "/nextcloud-talk-webhook"
  webhookPublicUrl: null      # for reverse proxy
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  textChunkLimit: 4000
  chunkMode: "length"
  historyLimit: 20
  rooms:
    "room-token":
      requireMention: true
      tools: { allow: [], deny: [] }
      skills: []
      enabled: true
```

## Platform Quirks

- **Signature verification**: signs over message body only, not full JSON envelope
- **Room vs DM detection**: requires optional API credentials; falls back to payload hint
- **Activity Streams format**: rigid format; only "Create" events processed
- **Message text field**: `object.content` with fallback to `object.name`
- **Replay attack prevention**: tracks by signature + random for 10 minutes
- **Backend allowlist**: restricts to specific Nextcloud instances
- **Per-room skills**: can scope available skills by room
- **Block streaming coalesce**: merges multiple streamed blocks into single message
