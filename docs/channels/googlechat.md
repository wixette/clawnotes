# Google Chat

## Library

**google-auth-library** (v10.6.1) for OAuth2 + Google Chat API via REST (`https://chat.googleapis.com/v1` and upload endpoint).

## Authentication

- **Method**: OAuth2 service account with `google-auth-library`
- **Token scope**: `https://www.googleapis.com/auth/chat.bot`
- **Credential sources**: inline JSON, file-based JSON (`serviceAccountFile`), env var (`GOOGLE_CHAT_SERVICE_ACCOUNT` or `GOOGLE_CHAT_SERVICE_ACCOUNT_FILE`)
- **Verification**: ID token verification with issuer validation (`chat@system.gserviceaccount.com`). Cert caching with 10-minute TTL. Auth cache size-capped (max 32).
- **Audience types**: `"app-url"` or `"project-number"`

## Message Types

- Plain text messages
- Attachments (files/images) with multipart upload
- Message annotations (mentions, slash commands, rich links, custom emojis)
- Reactions (emoji-based)
- Threads (reply_in_thread fallback mode: `REPLY_MESSAGE_FALLBACK_TO_NEW_THREAD`)

Text chunk limit: 4000 characters (markdown aware). Blocks streaming responses (coalesces before sending).

## Media Handling

- **Upload**: multipart/related with boundary headers. Supports filename and content-type metadata.
- **Download**: `media/{resourceName}?alt=media` with streaming read and size enforcement.
- **Max size**: 20 MB default (`mediaMaxMb`)
- **Attachment tokens**: upload returns token, not immediate resource reference

## Rate Limiting

Webhook in-flight limiter (path-based). Relies on Google's API quotas. No explicit per-account rate limiting.

## Space / DM Support

- **Spaces**: public/private (`spaces/{id}`)
- **Users**: direct messages via `findDirectMessage` API (email to space mapping)
- **Threads**: fallback-to-new-thread on failure
- **DM policy**: configurable with allowlist
- **Group policy**: space access control

## Connection Management

HTTP webhooks only (no persistent connection). Webhook path configurable. Bearer token verification on inbound. Plugin route registration for events.

## Key Config

```yaml
channels.googlechat:
  serviceAccount: "{...}"    # inline JSON
  serviceAccountFile: null   # or path to JSON
  audience: "..."
  audienceType: "app-url"    # app-url | project-number
  webhookPath: null
  botUser: "..."
  mediaMaxMb: 20
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  replyToMode: "off"
```

## Platform Quirks

- Requires both `audience` and `audienceType` for webhook verification
- Direct message creation requires lookup first (no direct user ID targeting)
- Attachment upload returns token, not immediate resource reference
- Text chunk limit: 4000 characters (markdown aware)
- Blocks streaming responses (coalesces before sending)
