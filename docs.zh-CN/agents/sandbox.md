# 沙箱

## 目的

基于 Docker 的执行隔离，用于 Agent 工具操作。保护主机免受 Agent 意外或不安全操作的影响。并非针对不受信任的代码——配置本身是受信任的，但沙箱防止误操作并约束工具执行。

## 实现

所有沙箱使用 **Docker 容器**（没有 VM 或进程隔离降级方案）。

- 默认镜像：`openclaw-sandbox:bookworm-slim`（Debian bookworm）
- 每个沙箱作用域一个容器
- 容器按需创建，如果处于"热"状态（5 分钟内）则复用
- 通过空闲/超龄清理进行垃圾回收

## 模式与作用域

### 模式（`agents.defaults.sandbox.mode`）

| 模式 | 行为 |
|------|------|
| `off` | 无沙箱；工具在主机上运行 |
| `non-main` | 仅非主会话使用沙箱（主 Agent 在主机上运行以提升速度） |
| `all` | 所有会话均使用沙箱 |

### 作用域（`agents.defaults.sandbox.scope`）

| 作用域 | 隔离方式 |
|--------|---------|
| `session` | 每个会话有独立的容器 + 工作区 |
| `agent` | 同一 Agent 的所有会话共享一个容器 |
| `shared` | 所有 Agent 共享一个容器（最小资源占用） |

Agent 级覆盖：`agents.list[{id}].sandbox.*`。

## 容器生命周期

### 创建（`ensureSandboxContainer()`）
1. 根据会话 Key 哈希生成容器名称
2. 校验安全设置（绑定挂载、网络、seccomp/apparmor）
3. 检查是否有可复用的热容器（配置匹配则复用）
4. 构建带安全设置的 Docker `create` 参数
5. 注册到沙箱注册表（`~/.openclaw/sandbox/containers.json`）

### 执行
- 工具通过 `execDocker()` 在容器内运行
- 文件操作通过 **FS-Bridge** 进行（安全地转换主机与容器路径）
- 工作区挂载在 `/workspace`

### 清理
- 空闲超时：`sandbox.prune.idleHours`（默认 24）
- 最大存活时间：`sandbox.prune.maxAgeDays`（默认 7）
- 手动：`removeSandboxContainer()` 强制停止并注销

## 运行位置

| 沙箱内 | 沙箱外（主机） |
|--------|--------------|
| Shell 命令（`exec`） | 核心 Agent 逻辑 |
| 文件读/写/编辑 | 模型 API 调用 |
| 进程管理 | 插件执行 |
| apply_patch | 浏览器桥接服务器 |
| | 凭证存储 |

### 默认工具允许/拒绝

**沙箱中允许的**：`exec`、`process`、`read`、`write`、`edit`、`apply_patch`、`image`、`sessions_*`、`subagents`、`session_status`。

**沙箱中拒绝的**：`browser`、`canvas`、`nodes`、`cron`、`gateway`、频道工具（discord、slack、telegram 等）。

## 安全边界

### 文件系统
- **被阻止的主机路径**：`/etc`、`/proc`、`/sys`、`/dev`、`/root`、`/boot`、`/run`、`/var/run/docker.sock`
- 只读根文件系统；仅 `/tmp`、`/var/tmp`、`/run` 可写（tmpfs）
- 绑定挂载已校验——拒绝相对路径和卷名
- FS-Bridge 强制路径边界（符号链接逃逸防护）

### 网络
- 默认：`network: none`（无网络访问）
- 危险模式被阻止：`host` 网络、`container:*` 命名空间共享（除非设置 `dangerouslyAllowContainerNamespaceJoin`）

### 能力
- 默认：`capDrop: ["ALL"]` — 无 Linux capabilities
- 安全配置文件：seccomp + AppArmor 可配置（不能设为 `"unconfined"`）

### 用户/权限
- 容器以指定用户运行（如未配置则自动从工作区所有权检测）
- 独立进程，无共享内存/IPC

## Docker 配置

```yaml
agents.defaults.sandbox:
  mode: "non-main"
  scope: "session"
  docker:
    image: "openclaw-sandbox:bookworm-slim"
    workdir: "/workspace"
    readOnlyRoot: true
    tmpfs: ["/tmp", "/var/tmp", "/run"]
    network: "none"
    env: {}
    capDrop: ["ALL"]
    memory: null              # resource limit
    memorySwap: null
    cpus: null
    ulimits: {}
    seccompProfile: null
    apparmorProfile: null
    binds: []                 # optional host path mounts
  workspace:
    workspaceRoot: "~/.openclaw/sandboxes"
    workspaceAccess: "none"   # none | ro | rw
  tools:
    allow: []                 # glob patterns (empty = allow defaults)
    deny: []
```

### 浏览器沙箱

用于浏览器自动化的独立容器：

```yaml
agents.defaults.sandbox.browser:
  enabled: false
  image: "openclaw-sandbox-browser:bookworm-slim"
  network: "bridge"           # needs internet
  cdpPort: 18800
  vncPort: 5900
  noVncPort: 6080
  headless: true
  enableNoVnc: false
  autoStart: false
```

## FS-Bridge

安全文件操作的关键组件：

- 转换主机路径到容器路径
- 强制路径边界安全（符号链接跟随、逃逸防护）
- 使用容器内的 Shell 命令进行变更操作
- 操作：`readFile`、`writeFile`、`mkdirp`、`remove`、`rename`、`stat`

## 安全校验

`validateSandboxSecurity()` 在容器创建时运行（非配置解析时），阻止危险配置：
- 保留容器目标（如挂载覆盖 `/etc`）
- 工作区外的外部绑定源
- 容器命名空间共享
- 不受约束的安全配置文件
