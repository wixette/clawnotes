# Infrastructure

The operational layer. Handles execution security, outbound messaging, process lifecycle, networking, update mechanism, heartbeat/analytics, and filesystem safety.

## Execution Approval System

The most complex subsystem within infra — controls which shell commands agents can run.

### Approval Flow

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

### Shell Command Analysis

- Splits on `&&`, `||`, `;` (preserves chains)
- Unwraps shell wrappers: `zsh -lc "inner cmd"` → analyzes inner command
- Resolves executable paths from PATH
- Detects inline commands vs script files
- **Obfuscation detection**: prevents shell escape tricks

### Safe Binary Profiles

Whitelisted binaries (mv, cp, rm, mkdir, ls, chmod, etc.) with per-binary argument validation. Example: `rm` only allowed with `-f`, `-r`, `-i` flags. Must be in trusted system directories (not CWD).

### Approval Persistence

Forwards requests with env, cwd, binding context (agentId, sessionKey). Persists "allow always" decisions. Skill executables auto-allowed when `autoAllowSkills=true`.

## Outbound Messaging

Message delivery pipeline from agent to channel.

### Delivery Flow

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

### Key Components

- **Core routing**: `deliver.ts`, `outbound-send-service.ts`, `outbound-policy.ts`
- **Message normalization**: `message.ts`, `payloads.ts`, `targets.ts`
- **Session binding**: `session-binding-service.ts`, `session-context.ts`
- **Tool actions**: `message-action-runner.ts` (channel-specific actions like reactions, pins)
- **Delivery queue**: `delivery-queue.ts` (FIFO buffer with retry + exponential backoff)

## Process Lifecycle & Daemon Management

### Graceful Restart

SIGUSR1-driven with deferral (waits for pending work):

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

### Platform-Specific Restart

| Platform | Mechanism |
|----------|-----------|
| macOS | `launchctl kickstart` (fallback: `bootstrap` + `kickstart`) |
| Linux | `systemctl --user restart openclaw-gateway` |
| Windows | Scheduled Task relaunch |

### Supervisor Detection

Detects supervisor context (`OPENCLAW_NO_RESPAWN=1`) to avoid orphaned processes. Signal handlers release locks on SIGINT/SIGTERM.

## Networking

### SSRF Prevention (`net/ssrf.ts`)

Comprehensive IP/hostname blocking:

**Blocked hostnames**: `localhost`, `metadata.google.internal`, `*.local`, `*.internal`

**Blocked IPv4**: loopback (127.0.0.0/8), private (10/172.16/192.168), link-local (169.254), carrier-grade NAT (100.64), multicast (224.0.0.0/4), broadcast, reserved (240.0.0.0/4)

**Blocked IPv6**: unspecified, loopback, link-local, unique local, multicast, embedded IPv4 (6to4, Teredo, NAT64, ISATAP)

**Two-phase validation**: pre-DNS check + post-DNS check (prevents DNS rebinding). Policy-based allowlists with `dangerouslyAllowPrivateNetwork` escape hatch.

### Other Networking

- **Proxy support**: reads `HTTP_PROXY`/`HTTPS_PROXY`, applies to fetch calls, respects `NO_PROXY`
- **Fetch guards**: request interception via undici global dispatcher
- **mDNS/Bonjour**: service discovery — macOS `dns-sd`, Linux `avahi-browse`, Tailnet DNS fallback

## Port Management

- Detect port availability
- On EADDRINUSE: `inspectPortUsage()` via lsof → identify PID, process name, user
- Friendly error with port owner details and `--port <free>` suggestion
- Detects if another OpenClaw instance is already running

## Update Mechanism

### Detection

1. **Install kind**: git repo vs npm package
2. **Git status**: fetch upstream, compare HEAD vs origin, count ahead/behind, check dirty state
3. **Dependency freshness**: lockfile mtime vs node_modules marker
4. **Registry version**: npm latest/beta dist-tags with semver comparison

### Channels

- `stable`: npm latest, git release tags
- `beta`: npm beta dist-tag
- `dev`: git main branch

### Package Manager Detection

Auto-detects pnpm, bun, npm from lockfiles and project structure.

## Heartbeat & Analytics

### Heartbeat Runner

Periodic "keep-alive" prompts to agents (configurable interval). Active hours filtering, visibility tracking. Triggers on: exec completion, cron events, session start. Separate smaller model for heartbeat (e.g., `claude-3-haiku`).

### Cost/Usage Tracking

- Parse session transcripts → accumulate token usage per provider
- Daily rollups, latency stats
- Per-provider API usage fetching (Claude, Codex, Copilot, Gemini, ZAI, Minimax)
- Per-provider API usage fetching and reporting

## Filesystem Safety

- **Boundary paths**: `boundary-path.ts` ensures reads stay within allowed root
- **Safe extraction**: `archive.ts` validates symlinks during tar/zip extraction
- **Symlink guards**: block traversal attacks
- **Atomic writes**: `fs-pinned-write-helper.ts` — temp file + rename for crash safety
- **Staged extraction**: unpack to staging dir, validate, then move to target

## Device & Pairing

- Device identity: SHA-256 based device ID
- Auth store: `~/.openclaw/identity/device-auth.json` (mode 0o600)
- Per-role token storage with scope tracking
- Pairing flow: token exchange, pending approval, file-based persistence

## Utilities

Retry/backoff, fixed-window rate limiting, file locking, environment variable handling, dotenv loading, path safety guards, SSH config/tunnel/SCP, Tailscale integration, TLS fingerprinting, clipboard access, machine naming, OS summary, diagnostic/system events.

## Key Files

| File | Purpose |
|------|---------|
| [`src/infra/exec-approvals-allowlist.ts`](../openclaw-snapshots/20260312/src/infra/exec-approvals-allowlist.ts) | Allowlist pattern matching |
| [`src/infra/exec-approvals-analysis.ts`](../openclaw-snapshots/20260312/src/infra/exec-approvals-analysis.ts) | Shell command parsing + analysis |
| [`src/infra/exec-safe-bin-policy.ts`](../openclaw-snapshots/20260312/src/infra/exec-safe-bin-policy.ts) | Safe binary profiles + arg validation |
| [`src/infra/exec-obfuscation-detect.ts`](../openclaw-snapshots/20260312/src/infra/exec-obfuscation-detect.ts) | Shell obfuscation detection |
| [`src/infra/exec-approval-forwarder.ts`](../openclaw-snapshots/20260312/src/infra/exec-approval-forwarder.ts) | Approval request forwarding |
| [`src/infra/outbound/deliver.ts`](../openclaw-snapshots/20260312/src/infra/outbound/deliver.ts) | Outbound message delivery |
| [`src/infra/outbound/delivery-queue.ts`](../openclaw-snapshots/20260312/src/infra/outbound/delivery-queue.ts) | Delivery queue with retry |
| [`src/infra/restart.ts`](../openclaw-snapshots/20260312/src/infra/restart.ts) | Graceful restart orchestration |
| [`src/infra/process-respawn.ts`](../openclaw-snapshots/20260312/src/infra/process-respawn.ts) | Detached process respawn |
| [`src/infra/net/ssrf.ts`](../openclaw-snapshots/20260312/src/infra/net/ssrf.ts) | SSRF prevention |
| [`src/infra/net/proxy-env.ts`](../openclaw-snapshots/20260312/src/infra/net/proxy-env.ts) | Proxy environment handling |
| [`src/infra/bonjour-discovery.ts`](../openclaw-snapshots/20260312/src/infra/bonjour-discovery.ts) | mDNS service discovery |
| [`src/infra/update-check.ts`](../openclaw-snapshots/20260312/src/infra/update-check.ts) | Version checking |
| [`src/infra/heartbeat-runner.ts`](../openclaw-snapshots/20260312/src/infra/heartbeat-runner.ts) | Heartbeat orchestration |
| [`src/infra/session-cost-usage.ts`](../openclaw-snapshots/20260312/src/infra/session-cost-usage.ts) | Token usage parsing |
| [`src/infra/archive.ts`](../openclaw-snapshots/20260312/src/infra/archive.ts) | Safe archive extraction |
| [`src/infra/device-identity.ts`](../openclaw-snapshots/20260312/src/infra/device-identity.ts) | Device ID generation |
| [`src/infra/fixed-window-rate-limit.ts`](../openclaw-snapshots/20260312/src/infra/fixed-window-rate-limit.ts) | Rate limiter |
