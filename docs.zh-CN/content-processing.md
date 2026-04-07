# 内容处理

处理所有频道的媒体接收、转换、投递和生成。关键目录：

- `src/media/` — 文件类型检测、图像操作、PDF 提取、媒体存储/缓存
- `src/media-understanding/` — 视觉/音频分析管线，支持多提供者
- `src/image-generation/` — 统一图像生成 API（生成和编辑模式）
- `src/video-generation/` — 统一视频生成 API
- `src/music-generation/` — 统一音乐/音频生成 API
- `src/markdown/` — HTML/Markdown 转换，按频道渲染
- `src/link-understanding/` — URL 提取和网页内容处理
- `src/tts/` — 文字转语音合成

## 内容类型与大小限制

| 类别 | MIME 类型 | 最大大小 |
|------|-----------|----------|
| **图片** | jpeg, png, gif, webp, heic, heif | 6 MB |
| **音频** | mpeg, wav, ogg, flac, aac, opus, m4a, mp4 | 16 MB |
| **视频** | mp4, quicktime, avi, webm, mkv | 16 MB |
| **文档** | pdf, txt, md, html, csv, json, docx, xlsx, pptx, zip 等 | 100 MB |

额外输入限制（可配置）：输入文件 5 MB，输入图片 10 MB，文本 200K 字符，PDF 4 页 / 400 万像素。

## 图像处理 (`src/media/image-ops.ts`)

管线流程：接收 → 验证 MIME → HEIC 标准化 → EXIF 方向校正 → 缩放/压缩 → 投递。

**HEIC/HEIF 转换**：通过 Sharp 库自动转换为 JPEG（回退到 macOS `sips` 工具）。后端可通过 `OPENCLAW_IMAGE_BACKEND` 选择。

**EXIF 方向**：读取 JPEG EXIF 元数据（8 种可能的旋转/翻转值），以正确处理移动端上传。

**自适应缩放与压缩**：基于网格的方法 — 尝试边长 [2048, 1800, 1600, 1400, 1200, 1000, 800] 配合质量步进 [85, 75, 65, 55, 45, 35%]，以适应大小预算。

## PDF 处理 (`src/media/pdf-extract.ts`)

两种提取模式：

1. **文本提取**（首选）— 通过 `pdfjs-dist`，从每页提取文本（最多 4 页），用 `\n\n` 连接。如果提取的文本少于 200 个字符，则回退到图像模式。

2. **图像提取**（回退）— 通过 `@napi-rs/canvas` 将页面渲染为 PNG，总像素缩放到最大 400 万，每页输出 base64 PNG。如果 Canvas 不可用则优雅降级。

## 音频：语音转文字（STT）与文字转语音（TTS）

### 语音转文字

**提供者**：Deepgram（首选）、OpenAI Whisper、Groq（Whisper 兼容）、Google Cloud Speech-to-Text。通过配置自动选择最佳提供者。

**管线**：接收音频 → 验证大小（跳过小于约 512 字节的文件，视为静音/噪声）→ 通过 ffprobe 检测编解码器/采样率 → 转写 → 可选地将转写结果回显给用户以供验证。

### 文字转语音

**提供者**：
| 提供者 | 模型 | 语音 |
|----------|-------|--------|
| OpenAI | gpt-4o-mini-tts | alloy, echo, fable, onyx, nova, shimmer |
| ElevenLabs | eleven_multilingual_v2 | 可配置的语音 ID |
| Edge | Microsoft Edge TTS | 免费，支持多语言 |

**按频道的输出格式**：
- 默认：MP3 @ 44.1kHz / 128kbps
- Telegram：Opus @ 48kHz / 64kbps（语音消息优化）
- 电话：PCM @ 24kHz (OpenAI) 或 22.05kHz (ElevenLabs)

**功能特性**：最大 1500 字符输入（可配置），自动模式（off/always/inbound/tagged），合成前文本摘要（可配置模型），Markdown 剥离，TTS 指令解析。

## 视频处理

使用 ffmpeg/ffprobe 进行编解码器检测、元数据提取和音频轨道提取。视觉模型提供者通过 `describeVideo()` 描述视频内容。支持 base64 大小估算以进行预算感知编码。

## 媒体理解管线 (`src/media-understanding/`)

在传递给 Agent 之前编排多模态内容分析。

**提供者注册表** — 每个提供者实现一个能力接口：

| 提供者 | 视觉（图片） | 音频（STT） | 视频 |
|----------|:---:|:---:|:---:|
| Anthropic (Claude) | 是 | — | — |
| Google (Gemini) | 是 | 是 | — |
| OpenAI (GPT-4V / Whisper) | 是 | 是 | — |
| Groq (Whisper) | — | 是 | — |
| Deepgram | — | 是 | — |
| Minimax, Mistral, Moonshot, Zai | 是 | — | — |

**执行管线** (`runner.ts` → `apply.ts`)：

1. 从消息上下文标准化附件
2. 解析本地文件路径（遵循入站路径策略）
3. 加载远程媒体（带附件缓存、延迟加载、临时文件清理）
4. 按顺序执行能力：图像 → 音频 → 视频
5. 使用分节标题格式化输出
6. 将描述注入消息正文供 Agent 处理

**决策追踪**：记录每个能力的结果（成功/跳过/禁用）、每个附件的尝试历史、提供者/模型选择理由。

## 媒体存储与缓存 (`src/media/store.ts`)

本地缓存位于 `~/.openclaw/media/`：

- **TTL**：2 分钟（默认）
- **最大文件大小**：5 MB
- **文件名格式**：`{original}---{uuid}.{ext}`（已清理，最长 60 字符）
- **权限**：文件 0o644（Docker 可读），目录 0o700
- **清理**：`cleanOldMedia(ttlMs)` 递归修剪空目录
- **获取**：通过 Node.js pipeline 进行 HTTP/HTTPS 流式传输，支持固定主机名（SSRF 缓解）

## URL/链接理解 (`src/link-understanding/`)

通过正则表达式从消息文本中提取 URL，通过可配置的 CLI 运行器处理：

- 模板替换：命令中的 `{LinkUrl}` 占位符
- 每条目超时（默认约 30 秒）
- 输出捕获，带最大缓冲区限制
- 处理失败时回退返回原始 URL

## Markdown 渲染 (`src/markdown/`)

使用中间表示（IR）将 Markdown 转换为各频道格式：

**渲染管线**：解析 Markdown → 使用样式标记（粗体、斜体、删除线、代码、引用、剧透）构建 IR → 渲染到目标格式。

**按频道输出**：
| 频道 | 格式 |
|---------|--------|
| Discord | 原生 Markdown |
| Telegram | HTML 实体 |
| Signal | 原生 Markdown |
| WhatsApp | 自定义 emoji/符号渲染 |
| iMessage | 带格式提示的纯文本 |
| Web | HTML |

处理代码围栏（`` ``` `` 和 `~~~`）、frontmatter、表格、代码段保留、引用间距。

## 频道附件处理

**网关层** (`src/gateway/chat-attachments.ts`)：标准化来自任何频道的附件 — base64 验证、MIME 嗅探、图片与非图片分离、大小验证。

**MS Teams**（扩展专有，`extensions/msteams/src/attachments/`）：Graph API 集成用于文件下载、附件 HTML 渲染、`<img>` 标签提取、允许列表域名（Graph API、SharePoint、OneDrive、Teams CDN）。

**通用频道**：媒体路径解析（file://、相对路径、绝对路径）、基于 URL 的加载、通过入站路径策略的本地文件沙箱。

## 媒体生成

三个统一生成 API 采用相同架构：Provider 注册表 → 能力检查 → 生成请求（失败时回退）。全部作为 Agent 工具（`image_generate`、`video_generate`、`music_generate`）暴露，并提供用于异步执行的后台变体。

### 图像生成（`src/image-generation/`）

Provider 通过扩展注册（OpenAI DALL-E、xAI、Fal、ComfyUI 工作流）。

- **生成模式**：提示词 → 图像，可选尺寸/宽高比/分辨率（1K/2K/4K）
- **编辑模式**：提示词 + 输入图像 → 编辑后的图像，每个 Provider 最多支持 `maxInputImages` 张
- 按 Provider 检查能力：`supportsSize`、`supportsAspectRatio`、`supportsResolution`
- 跟踪并报告被忽略的覆盖项（如 Provider 不支持特定分辨率）

### 视频生成（`src/video-generation/`）

Provider 通过扩展注册（Runway、Alibaba Wan、Google、Haiper）。

- 提示词 + 可选源素材（图像或视频）→ 视频
- 时长：Provider 特定的支持秒数允许列表
- 分辨率：480P / 720P / 1080P（按 Provider）
- 能力标志：`supportsAudio`、`supportsWatermark`、`maxInputImages`、`maxInputVideos`

### 音乐生成（`src/music-generation/`）

Provider 通过扩展注册（Google Lyria、MiniMax、Udio、ComfyUI）。

- 提示词 + 可选歌词 → 音频（MP3 或 WAV）
- 模式：纯器乐 vs 有歌词，可配置时长
- 能力标志：`supportsLyrics`、`supportsInstrumental`、`supportsDuration`、`supportsFormat`

## 关键文件

| 文件 | 用途 |
|------|---------|
| [`src/media/constants.ts`](../openclaw-snapshots/20260405/src/media/constants.ts) | 大小限制、类别映射、MIME 允许列表 |
| [`src/media/mime.ts`](../openclaw-snapshots/20260405/src/media/mime.ts) | MIME 检测、扩展名映射 |
| [`src/media/input-files.ts`](../openclaw-snapshots/20260405/src/media/input-files.ts) | 带限制的文件/图片获取 |
| [`src/media/image-ops.ts`](../openclaw-snapshots/20260405/src/media/image-ops.ts) | 图像缩放、HEIC 转换、EXIF |
| [`src/media/pdf-extract.ts`](../openclaw-snapshots/20260405/src/media/pdf-extract.ts) | PDF 文本/图像提取 |
| [`src/media/store.ts`](../openclaw-snapshots/20260405/src/media/store.ts) | 媒体缓存和清理 |
| [`src/media/fetch.ts`](../openclaw-snapshots/20260405/src/media/fetch.ts) | 带安全防护的远程媒体获取 |
| [`src/media/parse.ts`](../openclaw-snapshots/20260405/src/media/parse.ts) | 从输出中解析 MEDIA 令牌 |
| [`src/media-understanding/runner.ts`](../openclaw-snapshots/20260405/src/media-understanding/runner.ts) | 主执行引擎 |
| [`src/media-understanding/apply.ts`](../openclaw-snapshots/20260405/src/media-understanding/apply.ts) | 管线集成 |
| [`src/media-understanding/attachments.cache.ts`](../openclaw-snapshots/20260405/src/media-understanding/attachments.cache.ts) | 附件加载/缓存 |
| [`src/tts/tts.ts`](../openclaw-snapshots/20260405/src/tts/tts.ts) | TTS 实现 |
| [`src/tts/tts-core.ts`](../openclaw-snapshots/20260405/src/tts/tts-core.ts) | TTS 提供者逻辑 |
| [`src/link-understanding/runner.ts`](../openclaw-snapshots/20260405/src/link-understanding/runner.ts) | URL 提取和处理 |
| [`src/markdown/render.ts`](../openclaw-snapshots/20260405/src/markdown/render.ts) | Markdown IR 渲染 |
| [`src/gateway/chat-attachments.ts`](../openclaw-snapshots/20260405/src/gateway/chat-attachments.ts) | 附件标准化 |
