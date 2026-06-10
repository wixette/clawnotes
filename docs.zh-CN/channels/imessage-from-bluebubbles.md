# iMessage：从 BlueBubbles 迁移

从 `channels.bluebubbles` 迁移至内置 iMessage 插件的指南。BlueBubbles 支持已移除；OpenClaw 仅通过 `steipete/imsg` 支持 iMessage。

内置 `imessage` 插件通过 JSON-RPC 驱动 [`steipete/imsg`](https://github.com/steipete/imsg)，实现与 BlueBubbles 相同的私有 API 能力（`react`、`edit`、`unsend`、`reply`、`sendWithEffect`、群组管理、附件）。如果你已在 Mac 上安装了 `imsg`，可以移除 BlueBubbles 服务器，让插件直接与 Messages.app 通信。

## imsg 工作原理

`imsg` 是 macOS 本地的 Messages CLI 工具。OpenClaw 将 `imsg rpc` 作为子进程启动，通过 stdin/stdout 进行 JSON-RPC 通信。无需 HTTP 服务器、Webhook URL、后台守护进程或开放端口。

- 读取来自 `~/Library/Messages/chat.db`（只读 SQLite 句柄）
- 实时入站消息来自 `imsg watch`，监听 `chat.db` 文件系统事件（轮询兜底）
- 发送使用 Messages.app 自动化（普通文字和文件）
- 高级操作（已读回执、正在输入指示器、富文本发送、编辑、撤回、线程回复、Tapback、群组管理）需要 `imsg launch`（需禁用 SIP）

## 迁移检查清单

1. 直接验证 `imsg`：`imsg chats`、`imsg history`、`imsg send`、`imsg rpc --help`
2. 将行为配置键从 `channels.bluebubbles` 复制到 `channels.imessage`：`dmPolicy`、`allowFrom`、`groupPolicy`、`groupAllowFrom`、`groups`、`includeAttachments`、`attachmentRoots`、`mediaMaxMb`、`textChunkLimit`、`coalesceSameSenderDms`、`actions`
3. 删除不再存在的传输配置键：`serverUrl`、`password`、Webhook URL
4. 如果 Gateway 不在 Messages Mac 上运行，设置 `channels.imessage.cliPath` 为 SSH 封装脚本，并设置 `remoteHost`
5. 启用 `channels.imessage`，运行 `openclaw channels status --probe --channel imessage`
6. 测试一条私信、一个允许的群组、附件及所有预期的私有 API 操作
7. 验证通过后，删除 BlueBubbles 服务器和旧的 `channels.bluebubbles` 配置

## 配置对照表

| BlueBubbles | 内置 iMessage | 说明 |
|------------|--------------|------|
| `channels.bluebubbles.enabled` | `channels.imessage.enabled` | 语义相同 |
| `channels.bluebubbles.serverUrl` | *（已移除）* | 无 REST 服务器——插件通过 stdio 启动 `imsg rpc` |
| `channels.bluebubbles.password` | *（已移除）* | 无需 Webhook 认证 |
| *（隐式）* | `channels.imessage.cliPath` | `imsg` 路径（默认 `imsg`）；SSH 场景用封装脚本 |
| *（隐式）* | `channels.imessage.remoteHost` | `host` 或 `user@host`——仅当 `cliPath` 为 SSH 封装时需要 |
| `channels.bluebubbles.dmPolicy` | `channels.imessage.dmPolicy` | 值相同 |
| `channels.bluebubbles.allowFrom` | `channels.imessage.allowFrom` | 配对批准按句柄延续 |
| `channels.bluebubbles.groupPolicy` | `channels.imessage.groupPolicy` | 值相同 |
| `channels.bluebubbles.groupAllowFrom` | `channels.imessage.groupAllowFrom` | 相同 |
| `channels.bluebubbles.groups` | `channels.imessage.groups` | **原样复制**——参见下方「群组注册表陷阱」 |
| `channels.bluebubbles.includeAttachments` | `channels.imessage.includeAttachments` | **默认关闭**——必须显式重新设置；否则入站照片会被静默丢弃 |
| `channels.bluebubbles.mediaMaxMb` | `channels.imessage.mediaMaxMb` | iMessage 默认 16 MB（BlueBubbles 默认 8 MB） |
| `channels.bluebubbles.textChunkLimit` | `channels.imessage.textChunkLimit` | 两者默认均为 4000 |
| `channels.bluebubbles.coalesceSameSenderDms` | `channels.imessage.coalesceSameSenderDms` | 相同，需手动启用，仅限私信 |
| `channels.bluebubbles.actions.*` | `channels.imessage.actions.*` | 各操作开关：`reactions`、`edit`、`unsend`、`reply`、`sendWithEffect`、`renameGroup`、`setGroupIcon`、`addParticipant`、`removeParticipant`、`leaveGroup`、`sendAttachment` |

## 群组注册表陷阱

内置 iMessage 插件连续运行**两道**群组白名单门控，两者均须通过：

1. **发送者白名单**（`channels.imessage.groupAllowFrom`）——按发送者句柄、`chat_guid`、`chat_identifier` 或 `chat_id` 匹配
2. **群组注册表**（`channels.imessage.groups`）——在 `groupPolicy: "allowlist"` 下，需要 `groups: { "*": { ... } }` 通配符条目或显式的 `chat_id` 条目

最常见的迁移失败原因：运营者复制了 `groupAllowFrom` 和 `groupPolicy`，但跳过了 `groups` 块，因为 BlueBubbles 的 `groups: { "*": { "requireMention": true } }` 看起来像提及设置，实际上对注册表门控至关重要。

保持群组消息流通的最小配置：

```json5
{
  channels: {
    imessage: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15555550123", "chat_guid:any;-;..."],
      groups: {
        "*": { requireMention: true },
      },
    },
  },
}
```

Gateway 会针对此配置错误发出两条 `warn` 级别信号：
- 启动时，若 `groupPolicy: "allowlist"` 已设置但 `groups` 为空，则发出一次性警告
- 运行时，首次丢弃某个群组消息时，按 `chat_id` 发出一次性警告

## 操作对等一览

| 操作 | 旧版 BlueBubbles | 内置 iMessage |
|------|----------------|--------------|
| 发送文字 / SMS 兜底 | ✅ | ✅ |
| 发送媒体（照片、视频、文件、语音） | ✅ | ✅ |
| 线程回复 | ✅ | ✅ |
| Tapback（react） | ✅ | ✅ |
| 编辑 / 撤回（macOS 13+ 接收方） | ✅ | ✅ |
| 带屏幕特效发送 | ✅ | ✅ |
| 富文本（粗体/斜体/下划线/删除线） | ✅ | ✅ |
| 重命名群组 / 设置群头像 | ✅ | ✅ |
| 添加/移除成员，退出群组 | ✅ | ✅ |
| 已读回执和正在输入指示器 | ✅ | ✅（依赖私有 API 探针） |
| 同发送者私信合并 | ✅ | ✅（需手动启用，仅限私信） |
| Gateway 宕机期间的消息补偿 | ✅（Webhook 重放） | ✅（需启用 `catchup.enabled`） |

## 配对、会话与 ACP 绑定

- **配对批准**按句柄延续——`allowFrom` 中相同的 `+15555550123` / `user@example.com` 字符串继续有效
- **会话**按智能体 + 聊天作用域；BlueBubbles 会话键下的旧对话历史不会迁移至 iMessage 会话
- **ACP 绑定**中引用 `match.channel: "bluebubbles"` 的条目须更新为 `"imessage"`

## 无法回滚

没有受支持的 BlueBubbles 运行时可供回滚。如果 iMessage 验证失败，设置 `channels.imessage.enabled: false`，重启 Gateway，修复 `imsg` 问题后再重试切换。
