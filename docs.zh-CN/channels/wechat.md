# 微信（WeChat）

## 概述

OpenClaw 通过腾讯外部插件 `@tencent-weixin/openclaw-weixin` 连接微信。状态：外部插件。支持私聊和媒体文件。当前插件能力元数据中未公布群聊支持。

## 库

外部 npm 包 `@tencent-weixin/openclaw-weixin`，使用腾讯 iLink API。微信相关代码不在 OpenClaw 核心仓库中，由腾讯维护的外部插件提供。

## 频道 ID

- CLI 命令和配置中的频道 ID：`openclaw-weixin`
- npm 包名：`@tencent-weixin/openclaw-weixin`
- 用户侧名称：微信（WeChat）

## 安装

快速安装：

```bash
npx -y @tencent-weixin/openclaw-weixin-cli install
```

手动安装：

```bash
openclaw plugins install "@tencent-weixin/openclaw-weixin"
openclaw config set plugins.entries.openclaw-weixin.enabled true
openclaw gateway restart
```

## 认证

扫码登录——需在运行 Gateway 的同一台机器上执行：

```bash
openclaw channels login --channel openclaw-weixin
```

用手机微信扫描二维码并确认登录。插件在登录成功后将账号 Token 保存至本地。

## 多账号

再次运行登录命令即可添加另一个微信账号。多账号时，建议按账号、频道和发送方隔离私信会话：

```bash
openclaw config set session.dmScope per-account-channel-peer
```

## 访问控制

使用 OpenClaw 标准配对和白名单模型：

```bash
openclaw pairing list openclaw-weixin
openclaw pairing approve openclaw-weixin <CODE>
```

## 消息类型

- 支持私聊和媒体文件（图片、文件）
- 当前插件能力元数据中未公布群聊支持

## 工作原理

1. `openclaw plugins install` 安装 `@tencent-weixin/openclaw-weixin`
2. Gateway 发现插件清单并加载入口文件
3. 插件注册频道 ID `openclaw-weixin`
4. `openclaw channels login --channel openclaw-weixin` 启动扫码登录
5. 凭证存储在 OpenClaw 状态目录下
6. Gateway 启动时，插件为每个已配置账号启动微信监听器
7. 入站微信消息经频道契约规范化，路由至 Agent，再由插件出站路径发回

OpenClaw 核心保持频道无关。微信登录、腾讯 iLink API 调用、媒体上传/下载、上下文 Token 和账号监听均由外部插件负责。

## 兼容性

| 插件版本线 | OpenClaw 版本 | npm 标签 |
|----------|--------------|---------|
| `2.x` | `>=2026.3.22` | `latest` |
| `1.x` | `>=2026.1.0 <2026.3.22` | `legacy` |

若插件报告 OpenClaw 版本过旧：

```bash
openclaw plugins install @tencent-weixin/openclaw-weixin@legacy
```

## 平台特性

- 微信插件可能在 Gateway 旁边运行辅助进程（Sidecar）。已知问题（issue #68451）：辅助路径曾导致在 systemd 下出现 Gateway 重启循环。当前 OpenClaw 启动清理已排除当前进程及其父进程，该问题已修复
- 插件二进制必须是已编译的 TypeScript——若启动报告"requires compiled runtime output"，需等待插件发布者修复或临时禁用插件

## 故障排查

检查安装状态：

```bash
openclaw plugins list
openclaw channels status --probe
openclaw --version
```

若频道显示已安装但无法连接，确认插件已启用：

```bash
openclaw config set plugins.entries.openclaw-weixin.enabled true
openclaw gateway restart
```

若启用微信后 Gateway 反复重启，同时更新 OpenClaw 和插件：

```bash
npm view @tencent-weixin/openclaw-weixin version
openclaw plugins install "@tencent-weixin/openclaw-weixin" --force
openclaw gateway restart
```
