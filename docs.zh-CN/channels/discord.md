# Discord

## 库

**Carbon**（`@buape/carbon`）— Discord API v10 REST + Gateway 封装。提供 Gateway 管理、消息处理和 API 调用的高级抽象。

## 认证

Bot Token，解析来源：
- 环境变量 `DISCORD_BOT_TOKEN`（默认账号）
- 配置：`channels.discord.token` 或 `channels.discord.accounts.{accountId}.token`

Token 格式：`base64(user_id).timestamp.hmac` — 通过 base64 解码第一段提取应用 ID。所有请求使用 `Authorization: Bot {token}` 头。

**意图**（通过 `resolveDiscordGatewayIntents()` 配置）：
- 默认：Guilds、GuildMessages、MessageContent、DirectMessages、GuildMessageReactions、DirectMessageReactions、GuildVoiceStates
- 特权（需在开发者门户中开启）：GuildPresences、GuildMembers

**Gateway**：Carbon 的 `GatewayPlugin`，配置 `reconnect: { maxAttempts: 50 }`、`autoInteractions: true`。可选通过 `HttpsProxyAgent`/`ProxyAgent` 设置代理。

## 消息类型

**入站**：文本、附件、嵌入内容、表情回应、贴纸、消息回复、转发消息（`messageSnapshots`）、语音消息、帖子消息。

**出站**：纯文本（2000 字符 / 17 行软限制，分块发送）、富嵌入内容、组件（按钮、选择菜单、模态框、媒体画廊）、文件附件（multipart form-data）、表情回应（Unicode 或自定义 `<name:id>`）、贴纸（最多 3 个）、投票（最多 10 个选项，最长 32 天）、语音消息（OGG/Opus，带波形元数据）、Webhook 消息（用于帖子内投递）、静默消息（标志位 `1 << 12`）。

## 媒体处理

- **入站**：来自 `message.attachments[]` 的 Discord CDN URL（`url`、`content_type`、`size`、`name`）
- **出站**：文件通过 `MessagePayloadFile` 以 form-data 形式发送
- **CDN 白名单**：`cdn.discordapp.com`、`media.discordapp.net`、`*.slack-files.com` + 通配符变体
- **大小限制**：默认 8 MB（`mediaMaxMb`），表情 256 KB，贴纸 512 KB
- **语音消息**：OGG/Opus，包含时长和波形（256 个采样值，base64 编码）。标志位：`1 << 13`。

## 速率限制

- HTTP 429 → 自动指数退避重试。遵守 `Retry-After` 头。
- 默认：3 次尝试，500ms–30s 延迟，0.1 抖动
- 支持按账号覆盖重试配置
- 事件队列背压：最多 10000 个排队事件，最多 50 个并发

## 服务器 / 频道 / 帖子 / 私聊支持

**服务器**：按服务器配置，支持按频道覆盖。群组策略：`"open"` | `"allowlist"` | `"disabled"`。

**频道类型**：普通文本、论坛（需创建帖子）、媒体、公告。

**帖子**：自动解析父频道信息。帖子发起者缓存（5 分钟 TTL，500 条目）。`autoThread: true` 为每条消息创建帖子。通过 `/focus` 命令支持帖子绑定。论坛/媒体帖子创建时支持标签。

**私聊**：按用户配置。策略：`"open"`、`"pairing"`、`"allowlist"`、`"disabled"`。支持群组私聊。

## 斜杠命令与交互

- 通过 Carbon 的 `Command` 类注册，支持自动补全
- **交互组件**：按钮（primary/secondary/success/danger/link）、选择菜单、带文本输入的模态框
- 自定义 ID 格式：组件用 `occomp:{data}`，模态框用 `ocmodal:{data}`
- 组件白名单用于用户访问控制
- 默认：临时斜杠命令回复

## 关键配置

```yaml
channels.discord.accounts.{accountId}:
  token: "..."
  name: "My Bot"
  proxy: null
  groupPolicy: "allowlist"
  dmPolicy: "pairing"
  textChunkLimit: 2000
  maxLinesPerMessage: 17
  mediaMaxMb: 8
  historyLimit: 20
  streaming: "off"          # off | partial | block | progress
  commands: "auto"          # true | false | auto
  slashCommand:
    ephemeral: true
  intents:
    presence: false
    guildMembers: false
  voice:
    enabled: true
    daveEncryption: true
  agentComponents: true
  autoPresence: null
  eventQueue:
    listenerTimeout: 120    # 秒
    maxQueueSize: 10000
    maxConcurrency: 50

guilds:
  "123456789":
    channels:
      "987654321":
        requireMention: true
        allowFrom: [...]
```

## 平台特性

- **帖子中的 Webhook 消息**：使用 Webhook 在帖子中发布自定义头像的消息
- **论坛/媒体频道**：无法直接发布；必须先创建帖子
- **帖子发起者缓存**：5 分钟 TTL，500 条目 LRU
- **语音消息波形**：256 个振幅采样值（0–255），base64 编码
- **dangerouslyAllowNameMatching**：默认白名单仅匹配 ID；此标志启用名称/标签/slug 匹配
- **在线状态**：根据运行时健康/配额状态自动更新
- **确认回应**：可配置范围（group-mentions、group-all、direct、all、off）
