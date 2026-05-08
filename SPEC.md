# vid2report — Specification

## 1. Problem

Videos on Bilibili and YouTube often lack subtitles, or have incomplete captions. Even when subtitles exist, raw text is not useful — users want structured, digestible analysis. Manually watching, note-taking, and summarizing videos is time-consuming and not scalable.

## 2. Solution

vid2report is a **headless video analysis pipeline** that:

1. Accepts a video URL (Bilibili or YouTube)
2. Extracts the full transcript (subtitles or audio transcription)
3. Runs deep AI analysis on the content
4. Produces a structured Markdown research report
5. Saves it to a local Obsidian vault for long-term reference

No browser. No frontend. No manual steps. Invoke via CLI, Claude Code slash command, or HTTP API.

## 3. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Callers                                  │
│   /av (Claude Code)    │    CLI script    │    HTTP API      │
└──────────┬──────────────────────────────────────────────────┘
           │ POST { videoId, service }
           ▼
┌─────────────────────────────────────────────────────────────┐
│              Express Server  (:3550)                         │
│                                                             │
│  Phase 1 ─ Extract transcript                               │
│  ┌──────────────────────────────────────────┐              │
│  │ Bilibili: GET /x/web-interface/view     │              │
│  │ YouTube:  yt-dlp subtitle extraction    │              │
│  │                                          │              │
│  │ Decision:                                │              │
│  │  Text ≥ 500 chars → use directly        │              │
│  │  Text < 500 chars → Phase 2              │              │
│  │  No text at all   → Phase 2              │              │
│  └──────────────────────────────────────────┘              │
│                                                             │
│  Phase 2 ─ Transcribe audio                                 │
│  ┌──────────────────────────────────────────┐              │
│  │ Bilibili: DASH API → audio URL → fetch  │              │
│  │ YouTube:  yt-dlp → audio MP3            │              │
│  │                                          │              │
│  │ faster-whisper (small, CPU, int8)       │              │
│  │ Output: "[seconds] Chinese text"         │              │
│  └──────────────────────────────────────────┘              │
│                                                             │
│  Phase 3 ─ AI deep analysis                                 │
│  ┌──────────────────────────────────────────┐              │
│  │ Truncate transcript to 4000 chars        │              │
│  │ → MiniMax API (OpenAI-compatible)        │              │
│  │ → generateText() with structured prompt  │              │
│  │ → Strip <think> reasoning blocks         │              │
│  └──────────────────────────────────────────┘              │
│                                                             │
│  Phase 4 ─ Build report + save                              │
│  ┌──────────────────────────────────────────┐              │
│  │ YAML frontmatter + Markdown              │              │
│  │ → ~/Obsidian/Clippings/<title>-<date>.md │              │
│  └──────────────────────────────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

## 4. Data Flow

### Input → Parsing

```
https://www.bilibili.com/video/BV16HoyBKEa8
  → { videoId: "BV16HoyBKEa8", service: "bilibili" }

https://youtube.com/watch?v=xxxxxxxxx
  → { videoId: "xxxxxxxxx", service: "youtube" }
```

### Transcript Decision Tree

```
fetchSubtitle(videoId)
  ├─ hasSubtitles && text.length ≥ 500 → use subtitles ✅
  ├─ hasSubtitles && text.length < 500 → try transcribe
  │   ├─ success → use transcription ✅
  │   └─ fail  → fallback to subtitles ⚠️
  ├─ hasDescription && text.length ≥ 500 → use description ⚠️
  ├─ hasDescription && text.length < 500 → try transcribe
  └─ no subtitles → transcribe (required)
      └─ fail → 501 error ❌
```

### Bilibili Audio Extraction

```
1. GET /x/web-interface/view?bvid=xxx
   → { data: { cid: 123456 } }

2. GET /x/player/wbi/playurl?bvid=xxx&cid=123456&fnval=16&fourk=1
   → { data: { dash: { audio: [
       { bandwidth: 128000, baseUrl: "https://..." }
   ] } } }

3. Pick highest bandwidth audio
4. fetch audioUrl → Buffer → write to /tmp/audio.mp3
5. python3 whisper_script.py /tmp/audio.mp3 → text
```

### AI Analysis Prompt Structure

```
System: 你是一位专业的内容分析师...

Input:
  - videoTitle
  - sourceUrl
  - transcript (≤4000 chars)
  - shortTranscript flag (triggers conservative mode)

Output template:
  ## 概述     (2-3 sentence summary)
  ## 核心主题  (sections with ### emoji + title)
  ## 关键洞察  (3-5 counterintuitive insights)
  ## 行动建议  (actionable advice)
  ## 金句摘录  (3 verbatim quotes)

Constraints:
  - Chinese output only
  - No <think> tags
  - No fabrication on short transcripts
  - Quotes must be from source
```

### Report Output Format

```markdown
---
title: "视频标题"
source: "https://..."
service: "bilibili"
videoId: "BV..."
date: "2026-05-07"
tags: [视频分析, AI报告]
---

# 视频标题
> metadata...

## 概述
## 核心主题
### 🎯 主题一
...
## 关键洞察
## 行动建议
## 金句摘录
---

## 原始文案
[0.0s] Full transcript with timestamps...
```

## 5. API

### POST /api/save-transcript

**Request**
```json
{
  "videoConfig": {
    "videoId": "BV16HoyBKEa8",
    "service": "bilibili"
  }
}
```

**Response**
```json
{
  "success": true,
  "filepath": "/path/to/report.md",
  "filename": "report-2026-05-07.md",
  "title": "视频标题",
  "analysisLength": 3427,
  "transcriptLength": 9433,
  "hasTranscribed": true
}
```

### GET /ping

Health check. Returns `{ "ok": true }`.

## 6. Dependencies

| Component | Role | Install |
|-----------|------|---------|
| `express` | HTTP server | `npm install` |
| `@ai-sdk/openai-compatible` + `ai` | MiniMax API calls | `npm install` |
| `dotenv` | Config loading | `npm install` |
| `faster-whisper` | Local speech-to-text | `pip3 install faster-whisper` |
| `yt-dlp` | YouTube audio extraction | `brew install yt-dlp` |

## 7. Environment Variables

```env
# Required
OPENAI_COMPATIBLE_API_KEY=sk-xxx       # MiniMax API key
OPENAI_COMPATIBLE_BASE_URL=https://api.minimaxi.com/v1
OPENAI_COMPATIBLE_MODEL=MiniMax-M2.7-highspeed

# Optional
OPENAI_PROVIDER_NAME=minimax
PORT=3550
```

## 8. Known Limitations

1. **Truncation**: Transcripts >4000 chars are truncated before AI analysis — only first ~1/3 of long videos is analyzed deeply
2. **Whisper accuracy**: `small` model on CPU int8 produces recognition errors on technical terms and fast speech
3. **Speed**: 10-min video takes ~7-8 minutes for transcription + analysis
4. **No caching**: Each invocation downloads and transcribes from scratch
5. **No caching**: Each invocation downloads and transcribes from scratch
