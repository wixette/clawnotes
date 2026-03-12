# Discord

## Library

**Carbon** (`@buape/carbon`) — Discord API v10 REST + Gateway wrapper. Provides high-level abstractions for gateway management, message handling, and API calls.

## Authentication

Bot token, resolved from:
- Environment variable `DISCORD_BOT_TOKEN` (default account)
- Config: `channels.discord.token` or `channels.discord.accounts.{accountId}.token`

Token format: `base64(user_id).timestamp.hmac` — application ID extracted by base64-decoding first segment. All requests use `Authorization: Bot {token}` header.

**Intents** (configured via `resolveDiscordGatewayIntents()`):
- Default: Guilds, GuildMessages, MessageContent, DirectMessages, GuildMessageReactions, DirectMessageReactions, GuildVoiceStates
- Privileged (require Developer Portal opt-in): GuildPresences, GuildMembers

**Gateway**: Carbon's `GatewayPlugin` with `reconnect: { maxAttempts: 50 }`, `autoInteractions: true`. Optional proxy via `HttpsProxyAgent`/`ProxyAgent`.

## Message Types

**Inbound**: text, attachments, embeds, reactions, stickers, message replies, forwarded messages (`messageSnapshots`), voice messages, thread messages.

**Outbound**: plain text (chunked at 2000 chars / 17 lines soft limit), rich embeds, components (buttons, select menus, modals, media galleries), file attachments (multipart form-data), reactions (unicode or custom `<name:id>`), stickers (up to 3), polls (up to 10 answers, max 32 days), voice messages (OGG/Opus with waveform metadata), webhook messages (for thread-bound delivery), silent messages (flag `1 << 12`).

## Media Handling

- **Inbound**: Discord CDN URLs from `message.attachments[]` (`url`, `content_type`, `size`, `name`)
- **Outbound**: files as form-data with `MessagePayloadFile`
- **CDN allowlist**: `cdn.discordapp.com`, `media.discordapp.net`, `*.slack-files.com` + wildcard variants
- **Size limits**: default 8 MB (`mediaMaxMb`), emoji 256 KB, sticker 512 KB
- **Voice messages**: OGG/Opus, duration + waveform (256 samples, base64-encoded). Flag: `1 << 13`.

## Rate Limiting

- HTTP 429 → automatic retry with exponential backoff. `Retry-After` header respected.
- Default: 3 attempts, 500ms–30s delay, 0.1 jitter
- Per-account retry config override available
- Event queue backpressure: 10000 max queued events, 50 max concurrent

## Guild / Channel / Thread / DM Support

**Guilds**: per-guild config with per-channel overrides. Group policy: `"open"` | `"allowlist"` | `"disabled"`.

**Channel types**: regular text, forum (require thread creation), media, announcement.

**Threads**: auto-resolution of parent channel info. Thread starter caching (5 min TTL, 500 entries). `autoThread: true` creates thread per message. Thread binding with `/focus` command support. Forum/media thread creation with applied tags.

**DMs**: per-user config. Policy: `"open"`, `"pairing"`, `"allowlist"`, `"disabled"`. Group DM opt-in.

## Slash Commands & Interactions

- Registered via Carbon's `Command` class with autocomplete support
- **Interactive components**: buttons (primary/secondary/success/danger/link), select menus, modals with text inputs
- Custom ID format: `occomp:{data}` for components, `ocmodal:{data}` for modals
- Component allowlists for user access control
- Default: ephemeral slash command replies

## Key Config

```yaml
channels.discord.accounts.{accountId}:
  token: "..."
  name: "My Bot"
  proxy: null
  groupPolicy: "allowlist"
  dmPolicy: "pairing"
  textChunkLimit: 2000
  maxLinesPerMessage: 17
  mediaMaxMb: 8
  historyLimit: 20
  streaming: "off"          # off | partial | block | progress
  commands: "auto"          # true | false | auto
  slashCommand:
    ephemeral: true
  intents:
    presence: false
    guildMembers: false
  voice:
    enabled: true
    daveEncryption: true
  agentComponents: true
  autoPresence: null
  eventQueue:
    listenerTimeout: 120    # seconds
    maxQueueSize: 10000
    maxConcurrency: 50

guilds:
  "123456789":
    channels:
      "987654321":
        requireMention: true
        allowFrom: [...]
```

## Platform Quirks

- **Webhook messages for threads**: uses webhooks to post in threads with custom avatars
- **Forum/media channels**: cannot post directly; must create thread first
- **Thread starter caching**: 5-min TTL, 500-entry LRU
- **Voice message waveform**: 256 amplitude samples (0–255), base64-encoded
- **dangerouslyAllowNameMatching**: by default, allowlists match IDs only; flag enables name/tag/slug matching
- **Presence**: auto-updates based on runtime health/quota state
- **Ack reactions**: configurable scope (group-mentions, group-all, direct, all, off)
