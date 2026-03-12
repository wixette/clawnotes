# Sandbox

## Purpose

Docker-based execution isolation for agent tool operations. Protects the host from accidental or unsafe agent actions. Not for untrusted code per se — config is trusted, but the sandbox prevents foot-guns and constrains tool execution.

## Implementation

All sandboxing uses **Docker containers** (no VM or process isolation fallback).

- Default image: `openclaw-sandbox:bookworm-slim` (Debian bookworm)
- One container per sandbox scope
- Containers created on-demand, reused if "hot" (within 5 minutes)
- Garbage-collected by idle/age pruning

## Modes & Scopes

### Modes (`agents.defaults.sandbox.mode`)

| Mode | Behavior |
|------|----------|
| `off` | No sandboxing; tools run on host |
| `non-main` | Only non-main sessions sandboxed (main agent runs on host for speed) |
| `all` | All sessions sandboxed |

### Scopes (`agents.defaults.sandbox.scope`)

| Scope | Isolation |
|-------|-----------|
| `session` | Each session gets its own container + workspace |
| `agent` | All sessions for an agent share a container |
| `shared` | All agents share one container (minimum resources) |

Per-agent overrides: `agents.list[{id}].sandbox.*`.

## Container Lifecycle

### Creation (`ensureSandboxContainer()`)
1. Generate container name from session key hash
2. Validate security settings (bind mounts, network, seccomp/apparmor)
3. Check for existing hot container (reuse if config matches)
4. Build Docker `create` args with security settings
5. Register in sandbox registry (`~/.openclaw/sandbox/containers.json`)

### Execution
- Tools run inside container via `execDocker()`
- File operations via **FS-Bridge** (translates host ↔ container paths safely)
- Workspace mounted at `/workspace`

### Cleanup
- Idle timeout: `sandbox.prune.idleHours` (default 24)
- Max age: `sandbox.prune.maxAgeDays` (default 7)
- Manual: `removeSandboxContainer()` force-stops and unregisters

## What Runs Where

| Inside Sandbox | Outside (Host) |
|---------------|----------------|
| Shell commands (`exec`) | Core agent logic |
| File read/write/edit | Model API calls |
| Process management | Plugin execution |
| apply_patch | Browser bridge server |
| | Credential storage |

### Default Tool Allow/Deny

**Allowed in sandbox**: `exec`, `process`, `read`, `write`, `edit`, `apply_patch`, `image`, `sessions_*`, `subagents`, `session_status`.

**Denied in sandbox**: `browser`, `canvas`, `nodes`, `cron`, `gateway`, channel tools (discord, slack, telegram, etc.).

## Security Boundaries

### Filesystem
- **Blocked host paths**: `/etc`, `/proc`, `/sys`, `/dev`, `/root`, `/boot`, `/run`, `/var/run/docker.sock`
- Read-only root filesystem; only `/tmp`, `/var/tmp`, `/run` writable (tmpfs)
- Bind mounts validated — relative paths and volume names rejected
- FS-Bridge enforces path boundaries (symlink escape prevention)

### Network
- Default: `network: none` (no network access)
- Dangerous modes blocked: `host` network, `container:*` namespace join (unless `dangerouslyAllowContainerNamespaceJoin`)

### Capabilities
- Default: `capDrop: ["ALL"]` — no Linux capabilities
- Security profiles: seccomp + AppArmor configurable (must not be `"unconfined"`)

### User/Permissions
- Container runs as specified user (auto-detected from workspace ownership if not configured)
- Separate processes, no shared memory/IPC

## Docker Configuration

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

### Browser Sandbox

Separate container for browser automation:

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

Critical component for secure file operations:

- Translates host paths to container paths
- Enforces path boundary safety (symlink following, escape prevention)
- Uses shell commands inside container for mutations
- Operations: `readFile`, `writeFile`, `mkdirp`, `remove`, `rename`, `stat`

## Security Validation

`validateSandboxSecurity()` runs at container creation time (not config parse time), blocking dangerous configurations:
- Reserved container targets (e.g., mounting over `/etc`)
- External bind sources outside workspace
- Container namespace joins
- Unconfined security profiles
