# novel-anti-collapse

网文防写崩 Skill：给 AI Agent（Muse / Claude Code / Codex / Cursor）用的网文连载写作规范。

## 它解决什么

AI 写网文写到第 10 章就节奏崩、人设塌、爽点全无、伏笔忘光。这个 Skill 把六套经典叙事结构分层使用，再叠加网文连载特有规则，并强制用文件维护人物/伏笔/战力状态。

## 结构分层

- **全书/卷**：Save the Cat 15 节拍表 / 英雄之旅 12 阶段
- **单章**：Dan Harmon 8 步故事圈 / 三幕剧
- **张力自检**：弗莱塔格金字塔
- **人物层**：Pixar 22 条叙事法则（取关键 6 条硬编码）

## 网文规则（电影结构里没有的部分）

爽点密度、章末钩子、开篇钩子、打脸循环、战力一致性、金手指边界、配角不工具人、信息差管理。

## 工作流

每本书五件套文件（`templates/` 有模板）：`NOVEL_RULES.md`、`CHARACTERS.md`、`FORESHADOW.md`、`POWER.md`、`OUTLINE.md`。
每章：写前列节拍表 → 动笔 → 写后四检（节奏/人设/设定/伏笔）→ 强制更新人物卡、伏笔表、战力表。

## 用法

把本目录放进你的 Agent skills 目录，或直接让 Agent 读取 `SKILL.md` 后按「建新书流程」执行。

## 参考来源（公开免费）

- Save the Cat：https://savethecat.com/beat-sheets
- Dan Harmon 故事圈：https://reedsy.com/blog/guide/story-structure/dan-harmon-story-circle/
- Pixar 22 条：https://blog.pencils.com/rules-for-storytelling/
- 英雄之旅：https://reedsy.com/blog/guide/story-structure/heros-journey/
- 三幕剧：https://reedsy.com/blog/guide/story-structure/three-act-structure/
- 弗莱塔格金字塔：https://reedsy.com/blog/guide/story-structure/freytags-pyramid/
