# 自动回复系统

处理异步消息处理、队列管理、广播群组、斜杠命令和回复投递。这是"消息到达"和"Agent 运行"之间的层 — 它决定 Agent *何时*、*如何*以及*是否*应该回复。

## 管线概览

```
Inbound Message
  ↓
Finalize context (sanitize, normalize newlines, strip system tags)
  ↓
Media/link understanding (if attachments)
  ↓
Pre-agent hooks
  ↓
Session state (load/create sender session)
  ↓
Model override (if /reset-model)
  ↓
Resolve model + fallback chain
  ↓
Extract directives (/queue, /think, /reason, /send)
  ↓
Route decision: DIRECT REPLY vs. QUEUE
  ├── Direct: agent busy = false → run immediately
  └── Queue: agent busy = true → enqueue, drain later
  ↓
Run agent (with directives applied)
  ↓
Emit payloads (text, audio, media, reasoning blocks)
  ↓
Drain followup queue (if items pending)
  ↓
Deliver reply to channel
```

## 队列系统 (`reply/queue/`)

### 队列模式

| 模式 | 行为 |
|------|----------|
| `steer` | 将排队的消息作为引导输入注入正在运行的 Agent |
| `followup` | 在当前回合完成后作为独立的 Agent 回合运行 |
| `collect` | 将所有排队的消息合并为一个提示词 |
| `steer-backlog` | 引导 + 在下一回合重放积压 |
| `interrupt` | 中止当前运行，使用排队的消息重新开始 |
| `queue` | 简单 FIFO 队列 |

### 配置

通过内联指令或配置：
```
/queue steer debounce:500ms cap:10 drop:old
```

- **debounceMs**：排空前等待时间（合并快速连续的消息）
- **cap**：队列最大条目数
- **dropPolicy**：`old`（丢弃最旧的）、`new`（拒绝新的）、`summarize`（将旧消息压缩为摘要）

### 去重

- **消息 ID**：提供者分配的 ID（TTL 缓存：5 分钟，最大 10K 条目）
- **提示词**：无消息 ID 时回退到内容哈希
- **无**：跳过去重

### 排空循环

```
beginQueueDrain() → lock queue, set draining=true
  while queue.items.length > 0:
    wait debounce interval
    if mode=collect:
      combine all prompts → run once
    else:
      drain next item → run agent
  finally:
    draining = false
    reschedule if new items arrived during drain
```

跨频道检测：如果排队的条目跨越多个群组/频道，则逐个处理。

## 广播群组

### 激活模式

| 模式 | 行为 |
|------|----------|
| `mention`（默认） | 仅在被显式 @提及或接到指令时回复 |
| `always` | 回复群组中的所有消息 |

通过配置或 `/activation mention|always` 命令按频道/群组控制。

### 群组上下文注入

在群组中每个回合，系统提示词会添加：
```
You are in the Telegram group 'Engineering'. Participants: Alice, Bob, Claire.
Your replies are automatically sent to the group.
```

群组中的首次回合会触发一个介绍提示词，以避免私聊风格的问候。

### 群组路由

- 追踪来源频道、目标、话题 ID、账户 ID
- 将回复路由回相同的群组/话题
- 支持原生线程（Telegram 话题 ID、Slack thread_ts、Matrix 线程事件）

## 斜杠命令（约 300+）

注册在 `commands-registry.ts` + `commands-registry.data.ts`（21 KB）中。

**类别**：会话控制（`/reset`、`/new`、`/stop`）、模型（`/think`、`/reason`、`/model`、`/verbose`）、策略（`/send allow|deny`、`/activation`、`/elevated`）、信息（`/status`、`/context`、`/whoami`、`/usage`）、Agent 控制（`/subagents`、`/queue`、`/compact`、`/bash`）、路由（`/dock-telegram`、`/dock-discord`、`/dock-slack`）、插件命令。

**授权**：每个命令的认证级别（owner、DM、group）、功能门控（配置标志、调试模式、bash 启用）。

## 模型回退

当主模型失败时，自动切换到回退链：

- 追踪尝试的提供者/模型/错误码/错误
- 生成用户通知：`"↪️ Model Fallback: claude-3-5-sonnet (selected gpt-4; unavailable)"`
- 回退解决后清除通知
- 失败原因：rate_limit、unauthorized、unavailable、timeout、cost_limit

## DM / 发送策略

控制是否允许自动回复：

- `messages.sendPolicy.allow`（布尔值）— 全局默认
- 按 Agent / 按频道覆盖
- 按会话覆盖，通过 `/send allow|deny|inherit`
- 每次投递回复前检查

## 中止处理

检测 20+ 种语言的"停止"指令（78+ 触发短语，包括"stop"、"esc"、"停止"、"やめて"）：

1. 立即停止子 Agent
2. 持久化中止截止时间戳（忽略更早的消息）
3. 清空会话队列
4. 将 Pi 运行标记为已中止

## 并发模型

- **每会话单 Agent**：同一时间只有一个运行；后续消息进入队列
- **多会话并行**：不同发送者 = 不同会话 = 并发运行
- **非阻塞排空**：入队立即返回；排空在后台异步运行
- **工具并行**：待处理的工具任务在 `Set<Promise>` 中追踪，在最终化前等待完成

## 回复投递与流式传输

- **块流式传输**：将大型响应分成更小的"块"用于流式 UI
- **块合并器**：在可能时合并多个负载
- **回复线程**：解析回复模式（原生线程、直接回复、首条消息）
- **音频标签**：按频道将音频格式化为语音消息或文件附件
- **来源路由**：提取/应用来源频道元数据用于跨频道回复

## 消息清理 (`inbound-text.ts`)

- 去除 `[System Message]` → `(System Message)`
- 中和 `System:` 行前缀（提示词注入防护）
- 标准化换行符（CRLF/CR → LF）

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/auto-reply/reply/get-reply.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/get-reply.ts) | 主管线入口点 |
| [`src/auto-reply/reply/get-reply-run.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/get-reply-run.ts) | 带指令执行回复 |
| [`src/auto-reply/reply/agent-runner.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/agent-runner.ts) | Agent 执行编排器 |
| [`src/auto-reply/reply/agent-runner-execution.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/agent-runner-execution.ts) | 回退重试循环 |
| [`src/auto-reply/reply/queue/types.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/queue/types.ts) | QueueMode、QueueSettings、FollowupRun |
| [`src/auto-reply/reply/queue/enqueue.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/queue/enqueue.ts) | 带去重和丢弃策略的入队 |
| [`src/auto-reply/reply/queue/drain.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/queue/drain.ts) | 异步队列排空循环 |
| [`src/auto-reply/reply/groups.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/groups.ts) | 群组上下文、激活、提及检测 |
| [`src/auto-reply/reply/abort.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/abort.ts) | 中止触发检测和执行 |
| [`src/auto-reply/reply/reply-delivery.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/reply-delivery.ts) | 将回复路由到频道 |
| [`src/auto-reply/reply/block-reply-pipeline.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/block-reply-pipeline.ts) | 流式负载构建器 |
| [`src/auto-reply/commands-registry.ts`](../openclaw-snapshots/20260312/src/auto-reply/commands-registry.ts) | 300+ 命令定义 |
| [`src/auto-reply/commands-registry.data.ts`](../openclaw-snapshots/20260312/src/auto-reply/commands-registry.data.ts) | 命令元数据 |
| [`src/auto-reply/reply/session.ts`](../openclaw-snapshots/20260312/src/auto-reply/reply/session.ts) | 会话状态初始化/加载 |
| [`src/auto-reply/fallback-state.ts`](../openclaw-snapshots/20260312/src/auto-reply/fallback-state.ts) | 回退尝试追踪 |
| [`src/auto-reply/send-policy.ts`](../openclaw-snapshots/20260312/src/auto-reply/send-policy.ts) | 发送策略解析 |
