# Agent Runaway Guard — Public Proof

[![proof-ci](https://github.com/zongsm-cmyk/agent-runaway-guard-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/zongsm-cmyk/agent-runaway-guard-demo/actions/workflows/ci.yml)

**External directory listing:** [Agent Runaway Guard Kit on AI Agents Info](https://www.aiagentsinfo.com/directory/agent-runaway-guard-kit) (community-submitted on 8 Nov 2026; **not** an independent review or customer endorsement). The free trace preflight below remains usable without a purchase.

**Compare all three original developer kits:** [English product comparison](https://shop.askouresystems.com/offers/?utm_source=github&utm_medium=organic&utm_campaign=agent_demo_offers). The store links to individual Gumroad checkout pages.

Small, runnable proof for two failure modes that make autonomous AI agents expensive:

1. repeated identical tool calls;
2. projected LLM spend that crosses a run budget.

This repository is intentionally small. It proves the integration pattern without publishing the
commercial kit's cycle detector, retry-storm guard, regression CLI, synthetic replay corpus,
incident tooling, or full QA package.

## Evaluate AI agent loop detection and cost-control tools

If you are comparing AI agent loop detection or LLM API cost-control tools for your Python workflow, start with the free proof and compare its scope with the optional runtime protection kit:

- [Inspect a historical agent trace offline](#new-free-offline-trace-preflight-post-run) to identify repeated tool calls and simple alternating patterns.
- [Run the Python pre-dispatch proof](#run-it) to see how an identical tool call can be blocked before execution.
- [Compare the full runtime guard features](#why-this-matters) and [review the commercial kit](#full-kit) if you need additional loop, retry and budget controls.

## New: free offline trace preflight (post-run)

Have a suspicious agent execution log? Run the [free Agent Loop Trace Preflight](docs/TRACE_PREFLIGHT.md) against the included synthetic JSONL example or a **sanitized, normalized** event trace. It identifies repeated identical calls and simple A→B→A→B patterns **after a run**, without making API calls or printing tool arguments.

```bash
python trace_preflight.py examples/agent_trace_sample.jsonl --json
```

This is not a production guard or native Claude Code log importer. For **pre-dispatch** runtime protection, see the separate [$24 commercial kit](https://mhamedasskoure.gumroad.com/l/agent-runaway-guard-kit?utm_source=github&utm_medium=free_trace&utm_campaign=agent_trace_launch_20261108).

## Try the free proof, then choose the full kit

This public demo is intentionally free and runnable in Python. It reproduces a repeated-tool-call guard so you can inspect the behavior **before spending anything**.

If that is the failure mode you need to control, the optional [Agent Runaway Guard Kit ($24)](https://mhamedasskoure.gumroad.com/l/agent-runaway-guard-kit?utm_source=github&utm_medium=free_demo&utm_campaign=agent_guard_first_sale_20261108) adds the documented local loop, retry-storm and budget-boundary checks plus regression resources. The demo does not establish any production cost savings or guarantee it can prevent every kind of runaway execution.

## Related LLM provider reliability: a different failure boundary

The free demo above addresses **agent tool-call loops and execution budgets**. It does *not* implement LLM API-provider fallback. For a different failure mode—repeated provider timeouts, failed model requests, and recovery probing—see Askoure Tools' optional standalone Python toolkit:

- [LLM Reliability Rescue Kit — $7 with EARLY30DEV (regular $10)](https://mhamedasskoure.gumroad.com/l/lujvp/EARLY30DEV?utm_source=github&utm_medium=organic&utm_campaign=agent_guard_related_20261124). Includes circuit-breaker, provider-fallback and SQLite dead-letter queue examples, tests and documentation.
- [Agency Tech Master Bundle — $15.33 with EARLY30DEV (regular $21.90)](https://mhamedasskoure.gumroad.com/l/ktkuv/EARLY30DEV?utm_source=github&utm_medium=organic&utm_campaign=agent_guard_related_20261124). Adds the separate CleanQuote Estimation System and an operations manual.

These are separate one-time digital products, not included in this public repository or in the Agent Runaway Guard commercial kit. Coupon is specific to eligible products; check the final total and any applicable taxes at checkout. Run example code in staging and adapt it to your own providers before production use.

## Run it

```bash
python demo.py
```

Expected behavior: the third identical tool call is blocked before execution.

## Test it

```bash
python -m pip install pytest
python -m pytest -q
```
## Why this matters

A provider-level spend limit is useful, but it cannot tell you that one workflow is stuck repeating
the same action. A max-iterations setting is also blunt: it can waste budget inside a short loop.

The full commercial kit combines:

- canonical tool-call fingerprints;
- identical and 2–3 step cyclic-loop detection;
- retry-storm budgets;
- pre-dispatch call/token/cost/time limits;
- integer micro-dollar accounting;
- cost/token/LLM-call/tool-call CI regression gates;
- a 14-case synthetic failure-trace replay corpus;
- integration and incident documentation.

## Full kit

Agent Runaway Guard Kit v1.0.0:
https://mhamedasskoure.gumroad.com/l/agent-runaway-guard-kit?utm_source=github&utm_medium=organic&utm_campaign=winner_validation_20261025&utm_content=agent_runaway_demo_readme

Launch price: $24.