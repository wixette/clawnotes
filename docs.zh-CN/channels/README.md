# 频道技术笔记

各消息频道与 OpenClaw 集成的技术笔记。每篇笔记涵盖第三方库/API、认证方式、支持的消息类型、媒体处理、速率限制、群组/私聊支持、连接管理、关键配置字段以及平台特性。

## 频道

### 用户自有账号（以你的身份发送）
- [WhatsApp](whatsapp.md) — Baileys（WhatsApp Web），二维码配对
- [Signal](signal.md) — signal-cli 守护进程，用户手机号
- [iMessage](imessage.md) — BlueBubbles REST API，仅限 macOS
- [Zalo Personal](zalo-personal.md) — zca-js，二维码登录

### Bot 账号（你与之对话的助手）
- [Telegram](telegram.md) — Grammy，Bot Token，轮询/Webhook
- [Discord](discord.md) — Carbon（@buape/carbon），Bot Token，Gateway
- [Slack](slack.md) — Bolt 框架，Socket Mode/HTTP
- [LINE](line.md) — @line/bot-sdk，Webhook
- [Zalo Bot](zalo-bot.md) — 自定义 REST，Bot Token

### 可配置（Bot 或用户）
- [Matrix](matrix.md) — @vector-im/matrix-bot-sdk，支持端到端加密
- [Mattermost](mattermost.md) — WebSocket + REST，Bot Token

### 企业 / 工作空间
- [MS Teams](msteams.md) — @microsoft/agents-hosting，Bot Framework
- [Google Chat](googlechat.md) — 服务账号 OAuth2
- [Feishu/Lark](feishu.md) — @larksuiteoapi/node-sdk，卡片流式传输
- [Synology Chat](synology-chat.md) — 自定义 HTTP，NAS 部署
- [Nextcloud Talk](nextcloud-talk.md) — OCS API，HMAC-SHA256

### 协议 / 小众
- [IRC](irc.md) — 自定义 RFC 1459 客户端，TCP/TLS，仅文本
- [Nostr](nostr.md) — nostr-tools，NIP-04 加密私信，中继网络
- [Twitch](twitch.md) — @twurple，OAuth2，仅聊天
- [Tlon](tlon.md) — @tloncorp/api，Urbit SSE，去中心化

### 非消息类
- [Voice Call](voice-call.md) — Twilio/Telnyx/Plivo，WebSocket 媒体流
