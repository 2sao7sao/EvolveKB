# EvolveKB · Experiments and technical notes

[Back to the project](../README.md) · [简体中文](experiment-log.zh.md)

Results refer to the revisions and environments listed below. Run commands from the repository root.

## Current evidence

### 1. Local deterministic checks (re-run 2026-12-05 at `ffa5b6f`)

![Illustrative terminal output for the synthetic refund-policy demo](assets/evolvekb-demo-terminal.svg)

*Static illustration of CLI output, not a live screenshot. [Asset provenance and refresh instructions](assets/README.md).*

Re-running `python -m evolvekb.cli demo` on 2026-12-05 at commit `ffa5b6f` (Python 3.11.7, fresh virtual environment) returned:

| Metric | Result | Meaning |
| --- | --- | --- |
| `claim_grounding_rate` | `5/5 (1.00)` | Extracted claims whose quote is verified as a substring of their source chunk. |
| `playbook_success_rate` | `2/2 (1.00)` | Seed routing and retrieval evals passed by the runtime. |
| `proposal_gate_pass_rate` | `1/1 (1.00)` | Pending proposal created while repository gates remain green. |
| `retrieval_vs_playbook_delta` | `3/5 (0.60)` | Measured artefact capability coverage: retrieval-only arm `2/5`, execution-first playbook `5/5`, scored by the same checker. |

In v0.5.0 ([PR #18](https://github.com/2sao7sao/EvolveKB/pull/18), [PR #21](https://github.com/2sao7sao/EvolveKB/pull/21)), `claim_grounding_rate` checks chunk substrings rather than non-empty strings, and `retrieval_vs_playbook_delta` moved from the earlier definitional `4/5 (0.80)` to a measured `3/5 (0.60)` that drops if the playbook is degraded. See [metric formulas and denominators](METRICS.md).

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

Quoted from [`docs/code-review-2026-11-27.md`](code-review-2026-11-27.md) (dated **2026-11-27**; **not re-run** in the 2026-12-05 pass because the harness calls a paid `deepseek-flash` endpoint). Ten questions (6 lookups, 1 definition, 1 synthesis, 1 procedure, 1 unanswerable) were evaluated over the repository's own 10 markdown documents (~28 KB) with an LLM judge (`0–2` scale), followed by a 5-sample `pass@k` / `pass^k` run at temperature `0.8` (`experiments/reliability/`, pass = judge score `2`):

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
| Evidence sufficiency gate (P0) | `EvidencePack` lists `missing_evidence`, but playbooks still render templates on weak matches | Add `insufficient_evidence` precondition so playbooks refuse unanswerable queries ([review §5](code-review-2026-11-27.md#5-proposed-next-iteration)). |
| Claim grounding & metrics (P0) | Quote-in-chunk gate (`PR #18`) and artefact-scored `0.60` delta (`PR #21`, closed [#19](https://github.com/2sao7sao/EvolveKB/issues/19)) shipped | Replace whole-file `write_file` proposals with claim-level `add` / `supersede` / `invalidate` deltas. |
| Procedure runtime & convergence | Python entrypoints implemented; legacy `PROC_IMPL` fallback emits step-trace warnings | Complete `PROC_IMPL` caller migration and end-to-end real-task acceptance ([#13](https://github.com/2sao7sao/EvolveKB/issues/13)). |
| Usage learning & external evals | Weekly log aggregation exists (`usage_review.py`); `UsagePattern` assets are hand-written | Propose `UsagePattern` updates from traces gated by replay evals ([review §5](code-review-2026-11-27.md#5-proposed-next-iteration)). |

See [maintenance notes](maintenance.md) and the [2026-11-27 code review](code-review-2026-11-27.md).

## Boundaries (what this does not prove)

- **Prototype, not production-ready.** There is no multi-tenant permission model, enterprise ACL enforcement, or hosted service; proposals and rollback mutate local files.
- **Templates, not model generation.** `PlaybookRuntime` deterministic steps render structured evidence templates (`compose_evidence_answer`), and `ingestion/compiler.py` uses deterministic sentence splitting rather than an LLM compiler.
- **No retrieval-superiority claim.** Built-in `keyword`, `bm25`, `tfidf`, `regex`, and hashed-ngram `semantic` modes are local zero-dependency baselines, not embedding models, and currently trail chunk-level BM25 on detail recall ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)).
- **Scoped evaluation.** The `104` pytest checks and `12` YAML evals verify local fixtures; the `10`-question real-corpus pilot uses a single corpus (this repo's docs) and an LLM judge without blind human grading.

## Documentation

The hosted overview is live at [2sao7sao.github.io/EvolveKB](https://2sao7sao.github.io/EvolveKB/) (published automatically from `docs/` on pushes to `main`).

| Start here | Purpose |
| --- | --- |
| [Code review & real-corpus evaluation](code-review-2026-11-27.md) | Runtime audit, 2025–2026 external comparison, pilot scores, and `pass@k` reliability. |
| [Flagship demo](../examples/evolution_loop.md) / [support agent](../examples/customer_support_refund_agent.md) | Concrete end-to-end local walkthroughs. |
| [Retrieval contract](RETRIEVAL.md) / [runtime trace](RUNTIME_TRACE.md) | `EvidencePack`, pluggable retriever adapters, and `RunTrace` integration. |
| [Proposal review](PROPOSAL_REVIEW.md) / [metrics](METRICS.md) | Review gates, rollback metadata, and metric denominators. |
| [Skill template](SKILL_TEMPLATE.md) / [starter tasks](STARTER_ISSUES.md) | Add a scoped procedure, playbook, or deterministic eval seed. |
| [Maintenance](maintenance.md) / [changelog](../CHANGELOG.md) | Dated verification history and release notes. |

Source map: `evolvekb/` runtime · `kb/` knowledge and usage assets · `skills/` `SKILL.md` playbooks and procedures · `settings/` presets · `evals/` and `tests/` deterministic checks · `experiments/` real-corpus and reliability harnesses.
