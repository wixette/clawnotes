# Slack

## Library

**Slack Bolt Framework** (`@slack/bolt`) + **Web API** (`@slack/web-api`). Supports Socket Mode and HTTP Receiver.

## Authentication

Three token types:

1. **Bot Token** (required) — `SLACK_BOT_TOKEN` env or config. Scopes: `chat:write`, `files:write`, optional `chat:write.customize`.
2. **App Token** (Socket Mode only) — `SLACK_APP_TOKEN` env or config. Format: `xapp-*`. Cross-checked against bot token's API app ID.
3. **User Token** (optional) — `SLACK_USER_TOKEN` env or config. Enables posting as the user (Mode B).

**Auth error categorization**:
- Non-recoverable: `account_inactive`, `invalid_auth`, `token_revoked`, `token_expired`, `not_authed`, `org_login_required`, `missing_scope`, `invalid_token` → permanent failure, no retry
- Recoverable: network/temporary errors → exponential backoff

## Connection Modes

**Socket Mode** (default): real-time WebSocket via Bolt. Reconnection policy: 2s → 30s, factor 1.8, jitter 0.25, max 12 attempts. Monitors `"disconnected"`, `"unable_to_socket_mode_start"`, `"error"` emitter events.

**HTTP Webhook**: uses HTTPReceiver with signing secret validation. Listens on configurable webhook path.

## Message Types

**Inbound**: standard messages, `message_changed`, `message_deleted`, `thread_broadcast`, `app_mention`, reactions, member join/leave, pins, channel events. Payload: `text` (mrkdwn), `ts`, `thread_ts`, `user`/`bot_id`, `channel`, `channel_type`, `files`, `attachments`.

**Outbound**: text via `chat.postMessage` (mrkdwn formatting), Block Kit (1–50 blocks), file uploads (3-step: `getUploadURLExternal` → POST → `completeUploadExternal`), threaded replies, custom identity (`username`, `icon_url`/`icon_emoji`), reactions.

Text limit: 4000 characters (Slack API limit), configurable via `textChunkLimit`.

**mrkdwn formatting**: Markdown → Slack mrkdwn conversion. Preserves angle-bracket tokens (`<@U123>`, `<#C123>`, `<mailto:>`, `<http:>`). Links as `<URL|label>`.

## Media Handling

- **Download**: up to 8 files/message, 3 concurrent downloads. Auth: `Authorization` header on first request; redirects to pre-signed CDN (no auth).
- **SSRF allowlist**: `*.slack.com`, `*.slack-edge.com`, `*.slack-files.com`
- **Size limit**: 20 MB default (`mediaMaxMb`)
- **HTML guard**: detects login pages returned instead of binary; rejects unless `.html` expected
- **Audio quirk**: Slack audio files arrive with `video/*` MIME; overridden to `audio/*` for transcription
- **Upload**: modern 3-step flow (not deprecated `files.uploadV2`)

## Rate Limiting

- Web API: 2 retries, exponential backoff (factor 2, 500ms–3s, randomized). Relies on SDK's built-in 429 handling.
- Draft stream updates: throttled to min 250ms, default 1000ms
- Concurrent media downloads: capped at 3
- Message debouncing: consecutive messages from same sender/thread batched within debounce window

## Channel / DM / Thread Support

**Channel types**:
- Public (`C*`), private (`G*`), DM (`D*`), group DM (`G*`, opt-in)

**DM policy**: `"open"`, `"pairing"` (challenge-response for unknown senders), `"disabled"`. Allow-from cached with 5s TTL.

**Per-channel config**: `enabled`, `allow`, `requireMention`, `allowBots`, `users`, `skills`, `systemPrompt`. Fallback: explicit entry → wildcard `"*"` → defaults.

**Threading**: `thread_ts` detection. Missing `thread_ts` resolved via `conversations.history` (cached 60s, 500 entries). Debounce keys isolate threads: `channel:thread_ts:sender`. History scope: `"thread"` or `"channel"`. Optional parent context inheritance.

## Slash Commands

Configurable command name (default: `openclaw`). Optional ephemeral replies. Session prefix for routing. External argument menus with in-memory storage.

## Key Config

```yaml
channels.slack.accounts.{accountId}:
  botToken: "..."
  appToken: "..."            # Socket Mode only
  userToken: null            # optional, for user-level ops
  signingSecret: null        # HTTP mode only
  mode: "socket"             # socket | http
  historyLimit: 20
  textChunkLimit: 4000
  mediaMaxMb: 20
  dm:
    enabled: true
    policy: "pairing"
    allowFrom: []
    groupEnabled: false
  requireMention: true
  thread:
    historyScope: "thread"   # thread | channel
    inheritParent: false
  reactionNotifications: "off"   # off | own | allowlist | all
  slashCommand:
    enabled: true
    name: "openclaw"
    ephemeral: true
  groupPolicy: "closed"
  channels:
    "C123456":
      allow: true
      requireMention: false
```

## Platform Quirks

- **App mention race**: `app_mention` dispatch wins over later `message` dispatch within 60s retry window; DM `app_mention` events dropped
- **Forwarded attachments**: extracted from `is_share: true` attachments (up to 8); images re-downloaded
- **Custom identity degradation**: gracefully degrades if `chat:write.customize` scope missing
- **Block Kit fallback**: auto-generated fallback text from blocks
- **dangerouslyAllowNameMatching**: enables user name-based allowlist matching (default: ID only)
