# lengyi-shotlist skill：自动帮你写分镜提示词

> 输入任意文本，一键变成 8–15 秒 Seedance 2.0 视频的分镜提示词。

[lengyi-shotlist skill] is a **cinematic shotlist prompt designer** for AI video generation. Feed it a novel excerpt, a plot sentence, or just a few keywords, and it returns a sequential shotlist (4/6/9/12/16 shots) with ready-to-copy prompts for I2V models like Seedance 2.0, Kling, Hailuo, Veo, Runway, and Sora.

**English version → [Scroll down](#english-version)**

---

## 这是什么？

`lengyi-shotlist` 是一套专注于 **分镜设计** 的视频提示词 Skill，你输入任意文本，比如一段小说片段、一句剧情或几个主题词。它会将输入文本自动拆解或扩写为逻辑严密的分镜脚本：

- 自动确定分镜数（4 / 6 / 9 / 12 / 16）与总时长（8–15s）
- 为每个镜头撰写可直接复制的视频提示词
- 为每段剧情生成「资产图 T2I 提示词」，锁定人物 / 物体 / 场景一致性
- 控制总输出 ≤ 3000 字，便于直接粘贴使用

## 核心能力

| 能力 | 说明 |
| --- | --- |
| **设计主体** | 每次必须先生成参考主体的 T2I 提示词，再写视频分镜。 |
| **自动分镜** | 根据剧情复杂度从 4/6/9/12/16 中自动选择分镜数。 |
| **主体一致性** | 建立锚点档案，各镜只写“简称 + 本镜变化点”。 |
| **视频化表达** | 每镜必含强动词、镜头运动、环境 / 光线动态三要素。 |
| **多模型适配** | 默认 Seedance / 可灵 / 海螺 / Vidu 中文提示词；Veo / Runway / Sora 可切英文。 |

## 工作流程

```
输入文本
  │
  ▼
解析与扩写 → 提取主体、场景、基调、叙事节奏
  │
  ▼
自动确定分镜数与总时长
  │
  ▼
建立主体档案（锚点描述 + 场景锚点）
  │
  ▼
生成参考主体文生图（T2I）提示词
  │
  ▼
逐镜撰写分镜视频提示词
  │
  ▼
字数自检（≤3000 字）+ 质检清单
  │
  ▼
输出完整分镜表
```

## 目录结构

```
lengyi-shotlist/
├── SKILL.md                  # Skill 主提示词（可直接作为系统提示词使用）
├── references/
│   └── templates.md          # 输出模板、完整范例与风格/运镜/光线词库
└── About Me/
    ├── 关于作者.txt
    └── 公众号二维码.png
```

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/lengyi-shotlist.git
cd lengyi-shotlist
```

### 2. 配置 Skill

将 skill 添加到你常用的 AI Agent：

- **Claude Code**: 放入项目 `.claude/skills/` 目录，或作为自定义 Skill 导入。
- **Codex**: 复制 GitHub 链接让 Codex 自行安装。
- **其他 Agent**: 把 GitHub 链接给你的 AI Agent，让他们自行安装。

### 3. 启动分镜生成

向 Agent 发送：

```text
把下面这段文字拆成视频分镜：
----
武松在景阳冈醉酒后，遇见猛虎，赤手相搏。
```

Agent 会严格按照 `SKILL.md` 的标准流程输出：分镜总览 → 参考主体提示词 → 逐镜分镜 → 字数标注。

## 输出示例

完整范例与词库见 [`references/templates.md`](./references/templates.md)。

```text
【分镜总览】
· 分镜数：6 镜　· 总时长：11s　· 风格：电影感武侠，胶片颗粒，暖黄夕照转冷夜
· 主体档案：
  - 武松：约30岁壮汉，浓眉方脸，黑须，土黄色粗布短打劲装，手持哨棒
  - 猛虎：成年华南虎，橙黄黑纹，双目泛绿光
· 场景锚点：景阳冈，黄昏转夜，山道乱石枯草

【参考主体文生图提示词】
- 武松 参考图：约30岁壮汉，浓眉方脸……干净浅灰纯色背景只展示主体，8K，精致细节，studio 柔光
- 猛虎 参考图：成年华南虎，橙黄黑纹……干净深灰纯色背景只展示主体，8K，毛发细节，studio 柔光

【逐镜分镜】
镜1 ｜ 0.0–2.2s
景阳冈山道黄昏……｜ 剧情：醉态登场，建立环境

镜2 ｜ 2.2–4.0s
……

【字数】共约 720 字（≤3000）
```

## 模型建议

使用本skill生成提示词，建议使用以下文本模型：

DeepSeek V4 Pro、Claude 4.6 sonnet、Opus 4.8、GPT-5.5，需要模型具有极强的推理能力、创意设计和文案写作能力，擅长coding的模型可能写不好脚本。

## 关于本项目

本 Skill 由 **冷逸** 原创开发，定位为“把任意文本变成可执行的 AI 视频分镜脚本”的 skill。

设计理念：

- **只做一件事**：不包办生图、生视频，不包办剪辑，只输出高质量提示词。
- **一致性优先**：用参考主体 + 锚点档案，解决多镜头主体漂移问题。
- **模型友好**：Seedance 2.0、可灵、Veo、万相、海螺、Vidu 等视频模型均支持。

## About Me

**冷逸**，国内 Top AI 公众号「沃垠AI」主理人，不会写代码的 Vibe Coding 开发者，爱死磕提示词、Skills 和 Agent。

- 全平台账户：**沃垠AI**
- 标签：产品、运营出身，AI 开发者，超级 OPC
- 内容矩阵：公众号、小红书、知乎、GitHub、B 站、X 等

扫码关注公众号，获取更多 AI 干货：

![公众号二维码](About%20Me/公众号二维码.png)

## License

本项目采用 MIT License 开源协议，欢迎自由使用、修改和分享。如需商用，请提前取得授权。

---

# English Version

## What is this?

`lengyi-shotlist` is a **shotlist-design** prompt skill for AI video. Feed it any text— a novel excerpt, a one-sentence plot, or just a few keywords—and it automatically breaks down or expands the input into a tightly structured shotlist script:

- Auto-selects shot count (4 / 6 / 9 / 12 / 16) and total duration (8–15s)
- Writes ready-to-copy prompts for each shot
- Generates a **reference-subject T2I prompt** first to lock character / object / scene consistency
- Keeps total output under 3,000 characters for easy copy-paste

## Core Features

| Feature | Description |
| --- | --- |
| **Reference-subject design** | Always generate a reference-subject image prompt before writing video shots. |
| **Auto shot count** | Picks the right shot count from 4/6/9/12/16 based on narrative complexity. |
| **Subject consistency** | Builds an anchor profile; each shot only mentions the short name + what changes in this shot. |
| **Motion-first prompts** | Every shot includes a strong verb, camera move, and environmental / lighting dynamic. |
| **Multi-model ready** | Chinese prompts for Seedance / Kling / Hailuo / Vidu by default; switch to English for Veo / Runway / Sora. |

## Workflow

```
Input text
  │
  ▼
Parse & expand → characters, setting, tone, narrative rhythm
  │
  ▼
Auto-determine shot count & duration
  │
  ▼
Build subject anchor profiles (subject + scene anchors)
  │
  ▼
Generate reference-subject T2I prompts
  │
  ▼
Write per-shot video prompts
  │
  ▼
Length & quality check (≤3000 chars)
  │
  ▼
Deliver full shotlist
```

## Directory Structure

```
lengyi-shotlist/
├── SKILL.md                  # Main skill prompt (use directly as system prompt)
├── references/
│   └── templates.md          # Output template, full example, and prompt vocabulary
└── About Me/
    ├── 关于作者.txt
    └── 公众号二维码.png
```

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/your-username/lengyi-shotlist.git
cd lengyi-shotlist
```

### 2. Configure the Skill

Import the skill into your favorite AI agent:

- **Claude Code**: place it under `.claude/skills/` or import it as a custom Skill.
- **Codex**: copy the GitHub link and let Codex install it.
- **Other agents**: just give the GitHub link to your AI and let it install.

### 3. Generate a shotlist

Send a request like:

```text
Turn the following text into a video shotlist:
----
After drinking on Jingyang Ridge, Wu Song meets a tiger and fights it bare-handed.
```

The agent will strictly follow the 7-step workflow in `SKILL.md` and return: overview → reference prompts → per-shot prompts → word count.

## Output Example

Full examples and prompt vocabularies are in [`references/templates.md`](./references/templates.md).

```text
[Shotlist Overview]
· Shots: 6 · Total duration: 11s · Style: cinematic wuxia, film grain, warm dusk turning cool night
· Subject anchors:
  - Wu Song: ~30-year-old muscular man, thick brows, square face, black beard, tan cloth outfit, staff
  - Tiger: adult South China tiger, orange with black stripes, green eyes
· Setting anchor: Jingyang Ridge, dusk to night, rocky mountain path

[Reference Subject T2I Prompts]
- Wu Song reference: ~30-year-old muscular man... clean solid gray background, 8K, studio soft light
- Tiger reference: adult South China tiger... clean solid dark gray background, 8K, fur detail, studio soft light

[Shot-by-Shot]
Shot 1 | 0.0–2.2s
Dusk on the mountain path... | Plot: drunk entrance, establish setting

Shot 2 | 2.2–4.0s
...

[Word count] ~720 chars (≤3000)
```

## About This Project

This Skill was created by **Lengyi (冷逸)** and is positioned as a skill that turns any text into executable AI video shotlist scripts.

Design principles:

- **Do one thing well**: it doesn’t generate images or edit video—only high-quality shot prompts.
- **Consistency first**: reference images + anchor profiles solve subject drift across shots.
- **Model-friendly**: supports Seedance 2.0, Kling, Veo, Wanxiang, Hailuo, Vidu, and more.

## About Me

**Lengyi (冷逸)** is the creator of the Chinese Top AI newsletter **「沃垠AI」**, a non-coder Vibe Coding developer who spends most of his time crafting prompts, Skills, and Agents.

- Unified handle across platforms: **沃垠AI**
- Tags: product & operations background, AI developer, super OPC
- Content matrix: WeChat, Xiaohongshu, Zhihu, GitHub, Bilibili, X

Scan the QR code to follow the WeChat account for more AI content:

![WeChat QR](About%20Me/公众号二维码.png)

## License

This project is released under the MIT License. Free to use, modify, and share. Commercial use requires prior authorization.
