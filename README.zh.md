<img src="assets/readme-banner.png" alt="EvolveKB — 7SAO 自进化 Agent 能力栈第 2 层（知识层）" width="100%" />

<p align="center">
  7SAO 自进化 Agent 能力栈第 2 层 ·
  <a href="https://github.com/2sao7sao/EvolveMemory">EvolveMemory</a>（人 / 记忆） ·
  <strong>EvolveKB</strong>（知识） ·
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval">Lean-4-Agent-Eval</a>（验收）
</p>

# EvolveKB

**把文档变成带证据的 playbook，让 Agent 能够执行、留痕、测试，并通过评审更新知识。**

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#当前证据">当前证据</a> ·
  <a href="#当前状态与路线图">路线图</a> ·
  <a href="#文档索引">文档</a> ·
  <a href="https://2sao7sao.github.io/EvolveKB/">在线站点</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveKB/actions/workflows/ci.yml"><img src="https://github.com/2sao7sao/EvolveKB/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-A3D5C6" alt="Apache-2.0 许可证"></a>
  <a href="./pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-A3D5C6" alt="Python 3.11+"></a>
  <a href="./pyproject.toml"><img src="https://img.shields.io/badge/version-0.5.0%20%C2%B7%20prototype-A3D5C6" alt="版本 0.5.0 原型"></a>
</p>

## 为什么使用 EvolveKB

当政策、SOP 或 runbook 需要驱动可重复的 Agent 行为时，可以使用 EvolveKB。检索层提供候选证据，usage playbook 与 `SKILL.md` procedures 决定如何使用证据；gates、evals 和 proposals 让知识变更可审计、可回滚。

| 能力 | 实现范围与入口 |
| --- | --- |
| 把文档编译为带原文校验的 claims | [退款政策 Demo](examples/evolution_loop.md)；确定性抽取，并校验引用是否为来源 chunk 子串（`kb/chunks/*.jsonl`）。 |
| 执行 procedure 并记录步骤 trace | [客服 Agent 示例](examples/customer_support_refund_agent.md) 与 [RunTrace 契约](docs/RUNTIME_TRACE.md)。 |
| 在统一契约下替换检索方式 | [EvidencePack 与检索器](docs/RETRIEVAL.md)：本地 keyword、BM25、semantic-lite、hybrid、TF-IDF、regex。 |
| 评审变更并检查回归 | [Proposal 影响与回滚](docs/PROPOSAL_REVIEW.md)、[eval 定义](evals/) 和 [指标公式](docs/METRICS.md)。 |

EvolveKB 当前是带确定性示例的本地原型。纯搜索需求请直接使用常规检索栈——如[当前证据](#当前证据)所示，在开放文档问答上，独立的 chunk 级 BM25 目前优于 EvolveKB 仅索引摘要的当前实现。

## 快速开始

需要 Python 3.11+。Demo 使用合成数据，无需 API key。

```bash
git clone https://github.com/2sao7sao/EvolveKB.git
cd EvolveKB
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m evolvekb.cli demo
```

Windows 使用 `.venv\Scripts\activate` 激活环境。

Demo 在隔离的临时目录中运行并在结束后自动清理：摄取 `examples/refund_policy.md`、对照原文 chunk 校验引用、生成待评审 proposal、执行校验 gates 与种子 evals，并输出基于产物统一打分的指标。完整业务流程示例可运行 `python examples/customer_support_refund_agent.py`。

## 工作流程

```mermaid
flowchart LR
  A["来源文档"] --> B["Chunks + 经校验的 Claims"]
  B --> C["Usage playbook"]
  C --> D["SKILL.md procedures"]
  D --> E["运行时 + RunTrace"]
  E --> F["Gates + evals"]
  F --> G["待评审 proposal"]
  G --> B
```

运行时已支持 Python `metadata.runtime.entrypoint` procedure 并记录步骤级 `RunTrace`。旧 `PROC_IMPL` 仍作为兼容回退保留（触发步骤级 gate 告警）；proposal 与 rollback 当前作用于本地文件。

## 当前证据

### 1. 本地确定性检查（2026-12-05 基于 `ffa5b6f` 复跑）

![合成退款政策 Demo 的终端输出示意](docs/assets/evolvekb-demo-terminal.svg)

*根据 CLI 输出绘制的静态示意图，非实时截图。[素材来源与刷新方法](docs/assets/README.md)。*

2026-12-05 在干净虚拟环境（Python 3.11.7，commit `ffa5b6f`）下运行 `python -m evolvekb.cli demo` 的实测输出：

| 指标 | 结果 | 含义 |
| --- | --- | --- |
| `claim_grounding_rate` | `5/5 (1.00)` | 抽取的 claims 中，引用确实出现在对应来源 chunk 中的比例。 |
| `playbook_success_rate` | `2/2 (1.00)` | 运行时通过的路由与检索种子用例比例。 |
| `proposal_gate_pass_rate` | `1/1 (1.00)` | 生成待评审 proposal 且仓库校验 gates 保持通过。 |
| `retrieval_vs_playbook_delta` | `3/5 (0.60)` | 基于统一检查器对两侧产物实测的能力覆盖差值：仅检索侧 `2/5`，playbook 侧 `5/5`。 |

在 v0.5.0（[PR #18](https://github.com/2sao7sao/EvolveKB/pull/18)、[PR #21](https://github.com/2sao7sao/EvolveKB/pull/21)）中，`claim_grounding_rate` 改为校验原文 chunk 子串，`retrieval_vs_playbook_delta` 从早期定义式的 `4/5 (0.80)` 改为两侧产物同尺度的实测值 `3/5 (0.60)`（playbook 退化时指标会随之下降）。详见[指标公式与分母说明](docs/METRICS.md)。

同日基于 `ffa5b6f` 复跑的仓库检查：

```bash
python -m pytest -q
python -m evolvekb.cli validate --settings settings/evolve.yaml
python -m evolvekb.cli eval run "evals/*.yaml"
```

- `python -m pytest -q`：**104 passed**（Python 3.11.7）。
- `python -m evolvekb.cli validate --settings settings/evolve.yaml`：`REPO VALIDATION PASSED: no gates evaluated (clean repo, no kb/claims or kb/proposals to scan)`。
- `python -m evolvekb.cli eval run "evals/*.yaml"`：**12/12 个种子 eval 通过**。

### 2. 首次真实语料评测与可靠性（2026-11-27，本轮未重跑）

以下数据引自 [`docs/code-review-2026-11-27.md`](docs/code-review-2026-11-27.md)（日期 **2026-11-27**；因需调用付费模型 `deepseek-flash`，2026-12-05 文档整理轮次**未重跑**）。评测基于仓库自身的 10 篇 Markdown 文档（约 28 KB）与 10 道问题（6 道查找、1 道定义、1 道综合、1 道流程、1 道不可回答），由 LLM 裁判按 `0–2` 打分；随后在温度 `0.8` 下做每题 5 次采样的 `pass@k` / `pass^k` 可靠性测试（`experiments/reliability/`，裁判得 2 分记为通过）：

| 系统 | Pilot 均分 (0–2) | 完全正确率 | Evidence recall@4 | 不可回答题 | `pass@1` | `pass@5` | `pass^5` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 独立 BM25 RAG（top-4 chunks） | **1.40** | **50%** | **8/9** | 正确拒答 | **0.28** | **0.50** | **0.10** |
| 长上下文拼接（全部文档） | 1.10 | 10% | 9/9（平凡） | 失败 — 强行作答 | — | — | — |
| EvolveKB（摄取语料后，9 个 blocks） | 1.00 | 10% | 4/9 | 失败 — 强行作答 | 0.16 | 0.30 | **0.00** |
| EvolveKB 默认 KB（2 个 blocks） | 0.40 | 10% | n/a（仅 2 块） | 拒答 | — | — | — |

结果反映的真实瓶颈：

- **独立 chunk 级 BM25 目前在项目自身文档上优于 EvolveKB**（均分 `1.40` vs `1.00`；recall@4 `8/9` vs `4/9`；`pass^5` `0.10` vs `0.00`）。原因是 `evolvekb/retrieval/keyword.py` 当前只索引知识块的 `name + summary + concepts + tags`，未索引正文 chunks，导致细节问题检索不到正文（[#20](https://github.com/2sao7sao/EvolveKB/issues/20)）。
- **证据不足时缺少停机前置条件。** 摄取 9 个知识块后，面对不可回答问题检索仍返回弱相关条目，模板照常输出回答（`EvidencePack` 尚未实现阻断执行的 `insufficient_evidence` 判定）。

## 当前状态与路线图

源码包版本 `0.5.0` 在 `v0.4.0` 基础上纳入了 2026-11-27 完成的引用子串校验 gate、实测化 Demo 指标、真实语料评测与 `pass@k` 可靠性脚本。

| 方向 | 当前状态 | 下一项验收目标 |
| --- | --- | --- |
| Chunk 级证据检索（P0） | 检索仅索引知识块 `name + summary + concepts + tags`（pilot recall@4 为 `4/9`） | 索引正文 chunks 并返回 `chunk_ids`，在 `experiments/real-validation` 上达到 ≥ `8/9` recall@4（[#20](https://github.com/2sao7sao/EvolveKB/issues/20)）。 |
| 证据充分性门控（P0） | `EvidencePack` 记录 `missing_evidence`，但弱匹配时 playbook 仍渲染模板 | 增加 `insufficient_evidence` 执行前置条件，不可回答问题稳定拒答（[评审 §5](docs/code-review-2026-11-27.md#5-proposed-next-iteration)）。 |
| Claim 证据校验与指标（P0） | 原文 chunk 子串 gate（`PR #18`）与同尺度实测 `0.60` delta（`PR #21`，关闭 [#19](https://github.com/2sao7sao/EvolveKB/issues/19)）已合入 | 将整文件覆写的 `write_file` proposal 演进为 claim 级 `add` / `supersede` / `invalidate` 增量。 |
| Procedure 运行时与版本收敛 | 已支持 Python entrypoint；旧 `PROC_IMPL` 回退记录步骤告警 | 完成 `PROC_IMPL` 调用方迁移，并打通真实文档端到端验收（[#13](https://github.com/2sao7sao/EvolveKB/issues/13)）。 |
| Usage 学习与外部评测 | 已有周日志汇总（`usage_review.py`），但 `UsagePattern` 仍为手写 | 从运行 trace 生成 `UsagePattern` 提案并接入 replay gate 验收（[评审 §5](docs/code-review-2026-11-27.md#5-proposed-next-iteration)）。 |

详见[维护记录](docs/maintenance.md)与 [2026-11-27 代码评审报告](docs/code-review-2026-11-27.md)。

## 边界说明（当前结果不证明什么）

- **本地原型，非生产就绪系统。** 不包含多租户权限模型、企业文档 ACL 或托管服务；proposal 与回滚均直接操作本地文件。
- **确定性模板渲染，非模型生成。** `PlaybookRuntime` 输出结构化证据模板（`compose_evidence_answer`），`ingestion/compiler.py` 使用确定性分句启发式而非 LLM 编译器。
- **不声称检索优势。** 内置 `keyword`、`bm25`、`tfidf`、`regex` 及哈希 n-gram 的 `semantic` 均为零外部依赖基线，不是向量模型；细节召回当前落后于 chunk 级 BM25（[#20](https://github.com/2sao7sao/EvolveKB/issues/20)）。
- **评测范围有限。** `104` 个单元测试与 `12` 个 YAML evals 仅覆盖本地确定性夹具；`10` 题真实语料试点仅覆盖本仓库文档且依赖单模型 LLM 裁判。

## 文档索引

在线概览站点：[2sao7sao.github.io/EvolveKB](https://2sao7sao.github.io/EvolveKB/)（随 `main` 分支推送从 `docs/` 自动发布）。

| 入口 | 用途 |
| --- | --- |
| [代码评审与真实语料评测](docs/code-review-2026-11-27.md) | 运行时审计、2025–2026 外部路线对比、试点得分与 `pass@k` 可靠性。 |
| [核心 Demo](examples/evolution_loop.md) / [客服 Agent 示例](examples/customer_support_refund_agent.md) | 端到端本地可复现流程。 |
| [检索契约](docs/RETRIEVAL.md) / [运行时 trace](docs/RUNTIME_TRACE.md) | `EvidencePack`、可插拔检索器与 `RunTrace` 接入说明。 |
| [Proposal 评审](docs/PROPOSAL_REVIEW.md) / [指标定义](docs/METRICS.md) | 评审 gates、回滚元数据与指标分母定义。 |
| [Skill 模板](docs/SKILL_TEMPLATE.md) / [入门任务](docs/STARTER_ISSUES.md) | 新增范围明确的 procedure、playbook 或确定性 eval 种子。 |
| [维护记录](docs/maintenance.md) / [变更日志](CHANGELOG.md) | 带日期的核验历史与版本说明。 |

源码目录：`evolvekb/` 运行时 · `kb/` 知识与 usage 资产 · `skills/` `SKILL.md` 编排与步骤 · `settings/` 配置预设 · `evals/` 与 `tests/` 确定性检查 · `experiments/` 真实语料与可靠性实验脚本。

## 贡献与相关项目

请先阅读[贡献指南](CONTRIBUTING.md)与[行为准则](CODE_OF_CONDUCT.md)，从 [Open Issues](https://github.com/2sao7sao/EvolveKB/issues) 或[入门任务](docs/STARTER_ISSUES.md)选择范围明确的事项，并在提交 PR 前运行上述本地检查。请勿提交私有文档、密钥凭据或客户 trace，详见[安全策略](SECURITY.md)。

7SAO 自进化 Agent 能力栈：
- **第 1 层（人 / 记忆）：** [EvolveMemory](https://github.com/2sao7sao/EvolveMemory) — 带写入策略、使用门控、修正与审计的可治理记忆层。
- **第 2 层（知识）：** **EvolveKB** — 带证据校验的 playbooks、执行 trace 与评审更新。
- **第 3 层（验收）：** [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval) — 验收契约、数据集重算与 Lean 4 形式化裁决。

## 许可证

基于 [Apache-2.0](LICENSE) 开源。
