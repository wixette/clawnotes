# Tlon (Urbit)

## Library

**@tloncorp/api** — Tlon/Urbit API client. Custom HTTP poke API via `urbitFetch` (avoids EventSource conflicts). **@urbit/aura** for scot/da number formatting. Custom SSE client for event streaming.

## Authentication

- **Access code**: 8+ chars, derived from Urbit's auth cookie
- **Ship name**: Urbit address (`~sampel-palnet` format)
- **URL**: base Urbit ship URL (http or https)
- **Session**: cookie-based, automatically obtained via `authenticate()`
- **SSRF protection**: configurable private network allowlist

## Message Types

- DM text messages
- Group channel messages
- Threaded replies (`replyToId` reference)
- **Story format**: complex content structure (images, markdown, blocks)
- Rich content: text + image blocks in stories

## Media Handling

- **Inbound**: image extraction from messages
- **Outbound**: `uploadImageFromUrl()` → uploaded URL
- **Story format**: image blocks with optional captions

## Rate Limiting

No explicit client-side rate limiting. Relies on Urbit's native limits. Async poke operations (fire-and-forget).

## DM / Group Support

- **DMs**: `~ship` format (DM invites from allowlist)
- **Group channels**: `chat/~host/channel-name` (nest path)
- **Threaded replies**: references parent post by ID
- **Auto-discovery**: scans all groups user is member of
- **Group invite allowlist**: security against malicious invites
- **DM auto-accept**: from dmAllowlist
- **Group auto-accept**: configurable
- Per-channel authorization rules: `mode` (restricted/open) + `allowedShips`

## Connection Management

- **SSE** (Server-Sent Events) for event streaming
- **HTTP poke API**: separate from SSE (avoids channel conflicts)
- Authenticate once → get cookie → reuse for pokes
- Graceful cleanup on abort signal
- Settings manager stores runtime channel rules/authorizations

## Key Config

```yaml
channels.tlon:
  ship: "~sampel-palnet"
  url: "https://myship.example.com"
  code: "..."
  allowPrivateNetwork: false
  groupChannels: []
  dmAllowlist: []
  groupInviteAllowlist: []
  autoDiscoverChannels: false
  autoAcceptDmInvites: false
  autoAcceptGroupInvites: false
  ownerShip: null             # for approval requests
  authorization:
    channelRules: {}
  defaultAuthorizedShips: []
```

## Platform Quirks

- **Urbit addresses**: `~sampel-palnet` format (4-char atoms, dash-separated)
- **Nest format**: `chat/~host/channel-name` (space path)
- **Message ID**: `fromShip/scot('ud', timestamp)` generated client-side
- **Timestamp**: Unix ms → Urbit @ud (atomic unsigned decimal)
- **Thread reply**: formatted `replyId` as @ud with dots (required by Tlon)
- **Story content**: complex nested structure (content, author, sent, kind, blob, meta)
- **SSE channel**: auto-generated (`${epoch}-${uuid}`)
- **Poke mark**: `chat-dm-action` or `channel-action-1` depending on target
- **Cookie format**: stored as text; extracted first part before `;`
- **Approval system**: owner ship receives DM/channel/group invite requests
- **Text limit**: 10000 characters
