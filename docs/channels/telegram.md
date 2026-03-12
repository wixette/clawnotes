# Telegram

## Library

**Grammy** (v1.41.1) — Telegram Bot API framework for Node.js. Complementary packages: `@grammyjs/runner` (polling management), `@grammyjs/transformer-throttler` (API rate limiting), `@grammyjs/types` (Bot API v7.x types).

## Authentication

Bot token, resolved in priority order:
1. Environment variable `TELEGRAM_BOT_TOKEN` (default account only)
2. Config file: `channels.telegram.tokenFile`
3. Config field: `channels.telegram.botToken`

Multi-account: each account can have its own token; duplicate token detection prevents routing conflicts. Token validated at startup via `bot.init()` (`/getMe` endpoint).

## Connection Modes

### Polling (default)

Long-polling via `getUpdates` with `@grammyjs/runner`.

- Heartbeat: `timeout: 30s` per getUpdates call
- **Stall detection**: watchdog at 90 seconds — forces restart if no getUpdates response
- Graceful stop timeout: 15 seconds
- Restart policy: exponential backoff (2s → 30s max; factor 1.8, jitter 0.25)
- Update offset persistence: tracks `update_id` watermark to prevent reprocessing
- 409 Conflict: automatically clears webhook before polling

### Webhook

Requires `webhookUrl`, `webhookSecret`. HTTP server on `host:port` (default `127.0.0.1:8787`, path `/telegram-webhook`).

- Secret token validation via `X-Telegram-Bot-API-Secret-Token` header
- Payload size limit: 1 MB
- Callback timeout: 10 seconds per update
- Optional TLS certificate (`webhookCertPath`)

## Message Types

**Inbound**: text, photos, video, audio, voice (OGG/OPUS), documents, animations (GIF/WEBM), stickers (static WEBP only; animated/video skipped), video notes, polls, location, contacts, forwarded messages, replied messages, forum/topic messages, reactions.

**Outbound**: HTML-formatted text (4000 char limit, chunked), photos, video, audio, voice, documents, animations, stickers, reactions (emoji for status indicators: ⏳🔧✅❌), inline buttons (`InlineKeyboardMarkup`, max 64 bytes `callback_data` per button), polls (max 10 options), silent messages.

Markdown → Telegram HTML conversion: `<b>`, `<i>`, `<s>`, `<code>`, `<pre>`, `<blockquote>`, `<tg-spoiler>`, `<a href>`.

## Media Handling

- **File IDs**: every inbound media has `file_id` (per-bot unique) and `file_unique_id` (cross-bot stable)
- **Download**: `ctx.getFile()` → HTTP GET from `api.telegram.org/file/bot<TOKEN>/<FILE_PATH>`. 3 retries with exponential backoff (1s → 4s). Max 20 MB (Bot API limit). 30s read timeout.
- **Upload**: wrapped in `InputFile` with bytes + filename. Telegram returns `file_id` for reuse.
- **Sticker caching**: maps `file_unique_id` → `{ fileId, emoji, setName, description, cachedAt }`. Vision LLM generates description on first encounter.
- **SSRF policy**: only trusts `api.telegram.org`

## Rate Limiting

- `@grammyjs/transformer-throttler`: automatic request queueing to respect Telegram limits
- **sendChatAction circuit breaker**: tracks consecutive 401 errors on typing indicators. Exponential backoff (1s → 300s). After 10 consecutive 401s, suspends all `sendChatAction` calls. Rationale: infinite 401 retry loop causes Telegram to **delete the bot account**.
- **Draft stream throttling**: message updates throttled at 250ms minimum for streaming previews

## Group / DM / Forum Support

- **DM**: user 1-on-1
- **Group**: up to ~5000 members
- **Supergroup**: large group with moderation, topics
- **Channel**: broadcast-only (limited)
- **Forum (Topic)**: supergroup with topics; thread-aware replies

Per-group config: `requireMention`, `allowFrom` (user IDs), per-topic overrides.

DM policy: `"pairing"` (default, users approved via `/pair`) or `"block"`.

## Key Config

```yaml
channels.telegram:
  enabled: true
  botToken: "..."
  webhookUrl: null              # null = polling mode
  webhookSecret: null
  webhookPort: 8787
  webhookHost: "127.0.0.1"
  webhookPath: "/telegram-webhook"
  replyToMode: "off"            # off | first | all
  linkPreview: true
  dmPolicy: "pairing"
  historyLimit: 20
  mediaMaxMb: 100
  timeoutSeconds: 30
  proxy: null                   # HTTP proxy URL
  network:
    dnsResultOrder: "ipv4first"
    autoSelectFamily: null
  capabilities:
    inlineButtons: "allowlist"  # off | dm | group | all | allowlist
  reactionLevel: "minimal"     # off | minimal | ack
  commands:
    native: true
    nativeSkills: false
  groups:
    "-123456789":
      requireMention: true
      allowFrom: [456, 789]
  accounts:
    my-bot:
      botToken: "..."
      name: "My Bot"
```

## Platform Quirks

- **Sticker vision caching**: LLM describes sticker images; cached in memory to avoid repeated description
- **409 Conflict**: caused by dual polling sessions; auto-cleared by deleting webhook before poll
- **401 circuit breaker**: prevents Telegram from deleting bot due to rapid 401 retries on sendChatAction
- **Update deduplication**: in-memory dedup (chat_id + message_id hash) + persisted watermark (highest update_id)
- **IPv6 workaround**: `autoSelectFamily` disabled on WSL2 due to IPv6 instability
- **Forum topics**: `message_thread_id` identifies topic; replies stay in same topic
