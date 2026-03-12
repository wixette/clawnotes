# iMessage / BlueBubbles

## 库

**BlueBubbles Server** — macOS 应用，提供 HTTP REST API（`/api/v1/*`）以访问 iMessage。替代方案：旧版 `imsg` CLI 工具（维护较少）。

需要一台能访问 iMessage 的 macOS 设备。

## 认证

基于密码：BlueBubbles 服务器通过密码参数保护（明文，以密钥输入方式存储）。无 OAuth/Token。使用时序安全比较（`timingSafeEqual`）进行密码验证。

这是一个**用户自有账号**频道 — 智能助手以用户的 iMessage 账号发送消息。

**Private API 门控**：某些功能（表情回应、特效、创建新聊天）需要在 BlueBubbles 服务器上启用 Private API。状态在首次探测后缓存。

## 消息类型

| 类型 | 入站 | 出站 |
|------|------|------|
| 文本 | 是（Markdown 已剥离） | 是 |
| 图片 | 是 | 是 |
| 视频 | 是 | 是 |
| 音频 | 是（MP3、CAF） | 是 |
| 附件 | 是 | 是 |
| 表情回应/Tapback | 是（6 种类型 + emoji） | 是（需要 Private API） |
| 消息特效 | 否 | 是（需要 Private API） |
| 贴纸 | 是（通过 balloonBundleId） | 否 |
| 已读回执 | 是 | 是 |
| 输入指示器 | 是 | 是 |

Tapback 类型：`love`、`like`、`dislike`、`laugh`、`emphasize`、`question`。也支持 emoji 别名。

消息特效：Apple 的气泡/屏幕特效（如 `slam`、`balloons`、`confetti`）。

文本分块限制：4000 字符（可配置）。

## 媒体处理

- **入站**：通过 `/api/v1/attachment/{guid}/download` 下载。大小限制：默认 8 MB。保留 Content-type。CAF 音频可能需要转换。
- **出站**：通过 `/api/v1/message/attach`（multipart form data）。默认最大 16 MB。文件名清理（CWE-93 防护）。
- **消息防抖器**：收集快速连续的纯文本消息并作为合并消息发送

## 速率限制

无内置速率限制。相关控制：
- Webhook 并发限制器防止并发过载
- 消息防抖器：按会话可配置的时间窗口
- 请求超时：REST 调用默认 10 秒

## 群组 / 私聊支持

- **聊天 GUID 格式**：`service;(+|-);identifier` — `+` 表示群组，`-` 表示私聊
- **服务**：`iMessage`、`SMS` 等
- **群组元数据**：名称、头像、成员列表
- **按群组配置**：`requireMention`、工具策略
- **私聊策略**：`"pairing"` | `"open"`
- **群组策略**：`"open"` | `"disabled"` | `"allowlist"`

## 连接管理

基于 Webhook：BlueBubbles 将 JSON 推送到配置的 Webhook 路径。头中的 Token（`x-guid`、`x-password`、`authorization`）。通过 `/api/v1/server/info` 进行健康检查。

聊天发现：查询 `/api/v1/chat/query` 通过 handle/ID/identifier 查找聊天（每批 500 条分页）。

## 关键配置

```yaml
channels.imessage:
  serverUrl: "http://localhost:1234"
  password: "..."
  webhookPath: null
  sendReadReceipts: true
  includeAttachments: true
  dmPolicy: "pairing"
  groupPolicy: "open"
  mediaMaxMb: 16
  textChunkLimit: 4000
  groups:
    "iMessage;+;chat123":
      requireMention: true
  actions:
    reactions: true
    edit: false
    unsend: false
    sendWithEffect: true
    sendAttachment: true
```

## 平台特性

- **聊天 GUID 格式**：`service;(+|-);identifier` 需要解析以区分私聊和群组
- **Handle vs Chat ID vs Identifier**：BlueBubbles 支持多种定位方式；依次回退
- **Private API 要求**：表情回应、特效、创建新聊天均需要此 API；未启用时操作优雅失败
- **Markdown 剥离**：发送前剥离文本中的 Markdown（Apple 不支持通过 API 发送富文本）
- **回复线程**：使用临时 GUID + 消息 GUID + 部分索引
- **附件下载缓存**：避免重复下载相同附件
- **出站消息追踪**：短 ID 映射以避免回声自己发送的消息
- **自聊天缓存**：识别来自自己的消息以防止 Bot 自我回复循环
- **仅限 macOS**：需要在 Mac 上运行 BlueBubbles 服务器并有 iMessage 访问权限
