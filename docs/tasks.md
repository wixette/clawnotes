# Tasks & Flows

Durable async work tracking. Introduced in the 20260405 snapshot. Implementation: [`src/tasks/`](../openclaw-snapshots/20260405/src/tasks/) (44 files).

## Purpose

Agents can spawn work that outlives a single conversation turn — subagent runs, background generation jobs, ACP-driven pipelines. The tasks system gives that work a persistent identity with queryable status, delivery to messaging channels, and parent/child flow grouping.

## Core Concepts

### Task

A single unit of async work.

```
queued → running → succeeded
                 → failed
                 → timed_out
                 → cancelled
                 → lost
```

Key fields on `TaskRecord`:
- `taskId` — unique identifier
- `status` — current lifecycle state
- `runtime` — `"subagent"` | `"acp"` | `"cli"` | `"cron"`
- `agentId`, `sessionId` — owning agent/session
- `flowId` — parent flow (optional)
- `notifyPolicy` — `"done_only"` | `"state_changes"` | `"silent"`
- `deliveryStatus` — whether a status update has been sent to the channel

### Flow

An ordered collection of tasks with a shared goal.

```
TaskFlowRecord:
  flowId, agentId, sessionId
  goal: string           — human-readable description
  status: "running" | "succeeded" | "failed" | "blocked" | "cancelled"
  blockedByTaskId?       — which task is currently blocking progress
  revision: number       — incremented on each state change (optimistic concurrency)
```

Flows use blocking semantics: a flow is "blocked" when a required task fails rather than reaching a terminal state automatically.

## Storage

SQLite-backed with audit trails:

- `task-registry.store.sqlite.ts` — task records + delivery state
- `task-flow-registry.store.sqlite.ts` — flow records + member tasks

Both stores support retention-based cleanup after configurable durations.

## Delivery

When a task changes state, the delivery runtime (`task-registry-delivery-runtime.ts`) sends a status update to the originating channel:

- Resolved via `SessionBindingService` (channel + peer from the parent session)
- Delivery state tracked per task: `pending` → `delivered` / `session_queued` / `failed` / `parent_missing` / `not_applicable`
- `notifyPolicy` controls which transitions trigger delivery

## Plugin API

Plugins access tasks via the runtime API:

```typescript
api.runtime.tasks.runs     // BoundTaskRunsRuntime — create/cancel/list task runs
api.runtime.tasks.flows    // BoundTaskFlowsRuntime — create/manage flows
```

Key SDK exports: `TaskRunDetail`, `TaskFlowDetail`, `TaskFlowView`, `TaskRunView`, `TaskStatus`, `TaskNotifyPolicy`, `PluginRuntimeTasks`.

## Reconciliation

`task-registry.reconcile.ts` handles crash recovery: tasks left in `running` state after an unexpected shutdown are transitioned to `lost` on next startup.

## Key Files

| File | Purpose |
|------|---------|
| [`src/tasks/task-registry.ts`](../openclaw-snapshots/20260405/src/tasks/task-registry.ts) | Core in-memory task registry + lifecycle |
| [`src/tasks/task-executor.ts`](../openclaw-snapshots/20260405/src/tasks/task-executor.ts) | State machine + execution policy |
| [`src/tasks/task-flow-registry.ts`](../openclaw-snapshots/20260405/src/tasks/task-flow-registry.ts) | Flow lifecycle + blocking semantics |
| [`src/tasks/task-registry-delivery-runtime.ts`](../openclaw-snapshots/20260405/src/tasks/task-registry-delivery-runtime.ts) | Channel delivery of status updates |
| [`src/tasks/task-registry.store.sqlite.ts`](../openclaw-snapshots/20260405/src/tasks/task-registry.store.sqlite.ts) | SQLite persistence for tasks |
| [`src/tasks/task-flow-registry.store.sqlite.ts`](../openclaw-snapshots/20260405/src/tasks/task-flow-registry.store.sqlite.ts) | SQLite persistence for flows |
| [`src/tasks/task-registry.reconcile.ts`](../openclaw-snapshots/20260405/src/tasks/task-registry.reconcile.ts) | Crash recovery (running → lost) |
| [`src/tasks/task-owner-access.ts`](../openclaw-snapshots/20260405/src/tasks/task-owner-access.ts) | Ownership-scoped task access |
