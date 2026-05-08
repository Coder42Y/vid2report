# vid2report &middot; [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

> Turn any Bilibili or YouTube video into a structured research report — fully automated, headless, no browser.
> 一键将 B站/YouTube 视频变成结构化研究报告 — 全自动、无前端、无需浏览器。

```
Video URL → Extract transcript → Transcribe if needed → AI deep analysis → Markdown report → Obsidian
视频链接 → 提取文案 → 语音转录(如需) → AI 深度分析 → Markdown 报告 → 存档 Obsidian
```

---

## Quick Start / 快速开始

```bash
# Clone & one-command setup — just provide your API key
# 克隆 & 一键配置 — 只需提供你的 API key
git clone https://github.com/<user>/vid2report.git
cd vid2report/server
./setup.sh your-api-key-here
npm start
```

That's it. Server running at `http://localhost:3550`.
就这些。服务已在 `http://localhost:3550` 运行。

**Supported API providers / 支持的 API 服务商：** MiniMax, OpenAI, DeepSeek, Moonshot, SiliconFlow, and any OpenAI-compatible endpoint.

**Dependencies handled automatically / 依赖自动安装：** `yt-dlp`, `faster-whisper`, `npm packages`.

> If `setup.sh` misses a system dep, install manually / 如果自动安装失败，手动装：
> ```bash
> brew install yt-dlp
> pip3 install faster-whisper
> ```

---

## Usage / 使用方式

| Channel / 渠道 | Command / 命令 |
|---------|---------|
| Claude Code | `/av https://www.bilibili.com/video/BVxxx` |
| CLI | `./bin/analyze-video.sh BVxxx` |
| HTTP | `curl -X POST :3550/api/save-transcript -d '{...}'` |

---

## How it works / 工作原理

```
 POST /api/save-transcript
         │
    ┌────▼─────────────────────────────────────────┐
    │  Phase 1  Extract / 提取文案                  │
    │    Bilibili API / YouTube yt-dlp              │
    │    ├─ ≥ 500 chars → use directly / 直接用    │
    │    └─ < 500 chars → Phase 2 / 走转录         │
    │                                              │
    │  Phase 2  Transcribe / 语音转录               │
    │    Download audio → faster-whisper (local)    │
    │    → ~5 min for 10-min video on CPU           │
    │                                              │
    │  Phase 3  AI Analysis / AI 分析               │
    │    OpenAI-compatible provider / 兼容接口      │
    │    → Structured Chinese research report       │
    │                                              │
    │  Phase 4  Save / 存档                         │
    │    YAML frontmatter + Markdown                │
    │    → Obsidian Clippings                       │
    └──────────────────────────────────────────────┘
```

---

## Output / 输出示例

```markdown
---
title: "食堂自救指南：水果拯救宿舍"
source: "https://www.bilibili.com/video/BV..."
date: "2026-05-07"
tags: [视频分析, AI报告]
---

# 食堂自救指南：水果拯救宿舍

## 概述
本视频以大学生宿舍生活为背景，系统论证了水果作为...

## 核心主题
### 🍎 为什么从流行病学角度必须吃水果
开篇点明核心观点...

### 💪 吃水果的直接健康好处
...

## 关键洞察
1. 水果摄入不足的危害被严重低估
2. 多酚类是水果最核心的健康价值
...

## 行动建议
...

## 金句摘录
> "水果作为可以直接购买，无需烹饪的营养压缩包..."
```

---

## Environment / 环境变量

```env
OPENAI_COMPATIBLE_API_KEY=sk-xxx        # Required / 必填
OPENAI_COMPATIBLE_BASE_URL=https://api.minimaxi.com/v1
OPENAI_COMPATIBLE_MODEL=MiniMax-M2.7-highspeed
PORT=3550                                # Optional / 可选
```

---

## Performance / 性能

| Phase / 阶段 | Time / 耗时 |
|-------|------|
| Extract 提取 | < 5s |
| Transcribe 转录 | 5–10 min |
| AI analysis 分析 | 1–3 min |
| **Total 总计** | **8–15 min** |

---

## Docs / 文档

| Doc | Content |
|-----|---------|
| [SPEC.md](./SPEC.md) | Full specification — architecture, data flow, API, prompt engineering |
| [server/](./server/) | Source — 501 lines of JS, 3 dependencies |

---

## License

GPL-3.0
