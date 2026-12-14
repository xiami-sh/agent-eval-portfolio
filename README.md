# Agent Evaluation & Judge Skill Platform

![Domain](https://img.shields.io/badge/Domain-Agent%20Evaluation-1F4E79?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Judge%20Skill%20%7C%20Process%20Evaluation-1F4E79?style=flat-square)
![Type](https://img.shields.io/badge/Type-Sanitized%20Case%20Study-555555?style=flat-square)

面向工具调用型 Agent 的评测、诊断与迭代平台案例。

**一句话概括**：把原本分散的题集、执行、Judge 评分和结果分析，收敛为一条可复现、可审计、可迭代的 Agent 评测流水线。

| 项目速览 | 内容 |
| --- | --- |
| 核心问题 | 如何稳定地评测工具调用型 Agent，并把评测结果转化为可执行的改进信号 |
| 核心方法 | 可复现实验编排 · 结果与过程联合评测 · Judge Skill 生命周期 · 分层证据链 |
| 关键工程 | Capture / Judge 解耦 · 持久队列 · 租约与 epoch fencing · 多机全局并发 |
| 评测数据 | 多场景覆盖（知识问答、数据分析、Web、记忆、多轮会话等）；数据分析能力题集 238 题（8 类场景、66 个附件引用）、回归题集 90 题（7 类场景） |
| 评测质量 | Judge 与人工 GT 一致率：能力题集整体 94.94%（1,857 个判分点）；回归题集 93.55%（543 个判分点） |
| 已验证记录 | 大实验恢复计算 7.27s → 0.38s；三节点 323 个任务闭环；数据库 47.06GB → 2.52GB |

> 本仓库是基于实习项目整理的脱敏技术案例。专有源代码、内部数据、服务地址和模型配置均未公开；文档中的架构图和示例经过重新抽象。

## 目录

- [项目背景](#项目背景)
- [我的工作](#我的工作)
- [我关注的问题](#我关注的问题)
- [系统概览](#系统概览)
- [核心能力](#核心能力)
  - [1. 可复现的实验编排](#1-可复现的实验编排)
  - [2. 结果与过程联合评测](#2-结果与过程联合评测)
  - [3. Judge Skill 生命周期](#3-judge-skill-生命周期)
  - [4. 长任务的可靠执行](#4-长任务的可靠执行)
  - [5. 分层证据与可审计结果](#5-分层证据与可审计结果)
- [判官技能 Judge Skills](#判官技能-judge-skills)
- [评测方法与数据建设](#评测方法与数据建设)
- [已验证的工程数据](#已验证的工程数据)
- [为什么它与 Agent 算法相关](#为什么它与-agent-算法相关)
- [如何量化项目成果](#如何量化项目成果)
- [仓库结构](#仓库结构)
- [文档导航](#文档导航)
- [边界说明](#边界说明)

## 项目背景

Agent 评测通常散落在题集脚本、批量执行、模型打分和结果分析等多个环节。实验依赖人工串联，配置难以复现，失败任务也缺少统一的恢复机制。Judge 的规则如果只存在于提示词中，还会带来版本不可追踪、评分漂移和迭代结果不可比较等问题。

该项目将这些环节组织为一条可复现的实验流水线，使用户能够从同一入口选择题集、运行配置与 Judge 版本，启动批量评测并查看诊断结果。

## 我的工作

以下是我在实习中主要参与和负责的工作（案例经过脱敏与重新抽象）：

- **评测流程整合**：把题集管理、实验配置、批量执行、Judge 评分、人工复核与结果分析收敛为一键实验入口。
- **Judge 评分体系**：参与九轴原子评分与 delivery / citation / behavior / sources 四组证据隔离；Judge 输出 `pass / partial / fail / unknown` 原子结论，由程序按冻结权重聚合，支持 Gold 对照、重判与 Judge Skill 版本管理。
- **评测数据建设**：参与多场景评测数据建设（知识问答、数据分析、Web、记忆、多轮会话等）；其中数据分析能力题集 238 题（8 类场景、66 个附件引用）与回归题集 90 题（7 类场景），统一 Query/GT 清洗、附件匹配、manifest 生成与 ZIP 校验流程。
- **多版本回归与退化归因**：支持两个候选版本在同一冻结用例集上的回归测试，输出指标差异、失败样例与版本基线；沿退化样本做固定 commit、GT 与 Judge 配置的 A/B 小范围复测。
- **可复现与可靠执行**：基于 DatasetVersion 冻结题面、GT、附件与 Judge 配置；被测 Agent 按完整 commit 构建并记录源码/环境指纹；通过持久队列、租约/epoch fencing 与全局并发实现多机任务领取与恢复。

## 我关注的问题

- **一键实验**：把题集管理、Agent 执行、评分和分析整合为统一工作流。
- **过程诊断**：同时评估最终答案和工具调用轨迹，定位失败发生在哪一步。
- **Judge 工程化**：将评分规则做成可版本化、校准、认证、发布和回滚的 Judge Skill。
- **稳定执行**：用持久化任务、租约、心跳和重试支持长时间批量运行。
- **结果可复现**：固定题集、代码提交、运行环境、候选模型、Judge 和评分配置的版本，并保留证据链。

## 系统概览

```mermaid
flowchart TB
    subgraph UI["交互层"]
        U["Experiment UI / API"]
    end

    subgraph Control["控制面"]
        O["Experiment Orchestrator"]
        D[("Versioned Dataset & Run Specs")]
        RR["Runtime Registry & Build Cache"]
    end

    subgraph Execution["执行面"]
        CQ["Capture Queue"]
        W["Multi-node Agent Runtime Workers"]
        G[("Generations")]
        E[("Immutable Evidence & Artifacts")]
    end

    subgraph Evaluation["评估面"]
        JQ["Judge Queue"]
        J["Scoped LLM / Agentic Judges"]
        DM["Deterministic Metrics"]
        R[("Atomic Judgments")]
    end

    subgraph Analysis["分析面"]
        P[("Result Projections")]
        V["Analysis & Comparison"]
    end

    U --> O
    O --> D
    O --> RR
    O --> CQ
    RR --> W
    CQ --> W
    W --> G
    W --> E
    G --> JQ
    E --> J
    JQ --> J
    JQ --> DM
    J --> R
    DM --> R
    R --> P
    P --> V

    classDef ui fill:#EAF4FF,stroke:#1F4E79,stroke-width:1.5px,color:#0B2545;
    classDef control fill:#1F4E79,stroke:#163A5A,stroke-width:1.5px,color:#FFFFFF;
    classDef exec fill:#E8F3FF,stroke:#2F6FA3,stroke-width:1.5px,color:#0B2545;
    classDef eval fill:#FFF4E5,stroke:#B26A00,stroke-width:1.5px,color:#5A3600;
    classDef data fill:#F3F6FA,stroke:#6B8FB5,stroke-width:1.2px,color:#0B2545;
    classDef analysis fill:#EAF7F1,stroke:#2E7D5B,stroke-width:1.5px,color:#123D2C;

    class U ui;
    class O,RR control;
    class D data;
    class CQ,W,G,E exec;
    class JQ,J,DM,R eval;
    class P,V analysis;

    style UI fill:#F7FAFD,stroke:#B8CCE0,stroke-width:1px,color:#0B2545
    style Control fill:#F7FAFD,stroke:#B8CCE0,stroke-width:1px,color:#0B2545
    style Execution fill:#F7FAFD,stroke:#B8CCE0,stroke-width:1px,color:#0B2545
    style Evaluation fill:#F7FAFD,stroke:#B8CCE0,stroke-width:1px,color:#0B2545
    style Analysis fill:#F7FAFD,stroke:#B8CCE0,stroke-width:1px,color:#0B2545
    linkStyle default stroke:#6B8FB5,stroke-width:1.5px;
```

执行阶段和评分阶段解耦：Agent Runtime 负责生成答案与轨迹，Judge Worker 异步消费已完成的 Generation。这样可以独立扩缩容、重跑评分，并避免评分故障阻塞生成任务。

## 核心能力

### 1. 可复现的实验编排

一次 Eval Run 固定以下信息：

- Dataset Spec：题目、场景协议、数据版本和采样范围
- Runner Spec：候选 Agent、完整代码提交、工具环境、并发和超时配置
- Judge Profile：Judge Skill 版本、评分轴和聚合规则
- Execution Metadata：源码与环境指纹、构建产物、时间、重试记录和运行状态

候选 Agent 与 Judge 使用相互独立的运行环境。源码提交、依赖环境和构建产物都具有稳定指纹，同一 Run 不会因分支更新或机器差异悄然改变执行内容。

### 2. 结果与过程联合评测

除最终答案质量外，系统还可以从执行轨迹中计算：

- 任务进度与关键步骤完成率
- 工具选择、参数和调用顺序的正确性
- 虚构工具调用率与无关动作比例
- 对环境造成的非预期影响
- `pass@k`、`pass^k`、有效产出率等稳定性指标

LLM Judge 负责需要语义理解的原子判断；可确定计算的指标由程序完成，再通过显式规则聚合，减少让模型同时理解规则、计算分数和输出格式造成的不稳定。

评分按证据范围拆成四组：交付质量、引用与时效、行为过程、来源合规。九类原子轴覆盖答案要点、子问题、格式、来源要求、时效、工具、顺序、Skill 使用和来源范围。每组 Judge 只读取完成判断所需的最小证据，降低无关上下文和被评答案干扰评分规则的风险。

### 3. Judge Skill 生命周期

```mermaid
flowchart LR
    D["Draft / Fork"] --> L["Lint & Schema Check"]
    L --> V["Immutable Version + Content Hash"]
    V --> G["Gold Calibration"]
    G --> B["Blind Holdout Evaluation"]
    B --> Q{"Release Gate"}
    Q -->|pass| P["Certified Release"]
    Q -->|fail| D
    P --> E["Bind to Eval Runs"]
    E --> H["Human Corrections / Bad Cases"]
    H --> F["Feedback Distill"]
    F --> D

    classDef step fill:#EAF4FF,stroke:#1F4E79,stroke-width:1.5px,color:#0B2545;
    classDef gate fill:#FFF4E5,stroke:#B26A00,stroke-width:1.5px,color:#5A3600;
    classDef release fill:#EAF7F1,stroke:#2E7D5B,stroke-width:1.5px,color:#123D2C;
    classDef loop fill:#F3F6FA,stroke:#6B8FB5,stroke-width:1.2px,color:#0B2545;

    class D,L,V,G,B step;
    class Q gate;
    class P,E release;
    class H,F loop;
    linkStyle default stroke:#6B8FB5,stroke-width:1.5px;
```

每个 Skill 同时包含自然语言评分标准和结构化检查项。发布版本不可原地修改，实验记录引用确定的版本和内容哈希，支持审计、回滚和公平对比。

### 4. 长任务的可靠执行

批量评测并不是一次 HTTP 请求能够可靠承载的工作。平台把任务状态写入持久化存储，并通过以下机制处理进程退出、超时与瞬时故障：

- Worker 租约和心跳
- 有界重试与错误分类
- 失联任务回收
- 租约令牌、执行 epoch 和状态版本 fencing
- 数据库原子抢占与全局并发控制
- Capture 与 Judge 独立扩缩容

### 5. 分层证据与可审计结果

最终答案、原生产物、Agent 轨迹、事件轨迹和 Judge 读取记录分别存储。大对象以内容哈希寻址并校验大小与摘要，元数据层保存不可变引用；分析页读取持久化结果投影，无需每次重新扫描完整执行证据。

这种设计可以回答三个问题：候选 Agent 实际交付了什么、Judge 判断时看到了什么、汇总分数由哪些原子结论聚合而来。

## 判官技能 Judge Skills

仓库内置了四类可独立版本化、按场景复用的判官技能（均为脱敏规则示例，完整内容见 `skills/`）：

| 判官技能 | 适用场景 | 判定方式 | 输出 |
| --- | --- | --- | --- |
| [数据分析 V2 独立 GT 判官](skills/data-analysis-v2-judge/SKILL.md) | 数据分析 V2 | 逐条 GT 核对业务语义、数值与交付完整性，数值容差按参考精度 | 通过 / 不通过 |
| [Memory 判官](skills/memory-judge/SKILL.md) | mem_gen / mem_use / e2e | 逐条 `memory_points` 核验实际证据；区分 `counted` 与不适用 | 满足 / 不满足 |
| [Grouped Rubric 九轴判官](skills/grouped-rubric/SKILL.md) | 知识问答、数据分析、Web、会话 | 答案要点、子问题、格式、引用、时效、工具、顺序、Skill、来源九轴 | `pass / partial / fail / unknown` |
| [Doc Authoring 判官](skills/doc-authoring-judge/SKILL.md) | 文档写作 / 交付质量 | 静态检查项与题面派生检查项，区分 `yes / no / na` | `yes / no / na` |

这些判官技能共享同一套评测协议：只用冻结材料与可核验证据判断，不把计划、模型自述或候选列表当成执行结果；原子 verdict 交给平台程序按冻结权重聚合，判官本身不提交轴分或总分。

## 评测方法与数据建设

评测不只给出一个总分，而是由“数据 → 协议 → 判断 → 聚合 → 回归”构成的可追溯链路：

- **多场景覆盖**：平台覆盖知识问答、数据分析、Web、记忆与多轮会话等场景；不同场景保留各自的 GT 契约与评分器，例如数据分析 V2 支持 `llm / codex / human` 三类 checker，记忆评测覆盖 notes / mem-gen / mem-use / e2e。
- **能力题集**：以数据分析题集为例，共 238 道题，覆盖 8 类场景（data_query、badcase、search_and_query、data_processing_and_exploration_attribution、data_annotation、multimodal、data_dev、open_source_question_set），含 66 个附件引用。
- **回归题集**：以数据分析题集为例，共 90 道题，覆盖 7 类场景，含 11 个附件引用，用于版本迭代与准出回归。
- **数据清洗**：统一处理外层引号/转义、Query 编号换行、GT 拆分、代码型 GT 换行、附件去重、manifest 与 ZIP 校验。
- **评分协议**：九轴原子评分 + delivery / citation / behavior / sources 四组证据隔离；Judge 输出 `pass / partial / fail / unknown`，程序按冻结权重聚合。
- **回归与归因**：同一冻结用例集对比两个候选版本，输出指标差异、失败样例与版本基线；沿退化样本做固定 commit / GT / Judge 的 A/B 复测。
- **人机一致率**：Judge 与人工 GT 按判分点统计，能力题集整体一致率 94.94%，回归题集整体一致率 93.55%。

完整细节见 [评测方法与数据建设](docs/evaluation-methodology.md)。

## 已验证的工程数据

以下数字来自固定验收环境中的工程记录，用于说明优化效果和验证规模，不代表所有题集、模型与机器配置下的通用性能：

| 场景 | 记录结果 | 说明 |
| --- | --- | --- |
| 大规模 Run 恢复计算 | `7.27 s → 0.38 s`，约降低 `94.8%` | 将逐条快照校验改为一次批量校验；校验次数 `466 → 1` |
| 三节点调度验证 | 一轮完成 `323` 个 Capture 与 Judge 任务 | 三个节点均参与；同时发现 `8` 处遥测缺口，因此不表述为“零故障”或“100% 稳定” |
| 证据存储治理 | 数据库占用 `47.06 GB → 2.52 GB` | 将大体量正文迁移到内容寻址对象存储，并完成数据库空间回收 |

### Judge 与人工 GT 一致率

按判分点统计当前 Judge 与人工 GT 的一致情况：

| 题集 | GT 类型 | 判分点总数 | 不一致数 | 不一致率 | 人机一致率 |
| --- | --- | ---: | ---: | ---: | ---: |
| 能力题集 | 必要 GT | 1,420 | 94 | 6.62% | 93.38% |
| 能力题集 | bonus GT | 437 | 0 | 0.00% | 100.00% |
| 能力题集 | 整体 | 1,857 | 94 | 5.06% | 94.94% |
| 回归题集 | 必要 GT | 445 | 35 | 7.87% | 92.13% |
| 回归题集 | bonus GT | 98 | 0 | 0.00% | 100.00% |
| 回归题集 | 整体 | 543 | 35 | 6.45% | 93.55% |

人机一致率按判分点统计，来自当前 Judge 版本与人工 GT 的对照；人工操作时间、有效吞吐等指标仍应从同配置的对照实验中补齐。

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

## 仓库结构

```text
agent-eval-portfolio/
├── README.md
├── docs/
│   ├── architecture.md           # 系统架构与领域模型
│   ├── judge-skill-lifecycle.md  # Judge 执行、校准与迭代闭环
│   ├── evaluation-methodology.md # 题集建设、评分协议与多版本回归
│   └── evidence-and-metrics.md   # 证据分层、性能记录与指标口径
└── skills/
    ├── data-analysis-v2-judge/SKILL.md
    ├── memory-judge/SKILL.md
    ├── grouped-rubric/SKILL.md
    └── doc-authoring-judge/SKILL.md
```

## 文档导航

- [系统架构](docs/architecture.md)：领域模型、任务状态、可靠性设计和证据链
- [Judge Skill 方法](docs/judge-skill-lifecycle.md)：评分执行、校准认证和数据闭环
- [Grouped Rubric 九轴判官](skills/grouped-rubric/SKILL.md)：九轴评分标准与 pass/partial/fail/unknown 规则
- [数据分析 V2 GT 判官](skills/data-analysis-v2-judge/SKILL.md)：逐条 GT 的二元判定标准
- [Memory 判官](skills/memory-judge/SKILL.md)：mem_gen / mem_use / e2e 判定标准
- [Doc Authoring 判官](skills/doc-authoring-judge/SKILL.md)：文档交付质量的 yes/no/na 判定标准
- [评测方法与数据建设](docs/evaluation-methodology.md)：能力/回归题集、九轴评分协议与多版本回归
- [证据与指标](docs/evidence-and-metrics.md)：证据分层、性能记录和指标使用边界

## 边界说明

本仓库用于呈现架构思考和工程方法，不提供原项目的可运行副本，也不包含任何真实业务题目、用户数据、内部依赖或访问凭据。

---

作者：[xiami-sh](https://github.com/xiami-sh)
