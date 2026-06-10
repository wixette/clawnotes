# SMS（Twilio）

## 概述

OpenClaw 可通过 Twilio 手机号或 Messaging Service 收发短信。Gateway 注册入站 Webhook 路由，默认验证 Twilio 请求签名，并通过 Twilio Messages API 发送回复。

## 库

Twilio Messages API（REST）。无外部 SDK——直接发起 HTTPS 请求，通过 `X-Twilio-Signature` 进行签名验证。

## 认证

- **Account SID**：来自 Twilio 控制台（`ACxxxxxxxx...`）
- **Auth Token**：来自 Twilio 控制台
- **发送号码**：`fromNumber`（E.164 格式，如 `+15551234567`）或 `messagingServiceSid`（`MGxxxxxxxx...`）
- **环境变量**：`TWILIO_ACCOUNT_SID`、`TWILIO_AUTH_TOKEN`、`TWILIO_PHONE_NUMBER`（或 `TWILIO_SMS_FROM`）、`SMS_PUBLIC_WEBHOOK_URL`
- `authToken` 也接受 SecretRef

## 快速设置

```json5
{
  channels: {
    sms: {
      enabled: true,
      accountSid: "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
      authToken: "twilio-auth-token",
      fromNumber: "+15551234567",
      publicWebhookUrl: "https://gateway.example.com/webhooks/sms",
      dmPolicy: "pairing",
    },
  },
}
```

在 Twilio 控制台中，进入**电话号码 > 管理 > 活跃号码**，将**收到消息时**设置为 `https://gateway.example.com/webhooks/sms`，方法选 HTTP `POST`。

启动 Gateway 后批准首个发送方：

```bash
openclaw pairing list sms
openclaw pairing approve sms <CODE>
```

## 消息类型

- **入站/出站**：纯文字（Markdown 被脱除，代码块被展开，链接被保留）
- **不支持**：图片、语音或富媒体
- 超长回复在发送前自动分割

## 访问控制

`channels.sms.dmPolicy`：
- `pairing`（默认）——未知发送方收到配对码；通过 CLI 批准
- `allowlist`——只有 `allowFrom` 中的发送方（E.164 格式手机号）可以对话
- `open`——允许所有人（需要 `allowFrom: ["*"]`）
- `disabled`

## 速率限制

无显式实现，依赖 Twilio API 速率限制。

## 连接管理

Webhook（推送模式）：入站短信以 HTTP POST 方式从 Twilio 到达。无长轮询模式。`publicWebhookUrl` 必须为可公开访问的 HTTPS 地址。默认 Webhook 路径：`/webhooks/sms`。

Tailscale Funnel 本地测试示例：

```bash
tailscale funnel --bg --set-path /webhooks/sms http://127.0.0.1:<gateway-port>/webhooks/sms
```

## 关键配置

```yaml
channels.sms:
  enabled: true
  accountSid: "ACxx..."
  authToken: "..."                       # 或 SecretRef
  fromNumber: "+15551234567"             # 或 messagingServiceSid: "MGxx..."
  publicWebhookUrl: "https://..."
  webhookPath: "/webhooks/sms"           # 默认值
  dmPolicy: "pairing"
  allowFrom: []
  defaultTo: null
  dangerouslyDisableSignatureValidation: false
```

## 多账号配置

每个账号应使用不同的 `webhookPath`：

```json5
{
  channels: {
    sms: {
      accounts: {
        support: {
          enabled: true,
          accountSid: "ACxx...",
          authToken: "...",
          fromNumber: "+15551234567",
          publicWebhookUrl: "https://gateway.example.com/webhooks/sms/support",
          webhookPath: "/webhooks/sms/support",
          dmPolicy: "allowlist",
          allowFrom: ["+15557654321"],
        },
      },
    },
  },
}
```

## Webhook 安全

OpenClaw 默认使用 `publicWebhookUrl` 和 `authToken` 验证 `X-Twilio-Signature`。`publicWebhookUrl` 必须与 Twilio 中配置的 URL 完全一致（含协议、主机名、路径和查询字符串）。

仅限本地测试时可设置：`dangerouslyDisableSignatureValidation: true`。请勿在公开的 Gateway 上使用。

## 发送短信

```bash
openclaw message send --channel sms --target sms:+15551234567 --message "hello"
# 或隐式选择频道时：
openclaw message send --target twilio-sms:+15551234567 --message "hello"
```

## 平台特性

- 若 `fromNumber` 和 `messagingServiceSid` 同时存在，`fromNumber` 优先
- Twilio 试用账号仅能向已验证的号码发送短信
- 同一 Twilio 号码可同时支持 SMS 和语音通话——需在 Twilio 分别配置 SMS Webhook 和语音 Webhook
- 目标中的 `sms:` 前缀可能与 iMessage 的 `sms:` 服务前缀冲突；隐式选择频道时使用 `twilio-sms:`

## 故障排查

- **Twilio 返回 403**：`publicWebhookUrl` 与 Twilio 中配置的 URL 不完全匹配——逐字节检查协议、主机、路径、查询字符串
- **没有收到配对请求**：Twilio Webhook URL 未指向 Gateway；检查路径和方法（`POST`）
- **出站发送失败**：检查 `accountSid`、`authToken` 和 `fromNumber`/`messagingServiceSid` 是否已解析
- **Agent 不回复**：检查 `dmPolicy` 和 `allowFrom`；使用 `pairing` 策略时，发送方必须先获批
