# Judge Skill：从评分提示词到可治理的评测资产

## 1. 为什么需要 Judge Skill

把一段评分提示词直接写进脚本，适合快速验证，但难以支持长期迭代：规则变化没有清晰版本，模型输出不稳定，历史分数无法解释，人工修正也难以沉淀。

Judge Skill 将评分能力定义为一个可管理资产。它描述“检查什么、需要哪些证据、如何判定以及如何聚合”，并带有完整的版本和认证信息。

## 2. Skill 的组成

一个 Skill 可以包含：

| 组成 | 作用 |
| --- | --- |
| Scope | 定义适用的任务类型和不适用边界 |
| Rubric | 给出自然语言评价标准和正反例 |
| Checks | 把复杂标准拆成原子检查项 |
| Evidence Policy | 规定每个结论允许引用哪些输入证据 |
| Output Schema | 约束 verdict、reason、evidence 和 confidence |
| Aggregation | 将原子结论转换为分数或失败类别 |
| Metadata | 作者角色、来源版本、内容哈希和认证状态 |

示意定义：

```yaml
name: tool-use-correctness
version: 3
scope: tool-using-agent
checks:
  - id: correct_tool
    type: deterministic
    weight: 0.30
  - id: argument_semantics
    type: llm_judge
    weight: 0.35
    evidence: [task, tool_schema, tool_call]
  - id: outcome_supported
    type: llm_judge
    weight: 0.35
    evidence: [task, trace, final_answer]
output_schema: atomic_verdict_v1
aggregation: weighted_required_checks_v1
```

该示例仅说明抽象结构，不对应任何内部配置。

完整判官技能示例见：[Grouped Rubric 九轴判官](../skills/grouped-rubric/SKILL.md)、[数据分析 V2 GT 判官](../skills/data-analysis-v2-judge/SKILL.md)、[Memory 判官](../skills/memory-judge/SKILL.md)、[Doc Authoring 判官](../skills/doc-authoring-judge/SKILL.md)。

## 3. 评分原则

### 原子化判断

复杂问题应拆成尽量独立的检查项，例如：

- 是否选择了允许且合适的工具
- 参数是否满足任务语义和工具约束
- 调用顺序是否符合依赖关系
- 最终结论是否受到执行结果支持

原子化便于定位错误，也便于分别测量每项检查的 Judge 质量。

### 证据约束

Judge 的每个结论都应引用可定位的输入证据。缺少必要证据时返回“不可判定”，不让模型用常识补全不存在的执行事实。

### 判断与计算分离

LLM 输出结构化的原子 verdict，程序负责类型校验、权重计算、必选项规则和最终聚合。这会减少算术错误，并使聚合逻辑能够独立测试和回放。

## 4. 版本发布流程

```mermaid
flowchart TB
    D[Draft] --> L[Static Lint]
    L --> T[Development Tests]
    T --> C[Gold Calibration]
    C --> B[Blind Holdout Evaluation]
    B --> R{Release Gate}
    R -->|pass| P[Certified and Published]
    R -->|fail| D
    P --> M[Production Monitoring]
    M --> X[Correction Set]
    X --> D
```

### Draft 与 Lint

在调用模型前检查引用字段、输出 schema、检查项 ID、权重、聚合函数和内容哈希。静态校验能够提前发现低成本错误。

### Gold Calibration

由人工对代表性样本给出 Gold 标签和理由，用于测量 Judge 与人工标准的一致性。校准集应覆盖通过样本、典型失败、边界案例和证据不足案例。

### Blind Holdout

开发过程中使用的失败案例不能同时充当最终认证数据。认证应在隔离样本上完成，避免反复调整规则后只记住已知案例。

### 发布与回滚

通过门槛后发布不可变版本。Eval Run 绑定明确版本；如线上发现问题，回滚 Profile 的版本引用，不修改已发布内容。

## 5. 按证据范围拆分 Judge

单个 Judge 同时读取答案、全部轨迹、来源与规则，容易产生上下文干扰，也会扩大成本和攻击面。平台把评分轴按所需证据分成四组：

| Judge 组 | 原子评分轴 | 允许读取的主要证据 |
| --- | --- | --- |
| 交付质量 | 答案要点、必答子问题、格式约束 | 题目、最终答案、原生产物 |
| 引用与时效 | 来源要求、信息时效 | 最终答案、引用、必要的 Agent 轨迹 |
| 行为过程 | 工具选择、调用顺序、Skill 使用 | Agent 轨迹与工具事件 |
| 来源合规 | 实际访问的来源范围 | Agent 轨迹与事件轨迹 |

四组 Judge 共享统一的结构化 verdict 协议与执行入口，但分别获得最小必要证据。确定性检查优先运行；需要跨证据推理时，再通过受控工具读取明确授权的对象。最终结果由代码按 `pass / partial / fail / unknown` 进行确定性聚合。

模型调用通过 OpenAI-compatible API 完成，具体供应商与模型名称由部署配置决定。仅从代码接口不能推断线上固定使用某个 GPT 型号，也不应作此声明。

这里的隔离边界是工具白名单、对象作用域和读取审计。它能够限制 Judge 可见的数据，但不等同于操作系统或容器级安全隔离。

## 6. Judge 质量指标

| 指标 | 用途 |
| --- | --- |
| Accuracy / Macro F1 | 衡量总体判断与 Gold 的一致性，关注类别不平衡 |
| False Positive Rate | 观察正确结果被误判的比例 |
| False Negative Rate | 观察真实失败被漏判的比例 |
| Abstention Rate | 衡量证据不足时拒绝判断的频率 |
| Self-consistency | 同一样本重复评分的一致程度 |
| Pairwise Agreement | 不同 Judge 或不同版本之间的一致程度 |
| Calibration Error | 判断置信度是否对应真实正确率 |

不同评分轴的错误成本不同，应分别设定门槛。例如安全或副作用检查通常更关注漏判，开放式质量检查则需要兼顾误判与漏判。

## 7. 人机协同的数据闭环

```mermaid
flowchart LR
    J[Judge Results] --> S[Disagreement Sampling]
    S --> H[Human Review]
    H --> G[Gold Correction]
    G --> E[Error Analysis]
    E --> N[New Skill Candidate]
    N --> Q[Blind Qualification]
    Q --> J
```

人工不需要重审所有样本，可以优先处理：

- Judge 之间结论不一致的样本
- 低置信度或证据不足的样本
- 新任务分布中的代表性样本
- 对总分影响较大的边界案例
- 线上申诉或回归失败样本

经过审核的修正可以进入 Gold 集或训练集。数据来源和用途必须标记清楚，避免认证集泄漏到 Skill 调优过程。

## 8. 蒸馏与成本控制

对于高频、边界清晰的评分轴，可以用高质量 Judge 和人工复核数据训练或提示较小模型，再在隔离集上比较质量、延迟和成本。是否替换原 Judge 取决于完整的 Pareto 对比，而不是仅看单次调用价格。

常见优化顺序：

1. 将能程序判断的规则移出 LLM。
2. 缩小每个 Judge 的上下文，只提供必要证据。
3. 对相同 Generation、Skill 和模型配置使用内容寻址缓存。
4. 将多个独立评分轴按延迟和资源需求并行执行。
5. 对稳定评分轴评估小模型蒸馏，并保留抽样复核。

## 9. 主要风险与控制

| 风险 | 控制方式 |
| --- | --- |
| Judge 偏好特定表达风格 | 增加语义等价样本与对抗改写 |
| 被评答案诱导 Judge | 隔离系统规则、限制证据范围、检测提示注入 |
| 版本升级导致分数漂移 | 版本冻结、重放基准集、同时报告新旧版本 |
| Gold 标签本身不一致 | 双人标注、仲裁、记录标签依据 |
| 训练与认证数据泄漏 | 数据分层、血缘记录、隔离 holdout |
| 成本随评分轴线性增长 | 原子规则程序化、缓存、分层 Judge 与批处理 |

## 10. 对 Agent 研发的价值

Judge Skill 把模糊的“模型表现不好”转成可统计的失败类型。研发者可以按工具选择、参数生成、计划执行、事实支撑等维度比较策略，并把真实失败持续转化为回归测试。评分器本身也成为可评测、可迭代的模型组件。
