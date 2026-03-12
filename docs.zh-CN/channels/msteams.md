# MS Teams

## 库

**@microsoft/agents-hosting**（v1.3.1+）— Microsoft Bot Framework SDK。提供用于 Teams 交互的 CloudAdapter。使用 MSAL 进行 Token 管理，使用 Microsoft Graph API 进行文件操作。

## 认证

- **凭据**：`appId`（Bot Framework 应用 ID）、`appPassword`（客户端密钥）、`tenantId`（Azure 租户 ID）
- **Token 提供者**：`MsalTokenProvider` 为以下服务生成访问 Token：
  - `https://api.botframework.com`（Bot Framework API）
  - `https://graph.microsoft.com`（Graph API，用于文件操作）
- **来源**：配置字段或环境变量（`MSTEAMS_APP_ID`、`MSTEAMS_APP_PASSWORD`、`MSTEAMS_TENANT_ID`）

## 消息类型

- **文本**：纯文本，每条消息 4000 字符限制
- **自适应卡片**：基于 JSON 的富交互卡片（`{type, version, body}`）
- **文件附件**：图片、文档，通过 Graph API
- **投票**：自定义投票卡片，支持投票功能（最多 12 个选项）
- **@提及**：`<at>Name</at>` 格式，带 entities 数组
- **帖子消息**：帖子内的回复

## 媒体处理

- **个人聊天（<4 MB）**：图片使用 base64 内联编码
- **大文件（≥4 MB）**：文件同意卡片流程（需要用户批准）
- **群组/频道**：通过 Graph API 上传到 OneDrive/SharePoint → "OpenClawShared" 文件夹 → 组织范围的共享链接
- **最大大小**：100 MB
- **个人聊天中的非图片文件**：需要 FileConsentCard（不支持内联）

## 速率限制

Webhook 超时：不活动 30 秒，请求 30 秒，头部 15 秒。无显式速率限制队列；同步发送。

## 团队 / 频道 / 聊天支持

**会话类型**：`personal`、`groupChat`、`channel`。

**团队配置**：嵌套的 `teams` 配置，带频道映射。支持通配符：`teams["*"].channels["*"]`。

**频道定位**：通过会话 ID 格式（`19:...@thread.tacv2`），或团队/频道名称（通过 Graph 解析为 ID）。

**白名单**：`allowFrom`（邮箱、显示名称、ID）、`groupAllowFrom`。团队/频道自动发现。

**存储**：ConversationStore（基于文件系统）存储会话引用，用于主动消息推送。持久化投票状态。

## 连接管理

基于 Webhook：Express HTTP 服务器监听可配置端口（默认 3978）。CloudAdapter 封装所有 Bot Framework 操作。`continueConversation()` 用于主动消息推送。`process()` 用于入站 Webhook 处理。

## 关键配置

```yaml
channels.msteams:
  enabled: true
  appId: "..."
  appPassword: "..."
  tenantId: "..."
  webhook:
    port: 3978
  dmPolicy: "pairing"
  groupPolicy: "allowlist"
  allowFrom: []
  groupAllowFrom: []
  historyLimit: 20
  teams:
    "my-team":
      channels:
        "general": {}
```

## 平台特性

- **会话 ID 解析**：可能包含 `;messageid=...` 后缀 — 获取会话键时必须剥离
- **@提及格式**：`<at>Name</at>` XML 标签，带 entities 数组
- **Bot @提及检测**：检查 `activity.recipient?.id` 是否在 `activity.entities[]` 中
- **仅图片支持 base64**：个人聊天中的非图片附件需要 FileConsentCard
- **用户 ID 格式**：Bot Framework（`28:xxx`）、AAD 对象 ID（UUID）、邮箱格式用于 Graph 解析
- **OneDrive 文件夹**：自动创建 "OpenClawShared" 文件夹
- **文件同意**：群组/频道自动上传到 SharePoint；个人聊天需要请求权限
- **帖子格式**：会话 ID 包含 `@thread.tacv2` 后缀
