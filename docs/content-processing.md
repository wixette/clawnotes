# Content Processing

Handles media intake, transformation, delivery, and generation across all channels. Key directories:

- `src/media/` — file type detection, image ops, PDF extraction, media store/cache
- `src/media-understanding/` — vision/audio analysis pipeline with multi-provider support
- `src/image-generation/` — unified image generation API (generate + edit modes)
- `src/video-generation/` — unified video generation API
- `src/music-generation/` — unified music/audio generation API
- `src/markdown/` — HTML/Markdown conversion with per-channel rendering
- `src/link-understanding/` — URL extraction and web content processing
- `src/tts/` — text-to-speech synthesis

## Content Types & Size Limits

| Kind | MIME Types | Max Size |
|------|-----------|----------|
| **Image** | jpeg, png, gif, webp, heic, heif | 6 MB |
| **Audio** | mpeg, wav, ogg, flac, aac, opus, m4a, mp4 | 16 MB |
| **Video** | mp4, quicktime, avi, webm, mkv | 16 MB |
| **Document** | pdf, txt, md, html, csv, json, docx, xlsx, pptx, zip, etc. | 100 MB |

Additional input limits (configurable): input files 5 MB, input images 10 MB, text 200K chars, PDF 4 pages / 4M pixels.

## Image Processing (`src/media/image-ops.ts`)

Pipeline: receive → validate MIME → HEIC normalization → EXIF orientation → resize/compress → deliver.

**HEIC/HEIF conversion**: auto-converts to JPEG via Sharp library (fallback to macOS `sips` tool). Backend selectable via `OPENCLAW_IMAGE_BACKEND`.

**EXIF orientation**: reads JPEG EXIF metadata (8 possible rotation/flip values) to handle mobile uploads correctly.

**Adaptive resize & compression**: grid-based approach — tries side lengths [2048, 1800, 1600, 1400, 1200, 1000, 800] with quality steps [85, 75, 65, 55, 45, 35%] to fit within size budget.

## PDF Processing (`src/media/pdf-extract.ts`)

Two extraction modes:

1. **Text extraction** (primary) — via `pdfjs-dist`, extracts text from each page (max 4 pages), joins with `\n\n`. If extracted text < 200 characters, falls back to image mode.

2. **Image extraction** (fallback) — renders pages to PNG via `@napi-rs/canvas`, scales to max 4M pixels total, outputs base64 PNG per page. Graceful fallback if Canvas unavailable.

## Audio: Transcription (STT) & Synthesis (TTS)

### Speech-to-Text

**Providers**: Deepgram (primary), OpenAI Whisper, Groq (Whisper-compatible), Google Cloud Speech-to-Text. Auto-selects best provider via config.

**Pipeline**: receive audio → validate size (skip files < ~512 bytes as silence/noise) → detect codec/sample rate via ffprobe → transcribe → optionally echo transcript back to user for verification.

### Text-to-Speech

**Providers**:
| Provider | Model | Voices |
|----------|-------|--------|
| OpenAI | gpt-4o-mini-tts | alloy, echo, fable, onyx, nova, shimmer |
| ElevenLabs | eleven_multilingual_v2 | configurable voice IDs |
| Edge | Microsoft Edge TTS | free, multiple languages |

**Output formats by channel**:
- Default: MP3 @ 44.1kHz / 128kbps
- Telegram: Opus @ 48kHz / 64kbps (voice-note optimized)
- Telephony: PCM @ 24kHz (OpenAI) or 22.05kHz (ElevenLabs)

**Features**: max 1500 chars input (configurable), auto-mode (off/always/inbound/tagged), text summarization before synthesis (with configurable model), markdown stripping, TTS directive parsing.

## Video Processing

Uses ffmpeg/ffprobe for codec detection, metadata extraction, and audio track extraction. Vision model providers describe video content via `describeVideo()`. Base64 size estimation for budget-aware encoding.

## Media Understanding Pipeline (`src/media-understanding/`)

Orchestrates multi-modal content analysis before passing to agent.

**Provider registry** — each provider implements a capability interface:

| Provider | Vision (images) | Audio (STT) | Video |
|----------|:---:|:---:|:---:|
| Anthropic (Claude) | yes | — | — |
| Google (Gemini) | yes | yes | — |
| OpenAI (GPT-4V / Whisper) | yes | yes | — |
| Groq (Whisper) | — | yes | — |
| Deepgram | — | yes | — |
| Minimax, Mistral, Moonshot, Zai | yes | — | — |

**Execution pipeline** (`runner.ts` → `apply.ts`):

1. Normalize attachments from message context
2. Resolve local file paths (respecting inbound path policy)
3. Load remote media (with attachment cache, lazy loading, temp file cleanup)
4. Execute capabilities in order: image → audio → video
5. Format outputs with section headers
6. Inject descriptions into message body for agent processing

**Decision tracking**: logs per-capability outcome (success/skipped/disabled), per-attachment attempt history, provider/model selection rationale.

## Media Store & Caching (`src/media/store.ts`)

Local cache at `~/.openclaw/media/`:

- **TTL**: 2 minutes (default)
- **Max file size**: 5 MB
- **Filename format**: `{original}---{uuid}.{ext}` (sanitized, max 60 chars)
- **Permissions**: files 0o644 (readable for Docker), directories 0o700
- **Cleanup**: `cleanOldMedia(ttlMs)` with recursive pruning of empty directories
- **Fetch**: HTTP/HTTPS streaming via Node.js pipeline, with pinned hostname support (SSRF mitigation)

## URL/Link Understanding (`src/link-understanding/`)

Extracts URLs from message text via regex, processes them through configurable CLI runners:

- Template substitution: `{LinkUrl}` placeholder in commands
- Per-entry timeout (default ~30s)
- Output capture with max buffer limits
- Falls back to returning raw URLs if processing fails

## Markdown Rendering (`src/markdown/`)

Converts markdown to per-channel format using an intermediate representation (IR):

**Rendering pipeline**: parse markdown → build IR with style markers (bold, italic, strikethrough, code, blockquote, spoiler) → render to target format.

**Per-channel output**:
| Channel | Format |
|---------|--------|
| Discord | Native markdown |
| Telegram | HTML entities |
| Signal | Native markdown |
| WhatsApp | Custom emoji/symbol rendering |
| iMessage | Plain text with formatting hints |
| Web | HTML |

Handles code fences (`` ``` `` and `~~~`), frontmatter, tables, code span preservation, blockquote spacing.

## Channel Attachment Handling

**Gateway layer** (`src/gateway/chat-attachments.ts`): normalizes attachments from any channel — base64 validation, MIME sniffing, image vs non-image separation, size validation.

**MS Teams** (extension-specific, `extensions/msteams/src/attachments/`): Graph API integration for file downloads, HTML rendering from attachments, `<img>` tag extraction, allowlisted domains (Graph API, SharePoint, OneDrive, Teams CDN).

**General channels**: media path resolution (file://, relative, absolute), URL-based loading, local file sandboxing via inbound path policy.

## Media Generation

Three unified generation APIs follow the same architecture: provider registry → capability check → generation request with fallback on failure. All are exposed as agent tools (`image_generate`, `video_generate`, `music_generate`) with optional background variants for async execution.

### Image Generation (`src/image-generation/`)

Providers registered via extensions (OpenAI DALL-E, xAI, Fal, ComfyUI workflows).

- **Generate mode**: prompt → image(s), optional size/aspect-ratio/resolution (1K/2K/4K)
- **Edit mode**: prompt + input images → edited image, up to `maxInputImages` per provider
- Capability check per provider: `supportsSize`, `supportsAspectRatio`, `supportsResolution`
- Ignored overrides tracked and reported (e.g., resolution unsupported by provider)

### Video Generation (`src/video-generation/`)

Providers registered via extensions (Runway, Alibaba Wan, Google, Haiper).

- prompt + optional source assets (images or video) → video
- Duration: provider-specific allowlist of supported seconds
- Resolution: 480P / 720P / 1080P (per provider)
- Capability flags: `supportsAudio`, `supportsWatermark`, `maxInputImages`, `maxInputVideos`

### Music Generation (`src/music-generation/`)

Providers registered via extensions (Google Lyria, MiniMax, Udio, ComfyUI).

- prompt + optional lyrics → audio (MP3 or WAV)
- Modes: instrumental vs lyrical, configurable duration
- Capability flags: `supportsLyrics`, `supportsInstrumental`, `supportsDuration`, `supportsFormat`

## Key Files

| File | Purpose |
|------|---------|
| [`src/media/constants.ts`](../openclaw-snapshots/20260405/src/media/constants.ts) | Size limits, kind mapping, MIME allowlists |
| [`src/media/mime.ts`](../openclaw-snapshots/20260405/src/media/mime.ts) | MIME detection, extension mapping |
| [`src/media/input-files.ts`](../openclaw-snapshots/20260405/src/media/input-files.ts) | File/image fetching with limits |
| [`src/media/image-ops.ts`](../openclaw-snapshots/20260405/src/media/image-ops.ts) | Image resize, HEIC conversion, EXIF |
| [`src/media/pdf-extract.ts`](../openclaw-snapshots/20260405/src/media/pdf-extract.ts) | PDF text/image extraction |
| [`src/media/store.ts`](../openclaw-snapshots/20260405/src/media/store.ts) | Media caching and cleanup |
| [`src/media/fetch.ts`](../openclaw-snapshots/20260405/src/media/fetch.ts) | Remote media fetching with guards |
| [`src/media/parse.ts`](../openclaw-snapshots/20260405/src/media/parse.ts) | MEDIA token parsing from output |
| [`src/media-understanding/runner.ts`](../openclaw-snapshots/20260405/src/media-understanding/runner.ts) | Main execution engine |
| [`src/media-understanding/apply.ts`](../openclaw-snapshots/20260405/src/media-understanding/apply.ts) | Pipeline integration |
| [`src/media-understanding/attachments.cache.ts`](../openclaw-snapshots/20260405/src/media-understanding/attachments.cache.ts) | Attachment loading/caching |
| [`src/tts/tts.ts`](../openclaw-snapshots/20260405/src/tts/tts.ts) | TTS implementation |
| [`src/tts/tts-core.ts`](../openclaw-snapshots/20260405/src/tts/tts-core.ts) | TTS provider logic |
| [`src/link-understanding/runner.ts`](../openclaw-snapshots/20260405/src/link-understanding/runner.ts) | URL extraction and processing |
| [`src/markdown/render.ts`](../openclaw-snapshots/20260405/src/markdown/render.ts) | Markdown IR rendering |
| [`src/gateway/chat-attachments.ts`](../openclaw-snapshots/20260405/src/gateway/chat-attachments.ts) | Attachment normalization |
