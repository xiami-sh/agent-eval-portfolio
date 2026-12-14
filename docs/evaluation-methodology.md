# 评测方法与数据建设：从题集到可解释分数

这份文档说明评测数据如何构建、评分协议如何设计，以及两个候选版本之间如何做回归与退化归因。目标是让每个分数都能回答三个问题：**评了什么、依据什么证据、为什么得到这个结论**。

## 1. 设计原则

1. **结果与过程分开评**：最终答案质量、工具调用行为和交付物完整性分别判断，避免用“过程看起来对”替代“结果真的完成”。
2. **原子判断、程序聚合**：Judge 只负责需要语义理解的原子检查，权重、必选规则和总分由程序按冻结契约计算。
3. **证据权限最小化**：不同评分轴只能读取完成判断所需的材料，降低无关上下文和轨迹泄漏造成的评分污染。
4. **可复现**：题面、GT、附件、Judge 配置和被测 Agent 版本在实验启动时冻结。
5. **可迭代**：人工修正和坏例可以沉淀为新的回归题或 Judge Skill 版本，而不是只停留在一次性的日志里。

## 2. 评测数据建设

平台覆盖多类任务场景，而不是只针对数据分析：

| 场景 | 主要评测内容 |
| --- | --- |
| 知识问答 | 答案要点、必答子问题、引用与时效 |
| 数据分析 | 数据查询、数据处理与探索归因、找查一体、多模态、数据标注、DataDev、badcase |
| Web | 页面任务完成度、交付物与过程行为 |
| 记忆 | notes、mem-gen、mem-use、e2e 四类记忆能力 |
| 多轮会话 | 同一 session 内顺序执行的多轮任务，逐轮冻结输入与证据 |

不同场景保留各自的 GT 契约与评分器：例如数据分析 V2 支持 `llm / codex / human` 三类 checker，`codex` 可以读取受控工作区中的真实交付文件，`human` 等待人工判定；多轮 V2 在当前轮采集完成后才解锁下一轮输入，避免未来轮次和 GT 提前泄漏。

下面以**数据分析能力题集与回归题集**为例说明题集构成、构建流程和清洗规则。

### 2.1 题集构成（以数据分析题集为例）

| 题集 | 题量 | 场景数 | 附件引用 | 用途 |
| --- | ---: | ---: | ---: | --- |
| 数据分析能力题集 | 238 | 8 | 66 | 覆盖主要能力维度的基线评测 |
| 数据分析回归题集 | 90 | 7 | 11 | 版本迭代、修复验证与准出回归 |

能力题集的场景分布：

| 场景 | 题量 |
| --- | ---: |
| data_query（数据查询） | 46 |
| badcase（典型坏例） | 41 |
| search_and_query（找查一体） | 39 |
| data_processing_and_exploration_attribution（数据处理与探索归因） | 34 |
| data_annotation（数据标注） | 29 |
| multimodal（多模态） | 21 |
| data_dev（DataDev） | 18 |
| open_source_question_set（开源题） | 10 |

回归题集的场景分布：

| 场景 | 题量 |
| --- | ---: |
| data_query | 27 |
| data_processing_and_exploration_attribution | 24 |
| search_and_query | 19 |
| data_annotation | 11 |
| data_dev | 6 |
| badcase | 2 |
| multimodal | 1 |

### 2.2 数据构建流程

```text
原始 XLSX
  → 清洗 XLSX
  → 读取题目字段（_id / query / answer / scene / file_urls）
  → 清洗 Query
  → 结构化 GT
  → 下载并匹配附件
  → 生成 manifest.json
  → 复核题集目录
  → 打包 ZIP 并校验
  → 上传评测平台
```

最终题集结构：

```text
question_set/
├── manifest.json
└── files/
    ├── attachment.csv
    └── image.png
```

`manifest.json` 的关键字段：

```json
{
  "name": "data_analysis_example",
  "type": "data_analysis",
  "stage": "generate",
  "description": "数据分析能力题集，共 N 道题，覆盖 K 类场景",
  "questions": [
    {
      "id": "question_id",
      "type": "data_query",
      "query": "题目内容",
      "expected": {
        "answer_key_points": [
          { "text": "第一个判分点" },
          { "text": "第二个判分点" }
        ]
      },
      "files": [
        { "path": "files/attachment.csv", "kind": "data" }
      ]
    }
  ]
}
```

### 2.3 清洗与校验规则

- **外层引号与转义**：只删除包裹整段单元格的多余引号和反斜杠，不破坏 URL 中的 `/`、`?`、`&`、`=`、`%`，也不全局替换中文标点。
- **Query 换行**：只在顶层编号（`1.`、`1、`、`1)` 等）前保留换行，普通段落换行合并为空格。
- **GT 拆分**：顶层编号通常拆成多个 `answer_key_points`；同一句话的连续内容、标题与结果、日期/小数/月份列表、SQL 的每一行不拆。
- **代码型 GT**：SQL、Hive DDL、Python、JSON 等保留换行，但整体仍是一个判分点。
- **附件**：同一 URL 只保存一份；附件引用统一 `kind: "data"`；`path` 必须和实际文件名一致。
- **打包**：`manifest.json` 必须在 ZIP 根目录；排除 `.DS_Store` 和 `__MACOSX`；打包后核对附件引用与 ZIP 文件列表。
- **复核项**：ID 唯一、Query 非空、每题至少一个 GT、type 与 scene 映射一致、Description 中的题量与分布和实际一致。

### 2.4 Judge 与人工 GT 一致率

在能力题集与回归题集上，按判分点统计当前 Judge 判定与人工 GT 的一致情况：

| 题集 | GT 类型 | 判分点总数 | 不一致数 | 不一致率 | 人机一致率 |
| --- | --- | ---: | ---: | ---: | ---: |
| 能力题集 | 必要 GT | 1,420 | 94 | 6.62% | 93.38% |
| 能力题集 | bonus GT | 437 | 0 | 0.00% | 100.00% |
| 能力题集 | 整体 | 1,857 | 94 | 5.06% | 94.94% |
| 回归题集 | 必要 GT | 445 | 35 | 7.87% | 92.13% |
| 回归题集 | bonus GT | 98 | 0 | 0.00% | 100.00% |
| 回归题集 | 整体 | 543 | 35 | 6.45% | 93.55% |

口径说明：

- 统计单位为**判分点**，不是题目数；一道题可以包含多个必要 GT 与 bonus GT。
- 必要 GT 是必须满足的判分点；bonus GT 是可选加分项，本次对照中 bonus GT 没有出现不一致。
- 一致率来自当前 Judge 版本与人工 GT 的对照结果，不能直接外推到其他场景、模型或 Judge 版本。

## 3. 评分协议

### 3.1 九轴原子评分

知识问答、数据分析、Web 与多轮会话等 grouped 场景使用统一的九轴结构：

| 分组 | 评分轴 | 关注点 |
| --- | --- | --- |
| delivery | `answer_key_points` | 答案是否覆盖关键要点 |
| delivery | `required_subquestions` | 必答子问题是否完整 |
| delivery | `format_constraints` | 输出格式是否满足要求 |
| citation | `source_requirements` | 是否给出要求的引用或来源 |
| citation | `freshness` | 信息是否满足时效要求 |
| behavior | `tools` | 工具选择是否合适 |
| behavior | `sequence` | 工具调用顺序是否正确 |
| behavior | `skills` | Skill 使用是否恰当 |
| sources | `sources` | 实际使用的来源是否在允许范围内 |

每条要求都有稳定 ID、文字说明、`must / should / forbidden` 约束和权重；并非每道题都需要启用全部九个轴。

### 3.2 四组证据隔离

| 分组 | 可读取的证据 |
| --- | --- |
| delivery | 最终答案、交付物、附件；不读取 Agent / Event Trace |
| citation | 交付物 + Agent Trace |
| behavior | 交付物 + Agent Trace |
| sources | 交付物 + Agent Trace + Event Trace |

Judge 只拿到裁剪后的工作副本和 scope 内的对象 ID/路径。隔离依赖工具白名单、材料 scope、路径和对象身份检查，不等同于操作系统或容器级隔离，也不能声称完全消除提示注入。

### 3.3 原子 verdict 与确定性聚合

Judge 对每个要求输出 `pass / partial / fail / unknown`，并附带理由和证据坐标；总分由程序根据冻结的权重、必选规则、禁止项和缺失证据计算，而不是让模型自己算分。

示意 verdict：

```json
{
  "requirement_id": "answer_key_points.1",
  "verdict": "partial",
  "reason": "覆盖了核心结论，但缺少对异常点的解释",
  "evidence": [
    { "type": "final_answer", "path": "answer.md#L12-L18" },
    { "type": "delivery", "path": "report.xlsx#Sheet1!A1:D20" }
  ]
}
```

这种拆分让模型负责语义判断，让程序负责算术和状态一致性；任何一个失分项都能追溯到具体要求和材料。

## 4. 多版本回归与退化归因

### 4.1 冻结与对照

同一轮回归实验固定以下内容，只改变被测 Agent 版本：

- 题集版本与选题范围
- 题面、GT、附件 SHA256
- 被测 Agent 的完整 commit 与源码/环境指纹
- Judge Skill / Judge Profile 版本与聚合契约
- 候选模型、超时、重试与解码配置

### 4.2 回归视图

- **指标差异**：总体通过率、分场景通过率、各评分轴通过率、unknown 比例。
- **失败样例**：新增失败、修复成功、持续失败、由通过变为失败（退化）样本。
- **版本基线**：每个版本的评测结果与对应 commit、环境指纹绑定，可回看历史基线。
- **退化归因**：沿退化样本查看工具调用、参数、调用顺序和证据引用，区分 Agent 行为退化与 Judge 评分波动。

### 4.3 A/B 小范围复测

对疑似退化样本，可以固定 commit、GT 与 Judge 配置，在较小范围内做 A/B 复测：

- 验证“退化 A / 基线 B”是否稳定复现；
- 或验证“修复 C / 基线 B”是否真正修复问题；
- 未执行、证据缺失或无法判定的样本保留为 `unknown`，不计为退化；
- 重试成功不会覆盖原始失败记录，原始证据与计数都保留。

## 5. Judge 质量评估

Judge 本身不是真值，需要像模型一样被评估：

| 指标 | 含义 |
| --- | --- |
| Gold 一致率 | Judge 与隔离人工 Gold 标签的一致比例 |
| 按轴 Macro-F1 | 每个评分轴分别计算后汇总，避免高频轴掩盖低频轴问题 |
| 误报 / 漏报 | 把 fail 判成 pass，或把 pass 判成 fail 的比例 |
| 自一致性 | 同一材料、同一 Skill 多次判定的稳定性 |
| unknown 率 | 证据不足或无法判定占比 |
| 版本对比 | 新旧 Judge Skill 在同一 Gold 集与回归集上的差异 |

Gold 集应从实际评测样本中分层抽样，采用盲标与争议仲裁；Judge 规则迭代后要在同一隔离集上复测，避免只对开发样本过拟合。

当前版本的人机一致率测量结果见 [2.4 Judge 与人工 GT 一致率](#24-judge-与人工-gt-一致率)：能力题集整体 94.94%，回归题集整体 93.55%。

## 6. 边界与局限

- Judge 结果依赖规则质量、证据完整性和模型能力，不等同于客观真值。
- 材料 scope 和白名单工具降低污染风险，但不是完整的安全沙箱。
- 回归指标需要同时报告题集规模、并发、模型与 Judge 版本，不能跨配置直接比较。
- 本文档中的方法用于说明评测设计；具体线上数字需要以对应版本的实验记录为准。
