# WhatsApp

## Library

**Baileys** (`@whiskeysockets/baileys`) — WhatsApp Web multi-device client. Creates multi-file auth state for credential management.

## Authentication

QR code scanning — user pairs via WhatsApp → Linked Devices. Credentials stored in `creds.json` with multi-file auth state under `~/.openclaw/credentials/`. Supports credential backup/restore on abrupt restarts. Status code 515 triggers restart pairing. Logged-out detection clears cached session and requires re-login.

This is a **user's own account** channel — the agent sends messages as the user's phone number.

## Message Types

| Type | Inbound | Outbound |
|------|---------|----------|
| Text | Yes | Yes |
| Images | Yes | Yes |
| Video | Yes | Yes |
| Audio/voice notes | Yes | Yes (opus codec for PTT) |
| Documents | Yes | Yes |
| Stickers | Yes | Yes (webp) |
| Reactions | Yes | Yes (emoji) |
| Polls | Yes | Yes (up to 12 options) |
| Contacts (vCard) | Yes | No |
| Location | Yes | No |
| Mentions | Yes | Yes (@jid extraction) |
| Quoted replies | Yes | Yes (contextInfo) |

Text chunk limit: 4000 characters (configurable via `textChunkLimit`).

## Media Handling

- Inbound: downloaded via Baileys integration
- Outbound: `loadWebMedia` with remote fetch and local file support
- HEIC→JPEG conversion, PNG optimization with alpha-channel detection, JPEG resizing, GIF playback option
- Document fileName tracking preserved

**Size limits** (configurable per type):

| Type | Default |
|------|---------|
| Image | 6 MB |
| Audio | 16 MB |
| Video | 16 MB |
| Document | 100 MB |
| Account default | 50 MB (`mediaMaxMb`) |

## Rate Limiting

No explicit rate limiting. Relevant throttling:

- **Inbound debouncing**: configurable `debounceMs` window combines rapid messages from same sender
- **Outbound**: `sendComposing` presence update before sending
- **Read receipts**: configurable `sendReadReceipts` (default true)
- **Credential save queue**: prevents concurrent writes

## Group / DM Support

Both fully supported.

- **DM**: E.164 phone as JID (`+1234567890@s.whatsapp.net`)
- **Group**: group JID format (`123@g.us`)
- Group metadata cached (5-min TTL) for subject and participants
- `groupPolicy`: `"disabled"` | `"open"` | `"allowlist"`
- `groupAllowFrom`: sender allowlist per group
- Per-group config: mention requirements, tool policies

## Connection Management

- **Reconnection**: exponential backoff (2s → 30s, factor 1.8, jitter 0.25, max 12 attempts)
- **Heartbeat**: 60s default (configurable `web.heartbeatSeconds`)
- **Health check**: `checkReady()` verifies enabled + auth exists + active listener
- **State tracking**: running, connected, lastConnectedAt, lastDisconnect, reconnectAttempts
- **Lifecycle**: `monitorWebChannel()` handles `connection.update` events; auto-reconnects on disconnect (non-logged-out)

## Key Config

```yaml
channels.whatsapp.accounts.{accountId}:
  enabled: true
  sendReadReceipts: true
  selfChatMode: false        # echo prevention for own messages
  authDir: string            # credential storage override
  allowFrom: ["+1234567890"] # DM allowlist (E.164)
  groupAllowFrom: []         # group sender allowlist
  groupPolicy: "disabled"    # disabled | open | allowlist
  textChunkLimit: 4000
  chunkMode: "length"        # length | newline
  mediaMaxMb: 50
  blockStreaming: false
  ackReaction: null           # auto-react on receipt
  debounceMs: 0              # 0 = disabled
  groups: {}                 # per-group config by JID

web:
  enabled: true
  heartbeatSeconds: 60
  reconnect:
    initialMs: 2000
    maxMs: 30000
    factor: 1.8
    jitter: 0.25
    maxAttempts: 12
```

## Platform Quirks

- **selfChatMode**: when enabled, distinguishes "messages from user" vs "messages from contacts" on the same number
- **Echo detection**: `EchoTracker` maintains set of recently-sent text (max 100 items) to filter inbound echoes; supports combined message keys for debounced batches
- **Presence handling**: `markOnlineOnConnect=false`; manual `sendPresenceUpdate("available")` on connect; `sendPresenceUpdate("composing")` before sending
- **syncFullHistory**: disabled to avoid sync overhead
- **Browser identity**: identifies as `"openclaw cli"` (version-stamped)
- **Status codes**: 515 = restart pairing; `DisconnectReason.loggedOut` = session expired
- **LID mapping**: `resolveJidToE164` via `signalRepository.lidMapping` for participant resolution
