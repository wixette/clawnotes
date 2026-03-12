# Telegram

## 库

**Grammy**（v1.41.1）— Node.js 的 Telegram Bot API 框架。配套包：`@grammyjs/runner`（轮询管理）、`@grammyjs/transformer-throttler`（API 速率限制）、`@grammyjs/types`（Bot API v7.x 类型定义）。

## 认证

Bot Token，按优先级顺序解析：
1. 环境变量 `TELEGRAM_BOT_TOKEN`（仅默认账号）
2. 配置文件：`channels.telegram.tokenFile`
3. 配置字段：`channels.telegram.botToken`

多账号：每个账号可拥有独立 Token；重复 Token 检测可防止路由冲突。Token 在启动时通过 `bot.init()`（`/getMe` 端点）验证。

## 连接模式

### 轮询（默认）

通过 `@grammyjs/runner` 使用 `getUpdates` 进行长轮询。

- 心跳：每次 getUpdates 调用 `timeout: 30s`
- **停滞检测**：90 秒看门狗 — 如无 getUpdates 响应则强制重启
- 优雅停止超时：15 秒
- 重启策略：指数退避（2s → 最大 30s；倍率 1.8，抖动 0.25）
- 更新偏移持久化：跟踪 `update_id` 水位以防止重复处理
- 409 冲突：轮询前自动清除 Webhook

### Webhook

需要 `webhookUrl`、`webhookSecret`。HTTP 服务器监听 `host:port`（默认 `127.0.0.1:8787`，路径 `/telegram-webhook`）。

- 通过 `X-Telegram-Bot-API-Secret-Token` 头验证 Secret Token
- 请求体大小限制：1 MB
- 回调超时：每次更新 10 秒
- 可选 TLS 证书（`webhookCertPath`）

## 消息类型

**入站**：文本、图片、视频、音频、语音（OGG/OPUS）、文档、动图（GIF/WEBM）、贴纸（仅静态 WEBP；动画/视频贴纸跳过）、视频消息、投票、位置、联系人、转发消息、回复消息、论坛/话题消息、表情回应。

**出站**：HTML 格式文本（4000 字符限制，分块发送）、图片、视频、音频、语音、文档、动图、贴纸、表情回应（状态指示表情：⏳🔧✅❌）、内联按钮（`InlineKeyboardMarkup`，每个按钮 `callback_data` 最大 64 字节）、投票（最多 10 个选项）、静默消息。

Markdown → Telegram HTML 转换：`<b>`、`<i>`、`<s>`、`<code>`、`<pre>`、`<blockquote>`、`<tg-spoiler>`、`<a href>`。

## 媒体处理

- **文件 ID**：每个入站媒体都有 `file_id`（单 Bot 唯一）和 `file_unique_id`（跨 Bot 稳定）
- **下载**：`ctx.getFile()` → 从 `api.telegram.org/file/bot<TOKEN>/<FILE_PATH>` HTTP GET。3 次重试，指数退避（1s → 4s）。最大 20 MB（Bot API 限制）。30 秒读取超时。
- **上传**：封装为 `InputFile`，包含字节数据和文件名。Telegram 返回可复用的 `file_id`。
- **贴纸缓存**：将 `file_unique_id` 映射到 `{ fileId, emoji, setName, description, cachedAt }`。首次遇到时由视觉 LLM 生成描述。
- **SSRF 策略**：仅信任 `api.telegram.org`

## 速率限制

- `@grammyjs/transformer-throttler`：自动请求排队以遵守 Telegram 限制
- **sendChatAction 熔断器**：跟踪输入指示器的连续 401 错误。指数退避（1s → 300s）。连续 10 次 401 后，暂停所有 `sendChatAction` 调用。原因：无限 401 重试循环会导致 Telegram **删除 Bot 账号**。
- **草稿流式节流**：流式预览的消息更新最小间隔 250ms

## 群组 / 私聊 / 论坛支持

- **私聊**：一对一用户对话
- **群组**：最多约 5000 名成员
- **超级群组**：大型群组，带管理和话题功能
- **频道**：仅广播（功能有限）
- **论坛（话题）**：带话题的超级群组；支持话题内回复

每群组配置：`requireMention`、`allowFrom`（用户 ID）、按话题单独覆盖。

私聊策略：`"pairing"`（默认，用户通过 `/pair` 审批）或 `"block"`。

## 关键配置

```yaml
channels.telegram:
  enabled: true
  botToken: "..."
  webhookUrl: null              # null = 轮询模式
  webhookSecret: null
  webhookPort: 8787
  webhookHost: "127.0.0.1"
  webhookPath: "/telegram-webhook"
  replyToMode: "off"            # off | first | all
  linkPreview: true
  dmPolicy: "pairing"
  historyLimit: 20
  mediaMaxMb: 100
  timeoutSeconds: 30
  proxy: null                   # HTTP 代理 URL
  network:
    dnsResultOrder: "ipv4first"
    autoSelectFamily: null
  capabilities:
    inlineButtons: "allowlist"  # off | dm | group | all | allowlist
  reactionLevel: "minimal"     # off | minimal | ack
  commands:
    native: true
    nativeSkills: false
  groups:
    "-123456789":
      requireMention: true
      allowFrom: [456, 789]
  accounts:
    my-bot:
      botToken: "..."
      name: "My Bot"
```

## 平台特性

- **贴纸视觉缓存**：LLM 描述贴纸图像；缓存在内存中以避免重复描述
- **409 冲突**：由双重轮询会话引起；通过在轮询前删除 Webhook 自动清除
- **401 熔断器**：防止因 sendChatAction 的快速 401 重试导致 Telegram 删除 Bot
- **更新去重**：内存去重（chat_id + message_id 哈希）+ 持久化水位（最高 update_id）
- **IPv6 变通方案**：由于 WSL2 上 IPv6 不稳定，禁用 `autoSelectFamily`
- **论坛话题**：`message_thread_id` 标识话题；回复保持在同一话题内
