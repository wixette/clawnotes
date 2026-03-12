# Browser Automation

## Architecture

Three-tier design: **Agent tool** → **Bridge server** (HTTP) → **Playwright-core / CDP** → Chromium.

```
Agent (browser tool)
  │  HTTP POST (token auth)
  ▼
Bridge Server (Express, loopback:18791)
  │  Playwright-core API + raw CDP WebSocket
  ▼
Chrome/Chromium (one process per profile, CDP port 18800-18899)
```

The agent never touches Playwright directly. All browser operations go through the bridge server's REST API, which translates them into Playwright locator actions or raw CDP calls.

## Execution Models

### Host browser (local Chrome)

Default mode. Launches or attaches to Chrome on the host machine. User data lives at `~/.openclaw/browser/{profile}/user-data/`. Supports an **extension relay** mode where an installed Chrome extension bridges CDP commands — lets agents control the user's actual browser tabs (one tab at a time, with stale-target recovery).

### Sandbox browser (Docker)

Runs Chromium inside a Docker container (`Dockerfile.sandbox-browser`) with:
- Read-only root filesystem, all capabilities dropped
- Xvfb + optional VNC/noVNC for visual debugging
- CDP exposed on mapped loopback port
- Container lifecycle tied to agent session scope (session/agent/shared)
- Hot-reload: config hash stored as Docker label; mismatch triggers recreation

### Node proxy (distributed)

When multiple gateway nodes have browser capability, the tool routes actions to a selected node via `gateway.nodes.browser` policy. Adds +5s timeout slack for the round-trip.

## Bridge Server API

Loopback-only Express server. Auth via `Authorization: Bearer <token>`.

### Core routes

| Route | Purpose |
|-------|---------|
| `POST /snapshot` | Page structure — two formats (see below) |
| `POST /act` | Element interaction (click, type, press, hover, drag, select, fill, evaluate, etc.) |
| `POST /navigate` | Go to URL (SSRF-validated) |
| `POST /screenshot` | PNG/JPEG capture, optional ref-label overlays |
| `POST /pdf` | Full-page PDF export |
| `GET /console` | Console messages, page errors, network requests |

### Tab management

| Route | Purpose |
|-------|---------|
| `GET /tabs` | List tabs with targetIds |
| `POST /tabs/open` | New tab (optional URL) |
| `POST /tabs/focus` | Switch active tab |
| `DELETE /tabs/{id}` | Close tab |

### State operations

| Route | Purpose |
|-------|---------|
| `POST /storage/get` | Read cookies / localStorage / sessionStorage |
| `POST /storage/set` | Write cookies / storage |
| `POST /storage/clear` | Clear by kind and key |

### Hooks

| Route | Purpose |
|-------|---------|
| `POST /hooks/dialog` | Accept/reject browser dialogs with optional prompt text |
| `POST /hooks/file-chooser` | Arm file input for upload (paths validated within `~/.openclaw/uploads/`) |

## Snapshot Modes

Two `format` options for `/snapshot`, each with two `refs` sub-modes:

**`format=aria`** — CDP `Accessibility.getFullAXTree`. Returns structured accessibility nodes (capped 500-2000 nodes). Good for dense pages where you need the full tree.

**`format=ai`** — Playwright `_snapshotForAI()`. Semantic HTML-to-text representation optimized for LLM consumption. Default max 80KB (10KB in "efficient" mode). Better token efficiency.

**Ref modes** determine how element references (e1, e2, …) are generated and resolved:
- `refs=role`: Playwright `ariaSnapshot()` → `getByRole()` locators. Fragile across reloads.
- `refs=aria`: Playwright aria-ref IDs. Stable across reloads. Preferred for multi-step flows.

Role refs are cached per tab (50-entry LRU) for cross-request stability.

## Element Interaction (`/act`)

All actions target elements via ref IDs from snapshots. Timeouts clamped 500ms–60s (default 8s).

| Kind | Key params |
|------|-----------|
| `click` | ref, doubleClick, button (left/right/middle), modifiers (Alt/Ctrl/Meta/Shift) |
| `type` | ref, text, submit (press Enter after), slowly (75ms/char) |
| `press` | key, delayMs |
| `hover` | ref |
| `drag` | startRef, endRef |
| `select` | ref, values |
| `fill` | fields (array of {ref, value} for checkboxes/radios/text) |
| `scrollIntoView` | ref |
| `resize` | width, height |
| `wait` | timeMs, selector, url, loadState, textGone |
| `evaluate` | fn (arbitrary JS in page context, 1-120s timeout) |
| `close` | closes current tab |

`evaluate` deserves a note: the bridge injects a `Promise.race()` timeout on the browser side to prevent Playwright's single-command queue from blocking. If that still hangs, it fires CDP `Runtime.terminateExecution` as emergency kill.

## Playwright Connection Management (`pw-session.ts`)

- Connections cached by CDP URL (`Map<string, ConnectedBrowser>`)
- In-flight deduplication prevents duplicate connect attempts
- 3 retries with exponential backoff (no retry on 429)
- Auto-cleanup on disconnect event
- Explicit proxy bypass for loopback CDP connections

### Per-page state tracking

Each connected page maintains circular buffers:
- Console messages (max 500): type, text, source location, timestamp
- Page errors (max 200): message, name, stack
- Network requests (max 500): method, URL, resource type, status, failure reason

Request IDs (r1, r2, …) are assigned sequentially. Response bodies retrievable by URL pattern match (wildcard `*`/`**`, max 200KB default, 5MB hard cap).

## Chrome Process Lifecycle (`chrome.ts`)

Executable resolution is platform-specific (registry on Windows, standard paths on macOS, `which` on Linux). Launch sequence:

1. Spawn Chrome with allocated CDP port
2. Poll readiness every 500ms for up to 20s
3. Verify WebSocket endpoint reachable (5s timeout)
4. Decorate user profile with OpenClaw-specific prefs

Shutdown: SIGTERM → wait 5s → SIGKILL.

## Multi-Profile System (`profiles.ts`, `config.ts`)

Each profile is an independent Chrome instance with its own CDP port, user data dir, and optional color. Port allocation from configurable range (default 18800-18899, 100 profiles max). A built-in "chrome" profile is auto-injected for extension relay mode.

Config supports hot-reload from disk: the server compares resolved vs. runtime config, detects profile additions/removals/modifications, and reconciles.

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

## SSRF Protection (`navigation-guard.ts`)

All `navigate` and `tabs/open` calls pass through the navigation guard:

- Protocol whitelist: `http`/`https` only (`about:blank` exempt)
- Pre-navigation DNS pinning in strict mode
- Post-navigation URL validation
- Redirect chain validation (when policy requires)
- Private network (RFC1918) allowed by default; configurable via `ssrfPolicy.allowPrivateNetwork`
- Hostname allowlists: exact match (`allowedHostnames`) or wildcard (`hostnameAllowlist`, e.g. `*.example.com`)

## Agent Tool Integration

The browser tool is registered via `createOpenClawTools()` in `src/agents/openclaw-tools.ts`. It receives sandbox context (`sandboxBrowserBridgeUrl`, `allowHostBrowserControl`) from the agent session.

Tool schema is a flat object (no `anyOf`/`oneOf` — required by Vertex AI). Action discrimination is via the `action` string field. The 16 actions map to bridge routes:

```
status → GET /
start/stop → POST /start, /stop
profiles → GET /profiles
tabs/open/focus/close → tab routes
snapshot/screenshot/navigate/console/pdf → agent routes
upload/dialog → hook routes
act → POST /act
```

For the extension relay ("chrome" profile), stale-tab recovery retries safe read-only actions (hover, scrollIntoView, wait) once without targetId when only one tab remains.

## Error Model

Custom error classes in `errors.ts` with HTTP status codes:

| Status | Error | When |
|--------|-------|------|
| 400 | BrowserValidationError | Bad params, SSRF block |
| 404 | BrowserTabNotFoundError | Stale targetId |
| 404 | BrowserProfileNotFoundError | Unknown profile |
| 409 | BrowserTargetAmbiguousError | Multiple tabs match |
| 409 | BrowserConflictError | Profile busy |
| 501 | — | Playwright unavailable |
| 507 | BrowserResourceExhaustedError | Tab limit, resource cap |

## Key Timeouts

| What | Default |
|------|---------|
| Chrome launch readiness | 20s (poll 500ms) |
| Chrome WS ready | 5s |
| Chrome stop | 5s (then SIGKILL) |
| CDP HTTP request | 30s |
| CDP handshake | 3s |
| Remote CDP timeout | 1.5s |
| Navigation | 20s (max 120s) |
| Interaction action | 8s (range 500ms–60s) |
| Evaluate | outer timeout configurable (max 120s) |
| Wait for download | 30s |
| Extension relay reconnect grace | 20s |
| Sandbox auto-start | 10s (check every 150ms) |

## Authenticated Browsing (Login-Protected Sites)

The architecture supports accessing login-protected sites through four paths, differing in user involvement and session persistence.

### Path 1: Extension relay — piggyback on the user's real Chrome

The most seamless path. The user installs a Chrome extension and clicks the "Browser Relay" toolbar icon on the target tab. The agent connects via the relay server (`extension-relay.ts`, port `controlPort + 1`) and **inherits the user's existing cookies, localStorage, and login sessions directly** — no login flow needed.

The relay authenticates its own infrastructure connection (HMAC-SHA256 token derived from `gateway.auth.token`), but is transparent to the browser's auth state. The agent sees exactly what the user sees.

- **User involvement**: Click the relay toolbar icon.
- **Config**: Built-in `"chrome"` profile with `driver: "extension"`, `attachOnly: true`.
- **Persistence**: Full — cookies live in the user's real Chrome profile on disk.

### Path 2: Persistent Chrome user-data-dir (host mode)

The agent launches Chrome with `--user-data-dir=~/.openclaw/browser/{profile}/user-data/` (`chrome.ts`). If the user logged in during a previous session using that profile, Chrome loads all persisted cookies and site data from disk on startup.

- **User involvement**: One-time login during the first agent session (agent drives the form, or user interacts via VNC). Subsequent sessions are automatic.
- **Persistence**: Full on disk. Survives Chrome restarts.
- **Limitation**: Host mode only. Sandbox containers default to `/tmp` (see Path 4).

### Path 3: Agent drives the login form

The agent uses snapshot → act to fill credentials programmatically:

```
POST /navigate        → login page
POST /snapshot        → get refs (username=e3, password=e5, submit=e7)
POST /act             → {kind:"type", ref:"e3", text:"user@example.com"}
POST /act             → {kind:"type", ref:"e5", text:"s3cret", submit:true}
```

Password fields (`<input type="password">`) are handled identically to text fields by Playwright's `locator.fill()` / `locator.type()`. No special casing.

The user must supply credentials to the agent somehow (chat message, config, env var). Once the server sets session cookies, the browser stores them in context and subsequent requests are authenticated.

**Programmatic shortcuts** (skip the form entirely if you already have tokens):

| Route | What it does |
|-------|-------------|
| `POST /cookies/set` | Inject session cookies directly (`page.context().addCookies()`) |
| `POST /set/credentials` | Set HTTP Basic Auth username/password (`page.context().setHTTPCredentials()`) — applied to all requests |
| `POST /set/headers` | Inject custom headers like `Authorization: Bearer <token>` (`page.context().setExtraHTTPHeaders()`) |

These are useful when the agent can obtain tokens via API (e.g., `/api/login` endpoint) and inject them without touching a form at all.

### Path 4: User logs in manually via VNC (sandbox mode)

For sandbox containers, noVNC is exposed on port 6080 when not running headless. The user opens the noVNC URL, sees the Chromium instance inside the container, and performs login manually — handling CAPTCHAs, 2FA, OAuth redirects, or anything the agent can't automate.

- **User involvement**: Active manual interaction through the VNC viewer (password-protected, 8-char random or configured).
- **Persistence**: Ephemeral by default — Chrome data lives at `/tmp/openclaw-home/.chrome` inside the container. Container restart = logged out.
- **To persist**: Configure `browser.binds` in sandbox config to mount the Chrome data dir to a host volume.

### State persistence summary

| Execution model | Cookie storage | Survives restart? | How to persist |
|----------------|---------------|-------------------|----------------|
| Host + user-data-dir | `~/.openclaw/browser/{profile}/user-data/` | Yes | Automatic (on-disk) |
| Extension relay | User's real Chrome profile | Yes | Automatic (user's Chrome) |
| Sandbox (default) | `/tmp/openclaw-home/.chrome` in container | No | Configure `browser.binds` volume mount |
| Programmatic injection | In-memory Playwright context | No | Re-inject on each session |

### What's NOT built

- **No Playwright `storageState` save/restore** — no serialize-cookies-to-JSON-and-reload-into-new-context capability. Each new sandbox session starts clean unless the user-data-dir is volume-mounted.
- **No credential manager integration** — no 1Password / Keychain / password-manager hookup for auto-fill.
- **No automatic session migration** between profiles or between host and sandbox modes.
