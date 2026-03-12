# Zalo Bot

## 依赖库

自定义 REST 客户端，对接官方 **Zalo Bot API**（`https://bot-api.zaloplatforms.com`）。未使用外部 SDK。

## 认证方式

- **Bot 令牌**：从 Zalo Bot Creator 平台获取
- **来源**：配置项 `botToken`、环境变量 `ZALO_BOT_TOKEN`、文件 `tokenFile`
- **Webhook 密钥**：8-256 字符，用于 Webhook 验证

## 消息类型

- 文本消息（每条最多 2000 字符）
- 图片/照片消息，可附带标题
- 贴纸（仅入站）
- 正在输入指示器
- 送达/已读状态事件

不支持表情回应、线程和富文本格式。

## 媒体处理

- **入站**：图片、照片、贴纸
- **出站**：通过 `sendPhoto` API 发送带标题的图片
- **默认上限**：5 MB（`mediaMaxMb`）

## 速率限制

未显式实现。依赖 Zalo API 原生速率限制（基于错误码）。长轮询超时：30 秒。

## 群组 / 私信支持

- **私信**：`chat_type: "PRIVATE"`
- **群组**：`chat_type: "GROUP"` — 始终需要@提及
- 不支持线程

## 连接管理

- **Webhook**（推送）：需要 HTTPS，路径可配置，使用密钥令牌验证
- **长轮询**（拉取）：30 秒超时，面向开发/测试场景
- 通过 abort controller 优雅断开。Webhook 清理超时：5 秒。

## 关键配置

```yaml
channels.zalo:
  botToken: "..."
  webhookUrl: null
  webhookSecret: null
  webhookPath: null
  mediaMaxMb: 5
  dmPolicy: "pairing"
  groupPolicy: "open"
  allowFrom: []
  groupAllowFrom: []
  proxy: null
```

## 平台特性

- 每次轮询仅返回一条更新（与 Telegram 不同）
- 图片是字符串 URL，不是单独的对象
- 错误码 408 = 轮询超时（并非真正的错误）
- 消息 ID 在响应中以字符串形式返回
- 聊天 ID 为数字类型
- 需要对 token/chatId 进行 trim 处理
- Zalo 用户 ID 格式：数字（可能需要去除 `_suffix`）
- 文本分块限制：2000 字符（硬编码）
