# 会话、短期记忆与长期记忆

这是 Agent 连续性最关键的子系统。会话提供**短期记忆**（当前对话的上下文窗口），而记忆系统提供**长期记忆**（跨对话持久化的可搜索知识）。

## 典型会话流程（端到端）

```
User sends message (via any channel)
  ↓
Gateway validates, parses attachments, resolves sessionKey
  ↓
Session Store lookup (from 45s cache or disk)
  ├─ Existing session → load SessionEntry
  └─ New session → create UUID, allocate JSONL transcript file
  ↓
acquireSessionWriteLock() → file-based PID lock on {sessionFile}.lock
  ↓
SessionManager.open(sessionFile)
  ├─ Parse JSONL header + all message lines
  ├─ Build in-memory DAG via parentId chain
  └─ Track leafId for next append
  ↓
prepareSessionManagerForRun()
  └─ Reset stale sessions (header-only, no assistant message yet)
  ↓
Append user message to transcript (JSONL)
  ↓
Context Assembly Pipeline (see below)
  ↓
Build system prompt (base + agent config + bootstrap files + skills)
  ↓
agent.start(messages) → stream to model API
  ↓
Model generates response (text + tool calls)
  ↓
For each tool call:
  ├─ Execute tool
  ├─ Append tool result to transcript (as user-role message)
  └─ Feed result back into context for next model turn
  ↓
Append final assistant message to transcript
  ↓
Release write lock
  ↓
Update SessionEntry (updatedAt, totalTokens, compactionCount)
  ↓
Save session store to disk + update cache
  ↓
Return formatted response to channel
```

## 会话存储与持久化

### 存储结构

一个 Agent 的所有会话存储在 `~/.openclaw/agents/{agentId}/sessions/sessions.json` 中的单一 JSON 字典里，以规范化的 sessionKey（小写、去空格）为键。

每个 `SessionEntry` 包含：

| 字段 | 用途 |
|------|------|
| `sessionId` | UUID |
| `updatedAt` | 最后活动时间戳 |
| `sessionFile` | JSONL 会话记录文件路径 |
| `channel`、`lastChannel` | 创建时和最后活跃的频道（用于跨频道路由） |
| `lastTo`、`lastAccountId` | 最后接收者 + 账户（用于响应路由） |
| `lastThreadId` | 最后的话题/主题 ID |
| `label` | 用户友好名称 |
| `model`、`modelProvider` | 选定的 LLM |
| `thinkingLevel` | 扩展思考配置 |
| `compactionCount` | 压缩次数 |
| `totalTokens` | Token 用量估计 |

### 45 秒 TTL 缓存

会话存储频繁从磁盘读取。为减少 I/O 开销：

- 缓存以存储文件路径为键
- **命中条件**：文件 mtime + 大小未变 且 缓存时间 < 45 秒
- **写穿透**：保存后同时更新对象缓存和序列化 JSON 缓存
- 可通过 `OPENCLAW_SESSION_CACHE_TTL_MS` 配置
- 竞争窗口：多个进程最多可能看到 45 秒的过期数据；写锁保护实际的变更操作

### 写锁

基于文件的锁，位于 `{sessionFile}.lock`：

- 通过 `fs.open(..., "wx")` 独占创建——在所有操作系统上原子执行
- 锁文件包含 `{pid, createdAt, starttime}` 用于过期检测
- **过期阈值**：30 分钟（通过 `/proc/pid/stat` starttime 比较检测死进程）
- **可重入**：同一 PID 可多次获取（引用计数）
- **看门狗**：60 秒间隔检查挂起的锁，持有超过 5 分钟则强制释放
- 信号处理器（SIGINT/SIGTERM）在退出时释放锁

## JSONL 会话记录格式

每个会话是一个 `.jsonl` 文件，每行一个 JSON 对象：

**头部（第 1 行）**：
```json
{"type":"session","version":4,"id":"uuid","timestamp":"2026-03-12T...","cwd":"/path"}
```

**消息行**：
```json
{"type":"message","id":"msg-uuid","parentId":"parent-uuid","message":{"role":"user","content":[...],"timestamp":1234567890}}
{"type":"message","id":"msg-uuid2","parentId":"msg-uuid","message":{"role":"assistant","content":[...],"stopReason":"stop"}}
```

**压缩标记**：
```json
{"type":"compaction","id":"compact-uuid","timestamp":"...","reason":"overflow"}
```

**关键不变量**：`parentId` 链形成 DAG（有向无环图）。每条消息必须通过 `SessionManager.appendMessage()` 链接到其父消息。链断裂会导致压缩/历史遍历失效。工具结果作为 **user 角色消息**存储，`parentId` 指向 Assistant 的工具调用消息。

### 会话 Key 生成

规范格式：`agent:{agentId}:{rest}`

| 作用域 | Key 格式 |
|--------|---------|
| 私信 | `agent:{agentId}:{provider}:direct:{userId}` |
| 群组 | `agent:{agentId}:{provider}:group:{groupId}` |
| 频道 | `agent:{agentId}:{provider}:channel:{channelId}` |
| 话题 | `...:{base}:thread:{threadId}` |
| 主题 | `...:{base}:topic:{topicId}` |
| 定时任务 | `agent:{agentId}:cron:{jobId}:run:{uuid}` |
| 子 Agent | `agent:{agentId}:subagent:{childRunId}:...` |
| ACP | `agent:{agentId}:acp:...` |

工具函数：`parseAgentSessionKey()`、`deriveSessionChatType()`、`isCronSessionKey()`、`isSubagentSessionKey()`、`getSubagentDepth()`。

### 过期与清理

- **定时任务会话**：由 `session-reaper.ts` 回收，默认保留 24 小时，清理频率限制为每 5 分钟一次
- **磁盘预算**：`enforceSessionDiskBudget()` 在空间不足时删除最旧的会话记录
- **手动**：可以显式重置或分叉会话

---

## 短期记忆：上下文窗口与压缩

短期记忆是能够放入模型上下文窗口的对话历史。当溢出时，**压缩**会总结较早的轮次以腾出空间。

### 上下文组装管道

在每次模型调用前，原始会话记录会被转换为最终的消息数组：

1. **加载消息** — `SessionManager.open()` 读取 JSONL，构建内存中的 DAG，从 parentId 链提取有序消息数组

2. **修复** — `repairSessionFileIfNeeded()` 校验 JSONL 结构，修复截断问题。`repairToolResultPairing()` 在历史截断后修复孤立的工具使用/工具结果对

3. **历史限制** — `limitHistoryTurns()` 仅保留最近 N 轮用户消息及其响应
   - 私信会话：`channels[provider].dmHistoryLimit`
   - 频道会话：`channels[provider].historyLimit`
   - 可设置 Agent 级覆盖

4. **上下文引擎组装** — `contextEngine.assemble()` 用于可插拔处理（默认：`LegacyContextEngine` 委托给 Pi SDK；可选：QMD 后端）

5. **消息清理**：
   - 移除指令标签
   - 截断超大单条消息（>128KB）
   - 丢弃仅含静默 Token 的 Assistant 消息
   - Provider 特定处理：Anthropic 连续角色校验、Gemini 空内容移除、Google HTML 清理

6. **工具结果截断** — 超过 8KB 的结果截断；超大结果（>上下文 50%）替换为占位符

7. **系统提示词组装** — 基础提示词 + Agent 自定义 + 引导文件注入 + 技能提示词 + 工具定义

8. **Token 预算检查** — 模型上下文窗口（显式指定或默认 128K），减去系统提示词预留，减去约 10% 安全余量

### 压缩：上下文溢出时

**触发条件**：模型返回上下文溢出错误（由 `isLikelyContextOverflowError()` 检测——匹配 `"context window"`、`"prompt is too long"`、`"request_too_large"` 等模式，包含中文等价表达）。也可通过 `/compact` 手动触发。

**溢出恢复循环**，位于 `pi-embedded-runner/run.ts`：

```
Attempt 1: Run compaction → retry prompt
Attempt 2: Run compaction again → retry prompt
Attempt 3: Run compaction again → retry prompt
If still overflowing: try tool result truncation → retry
If still overflowing: give up, return error
```

最大 `MAX_OVERFLOW_COMPACTION_ATTEMPTS = 3`。每次压缩有 5 分钟安全超时。

### 压缩流程（`compact.ts`）

1. **准备** — 解析压缩模型（可与主模型不同），校验认证，加载技能/引导上下文

2. **加载会话** — 获取写锁，修复会话记录，打开 SessionManager，创建 AgentSession，校验轮次结构

3. **压缩前钩子** — 触发 `session:compact:before` 事件，运行 `before_compaction` 插件钩子

4. **执行压缩** — 通过 Pi SDK 调用 `session.compact(customInstructions)`：
   - 在切割点分割消息（最近 N 轮逐字保留，较早轮次被总结）
   - LLM 生成较早轮次的结构化摘要
   - 旧消息在会话记录中被替换为单条摘要用户消息
   - 返回 `{summary, firstKeptEntryId, tokensBefore, tokensAfter}`

5. **压缩后钩子** — 触发 `session:compact:after`，运行 `after_compaction` 插件钩子

6. **清理** — 刷新待处理的工具结果，释放锁

### 压缩安全扩展

压缩安全扩展（[`pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/compaction-safeguard.ts)）钩入 `session_before_compact` 以保证摘要质量。

**近期轮次保留**：
- 配置：`recentTurnsPreserve`（0–12，默认 3）
- 按最近 N 条**用户消息**分割——这些在摘要中以 `## Recent turns preserved verbatim` 逐字出现
- 分界线之前的所有消息都会被总结

**必需的摘要章节**（硬编码）：
```
## Decisions
## Open TODOs
## Constraints/Rules
## Pending user asks
## Exact identifiers
```

外加可选章节：`## Tool Failures`、`<read-files>`、`<modified-files>`、`<workspace-critical-rules>`（从 AGENTS.md 的 "Session Startup" / "Red Lines" 章节提取，最多 2000 字符）。

**标识符保留策略**：
- `"strict"`（默认）— 从最近 10 条消息中提取标识符（8+ 字符的十六进制字符串、URL、文件路径、端口号、6+ 位数字；最多 12 个标识符），验证每个是否出现在摘要中
- `"custom"` — 运营者自定义保留规则
- `"off"` — 宽松模式

**质量守卫**（可选重试循环）：
- 通过 `qualityGuardEnabled` 配置标志启用
- 每次摘要尝试后运行 `auditSummaryQuality()`
- 检查项：5 个章节是否齐全？标识符是否保留？最新用户请求是否反映？
- 失败时：构造包含缺失项的反馈，重试（最多 `qualityGuardMaxRetries`，上限 3 次）
- 最终失败时：保留最后一次成功的摘要

**历史记录的 Token 预算**：
- `maxHistoryShare`（默认 0.5 = 上下文窗口的 50%）
- 自适应分块比例：正常情况下上下文的 40%，当平均消息较大时降至最低 15%
- 安全余量：1.2 倍（20% 缓冲）
- 摘要开销：为摘要提示词本身预留 4096 Token
- 如果新内容超出预算：先裁剪最旧的消息块，将裁剪的消息单独作为 `previousSummary` 进行摘要

---

## 长期记忆：跨会话的持久化知识

长期记忆通过基于 SQLite 的混合搜索系统跨对话持久化信息。Agent 使用 `memory_search` 和 `memory_get` 工具来检索。

### 索引内容

两类来源，分别跟踪：

| 来源 | 文件 | 标签 |
|------|------|------|
| **记忆文件** | Agent 工作区中的 `MEMORY.md` + `memory/*.md` | `source="memory"` |
| **会话记录** | `~/.openclaw/agents/{agentId}/sessions/*.jsonl` | `source="sessions"` |

可通过配置添加额外路径（任何 `.md` 文件或目录）。

### 文件结构

```
workspace/
  MEMORY.md              # Main evergreen knowledge base (no temporal decay)
  memory/
    2026-03-12.md        # Dated memories (subject to temporal decay)
    topics.md            # Topic index (evergreen)
    decisions.md         # Decision log (evergreen)
    ...
```

日期文件（匹配 `YYYY-MM-DD.md`）会被检测并应用时间衰减评分。其他文件视为常驻文件。

### SQLite Schema

| 表 | 用途 |
|----|------|
| `meta` | 键值配置（Embedding 模型、Provider、向量维度） |
| `files` | 跟踪的源文件：路径、来源、哈希、mtime、大小 |
| `chunks` | 核心存储：id、path、source、start_line、end_line、hash、model、text、embedding（JSON）、updated_at |
| `chunks_fts`（FTS5） | 全文搜索索引，基于 chunk 文本，带未索引的元数据列 |
| `chunks_vec`（sqlite-vec） | 密集向量 Embedding，用于余弦相似度搜索 |
| `embedding_cache` | 缓存的 Embedding，以 (provider, model, provider_key, hash) 为键——避免对相同内容重复 Embedding |

### 分块

Markdown 文件通过 `chunkMarkdown()` 分割：
- 基于 Token 的窗口：最大约 256 Token，约 64 Token 重叠
- 每个 chunk 映射到精确的源行号（1 索引），用于引用
- 会话记录：提取 "message" 类型记录，规范化空白，维护回溯到 JSONL 源行号的 lineMap

### Embedding 管道

**支持的 Provider**：OpenAI（默认 `text-embedding-3-small`）、Gemini（`embedding-2`，可配置维度：768/1536/3072）、Voyage（`voyage-3`）、Mistral（`mistral-embed`）、Ollama（本地）、node-llama-cpp（本地，带 HuggingFace 降级）

**批处理**：
- 每批最大 8000 UTF-8 字节
- 4 个文件并行索引
- 厂商特定批处理 API：OpenAI Batch API（异步，更便宜）、Gemini 批量请求
- 重试：最多 3 次，指数退避（500ms → 8s）

**缓存**：
- Embedding 缓存以 (provider, model, provider_key, content_hash) 为键
- 避免跨会话对相同文本重复 Embedding
- 可配置限制的 LRU 淘汰（默认 10,000 条）

**查询 Embedding**：内联处理（非批量），远程 Provider 60 秒超时，本地 5 分钟。Embedding 失败时降级为仅 FTS 搜索。

### MemoryIndexManager

每个 Agent + 工作区的单例（缓存在 `INDEX_CACHE` 中）。管理索引、监听和搜索。

**文件监听**：
- 通过 chokidar 监控 `MEMORY.md` 和 `memory/` 目录
- 忽略 `.git`、`node_modules`、`.venv`、`__pycache__`
- 变更时设置脏标志 → 下次搜索时（或 5–30 秒防抖后）重新索引

**会话监听**：
- 订阅会话记录事件
- 独立于全量重索引，跟踪增量变化（添加的字节数、追加的消息数）
- 重新同步前 5 秒防抖

**后台同步**：
- 定期同步间隔（可配置，默认约 5–30 分钟）
- 可在会话开始或搜索前主动触发（通过 `config.memory.sync.onSessionStart` / `onSearch`）

### 搜索管道（混合 BM25 + 向量）

当 Agent 调用 `memory_search(query)` 时：

```
Query
  ↓
extractKeywords() — tokenize, remove multilingual stop words (EN/ES/PT/AR/KO/JA/ZH),
                    handle CJK n-grams, strip particles
  ↓
┌─────────────────────────────┐  ┌──────────────────────────────┐
│ Vector Search (parallel)    │  │ Keyword Search (parallel)    │
│                             │  │                              │
│ Embed query → cosine sim    │  │ FTS5 MATCH → BM25 ranking   │
│ via sqlite-vec or in-memory │  │ score = rank / (1 + rank)    │
│ Score range: [0, 1]         │  │ Score range: [0, 1]          │
└─────────────┬───────────────┘  └──────────────┬───────────────┘
              ↓                                  ↓
        mergeHybridResults()
          ├─ Deduplicate by chunk ID
          ├─ Weighted score: 0.7 × vectorScore + 0.3 × textScore
          ├─ Apply temporal decay (if enabled)
          ├─ Apply MMR re-ranking (if enabled)
          └─ Sort by final score descending
              ↓
        Return top K results (path, startLine, endLine, score, snippet)
```

如果没有可用的 Embedding Provider，则降级为仅 FTS 搜索并进行关键词扩展。

### 时间衰减

日期记忆文件的指数衰减：

- **halfLifeDays**（默认 30）：分数乘数 = `exp(-ln(2)/halfLifeDays × ageDays)`
- 0 天 → 乘数 1.0
- 30 天 → 乘数 0.5
- 60 天 → 乘数 0.25
- **常驻文件**（MEMORY.md、非日期文件）→ 无衰减（乘数始终 1.0）
- 时间戳来源：文件名日期（`YYYY-MM-DD.md`），降级为文件 mtime

### MMR 去重（最大边际相关性）

防止近似重复的 chunk 主导结果：

- Lambda 参数（默认 0.7）：平衡相关性（70%）与多样性（30%）
- 迭代选择最大化 `λ × relevance - (1-λ) × max_similarity_to_already_selected` 的项
- 相似度通过分词片段（字母数字 Token，小写化）的 Jaccard 距离计算

### 记忆工具

**`memory_search`** — 接收查询字符串、可选 maxResults（默认 10）、minScore（0–1）。返回 `{path, startLine, endLine, score, snippet}` 数组。处理配额错误（429）并给出可操作的提示信息。

**`memory_get`** — 读取特定文件内容，可选行范围。校验路径仅允许 `MEMORY.md`、`memory/*.md` 和配置的 `extraPaths`。防止目录遍历攻击。

典型使用模式：Agent 调用 `memory_search` 查找相关 chunk → 调用 `memory_get` 从匹配文件读取完整上下文。

---

## 记忆在会话流程中的角色

将短期和长期记忆整合起来——以下是典型提示处理中两者的交互方式：

```
User message arrives
  ↓
SHORT-TERM: Load transcript → history limit → sanitize → assemble context
  ↓
LONG-TERM: If agent decides to search memory (tool call):
  ├─ memory_search(query) → hybrid search → top K chunks
  ├─ memory_get(path, lines) → full content retrieval
  └─ Results returned as tool results → added to context
  ↓
Model generates response using both:
  ├─ Short-term: recent conversation history (in context window)
  └─ Long-term: retrieved memory chunks (via tool results in context)
  ↓
If context overflows:
  ├─ Compaction summarizes old turns (short-term memory compression)
  ├─ But long-term memory remains searchable (persisted in SQLite)
  └─ After compaction, key facts survive in structured summary sections
```

关键区别：
- **短期记忆** = 上下文窗口内容。易失的。压缩时丢失（但会被摘要）。
- **长期记忆** = 记忆文件 + 会话记录的 SQLite 索引。持久化的。跨会话存续。

压缩安全扩展弥合了两者的差距：通过强制生成带标识符保留的结构化摘要，关键的短期上下文以紧凑形式在压缩中存活，减少了从长期记忆重新检索的需要。

---

## 跨会话上下文

### 话题/主题会话

父会话 Key + `:thread:{threadId}` 后缀。子会话通过 `forkSessionFromParent()` 创建：
- 将父会话记录复制到新 JSONL 文件（分支）
- 最大父会话分叉 Token 数：100K
- 分叉仅发生一次（`forkedFromParent` 标志防止重复分叉）

### 子 Agent 会话

父 Agent 使用嵌套会话 Key 生成子 Agent。子 Agent 继承父上下文（可选裁剪）。父 Agent 等待子 Agent 响应作为工具结果。深度通过 `getSubagentDepth()` 跟踪。

### 上下文引擎钩子

- `prepareSubagentSpawn()` — 在子 Agent 启动前准备上下文
- `onSubagentEnded()` — 子 Agent 完成时清理

---

## 关键文件

| 组件 | 文件 |
|------|------|
| 会话存储 | [`src/config/sessions/store.ts`](../../openclaw-snapshots/20260312/src/config/sessions/store.ts) |
| 会话存储缓存 | [`src/config/sessions/store-cache.ts`](../../openclaw-snapshots/20260312/src/config/sessions/store-cache.ts) |
| 写锁 | [`src/agents/session-write-lock.ts`](../../openclaw-snapshots/20260312/src/agents/session-write-lock.ts) |
| 会话记录 I/O | [`src/config/sessions/transcript.ts`](../../openclaw-snapshots/20260312/src/config/sessions/transcript.ts) |
| JSONL 读取 | [`src/gateway/session-utils.fs.ts`](../../openclaw-snapshots/20260312/src/gateway/session-utils.fs.ts) |
| SessionManager 初始化 | [`src/agents/pi-embedded-runner/session-manager-init.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/session-manager-init.ts) |
| 历史限制 | [`src/agents/pi-embedded-runner/history.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/history.ts) |
| 上下文组装 | [`src/agents/pi-embedded-runner/run/attempt.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/run/attempt.ts) |
| 压缩编排器 | [`src/agents/pi-embedded-runner/compact.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/compact.ts) |
| 压缩安全扩展 | [`src/agents/pi-extensions/compaction-safeguard.ts`](../../openclaw-snapshots/20260312/src/agents/pi-extensions/compaction-safeguard.ts) |
| 压缩超时 | [`src/agents/pi-embedded-runner/compaction-safety-timeout.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-runner/compaction-safety-timeout.ts) |
| 溢出检测 | [`src/agents/pi-embedded-helpers/errors.ts`](../../openclaw-snapshots/20260312/src/agents/pi-embedded-helpers/errors.ts) |
| 上下文引擎类型 | [`src/context-engine/types.ts`](../../openclaw-snapshots/20260312/src/context-engine/types.ts) |
| 上下文引擎注册表 | [`src/context-engine/registry.ts`](../../openclaw-snapshots/20260312/src/context-engine/registry.ts) |
| 记忆管理器 | [`src/memory/manager.ts`](../../openclaw-snapshots/20260312/src/memory/manager.ts) |
| 记忆 Schema | [`src/memory/memory-schema.ts`](../../openclaw-snapshots/20260312/src/memory/memory-schema.ts) |
| 混合搜索 | [`src/memory/hybrid.ts`](../../openclaw-snapshots/20260312/src/memory/hybrid.ts) |
| 查询扩展 | [`src/memory/query-expansion.ts`](../../openclaw-snapshots/20260312/src/memory/query-expansion.ts) |
| 时间衰减 | [`src/memory/temporal-decay.ts`](../../openclaw-snapshots/20260312/src/memory/temporal-decay.ts) |
| MMR 重排序 | [`src/memory/mmr.ts`](../../openclaw-snapshots/20260312/src/memory/mmr.ts) |
| Embedding 操作 | [`src/memory/manager-embedding-ops.ts`](../../openclaw-snapshots/20260312/src/memory/manager-embedding-ops.ts) |
| 同步/监听 | [`src/memory/manager-sync-ops.ts`](../../openclaw-snapshots/20260312/src/memory/manager-sync-ops.ts) |
| 记忆工具 | [`src/agents/tools/memory-tool.ts`](../../openclaw-snapshots/20260312/src/agents/tools/memory-tool.ts) |
| 会话回收器 | [`src/agents/session-reaper.ts`](../../openclaw-snapshots/20260312/src/agents/session-reaper.ts) |
