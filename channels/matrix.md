# Matrix

## Library

**@vector-im/matrix-bot-sdk** (v0.8.0-element.3) — Matrix client library. **@matrix-org/matrix-sdk-crypto-nodejs** (v0.4.0+) for E2EE (native Rust crypto binding, auto-downloaded on first init). **markdown-it** for Markdown → Matrix HTML. **music-metadata** for audio/video duration extraction.

## Authentication

- **Access token** (recommended): pre-generated from homeserver
- **Password** (legacy): username + password, stores token after login
- **Credentials**: `homeserver` (full URL), `userId` (`@bot:matrix.org`), `accessToken`
- **Persistence**: `~/.openclaw/sessions/credentials/matrix/credentials.json` (per-account: `credentials-{accountId}.json`)
- **Env vars**: `MATRIX_HOMESERVER`, `MATRIX_USER_ID`, `MATRIX_ACCESS_TOKEN`, `MATRIX_PASSWORD`

Account type is configurable — can be a bot account or the user's personal account.

## Message Types

- **Text**: `m.room.message` with `m.text` msgtype. Markdown → HTML5 (formatted_body).
- **Media**: images (`m.image`), audio (`m.audio`), video (`m.video`), files (`m.file`), voice messages (`m.audio` + `org.matrix.msc3245.voice`)
- **Reactions**: `m.reaction` events (m.annotation relation)
- **Polls**: `m.poll.start` (MSC3381), `m.poll.response`, `m.poll.end`. Disclosed/undisclosed kinds.
- **Threads**: `m.thread` relations (MSC3856) with fallback replies
- **Mentions**: `m.mentions` array (MSC3952) + `matrix.to` HTML links
- **Read receipts**: `m.receipt` events sent automatically

## Media Handling

- **Upload**: to homeserver media repository. Returns MXC URL: `mxc://homeserver/serverName/mediaId`.
- **Encryption**: if E2EE enabled, media uploaded encrypted with key/file payload
- **Processing**: image dimensions extracted, audio duration parsed via music-metadata, voice detection (`.m4a`, `.webm`, `.ogg`, `.mp3`)
- **Size**: configurable via `mediaMaxMb`

## Rate Limiting

- **Per-room send queue**: 150ms gap between messages per room (`KeyedAsyncQueue`)
- **Text chunk limit**: 4000 characters
- **DM cache TTL**: 30 seconds
- **Member count cache**: 30 seconds per room

## Room / DM Support

**Room types**: direct messages (m.direct), public rooms, private/invite-only rooms.

**DM detection** (cascading): m.direct account data → member count ≤2 → is_direct flag. 30s cache TTL.

**Per-room config**: `rooms[roomId]` or `groups[roomId]` with wildcard `"*"`. Fields: `enabled`, `allow`, `requireMention`, `tools`, `autoReply`, `users`, `skills`, `systemPrompt`.

**Auto-join policy**: `"always"` | `"allowlist"` | `"off"`. Allowlist: room ID/alias list.

**Threading**: `m.thread` relations with `is_falling_back` flag for non-thread clients. Thread-scoped replies.

## Connection Management

- **Client bootstrap**: `MatrixClient` with `SimpleFsStorageProvider` (state/sync) + `RustSdkCryptoStorageProvider` (E2EE)
- **Sync**: initial sync with configurable limit, then continuous long-poll. Grace period startup.
- **Storage**: `~/.openclaw/sessions/matrix/{accountKey}/` root. Separate crypto storage.
- **Encryption prep**: `Crypto.prepare()` called on joined rooms. Native runtime dependency auto-downloaded.
- **Per-account isolation**: separate storage/crypto/credentials

## Key Config

```yaml
channels.matrix:
  homeserver: "https://matrix.org"
  userId: "@bot:matrix.org"
  accessToken: "..."
  encryption: false
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  replyToMode: "off"
  threadReplies: "off"       # off | inbound | always
  mediaMaxMb: 20
  textChunkLimit: 4000
  autoJoin: "off"            # always | allowlist | off
  autoJoinAllowlist: []
  rooms:
    "!abc:matrix.org":
      enabled: true
      requireMention: true
  actions:
    reactions: true
    messages: true
    pins: false
```

## Platform Quirks

- **Mention format**: `m.mentions` with `user_ids` array + matrix.to HTML links (`https://matrix.to/#/@user:server`)
- **Room ID format**: `!xxxxx:homeserver.org`
- **Thread fallback**: includes `is_falling_back` flag for clients without thread support
- **Encrypted media**: file payload instead of URL; client decrypts
- **Voice messages**: dual encoding (`m.audio` + `org.matrix.msc3245.voice`)
- **Poll types**: both `m.poll.start` and legacy `org.matrix.msc3381.poll.start` supported
- **Crypto library download**: auto-downloads native Rust libs if missing on first use
- **Homeserver variability**: supports any Matrix-compliant homeserver (Synapse, Dendrite, Element, etc.)
- **Storage migration**: legacy storage auto-migrated to new paths
