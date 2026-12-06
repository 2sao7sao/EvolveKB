<img src="assets/readme-banner.png" alt="EvolveKB — Layer 02 Knowledge of the 7SAO self-evolving agent stack" width="100%" />

<p align="center">
  Layer 02 of the 7SAO self-evolving agent stack ·
  <a href="https://github.com/2sao7sao/EvolveMemory">EvolveMemory</a> (person) ·
  <strong>EvolveKB</strong> (knowledge) ·
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval">Lean-4-Agent-Eval</a> (verification)
</p>

# EvolveKB

**Turn documents into evidence-backed playbooks that agents can execute, trace, test, and update through review.**

<p align="center">
  <a href="./README.zh.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#current-evidence">Current evidence</a> ·
  <a href="#status-and-roadmap">Roadmap</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="https://2sao7sao.github.io/EvolveKB/">Live site</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveKB/actions/workflows/ci.yml"><img src="https://github.com/2sao7sao/EvolveKB/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-A3D5C6" alt="Apache-2.0 license"></a>
  <a href="./pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-A3D5C6" alt="Python 3.11+"></a>
  <a href="./pyproject.toml"><img src="https://img.shields.io/badge/version-0.5.0%20%C2%B7%20prototype-A3D5C6" alt="Version 0.5.0 prototype"></a>
</p>

## Why EvolveKB

Use EvolveKB when a policy, SOP, or runbook needs to drive repeatable agent behavior. Retrieval supplies candidate evidence; a usage playbook and `SKILL.md` procedures decide how to apply it; gates, evals, and proposals make knowledge changes auditable and reversible.

| Capability | Implementation and scope |
| --- | --- |
| Compile documents into claims with verified quotes | [Refund policy demo](examples/evolution_loop.md); deterministic extraction with chunk-substring verification (`kb/chunks/*.jsonl`). |
| Execute procedures and retain a step trace | [Support agent walkthrough](examples/customer_support_refund_agent.md) and [RunTrace contract](docs/RUNTIME_TRACE.md). |
| Swap evidence retrieval behind one contract | [EvidencePack and retrievers](docs/RETRIEVAL.md): local keyword, BM25, semantic-lite, hybrid, TF-IDF, and regex. |
| Review changes and check regressions | [Proposal impact and rollback](docs/PROPOSAL_REVIEW.md), [eval definitions](evals/), and [metric formulas](docs/METRICS.md). |

EvolveKB is a local prototype with deterministic examples. For search-only workloads, use a conventional retrieval stack — as shown in [Current evidence](#current-evidence), plain chunk-level BM25 currently beats EvolveKB's summary-indexed KB on open-ended document lookup.

## Quick start

Requires Python 3.11+. The demo uses synthetic data and needs no API key.

```bash
git clone https://github.com/2sao7sao/EvolveKB.git
cd EvolveKB
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m evolvekb.cli demo
```

On Windows, activate the environment with `.venv\Scripts\activate`.

The demo runs inside a temporary workspace and removes it afterward: it ingests `examples/refund_policy.md`, verifies claim quotes against source chunks, creates a pending proposal, runs validation gates and seed evals, and prints artefact-scored metrics. For a concrete support workflow, run `python examples/customer_support_refund_agent.py`.

## How it works

```mermaid
flowchart LR
  A["Source document"] --> B["Chunks + verified claims"]
  B --> C["Usage playbook"]
  C --> D["SKILL.md procedures"]
  D --> E["Runtime + RunTrace"]
  E --> F["Gates + evals"]
  F --> G["Reviewable proposal"]
  G --> B
```

The runtime supports Python `metadata.runtime.entrypoint` procedures and records step-level `RunTrace` artifacts. Legacy `PROC_IMPL` procedures remain as a compatibility fallback with a step-trace gate warning; proposals and rollback currently operate on local files.

## Current evidence

### 1. Local deterministic checks (re-run 2026-12-05 at `ffa5b6f`)

![Illustrative terminal output for the synthetic refund-policy demo](docs/assets/evolvekb-demo-terminal.svg)

*Static illustration of CLI output, not a live screenshot. [Asset provenance and refresh instructions](docs/assets/README.md).*

Re-running `python -m evolvekb.cli demo` on 2026-12-05 at commit `ffa5b6f` (Python 3.11.7, fresh virtual environment) returned:

| Metric | Result | Meaning |
| --- | --- | --- |
| `claim_grounding_rate` | `5/5 (1.00)` | Extracted claims whose quote is verified as a substring of their source chunk. |
| `playbook_success_rate` | `2/2 (1.00)` | Seed routing and retrieval evals passed by the runtime. |
| `proposal_gate_pass_rate` | `1/1 (1.00)` | Pending proposal created while repository gates remain green. |
| `retrieval_vs_playbook_delta` | `3/5 (0.60)` | Measured artefact capability coverage: retrieval-only arm `2/5`, execution-first playbook `5/5`, scored by the same checker. |

In v0.5.0 ([PR #18](https://github.com/2sao7sao/EvolveKB/pull/18), [PR #21](https://github.com/2sao7sao/EvolveKB/pull/21)), `claim_grounding_rate` checks chunk substrings rather than non-empty strings, and `retrieval_vs_playbook_delta` moved from the earlier definitional `4/5 (0.80)` to a measured `3/5 (0.60)` that drops if the playbook is degraded. See [metric formulas and denominators](docs/METRICS.md).

Broader repository checks re-run at `ffa5b6f` on 2026-12-05:

```bash
python -m pytest -q
python -m evolvekb.cli validate --settings settings/evolve.yaml
python -m evolvekb.cli eval run "evals/*.yaml"
```

- `python -m pytest -q`: **104 passed** (Python 3.11.7).
- `python -m evolvekb.cli validate --settings settings/evolve.yaml`: `REPO VALIDATION PASSED: no gates evaluated (clean repo, no kb/claims or kb/proposals to scan)`.
- `python -m evolvekb.cli eval run "evals/*.yaml"`: **12/12 seed evals passed**.

### 2. First real-corpus evaluation and reliability (2026-11-27, not re-run)

Quoted from [`docs/code-review-2026-11-27.md`](docs/code-review-2026-11-27.md) (dated **2026-11-27**; **not re-run** in the 2026-12-05 pass because the harness calls a paid `deepseek-flash` endpoint). Ten questions (6 lookups, 1 definition, 1 synthesis, 1 procedure, 1 unanswerable) were evaluated over the repository's own 10 markdown documents (~28 KB) with an LLM judge (`0–2` scale), followed by a 5-sample `pass@k` / `pass^k` run at temperature `0.8` (`experiments/reliability/`, pass = judge score `2`):

| System | Pilot mean (0–2) | Exact | Evidence recall@4 | Unanswerable case | `pass@1` | `pass@5` | `pass^5` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Independent BM25 RAG (top-4 chunks) | **1.40** | **50%** | **8/9** | refused | **0.28** | **0.50** | **0.10** |
| Long context (all docs concatenated) | 1.10 | 10% | 9/9 (trivial) | failed — answered anyway | — | — | — |
| EvolveKB with corpus ingested (9 blocks) | 1.00 | 10% | 4/9 | failed — answered anyway | 0.16 | 0.30 | **0.00** |
| EvolveKB default KB (2 blocks) | 0.40 | 10% | n/a (2 blocks) | refused | — | — | — |

What this shows honestly:

- **Plain BM25 over chunks currently beats EvolveKB on its own documentation** (`1.40` vs `1.00` mean; `8/9` vs `4/9` recall@4; `pass^5` `0.10` vs `0.00`). Lexical retrieval in `evolvekb/retrieval/keyword.py` indexes `name + summary + concepts + tags` rather than chunk bodies, so detail questions miss body text ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)).
- **Thin evidence does not yet halt execution.** When populated with 9 blocks, retrieval returned low-relevance items on the unanswerable question and the template answered anyway (`EvidencePack` lacks an `insufficient_evidence` execution precondition).

## Status and roadmap

Source package version `0.5.0` packages the 2026-11-27 claim-quote verification gate, measured demo metrics, real-corpus pilot, and `pass@k` reliability harness on top of `v0.4.0`.

| Area | Current state | Next acceptance step |
| --- | --- | --- |
| Chunk-level retrieval (P0) | Knowledge blocks indexed by `name + summary + concepts + tags` only (`4/9` pilot recall@4) | Index chunk bodies with `chunk_ids` and reach ≥ `8/9` recall@4 on `experiments/real-validation` ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)). |
| Evidence sufficiency gate (P0) | `EvidencePack` lists `missing_evidence`, but playbooks still render templates on weak matches | Add `insufficient_evidence` precondition so playbooks refuse unanswerable queries ([review §5](docs/code-review-2026-11-27.md#5-proposed-next-iteration)). |
| Claim grounding & metrics (P0) | Quote-in-chunk gate (`PR #18`) and artefact-scored `0.60` delta (`PR #21`, closed [#19](https://github.com/2sao7sao/EvolveKB/issues/19)) shipped | Replace whole-file `write_file` proposals with claim-level `add` / `supersede` / `invalidate` deltas. |
| Procedure runtime & convergence | Python entrypoints implemented; legacy `PROC_IMPL` fallback emits step-trace warnings | Complete `PROC_IMPL` caller migration and end-to-end real-task acceptance ([#13](https://github.com/2sao7sao/EvolveKB/issues/13)). |
| Usage learning & external evals | Weekly log aggregation exists (`usage_review.py`); `UsagePattern` assets are hand-written | Propose `UsagePattern` updates from traces gated by replay evals ([review §5](docs/code-review-2026-11-27.md#5-proposed-next-iteration)). |

See [maintenance notes](docs/maintenance.md) and the [2026-11-27 code review](docs/code-review-2026-11-27.md).

## Boundaries (what this does not prove)

- **Prototype, not production-ready.** There is no multi-tenant permission model, enterprise ACL enforcement, or hosted service; proposals and rollback mutate local files.
- **Templates, not model generation.** `PlaybookRuntime` deterministic steps render structured evidence templates (`compose_evidence_answer`), and `ingestion/compiler.py` uses deterministic sentence splitting rather than an LLM compiler.
- **No retrieval-superiority claim.** Built-in `keyword`, `bm25`, `tfidf`, `regex`, and hashed-ngram `semantic` modes are local zero-dependency baselines, not embedding models, and currently trail chunk-level BM25 on detail recall ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)).
- **Scoped evaluation.** The `104` pytest checks and `12` YAML evals verify local fixtures; the `10`-question real-corpus pilot uses a single corpus (this repo's docs) and an LLM judge without blind human grading.

## Documentation

The hosted overview is live at [2sao7sao.github.io/EvolveKB](https://2sao7sao.github.io/EvolveKB/) (published automatically from `docs/` on pushes to `main`).

| Start here | Purpose |
| --- | --- |
| [Code review & real-corpus evaluation](docs/code-review-2026-11-27.md) | Runtime audit, 2025–2026 external comparison, pilot scores, and `pass@k` reliability. |
| [Flagship demo](examples/evolution_loop.md) / [support agent](examples/customer_support_refund_agent.md) | Concrete end-to-end local walkthroughs. |
| [Retrieval contract](docs/RETRIEVAL.md) / [runtime trace](docs/RUNTIME_TRACE.md) | `EvidencePack`, pluggable retriever adapters, and `RunTrace` integration. |
| [Proposal review](docs/PROPOSAL_REVIEW.md) / [metrics](docs/METRICS.md) | Review gates, rollback metadata, and metric denominators. |
| [Skill template](docs/SKILL_TEMPLATE.md) / [starter tasks](docs/STARTER_ISSUES.md) | Add a scoped procedure, playbook, or deterministic eval seed. |
| [Maintenance](docs/maintenance.md) / [changelog](CHANGELOG.md) | Dated verification history and release notes. |

Source map: `evolvekb/` runtime · `kb/` knowledge and usage assets · `skills/` `SKILL.md` playbooks and procedures · `settings/` presets · `evals/` and `tests/` deterministic checks · `experiments/` real-corpus and reliability harnesses.

## Contributing and related projects

Read [CONTRIBUTING.md](CONTRIBUTING.md), follow our [Code of Conduct](CODE_OF_CONDUCT.md), pick a scoped task from [open issues](https://github.com/2sao7sao/EvolveKB/issues) or [starter issues](docs/STARTER_ISSUES.md), and run the local checks above before opening a PR. Keep private documents, credentials, and customer traces out of commits — see [SECURITY.md](SECURITY.md).

7SAO self-evolving agent stack:
- **Layer 01 (Person / Memory):** [EvolveMemory](https://github.com/2sao7sao/EvolveMemory) — governed agent memory with write policy, use gates, revision, and audit.
- **Layer 02 (Knowledge):** **EvolveKB** — evidence-backed playbooks, execution traces, and reviewed updates.
- **Layer 03 (Verification):** [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval) — acceptance contracts, dataset recomputation, and Lean 4 verdicts.

## License

Licensed under [Apache-2.0](LICENSE).
