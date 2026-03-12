# Skills

## What is a Skill?

A skill is a structured, discoverable instruction set that enhances what an agent can do. Unlike tools (which are executable functions), skills are primarily **documentation artifacts** — markdown files with YAML frontmatter that get injected into the agent's system prompt so the model knows how to use them.

Skills can optionally dispatch to tools via `command-dispatch: tool`, but they are not tools themselves.

## Skill Format

Each skill lives in a directory with a `SKILL.md` file:

```markdown
---
name: nano-pdf
description: Edit PDFs with natural language
metadata:
  openclaw:
    emoji: "📄"
    requires: ["nano-pdf"]
    install:
      brew: nano-pdf
user-invocable: true
disable-model-invocation: false
command-dispatch: tool
command-tool: nano-pdf
---

## Usage

Use the `nano-pdf` CLI to edit PDF files...
```

### Key Frontmatter Fields

| Field | Purpose |
|-------|---------|
| `name` | Skill identifier |
| `description` | Human-readable description |
| `user-invocable` | Can user trigger via chat command (e.g., `/nano-pdf`) |
| `disable-model-invocation` | Prevent model from referencing this skill |
| `command-dispatch` | Optional `"tool"` — maps slash command directly to a tool |
| `command-tool` | Which tool to dispatch to |
| `metadata.openclaw` | OpenClaw-specific: emoji, requirements, install specs |

## Discovery & Loading

Skills discovered from multiple sources with defined precedence (lowest → highest):

| Source | Location | Notes |
|--------|----------|-------|
| Extra dirs | `config.skills.load.extraDirs` | User-specified external paths |
| Plugin | Plugin manifests (enabled plugins) | Dynamically loaded |
| Bundled | `<root>/skills` or `OPENCLAW_BUNDLED_SKILLS_DIR` | Shipped with OpenClaw |
| Managed | `~/.openclaw/config/skills` | Admin-managed |
| Personal agents | `~/.agents/skills` | User's personal skill library |
| Project agents | `<workspace>/.agents/skills` | Project-specific |
| Workspace | `<workspace>/skills` | Per-project overrides (highest priority) |

Higher-priority sources override lower ones when skill names collide.

Plugin skills loaded after checking plugin enable state, ACP routing rules, and memory slot decisions.

## How Skills Are Used

Skills are **not directly executed** — they're integrated into the system prompt:

1. `buildWorkspaceSkillsPrompt()` formats eligible skills into a markdown block
2. Block injected into agent's system prompt
3. Model reads skill descriptions and decides how to use them
4. Skills marked `user-invocable: true` generate slash commands (e.g., `/nano-pdf`)
5. Optional `command-dispatch: tool` maps a command directly to a tool invocation

### Skill Filtering

- Per-agent: `agents.list[].skills` — allowlist of skill names (undefined = all)
- Max skills in prompt: `skills.limits.maxInPrompt`
- Max chars: `skills.limits.maxChars`
- Bundled allowlist: `skills.allowBundled` (restrict which bundled skills load)

## Configuration

```yaml
skills:
  allowBundled: ["nano-pdf", "coding-agent"]  # undefined = all
  install:
    preferBrew: true
    nodeManager: "pnpm"
  limits:
    maxCandidatesPerRoot: 100
    maxLoadedPerSource: 50
    maxInPrompt: 30
    maxChars: 50000
  entries:
    nano-pdf:
      enabled: true
      env:
        API_KEY: "..."
```

## Bundled Skills Catalog (58 skills)

All bundled skills live in `skills/*/SKILL.md` (core) or `extensions/*/skills/*/SKILL.md` (extension). Most wrap existing CLIs — the SKILL.md teaches the model how to use the CLI, and `metadata.openclaw.install` declares how to install it.

### Productivity & Notes

| Skill | CLI | What it does |
|-------|-----|-------------|
| `apple-notes` | `memo` | Create, view, edit, delete, and search Apple Notes. Supports folders and rich text. macOS only. |
| `apple-reminders` | `remindctl` | Manage Apple Reminders lists and tasks — create, complete, delete, query by date/list. macOS only. |
| `bear-notes` | `grizzly` | Create and manage notes in Bear app. Supports tags, markdown, search, and archiving. macOS only. |
| `obsidian` | `obsidian-cli` | Read, create, search, and link notes in Obsidian vaults. Handles frontmatter and wiki-links. |
| `notion` | Notion REST API | CRUD on pages, databases, and blocks. Uses API token auth (`NOTION_TOKEN`). No CLI binary — direct HTTP. |
| `things-mac` | Things 3 URL scheme | Task management in Things 3 — projects, areas, tags, deadlines, checklists. macOS only. |
| `trello` | Trello REST API | Boards, lists, cards, labels, members. API key + token auth. |
| `canvas` | (built-in tool) | Render HTML/CSS/JS content on connected OpenClaw display nodes. Command-dispatch to `canvas` tool. |

### Communication & Messaging

| Skill | CLI | What it does |
|-------|-----|-------------|
| `bluebubbles` | BlueBubbles API | Send iMessages through BlueBubbles server. Requires running BlueBubbles instance with API key. |
| `discord` | (message tool) | Discord-specific operations: reactions, pins, thread creation, message formatting. Dispatches to message tool. |
| `imsg` | `imsg` | Send/receive iMessage and SMS via Messages.app CLI. Read conversations, send to contacts. macOS only. |
| `slack` | (message tool) | Slack actions: reactions, pins, channel topics, threaded replies. Dispatches to message tool. |
| `wacli` | `wacli` | WhatsApp messaging — send messages, read chat history, list contacts/groups. Requires linked device. |
| `xurl` | `xurl` | X (Twitter) API CLI — post tweets, read timelines, send DMs, search. OAuth token auth. |
| `voice-call` | (built-in tool) | Make and receive voice calls via Twilio, Telnyx, or Plivo. Dispatches to voice-call tool. |

### Development & Coding

| Skill | CLI | What it does |
|-------|-----|-------------|
| `coding-agent` | Various | Delegate tasks to external coding agents: Codex CLI, Claude Code, Pi, OpenCode. Spawns sub-processes with workspace context. Supports parallel delegation to multiple agents. |
| `github` | `gh` | Full GitHub workflow: create/review PRs, manage issues, check CI status, browse repos, releases. Wraps GitHub CLI. |
| `gh-issues` | `gh` + sub-agents | Auto-fix GitHub issues by spawning parallel sub-agents per issue. Each agent gets issue context, creates a fix branch, and opens a PR. |
| `oracle` | (built-in) | Bundle a prompt with specified files into a single long-context payload for analysis. Useful for cross-file reasoning without tool calls. |
| `skill-creator` | (built-in) | Create, edit, and improve SKILL.md files. Knows the skill format spec and validates frontmatter. |

### Files, Documents & Media

| Skill | CLI | What it does |
|-------|-----|-------------|
| `nano-pdf` | `nano-pdf` | Edit PDFs with natural language — merge, split, rotate, add/remove pages, fill forms, extract text. Install via brew. |
| `video-frames` | `ffmpeg` | Extract frames at timestamps or intervals, create clips, generate thumbnails from video files. |
| `camsnap` | RTSP/ONVIF | Capture frames or short clips from network security cameras. Supports RTSP streams and ONVIF discovery. |

### Audio & Speech

| Skill | CLI | What it does |
|-------|-----|-------------|
| `openai-whisper` | `whisper` | Local speech-to-text transcription using OpenAI's Whisper model. Fully offline, no API key needed. Install via `uv`. |
| `openai-whisper-api` | OpenAI API | Cloud speech-to-text via OpenAI Whisper API. Faster than local, requires `OPENAI_API_KEY`. |
| `sag` | `sag` | Text-to-speech via ElevenLabs API with local audio playback. Multiple voices, streaming output. |
| `sherpa-onnx-tts` | `sherpa-onnx` | Local offline text-to-speech. No API key, runs ONNX models locally. Install via Go. |
| `songsee` | `songsee` | Generate spectrograms (visual frequency plots) from audio files. Useful for audio analysis. |

### AI & Image Generation

| Skill | CLI | What it does |
|-------|-----|-------------|
| `gemini` | `gemini` | One-shot queries to Google Gemini models. Useful for quick second opinions or Gemini-specific capabilities. |
| `nano-banana-pro` | Gemini 3 Pro API | Generate images using Google's Gemini 3 Pro model. Returns image URLs. |
| `openai-image-gen` | OpenAI Images API | Batch image generation via DALL-E/GPT-Image. Supports size, style, and quality parameters. |

### Smart Home & Hardware

| Skill | CLI | What it does |
|-------|-----|-------------|
| `blucli` | `blucli` | Control Bluesound/NAD audio players — play, pause, volume, queue, presets, grouping. |
| `eightctl` | `eightctl` | Control Eight Sleep smart mattress — temperature, schedules, alarm, sleep tracking data. |
| `openhue` | `openhue` | Philips Hue lighting — on/off, brightness, color, scenes, rooms, schedules. Discovers bridge automatically. |
| `sonoscli` | `sonoscli` | Sonos speaker control — playback, volume, grouping, favorites, queue management. |
| `spotify-player` | `spogo` / `spotify_player` | Terminal Spotify — play, pause, skip, search, playlists, queue. Requires Spotify Premium. |

### Utilities

| Skill | CLI | What it does |
|-------|-----|-------------|
| `1password` | `op` | Access 1Password vaults — read secrets, list items, create/edit entries. Uses 1Password CLI with biometric unlock. |
| `blogwatcher` | `blogwatcher` | Monitor blogs and RSS/Atom feeds for new posts. Configurable check intervals, content summarization. |
| `clawhub` | `clawhub` | Discover, install, and publish skills from the ClawHub registry (skill marketplace). |
| `gifgrep` | `gifgrep` | Search GIFs from Tenor and Giphy. TUI picker for selecting the right GIF. |
| `gog` | `gog` | Google Workspace CLI — Gmail, Calendar, Drive, Docs, Sheets, Contacts. OAuth auth. Broad workspace access. |
| `goplaces` | `goplaces` | Google Places API lookup — find businesses, get details, reviews, hours, directions. |
| `healthcheck` | (built-in) | Host security audit — checks firewall, disk encryption, open ports, software updates, SSH config. |
| `himalaya` | `himalaya` | IMAP/SMTP email client — read, send, search, manage folders. Supports multiple accounts. |
| `mcporter` | `mcporter` | Manage MCP (Model Context Protocol) servers — install, configure, start/stop, list available servers. |
| `model-usage` | (built-in) | Display model token usage and cost summaries from CodexBar. Tracks spending across providers. |
| `ordercli` | `ordercli` | Track food delivery orders from Foodora/Deliveroo — order status, ETA, history. |
| `peekaboo` | `peekaboo` | macOS UI automation — click buttons, read screen content, interact with any app via accessibility APIs. macOS only. |
| `session-logs` | (built-in) | Search and analyze agent session transcripts — find past conversations, extract decisions, debug issues. |
| `summarize` | (built-in) | Summarize URLs (web pages), local files, or YouTube videos. Extracts key points into concise summaries. |
| `tmux` | `tmux` | Remote-control tmux sessions — create, attach, send keys, capture panes. For managing long-running processes. |
| `weather` | `wttr.in` | Current weather and multi-day forecasts for any location. Uses wttr.in API (no key needed). |

### Extension Skills

These ship with OpenClaw extensions (plugins), not the core skills directory.

| Skill | Extension | What it does |
|-------|-----------|-------------|
| `feishu-doc` | Feishu | Read and write Feishu/Lark documents with tables, images, and rich formatting. |
| `feishu-drive` | Feishu | Cloud storage file management — upload, download, list, move, search files in Feishu Drive. |
| `feishu-perm` | Feishu | Manage document permissions and collaborators in Feishu workspace. |
| `feishu-wiki` | Feishu | Navigate and edit Feishu knowledge base (wiki) — spaces, nodes, content. |
| `prose` | open-prose | OpenProse VM for multi-agent prose workflows — collaborative writing with approval stages. |
| `lobster` | lobster | Multi-step agent workflows with human approval checkpoints between stages. |
| `diffs` | diffs | Generate real diffs with viewer URLs and file artifacts. Richer than plain text diffs. |
| `acp-router` | acp-router | Route ACP (Agent Communication Protocol) harness requests to Pi, Claude Code, Codex, OpenCode, or Gemini CLI backends. |

### Installation Methods

Skills declare install requirements in `metadata.openclaw.install`:

| Method | Example | Notes |
|--------|---------|-------|
| `brew` | `nano-pdf` | Homebrew formula |
| `brew-cask` | (macOS apps) | Homebrew Cask |
| `go` | `sherpa-onnx-tts` | `go install` from module path |
| `npm` / `node` | (Node packages) | Via configured `nodeManager` (npm/pnpm/yarn) |
| `uv` | `openai-whisper` | Python package via uv |
| `download` | (binary releases) | Direct download + extract |

Skills can restrict to specific OSes via `metadata.openclaw.os` (e.g., `["darwin"]` for macOS-only).

## Skills vs Tools

| Aspect | Skills | Tools |
|--------|--------|-------|
| Nature | Documentation/instructions | Executable functions |
| Execution | Model interprets and follows | Direct function invocation |
| Registration | SKILL.md files discovered from directories | Factory functions in code |
| Prompt injection | Formatted into system prompt | Schema listed in tool catalog |
| User invocation | Slash commands (optional) | Via model tool calls |
| Can dispatch to tools | Yes (via `command-dispatch: tool`) | N/A |

## Sandbox Sync

When `workspaceAccess !== "rw"`, skills are **copied into the sandbox workspace** at startup (not mounted), allowing the model to access skill definitions even in isolated containers.
