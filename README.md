# Cinematic Story Video Skill · 电影级中长篇故事视频制作框架（纯方法论 Skill）

> **定位**：一套 **100% 通用、零私有绑定、专注叙事成片制作** 的 AI 故事视频制作总控 Skill（适用于 `2–8 分钟` 16:9 电影感叙事/纪实/人物/历史/悬疑/商业故事视频，亦可扩展至竖屏）。
>
> 当你**已经有了自己的故事大纲或手头素材**，只需把本文件夹丢给任意 AI 编程/创作助手（Antigravity / Claude Code / Cursor / Codex），即可按 **7 大渐进模块 + 4 道强制人工拍板门禁**，从文字稿一步步做出**“前冷后暖、8 模态防单调、分情绪配音、电影级声景、绝不中后段烂尾变 PPT”**的高完成度故事片。

---

## ⚡ 30 秒上手：把下面这段话直接发给你的 AI

### 方式 1：直接把 GitHub 链接丢给 AI（零配置最省事）

```text
请先读取 https://github.com/bianhai-111/cinematic-story-video-skill 根目录的 SKILL.md（不要一次性读完所有子模块，按阶段渐进读取）。
我手里有一个故事题材，想做成一条电影感中长篇故事视频：
- 故事主题与核心内容：【填入你的故事梗概 / 已有文稿 / 已有素材目录】
- 目标画幅与时长：【默认 16:9 横屏，3–5 分钟】
- 期望气质：【如：冷静克制悬疑 / 温暖治愈人物 / 史诗宏大历史 / 轻快节奏叙事】

请先带我进入模块 01（故事结构与纯口语剧本），并在每个阶段门禁处停下来让我确认后再推进下一步。
```

### 方式 2：本地克隆安装为全局 Skill

```bash
git clone https://github.com/bianhai-111/cinematic-story-video-skill.git
# 按你使用的 AI 工具，把目录放入对应的 skills 目录即可自动识别 SKILL.md
```

---

## 📦 7 大模块全景总览（`01–06` 核心成片链路 + `07` 可选海报封面）

| 编号 | 模块名称 | 解决什么核心痛点？ | 阶段交付物与人工门禁 | 详细子手册 |
| :-: | :--- | :--- | :--- | :--- |
| **`01`** | **故事结构与纯口语剧本** | 治“平铺直叙像念论文、铺垫太长划走、TTS 念错断句” | 四幕弧线方案 → 锁版纯口语脚本（含情绪档位与停顿标记）**【门禁 1】** | [`modules/01-story-arc-and-spoken-script.md`](modules/01-story-arc-and-spoken-script.md) |
| **`02`** | **视觉基调板与开场定妆** | 治“全片色调割裂、满屏杂字像 PPT、前 3 秒留不住人” | 3–4 套色卡 HTML 对照板 + 极简排版规范 + 0–5s 开场概念图海选 **【门禁 2】** | [`modules/02-visual-palette-and-opening-lookdev.md`](modules/02-visual-palette-and-opening-lookdev.md) |
| **`03`** | **多模态防单调分镜 & HTML 审片板** | 治“5 分钟全程平铺贴图让人看睡着、盲做动画返工贵” | 8 大视觉模态交替分镜 + 底图/预览分离 + 全片交互式 `COMPLETE_STORYBOARD.html` **【门禁 3】** | [`modules/03-multimodal-storyboard-gate.md`](modules/03-multimodal-storyboard-gate.md) |
| **`04`** | **分情绪配音与电影级声景导演** | 治“AI 配音平淡像机器人、一首 BGM 循环 5 分钟、乱堆刺耳音效” | 4 档情绪变速配音 + 词帧对齐 + 专有名词耳检 + 6–8 浪切曲 + 电影切场公式 + 绝对静默 + 5 轨混音锁 `-11.5 LUFS` | [`modules/04-emotion-voice-and-sound-director.md`](modules/04-emotion-voice-and-sound-director.md) |
| **`05`** | **30–40 秒黄金样片校准** | 治“直接渲全片才发现字幕太小、视频冻帧、节奏拖沓” | 仅做第一幕 30–40s 实机样片 + 3×3 联系表 + 工艺冻结标尺（正片 100% 复用）**【门禁 4】** | [`modules/05-golden-pilot-calibration.md`](modules/05-golden-pilot-calibration.md) |
| **`06`** | **全片总装、静帧预检与防偷懒终检** | 治“前 30 秒很炸、后 4 分钟偷懒变静图、小错被迫重渲全片” | 渲染前 12–16 帧 4×4 高危静帧预检 → 1080p 全片渲染 → 4×6 联系表终检 + 响度复测 + 局部无损补帧 | [`modules/06-full-assembly-preflight-and-qa.md`](modules/06-full-assembly-preflight-and-qa.md) |
| **`07`** | **故事大片多比例海报封面** *(可选)* | 治“随手截帧没人点、竖图硬裁成横图、文字被平台点赞区遮挡” | 3–5 版海报网格海选 → 无字底图派生 `3:4 / 4:3 / 16:9` 三套终版封面 | [`modules/07-story-poster-cover-kit.md`](modules/07-story-poster-cover-kit.md) |

---

## 🛠️ 适用工具栈（高度解耦，按需替换）

本框架专注**导演思维、工程纪律与防翻车门禁**，不强制绑定单一封闭软件：
- **时间轴代码装配**：推荐 Remotion（React/TSX）或任意支持时间轴脚本/FFmpeg 编排的渲染工具；
- **视觉生成**：任意支持图生图 / 图生视频的 AI 模型（用于 Clean Base 场景底图与微动态空镜）；
- **配音与对齐**：任意支持语速/情绪控制的本地或云端 TTS + Whisper 词级时间戳对齐；
- **音频与质检**：Python + `ffmpeg` / `ffprobe` + Pillow（用于 5 轨前置混音、EBU R128 响度校准、拼图联系表与局部无损补帧）。

---

## 🔒 开源与通用声明
- **MIT License** 自由使用、修改与分发。
- 纯方法论与通用工程骨架：不包含任何特定题材内容、个人声纹、私有路径、账号规则或付费密钥。
