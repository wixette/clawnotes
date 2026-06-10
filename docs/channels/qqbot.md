# QQ Bot

## Overview

QQ Bot connects OpenClaw to QQ via the official QQ Bot API (WebSocket gateway). Status: downloadable plugin. Supports C2C private chat, group @messages, and guild channel messages with rich media (images, voice, video, files). Reactions and threads are not supported.

## Library

Official QQ Bot API (WebSocket). No external third-party SDK.

## Install

```bash
openclaw plugins install @openclaw/qqbot
```

## Authentication

- **AppID + AppSecret**: from [QQ Open Platform](https://q.qq.com/)
- **Sources**: config `channels.qqbot.appId` + `channels.qqbot.clientSecret`, env `QQBOT_APP_ID` + `QQBOT_CLIENT_SECRET`, file `clientSecretFile`
- AppSecret is not stored in plaintext by the platform — save it immediately after creation

## Quick Setup

```bash
# Create bot on QQ Open Platform (q.qq.com), then:
openclaw channels add --channel qqbot --token "AppID:AppSecret"
# Restart gateway
openclaw gateway restart
```

## Minimal Config

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: "YOUR_APP_SECRET",
    },
  },
}
```

SecretRef form:

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "YOUR_APP_ID",
      clientSecret: { source: "env", provider: "default", id: "QQBOT_CLIENT_SECRET" },
    },
  },
}
```

## Multi-Account Setup

```json5
{
  channels: {
    qqbot: {
      enabled: true,
      appId: "111111111",
      clientSecret: "secret-of-bot-1",
      accounts: {
        bot2: {
          enabled: true,
          appId: "222222222",
          clientSecret: "secret-of-bot-2",
        },
      },
    },
  },
}
```

Each account launches its own WebSocket connection with an isolated token cache keyed by `appId`.

## Message Types

- **Inbound**: text, images, voice, video, files, custom emoji
- **Outbound**: text, images, files, audio, video

No reactions, no thread replies.

## Group Chats

Group chat uses QQ group OpenIDs. Add the bot to a group, then mention it or configure groups to run without a mention.

```json5
{
  channels: {
    qqbot: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["member_openid"],
      groups: {
        "*": {
          requireMention: true,
          historyLimit: 50,
          tools: { deny: ["exec", "read", "write"] },
        },
        GROUP_OPENID: {
          name: "Release room",
          requireMention: false,
          ignoreOtherMentions: true,
          historyLimit: 20,
          prompt: "Keep replies short and operational.",
        },
      },
    },
  },
}
```

Group settings: `requireMention` (default: `true`), `ignoreOtherMentions`, `historyLimit`, `tools`, `toolsBySender`, `name`, `prompt`.

Old `toolPolicy` entries are retired — run `openclaw doctor --fix` to migrate.

## Voice (STT / TTS)

Two-level config with priority fallback:

| Setting | Plugin-specific | Framework fallback |
|---------|-----------------|--------------------|
| STT | `channels.qqbot.stt` | `tools.media.audio.models[0]` |
| TTS | `channels.qqbot.tts` / `channels.qqbot.accounts.<id>.tts` | `messages.tts` |

## Message Targets

| Format | Description |
|--------|-------------|
| `qqbot:c2c:OPENID` | Private chat (C2C) |
| `qqbot:group:GROUP_OPENID` | Group chat |
| `qqbot:channel:CHANNEL_ID` | Guild channel |

Each bot has its own set of user OpenIDs — an OpenID received by Bot A cannot be used to send messages via Bot B.

## Built-in Slash Commands

| Command | Description |
|---------|-------------|
| `/bot-ping` | Latency test |
| `/bot-version` | Show OpenClaw version |
| `/bot-help` | List all commands |
| `/bot-me` | Show sender's QQ OpenID (for allowlist setup) |
| `/bot-upgrade` | Show upgrade guide link |
| `/bot-logs` | Export recent gateway logs as a file |
| `/bot-approve` | Approve a pending QQ Bot action |

Admin commands (`/bot-me`, `/bot-upgrade`, `/bot-logs`, `/bot-approve`) are DM-only and require the sender's openid in an explicit non-wildcard `allowFrom` list.

## Rate Limiting

No explicit rate-limiting implementation beyond the QQ API's native limits. Inbound queue is per peer; group peers get a larger queue cap.

## Connection Management

WebSocket connection per account. Token cache isolated by `appId`. Supports QR-code onboarding flow as an alternative to pasting AppID:AppSecret.

## Platform Quirks

- Each bot has its own set of user OpenIDs — OpenIDs are bot-scoped and cannot be shared across bots
- Group support uses OpenIDs, not display names or phone numbers
- `QQBOT_APP_ID` env applies to the default account only
- `--token-file` CLI flag only sets the AppSecret; `appId` must be set separately
- Proactive messages may be intercepted by QQ if the user hasn't interacted recently

## Troubleshooting

- **Bot replies "gone to Mars"**: credentials not configured or gateway not started
- **No inbound messages**: verify `appId` and `clientSecret`; check bot is enabled on QQ Open Platform
- **Repeated self-replies**: OpenClaw records outbound ref indexes and ignores matching inbound events (echo prevention)
- **Voice not transcribed**: ensure STT is configured and provider is reachable
