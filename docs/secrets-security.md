# Secrets & Security

Credential management (`src/secrets/`) and security utilities (`src/security/`).

## Secret Storage Backends

Three backend types for resolving secret references:

### Environment Variables (`env`)

Simplest backend — reads from `process.env`. Optional `allowlist` restricts which env vars can be referenced.

### File-based (`file`)

Two modes:
- **`singleValue`**: entire file content is the secret (newlines stripped)
- **`json`** (default): JSON object, secrets accessed via JSON Pointer (RFC 6901) paths

Security: file must be owned by current user, not world/group-writable. Optional symlink path support.

### Executable (`exec`)

Protocol-based resolution via child process:

```
Parent → stdin:  { protocolVersion: 1, provider: "vault", ids: ["api-key", "token"] }
Child  → stdout: { protocolVersion: 1, values: { "api-key": "sk-...", "token": "..." } }
```

Configurable: `timeoutMs` (default 5s), `noOutputTimeoutMs`, `maxOutputBytes` (default 1MB). Execution context: filtered env via `passEnv`/`env` properties. Path safety: `trustedDirs`, `allowInsecurePath`, `allowSymlinkCommand`.

## Secret References

Three reference forms in config:

1. **Direct**: `{ source: "env"|"file"|"exec", provider: "my-vault", id: "api-key" }`
2. **Template**: `"${ENV_VAR_NAME}"` (env-only, uses default provider)
3. **Legacy**: `{ source, id }` (provider inferred from defaults)

### Resolution Limits

| Limit | Default | Purpose |
|-------|---------|---------|
| `maxProviderConcurrency` | 4 | Parallel provider calls |
| `maxRefsPerProvider` | 512 | Refs per single provider call |
| `maxBatchBytes` | 256 KB | Exec request payload size |

### Reference ID Validation

- Env var names: `^[A-Z][A-Z0-9_]{0,127}$`
- File paths: RFC 6901 JSON Pointer (escape sequences: `~0`→`~`, `~1`→`/`)
- Exec IDs: `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,255}$` with path traversal blocking

## Credential Types

Three modes stored in auth profiles (`auth-profiles.json` per agent):

| Mode | Fields | Notes |
|------|--------|-------|
| `api_key` | key, optional email | Static, no expiry |
| `oauth` | access, refresh, expires | Auto-refreshable via `@mariozechner/pi-ai` |
| `token` | token, optional expires | Static bearer, optionally expiring |

Auth profile cooldowns tracked per-profile: default 5h backoff, max 24h, 24h failure window.

## Encryption at Rest

**No encryption library** — relies on OS file permissions:

```typescript
// All sensitive files written as:
fs.writeFileSync(path, data, 'utf8');
fs.chmodSync(path, 0o600);  // owner read/write only
// Directories:
fs.mkdirSync(dir, { recursive: true, mode: 0o700 });
```

Atomic writes via temp file + rename to prevent partial writes on crash.

Sensitive file locations:
- `~/.openclaw/identity/device-auth.json` (device tokens)
- `~/.openclaw/agents/{agentId}/agent/auth-profiles.json` (API keys, OAuth tokens)

## Security Utilities

### Timing-Safe Secret Comparison (`secret-equal.ts`)

```typescript
function safeEqualSecret(provided, expected) {
  const hash = (s) => createHash("sha256").update(s).digest();
  return timingSafeEqual(hash(provided), hash(expected));
}
```

Prevents timing attacks by comparing SHA-256 hashes with constant-time comparison.

### ReDoS Prevention (`safe-regex.ts`)

Analyzes regex tokens to detect catastrophic backtracking patterns (`(a+)+`, `(a*)*`, ambiguous alternations with infinite quantifiers). LRU cache (256 entries, 2048 char test window). Returns `null` for unsafe patterns.

### Prompt Injection Detection (`external-content.ts`)

14 suspicious patterns detected:
- `ignore.*previous.*instructions`
- `you are now a`
- `system:\s*(prompt|override)`
- `rm -rf`, `delete all`
- `</?system>` tags, `[System Message]`

**Wrapping mechanism**: external content wrapped with unique random boundary markers (8-byte hex ID). Anti-spoofing: homoglyph/fullwidth character detection for `<<` variants. Security warning prepended to wrapped blocks.

### SSRF Prevention

Covered in detail in [infra.md](infra.md) (`src/infra/net/ssrf.ts`). Blocks private IPs, metadata endpoints, link-local addresses. Two-phase DNS validation.

### HTML Sanitization for Plain Text

Converts HTML to channel-appropriate markup: `<b>` → `*bold*` (WhatsApp), `<br>` → `\n`, strips remaining tags.

## Crypto Primitives

All Node.js built-in `crypto`:

| Primitive | Usage |
|-----------|-------|
| SHA-256 (`createHash`) | Device identity, approval signing, config hashing |
| `randomBytes()` | Secure token generation, boundary markers |
| `randomUUID()` | Session IDs, unique identifiers |
| `timingSafeEqual()` | Constant-time secret comparison |
| `createPrivateKey()` + `sign()` | Apple Push Notification (APNS) JWT signing |

No external encryption libraries. HTTPS/TLS handles encryption in transit (via Node.js `undici`).

## Rate Limiting

Fixed-window rate limiter (`src/infra/fixed-window-rate-limit.ts`):

```typescript
createFixedWindowRateLimiter({ maxRequests: 120, windowMs: 10_000 })
// Returns: { allowed: boolean, retryAfterMs: number, remaining: number }
```

Used for ACP session creation, control-plane writes, and other abuse-sensitive endpoints.

## Key Files

| File | Purpose |
|------|---------|
| [`src/secrets/resolve.ts`](../openclaw-snapshots/20260605/src/secrets/resolve.ts) | Secret resolution engine (env, file, exec backends) |
| [`src/secrets/ref-contract.ts`](../openclaw-snapshots/20260605/src/secrets/ref-contract.ts) | Reference ID validation patterns |
| [`src/secrets/shared.ts`](../openclaw-snapshots/20260605/src/secrets/shared.ts) | Secure file write helpers (0o600 permissions) |
| [`src/config/types.secrets.ts`](../openclaw-snapshots/20260605/src/config/types.secrets.ts) | Secret provider config types |
| [`src/security/secret-equal.ts`](../openclaw-snapshots/20260605/src/security/secret-equal.ts) | Timing-safe comparison |
| [`src/security/safe-regex.ts`](../openclaw-snapshots/20260605/src/security/safe-regex.ts) | ReDoS prevention |
| [`src/security/external-content.ts`](../openclaw-snapshots/20260605/src/security/external-content.ts) | Prompt injection detection |
| [`src/security/dangerous-tools.ts`](../openclaw-snapshots/20260605/src/security/dangerous-tools.ts) | Dangerous tool list for ACP |
| [`src/agents/auth-profiles/oauth.ts`](../openclaw-snapshots/20260605/src/agents/auth-profiles/oauth.ts) | OAuth credential handling |
| [`src/agents/auth-profiles/profiles.ts`](../openclaw-snapshots/20260605/src/agents/auth-profiles/profiles.ts) | Auth profile management |
| [`src/infra/device-identity.ts`](../openclaw-snapshots/20260605/src/infra/device-identity.ts) | Device ID (SHA-256) |
| [`src/infra/device-auth-store.ts`](../openclaw-snapshots/20260605/src/infra/device-auth-store.ts) | Device auth token storage |
| [`src/infra/net/ssrf.ts`](../openclaw-snapshots/20260605/src/infra/net/ssrf.ts) | SSRF prevention |
| [`src/infra/fixed-window-rate-limit.ts`](../openclaw-snapshots/20260605/src/infra/fixed-window-rate-limit.ts) | Rate limiter |
