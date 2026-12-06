## Summary

- What changed and why:

## Verification

- Commands run and observed counts:
  - `python -m pytest -q`
  - `python -m evolvekb.cli validate --settings settings/evolve.yaml`
  - `python -m evolvekb.cli eval run "evals/*.yaml"`

## Scope & boundaries

- What this change proves, and what remains outside current evidence:
- Confirm no credentials, private documents, or customer traces are included.
