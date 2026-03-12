# WhatsApp

## 库

**Baileys**（`@whiskeysockets/baileys`）— WhatsApp Web 多设备客户端。创建多文件认证状态用于凭据管理。

## 认证

二维码扫描 — 用户通过 WhatsApp → 关联设备 进行配对。凭据存储在 `creds.json`，多文件认证状态保存在 `~/.openclaw/credentials/` 下。支持在异常重启时备份/恢复凭据。状态码 515 触发重新配对。检测到登出时清除缓存会话并要求重新登录。

这是一个**用户自有账号**频道 — 智能助手以用户的手机号发送消息。

## 消息类型

| 类型 | 入站 | 出站 |
|------|------|------|
| 文本 | 是 | 是 |
| 图片 | 是 | 是 |
| 视频 | 是 | 是 |
| 音频/语音消息 | 是 | 是（opus 编解码器，PTT 模式） |
| 文档 | 是 | 是 |
| 贴纸 | 是 | 是（webp） |
| 表情回应 | 是 | 是（emoji） |
| 投票 | 是 | 是（最多 12 个选项） |
| 联系人（vCard） | 是 | 否 |
| 位置 | 是 | 否 |
| @提及 | 是 | 是（@jid 提取） |
| 引用回复 | 是 | 是（contextInfo） |

文本分块限制：4000 字符（可通过 `textChunkLimit` 配置）。

## 媒体处理

- 入站：通过 Baileys 集成下载
- 出站：`loadWebMedia` 支持远程获取和本地文件
- HEIC→JPEG 转换、PNG 优化（含 Alpha 通道检测）、JPEG 缩放、GIF 播放选项
- 保留文档 fileName 跟踪

**大小限制**（可按类型配置）：

| 类型 | 默认值 |
|------|--------|
| 图片 | 6 MB |
| 音频 | 16 MB |
| 视频 | 16 MB |
| 文档 | 100 MB |
| 账号默认 | 50 MB（`mediaMaxMb`） |

## 速率限制

无显式速率限制。相关节流：

- **入站防抖**：可配置 `debounceMs` 窗口，合并同一发送者的快速连续消息
- **出站**：发送前更新 `sendComposing` 在线状态
- **已读回执**：可配置 `sendReadReceipts`（默认开启）
- **凭据保存队列**：防止并发写入

## 群组 / 私聊支持

均完全支持。

- **私聊**：E.164 手机号作为 JID（`+1234567890@s.whatsapp.net`）
- **群组**：群组 JID 格式（`123@g.us`）
- 群组元数据缓存（5 分钟 TTL），包含主题和参与者
- `groupPolicy`：`"disabled"` | `"open"` | `"allowlist"`
- `groupAllowFrom`：每个群组的发送者白名单
- 按群组配置：提及要求、工具策略

## 连接管理

- **重连**：指数退避（2s → 30s，倍率 1.8，抖动 0.25，最多 12 次尝试）
- **心跳**：默认 60 秒（可通过 `web.heartbeatSeconds` 配置）
- **健康检查**：`checkReady()` 验证已启用 + 认证存在 + 活动监听器
- **状态跟踪**：running、connected、lastConnectedAt、lastDisconnect、reconnectAttempts
- **生命周期**：`monitorWebChannel()` 处理 `connection.update` 事件；断开连接时自动重连（非登出情况）

## 关键配置

```yaml
channels.whatsapp.accounts.{accountId}:
  enabled: true
  sendReadReceipts: true
  selfChatMode: false        # 自有消息的回声防护
  authDir: string            # 凭据存储路径覆盖
  allowFrom: ["+1234567890"] # 私聊白名单（E.164）
  groupAllowFrom: []         # 群组发送者白名单
  groupPolicy: "disabled"    # disabled | open | allowlist
  textChunkLimit: 4000
  chunkMode: "length"        # length | newline
  mediaMaxMb: 50
  blockStreaming: false
  ackReaction: null           # 收到消息时自动回应
  debounceMs: 0              # 0 = 禁用
  groups: {}                 # 按 JID 的群组配置

web:
  enabled: true
  heartbeatSeconds: 60
  reconnect:
    initialMs: 2000
    maxMs: 30000
    factor: 1.8
    jitter: 0.25
    maxAttempts: 12
```

## 平台特性

- **selfChatMode**：启用后可区分同一号码上的"用户消息"和"联系人消息"
- **回声检测**：`EchoTracker` 维护最近发送文本集合（最多 100 条）以过滤入站回声；支持防抖批次的组合消息键
- **在线状态处理**：`markOnlineOnConnect=false`；连接时手动 `sendPresenceUpdate("available")`；发送前 `sendPresenceUpdate("composing")`
- **syncFullHistory**：禁用以避免同步开销
- **浏览器标识**：标识为 `"openclaw cli"`（带版本标记）
- **状态码**：515 = 重新配对；`DisconnectReason.loggedOut` = 会话过期
- **LID 映射**：`resolveJidToE164` 通过 `signalRepository.lidMapping` 进行参与者解析
