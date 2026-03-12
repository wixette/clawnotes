# Signal

## 库

**signal-cli** — 基于 Java 的 Signal 消息命令行工具，以 HTTP 守护进程方式运行，提供 JSON-RPC API。Node.js 自定义封装 signal-cli 的 HTTP 守护进程。

## 认证

基于账号：每个 Signal 账号通过手机号（E.164 格式）标识。signal-cli 内部管理认证（手机号 + 配对设备的设备密钥）。无 Token 认证。

这是一个**用户自有账号**频道 — 智能助手以用户的 Signal 身份发送消息。

配置字段：`account`（E.164 手机号）、`accountUuid`（可选 UUID）、`httpUrl`（守护进程基础 URL，默认 `http://127.0.0.1:8080`）、`cliPath`（二进制路径，默认 `signal-cli`）。

**自动启动**：可在启动时自动生成 signal-cli 守护进程。

## 消息类型

| 类型 | 入站 | 出站 |
|------|------|------|
| 文本 | 是（带样式的 Markdown） | 是（Markdown → Signal 样式范围） |
| 图片 | 是 | 是 |
| 视频 | 是 | 是 |
| 音频 | 是 | 是 |
| 附件 | 是（通用文件） | 是 |
| @提及 | 是（从元数据中解析） | 是 |
| 引用/回复 | 是（通过 `dataMessage.quote`） | 是 |
| 表情回应 | 是（添加/移除，emoji） | 是 |

文本格式：Markdown 转换为 Signal 样式范围（起始位置、长度、样式类型：粗体、斜体、删除线、等宽、剧透）。

## 媒体处理

- **入站**：通过 `getAttachment` RPC 下载（base64 编码），通过 `saveMediaBuffer()` 本地存储。大小限制：默认 8 MB（`mediaMaxMb`）。若 `ignoreAttachments` 为 true 则跳过。
- **出站**：从 URL 或本地路径解析。作为 `attachments` 参数发送到 RPC 调用。默认最大 8 MB。

## 速率限制

无内置速率限制。SSE 流使用指数退避进行重连（初始 1s，最大 10s，倍率 2，抖动 0.2）。

## 群组 / 私聊支持

- **群组**：通过 `groupId`（base64 编码二进制）标识。完整元数据：名称、头像、成员列表。
- **访问控制**：`groupPolicy`（`"open"` | `"disabled"` | `"allowlist"`）、`groupAllowFrom`（UUID/手机号）。若无特定群组白名单则回退到 `allowFrom`。
- **私聊策略**：`"pairing"` | `"open"`

## 连接管理

- **SSE 流**：通过 `/api/v1/events` 端点的主连接
- **重连**：流结束时指数退避
- **守护进程生命周期**：作为子进程启动，使用 stdio 管道。通过 SIGTERM 优雅关闭。意外退出时自动重启。
- **健康检查**：`signalCheck()` 探测守护进程可用性
- **启动等待**：可配置超时（默认 30 秒，最大 120 秒）

## 关键配置

```yaml
channels.signal:
  enabled: true
  account: "+1234567890"
  httpUrl: "http://127.0.0.1:8080"
  cliPath: "signal-cli"
  autoStart: false
  startupTimeoutMs: 30000
  receiveMode: "on-start"    # on-start | manual
  ignoreAttachments: false
  ignoreStories: false
  sendReadReceipts: false
  dmPolicy: "pairing"
  allowFrom: []              # E.164 或 UUID
  groupPolicy: "open"
  groupAllowFrom: []
  mediaMaxMb: 8
  historyLimit: 20
  reactionNotifications: "off"   # off | own | allowlist
  blockStreaming: false
```

## 平台特性

- **UUID 与手机号**：消息可能来自两者；必须同时归一化
- **同步消息**：过滤掉 `syncMessage` 以防止自我回复循环
- **对象替换字符**：@提及编码为 U+FFFC，从提及元数据中解析
- **时间戳作为消息 ID**：使用信封时间戳
- **群组 ID 格式**：base64 编码的二进制数据
- **接收模式**：`on-start`（守护进程启动时获取消息）vs `manual`（仅流式传输）
- **通过守护进程发送已读回执**：当 `autoStart: true` 且 `sendReadReceipts: true` 时通过守护进程发送
