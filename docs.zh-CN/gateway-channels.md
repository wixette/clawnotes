# 网关 ↔ 频道架构

## 依赖方向

**单向依赖：Gateway → Channels。** `src/channels/` 中没有任何文件导入 `src/gateway/` 的内容。网关通过从频道插件注册表中拉取来编排频道生命周期；频道与网关内部实现完全解耦。

```
Gateway (server.impl.ts)
  │ 创建
  ▼
ChannelManager (server-channels.ts)
  │ 从注册表加载插件
  ▼
Channel Plugin Registry (channels/plugins/index.ts)
  │ 每个插件实现
  ▼
ChannelPlugin interface (channels/plugins/types.plugin.ts)
```

## ChannelPlugin 契约

每个频道——无论是内置的还是外部扩展——都实现了 `ChannelPlugin<ResolvedAccount>`。该接口是一组可选的**适配器插槽**：

```typescript
type ChannelPlugin<ResolvedAccount> = {
  id: ChannelId;
  meta: ChannelMeta;                    // UI 标签、文档链接
  capabilities: ChannelCapabilities;    // 功能矩阵（线程、投票、回应等）

  // 必需
  config: ChannelConfigAdapter;         // 账户增删改查、启用/禁用

  // 生命周期
  gateway?: ChannelGatewayAdapter;      // 启动/停止监听器、扫码登录、登出
  setup?: ChannelSetupAdapter;          // 引导向导钩子
  auth?: ChannelAuthAdapter;            // 登录流程

  // 消息
  outbound?: ChannelOutboundAdapter;    // 发送文本/媒体/投票
  messaging?: ChannelMessagingAdapter;  // 目标解析

  // 安全
  security?: ChannelSecurityAdapter;    // 私聊策略、白名单
  pairing?: ChannelPairingAdapter;      // 白名单管理

  // 功能
  groups?: ChannelGroupAdapter;         // 提及要求、每群组工具策略
  commands?: ChannelCommandAdapter;     // 原生命令门控
  directory?: ChannelDirectoryAdapter;  // 用户/群组查找
  actions?: ChannelMessageActionAdapter;// 投票、回应、按钮
  heartbeat?: ChannelHeartbeatAdapter;  // 保活
  status?: ChannelStatusAdapter;        // 健康探测、账户快照
};
```

频道无需了解网关的任何信息。它们接收一个 `ChannelGatewayContext`，其中包含配置、中止信号、状态读写器，以及一个可选的 `channelRuntime` SDK 用于分发回复和解析路由。

## ChannelManager —— 网关的编排层

在网关启动期间于 `server.impl.ts` 中创建，代码位于 `server-channels.ts`。

```typescript
type ChannelManager = {
  startChannels(): Promise<void>;            // 自动启动所有已配置的频道
  startChannel(id, accountId?): Promise<void>;
  stopChannel(id, accountId?): Promise<void>;
  markChannelLoggedOut(id, cleared, accountId?): void;
  getRuntimeSnapshot(): ChannelRuntimeSnapshot;
  isManuallyStopped(id, accountId): boolean;
  resetRestartAttempts(id, accountId): void;
};
```

对于每个已配置的频道+账户组合，它会：
1. 从注册表加载 `ChannelPlugin`
2. 调用 `plugin.gateway.startAccount(ctx)` —— 频道开始监听（例如 Telegram 长轮询、Slack Socket Mode、WhatsApp webhook）
3. 跟踪 `ChannelAccountSnapshot`（enabled、configured、running、connected、lastError、reconnectAttempts）
4. 使用指数退避自动重启失败的频道
5. 管理中止信号以实现优雅关闭

网关还将频道操作暴露为 RPC 方法（`server-methods/channels.ts`）：`channels.status`（支持可选的深度探测/审计）、`channels.logout` 等。

## 频道注册与发现

`src/channels/plugins/index.ts` 维护活动插件列表。内置频道在启动时注册；外部插件通过 `discoverOpenClawPlugins()`（工作区 + 全局 npm）发现。频道排序在 `CHAT_CHANNEL_ORDER` 中硬编码。别名用于规范化输入（`imsg` → `imessage`）。

`src/channels/dock.ts` 提取轻量级的能力子集（allowlist、群组、线程、提及），用于跨切面功能，而无需引入完整的插件代码。

## 消息流：入站

```
外部平台 (Telegram, WhatsApp, Slack, ...)
  │ 频道专属监听器（由网关适配器启动）
  ▼
频道入站处理器 (例如 src/web/auto-reply/monitor/on-message.ts)
  │ 回声检测、群组门控、广播检查
  ▼
路由解析 (src/routing/resolve-route.ts)
  │ 绑定层级: peer → parent → guild+roles → guild → team → account → channel → default
  ▼
会话密钥派生 (src/routing/session-key.ts)
  │ 格式: agent:{agentId}:{channel}:{accountId}:{peerKind}:{peerId}
  ▼
自动回复分发 (src/auto-reply/dispatch.ts → reply/dispatch-from-config.ts)
  │ 触发 message_received 钩子，去重检查
  ▼
Agent 调用 (getReplyFromConfig → Pi/Claude 模型)
  │ 流式传输工具结果 → 块 → 最终回复
  ▼
回复分发器 (src/auto-reply/reply/reply-dispatcher.ts)
  │ 通过 Promise 链序列化负载，应用拟人延迟
  ▼
跨提供商路由决策
  │ 若发起频道 ≠ 当前表面 → routeReply()
  ▼
出站投递（见下文）
```

### 路由解析层级

当入站消息到达时，`resolveAgentRoute()` 按优先级顺序将其与 agent 绑定进行匹配：

1. **binding.peer** —— 直接对等方（私聊或特定群组）→ agent
2. **binding.peer.parent** —— 线程父级继承
3. **binding.guild+roles** —— Discord 服务器 + 成员角色
4. **binding.guild** —— 仅 Discord 服务器
5. **binding.team** —— MS Teams 团队
6. **binding.account** —— 频道 + 账户范围
7. **binding.channel** —— 频道级广播
8. **default** —— 后备 agent

### 会话范围

私聊会话范围可按 agent 配置：
- `main` —— 所有私聊共享一个会话
- `per-peer` —— 每个发送者一个会话
- `per-channel-peer` —— 每个发送者每个频道一个会话
- `per-account-channel-peer` —— 完全隔离

会话元数据（`src/channels/session.ts`）记录 `lastChannel`、`lastTo`、`lastAccountId`，以便回复正确路由回去。

### 广播

`maybeBroadcastMessage()` 检查 `cfg.broadcast[peerId]` 中的 agent ID 列表。如果存在，消息会以隔离的会话密钥并行扇出到所有列出的 agent。正常的分发流程将被跳过。

## 消息流：出站

```
回复分发器或网关 RPC (send, chat.send)
  │
  ▼
deliverOutboundPayloads() (src/infra/outbound/deliver.ts)
  │ 预写队列在发送前持久化负载
  │ 触发 message_sending 钩子（可取消/修改）
  ▼
loadChannelOutboundAdapter() (src/channels/plugins/outbound/load.ts)
  │ 加载频道专属出站处理器
  ▼
频道出站适配器
  │ sendText() / sendMedia() / sendPayload() / sendPoll()
  │ 处理平台格式化（Telegram 用 HTML，Signal 用 markdown 等）
  │ 遵守平台分块限制（频道专属 chunker）
  ▼
外部平台 API
  │
  ▼
触发 message_sent 钩子
会话镜像（追加到对话记录）
投递队列确认
```

### 出站适配器契约

```typescript
type ChannelOutboundAdapter = {
  deliveryMode: "direct" | "gateway" | "hybrid";
  chunker?: (text: string, limit: number) => string[];
  textChunkLimit?: number;
  chunkerMode?: "text" | "markdown";
  resolveTarget?: (cfg, to, allowFrom, accountId) => { ok, to } | { ok: false, error };
  sendText?: (ctx) => Promise<OutboundDeliveryResult>;
  sendMedia?: (ctx) => Promise<OutboundDeliveryResult>;
  sendPayload?: (ctx) => Promise<OutboundDeliveryResult>;
  sendPoll?: (ctx) => Promise<ChannelPollResult>;
};
```

**投递模式**：`direct` —— 频道通过自身 API 发送（WhatsApp、Telegram）。`gateway` —— 消息通过网关守护进程路由（Discord、Slack socket）。`hybrid` —— 运行时选择。

### 预写队列

`deliver.ts` 在发送前将负载持久化到投递队列。崩溃时，未确认的负载在重启后会重新投递。Cron 投递可通过 `skipQueue: true` 绕过队列。

## 白名单与安全

`src/channels/allow-from.ts` 和 `allowlist-match.ts` 实现了按频道、按账户的访问控制：

- **私聊策略**：`allowlist`（仅允许列表中的发送者）或 `denylist`（阻止列表中的发送者，允许其余人）
- **群组白名单**：按群组的白名单，回退到频道白名单
- **匹配规则**：精确 ID → 显示名称（如果启用）→ 通配符 `"*"`
- **群组限制**：`resolveRequireMention()` 控制群组中是否需要 @提及
- **工具策略**：`resolveToolPolicy()` 限制每个群组的工具访问权限

## 传输健康监测

`src/channels/transport/stall-watchdog.ts` 监控入站连接的活跃度：

```typescript
createArmableStallWatchdog({
  label: "telegram-account-123",
  timeoutMs: 30_000,
  checkIntervalMs: 5_000,
  onTimeout: (meta) => { /* 重启监听器 */ }
});
```

监听器启动时激活，每次收到入站消息时刷新，空闲过长时触发回调。网关适配器使用它来检测停滞的连接并触发重启。

## 账户快照

`ChannelAccountSnapshot` 捕获每个频道+账户的运行时状态：

```typescript
{
  accountId, name, enabled, configured, linked, running, connected,
  tokenStatus: "available" | "configured_unavailable" | "missing",
  lastConnectedAt, lastMessageAt, lastError, reconnectAttempts,
  allowFrom, dmPolicy, mode,
  probe?, audit?   // 来自 status 适配器
}
```

`projectSafeChannelAccountSnapshotFields()` 过滤敏感值，用于 `status --all` 的显示。

## 外部插件 SDK

外部频道插件（扩展）通过插件 SDK（`src/plugin-sdk/channel-lifecycle.ts`）接收 `channelRuntime` 上下文：

```typescript
channelRuntime: {
  reply: { dispatchReplyWithBufferedBlockDispatcher() },
  routing: { resolveAgentRoute() },
  session: { recordInboundSession(), ... },
  media: { fetchRemoteMedia(), ... },
  commands: { authorizeCommand(), ... },
  groups: { resolveRequireMention(), ... },
  pairing: { resolveAllowFrom(), ... },
}
```

这使得扩展频道可以分发 AI 回复、解析路由、管理会话和获取媒体，而无需导入任何网关内部实现。

## Hook 集成点

插件和技能通过以下钩子接入消息生命周期：

| 钩子 | 触发时机 | 是否可修改？ |
|------|------|-------------|
| `message_received` | 入站消息到达 | 否（仅通知） |
| `message_sending` | 投递之前 | 是 —— 可取消或修改负载 |
| `message_sent` | 成功投递之后 | 否（仅通知） |

## 使用场景：Bot 账户 vs 用户自有账户

`ChannelPlugin` 契约刻意设计为**与账户类型无关**。网关调用相同的 `plugin.outbound.sendText()`，无论底层账户是 bot 还是用户的个人账户。区别完全在于频道的认证方式。

### 模式 A：Bot 账户 —— "你与之对话的助手"

Agent 拥有自己独立的身份。用户与 bot 对话；bot 以自身身份回复。

频道：**Telegram**（bot token）、**Discord**（bot token）、**Slack**（botToken，默认）。

### 模式 B：用户自有账户 —— "代你行事的助手"

Agent 以*用户身份*登录。Agent 发送的消息**来自用户自己的手机号或账户**。接收者看到的是用户，而非 bot。

频道：**WhatsApp**（通过 Baileys 扫码配对）、**Signal**（signal-cli 使用用户的号码）、**iMessage**（本地 Mac 访问或 BlueBubbles 桥接）、**Zalo Personal**（通过 zca-js 扫码登录）、**Matrix**（homeserver + userId + token，可以是个人账户）。

**Slack** 属于混合模式 —— `userToken` 启用模式 B（以用户身份发帖），`botToken` 使用模式 A。

### 各频道账户类型矩阵

| 频道 | 账户类型 | 认证方式 | 发送身份 |
|---------|-------------|-------------|----------|
| WhatsApp | 用户自有 | 扫码配对 | 用户手机号 |
| Signal | 用户自有 | signal-cli（用户号码） | 用户的 Signal 身份 |
| iMessage | 用户自有 | 本地 Mac / BlueBubbles | 用户的 iMessage 账户 |
| Zalo Personal | 用户自有 | 扫码配对 | 用户的 Zalo 账户 |
| Matrix | 可配置 | homeserver + userId + token | 配置的用户或 bot |
| Slack | 双模式 | botToken 或 userToken | 取决于 token 类型 |
| Telegram | 仅 Bot | Bot token | Bot 账户 |
| Discord | 仅 Bot | Bot token | Bot 账户 |
| Voice Call | 租用号码 | 服务商凭据（Twilio 等） | 服务商电话号码 |

### 响应式消息（自动回复）

两种模式都通过 `auto-reply` 子系统支持**响应式消息**。无论账户类型如何，入站流程都是相同的：

1. 频道监听器接收消息（以 bot 身份，或以用户身份监控自己的收件箱）
2. 路由解析 → agent 调用 → 回复分发 → 出站投递

对于用户账户频道（WhatsApp、Signal、iMessage），这意味着 agent 监控用户的入站消息并自动以用户账户回复。回声检测（`src/web/auto-reply/monitor/on-message.ts`）防止 agent 回复自己的出站消息。

WhatsApp 还支持 `selfChatMode` 选项，用户和 agent 共享同一个 WhatsApp 账户——agent 在同一号码内区分"来自用户的消息"和"来自联系人的消息"。

### 主动式消息（定时任务和网关发送）

两种模式也都支持**主动式消息** —— agent 在没有入站触发的情况下主动发起对话。

**Cron**（`src/cron/`）：Agent 可以向任何频道的任何接收者发送定时消息。投递配置指定：
- `delivery.channel` —— 目标频道（默认为最后一个入站频道）
- `delivery.to` —— 目标接收者（可以是任意值）
- `delivery.accountId` —— 使用哪个账户发送
- 模式：`announce`（发送到频道）、`webhook`（POST 到 URL）、`none`（抑制）

**网关 `send` RPC**（`src/gateway/server-methods/send.ts`）：可以向任何已配置频道上的任意接收者推送消息。不限制账户类型——bot 账户和用户账户都支持。

这意味着以下两种情况都受支持：
- Agent 按计划通过 WhatsApp 主动联系朋友（使用用户自己的号码）
- Agent 在 cron 间隔通过 bot 账户发送 Discord 通知

### 安全边界：白名单与配对

对于用户账户频道，关键的安全机制是**白名单和配对** —— 而非账户类型本身。

- `dmPolicy: "pairing"` —— 未知发送者必须在 agent 代表用户自动回复之前获得批准
- `dmPolicy: "allowlist"` —— 仅明确列出的发送者会收到回复
- `dmPolicy: "denylist"` —— 阻止特定发送者，允许其余人
- 群组级工具策略限制 agent 在特定群聊中可以做什么
- 提及要求（`resolveRequireMention`）控制群组中是否需要 @提及

这防止了 agent 在用户账户模式下自动回复用户通讯录中的每个人。

### 为什么架构不区分这两种模式

`ChannelPlugin` 适配器（`gateway.startAccount`、`outbound.sendText`、`security.resolveDmPolicy`）对两种模式完全相同。通过扫码以用户身份认证的频道和通过 bot token 认证的频道实现相同的接口。网关编排器不知道也不关心频道使用哪种模式——它只是调用适配器方法。这是有意为之的设计：插件契约从一开始就被构建为与账户类型无关。

## 总结

网关是**编排器** —— 它管理频道生命周期、暴露 RPC 方法、并串联消息管道。频道是**插件** —— 实现了明确契约的无状态适配器。路由层（`src/routing/`）和出站投递基础设施（`src/infra/outbound/`）作为共享管道位于它们之间。依赖严格向下流动：Gateway → Channels/Routing/Outbound。频道永远不会反向依赖网关。

该架构通过同一套插件接口支持两种一等用例：**"你与之对话的助手"**（bot 账户）和**"代你行事的助手"**（用户自有账户），同时支持响应式（自动回复）和主动式（cron/send）消息。
