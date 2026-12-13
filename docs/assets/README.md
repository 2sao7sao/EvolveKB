# Docs & README Asset Provenance

## `banner-knowledge.svg`

Copy of `assets/readme-banner.svg` from the 7SAO brand kit (Layer 02 Knowledge, Tongtong `reading` pose embedded as base64). Kept under `docs/assets/` because the GitHub Pages workflow publishes `docs/` as its root artifact. See [`assets/brand/README.md`](../../assets/brand/README.md) for character fidelity rules.

## `evolvekb-demo-terminal.svg`

Static terminal-style SVG used in the [experiment log](../experiment-log.md) and `docs/index.html`. It summarizes the output of:

```bash
python -m evolvekb.cli demo
```

The source of truth is the CLI output (`claim_grounding_rate: 1.00 (5/5)`, `playbook_success_rate: 1.00 (2/2)`, `proposal_gate_pass_rate: 1.00 (1/1)`, `retrieval_vs_playbook_delta: 0.60 (3/5)`), not the SVG text. Refresh the image whenever demo headings, metric names, or measured values change.

## Refresh Checklist

1. Run `python -m evolvekb.cli demo`.
2. Confirm the output passes and prints metric numerator/denominator pairs.
3. Update `docs/assets/evolvekb-demo-terminal.svg` to match the visible output.
4. Keep the image static and credential-free.
5. Re-run `python -m pytest -q` and `python -m evolvekb.cli validate --settings settings/evolve.yaml`.

Do not include private paths, API keys, customer traces, or proprietary document content in repository imagery.
