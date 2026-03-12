# Pi SDK 与扩展

## 什么是 Pi？

Pi 是 **Anthropic 的 Agent 式 AI 框架**，面向 Claude 模型。由以下 npm 包组成：

- `@mariozechner/pi-agent-core`（v0.57.1）— 核心 Agent 执行
- `@mariozechner/pi-ai`（v0.57.1）— AI/模型集成
- `@mariozechner/pi-coding-agent`（v0.57.1）— 编程 Agent 能力
- `@mariozechner/pi-tui`（v0.57.1）— 终端 UI

OpenClaw **直接嵌入 Pi** 到其 Agent 运行时中（因此称为 "pi-embedded-runner"）。Pi 不是一个独立进程或角色——它是每个嵌入式 Agent 内部的执行引擎。

## Pi 与 Agent 的关系

- **Agent**（来自配置）= 身份、工作区、模型、工具、技能、沙箱、绑定
- **Pi 运行器** = 实现 Agent 行为的执行引擎
- **Agent 作用域**解析配置属性 → Pi 运行器执行它们

```
Agent Config → resolveAgentConfig() → Pi Embedded Runner → Model API
```

运行时类型：
- `{ type: "embedded" }` — 使用 Pi 嵌入式运行器（默认，大多数 Agent）
- `{ type: "acp" }` — 通过 Agent Communication Protocol 的外部运行时

## 扩展系统

Pi 提供基于事件驱动的 **ExtensionAPI** 系统。扩展通过 `api.on(eventName, handler)` 钩入 Agent 生命周期事件。

扩展上下文（`ctx`）包含：`sessionManager`、`model`（当前 LLM 元数据）、`modelRegistry`（API Key + 能力）。

### 压缩安全扩展

**文件**：[`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/compaction-safeguard.ts)

钩入 `session_before_compact` 以自定义对话历史在压缩前的摘要方式。

**功能**：
- 分割近期轮次以在摘要中逐字保留
- 强制结构化摘要章节：
  - 已做的决策
  - 待办事项
  - 约束/规则
  - 待处理的用户请求
  - 精确标识符（文件路径、URL、ID）
- 审计摘要质量（通过 `qualityGuard` 可选重试循环）
- 从 AGENTS.md 注入工作区关键规则
- 当新内容超出上下文预算时裁剪旧历史（最大占窗口的 50%）

**标识符保留策略**：
- `"strict"` — 强制标识符的原文保留
- `"custom"` — 运营者自定义保留规则
- `"off"` — 宽松模式（可能丢失标识符）

### 上下文裁剪扩展

**文件**：[`src/agents/pi-extensions/context-pruning/extension.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/context-pruning/extension.ts)

钩入 `context` 事件，在请求时上下文构建过程中裁剪旧的工具结果。轻量级的逐请求优化（不同于压缩会重写磁盘历史）。

**模式**：`"off"`、`"cache-ttl"`（当上次 API 调用 + TTL 已过期时裁剪）。

**配置**：工具允许/拒绝列表、软截断（每个结果最大字符数）、硬清除（替换为占位符）。

减少重复工具调用的 Token 用量，而不触及磁盘数据。

## 嵌入式运行器架构

**文件**：[`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run.ts)

主编排循环，负责：

1. 解析工作区、Agent 配置、模型、认证配置
2. 运行插件钩子（`before_model_resolve`、`before_agent_start`）
3. 管理模型降级链（失败时重试）
4. 处理认证配置轮换和冷却
5. 通过 `runEmbeddedAttempt()` 运行实际的 API 请求
6. 上下文溢出时管理压缩
7. 返回载荷、元数据和用量统计

### 请求执行（`run/attempt.ts`）

单次 API 调用 + 工具使用循环：

1. 创建/初始化 Pi Agent 会话
2. 解析工具（SDK + OpenClaw + 插件工具）
3. 构建带上下文注入的系统提示词
4. 管理会话历史和压缩
5. 订阅会话事件（`subscribeEmbeddedPiSession()`）
6. 流式传输模型响应，执行工具调用，插入结果
7. 处理推理/思考块
8. 收集消息工具发送和定时任务触发

### 流式处理与回调（`pi-embedded-subscribe.ts`）

事件订阅模型：

| 事件 | 触发时机 |
|------|---------|
| `onAssistantMessageStart()` | Assistant 开始响应 |
| `onPartialReply(text)` | 文本流分块 |
| `onToolResult(payload)` | 工具执行完毕并返回结果 |
| `onBlockReply(payload)` | 工具结果块就绪 |
| `onBlockReplyFlush()` | 下一个工具执行前刷新 |
| `onReasoningStream(text)` | 扩展思考分块 |
| `onReasoningEnd()` | 推理块关闭 |
| `onAgentEvent(evt)` | 内部生命周期事件 |

状态管理：缓冲文本分块，感知内联代码段，跨分块边界跟踪思考/最终标签边界，消息工具发送去重。

## 关键类型

### `RunEmbeddedPiAgentParams`
```typescript
{
  sessionId, sessionKey, agentId,
  messageChannel, messageProvider, accountId, peer,
  prompt, images, provider, model, thinkLevel,
  config, skillsSnapshot, clientTools,
  callbacks: { onPartialReply, onBlockReply, onToolResult, onReasoningStream },
  sandbox, execution, timeout
}
```

### `EmbeddedPiRunResult`
```typescript
{
  payloads: Array<{text?, mediaUrl?, replyToId?, isError?}>,
  meta: {durationMs, agentMeta, aborted, error, stopReason},
  didSendViaMessagingTool, messagingToolSentTexts,
  successfulCronAdds
}
```

### `EmbeddedPiAgentMeta`
```typescript
{
  sessionId, provider, model, compactionCount,
  usage: {input, output, cacheRead, cacheWrite, total},
  promptTokens
}
```

## 关键文件

| 文件 | 用途 |
|------|------|
| [`src/agents/pi-embedded-runner/run.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run.ts) | 主编排器（降级、压缩） |
| [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run/attempt.ts) | 单次 API 请求 + 工具循环 |
| [`src/agents/pi-embedded-runner/extensions.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/extensions.ts) | 扩展工厂构建器 |
| [`src/agents/pi-embedded-runner/compact.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/compact.ts) | 压缩触发 + 扩展调用 |
| [`src/agents/pi-embedded-runner/model.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/model.ts) | 模型解析 |
| [`src/agents/pi-embedded-runner/system-prompt.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/system-prompt.ts) | 系统消息构建 |
| [`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/compaction-safeguard.ts) | 历史摘要质量保障 |
| [`src/agents/pi-extensions/context-pruning/extension.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/context-pruning/extension.ts) | 逐请求上下文优化 |
| [`src/agents/pi-embedded-subscribe.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-subscribe.ts) | 流式事件订阅 |
| [`src/agents/pi-embedded-messaging.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-messaging.ts) | 消息工具识别 |
