# workbuddy-handbook

<a id="top"></a>

![封面：WorkBuddy 操作手册助手 — WorkBuddy Handbook Assistant](assets/cover.png)

> **中文** · WorkBuddy 操作手册知识库：安装登录、任务、提示词、产物与模型管理逐章可查，纯文本离线，零依赖
>
> **English** · WorkBuddy handbook knowledge base: install and login, tasks, prompts, artifacts and model management, chapter by chapter — offline plain text, zero dependencies

**Start here / 从这里开始** · [⚡ Quickstart / 30 秒上手](#quickstart) · [English](#english) · [Download ZIP / 下载](https://github.com/xiaciyiding24/workbuddy-handbook/releases/latest/download/workbuddy-handbook.zip) · [All 29 Skills / 全部合集](https://github.com/xiaciyiding24/xiaciyiding24)

**中文** · [English](#english)

---

<!-- quickstart:start -->
## ⚡ 30 秒上手 · 30-second quickstart

**1. 让 Agent 自己装（推荐）**：把本仓库链接发给支持 `SKILL.md` 的 Agent（Claude Code / Codex / WorkBuddy 等），直接说：

> 帮我安装这个 Skill：https://github.com/xiaciyiding24/workbuddy-handbook。阅读 SKILL.md 后，用 workbuddy-handbook 告诉我怎么设置定时任务，并给出原文页码。

**Let your Agent install it (English)**: send this repo URL to a `SKILL.md`-compatible Agent and say:

> Install this skill: https://github.com/xiaciyiding24/workbuddy-handbook. Read SKILL.md and help me with my first task.

**2. 下载 ZIP / Download ZIP**

[![Download ZIP](https://img.shields.io/badge/Download_ZIP-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/workbuddy-handbook/releases/latest/download/workbuddy-handbook.zip) [![All 29 Skills](https://img.shields.io/badge/All_29_Skills-0969da?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/xiaciyiding24)

⭐ [喜欢就点个 Star / Star this repo](https://github.com/xiaciyiding24/workbuddy-handbook/stargazers) — 你的 Star 会帮助更多人发现这个 Skill。/ Your star helps more people discover it.

解压后，把仓库根目录（`SKILL.md` 所在处）放进 Agent 的 Skills 目录；也可以从命令行安装：

```bash
# 一条命令安装（推荐，自动识别 SKILL.md）/ one-command install via skills CLI
npx skills@latest add xiaciyiding24/workbuddy-handbook
# 或者 / or clone the repo
git clone https://github.com/xiaciyiding24/workbuddy-handbook.git
```

**English**: unzip the download and put the repository root (where `SKILL.md` lives) into your Agent’s skills directory, or run the git clone command above.

**环境 / Requires**：plain text · works offline · page-precise citations · [完整说明 / Docs ↓](#english) · [回到顶部 / Top ↑](#top)
<!-- quickstart:end -->

---
WorkBuddy 操作手册助手。把《WorkBuddy 操作手册》（桌面客户端 5.12 系列，资料截止 2026 年 12 月）变成可直接查询和执行的操作知识库。

## 能回答什么

- WorkBuddy 是什么、如何安装登录
- 如何新建任务与写提示词
- 如何管理任务、产物、模型
- 各项功能的操作路径与常见问题

## 特点

- **纯文本零依赖**：无任何运行时依赖，可完全离线运行
- 带章节号与页码的精确引用，答案可溯源
- 小上下文场景提供一页速查卡

## 目录结构

```
SKILL.md      # 技能主文档(查询路由与触发词)
SOURCE.md     # 手册来源与版本说明
references/   # 逐章手册内容
templates/    # 常用操作模板
```

## 使用

将本目录放入 Claude/CodeBuddy 的 skills 目录，询问 WorkBuddy 安装、使用、任务管理等问题时自动激活。



## 使用边界 / Usage boundaries

- **中文**：请先阅读 `SKILL.md` 与仓库内的 `references/`；核验输入、来源、假设与输出，再用于实际决策。涉及外部发送、提交、付款、投资或隐私数据时，最终操作由用户确认。
- **English**: Read `SKILL.md` and the repository references first. Verify inputs, sources, assumptions and outputs before acting. For external messages, submissions, payments, investments or private data, the user should make the final decision.

## License

MIT License © 2026 xiaciyiding24 · 可自由使用、复制、修改、合并、发布、分发、再许可及销售，须保留版权与许可声明。见 [LICENSE](LICENSE)。
## English

**WorkBuddy handbook knowledge base** (desktop client 5.12 series, data as of Dec 2026). Answers what WorkBuddy is, how to install and sign in, how to create tasks and write prompts, and how to manage tasks, artifacts and models — with chapter- and page-accurate citations. Pure text, zero dependencies, fully offline; includes a one-page quick-reference card for small-context models.

<p align="right"><sub><a href="#top">↑ 中文 / Back to top</a></sub></p>
