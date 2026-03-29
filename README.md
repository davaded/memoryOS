# memoryOS

`memoryOS` 是一个面向长期助理的记忆架构设计仓库。

这个仓库当前不是可运行产品，而是一个逐步收敛的设计框架：

- 保留原始长文设计稿
- 补充结构化的架构文档
- 明确第一版该做什么、不该做什么

## 当前定位

第一版不追求做“全能 AI Memory OS”，而是聚焦一个更现实的目标：

**给长期助理补上一层“边界 + 当前真相 + 承诺连续性”的记忆内核。**

在当前判断下，这个方向最适合：

- 单用户长期助理
- 基于 OpenClaw 作为宿主 runtime
- 先解决“不能做什么”和“现在什么是真的”
- 再考虑更复杂的 memory learning / reflection / graph

## 推荐路线

第一版推荐路线：

- 以 OpenClaw 为宿主
- 以 `memory-lancedb` 风格的记忆插件为壳
- 增加一个小型结构化状态层
- 先不做完整自定义 `context-engine`
- 但在设计上给未来升级到 `context-engine` 留接口

一句话说：

**LanceDB 负责“想起”，结构化状态负责“现在是真的什么”和“不能做什么”。**

## 文档索引

- [01-positioning.md](./docs/01-positioning.md)
  - 项目目标、适用场景、范围边界
- [02-architecture.md](./docs/02-architecture.md)
  - 第一版推荐架构、模块拆分、职责边界
- [03-roadmap.md](./docs/03-roadmap.md)
  - 分阶段落地路径
- [04-decisions.md](./docs/04-decisions.md)
  - 当前关键架构决策与取舍

## 原始讨论稿

以下两份文件保留为原始设计输入：

- [Codex vs Claude Code Subagents (1).md](./Codex%20vs%20Claude%20Code%20Subagents%20(1).md)
- [Branch · Codex vs Claude Code Subagents.md](./Branch%20%C2%B7%20Codex%20vs%20Claude%20Code%20Subagents.md)

它们更像探索笔记；`docs/` 下的内容是当前更适合继续演进的框架版本。
