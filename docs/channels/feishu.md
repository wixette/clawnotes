# Feishu / Lark

## Library

**@larksuiteoapi/node-sdk** (v1.59.0) — official Feishu SDK. Also: **zod** (schema validation), **@sinclair/typebox** (type utility), **https-proxy-agent** (proxy support).

## Authentication

- **Method**: App ID + App Secret (OAuth2 app credentials)
- **Sources**: config `appId`/`appSecret`, env `FEISHU_APP_ID`/`FEISHU_APP_SECRET`
- **Token**: automatic tenant access token via SDK

## Message Types

- Text messages
- Rich text (markdown conversion)
- **Interactive cards**: advanced layouts with card streaming (incremental rendering with "Thinking..." placeholder)
- File/image attachments (upload then reference by key)
- Mentions (@user, @all)
- Reactions (SMILE, THUMBSUP, HEART, CLAP, FLAME, etc.)
- Message editing
- Quoting/replying (with fallback to DM on withdrawn messages)

**Render modes**: `"auto"` (detect markdown), `"raw"` (plain text), `"card"` (interactive).

## Media Handling

- **Image upload**: returns resource key for inline embedding
- **File upload**: returns file key for attachment reference
- **Download**: with streaming read and size validation
- **Placeholder system**: for streaming card updates
- **Max size**: configurable via `mediaMaxMb`

## Rate Limiting

Webhook rate limiter with per-source IP tracking. Default max body size: 10 MB. Webhook body timeout: 30 seconds.

## Chat / DM / Group Support

- **Chats**: `chat_id` (group or one-on-one)
- **Users**: `open_id`, `user_id`, `union_id`, `email`
- **DMs**: user targeting with automatic chat resolution
- **Topics/Threads**: `root_id` and `thread_id` for topic tracking

**Group session scope**: `"group"` | `"group_sender"` | `"group_topic"` | `"group_topic_sender"`.

## Connection Management

- **Primary**: WebSocket via SDK `Lark.Client.start(eventDispatcher)` (SDK-managed)
- **Alternative**: HTTP webhook server (configurable host/port) with challenge-response verification
- **Transport**: configurable per-account (`"websocket"` or `"webhook"`, default websocket)

## Key Config

```yaml
channels.feishu:
  appId: "..."
  appSecret: "..."
  domain: "feishu"           # feishu | lark | custom HTTPS URL
  connectionMode: "websocket"  # websocket | webhook
  webhookPath: null
  webhookHost: null
  webhookPort: null
  encryptKey: null
  verificationToken: null
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  groupSessionScope: "group"
  renderMode: "auto"         # auto | raw | card
  streaming: false           # card streaming mode
  replyInThread: false
  reactionNotifications: "off"
  textChunkLimit: 4000
  mediaMaxMb: 20
  httpTimeoutMs: 30000
  typingIndicator: false
  dynamicAgentCreation: false
```

## Platform Quirks

- **Client caching**: instances cached per account
- **HTTP timeout injection**: prevents queue deadlocks
- **Proxy support**: via https-proxy-agent from env vars
- **Scope correction**: Feishu API sometimes returns incorrect scope names in permission errors
- **Reply-to-withdrawn fallback**: automatically sends as DM
- **Sender name cache**: 10-minute TTL to avoid per-message API calls
- **Permission grant URLs**: extracted from 403 errors for scope approval
- **Card Kit streaming**: incremental text display in cards
- **Bot name prefetching**: sequential during startup to avoid burst
- **Multi-account**: per-account connection mode selection
