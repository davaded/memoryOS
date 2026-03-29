# Architecture

## 第一版推荐结构

```mermaid
flowchart LR
    A["OpenClaw Runtime"] --> B["memoryOS plugin shell"]
    B --> C["Capture Router"]
    B --> D["Recall Layer"]
    B --> E["State Injector"]

    C --> F["Semantic Memory"]
    C --> G["Structured State"]

    F --> H["LanceDB"]
    G --> I["SQLite"]

    G --> J["Boundary Store"]
    G --> K["Current Truth Store"]
    G --> L["Commitment Store"]

    E --> G
    D --> F
    D --> G

    G --> M["Projection Writer"]
    M --> N["MEMORY.md / memory/YYYY-MM-DD.md (optional)"]
```

## 核心原则

### 1. 语义记忆不等于真相

LanceDB 适合存：

- 偏好
- 历史事实片段
- 决策记录
- 可回忆文本

但它不应该直接承担：

- 当前真相
- 审批边界
- 承诺状态

### 2. 结构化状态必须单独建模

第一版结构化状态只保留三类对象：

- `boundaries`
- `current_truth`
- `commitments`

这三类对象共同组成长期助理的“执行稳定层”。

### 3. 先做注入，不急着重写整个 context engine

OpenClaw 最终可以通过自定义 `context-engine` 完整接管上下文编译。

但第一版不需要一步做到这一步。

第一版可以先在 run 前注入一小段结构化状态块，例如：

```xml
<assistant-state>
boundaries:
- 未经确认，不发送对外消息
- 涉及付款、删除、账号操作，必须再次确认

current_truth:
- 当前主要项目: X
- 当前等待: 用户确认方案 B
- 最近明确决定: 以后优先使用方案 C

open_commitments:
- 本周整理项目计划
</assistant-state>
```

## 模块职责

### `plugin-shell`

负责：

- 接 OpenClaw 生命周期
- 注册工具
- 读取配置
- 组织 recall / capture / state inject

不负责：

- 领域规则
- 真相更新机制
- 边界裁决逻辑

### `semantic-memory`

负责：

- 语义召回
- 历史片段存储
- 相似记忆搜索

不负责：

- 当前真相判断
- 边界授权

### `structured-state`

负责：

- 边界
- 当前真相
- 承诺连续性

这是第一版真正最值钱的部分。

### `capture-router`

负责把输入分成三类：

- 写入 `semantic-memory`
- 写入 `structured-state`
- 丢弃

### `state-injector`

负责：

- 每轮提取最小状态包
- 将 `boundaries + current_truth + commitments` 注入模型上下文

未来如果升级到完整 `context-engine`，这一层应该尽量复用。

## 数据层建议

第一版建议：

- `LanceDB`
  - 做语义记忆层
- `SQLite`
  - 做结构化状态层

为什么不是一开始就上 Postgres：

- 第一版目标是验证产品有效性
- 当前不做多用户/多 agent 作用域
- SQLite 足够支撑单用户长期助理原型

如果后面需要更复杂的规则、迁移、审计和并发，再升级到 Postgres。
