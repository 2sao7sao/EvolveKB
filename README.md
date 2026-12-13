<img src="assets/cover-en.png" width="100%" alt="EvolveKB · Day 45. Box open. Refund?" />

<p align="center">
  <a href="README.zh.md">中文</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Demo</a> ·
  <a href="#build-together"><strong>Build with me</strong></a>
</p>

**EvolveKB** helps you turn a policy into steps an AI agent can run. See which sources it used, replay a decision, and review proposed changes before adopting them.

> “I bought this 45 days ago. I’ve opened the box. Can I get my money back?”

The [shop’s policy](examples/customer_support_refund_policy.md) has a 30-day rule and a 60-day exception. Would you approve, decline, or ask someone to review it?

<details>
<summary><strong>See the decision and the catch</strong></summary>

**`needs_review`.** The 60-day exception covers damaged or defective items with a photo and order number. The customer only said the box was open. The policy calls for a support manager and a finance reviewer before anyone promises a refund.

The demo reports the decision and its sources. It doesn't contact a reviewer or move money.

</details>

## How it works

1. **Find the rule.** The demo splits the shop’s Markdown policy into six claims. You can check each quoted passage against the original text.
2. **Run the steps.** The [refund playbook](examples/customer_support_refund_agent.md) retrieves evidence and calls a small [Python decision rule](evolvekb/procedures/refund_decision.py). The rule is hand-written. Editing the policy alone won’t change that code.
3. **Inspect the decision.** A trace ID connects the run to its steps. Evidence IDs point back to sources. The demo also prints a path to a [proposed update](docs/PROPOSAL_REVIEW.md) in its temporary workspace.

<a id="quick-start"></a>

## Run the demo

Python 3.11+ · Fictional shop · No API key

```bash
git clone https://github.com/2sao7sao/EvolveKB.git
cd EvolveKB
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python examples/customer_support_refund_agent.py
```

Look for `Decision: needs_review`, the evidence IDs and the trace ID. The temporary workspace disappears when the script finishes.

**Where it still falls short.** On a [ten-question document lookup pilot](docs/code-review-2026-11-27.md), plain BM25 found the right evidence more often. The question I’m exploring here is what an agent does *after* it finds a rule.

<a id="build-together"></a>

## Build with me

Try breaking the decision rule with one sentence.

```bash
python - <<'PY'
from evolvekb.procedures.refund_decision import _decide
print(_decide("My order arrived damaged 90 days ago. I have no photo."))
PY
```

It currently says `eligible`. The word “damaged” is enough to fool it. I’m looking for people who want to keep working on the gap between what a policy says and what an agent does.

[Bring a fictional policy exception](https://github.com/2sao7sao/EvolveKB/issues/new?template=eval_case.yml) and the decision you’d expect. Let’s turn it into a test, then try the next policy revision.

[Trace format](docs/RUNTIME_TRACE.md) · [Results](docs/experiment-log.md) · [Starter tasks](docs/STARTER_ISSUES.md) · [Contribute](CONTRIBUTING.md) · [Apache 2.0](LICENSE)

---

More experiments by [7SAO](https://github.com/2sao7sao) · [EvolveMemory](https://github.com/2sao7sao/EvolveMemory) · [Lean-4-Agent-Eval](https://github.com/2sao7sao/Lean-4-Agent-Eval)
