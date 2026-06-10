# 任务与流程

持久化异步工作追踪系统。在 20260405 快照中引入。实现位于 [`src/tasks/`](../openclaw-snapshots/20260605/src/tasks/)（44 个文件）。

## 用途

Agent 可以派生出超出单个对话轮次的工作 — 子 Agent 运行、后台生成任务、ACP 驱动的流程。任务系统为这些工作赋予持久化身份，提供可查询的状态、消息频道投递，以及父/子流程分组。

## 核心概念

### 任务（Task）

单个异步工作单元。

```
queued → running → succeeded
                 → failed
                 → timed_out
                 → cancelled
                 → lost
```

`TaskRecord` 关键字段：
- `taskId` — 唯一标识符
- `status` — 当前生命周期状态
- `runtime` — `"subagent"` | `"acp"` | `"cli"` | `"cron"`
- `agentId`、`sessionId` — 所属 Agent/会话
- `flowId` — 所属流程（可选）
- `notifyPolicy` — `"done_only"` | `"state_changes"` | `"silent"`
- `deliveryStatus` — 状态更新是否已发送到频道

### 流程（Flow）

具有共同目标的有序任务集合。

```
TaskFlowRecord:
  flowId、agentId、sessionId
  goal: string           — 人类可读描述
  status: "running" | "succeeded" | "failed" | "blocked" | "cancelled"
  blockedByTaskId?       — 当前阻塞进度的任务
  revision: number       — 每次状态变更时递增（乐观并发控制）
```

流程采用阻塞语义：当某个必要任务失败时，流程进入"blocked"状态，而非自动转为终态。

## 存储

SQLite 持久化，带审计跟踪：

- `task-registry.store.sqlite.ts` — 任务记录 + 投递状态
- `task-flow-registry.store.sqlite.ts` — 流程记录 + 成员任务

两个存储均支持基于保留策略的过期清理。

## 投递

当任务状态变更时，投递运行时（`task-registry-delivery-runtime.ts`）向发起频道发送状态更新：

- 通过 `SessionBindingService` 解析（来自父会话的频道 + 对等方）
- 按任务跟踪投递状态：`pending` → `delivered` / `session_queued` / `failed` / `parent_missing` / `not_applicable`
- `notifyPolicy` 控制哪些状态转换触发投递

## 插件 API

插件通过运行时 API 访问任务：

```typescript
api.runtime.tasks.runs     // BoundTaskRunsRuntime — 创建/取消/列出当前 Agent 的任务运行
api.runtime.tasks.flows    // BoundTaskFlowsRuntime — 创建/管理流程
```

SDK 导出的关键类型：`TaskRunDetail`、`TaskFlowDetail`、`TaskFlowView`、`TaskRunView`、`TaskStatus`、`TaskNotifyPolicy`、`PluginRuntimeTasks`。

## 崩溃恢复

`task-registry.reconcile.ts` 处理崩溃恢复：在意外关闭后，下次启动时将遗留在 `running` 状态的任务转换为 `lost`。

## 关键文件

| 文件 | 用途 |
|------|------|
| [`src/tasks/task-registry.ts`](../openclaw-snapshots/20260605/src/tasks/task-registry.ts) | 核心内存任务注册表 + 生命周期 |
| [`src/tasks/task-executor.ts`](../openclaw-snapshots/20260605/src/tasks/task-executor.ts) | 状态机 + 执行策略 |
| [`src/tasks/task-flow-registry.ts`](../openclaw-snapshots/20260605/src/tasks/task-flow-registry.ts) | 流程生命周期 + 阻塞语义 |
| [`src/tasks/task-registry-delivery-runtime.ts`](../openclaw-snapshots/20260605/src/tasks/task-registry-delivery-runtime.ts) | 状态更新的频道投递 |
| [`src/tasks/task-registry.store.sqlite.ts`](../openclaw-snapshots/20260605/src/tasks/task-registry.store.sqlite.ts) | 任务的 SQLite 持久化 |
| [`src/tasks/task-flow-registry.store.sqlite.ts`](../openclaw-snapshots/20260605/src/tasks/task-flow-registry.store.sqlite.ts) | 流程的 SQLite 持久化 |
| [`src/tasks/task-registry.reconcile.ts`](../openclaw-snapshots/20260605/src/tasks/task-registry.reconcile.ts) | 崩溃恢复（running → lost） |
| [`src/tasks/task-owner-access.ts`](../openclaw-snapshots/20260605/src/tasks/task-owner-access.ts) | 基于所有权的任务访问控制 |
