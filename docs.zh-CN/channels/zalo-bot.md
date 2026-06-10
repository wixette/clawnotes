# Zalo Bot

状态：实验性。支持私信。Marketplace Bot 不支持群聊（详见下方「能力说明」）。

## 库

针对官方 **Zalo Bot API**（`https://bot-api.zaloplatforms.com`）的自定义 REST 客户端。无外部 SDK。内置捆绑插件，普通打包版本无需单独安装。

## 认证

- **Bot Token**：来自 Zalo Bot Creator 平台（`https://bot.zaloplatforms.com`）
- **来源**：配置项 `channels.zalo.accounts.default.botToken`，环境变量 `ZALO_BOT_TOKEN`
- **Token 格式**：`numeric_id:secret`

## 快速设置

1. 访问 [https://bot.zaloplatforms.com](https://bot.zaloplatforms.com) 并登录
2. 创建新 Bot 并复制完整 Token
3. 设置 Token：
   - 环境变量：`ZALO_BOT_TOKEN=...`
   - 或配置项：`channels.zalo.accounts.default.botToken: "12345689:abc-xyz"`
4. 重启 Gateway

最小配置：

```json5
{
  channels: {
    zalo: {
      enabled: true,
      accounts: {
        default: {
          botToken: "12345689:abc-xyz",
          dmPolicy: "pairing",
        },
      },
    },
  },
}
```

## 消息类型

- 文字消息（每条最多 2000 字符，自动分割）
- 带可选说明文字的图片消息
- 表情贴纸（仅入站；Marketplace Bot 行为各异——见能力说明）
- 聊天操作正在输入指示器
- 投递/已读状态事件

不支持表情回应、线程回复和富文本格式。

## 媒体处理

- **入站**：照片、图片、贴纸（Marketplace Bot 行为各异）
- **出站**：通过 `sendPhoto` API 发送带说明的照片
- **默认上限**：5 MB（`channels.zalo.mediaMaxMb`）

## 速率限制

无显式实现，依赖 Zalo API 原生限制。长轮询超时：30 秒。

## 访问控制（私信）

`channels.zalo.dmPolicy`：`pairing`（默认）、`allowlist`、`open`、`disabled`。

- 使用 `pairing` 时：未知发送方收到配对码；消息被忽略直至批准（配对码 1 小时后过期）
- 批准方式：`openclaw pairing list zalo` / `openclaw pairing approve zalo <CODE>`
- `channels.zalo.allowFrom` 接受数字用户 ID

## 访问控制（群聊）

对于 **Zalo Bot Creator / Marketplace Bot**，群聊支持实际上不可用（Bot 无法被加入群组）。群组相关配置键（`groupPolicy`、`groupAllowFrom`）存在于 Schema 中，但对 Marketplace Bot 无效。

## 连接管理

- **Webhook**（推送）：需要 HTTPS，路径可配置，密钥 Token 验证（8-256 字符）。请求头：`X-Bot-Api-Secret-Token`。事件：`Content-Type: application/json`。短时重放窗口内的重复事件会被忽略。
- **长轮询**（拉取）：30 秒超时，适合开发/测试场景。与 Webhook 互斥。

## 能力说明（Marketplace Bot）

| 功能 | 状态 |
|------|------|
| 私信 | ✅ 支持 |
| 群聊 | ❌ Marketplace Bot 不可用 |
| 媒体（入站图片） | ⚠️ 有限支持 / 请在你的环境中验证 |
| 媒体（出站图片） | ⚠️ 未针对 Marketplace Bot 重新测试 |
| 文字中的纯 URL | ✅ 支持 |
| 链接预览 | ⚠️ Marketplace Bot 下不稳定 |
| 表情回应 | ❌ 不支持 |
| 贴纸 | ⚠️ Marketplace Bot 下无 Agent 回复 |
| 语音/音频/视频 | ⚠️ Marketplace Bot 下无 Agent 回复 |
| 文件附件 | ⚠️ Marketplace Bot 下无 Agent 回复 |
| 线程回复 | ❌ 不支持 |
| 流式输出 | ⚠️ 受限（2000 字符限制） |

## 关键配置

```yaml
channels.zalo:
  enabled: true
  botToken: "..."                # 或 accounts.default.botToken
  tokenFile: null                # 拒绝符号链接
  dmPolicy: "pairing"
  allowFrom: []
  groupPolicy: "allowlist"
  groupAllowFrom: []
  mediaMaxMb: 5
  webhookUrl: null
  webhookSecret: null            # 8-256 字符
  webhookPath: null
  proxy: null
```

多账号使用 `channels.zalo.accounts.<id>.*`，支持每账号独立配置 Token、dmPolicy、allowFrom、groupPolicy、groupAllowFrom、webhookUrl、webhookSecret、webhookPath、proxy。

## 投递目标

使用 chat id 作为目标：

```bash
openclaw message send --channel zalo --target 123456789 --message "hi"
```

## 平台特性

- 每次轮询只返回单条更新（不像 Telegram 支持批量）
- 照片为字符串 URL，不是独立对象
- 错误码 408 = 轮询超时（非真实错误）
- 响应中的消息 ID 以字符串形式返回
- 数字 chat ID；文字分割长度硬编码为 2000 字符
- 顶层配置键（`channels.zalo.botToken` 等）为旧版单账号简写；新配置推荐使用 `channels.zalo.accounts.<id>.*`

## 故障排查

- **Bot 不响应**：通过 `openclaw channels status --probe` 检查 Token 有效性；确认发送方已批准；查看日志 `openclaw logs --follow`
- **Webhook 未收到事件**：确认 URL 使用 HTTPS；验证密钥为 8-256 字符；确认 Gateway HTTP 端点可访问；轮询和 Webhook 互斥，不可同时运行
