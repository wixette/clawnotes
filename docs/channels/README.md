# Channel Tech Notes

Individual technical notes for each messaging channel integrated with OpenClaw. Each note covers the 3rd-party library/API, authentication, supported message types, media handling, rate limiting, group/DM support, connection management, key config fields, and platform quirks.

## Channels

### User's Own Account (acts as you)
- [WhatsApp](whatsapp.md) — Baileys (WhatsApp Web), QR pairing
- [Signal](signal.md) — signal-cli daemon, user's phone number
- [iMessage](imessage.md) — BlueBubbles REST API, macOS only
- [Zalo Personal](zalo-personal.md) — zca-js, QR login

### Bot Account (assistant you talk to)
- [Telegram](telegram.md) — Grammy, bot token, polling/webhook
- [Discord](discord.md) — Carbon (@buape/carbon), bot token, gateway
- [Slack](slack.md) — Bolt framework, Socket Mode/HTTP
- [LINE](line.md) — @line/bot-sdk, webhook
- [Zalo Bot](zalo-bot.md) — Custom REST, bot token

### Configurable (bot or user)
- [Matrix](matrix.md) — @vector-im/matrix-bot-sdk, E2EE support
- [Mattermost](mattermost.md) — WebSocket + REST, bot token

### Enterprise / Workspace
- [MS Teams](msteams.md) — @microsoft/agents-hosting, Bot Framework
- [Google Chat](googlechat.md) — Service account OAuth2
- [Feishu/Lark](feishu.md) — @larksuiteoapi/node-sdk, card streaming
- [Synology Chat](synology-chat.md) — Custom HTTP, NAS-hosted
- [Nextcloud Talk](nextcloud-talk.md) — OCS API, HMAC-SHA256

### Protocol / Niche
- [IRC](irc.md) — Custom RFC 1459 client, TCP/TLS, text only
- [Nostr](nostr.md) — nostr-tools, NIP-04 encrypted DMs, relay mesh
- [Twitch](twitch.md) — @twurple, OAuth2, chat only
- [Tlon](tlon.md) — @tloncorp/api, Urbit SSE, decentralized

### Non-Messaging
- [Voice Call](voice-call.md) — Twilio/Telnyx/Plivo, WebSocket media streams
