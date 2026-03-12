# 基础设施

运维层。处理执行安全、出站消息、进程生命周期、网络、更新机制、心跳/分析和文件系统安全。

## 执行审批系统

基础设施中最复杂的子系统 — 控制 Agent 可以运行哪些 shell 命令。

### 审批流程

```
Shell command request
  ↓
analyzeShellCommand() → parse segments (&&, ||, ;)
  ↓
evaluateExecAllowlist()
  ├── Match allowlist pattern? → Allow
  ├── Safe bin with valid args? → Allow
  ├── Skill binary (auto-allow)? → Allow
  └── Otherwise → Prompt user
  ↓
User decides: approve once / allow always / deny
  ↓
"Allow always" → persist pattern to allowlist
```

### Shell 命令分析

- 按 `&&`、`||`、`;` 分割（保留链式命令）
- 解包 shell 包装器：`zsh -lc "inner cmd"` → 分析内部命令
- 从 PATH 解析可执行文件路径
- 检测内联命令与脚本文件
- **混淆检测**：防止 shell 转义技巧

### 安全二进制文件配置

白名单二进制文件（mv、cp、rm、mkdir、ls、chmod 等），每个二进制文件有参数验证。例如：`rm` 只允许使用 `-f`、`-r`、`-i` 标志。必须在受信任的系统目录中（不能在 CWD 中）。

### 审批持久化

转发请求时携带环境变量、CWD、绑定上下文（agentId、sessionKey）。持久化"始终允许"的决策。当 `autoAllowSkills=true` 时，技能可执行文件自动允许。

## 出站消息

从 Agent 到频道的消息投递管线。

### 投递流程

```
Agent produces reply payload
  ↓
Resolve delivery target (channel, account, thread)
  ↓
Apply send policy (allow/deny check)
  ↓
Chunk text by channel limits (e.g., Telegram: 4096 chars)
  ↓
Normalize message format (markdown → channel-specific markup)
  ↓
Deliver via channel adapter
  ↓
Track delivery in session binding
```

### 关键组件

- **核心路由**：`deliver.ts`、`outbound-send-service.ts`、`outbound-policy.ts`
- **消息标准化**：`message.ts`、`payloads.ts`、`targets.ts`
- **会话绑定**：`session-binding-service.ts`、`session-context.ts`
- **工具操作**：`message-action-runner.ts`（频道特定操作如表情反应、置顶）
- **投递队列**：`delivery-queue.ts`（带重试 + 指数退避的 FIFO 缓冲区）

## 进程生命周期与守护进程管理

### 优雅重启

SIGUSR1 驱动，支持延迟（等待待处理工作）：

```
SIGUSR1 received
  ↓
consumeGatewaySigusr1RestartAuthorization() → check grace window
  ↓
deferGatewayRestartUntilIdle() → poll pending work count
  ├── Idle → restart immediately
  └── Busy → wait up to 90s, then force restart
  ↓
Detached respawn: spawn fresh child with same argv, detach, exit
```

### 平台特定重启

| 平台 | 机制 |
|----------|-----------|
| macOS | `launchctl kickstart`（回退：`bootstrap` + `kickstart`） |
| Linux | `systemctl --user restart openclaw-gateway` |
| Windows | 计划任务重启 |

### 守护进程检测

检测守护进程上下文（`OPENCLAW_NO_RESPAWN=1`）以避免孤儿进程。信号处理器在 SIGINT/SIGTERM 时释放锁。

## 网络

### SSRF 防护 (`net/ssrf.ts`)

全面的 IP/主机名屏蔽：

**屏蔽的主机名**：`localhost`、`metadata.google.internal`、`*.local`、`*.internal`

**屏蔽的 IPv4**：回环（127.0.0.0/8）、私有（10/172.16/192.168）、链路本地（169.254）、运营商级 NAT（100.64）、多播（224.0.0.0/4）、广播、保留（240.0.0.0/4）

**屏蔽的 IPv6**：未指定、回环、链路本地、唯一本地、多播、嵌入式 IPv4（6to4、Teredo、NAT64、ISATAP）

**两阶段验证**：DNS 前检查 + DNS 后检查（防止 DNS 重绑定）。基于策略的允许列表，带 `dangerouslyAllowPrivateNetwork` 逃逸机制。

### 其他网络功能

- **代理支持**：读取 `HTTP_PROXY`/`HTTPS_PROXY`，应用于 fetch 调用，遵循 `NO_PROXY`
- **Fetch 防护**：通过 undici 全局调度器进行请求拦截
- **mDNS/Bonjour**：服务发现 — macOS `dns-sd`、Linux `avahi-browse`、Tailnet DNS 回退

## 端口管理

- 检测端口可用性
- EADDRINUSE 时：通过 lsof 执行 `inspectPortUsage()` → 识别 PID、进程名、用户
- 友好错误信息，包含端口占用者详情和 `--port <free>` 建议
- 检测是否已有另一个 OpenClaw 实例在运行

## 更新机制

### 检测

1. **安装类型**：git 仓库 vs npm 包
2. **Git 状态**：拉取上游，比较 HEAD 与 origin，计算领先/落后提交数，检查脏状态
3. **依赖新鲜度**：lockfile 修改时间 vs node_modules 标记
4. **注册表版本**：npm latest/beta dist-tags，带 semver 比较

### 频道

- `stable`：npm latest，git release 标签
- `beta`：npm beta dist-tag
- `dev`：git main 分支

### 包管理器检测

从 lockfile 和项目结构自动检测 pnpm、bun、npm。

## 心跳与分析

### 心跳运行器

定期向 Agent 发送"保活"提示（可配置间隔）。活跃时段过滤、可见性追踪。触发条件：执行完成、cron 事件、会话开始。心跳使用独立的较小模型（如 `claude-3-haiku`）。

### 成本/用量追踪

- 解析会话记录 → 按提供者累计令牌用量
- 每日汇总、延迟统计
- 按提供者获取 API 用量（Claude、Codex、Copilot、Gemini、ZAI、Minimax）
- 按提供者 API 用量获取和报告

## 文件系统安全

- **边界路径**：`boundary-path.ts` 确保读取限制在允许的根目录内
- **安全解压**：`archive.ts` 在 tar/zip 解压时验证符号链接
- **符号链接防护**：阻止遍历攻击
- **原子写入**：`fs-pinned-write-helper.ts` — 临时文件 + 重命名确保崩溃安全
- **分阶段解压**：解压到暂存目录，验证后移动到目标

## 设备与配对

- 设备身份：基于 SHA-256 的设备 ID
- 认证存储：`~/.openclaw/identity/device-auth.json`（权限 0o600）
- 带范围追踪的按角色令牌存储
- 配对流程：令牌交换、待审批、基于文件的持久化

## 工具集

重试/退避、固定窗口速率限制、文件锁、环境变量处理、dotenv 加载、路径安全防护、SSH 配置/隧道/SCP、Tailscale 集成、TLS 指纹、剪贴板访问、机器命名、操作系统摘要、诊断/系统事件。

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/infra/exec-approvals-allowlist.ts`](../openclaw-snapshots/20260312/src/infra/exec-approvals-allowlist.ts) | 允许列表模式匹配 |
| [`src/infra/exec-approvals-analysis.ts`](../openclaw-snapshots/20260312/src/infra/exec-approvals-analysis.ts) | Shell 命令解析和分析 |
| [`src/infra/exec-safe-bin-policy.ts`](../openclaw-snapshots/20260312/src/infra/exec-safe-bin-policy.ts) | 安全二进制文件配置 + 参数验证 |
| [`src/infra/exec-obfuscation-detect.ts`](../openclaw-snapshots/20260312/src/infra/exec-obfuscation-detect.ts) | Shell 混淆检测 |
| [`src/infra/exec-approval-forwarder.ts`](../openclaw-snapshots/20260312/src/infra/exec-approval-forwarder.ts) | 审批请求转发 |
| [`src/infra/outbound/deliver.ts`](../openclaw-snapshots/20260312/src/infra/outbound/deliver.ts) | 出站消息投递 |
| [`src/infra/outbound/delivery-queue.ts`](../openclaw-snapshots/20260312/src/infra/outbound/delivery-queue.ts) | 带重试的投递队列 |
| [`src/infra/restart.ts`](../openclaw-snapshots/20260312/src/infra/restart.ts) | 优雅重启编排 |
| [`src/infra/process-respawn.ts`](../openclaw-snapshots/20260312/src/infra/process-respawn.ts) | 分离式进程重生 |
| [`src/infra/net/ssrf.ts`](../openclaw-snapshots/20260312/src/infra/net/ssrf.ts) | SSRF 防护 |
| [`src/infra/net/proxy-env.ts`](../openclaw-snapshots/20260312/src/infra/net/proxy-env.ts) | 代理环境处理 |
| [`src/infra/bonjour-discovery.ts`](../openclaw-snapshots/20260312/src/infra/bonjour-discovery.ts) | mDNS 服务发现 |
| [`src/infra/update-check.ts`](../openclaw-snapshots/20260312/src/infra/update-check.ts) | 版本检查 |
| [`src/infra/heartbeat-runner.ts`](../openclaw-snapshots/20260312/src/infra/heartbeat-runner.ts) | 心跳编排 |
| [`src/infra/session-cost-usage.ts`](../openclaw-snapshots/20260312/src/infra/session-cost-usage.ts) | 令牌用量解析 |
| [`src/infra/archive.ts`](../openclaw-snapshots/20260312/src/infra/archive.ts) | 安全归档解压 |
| [`src/infra/device-identity.ts`](../openclaw-snapshots/20260312/src/infra/device-identity.ts) | 设备 ID 生成 |
| [`src/infra/fixed-window-rate-limit.ts`](../openclaw-snapshots/20260312/src/infra/fixed-window-rate-limit.ts) | 速率限制器 |
