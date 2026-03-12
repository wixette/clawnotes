# Signal

## Library

**signal-cli** — Java-based CLI tool for Signal messaging, run as HTTP daemon with JSON-RPC API. Custom Node.js wrapper around signal-cli's HTTP daemon.

## Authentication

Account-based: each Signal account identified by phone number (E.164 format). signal-cli manages auth internally (phone number + device key on paired device). No token auth.

This is a **user's own account** channel — the agent sends messages as the user's Signal identity.

Config fields: `account` (E.164 phone), `accountUuid` (optional UUID), `httpUrl` (daemon base URL, default `http://127.0.0.1:8080`), `cliPath` (binary path, default `signal-cli`).

**AutoStart**: can spawn signal-cli daemon automatically on startup.

## Message Types

| Type | Inbound | Outbound |
|------|---------|----------|
| Text | Yes (markdown with styles) | Yes (markdown → Signal style ranges) |
| Images | Yes | Yes |
| Video | Yes | Yes |
| Audio | Yes | Yes |
| Attachments | Yes (generic files) | Yes |
| Mentions | Yes (hydrated from metadata) | Yes |
| Quotes/Replies | Yes (via `dataMessage.quote`) | Yes |
| Reactions | Yes (add/remove, emoji) | Yes |

Text formatting: Markdown converted to Signal style ranges (start position, length, style type: bold, italic, strikethrough, monospace, spoiler).

## Media Handling

- **Inbound**: downloaded via `getAttachment` RPC (base64-encoded), stored locally via `saveMediaBuffer()`. Size limit: 8 MB default (`mediaMaxMb`). Skipped if `ignoreAttachments` is true.
- **Outbound**: resolved from URLs or local paths. Sent as `attachments` parameter to RPC call. Max 8 MB default.

## Rate Limiting

No built-in rate limit. SSE stream uses exponential backoff for reconnection (initial 1s, max 10s, factor 2, jitter 0.2).

## Group / DM Support

- **Groups**: identified by `groupId` (base64-encoded binary). Full metadata: name, avatar, member list.
- **Access control**: `groupPolicy` (`"open"` | `"disabled"` | `"allowlist"`), `groupAllowFrom` (UUIDs/phone numbers). Fallback to `allowFrom` if no specific group allowlist.
- **DM policy**: `"pairing"` | `"open"`

## Connection Management

- **SSE stream**: primary connection via `/api/v1/events` endpoint
- **Reconnect**: exponential backoff when stream ends
- **Daemon lifecycle**: spawned as child process with stdio pipes. Graceful shutdown via SIGTERM. Auto-restart on unexpected exit.
- **Health check**: `signalCheck()` probes daemon availability
- **Startup wait**: configurable timeout (default 30s, max 120s)

## Key Config

```yaml
channels.signal:
  enabled: true
  account: "+1234567890"
  httpUrl: "http://127.0.0.1:8080"
  cliPath: "signal-cli"
  autoStart: false
  startupTimeoutMs: 30000
  receiveMode: "on-start"    # on-start | manual
  ignoreAttachments: false
  ignoreStories: false
  sendReadReceipts: false
  dmPolicy: "pairing"
  allowFrom: []              # E.164 or UUID
  groupPolicy: "open"
  groupAllowFrom: []
  mediaMaxMb: 8
  historyLimit: 20
  reactionNotifications: "off"   # off | own | allowlist
  blockStreaming: false
```

## Platform Quirks

- **UUID vs Phone**: messages can come from either; must normalize both
- **Sync messages**: filtered out (`syncMessage`) to prevent self-reply loops
- **Object Replacement Character**: mentions encoded as U+FFFC, hydrated from mention metadata
- **Timestamp as message ID**: uses envelope timestamp
- **Group ID format**: base64-encoded binary data
- **Receive modes**: `on-start` (fetch messages on daemon startup) vs `manual` (streaming only)
- **Read receipts via daemon**: sent through daemon if `autoStart: true` and `sendReadReceipts: true`
