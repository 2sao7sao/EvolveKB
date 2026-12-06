# Changelog

All notable changes to EvolveKB are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Chunk-level evidence indexing so retrieval searches knowledge block bodies as
  well as summaries ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)).
- Explicit `insufficient_evidence` execution precondition in `EvidencePack` and
  playbooks so unanswerable queries refuse cleanly.
- Legacy `PROC_IMPL` caller migration and real-task end-to-end acceptance
  ([#13](https://github.com/2sao7sao/EvolveKB/issues/13)).

## [0.5.0] - 2026-12-05

Packages the 2026-11-18 Pages/security CI additions, the 2026-11-27 claim-quote
verification gate, artefact-scored demo metrics, real-corpus evaluation, and
`pass@k` reliability harness, plus 7SAO stack documentation and brand alignment.

### Added

- `claim_evidence_quote_matches_chunk` gate (`evolvekb/gates/engine.py`) and
  unit suite (`tests/test_claim_evidence_gate.py`) verifying that active claim
  quotes actually appear in their referenced `kb/chunks/*.jsonl` chunks
  ([PR #18](https://github.com/2sao7sao/EvolveKB/pull/18)).
- First real-corpus pilot harness (`experiments/real-validation/`), `pass@1` /
  `pass@k` / `pass^k` repeated-sampling reliability harness
  (`experiments/reliability/`, [PR #22](https://github.com/2sao7sao/EvolveKB/pull/22)),
  and full technical audit & 2025–2026 external comparison
  ([`docs/code-review-2026-11-27.md`](docs/code-review-2026-11-27.md),
  [PR #17](https://github.com/2sao7sao/EvolveKB/pull/17)).
- GitHub Actions history credential scan (`secrets.yml` + `.gitleaks.toml`) with
  an explicit DeepSeek key rule ([PR #16](https://github.com/2sao7sao/EvolveKB/pull/16)),
  and automatic GitHub Pages publishing on `main` pushes
  ([PR #15](https://github.com/2sao7sao/EvolveKB/pull/15)).
- Community health files (`CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/config.yml`,
  `.github/pull_request_template.md`) and `docs/releases/v0.5.0.md`.

### Changed

- `evolvekb.cli demo` metrics are now measured rather than definitional
  ([PR #21](https://github.com/2sao7sao/EvolveKB/pull/21), closing
  [#19](https://github.com/2sao7sao/EvolveKB/issues/19)): `claim_grounding_rate`
  verifies chunk substrings (`5/5 = 1.00`), and `retrieval_vs_playbook_delta`
  scores both the retrieval-only (`2/5`) and playbook (`5/5`) artefacts with one
  checker (`3/5 = 0.60`, down from the earlier hard-coded `0.80`), with tests
  proving a degraded playbook lowers the delta.
- Package version, `evolvekb.__version__`, and default `SkillAsset.version`
  align on `0.5.0`.
- Bilingual READMEs (`README.md`, `README.zh.md`), `docs/index.html`, and
  `assets/` align with Layer 02 (Knowledge) of the 7SAO self-evolving agent
  stack (`#A3D5C6`, confirmed Tongtong `reading` pose), surface the 2026-11-27
  real-corpus results honestly, and remove broken links to retired repositories.

### Prototype Boundaries

- On the 10-question real-corpus pilot (`docs/code-review-2026-11-27.md`),
  independent chunk-level BM25 currently outperforms EvolveKB's ingested KB
  (mean `1.40` vs `1.00`, recall@4 `8/9` vs `4/9`, `pass^5` `0.10` vs `0.00`)
  because lexical indexing sees summaries rather than chunk bodies
  ([#20](https://github.com/2sao7sao/EvolveKB/issues/20)).
- Runtime steps render structured evidence templates rather than calling a
  generative model, and proposals/rollback operate on local files.

## [0.4.0] - 2026-11-18

First tagged release. `0.3.0` was a source-package version; no tag or GitHub
Release existed before this one.

### Added

- Pluggable retriever registry: named adapters can be registered and selected
  from settings, with contrib TF-IDF (`evolvekb/retrieval/contrib/tfidf.py`) and
  regex (`evolvekb/retrieval/contrib/regex.py`) retrievers alongside keyword,
  BM25, hybrid, and semantic-lite.
- `docs/maintenance.md` records the 2026-11-16 maintenance review, the checks it
  ran, and their evidence boundaries.
- Validate reports include gate counts and the conflicts field; `docs/RUNTIME_TRACE.md`
  documents `StepTrace.gate_results`.

### Changed

- Package version, runtime `__version__`, and default `SkillAsset.version` align
  on `0.4.0`.
- README, brand assets, and issue templates refreshed in both languages; `AGENT.md`
  aligned with the current retrieval position.
- Pages deployment workflow is manual-only until the repository has Pages enabled.

### Prototype Boundaries

- Keyword, TF-IDF, and regex retrieval are deterministic baselines, not semantic
  retrieval claims.
- Evals are seed-level checks for the product path, not production benchmark
  coverage; this release makes no production-quality claim.

## [0.3.0] - 2026-06-05

### Added

- First-screen README positioning for EvolveKB as an execution-first knowledge runtime.
- Real CI, Python, version, and license badges in the English and Chinese READMEs.
- Metric documentation for the flagship demo, including the seed-level
  `retrieval_vs_playbook_delta` formula and capability checklist.
- Contributor onboarding with first-PR ideas, local checks, skill contribution
  guidance, eval case guidance, and security rules.
- Annotated `SKILL.md` template for new playbooks and procedures.
- Issue templates for skill contributions and eval cases.
- Demo asset provenance notes for the README terminal image.
- `EvidencePack` contract with keyword, BM25, hybrid, and semantic retriever registry hooks.
- `docs/RETRIEVAL.md` with retriever modes, CLI examples, settings, and eval mode selection.
- Step-level `RunTrace` with CLI `--trace` and `--trace-out` support.
- Python procedure executor support for `metadata.runtime.entrypoint`.
- Customer support refund agent example with refund decision playbook.
- Eval matrix categories for claim extraction, grounding, playbook execution, baseline comparison, and evolution safety.
- Proposal impact metadata, rollback plan, safety assessment, and proposal/claim gates.
- Deterministic semantic-lite retriever and hybrid semantic score merge.

### Changed

- Package version, runtime `__version__`, and default `SkillAsset.version` now align on `0.3.0`.
- Demo capability coverage now comes from a named checklist instead of unnamed
  boolean buckets.
- CLI query and retrieval evals can select a retriever mode.

### Prototype Boundaries

- Keyword retrieval remains a deterministic baseline, not a semantic retrieval claim.
- Current evals are seed-level checks for the product path, not broad benchmark coverage.
