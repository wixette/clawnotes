# 浏览器自动化

## 架构

三层设计：**Agent 工具** → **Bridge 服务器**（HTTP）→ **Playwright-core / CDP** → Chromium。

```
Agent (browser tool)
  │  HTTP POST (token auth)
  ▼
Bridge Server (Express, loopback:18791)
  │  Playwright-core API + raw CDP WebSocket
  ▼
Chrome/Chromium (one process per profile, CDP port 18800-18899)
```

Agent 不直接接触 Playwright。所有浏览器操作都通过 Bridge 服务器的 REST API 进行，该 API 将它们转换为 Playwright 定位器操作或原始 CDP 调用。

## 执行模型

### 宿主浏览器（本地 Chrome）

默认模式。在宿主机器上启动或连接 Chrome。用户数据存储在 `~/.openclaw/browser/{profile}/user-data/`。支持**扩展中继**模式，通过安装的 Chrome 扩展桥接 CDP 命令——让 agent 控制用户实际的浏览器标签页（一次一个标签页，支持过期目标恢复）。

### 沙箱浏览器（Docker）

在 Docker 容器内运行 Chromium（`Dockerfile.sandbox-browser`），具有：
- 只读根文件系统，所有 capabilities 已移除
- Xvfb + 可选的 VNC/noVNC 用于可视化调试
- CDP 暴露在映射的回环端口上
- 容器生命周期与 agent 会话范围绑定（session/agent/shared）
- 热重载：配置哈希存储为 Docker 标签；不匹配时触发重新创建

### 节点代理（分布式）

当多个网关节点具有浏览器能力时，工具通过 `gateway.nodes.browser` 策略将操作路由到选定节点。为往返增加 +5s 的超时余量。

## Bridge 服务器 API

仅回环的 Express 服务器。通过 `Authorization: Bearer <token>` 认证。

### 核心路由

| 路由 | 用途 |
|-------|---------|
| `POST /snapshot` | 页面结构——两种格式（见下文） |
| `POST /act` | 元素交互（点击、输入、按键、悬停、拖拽、选择、填充、执行等） |
| `POST /navigate` | 跳转到 URL（经 SSRF 校验） |
| `POST /screenshot` | PNG/JPEG 截图，可选 ref-label 叠加 |
| `POST /pdf` | 全页 PDF 导出 |
| `GET /console` | 控制台消息、页面错误、网络请求 |

### 标签页管理

| 路由 | 用途 |
|-------|---------|
| `GET /tabs` | 列出标签页及 targetId |
| `POST /tabs/open` | 新建标签页（可选 URL） |
| `POST /tabs/focus` | 切换活动标签页 |
| `DELETE /tabs/{id}` | 关闭标签页 |

### 状态操作

| 路由 | 用途 |
|-------|---------|
| `POST /storage/get` | 读取 cookies / localStorage / sessionStorage |
| `POST /storage/set` | 写入 cookies / storage |
| `POST /storage/clear` | 按类型和 key 清除 |

### Hooks

| 路由 | 用途 |
|-------|---------|
| `POST /hooks/dialog` | 接受/拒绝浏览器对话框，可附带提示文本 |
| `POST /hooks/file-chooser` | 为上传准备文件输入（路径限定在 `~/.openclaw/uploads/` 内） |

## 快照模式

`/snapshot` 的两种 `format` 选项，每种有两个 `refs` 子模式：

**`format=aria`** —— CDP `Accessibility.getFullAXTree`。返回结构化的无障碍节点（上限 500-2000 个节点）。适合需要完整树结构的密集页面。

**`format=ai`** —— Playwright `_snapshotForAI()`。针对 LLM 消费优化的语义 HTML 转文本表示。默认最大 80KB（"高效"模式下 10KB）。更好的 token 效率。

**Ref 模式**决定元素引用（e1、e2 等）的生成和解析方式：
- `refs=role`：Playwright `ariaSnapshot()` → `getByRole()` 定位器。页面重新加载后不稳定。
- `refs=aria`：Playwright aria-ref ID。页面重新加载后稳定。推荐用于多步骤流程。

Role ref 按标签页缓存（50 条目 LRU），以保证跨请求的稳定性。

## 元素交互（`/act`）

所有操作通过快照中的 ref ID 定位元素。超时限制在 500ms–60s 之间（默认 8s）。

| 类型 | 关键参数 |
|------|-----------|
| `click` | ref、doubleClick、button（left/right/middle）、modifiers（Alt/Ctrl/Meta/Shift） |
| `type` | ref、text、submit（输入后按 Enter）、slowly（75ms/字符） |
| `press` | key、delayMs |
| `hover` | ref |
| `drag` | startRef、endRef |
| `select` | ref、values |
| `fill` | fields（{ref, value} 数组，用于复选框/单选框/文本） |
| `scrollIntoView` | ref |
| `resize` | width、height |
| `wait` | timeMs、selector、url、loadState、textGone |
| `evaluate` | fn（页面上下文中的任意 JS，1-120s 超时） |
| `close` | 关闭当前标签页 |

`evaluate` 值得特别说明：Bridge 在浏览器端注入一个 `Promise.race()` 超时，以防止 Playwright 的单命令队列阻塞。如果仍然挂起，会触发 CDP `Runtime.terminateExecution` 作为紧急终止。

## Playwright 连接管理（`pw-session.ts`）

- 连接按 CDP URL 缓存（`Map<string, ConnectedBrowser>`）
- 进行中的去重防止重复连接尝试
- 3 次重试，指数退避（429 不重试）
- 断开事件时自动清理
- 回环 CDP 连接显式绕过代理

### 每页状态跟踪

每个已连接页面维护环形缓冲区：
- 控制台消息（最多 500 条）：类型、文本、来源位置、时间戳
- 页面错误（最多 200 条）：消息、名称、调用栈
- 网络请求（最多 500 条）：方法、URL、资源类型、状态、失败原因

请求 ID（r1、r2 等）按顺序分配。响应体可通过 URL 模式匹配检索（通配符 `*`/`**`，默认最大 200KB，硬上限 5MB）。

## Chrome 进程生命周期（`chrome.ts`）

可执行文件解析是平台特定的（Windows 上查注册表、macOS 上查标准路径、Linux 上使用 `which`）。启动序列：

1. 使用分配的 CDP 端口生成 Chrome 进程
2. 每 500ms 轮询就绪状态，持续最多 20s
3. 验证 WebSocket 端点可达（5s 超时）
4. 为用户配置文件添加 OpenClaw 特定偏好设置

关闭流程：SIGTERM → 等待 5s → SIGKILL。

## 多配置文件系统（`profiles.ts`、`config.ts`）

每个配置文件是一个独立的 Chrome 实例，有自己的 CDP 端口、用户数据目录和可选颜色。端口从可配置范围分配（默认 18800-18899，最多 100 个配置文件）。内置的 "chrome" 配置文件在扩展中继模式下自动注入。

配置支持从磁盘热重载：服务器比较已解析配置与运行时配置，检测配置文件的新增/移除/修改，并进行协调。

```typescript
// Profile config shape
{
  profiles: {
    "openclaw": { cdpPort: 18800, color: "#ff6600" },
    "research": { cdpPort: 18801, attachOnly: true },
    "chrome": { driver: "extension", cdpPort: controlPort + 1 }
  }
}
```

## SSRF 防护（`navigation-guard.ts`）

所有 `navigate` 和 `tabs/open` 调用都经过导航守卫：

- 协议白名单：仅允许 `http`/`https`（`about:blank` 豁免）
- 严格模式下的导航前 DNS 锁定
- 导航后 URL 验证
- 重定向链验证（策略要求时）
- 默认允许私有网络（RFC1918）；可通过 `ssrfPolicy.allowPrivateNetwork` 配置
- 主机名白名单：精确匹配（`allowedHostnames`）或通配符（`hostnameAllowlist`，如 `*.example.com`）

## Agent 工具集成

浏览器工具通过 `src/agents/openclaw-tools.ts` 中的 `createOpenClawTools()` 注册。它从 agent 会话接收沙箱上下文（`sandboxBrowserBridgeUrl`、`allowHostBrowserControl`）。

工具 schema 是扁平对象（没有 `anyOf`/`oneOf`——Vertex AI 要求如此）。操作判别通过 `action` 字符串字段。16 个操作映射到 Bridge 路由：

```
status → GET /
start/stop → POST /start, /stop
profiles → GET /profiles
tabs/open/focus/close → tab routes
snapshot/screenshot/navigate/console/pdf → agent routes
upload/dialog → hook routes
act → POST /act
```

对于扩展中继（"chrome" 配置文件），过期标签页恢复会在只剩一个标签页时对安全的只读操作（hover、scrollIntoView、wait）重试一次，不带 targetId。

## 错误模型

`errors.ts` 中的自定义错误类，带 HTTP 状态码：

| 状态码 | 错误 | 触发场景 |
|--------|-------|------|
| 400 | BrowserValidationError | 参数错误、SSRF 拦截 |
| 404 | BrowserTabNotFoundError | 过期的 targetId |
| 404 | BrowserProfileNotFoundError | 未知的配置文件 |
| 409 | BrowserTargetAmbiguousError | 多个标签页匹配 |
| 409 | BrowserConflictError | 配置文件忙 |
| 501 | — | Playwright 不可用 |
| 507 | BrowserResourceExhaustedError | 标签页限制、资源上限 |

## 关键超时时间

| 项目 | 默认值 |
|------|---------|
| Chrome 启动就绪 | 20s（每 500ms 轮询） |
| Chrome WS 就绪 | 5s |
| Chrome 停止 | 5s（然后 SIGKILL） |
| CDP HTTP 请求 | 30s |
| CDP 握手 | 3s |
| 远程 CDP 超时 | 1.5s |
| 导航 | 20s（最大 120s） |
| 交互操作 | 8s（范围 500ms–60s） |
| Evaluate | 外层超时可配置（最大 120s） |
| 等待下载 | 30s |
| 扩展中继重连宽限 | 20s |
| 沙箱自动启动 | 10s（每 150ms 检查） |

## 需要认证的浏览（登录保护站点）

该架构通过四种路径支持访问登录保护的站点，它们在用户参与度和会话持久性方面各有不同。

### 路径 1：扩展中继——搭载用户的真实 Chrome

最无缝的路径。用户安装 Chrome 扩展并在目标标签页上点击"Browser Relay"工具栏图标。Agent 通过中继服务器（`extension-relay.ts`，端口 `controlPort + 1`）连接，并**直接继承用户现有的 cookies、localStorage 和登录会话**——无需登录流程。

中继对自身的基础设施连接进行认证（基于 `gateway.auth.token` 派生的 HMAC-SHA256 token），但对浏览器的认证状态是透明的。Agent 看到的与用户看到的完全一致。

- **用户参与**：点击中继工具栏图标。
- **配置**：内置 `"chrome"` 配置文件，`driver: "extension"`，`attachOnly: true`。
- **持久性**：完全持久——cookies 存储在用户真实的磁盘 Chrome 配置文件中。

### 路径 2：持久化 Chrome user-data-dir（宿主模式）

Agent 使用 `--user-data-dir=~/.openclaw/browser/{profile}/user-data/` 启动 Chrome（`chrome.ts`）。如果用户在之前使用该配置文件的会话中已登录，Chrome 会在启动时从磁盘加载所有持久化的 cookies 和站点数据。

- **用户参与**：首次 agent 会话中一次性登录（agent 驱动表单，或用户通过 VNC 交互）。后续会话自动完成。
- **持久性**：磁盘完全持久。Chrome 重启后保持有效。
- **限制**：仅限宿主模式。沙箱容器默认使用 `/tmp`（见路径 4）。

### 路径 3：Agent 驱动登录表单

Agent 使用 snapshot → act 以编程方式填写凭据：

```
POST /navigate        → login page
POST /snapshot        → get refs (username=e3, password=e5, submit=e7)
POST /act             → {kind:"type", ref:"e3", text:"user@example.com"}
POST /act             → {kind:"type", ref:"e5", text:"s3cret", submit:true}
```

密码字段（`<input type="password">`）由 Playwright 的 `locator.fill()` / `locator.type()` 与文本字段完全相同地处理。没有特殊处理。

用户必须以某种方式将凭据提供给 agent（聊天消息、配置、环境变量）。服务器设置会话 cookies 后，浏览器将其存储在上下文中，后续请求即已认证。

**程序化快捷方式**（如果你已有 token，可以完全跳过表单）：

| 路由 | 功能 |
|-------|-------------|
| `POST /cookies/set` | 直接注入会话 cookies（`page.context().addCookies()`） |
| `POST /set/credentials` | 设置 HTTP Basic Auth 用户名/密码（`page.context().setHTTPCredentials()`）——应用于所有请求 |
| `POST /set/headers` | 注入自定义头如 `Authorization: Bearer <token>`（`page.context().setExtraHTTPHeaders()`） |

当 agent 可以通过 API（如 `/api/login` 端点）获取 token 并直接注入，无需触碰表单时，这些非常有用。

### 路径 4：用户通过 VNC 手动登录（沙箱模式）

对于沙箱容器，非 headless 运行时 noVNC 暴露在端口 6080 上。用户打开 noVNC URL，看到容器内的 Chromium 实例，然后手动完成登录——处理验证码、双因素认证、OAuth 重定向，或任何 agent 无法自动化的流程。

- **用户参与**：通过 VNC 查看器进行主动手动交互（密码保护，8 位随机字符或已配置）。
- **持久性**：默认为临时——Chrome 数据存储在容器内的 `/tmp/openclaw-home/.chrome`。容器重启 = 登出。
- **如需持久化**：在沙箱配置中配置 `browser.binds`，将 Chrome 数据目录挂载到宿主卷。

### 状态持久性总结

| 执行模型 | Cookie 存储位置 | 重启后保留？ | 如何持久化 |
|----------------|---------------|-------------------|----------------|
| 宿主 + user-data-dir | `~/.openclaw/browser/{profile}/user-data/` | 是 | 自动（磁盘存储） |
| 扩展中继 | 用户真实的 Chrome 配置文件 | 是 | 自动（用户的 Chrome） |
| 沙箱（默认） | 容器内 `/tmp/openclaw-home/.chrome` | 否 | 配置 `browser.binds` 卷挂载 |
| 程序化注入 | 内存中的 Playwright 上下文 | 否 | 每次会话重新注入 |

### 未实现的功能

- **没有 Playwright `storageState` 保存/恢复** —— 没有将 cookies 序列化为 JSON 然后加载到新上下文的能力。每个新沙箱会话从零开始，除非 user-data-dir 已卷挂载。
- **没有凭据管理器集成** —— 没有 1Password / Keychain / 密码管理器的自动填充接入。
- **没有自动会话迁移** —— 配置文件之间或宿主与沙箱模式之间无法自动迁移。
