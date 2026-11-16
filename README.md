# CoordCap

**English** | [中文说明](README.zh-CN.md)

**More Calls, Not Necessarily Better Coordination: A Budgeted Study of Multi-Principal Reasoning**

Hongchen Li · Institute for Advanced Study, Shenzhen University

**Accepted at COLM 2026 — The 2nd Workshop on Efficient Reasoning.**

[Paper / OpenReview](https://openreview.net/forum?id=xNdtZjgf7T) · [Quick start](#quick-start) · [Usage and protocol map](docs/USAGE.md) · [Citation](CITATION.cff)

## Overview

When one language-model service makes a decision for several people with different constraints and preferences, does spending more calls on verification improve coordination?

CoordCap studies this question in a finite catalogue of candidate plans. Deterministic local solvers score hard-constraint satisfaction, regret and Pareto efficiency, separating decision quality from the fluency of a model's explanation. The implementation includes task generation, independent solver checks, model-run orchestration and evaluation.

The accepted study compares **two API model routes and four prompt organizations across 80 tasks and 640 scored attempts**. A paired **24-task budget panel contains 144 records, including 48 reused baseline records**. In the evaluated blind, tool-free verification protocol, extra verification calls did not provide reliable coordination gains; the two-stage audit-and-revision condition increased cost and worsened pooled constraint violations and regret. This conclusion is specific to that protocol, not a general claim against tool-grounded verification or test-time reasoning.

The paper reports a failed validity gate for the budget ablation and accompanying sensitivity analyses and bounds. Read the [paper](https://openreview.net/forum?id=xNdtZjgf7T) for that qualification and model-conditional results.

## Quick start

From the repository root:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.lock.txt
python -m coordcap demo
```

On Windows, activate with `.venv\Scripts\activate`. Installation needs package access; the demo runs offline without API keys or model weights.

The demo uses a small educational task with two teams and four meeting plans. It displays constraint violations, utilities and regret, checks two solver implementations, and selects a reference plan. It demonstrates the scoring logic; it is not a reproduction of a paper experiment.

```bash
python -m coordcap demo --plan morning_over_budget
python -m coordcap demo --json
python -m coordcap --help
python -m pytest -q tests
```

## Code guide

| Path | Role |
|---|---|
| `coordcap/tasks.py`, `oracle.py`, `validation.py` | Task generation, reference solver and independent validation |
| `coordcap/compact_protocol.py`, `compact_runner.py`, `compact_evaluation.py` | Final-study compact decision protocol and execution/evaluation checks |
| `coordcap/verification_ablation.py` | Budget-verification contrast |
| `protocol_freeze.json`, `coordcap/runner.py`, `coordcap/evaluation.py` | Earlier full-output protocol; distinct from the final compact study |
| `scripts/`, `tests/` | Command-line tools and local software checks |

The historical `protocol_freeze.json` describes an earlier 288-instance matrix, not the accepted paper's 80-task study. The unified `evaluate` command also targets that earlier protocol. Use the [protocol map and input guide](docs/USAGE.md#protocol-map--协议区别) to select the matching implementation.

## Reproduction scope

This repository contains the Python implementation, public protocol configuration, orchestration scripts, dependency pins and CPU-only tests. Historical task manifests, provider responses, API caches and generated study results are not included. Recreating tasks does not recover the accepted study's frozen inputs, and the offline demo and tests do not reproduce its model results.

Provider-backed scripts require compatible external services, credentials and the corresponding input assets. A complete one-command reproduction of the paper is not supplied. See [usage and evaluation inputs](docs/USAGE.md).

## Citation and license

Use [CITATION.cff](CITATION.cff) or cite:

```bibtex
@inproceedings{li2026coordcap,
  title = {More Calls, Not Necessarily Better Coordination: A Budgeted Study of Multi-Principal Reasoning},
  author = {Li, Hongchen},
  booktitle = {COLM 2026 -- The 2nd Workshop on Efficient Reasoning},
  year = {2026},
  url = {https://openreview.net/forum?id=xNdtZjgf7T}
}
```

This is a **Workshop paper**. [Apache-2.0](LICENSE) covers author-owned code and original repository documentation. Papers, datasets, model weights, provider outputs and third-party assets are outside that grant; see [license scope](LICENSE_STATUS.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

## Maintenance and provenance

The accepted paper and scientific results are frozen; this repository receives software and documentation maintenance. Offline CI checks software behavior. The same-owner ResearchAuditKit integration checks repository integrity and does not certify scientific validity or experimental reproduction.

[Project status](PROJECT_STATUS.md) · [Asset provenance](ASSET_PROVENANCE.md) · [Public file manifest](PUBLIC_PROJECTION_MANIFEST.json) · [Changelog](CHANGELOG.md)
