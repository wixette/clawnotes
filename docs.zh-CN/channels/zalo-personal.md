# Zalo Personal（个人账号）

状态：实验性。通过原生 `zca-js` 在 OpenClaw 内部自动化**个人 Zalo 账号**。内置捆绑插件，普通打包版本无需单独安装。

> **警告：** 这是非官方集成，可能导致账号被封禁。使用需自行承担风险。

## 库

**zca-js** — 进程内 Zalo 客户端库。无需外部 `zca`/`openzca` CLI 二进制。完全在 OpenClaw 内部运行。

## 频道 ID

`zalouser` — 与 `zalo`（Zalo Bot API 频道）明确区分，表明此频道自动化的是个人用户账号。

## 认证

- **扫码登录**（主要方式）：`openclaw channels login --channel zalouser` → 用 Zalo 手机 App 扫码
- **凭证持久化**：存储在 OpenClaw 状态目录的 `zalouser` profile 下
- **多 Profile**：每个 Profile 使用独立凭证；通过配置项 `profile` 字段、环境变量 `ZALOUSER_PROFILE` 或 `ZCA_PROFILE`（旧版兜底）选择 Profile

Profile 解析顺序：配置中的显式 `profile` → `ZALOUSER_PROFILE` → `ZCA_PROFILE` → 账号 ID（或 `default`）。

## 快速设置

```bash
openclaw channels login --channel zalouser
```

启用频道：

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      dmPolicy: "pairing",
    },
  },
}
```

重启 Gateway。首次私信会触发配对码——批准：

```bash
openclaw pairing list zalouser
openclaw pairing approve zalouser <code>
```

## 消息类型

- 文字、图片/照片、语音、附件、链接消息
- 正在输入事件（回复前发送，尽力而为）
- 表情回应：`react` 操作；使用 `remove: true` 移除特定 Emoji 回应
- 投递和已读回执（尽力而为，当事件元数据存在时）

不支持线程回复。出站文字按约 2000 字符分割（Zalo 客户端限制）。

## 媒体处理

- **入站**：图片（含宽高元数据）、视频、语音（带 TTL 临时 URL）、附件
- **出站**：通过 `uploadAttachment()` 以缓冲区或文件路径上传附件
- **本地根目录**：可通过 `mediaLocalRoots` 配置

## 访问控制（私信）

`channels.zalouser.dmPolicy`：`pairing`（默认）、`allowlist`、`open`、`disabled`。

`channels.zalouser.allowFrom` 应使用稳定的 Zalo 用户 ID。也可引用静态发送方访问组（`accessGroup:<name>`）。若配置中存在原始名称，只有在 `channels.zalouser.dangerouslyAllowNameMatching: true` 时才会在启动时解析；否则发送方检查仅基于 ID。

## 群组访问

默认：`channels.zalouser.groupPolicy = "open"`（允许群组）。

限制为白名单：

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["1471383327500481391"],
      groups: {
        "123456789": { allow: true },
      },
    },
  },
}
```

- `groupAllowFrom`：控制允许群组中哪些发送方可触发 Bot；未设置时回退至 `allowFrom`
- `groups.<id>.requireMention`：群组回复是否需要 @提及（默认：`true`）。引用 Bot 消息视为隐式提及
- 群组白名单匹配默认仅基于 ID；启用 `dangerouslyAllowNameMatching: true` 可支持名称匹配（紧急兼容模式）
- 当群消息因需要提及而被跳过时，OpenClaw 将其存储为待处理群历史，并在下次处理的群消息时包含
- `channels.zalouser.historyLimit`：群历史限制（回退至 `messages.groupChat.historyLimit`，默认 50）

带提及配置的示例：

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groups: {
        "*": { allow: true, requireMention: true },
        "Work Chat": { allow: true, requireMention: false },
      },
    },
  },
}
```

## 速率限制

无显式速率限制。监听器看门狗：30 秒检查间隔，最大 35 秒无消息间隔。断线自动重连。

## 连接管理

基于监听器的 WebSocket 连接。断线自动重启。群组初始化时以 80 人为一批获取成员信息。群组上下文缓存（5 分钟 TTL，500 条上限）。

## 多账号

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      defaultAccount: "default",
      accounts: {
        work: { enabled: true, profile: "work" },
      },
    },
  },
}
```

## 查找 ID

```bash
openclaw directory self --channel zalouser
openclaw directory peers list --channel zalouser --query "name"
openclaw directory groups list --channel zalouser --query "work"
```

## 关键配置

```yaml
channels.zalouser:
  profile: null
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "open"
  groupAllowFrom: []
  historyLimit: 20
  groups: {}
  dangerouslyAllowNameMatching: false
```

## 平台特性

- 凭证格式：imei、userAgent、language、cookie（可 JSON 序列化）
- 群成员获取：每批最多 80 人
- 消息类型：数字枚举
- Emoji 回应：icon 字段（icon 对象或字符串）
- 基于 Profile 的隔离：每个 Profile 使用独立 API 实例

## 故障排查

- **登录不持久**：运行 `openclaw channels status --probe`；重新登录：`openclaw channels logout --channel zalouser && openclaw channels login --channel zalouser`
- **白名单/群组名称未解析**：在 `allowFrom`/`groupAllowFrom` 中使用数字 ID 和稳定群组 ID；如确需名称匹配，启用 `dangerouslyAllowNameMatching: true`
- **从旧版 CLI 方式升级**：移除所有外部 `zca` 进程假设——频道现在完全在 OpenClaw 进程内运行，无需外部 CLI 二进制
