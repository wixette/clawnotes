# Mattermost

## Library

**ws** (v8.19.0) for WebSocket + REST API v4 endpoints. **zod** for schema validation.

## Authentication

- **Method**: Bearer token (bot token)
- **Sources**: config `botToken`, env `MATTERMOST_BOT_TOKEN` (default account), env `MATTERMOST_URL` for base URL
- **Endpoint**: normalized to `/api/v4` suffix

## Message Types

- Plain text messages
- File attachments (upload then reference by file_id, two-step process)
- Interactive buttons (card/action props)
- Message reactions (emoji names without colons, e.g., "thumbsup")
- Slash commands (native and skill-based)
- Typing indicators (via separate endpoint)

Text chunk limit: 4000 characters (configurable). Chunk mode: `"length"` or `"newline"`.

## Media Handling

- **Upload**: separate endpoint returns file info (ID, name, mime_type, size). File upload separate from message send.
- **Download**: via `loadOutboundMediaFromUrl`
- **Metadata**: cached in post props

## Rate Limiting

No explicit rate limiting in code. Relies on Mattermost server limits. In-flight dedup cache: 5-minute TTL, 2000 max entries.

## Team / Channel / DM Support

- **Teams**: server has multiple teams (team_id required, fetched on startup)
- **Channels**: resolution by ID or name within team
- **DMs**: `createMattermostDirectChannel` (user pair)
- **Threads**: root ID tracking for threaded replies
- **Target parsing**: `channel:#name`, `user:@username`, direct IDs

**Chat modes**: `"oncall"` (mention only), `"onmessage"` (all messages), `"onchar"` (prefix chars, default `[">", "!"]`).

## Connection Management

- **Primary**: WebSocket for real-time events (`posted`, `reaction_added`, `reaction_removed`)
- **Reconnection**: built-in with exponential backoff
- **Sequence tracking**: for reliable delivery

## Key Config

```yaml
channels.mattermost:
  botToken: "..."
  baseUrl: "https://chat.example.com"
  chatmode: "oncall"           # oncall | onmessage | onchar
  oncharPrefixes: [">", "!"]
  requireMention: true
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  textChunkLimit: 4000
  blockStreaming: false
  actions:
    reactions: true
  commands:
    native: true
  interactions:
    callbackBaseUrl: null      # for button callbacks
```

## Platform Quirks

- **Team ID required**: fetched on startup for channel operations
- **Direct channels**: must be created before sending (automatic resolution)
- **File upload → message send**: two-step process
- **Message edit**: only updates text, not files
- **Reactions**: emoji names without colons
- **System posts**: filtered out automatically (posts with `type` set)
- **Interactive buttons**: require callback URL configuration
- **Post props**: used for metadata storage (not guaranteed in API responses)
