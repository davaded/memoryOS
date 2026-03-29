# Roadmap

## Phase 0

目标：

- 明确第一版不是完整 Memory OS
- 锁定“边界 + 当前真相 + commitments + recall”范围

产出：

- 架构文档
- 数据模型草案
- 插件职责边界

## Phase 1

目标：

- 以 `memory-lancedb` 风格插件为壳跑起来

产出：

- 基本 recall
- 基本 capture
- 可工作的 OpenClaw 插件入口

这一阶段的重点不是“设计最优”，而是把宿主接通。

## Phase 2

目标：

- 增加结构化状态层

最小对象：

- `boundaries`
- `current_truth`
- `commitments`

产出：

- 简单状态读写
- 当前状态摘要生成

## Phase 3

目标：

- 把结构化状态稳定注入模型运行前上下文

产出：

- 小型 state injector
- 更稳定的边界提醒
- 更稳定的当前真相召回

## Phase 4

目标：

- 建立更明确的状态更新规则

建议加入：

- 同 key 单当前值
- 真相更新时间
- 手工确认入口
- 关闭 commitments 的规则

## Phase 5

目标：

- 再决定是否值得升级到正式 `context-engine`

只有当下面这些问题足够明显时才升级：

- prompt 注入越来越难维护
- recall 和 state 的组合越来越复杂
- 需要完整接管 compaction / assemble
- 需要更严格的上下文预算控制

## 当前不建议优先做的部分

- Graph / temporal graph
- reflection learning
- skill distillation
- policy auto-learning
- 多用户、多 agent 作用域

这些都可能有价值，但不是第一版的最短路径。
