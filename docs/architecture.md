# 系统架构

## 1. 设计目标

平台服务于长时间、批量、可比较的 Agent 实验。设计时需要同时解决四类问题：

1. **协议差异**：不同题集对输入、工具环境、终止条件和产物格式有不同要求。
2. **运行可靠性**：Agent 任务可能持续数分钟，期间会遇到进程退出、模型限流或工具故障。
3. **评分可信度**：LLM Judge 本身存在随机性、偏差和版本漂移。
4. **实验可追溯性**：结果必须能够回到确定的题目、运行配置、Judge 版本和原始证据。

## 2. 领域模型

```mermaid
erDiagram
    QUESTION_SET ||--o{ EVAL_RUN : selected_by
    EVAL_RUN ||--o{ GENERATION : produces
    GENERATION ||--o{ JUDGMENT : receives
    DATASET_SPEC ||--o{ EVAL_RUN : configures
    RUNNER_SPEC ||--o{ EVAL_RUN : executes
    JUDGE_PROFILE ||--o{ JUDGMENT : configures
    JUDGE_SKILL_VERSION ||--o{ JUDGE_PROFILE : included_in

    EVAL_RUN {
      string run_id
      string status
      string dataset_version
      string runner_version
      string judge_profile_version
    }
    GENERATION {
      string generation_id
      string answer_artifact
      string trace_artifact
      string execution_status
    }
    JUDGMENT {
      string judgment_id
      string skill_version
      string verdict
      string evidence
    }
```

核心关系是 `Question Set → Eval Run → Generation → Judgment`：

- **Question Set** 表示可复用的题目集合。
- **Eval Run** 是一次冻结配置后的实验。
- **Generation** 是一个候选 Agent 对一道题的一次执行，包括答案、轨迹与运行元数据。
- **Judgment** 是某个 Judge Profile 对一个 Generation 的评分结果，可以独立重算。

Dataset Spec、Runner Spec 和 Judge Profile 是三个扩展点。新增场景通常通过实现相应适配器完成，无需修改编排内核。

## 3. 分层与数据流

```mermaid
flowchart TB
    subgraph Control[Control Plane]
      UI[Web UI]
      API[Experiment API]
      ORCH[Run Orchestrator]
      META[(Metadata Store)]
    end

    subgraph Execution[Execution Plane]
      CQ[Capture Queue]
      CW[Agent Runtime Workers]
      STORE[(Artifact Store)]
      JQ[Judge Queue]
      JW[Judge Workers]
    end

    subgraph Evaluation[Evaluation Plane]
      SK[Judge Skill Registry]
      GOLD[Gold Calibration Set]
      AGG[Metric Aggregator]
      REPORT[Analysis and Reports]
    end

    UI --> API --> ORCH
    ORCH <--> META
    ORCH --> CQ --> CW
    CW --> STORE
    CW --> JQ --> JW
    SK --> JW
    GOLD --> JW
    JW --> META
    META --> AGG --> REPORT
    STORE --> REPORT
```

### Control Plane

负责创建实验、校验配置、维护状态和提供查询接口。它不在请求进程中直接执行长任务。

### Execution Plane

Capture Worker 启动 Agent Runtime，收集最终答案、事件轨迹、工具调用和运行日志。Judge Worker 在 Generation 完成后执行语义评分和确定性指标计算。

### Evaluation Plane

维护 Judge Skill、Gold 数据、聚合规则和统计分析。通过独立的 Profile 将多个评分轴组合成一个评测方案。

## 4. 任务状态机

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Leased: worker claims task
    Leased --> Running: execution starts
    Running --> Succeeded: artifacts committed
    Running --> RetryableFailed: transient failure
    RetryableFailed --> Pending: retry budget remains
    Leased --> Pending: lease expires
    Running --> TerminalFailed: permanent failure or budget exhausted
    Succeeded --> [*]
    TerminalFailed --> [*]
```

一次状态迁移应在数据库事务中完成。Worker 领取任务时写入租约和执行标识，运行期间持续续租；如果心跳停止，调度器可以把任务重新放回队列。产物提交使用稳定的幂等键，避免超时重试生成重复记录。

## 5. Capture 与 Judge 解耦

两类工作负载有不同的资源和失败特征：

| 特性 | Capture | Judge |
| --- | --- | --- |
| 主要职责 | 运行候选 Agent、采集答案与轨迹 | 对既有 Generation 评分 |
| 常见瓶颈 | 工具环境、上下文长度、长尾任务 | 模型调用、评分轴数量 |
| 重跑代价 | 较高，可能改变候选输出 | 较低，可复用冻结的 Generation |
| 扩缩容依据 | 待执行题目数和运行时长 | 已完成 Generation 数和 Judge 数 |

解耦后，可以在不重新运行 Agent 的情况下升级 Judge、比较不同 Skill 版本或修复聚合逻辑。生成吞吐与评分吞吐也可以分别限流。

## 6. 评测执行路径

一个 Judgment 的推荐执行顺序如下：

1. 加载冻结的 Generation、题目上下文和 Skill 版本。
2. 验证证据是否完整，并标记不可评分样本。
3. 执行确定性检查，例如工具名、参数结构和调用序列匹配。
4. 将需要语义理解的原子检查交给 LLM Judge。
5. 校验 Judge 输出结构，将每个结论绑定到具体证据。
6. 用程序化规则聚合检查结果，生成评分和失败标签。
7. 持久化 Judge 请求元数据、Skill 哈希、结果与证据引用。

这种拆分让 LLM 负责语义判断，让代码负责可重复计算，并支持对单个评分轴做回放和误差分析。

## 7. 可复现性与证据链

每个报告中的分数都应能追溯到以下信息：

- 题目 ID、题集版本和采样配置
- 候选 Agent 与工具协议版本
- 答案、轨迹和关键运行日志的不可变引用
- Judge Skill 版本与内容哈希
- Judge 模型、推理参数和请求时间
- 原子检查结果、引用证据和聚合规则版本
- 重试次数、异常类型和人工修正记录

当 Judge 或聚合规则更新时，新结果作为新的 Judgment 写入，不覆盖旧结果。这样可以区分“Agent 能力变化”和“评分器变化”。

## 8. 从线上失败到离线题集

```mermaid
flowchart LR
    S[Session Sampling] --> F[Failure Detection]
    F --> R[De-identification and Rewrite]
    R --> Q[Candidate Questions]
    Q --> H[Human Review]
    H --> V[Versioned Question Set]
    V --> E[Regression Evaluation]
    E --> A[Agent or Judge Improvement]
```

该链路把真实失败模式转成可重复的离线任务。进入题集前需要去除身份信息和业务数据，补齐可执行环境，并保留失败类别而非原始敏感内容。

## 9. 统计比较

单一平均分容易掩盖题目差异和随机波动。模型或策略对比可使用：

- 按题目配对的差值，控制题目难度差异
- Cluster Bootstrap 置信区间，处理同一题目的多次采样相关性
- `pass@k` 衡量多次尝试中至少一次成功的能力
- `pass^k` 衡量连续多次均成功的稳定性
- Pareto 分析同时观察质量、成本和延迟

报告应展示样本量、置信区间和实验配置，而不只给出一个汇总分数。

## 10. 主要设计取舍

- **持久化队列增加了状态复杂度**，但为长任务提供了恢复、审计和容量控制能力。
- **版本不可变会产生更多记录**，但能保证历史实验可解释并支持准确回滚。
- **LLM Judge 能覆盖开放式语义标准**，同时必须用 Gold 数据、结构校验和证据约束控制偏差。
- **过程指标需要更完整的轨迹**，会增加存储和采集成本，但能把失败定位到可改进的 Agent 组件。
