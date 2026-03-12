# LINE

## 库

**@line/bot-sdk** — LINE Messaging API SDK。组件：`MessagingApiClient`（标准消息）、`MessagingApiBlobClient`（媒体下载）。富消息类型：FlexMessage、TemplateMessage、QuickReply。

## 认证

- **Channel Access Token**：长期有效的 API 调用凭据
- **Channel Secret**：用于 Webhook 的 HMAC-SHA256 签名验证

Token 解析（按账号）：账号配置 → Token 文件 → 基础配置 → 环境变量 `LINE_CHANNEL_ACCESS_TOKEN`。Secret 同理。Webhook 签名通过 `X-Line-Signature` 头验证（常量时间比较）。

## 消息类型

| 类型 | 入站 | 出站 |
|------|------|------|
| 文本 | 是 | 是（5000 字符限制） |
| 图片 | 是（JPEG、PNG、GIF、WebP） | 是（原图 + 预览 URL） |
| 视频 | 是（MP4） | 是（带预览图） |
| 音频 | 是（M4A） | 是 |
| 贴纸 | 是（ID + 包） | 是 |
| 位置 | 是（经纬度） | 是（标题、地址、经度、纬度） |
| Flex 消息 | 否 | 是（JSON bubble/carousel） |
| 模板消息 | 否 | 是（confirm、buttons、carousel） |
| 快捷回复 | 否 | 是（最多 13 个按钮） |

模板限制：确认文本 240 字符，按钮标题 40 字符，按钮文本 60–160 字符，轮播最多 5 列，每个 buttons/carousel 列最多 4 个操作。

Markdown 表格 → Flex bubble 转换。`altText` 限制：400 字符。

## 媒体处理

- **下载**：通过 `MessagingApiBlobClient.getMessageContent()` 流式传输，分块并进行大小验证。默认最大 10 MB。
- **Content-type 检测**：魔术字节分析（JPEG、PNG、GIF、WebP、MP4、带 ftyp box/major brand 的 M4A）
- **存储**：随机临时文件路径（防止目录遍历），根据 MIME 类型自动添加扩展名
- **上传**：在出站消息中以 URL 形式提供（不支持直接上传；使用预托管 URL）

## 速率限制

无显式的逐消息速率限制。Webhook 重放防护：10 分钟窗口，最多 4096 个缓存条目，1 秒清理间隔。加载动画保活：18 秒间隔，20 秒显示时长。

## 群组 / 私聊支持

- **私聊**：`source.type === "user"`（userId）
- **群组**：`source.type === "group"`（userId + groupId）
- **聊天室**：`source.type === "room"`（类似 LINE 社区的共享空间）
- **私聊策略**：`"open"` | `"allowlist"` | `"pairing"` | `"disabled"`
- **群组策略**：`"open"` | `"allowlist"` | `"disabled"`
- 按群组配置：`allowFrom`、`requireMention`、`systemPrompt`、`skills`
- **不支持表情回应和帖子**

## 连接管理

完全基于 Webhook（推送，无轮询）。带签名验证的 Webhook 处理器。可配置路径（默认 `/line/webhook`）。

**Reply Token**：一次性使用，有效期约 1 分钟。用于 `replyMessage` API。若回复失败，自动回退到 `pushMessage`（主动推送，无需 Token）。

**加载动画**：处理过程中显示的非阻塞保活动画（改善 AI 响应较慢时的用户体验）。

## 关键配置

```yaml
channels.line:
  channelAccessToken: "..."
  channelSecret: "..."
  enabled: true
  webhookPath: "/line/webhook"
  mediaMaxMb: 10
  dmPolicy: "open"
  groupPolicy: "allowlist"
  allowFrom: []
  groupAllowFrom: []
  groups:
    "C1234567890":
      enabled: true
      requireMention: true
      allowFrom: []
      systemPrompt: null
      skills: []
```

## 平台特性

- **Reply Token 过期**：一次性使用，约 1 分钟窗口；过期后自动回退到推送
- **Webhook 验证**：空事件数组 `POST {"events":[]}` → 直接返回 200
- **块式传输**：响应不进行流式传输；以完整块形式投递
- **用户显示名称缓存**：5 分钟 TTL，避免重复 API 调用
- **Markdown → Flex**：表格转换为 Flex bubble；保留链接；检测代码块
- **多账号**：按账号独立的 Token、Secret 和群组配置
