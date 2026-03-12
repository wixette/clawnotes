# IRC

## Library

**Custom RFC 1459 implementation** using Node.js `net` (TCP) and `tls` (TLS/SSL) modules. No external IRC library — hand-built for fine-grained control. Includes built-in NickServ IDENTIFY/REGISTER support.

## Authentication

- **Server password**: optional per-connection (for password-protected servers)
- **NickServ**: three modes: disabled, IDENTIFY-only, REGISTER+IDENTIFY. Service name configurable (default "NickServ"). Password from env `IRC_PASSWORD` → passwordFile → config.
- **Connection**: Nick + username + realname sent on CONNECT, then server password, then NickServ commands

## Message Types

Text only. Private messages (PRIVMSG) to users or channels. Custom `[reply:messageId]` suffix notation (OpenClaw-specific, not native IRC).

**No support for**: images, video, audio, reactions, threads, rich formatting. Control characters (0x00–0x1F, 0x7F) stripped to prevent formatting attacks. Markdown tables converted to plain text.

Text chunk limit: 350 characters (configurable), smart line-break splitting.

## Media Handling

None. Media URLs included as plain-text links in messages. No automatic download of media URLs.

## Rate Limiting

None explicit. Message chunking (350-char max) sent sequentially. Connect timeout: 15 seconds.

## Channel / DM Support

- **Channels**: names starting with `#` or `&`
- **DMs**: direct messages to nicks
- **DM policy**: `"open"` | `"allowlist"` | `"pairing"` | `"disabled"`
- **Group policy**: `"open"` | `"allowlist"` | `"disabled"`

**Allowlist matching** (priority order):
1. `nick!user@host` (full identity, preferred)
2. `nick!user` (without host)
3. `nick@host` (without user)
4. `nick` (name-only — requires `dangerouslyAllowNameMatching=true`)

Nicks are case-insensitive. Per-channel config: `requireMention`, `tools`, `toolsBySender` (per-nick tool access), `skills`, `systemPrompt`.

## Connection Management

Persistent TCP/TLS connection per account. Automatic channel join on startup from `channels` config array. Graceful shutdown via `QUIT` with optional reason. Line-by-line RFC 1459 parsing with event handlers: `onPrivmsg`, `onNotice`, `onError`, `onLine`.

No built-in auto-reconnect; relies on monitor lifecycle management.

## Key Config

```yaml
channels.irc.accounts.{accountId}:
  host: "irc.example.com"
  port: 6697
  tls: true
  nick: "mybot"
  username: "mybot"
  realname: "OpenClaw Bot"
  password: null
  nickserv:
    enabled: false
    service: "NickServ"
    password: null
    register: false
    registerEmail: null
  dmPolicy: "open"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  channels: ["#general"]
  mentionPatterns: []
  historyLimit: 20
  textChunkLimit: 350
  chunkMode: "length"
  dangerouslyAllowNameMatching: false
  groups:
    "#channel":
      requireMention: true
      tools: { allow: [], deny: [] }
      toolsBySender: {}
```

## Platform Quirks

- **Nick collision**: automatic fallback nick (`nick_` suffix), retries up to twice
- **Control character filtering**: removes IRC color codes, bold, underline
- **No streaming**: responses coalesced and sent as complete chunks
- **Case insensitivity**: channel/nick names case-insensitive; config preserves case
- **Reply convention**: custom `[reply:messageId]` suffix — OpenClaw-specific
- **NickServ quirks**: IDENTIFY sent immediately after connect (before JOIN); REGISTER requires email
- **Text sanitization**: literal escape sequences decoded (`\r`, `\n`, `\t`, `\xHH`, `\uHHHH`), then control chars stripped
- **Per-nick tool access**: `toolsBySender` allows per-user tool policies within a channel
