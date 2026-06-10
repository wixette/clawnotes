# ClickClack

## 概述

ClickClack 通过一流的 ClickClack Bot Token 将 OpenClaw 连接至自托管的 ClickClack 工作区。支持独立服务 Bot 和用户所有 Bot；用户所有 Bot 保留 `owner_user_id`，仅获得创建时授予的 Token 权限范围。

## 库

无外部 SDK。使用 ClickClack 原生 Bot API，每个账号维护一个实时连接。

## 认证

- **Bot Token**：通过 `clickclack admin bot create` 创建；前缀 `ccb_...`
- **来源**：配置项 `channels.clickclack.token`、环境变量 `CLICKCLACK_BOT_TOKEN`、SecretRef
- **Token 权限范围**：`bot:read`、`bot:write`（普通 Agent 对话即可）、`bot:admin`

## 快速设置

创建 Bot Token：

```bash
clickclack admin bot create \
  --workspace <workspace_id_or_slug> \
  --name "OpenClaw" \
  --handle openclaw \
  --scopes bot:write \
  --plain
```

如需用户所有 Bot，添加 `--owner <user_id>`。

最小配置：

```json5
{
  plugins: {
    entries: {
      clickclack: {
        llm: { allowAgentIdOverride: true },
      },
    },
  },
  channels: {
    clickclack: {
      enabled: true,
      baseUrl: "https://app.clickclack.chat",
      token: { source: "env", provider: "default", id: "CLICKCLACK_BOT_TOKEN" },
      workspace: "default",
      defaultTo: "channel:general",
      agentId: "clickclack-bot",
      replyMode: "model",
    },
  },
}
```

```bash
export CLICKCLACK_BOT_TOKEN="ccb_..."
openclaw gateway
```

## 多账号

每个账号建立独立实时连接，使用各自的 Bot Token。

```json5
{
  channels: {
    clickclack: {
      enabled: true,
      baseUrl: "https://app.clickclack.chat",
      defaultAccount: "service",
      accounts: {
        service: {
          token: { source: "env", provider: "default", id: "CLICKCLACK_SERVICE_BOT_TOKEN" },
          workspace: "default",
          defaultTo: "channel:general",
          agentId: "service-bot",
          replyMode: "model",
        },
        peter: {
          token: { source: "env", provider: "default", id: "CLICKCLACK_PETER_BOT_TOKEN" },
          workspace: "default",
          defaultTo: "dm:usr_...",
          agentId: "peter-bot",
          replyMode: "model",
        },
      },
    },
  },
}
```

当账号设置 `agentId` 时，需要在插件配置中启用 `plugins.entries.clickclack.llm.allowAgentIdOverride`。

## 消息目标格式

| 格式 | 描述 |
|------|------|
| `channel:<名称或 ID>` | 工作区频道（裸目标默认为 `channel:`） |
| `dm:<user_id>` | 与用户的私信会话 |
| `thread:<message_id>` | 在已有线程中回复 |

```bash
openclaw message send --channel clickclack --target channel:general --message "hello"
openclaw message send --channel clickclack --target dm:usr_123 --message "hello"
openclaw message send --channel clickclack --target thread:msg_123 --message "following up"
```

## Token 权限范围

- `bot:read` — 读取工作区/频道/消息/线程/私信/实时/资料数据
- `bot:write` — `bot:read` 加上频道消息、线程回复、私信和上传
- `bot:admin` — `bot:write` 加上频道创建

普通 Agent 对话仅需 `bot:write`。

## 平台特性

- 工作区和 Token 必须在同一 ClickClack 实例上
- `agentId` 覆盖需要插件配置中的 `allowAgentIdOverride: true`
- Bot 无需被 @提及，可接收其所在频道的所有消息

## 故障排查

- `ClickClack is not configured`：设置 `channels.clickclack.token` 或 `CLICKCLACK_BOT_TOKEN`
- `workspace not found`：将 `workspace` 设置为工作区 ID 或别名
- 无法收到回复：确认 Token 具有实时读取权限，且 Bot 不会回复自己的消息
- 发送频道消息失败：确认 Bot 是工作区成员且具有 `bot:write` 权限
