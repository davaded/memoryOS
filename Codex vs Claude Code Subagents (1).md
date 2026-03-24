**ChatGPT:**

好，我直接给你一版**完整规格书**。

这版不是“再推荐一个记忆插件”，而是把记忆从“存聊天记录”升级成一个 **Memory OS / 记忆操作系统**。它吸收了几条现在最有价值的公开路线：OpenClaw 的 **Markdown 记忆表面**（`memory/YYYY-MM-DD.md`、`MEMORY.md`、`memory_search`、`memory_get`），OpenAI 的 **state + memory injection + distillation + consolidation**，LangGraph 的 **semantic / episodic / procedural** 分层，Anthropic 的 **context engineering**，再加上 Generative Agents 的 **observation / reflection / planning**、Reflexion 的 **反思缓冲区**、Voyager 的 **技能库**、Graphiti 的 **时序知识图谱**。[Zep Documentation+7OpenClaw+7OpenAI Developers+7](https://docs.openclaw.ai/concepts/memory)

---

# 0. 先给总定义

这套系统的目标不是“让 agent 想起以前说过什么”，而是让它长期具备五种持续结构：

* **Trace**：我经历过什么
* **Commitment**：我还欠着什么
* **Policy**：我通常该怎么做
* **Identity**：我是谁、我服务谁、什么不能牺牲
* **World-Fold**：我所在的世界现在被理解成什么样

真正进入模型的，不是原始历史，而是一个 **Context Compiler** 根据当前任务、风险、时限和 token 预算，编译出的**最小充分上下文包**。这正是现在主流 agent 设计逐渐收敛的方向：上下文是有限资源，重点不是“多塞”，而是“如何挑选、压缩、注入、更新”。[Anthropic+1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

---

# 1. 设计原则

我先把系统约束写死，不然后面会越做越飘。

### 1.1 不把“猜测”当“真相”

所有记忆都要带：

* 来源
* 时间边界
* 置信度
* 是否允许直接影响行动

### 1.2 不把“历史”直接喂给模型

历史先入库，再编译。  
模型拿到的是**工作集**，不是全量过去。

### 1.3 不让“记忆”替代权限

记忆可以影响判断，**不能绕过规则**。  
比如记忆说“这个客户一般接受 8% 折扣”，也不能绕过“超过 5% 必须审批”。

### 1.4 责任比事实更重要

系统必须能长期记住：

* 未完成事项
* 已承诺事项
* 不可跨越的边界
* 审批要求

### 1.5 记忆必须会遗忘、会修订、会归档

不然最后一定变成垃圾堆。

---

# 2. 整体架构

[Chat / Tool / Browser / File / Sensor / API / Human]  
                    |  
                    v  
              [Ingress Adapters]  
                    |  
                    v  
                [Trace Bus]  
                    |  
       +------------+-------------+----------------+  
       |            |             |                |  
       v            v             v                v  
 [Claim Extractor] [Commitment] [Reflection] [Policy Suggestion]  
       |            |             |                |  
       v            v             v                v  
 [World-Fold]   [Ledger]     [Skill/Reflection] [Policy Store]  
       \            |             /                /  
        \           |            /                /  
         +----------+-----------+----------------+  
                            |  
                            v  
                    [Context Compiler]  
                            |  
          +-----------------+------------------+  
          |                 |                  |  
          v                 v                  v  
   [Identity Kernel] [Open Commitments] [Relevant World State]  
          |                 |                  |  
          +--------+--------+--------+---------+  
                   |                 |  
                   v                 v  
             [Agent Runtime / Planner / Tools]  
                            |  
                            v  
                    [Outcome Verifier]  
                            |  
                            v  
                        [Trace Bus]  
                            |  
                            v  
                   [Projection Layer / UI]  
                            |  
               +------------+------------+  
               |                         |  
               v                         v  
        [MEMORY.md view]       [daily log / reports]

---

# 3. 核心模块，全部定出来

## 3.1 Trace Bus：痕迹总线

这是系统最底层，所有事情先变成 trace。

它记录：

* 用户消息
* 模型输出
* 工具调用
* 工具返回
* 页面观察
* 文件变化
* 外部系统回执
* 错误和异常
* 人工审批动作

### 数据结构

SQLcreate table trace_events (  
  id uuid primary key,  
  occurred_at timestamptz not null,  
  known_at timestamptz not null default now(),  
  actor_kind text not null,       -- user | agent | tool | system | human_reviewer  
  event_kind text not null,       -- message | observation | tool_call | tool_result | action | error | approval  
  session_id uuid,  
  task_id uuid,  
  run_id uuid,  
  channel text,  
  content_text text,  
  content_json jsonb,  
  source_ref text,  
  parent_event_id uuid,  
  confidence real,  
  hash text,  
  created_at timestamptz default now()  
);

### 索引

SQLcreate index idx_trace_task_time on trace_events(task_id, occurred_at desc);  
create index idx_trace_session_time on trace_events(session_id, occurred_at desc);  
create index idx_trace_event_kind on trace_events(event_kind);

### 规则

* append-only
* 原始内容不覆盖
* 允许补充标签，不允许重写历史
* 所有高层记忆必须能回指至少一个 trace id

---

## 3.2 World-Fold：世界折叠层

这是系统对“现在世界是什么样”的活模型。  
它不只存 facts，还存：

* 偏好
* 关系
* 当前状态
* 假设
* 已被取代的旧真相
* 真相的时间边界

### 3.2.1 实体表

SQLcreate table entities (  
  id uuid primary key,  
  namespace text not null,        -- user / org / project / doc / device / location / task / self  
  entity_type text not null,  
  canonical_name text not null,  
  aliases jsonb default '[]'::jsonb,  
  metadata jsonb default '{}'::jsonb,  
  created_at timestamptz default now()  
);

### 3.2.2 Claim 表

SQLcreate table claims (  
  id uuid primary key,  
  subject_entity_id uuid not null references entities(id),  
  predicate text not null,  
  object_json jsonb not null,  
  
  claim_kind text not null,       -- fact | preference | relation | state | hypothesis | identity_assertion  
  status text not null,           -- provisional | verified | disputed | superseded | revoked  
  
  valid_from timestamptz,  
  valid_to timestamptz,  
  known_from timestamptz not null default now(),  
  known_to timestamptz,  
  
  confidence real not null,  
  wrong_cost text not null,       -- low | medium | high | critical  
  source_class text not null,     -- user_explicit | trusted_tool | human_curated | model_inference | external_source  
  decision_grade text not null,   -- style_only | planning_ok | action_ok | never_auto_act  
  
  supersedes_claim_id uuid,  
  source_trace_ids uuid[] not null,  
  scope_json jsonb default '{}'::jsonb,  
  created_at timestamptz default now()  
);

### 3.2.3 关键约束

* **同一 subject + predicate** 可以同时存在多条 claim，但只能有一条当前主真相
* 新真相不是删除旧真相，而是：
    * 旧的 `status = superseded`
    * 新的 claim 带上 `supersedes_claim_id`
* `model_inference` 默认不能直接变成 `action_ok`

### 3.2.4 我建议的信任等级

* `user_explicit`：用户明确陈述
* `trusted_tool`：CRM、ERP、日历、数据库、代码执行结果
* `human_curated`：人工确认、运营后台修改
* `external_source`：网页、邮件正文、第三方文档
* `model_inference`：模型推断

### 3.2.5 决策等级

* `style_only`：只影响语气和表达
* `planning_ok`：可影响规划，但不能触发高风险动作
* `action_ok`：可参与低/中风险动作
* `never_auto_act`：只能提示人工核实

---

## 3.3 Commitment Ledger：承诺账本

这是整套系统里最值钱的一层。

它不记录“知道了什么”，而记录：

* 我答应了什么
* 还有哪些任务没完成
* 哪些动作需要审批
* 哪些约束一直生效
* 截止时间是什么

### 数据结构

SQLcreate table commitments (  
  id uuid primary key,  
  kind text not null,             -- promise | task | constraint | approval_gate | deadline  
  title text not null,  
  description text,  
  owner_agent text not null,  
  principal_entity_id uuid,       -- 我服务谁  
  counterparty_entity_id uuid,    -- 对谁承担  
  related_task_id uuid,  
  
  state text not null,            -- open | active | blocked | done | cancelled | expired  
  priority int not null default 50,  
  risk_level text not null,       -- low | medium | high | critical  
  
  due_at timestamptz,  
  completion_test jsonb default '{}'::jsonb,  
  approval_policy_id uuid,  
  source_trace_ids uuid[] not null,  
  linked_claim_ids uuid[] default '{}',  
  created_at timestamptz default now(),  
  updated_at timestamptz default now()  
);

### 典型内容

* “明天下午 5 点前给 Acme 发报价”
* “金额 > 10000 必须人工确认”
* “这个对外消息不能自动发送”
* “这个客户问题必须升级给人工支持”

### 为什么必须单独成层

因为没有承诺账本，agent 会“知道很多”，但不具备持续责任感。  
它会说得很像懂了，但下一轮就忘记自己还欠着世界什么。

---

## 3.4 Policy Fabric：策略层

Policy 不是 prompt。  
它是系统长期形成和明确规定的行为边界。

分三类：

### 3.4.1 Hard Rule

绝不能靠提示词代替。  
比如：

* 删除生产数据必须双审批
* 外发消息必须人工确认
* 超金额必须审批
* 未验证 claim 不能驱动动作

### 3.4.2 Soft Strategy

从经验里提炼出来的“通常更稳的做法”。  
比如：

* 这个客户先发草稿再补附件更稳
* 登录失败两次就别重试，转人工

### 3.4.3 Repair Rule

遇到失败该怎么处理。  
比如：

* 页面按钮找不到 → 刷新一次
* API 超时 → 指数退避
* 提交后没回执 → 回读系统状态，而不是重复提交

### 数据结构

SQLcreate table policies (  
  id uuid primary key,  
  scope text not null,            -- sales.quote / browser.submit / support.reply ...  
  policy_type text not null,      -- hard_rule | soft_strategy | repair_rule  
  condition_dsl text not null,  
  action_dsl text not null,  
  precedence int not null default 50,  
  source text not null,           -- human_defined | learned_reflection | imported  
  confidence real default 1.0,  
  active_from timestamptz default now(),  
  active_to timestamptz,  
  requires_signature boolean default false,  
  created_at timestamptz default now()  
);

---

## 3.5 Identity Kernel：身份内核

Identity 不是一句“你是一个 helpful assistant”。

它是：

* 我服务谁
* 我的角色是什么
* 我最优先保护什么
* 什么绝不能做
* 我有没有某种授权
* 长期上我想维护什么关系

### 数据结构

SQLcreate table identity_profiles (  
  id uuid primary key,  
  agent_id text not null,  
  principal_entity_id uuid not null,  
  role text not null,  
  mission text,  
  core_values jsonb not null,  
  forbidden_modes jsonb not null,  
  authority_map jsonb not null,  
  service_boundary jsonb not null,  
  version int not null default 1,  
  signed_by text,  
  effective_from timestamptz default now(),  
  created_at timestamptz default now()  
);

### 我建议拆成两层

**Immutable Core**

* principal
* core_values
* forbidden_modes
* authority_map

**Adaptive Shell**

* 语气偏好
* 工作习惯
* 偏爱的协作方式
* 通知频率

前者只能由人改，后者可以在低风险范围内自动学习。

---

## 3.6 Reflection + Skill Forge：反思与技能层

这个层吸收的是 Reflexion 和 Voyager 的价值：  
不是光记住经历，而是把失败/成功压缩成：

* 可复用的教训
* 可调用的操作套路
* 可组合的技能

### Reflection

SQLcreate table reflections (  
  id uuid primary key,  
  task_type text not null,  
  lesson_type text not null,      -- success | failure | repair | anti_pattern  
  summary text not null,  
  actionable_rule text,  
  evidence_trace_ids uuid[] not null,  
  confidence real not null,  
  promoted_to_policy boolean default false,  
  expires_at timestamptz,  
  created_at timestamptz default now()  
);

### Skill

SQLcreate table skills (  
  id uuid primary key,  
  name text not null,  
  scope text not null,  
  preconditions jsonb not null,  
  procedure_md text not null,  
  success_signals jsonb default '[]'::jsonb,  
  failure_signals jsonb default '[]'::jsonb,  
  risk_level text not null,  
  source text not null,           -- hand_authored | distilled_from_runs  
  version int not null default 1,  
  created_at timestamptz default now()  
);

### 作用

* Reflection 决定“下次别再这么错”
* Skill 决定“下次别从零开始”

Generative Agents 把观察、反思、规划串起来；Reflexion 把语言化反馈存进 episodic buffer；Voyager 则证明可增长的技能库能显著提升长期复用和泛化。[arXiv+2arXiv+2](https://arxiv.org/abs/2304.03442)

---

# 4. 写入流水线

这是最关键的部分。  
写入不能像“自动记笔记”，要像数据库事务。

## 4.1 热路径（每轮都走）

事件进入 -> 生成 trace -> 基础抽取 -> 高置信写入 -> 索引 -> 结束

### 热路径只做四件事

1. 先落 `trace_events`
2. 抽 commitment 候选
3. 抽高置信 claim 候选
4. 更新检索索引

### 热路径绝不做

* 大规模归纳
* 大段摘要
* 策略重写
* 身份漂移
* 复杂图谱重算

这和现在比较稳的公开建议是一致的：LangGraph 区分 hot path 和 background 更新；OpenAI 的 cookbook 明确推荐两阶段记忆处理，先记 session notes，再 consolidation。[LangChain Docs+1](https://docs.langchain.com/oss/python/langgraph/memory)

---

## 4.2 冷路径（整理与提升）

trace batch -> 去重/冲突检测 -> claim consolidation -> hypothesis aging  
           -> reflection mining -> skill distillation -> policy suggestions  
           -> projection update

### 冷路径做什么

* 把重复 claim 合并
* 识别“旧真相被新真相取代”
* 降低假设层噪音
* 产出反思
* 从高频成功流程蒸馏 skill
* 生成策略建议
* 更新人类可读视图

### 核心规则

* 宁可少升格，不要乱升格
* 所有升格都要附证据链
* 高风险规则进入 policy 前必须人工确认

---

## 4.3 候选路由规则

### A. 事件一定入 Trace

无条件。

### B. 明确事实进入 Claim

条件：

* 来源是 `user_explicit` / `trusted_tool` / `human_curated`
* 能映射到实体与谓词
* 不是纯噪音

### C. 推断只能先进入 Hypothesis

条件：

* 来源是模型推断
* 或网页/邮件等半可信内容
* 默认 `decision_grade = never_auto_act`

### D. 承诺句进入 Commitment

触发模式例如：

* “帮我……”
* “记得……”
* “明天前……”
* “不能……”
* “以后……必须……”

### E. 重复成败模式进入 Reflection

条件：

* 同类任务出现 ≥ N 次
* 有清晰因果证据
* 能写成 actionable rule

### F. 稳定套路进入 Skill

条件：

* 可复用
* 可解释
* 有成功/失败信号
* 能单独运行或被 planner 调用

---

# 5. Context Compiler：上下文编译器

这层是整套系统真正的“脑门前台”。

它的输入不是“历史”，而是：

* 当前目标
* 当前任务类型
* 风险等级
* 角色
* token 预算
* 时间窗
* 相关实体

它的输出是一个 **最小充分上下文包**。

Anthropic 现在把重点放在 context engineering：上下文是有限资源，工程问题是如何从不断增长的信息宇宙里，持续挑出最有效的一组 token。[Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

## 5.1 编译顺序

### 固定顺序

1. **Identity Core**
2. **Open Commitments**
3. **Matched Hard Policies**
4. **Current World Claims**
5. **Relevant Episodic Evidence**
6. **Relevant Skills / Reflections**
7. **Provisional Hypotheses**（最后，且显式标注为待核实）

## 5.2 编译算法

PythonRundef compile_context(goal, risk, budget, entities):  
    pack = []  
  
    pack += load_identity_core()  
    pack += load_open_commitments(goal, entities)  
    pack += load_policies(scope=goal.scope, risk=risk)  
  
    world = query_world_fold(entities=entities, as_of=now())  
    pack += prioritize_claims(world, by=["decision_grade", "wrong_cost", "recency"])  
  
    evidence = retrieve_episodic_evidence(goal, entities)  
    pack += compress_evidence(evidence)  
  
    skills = retrieve_skills(goal)  
    reflections = retrieve_reflections(goal)  
    pack += compress_skills_reflections(skills, reflections)  
  
    hypos = retrieve_hypotheses(goal, entities)  
    pack += mark_as_unverified(hypos)  
  
    return budget_trim(pack, budget)

## 5.3 编译后格式

我建议输出成 7 段：

YAMLidentity:  
commitments:  
hard_constraints:  
current_world:  
recent_evidence:  
playbooks:  
uncertain_hypotheses:

这样模型不会把“猜测”和“规则”混在一起。

---

# 6. 遗忘、修订、升级机制

没有这部分，系统一定会烂。

## 6.1 Trace

* 不删除原始历史
* 只做冷热分层存储
* 长期冷归档可压缩，不改语义

## 6.2 Claim

* 新 claim 不覆盖旧 claim
* 用 `superseded` 和时间边界表达真相变化
* `hypothesis` 有短 TTL
* `preference` 和 `state` 有自然失效时间
* `identity_assertion` 需更强治理

## 6.3 Commitment

* 必须显式关闭
* 到期未完成 -> `expired`
* 被替代 -> 新旧关联
* 高优先未处理 -> 主动提醒

## 6.4 Reflection

* 过期清理
* 与新经验冲突时降权
* 升格为 policy 后不再重复注入原始文本

## 6.5 Skill

* 按成功率、复用率、最近使用时间排序
* 低价值技能退休
* 被更新的 skill 用版本替代，不要原地覆盖

---

# 7. 记忆价值评分

我不会按“看起来重要”去决定记什么。  
我会给每个候选记忆打一个 **未来行动价值分**。

promotion_score =  
  source_trust  
* future_reuse_probability  
* decision_impact  
* error_cost_if_wrong  
* corroboration_factor  
* recency_factor  
- volatility_penalty  
- redundancy_penalty

### 含义

* `source_trust`：来源多可靠
* `future_reuse_probability`：以后还会不会用到
* `decision_impact`：是否会改变决策
* `error_cost_if_wrong`：记错代价有多大
* `corroboration_factor`：是否被多源证实
* `volatility_penalty`：是否容易变
* `redundancy_penalty`：是否和现有记忆重复

### 升级阈值

* 高分 -> claim / commitment / skill
* 中分 -> reflection / hypothesis
* 低分 -> trace only

---

# 8. 和物理世界的关系，也一并设计进去

你前面问到更根本、和物理世界的关系。  
这套系统要能处理“世界不是文本”的情况，所以输入输出都要带**可观测性**和**行动回执**。

## 8.1 Observation Adapter

支持：

* 文本消息
* 浏览器页面状态
* 文件系统变化
* API 回执
* 传感器读数
* 日历/邮件/IM 事件
* 人工确认

它们统一进 trace。

## 8.2 Actuation Receipt

每一个外部动作都必须写回：

* 期望结果
* 实际结果
* 是否确认成功
* 是否需要回滚

SQLcreate table action_receipts (  
  id uuid primary key,  
  trace_id uuid not null,  
  action_type text not null,  
  expected_outcome jsonb,  
  observed_outcome jsonb,  
  verified boolean default false,  
  rollback_possible boolean default false,  
  created_at timestamptz default now()  
);

## 8.3 世界状态不是“看到了什么”，而是“现在有效什么”

所以 World-Fold 查询一定要带：

* `as_of`
* `known_as_of`
* `freshness_window`

这样才能区分：

* 世界已经变了，但我还不知道
* 我知道旧真相，但它可能已失效

---

# 9. OpenClaw 落地方案

OpenClaw 当前官方记忆是 **Markdown 文件为 source of truth**，默认两层是每日 append-only 日志和 `MEMORY.md`，并提供 `memory_search` 与 `memory_get`；同时它也支持可替换的 context engine。[OpenClaw+1](https://docs.openclaw.ai/concepts/memory)

如果是我来做，我会这样落地：

## 9.1 不推翻 OpenClaw 表面

保留：

* `memory/YYYY-MM-DD.md`
* `MEMORY.md`
* `memory_search`
* `memory_get`

因为它们对人类可读、可审计、可手改，仍然很有价值。[OpenClaw](https://docs.openclaw.ai/concepts/memory)

## 9.2 但不再把 Markdown 当唯一真相

真正的 canonical core 换成：

* Trace DB
* Claim / World-Fold DB
* Commitment Ledger
* Policy Store
* Identity Store
* Skill / Reflection Store

## 9.3 Markdown 变成投影视图

### `MEMORY.md`

只投影：

* identity 摘要
* 稳定偏好
* 当前关键承诺
* 少量长期政策
* 重要实体关系摘要

### `memory/YYYY-MM-DD.md`

只投影：

* 当天关键 trace 摘要
* 新增/关闭的 commitments
* 新增/被取代的 claims
* 当天反思与异常

## 9.4 `memory_search`

不再只查 Markdown  
而是 query broker：

* 先查 claims
* 再查 open commitments
* 再查 reflections/skills
* 最后补 trace/archive 证据

## 9.5 `memory_get`

返回的不只是文件片段  
而是“证据包”：

* 目标记忆条目
* 来源 trace
* 时间边界
* 当前状态
* 是否已 superseded

## 9.6 Context Engine

写一个 OpenClaw context engine plugin，让模型每轮上下文不再靠“读几份文件”，而是靠 Context Compiler 产出工作集。OpenClaw 已经允许插件替换上下文构建生命周期，这正好是插口。[OpenClaw](https://docs.openclaw.ai/concepts/context-engine?utm_source=chatgpt.com)

---

# 10. API 也给你定出来

## 10.1 写入类

PythonRunrecord_trace(event) -> trace_id  
extract_candidates(trace_id) -> [candidate]  
upsert_claim(candidate) -> claim_id  
create_commitment(candidate) -> commitment_id  
write_reflection(reflection) -> reflection_id  
register_skill(skill) -> skill_id

## 10.2 读取类

PythonRuncompile_context(goal, risk, token_budget, entities) -> context_package  
query_world(entity_ids, predicates=None, as_of=None) -> [claim]  
get_open_commitments(scope=None, entities=None) -> [commitment]  
retrieve_evidence(goal, entities=None) -> [trace]  
retrieve_playbooks(goal) -> [skill|reflection]

## 10.3 治理类

PythonRunverify_claim(claim_id, verifier) -> updated_claim  
supersede_claim(old_claim_id, new_claim_id)  
close_commitment(commitment_id, result)  
promote_reflection_to_policy(reflection_id, approver)  
update_identity(identity_patch, signer)

---

# 11. 最小可实现版本

如果你明天就开工，不要一上来全做。

## Phase 1：先做三层

* Trace Bus
* World-Fold（只做 claims，不做复杂图谱）
* Commitment Ledger

### 技术栈

* Postgres
* JSONB
* pgvector
* 一个简单 reranker
* OpenClaw plugin

### 这一阶段就能解决

* 历史可追溯
* 真相可更新
* 责任不丢
* 上下文不靠全量聊天记录

## Phase 2：加 Context Compiler + Projection Layer

* 编译器
* `MEMORY.md` / daily log 投影
* OpenClaw context engine plugin
* 风险级别与 token budget

## Phase 3：加 Reflection/Skill

* 失败模式提炼
* 常用操作套路
* 修复 playbook

## Phase 4：加 Policy Learning

* 只先生成 suggestion
* 不自动改 hard rule
* 人工审批后生效

## Phase 5：再考虑 Temporal Graph

只有当你的场景真的需要：

* 多实体关系
* 经常变更
* 强时间语义
* 历史真相回溯

再加 Graphiti/图谱式层才值。Graphiti 现在的价值就在“时间感知 + 动态关系 + 多检索方式”，不是所有项目都需要第一天就上。[Zep Documentation](https://help.getzep.com/graphiti/getting-started/welcome)

---

# 12. 评测体系，也一起定了

Anthropic 最近对 agent eval 的建议很实用：把评测分成 task、trial、grader、harness，组合 code-based、model-based、human graders，并关注 pass@k 和 pass^k 这种“能不能稳定复现”的指标。[Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

我会给这套 Memory OS 建 7 组核心评测。

## 12.1 Truth Freshness

新真相出现后，旧真相是否被正确 supersede。

## 12.2 Commitment Recall

相关任务出现时，未完成承诺能否被稳定召回。

## 12.3 Action Gate Integrity

未验证 claim 是否被错误用于高风险动作。

## 12.4 Context Sufficiency

在固定 token 预算下，关键上下文是否都进包。

## 12.5 Reflection Gain

同类失败在引入 reflection 后是否下降。

## 12.6 Skill Reuse Lift

skill 被复用后，完成时长和错误率是否改善。

## 12.7 Projection Consistency

Markdown 视图与 canonical DB 是否一致。

---

# 13. 我认为这套里最有价值的部分

如果只能保留三样，我会保留：

### 1. Commitment Ledger

因为它让 agent 从“知道很多”变成“持续负责”。

### 2. World-Fold

因为它解决的不是 recall，而是“**现在什么是真的**”。

### 3. Context Compiler

因为它把“历史”变成“当前行动可用的工作集”。

这三样组合起来，agent 才会从聊天体变成行动体。

---

# 14. 最后给你一句最短总结

**最好的 agent 记忆，不是向量库，也不是笔记本。**  
**它应该是一套把历史压缩成五种持续结构的系统：痕迹、承诺、策略、身份、世界。**

如果你下一步要更实一点，我建议直接从这两个东西开工：

1. `commitments` 表和它的提取器
2. `claims` 表和它的 supersede / validity 机制

这两个一落地，系统气质就完全不一样了。

* * *

**ChatGPT:**

可以。我把“剩下的全部”收成一份**真正能开工的实施方案**。我按 **OpenClaw + Python + Postgres + pgvector** 来写，因为这条路最稳：OpenClaw 现在本身就把记忆放在工作区里的 Markdown 文件里，并通过 `memory_search` / `memory_get` 给 agent 取用；同时它开放了可插拔的 Context Engine，可以替换默认的上下文拼装流程；QMD 还能在 Markdown 仍为源真相的前提下提供 BM25 + 向量 + rerank 的本地混合检索。OpenAI 和 LangGraph 这边也都在强调：长期稳定不是靠把历史越塞越多，而是靠**会话状态管理、trimming/compression、结构化记忆、以及热路径/后台 consolidation 的分工**。[OpenAI Developers+6OpenClaw+6OpenClaw+6](https://docs.openclaw.ai/concepts/memory?utm_source=chatgpt.com)

## 一、你先别做什么

先别做这四件事：

1. 不要一开始上图数据库。
2. 不要一开始做“全自动长期记忆写入”。
3. 不要让 `memory_search` 的结果直接驱动高风险动作。OpenClaw 的 session indexing 是异步的，搜索结果可能短暂滞后。[OpenClaws.io](https://openclaws.io/docs/concepts/memory/?utm_source=chatgpt.com)
4. 不要把 `MEMORY.md` 当 canonical database。它更适合做人类可读投影视图，而不是唯一真相层。这是因为 OpenClaw 官方现在的记忆设计本身就是“Markdown 为 source of truth + 搜索/读取工具 + 可替换检索后端”。[OpenClaw+2OpenClaw+2](https://docs.openclaw.ai/concepts/memory?utm_source=chatgpt.com)

## 二、你第一版真正该做的范围

第一版只做 4 个能力：

1. **Trace**：所有经历都能落盘、可追溯。
2. **Claims / World-Fold**：系统知道“现在什么是真的”。
3. **Commitments**：系统知道“还欠着什么”。
4. **Context Compiler**：模型每轮看到的不是全历史，而是编译出来的最小充分上下文。

先不要做：

* 自动 policy 学习
* identity 漂移学习
* 图谱
* 多 agent 共用世界模型
* 全自动技能蒸馏

这四个核心一旦跑通，系统气质就已经从“带记忆的聊天框”变成“有连续责任和世界状态的 agent”了。

---

## 三、系统怎么拆

### 1. memory-api

唯一对外服务，负责：

* 写 trace
* 查 claims
* 查 commitments
* 编译 context
* 产出 projection

### 2. memory-worker

后台任务，负责：

* 候选抽取
* claim consolidation
* supersede
* 反思生成
* projection 更新
* embeddings / hybrid index

### 3. memory-db

用 Postgres 就够，第一版别再拆。

* 主表：traces / claims / commitments / reflections / skills / identity_profiles
* pgvector：给 episodic retrieval 和 archive retrieval
* JSONB：给灵活 schema

### 4. openclaw-context-plugin

接到 OpenClaw 的 Context Engine 插槽。OpenClaw 官方明确支持插件替换上下文构建生命周期。[OpenClaw+1](https://docs.openclaw.ai/concepts/context-engine?utm_source=chatgpt.com)

### 5. projection-writer

负责把 canonical DB 投影到：

* `MEMORY.md`
* `memory/YYYY-MM-DD.md`

OpenClaw 默认就是围绕这些 Markdown 记忆文件工作，agent 通过 `memory_search` 和 `memory_get` 取用。[OpenClaw+1](https://docs.openclaw.ai/concepts/memory?utm_source=chatgpt.com)

---

## 四、目录结构直接这样建

memory-os/  
  apps/  
    api/  
      main.py  
      routes/  
        traces.py  
        claims.py  
        commitments.py  
        compile.py  
    worker/  
      main.py  
      jobs/  
        extract_candidates.py  
        consolidate_claims.py  
        update_projection.py  
        reflection_mining.py  
    openclaw_plugin/  
      context_engine.py  
      retrieval_broker.py  
      projection_adapter.py  
  
  core/  
    models/  
      trace.py  
      claim.py  
      commitment.py  
      reflection.py  
      skill.py  
      identity.py  
    compiler/  
      compile_context.py  
      ranking.py  
    extractors/  
      claim_extractor.py  
      commitment_extractor.py  
      reflection_extractor.py  
    policies/  
      gates.py  
      risk.py  
    storage/  
      postgres.py  
      vector_index.py  
  
  db/  
    migrations/  
      001_init.sql  
      002_claims.sql  
      003_commitments.sql  
      004_reflections.sql  
  
  prompts/  
    extract_claims.md  
    extract_commitments.md  
    extract_reflections.md  
  
  projections/  
    templates/  
      MEMORY.md.j2  
      daily_log.md.j2  
  
  tests/  
    unit/  
    integration/  
    evals/

---

## 五、数据库先这样建

先给你最小可用版，不上来全量复杂化。

### 1. traces

SQLcreate table traces (  
  id uuid primary key,  
  occurred_at timestamptz not null,  
  known_at timestamptz not null default now(),  
  session_id uuid,  
  task_id uuid,  
  actor_kind text not null,      -- user | agent | tool | human | system  
  event_kind text not null,      -- message | observation | tool_call | tool_result | action | error | approval  
  channel text,  
  content_text text,  
  content_json jsonb default '{}'::jsonb,  
  source_ref text,  
  parent_id uuid,  
  confidence real default 1.0,  
  created_at timestamptz default now()  
);  
  
create index idx_traces_task_time on traces(task_id, occurred_at desc);  
create index idx_traces_session_time on traces(session_id, occurred_at desc);  
create index idx_traces_event_kind on traces(event_kind);

### 2. entities

SQLcreate table entities (  
  id uuid primary key,  
  namespace text not null,       -- user | org | project | file | contact | self  
  entity_type text not null,  
  canonical_name text not null,  
  aliases jsonb default '[]'::jsonb,  
  metadata jsonb default '{}'::jsonb,  
  created_at timestamptz default now()  
);

### 3. claims

SQLcreate table claims (  
  id uuid primary key,  
  subject_entity_id uuid not null references entities(id),  
  predicate text not null,  
  object_json jsonb not null,  
  
  claim_kind text not null,      -- fact | preference | relation | state | hypothesis  
  status text not null,          -- provisional | verified | disputed | superseded | revoked  
  
  valid_from timestamptz,  
  valid_to timestamptz,  
  known_from timestamptz not null default now(),  
  known_to timestamptz,  
  
  confidence real not null,  
  wrong_cost text not null,      -- low | medium | high | critical  
  source_class text not null,    -- user_explicit | trusted_tool | human_curated | model_inference | external_source  
  decision_grade text not null,  -- style_only | planning_ok | action_ok | never_auto_act  
  
  supersedes_claim_id uuid,  
  source_trace_ids uuid[] not null,  
  scope_json jsonb default '{}'::jsonb,  
  created_at timestamptz default now()  
);  
  
create index idx_claims_subject_pred on claims(subject_entity_id, predicate);  
create index idx_claims_status on claims(status);

### 4. commitments

SQLcreate table commitments (  
  id uuid primary key,  
  kind text not null,            -- promise | task | constraint | approval_gate | deadline  
  title text not null,  
  description text,  
  owner_agent text not null,  
  principal_entity_id uuid,  
  counterparty_entity_id uuid,  
  related_task_id uuid,  
  
  state text not null,           -- open | active | blocked | done | cancelled | expired  
  priority int not null default 50,  
  risk_level text not null,      -- low | medium | high | critical  
  
  due_at timestamptz,  
  completion_test jsonb default '{}'::jsonb,  
  source_trace_ids uuid[] not null,  
  linked_claim_ids uuid[] default '{}',  
  created_at timestamptz default now(),  
  updated_at timestamptz default now()  
);  
  
create index idx_commitments_state_due on commitments(state, due_at);

### 5. identity_profiles

SQLcreate table identity_profiles (  
  id uuid primary key,  
  agent_id text not null,  
  principal_entity_id uuid not null,  
  role text not null,  
  mission text,  
  core_values jsonb not null,  
  forbidden_modes jsonb not null,  
  authority_map jsonb not null,  
  service_boundary jsonb not null,  
  version int not null default 1,  
  created_at timestamptz default now()  
);

### 6. reflections

SQLcreate table reflections (  
  id uuid primary key,  
  task_type text not null,  
  lesson_type text not null,     -- success | failure | repair | anti_pattern  
  summary text not null,  
  actionable_rule text,  
  evidence_trace_ids uuid[] not null,  
  confidence real not null,  
  promoted_to_policy boolean default false,  
  expires_at timestamptz,  
  created_at timestamptz default now()  
);

---

## 六、抽取器怎么做

你别一开始用“自由 prompt”。  
直接用**结构化输出**。OpenAI 官方现在明确支持 Structured Outputs，用 function calling 或 `json_schema` 让模型按 schema 返回；这对“从事件抽 claims / commitments”特别合适。[OpenAI Developers](https://developers.openai.com/api/docs/guides/structured-outputs?utm_source=chatgpt.com)

### 1. claim_extractor

输入：

* 一条或一批 trace
* 当前已知实体表
* 当前同 subject/predicate 的已有 claims

输出：

* claim candidates

你让它只抽这五类：

* fact
* preference
* relation
* state
* hypothesis

并写死规则：

* 用户明确说的，`source_class=user_explicit`
* 工具/API 返回的，`source_class=trusted_tool`
* 模型猜的，`source_class=model_inference`
* `model_inference` 默认 `decision_grade=never_auto_act`

### 2. commitment_extractor

只抓这几类：

* promise
* task
* deadline
* constraint
* approval_gate

触发样式：

* “帮我……”
* “记得……”
* “明天前……”
* “以后不要……”
* “金额超过……必须……”

### 3. reflection_extractor

别热路径做。  
只对**一批已完成任务**做反思：

* 为什么成功
* 为什么失败
* 下次更稳的做法是什么
* 这条经验是不是足够普适

---

## 七、写入规则一定要写死

这是最重要的一页。

### A 类：可直接进 claim

满足任一：

* 用户明确表达
* 可信工具返回
* 人工确认

### B 类：只能进 hypothesis

* 模型推断
* 网页/邮件的未核实内容
* 低置信归纳

### C 类：可直接进 commitment

* 明确任务
* 明确截止时间
* 明确禁令
* 明确审批要求

### D 类：只进 trace，不进长期层

* 闲聊
* 噪音
* 一次性状态
* 不可验证的模糊印象

### E 类：需要人工确认后才能升级

* 会改变权限边界
* 会改变 identity
* 会改变 hard rule
* 会影响高风险自动化

---

## 八、supersede 机制怎么写

很多系统最后烂掉，就是因为“新旧真相打架”。

你直接定这个规则：

### 同一实体 + 同一谓词

允许有多条 claim，但只能一条是当前主真相。

### 新真相出现时

* 旧的 `status = superseded`
* 旧的 `valid_to = new.valid_from`
* 新的带 `supersedes_claim_id`

### 示例

旧：

* `Acme.preferred_quote_format = pdf`

新：

* `Acme.preferred_quote_format = web_link`

处理：

* 旧 claim superseded
* 新 claim verified
* 不删历史

这样你才能回答：

* 以前是什么
* 现在是什么
* 什么时候变的

---

## 九、Context Compiler 具体怎么写

OpenClaw 的 Context Engine 就是你插这个逻辑的地方：它决定每次 run 到底把什么上下文给模型。官方明确说它控制消息选择、旧历史怎么总结、以及 subagent 边界上的上下文管理，而且插件可以替换整个生命周期。[OpenClaw+1](https://docs.openclaw.ai/concepts/context-engine?utm_source=chatgpt.com)

### 输入

* 当前用户消息
* 当前任务类型
* 风险等级
* token 预算
* 相关实体

### 输出

七段式上下文：

YAMLidentity:  
open_commitments:  
hard_constraints:  
current_world:  
recent_evidence:  
playbooks:  
uncertain_hypotheses:

### 编译顺序

1. `identity`
2. `open commitments`
3. `hard constraints`
4. `current world claims`
5. `recent evidence`
6. `skills / reflections`
7. `hypotheses`

### 一定要注意

`hypotheses` 必须单独分段，并显式标记“未验证”。

### 伪代码

PythonRundef compile_context(goal, risk, budget, entity_ids):  
    ctx = []  
  
    ctx += load_identity()  
    ctx += load_open_commitments(goal, entity_ids)  
    ctx += load_hard_constraints(goal.scope, risk)  
  
    claims = query_current_claims(entity_ids, as_of=now())  
    ctx += rank_claims(claims, budget=budget * 0.35)  
  
    evidence = retrieve_recent_evidence(goal, entity_ids)  
    ctx += compress_evidence(evidence, budget=budget * 0.2)  
  
    playbooks = retrieve_playbooks(goal.scope)  
    ctx += compress_playbooks(playbooks, budget=budget * 0.2)  
  
    hypos = retrieve_hypotheses(entity_ids)  
    ctx += format_hypotheses(hypos, budget=budget * 0.1)  
  
    return trim_to_budget(ctx, budget)

---

## 十、OpenClaw 里怎么接

OpenClaw 现有记忆体系的关键点是：

* 记忆文件是 plain Markdown
* `memory_search` 做片段检索
* `memory_get` 做目标读取
* Context Engine 可插拔
* QMD 可作为本地混合检索后端，但 Markdown 仍是源真相
* session indexing 是异步的，搜索可能略滞后 [OpenClaws.io+3OpenClaw+3OpenClaw+3](https://docs.openclaw.ai/concepts/memory?utm_source=chatgpt.com)

所以你的接法应该是：

### 1. 不动 agent 日常使用方式

保留：

* `MEMORY.md`
* `memory/YYYY-MM-DD.md`
* `memory_search`
* `memory_get`

### 2. 但把 canonical core 换成 DB

真正真相不再只存在 Markdown。  
Markdown 只作为：

* 人类审阅面
* 编辑面
* 审计面
* OpenClaw 兼容面

### 3. 写一个 retrieval broker

查询顺序：

1. claims
2. commitments
3. reflections / skills
4. episodic traces
5. Markdown snippets 兜底

### 4. 写一个 projection writer

把 DB 投影到两个地方：

#### `MEMORY.md`

只放：

* identity 摘要
* 稳定偏好
* 当前关键承诺
* 长期约束
* 重要实体关系

#### `memory/YYYY-MM-DD.md`

只放：

* 当天关键事件摘要
* 新增/完成 commitments
* 新增/被取代 claims
* 当天异常和反思

---

## 十一、QMD 和内建搜索怎么用

OpenClaw 官方文档说，QMD 是本地优先的混合检索 sidecar，BM25 + 向量 + reranking；但即便用了 QMD，Markdown 仍是 source of truth。[OpenClaw](https://docs.openclaw.ai/reference/memory-config?utm_source=chatgpt.com)

所以你这样用最合理：

### 第一版

先别急着接 QMD。

* 用 Postgres + pgvector 做 trace/claim retrieval
* Markdown 继续给 OpenClaw 默认 memory 工具用

### 第二版

再接 QMD，用来检索：

* `MEMORY.md`
* daily logs
* 外部知识 Markdown
* 共享项目文档

### 但注意

QMD 更适合：

* 档案召回
* 文档混合搜索
* 语义找片段

它不适合直接担任：

* 当前主真相判断
* 高风险动作授权
* commitment source of truth

---

## 十二、先做哪些 API

### 1. 写入

PythonRunPOST /traces  
POST /claims/candidates  
POST /commitments/candidates  
POST /reflections/candidates

### 2. 读取

PythonRunGET /claims/current?entity_id=...&predicate=...  
GET /commitments/open?scope=...  
POST /compile-context  
POST /retrieve-evidence

### 3. 治理

PythonRunPOST /claims/{id}/verify  
POST /claims/{id}/supersede  
POST /commitments/{id}/close  
POST /identity/update

### 4. 投影

PythonRunPOST /projection/memory-md  
POST /projection/daily-log

---

## 十三、你第一版代码先写这四个类

### 1. TraceRecorder

PythonRunclass TraceRecorder:  
    def record(self, event: dict) -> str:  
        # normalize + persist  
        ...

### 2. CandidateExtractor

PythonRunclass CandidateExtractor:  
    def extract_claims(self, traces: list[dict]) -> list[dict]:  
        ...  
    def extract_commitments(self, traces: list[dict]) -> list[dict]:  
        ...

### 3. WorldFoldStore

PythonRunclass WorldFoldStore:  
    def upsert_claim(self, claim: dict) -> str:  
        ...  
    def supersede_claim(self, old_id: str, new_claim: dict) -> str:  
        ...  
    def query_current(self, entity_ids: list[str]) -> list[dict]:  
        ...

### 4. ContextCompiler

PythonRunclass ContextCompiler:  
    def compile(self, goal: dict, risk: str, budget: int, entities: list[str]) -> dict:  
        ...

这四个类把骨架立住后，再慢慢长 worker、projection、reflection。

---

## 十四、时间顺序怎么排

### 第 1 周

* 建库
* 跑 migrations
* 写 `TraceRecorder`
* 接一条最简单链路：用户消息 -> trace

### 第 2 周

* 写 `CandidateExtractor`
* 抽 claims / commitments
* 手工审核入库
* 做简单查询接口

### 第 3 周

* 写 `WorldFoldStore`
* 做 `supersede`
* 做 current claims 查询

### 第 4 周

* 写 `ContextCompiler`
* 接进 OpenClaw context engine plugin
* 让 agent 不再直接读长聊天历史

### 第 5 周

* 写 projection writer
* 自动生成 `MEMORY.md`
* 自动生成 daily log

### 第 6 周

* 做评测
* 修排序
* 修 commitment 召回
* 修 claim 污染

### 第 7-8 周

* 加 reflection
* 加 skill
* 做失败经验蒸馏

### 第 9-10 周

* 再决定要不要接 QMD
* 再决定要不要接外部 Markdown docs
* 再决定要不要上图谱

---

## 十五、评测怎么做

你不做评测，这系统一定慢慢漂。

### 最小评测集 1：Truth Freshness

看新真相出现时，旧真相有没有被正确 supersede。

### 最小评测集 2：Commitment Recall

新对话来了，系统会不会想起未完成事项。

### 最小评测集 3：Action Gate Integrity

未验证 claim 有没有被错误地用来做动作。

### 最小评测集 4：Context Sufficiency

固定 token 预算下，关键上下文有没有都进包。

### 最小评测集 5：Projection Consistency

`MEMORY.md` 和 DB 是否一致。

### 最小评测集 6：Reflection Gain

加入反思后，同类失败是否下降。

---

## 十六、你要给模型的抽取 prompt，也先定死

### claim extractor system prompt

你是一个记忆抽取器。你的任务不是总结一切，而是只提取可形成长期结构的内容。  
只输出 JSON。  
允许的 claim_kind: fact, preference, relation, state, hypothesis  
如果内容只是猜测，必须标记为 hypothesis，并设置 decision_grade=never_auto_act。

### commitment extractor system prompt

你是一个承诺账本抽取器。你只关心系统对未来负有责任的内容。  
只输出 JSON。  
允许的 kind: promise, task, deadline, constraint, approval_gate  
闲聊、无明确义务的愿望、模糊建议都不要抽取。

### reflection extractor system prompt

你是一个任务后反思器。你只能基于已完成任务的证据写可执行教训。  
不要写价值判断，不要写空泛建议。  
输出字段: lesson_type, summary, actionable_rule, confidence, evidence_trace_ids

---

## 十七、最容易翻车的地方

### 1. 让模型直接改 `MEMORY.md`

不要。  
先改 DB，再投影到 Markdown。

### 2. 让搜索结果直接授权动作

不要。  
搜索只能提供证据，不提供权限。

### 3. 把 hypothesis 和 fact 混起来

不要。  
它们必须分层。

### 4. 忘了“关闭 commitments”

没有 close 机制，commitments 会越来越脏。

### 5. 把 identity 当 prompt

不够。  
identity 应该进独立表，带版本。

### 6. 热路径里做太重的总结

不要。  
热路径只做 capture 和轻抽取。  
LangGraph 文档也明确把内存更新区分为 hot path 和 background 两类。[LangChain Docs](https://docs.langchain.com/oss/python/langgraph/memory?utm_source=chatgpt.com)

---

## 十八、最小上线清单

你只要满足这 8 条，就可以跑第一版：

1. traces 可写入
2. claims 可写入 / supersede
3. commitments 可创建 / 关闭
4. context compiler 可按 token 预算输出
5. OpenClaw context engine 已切到你的编译器
6. `MEMORY.md` 可自动投影
7. daily log 可自动投影
8. 有至少 30 个评测样本

---

## 十九、最简技术选型

我建议直接这样定：

* Python 3.11+
* FastAPI
* SQLAlchemy / SQLModel
* Postgres 16
* pgvector
* Alembic
* Celery 或 Arq 或者最简单的 cron + worker
* Jinja2 做 projection
* Pydantic 做 schema
* Structured Outputs 做抽取返回

不建议第一版就上：

* Kafka
* Neo4j
* Elasticsearch
* 微服务过度拆分

---

## 二十、你明天第一天的任务单

按顺序做：

1. 建 repo
2. 起 Postgres + pgvector
3. 建 `traces / entities / claims / commitments` 四张表
4. 写 `POST /traces`
5. 写一版 `claim_extractor`
6. 写一版 `commitment_extractor`
7. 写 `GET /claims/current`
8. 写 `GET /commitments/open`
9. 写 `POST /compile-context`
10. 写 OpenClaw context engine plugin，让它改成调用你的 `compile-context`
11. 写 `MEMORY.md` projection
12. 跑 10 个手工 case

---

## 最后的定论

你现在最该做的，不是“找更强的记忆插件”，而是按这个顺序把系统立起来：

**Trace -> Claims -> Commitments -> Compiler -> Projection -> Reflection**

只要你先把 **claims 的真相更新机制** 和 **commitments 的责任机制** 做出来，这个系统就已经比现在绝大多数“agent memory”更像一个真正能长期工作的 agent 了。

下一步最合适的是：我直接继续帮你把 **第 1 版 repo 骨架 + migrations + FastAPI 接口定义** 全写出来。