# 来源与整理说明

## 原始手册

- 文件：`C:/Users/11736/Desktop/PPT/WorkBuddy操作手册.pdf`
- 页数：289 页（PDF），含封面、目录 12 页、正文与附录 A～G
- 封面标题：全场景 AI 工作台 · 从入门到实战 — WorkBuddy 操作手册
- 基准版本：桌面客户端 5.12 系列
- 资料截止：2026 年 12 月
- 主要参照平台：Windows 版桌面客户端；macOS 操作基本一致，`Ctrl` 一般对应 `Command`
- 编写性质：独立编写的用户读物，非腾讯官方出版物；功能说明整理自 WorkBuddy 官方帮助文档（workbuddy.cn/docs）及其关联页面，截图版权归原权利人所有

## 页码换算

`PDF 页码 = 手册印刷页码 + 1`。例如印刷页 30「三条安全底线」位于 PDF 第 31 页。

## 本 Skill 的覆盖范围

| 手册篇章 | 覆盖位置 |
| --- | --- |
| 前言、阅读约定、编制说明 | `references/00-handbook-map.md` |
| 入门篇 第 1～3 章 | `references/01-getting-started.md` |
| 功能篇 第 4～8 章 | `references/02-task-workflow.md` |
| 功能篇 第 9～15 章 | `references/03-extended-capabilities.md` |
| 实战篇 第 16～18 章 | `references/04-research-and-writing.md` |
| 实战篇 第 19～20 章 | `references/05-data-and-ppt.md` |
| 实战篇 第 21～22 章 | `references/06-visual-and-video.md` |
| 实战篇 第 23～24 章 | `references/07-communication-and-files.md` |
| 实战篇 第 25～26 章 | `references/08-build-and-automation.md` |
| 实战篇 第 27～28 章 | `references/09-customization-and-team.md` |
| 附录 A～G | `references/10-appendices.md` |
| 全书示例指令 | `references/11-prompt-library.md` |
| 全书安全 / 注意 / 警告 / 避坑 / 边界 | `references/12-safety-and-edge-cases.md` |

## Skill 级扩展（非手册内容，v1.1.0 新增）

`references/13`～`18` 是**本 Skill 自行编写的运行机制说明**，不是手册原文的整理，不属于上述任何篇章：

| 文件 | 性质 | 内容 |
| --- | --- | --- |
| `13-offline-rag-architecture.md` | Skill 机制 | 离线问答四环节、两种运行模式、离线闭环条件 |
| `14-local-model-interface.md` | Skill 机制 | 本地模型调用方式与接口规范 |
| `15-offline-kb-storage-index.md` | Skill 机制 | 离线知识库存储与索引方案 |
| `16-rag-implementation-flow.md` | Skill 机制 | RAG 端到端实现流程与脚本骨架 |
| `17-offline-optimization.md` | Skill 机制 | 准确性 / 速度 / 资源优化目标 |
| `18-offline-troubleshooting.md` | Skill 机制 | 依赖 / 权限 / 模型加载问题处理 |

这些文件只描述「如何把本包事实源变成可离线问答的系统」，不改变手册事实口径；事实仍以 `00`～`12` 与 `SKILL.md` §2 为准。

## 使用提醒

WorkBuddy 更新较为频繁，功能入口与界面细节可能随版本变化；价格、积分额度等数字以官网和客户端内展示的最新信息为准。如发现本 Skill 与软件实际行为不一致，优先相信软件本身并查阅官方文档。
