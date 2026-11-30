# Agent Evaluation and Judge Skill Platform

面向工具调用型 Agent 的评测、诊断与迭代平台案例。

> 本仓库是基于实习项目整理的脱敏技术案例。专有源代码、内部数据、服务地址和模型配置均未公开；文档中的架构图和示例经过重新抽象。

## 项目背景

Agent 评测通常散落在题集脚本、批量执行、模型打分和结果分析等多个环节。实验依赖人工串联，配置难以复现，失败任务也缺少统一的恢复机制。Judge 的规则如果只存在于提示词中，还会带来版本不可追踪、评分漂移和迭代结果不可比较等问题。

该项目将这些环节组织为一条可复现的实验流水线，使用户能够从同一入口选择题集、运行配置与 Judge 版本，启动批量评测并查看诊断结果。

## 我关注的问题

- **一键实验**：把题集管理、Agent 执行、评分和分析整合为统一工作流。
- **过程诊断**：同时评估最终答案和工具调用轨迹，定位失败发生在哪一步。
- **Judge 工程化**：将评分规则做成可版本化、校准、认证、发布和回滚的 Judge Skill。
- **稳定执行**：用持久化任务、租约、心跳和重试支持长时间批量运行。
- **结果可复现**：固定题集、运行环境、候选模型、Judge 和评分配置的版本，并保留证据链。

## 系统概览

```mermaid
flowchart LR
    U[Experiment UI / API] --> O[Experiment Orchestrator]
    O --> D[(Dataset and Run Specs)]
    O --> CQ[Capture Queue]
    CQ --> A[Agent Runtime Workers]
    A --> G[(Generations and Traces)]
    G --> JQ[Judge Queue]
    JQ --> LJ[LLM Judges]
    JQ --> DM[Deterministic Metrics]
    LJ --> R[(Judgments and Evidence)]
    DM --> R
    R --> V[Analysis and Comparison]
```

执行阶段和评分阶段解耦：Agent Runtime 负责生成答案与轨迹，Judge Worker 异步消费已完成的 Generation。这样可以独立扩缩容、重跑评分，并避免评分故障阻塞生成任务。

## 核心能力

### 1. 可复现的实验编排

一次 Eval Run 固定以下信息：

- Dataset Spec：题目、场景协议、数据版本和采样范围
- Runner Spec：候选 Agent、工具环境、并发和超时配置
- Judge Profile：Judge Skill 版本、评分轴和聚合规则
- Execution Metadata：代码版本、时间、重试记录和运行状态

### 2. 结果与过程联合评测

除最终答案质量外，系统还可以从执行轨迹中计算：

- 任务进度与关键步骤完成率
- 工具选择、参数和调用顺序的正确性
- 虚构工具调用率与无关动作比例
- 对环境造成的非预期影响
- `pass@k`、`pass^k`、有效产出率等稳定性指标

LLM Judge 负责需要语义理解的原子判断；可确定计算的指标由程序完成，再通过显式规则聚合，减少让模型同时理解规则、计算分数和输出格式造成的不稳定。

### 3. Judge Skill 生命周期

```mermaid
flowchart LR
    A[Draft or Fork] --> B[Lint and Schema Check]
    B --> C[Immutable Version and Content Hash]
    C --> D[Gold Calibration]
    D --> E[Consistency and Blind Evaluation]
    E --> F[Certified Release]
    F --> G[Bind to Eval Runs]
    G --> H[Human Corrections and Bad Cases]
    H --> I[Distill Next Candidate]
    I --> B
```

每个 Skill 同时包含自然语言评分标准和结构化检查项。发布版本不可原地修改，实验记录引用确定的版本和内容哈希，支持审计、回滚和公平对比。

### 4. 长任务的可靠执行

批量评测并不是一次 HTTP 请求能够可靠承载的工作。平台把任务状态写入持久化存储，并通过以下机制处理进程退出、超时与瞬时故障：

- Worker 租约和心跳
- 有界重试与错误分类
- 失联任务回收
- 幂等状态迁移
- Capture 与 Judge 独立并发控制

## 为什么它与 Agent 算法相关

平台不仅回答“模型得了多少分”，还建立了从失败轨迹到算法改进的反馈路径：

1. 用结果指标发现能力退化。
2. 用过程指标定位工具选择、参数生成、规划或执行问题。
3. 从线上失败样本构造新的评测题目。
4. 用人工校准数据评估 Judge 的可靠性。
5. 将有效修正沉淀为新版本 Judge Skill，并在隔离测试集上验证。

这条闭环可用于比较 Agent 策略、定位长程任务瓶颈，以及验证提示词、工具协议、上下文管理和模型版本的改动。

## 如何量化项目成果

项目效果应从效率、吞吐和质量三个维度测量。当前仓库不填写未经验证的数字，建议从实验日志中补齐以下指标：

| 维度 | 指标 | 计算方式 |
| --- | --- | --- |
| 人效 | 单次评测人工操作时间 | 从创建实验到获得报告所需的人工活跃时间 |
| 交付周期 | 端到端耗时 | 创建 Run 到全部评分完成的墙钟时间 |
| 吞吐 | 有效 Generation / 小时 | 成功且证据完整的 Generation 数 ÷ 运行小时 |
| 稳定性 | 无人工干预完成率 | 无需手工重启或补数据的 Run 数 ÷ Run 总数 |
| 恢复能力 | 故障自动恢复率 | 自动恢复的可重试任务数 ÷ 可重试失败任务数 |
| Judge 质量 | 与 Gold 一致率 | Judge 与人工 Gold 标签一致的样本数 ÷ 校准样本数 |

量化时应同时记录题集规模、并发、模型、超时和重试策略，避免把不同实验条件下的数字直接比较。

## 文档导航

- [系统架构](docs/architecture.md)：领域模型、任务状态、可靠性设计和证据链
- [Judge Skill 方法](docs/judge-skill-lifecycle.md)：评分执行、校准认证和数据闭环
- [简历与面试材料](docs/resume-material.md)：项目描述、可选 bullet、量化表和讲述框架

## 边界说明

本仓库用于呈现架构思考和工程方法，不提供原项目的可运行副本，也不包含任何真实业务题目、用户数据、内部依赖或访问凭据。
