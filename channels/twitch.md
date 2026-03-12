# Twitch

## Library

**@twurple/auth** (OAuth2 token management) + **@twurple/chat** (Twitch chat client). Supports `StaticAuthProvider` or `RefreshingAuthProvider`.

## Authentication

- **OAuth 2.0 access token**: requires scopes `chat:read`, `chat:write`
- **Optional**: client secret + refresh token for automatic token refresh
- **Sources**: config, env `OPENCLAW_TWITCH_ACCESS_TOKEN` (default account)
- **Token refresh**: `expiresIn`, `obtainmentTimestamp` tracked; `onRefreshFailure()` callback on failure
- Tool: twitchtokengenerator.com for token generation

## Message Types

Text messages in chat only. No media, no images, no files.

User role detection: moderator, broadcaster (owner), VIP, subscriber.

Markdown stripped (Twitch chat doesn't support rich formatting).

## Media Handling

None. Text-only channel. Can embed URLs for manual clicking.

## Rate Limiting

Handled by `@twurple/chat` library internally. No explicit client-side implementation.

## Channel Support

**Public channel chat only** — no DMs. Chat type: `"group"` (public broadcast).

**Role-based access**: `allowedRoles` (`"moderator"`, `"owner"`, `"vip"`, `"subscriber"`, `"all"`).

**User allowlist**: `allowFrom[]` (user IDs).

**Mention requirement**: `requireMention` flag.

## Connection Management

ChatClient connects to single channel. Auto-reconnect on disconnect (`rejoinChannelsOnReconnect: true`). Message handler: `onMessage()`. Disconnect: `client.quit()`.

## Key Config

```yaml
channels.twitch:
  username: "mybot"
  accessToken: "..."
  clientId: "..."
  channel: "streamer_name"
  enabled: true
  allowFrom: []
  allowedRoles: ["all"]
  requireMention: false
  clientSecret: null
  refreshToken: null
```

## Platform Quirks

- **Username ≠ channel**: bot's username and target channel are separate
- **User IDs for allowlist**: should use IDs, not usernames (safety)
- **Display names**: can include special characters
- **Role detection**: `msg.userInfo.isBroadcaster`, `msg.userInfo.isSubscriber`, etc.
- **No message ID from say()**: client generates UUID
- **Twurple handles rate limiting**: transparent to application
