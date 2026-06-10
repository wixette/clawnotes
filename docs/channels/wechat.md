# WeChat

## Overview

OpenClaw connects to WeChat through Tencent's external `@tencent-weixin/openclaw-weixin` channel plugin. Status: external plugin. Direct chats and media are supported. Group chats are not advertised by the current plugin capability metadata.

## Library

External npm package `@tencent-weixin/openclaw-weixin`. Uses Tencent's iLink API. The WeChat code does not live in the OpenClaw core repo — it is a separately published external plugin.

## Channel ID

- Channel id in CLI commands and config: `openclaw-weixin`
- npm package: `@tencent-weixin/openclaw-weixin`
- Product name: WeChat (Weixin in Tencent's package naming)

## Install

Quick install:

```bash
npx -y @tencent-weixin/openclaw-weixin-cli install
```

Manual install:

```bash
openclaw plugins install "@tencent-weixin/openclaw-weixin"
openclaw config set plugins.entries.openclaw-weixin.enabled true
openclaw gateway restart
```

## Authentication

QR login — scan on the same machine that runs the Gateway:

```bash
openclaw channels login --channel openclaw-weixin
```

Scan the QR code with WeChat on your phone and confirm the login. The plugin saves the account token locally.

## Multi-Account

To add another WeChat account, run the login command again. For multiple accounts, isolate sessions by account, channel, and sender:

```bash
openclaw config set session.dmScope per-account-channel-peer
```

## Access Control

Uses the standard OpenClaw pairing and allowlist model:

```bash
openclaw pairing list openclaw-weixin
openclaw pairing approve openclaw-weixin <CODE>
```

## Message Types

- Direct chats and media (images, files) are supported
- Group chats are not advertised by current plugin capability metadata

## How It Works

1. `openclaw plugins install` installs `@tencent-weixin/openclaw-weixin`
2. The Gateway discovers the plugin manifest and loads the entrypoint
3. The plugin registers channel id `openclaw-weixin`
4. `openclaw channels login --channel openclaw-weixin` starts QR login
5. Credentials are stored under the OpenClaw state directory
6. On Gateway start, the plugin starts its Weixin monitor per configured account
7. Inbound WeChat messages are normalized through the channel contract, routed to the agent, and sent back through the plugin outbound path

OpenClaw core stays channel-agnostic. WeChat login, Tencent iLink API calls, media upload/download, context tokens, and account monitoring are all owned by the external plugin.

## Compatibility

| Plugin line | OpenClaw version | npm tag |
|-------------|-----------------|---------|
| `2.x` | `>=2026.3.22` | `latest` |
| `1.x` | `>=2026.1.0 <2026.3.22` | `legacy` |

If the plugin reports your OpenClaw version is too old:

```bash
openclaw plugins install @tencent-weixin/openclaw-weixin@legacy
```

## Platform Quirks

- The WeChat plugin can run helper work (a sidecar process) beside the Gateway. A known bug (issue #68451) caused the helper to kill the parent Gateway process under systemd. Current OpenClaw startup cleanup excludes the current process and its ancestors, resolving this
- Plugin binary must be compiled TypeScript — if startup reports "requires compiled runtime output", wait for the plugin publisher to ship a fix or temporarily disable the plugin

## Troubleshooting

Check install and status:

```bash
openclaw plugins list
openclaw channels status --probe
openclaw --version
```

If the channel shows as installed but does not connect, confirm the plugin is enabled:

```bash
openclaw config set plugins.entries.openclaw-weixin.enabled true
openclaw gateway restart
```

If the Gateway restarts repeatedly after enabling WeChat, update both OpenClaw and the plugin:

```bash
npm view @tencent-weixin/openclaw-weixin version
openclaw plugins install "@tencent-weixin/openclaw-weixin" --force
openclaw gateway restart
```
