---
title: "Real-World Robot Eval Loop"
description: "Closed-loop evaluation architecture from real-world goals to diagnostic reports."
publishDate: "2026-12-15"
order: 1
---

## Why Real-World Robot Evaluation Is Different

Evaluating embodied robot agents in physical space is fundamentally harder than running static software benchmarks:

1. **Initial-State Drift**: Lighting, object pose, floor friction, and human traffic shift continuously across trials.
2. **Expensive Rollouts**: Physical execution cannot be blindly brute-forced; every trial must preserve complete episode evidence for offline re-scoring.
3. **Judge Optimism Bias**: Pure VLM judges exhibit systematic false-positive optimism on contact-rich and safety-critical tasks (as audited in *FailBench*) and can be gamed when honest actions fail checks (*The Vase Test*).

## The Five-Step Closed Loop

```text
Real-World Goal -> Benchmark -> Robot Agent Dev -> Robot Eval Harness -> Diagnostic Report
                                      ^                                         |
                                      +---------- Iterative Feedback -----------+
```

- **01 · Real-World Goal**: Only measure what informs a concrete deployment decision or pinpoints an actionable failure mode.
- **02 · Benchmark**: Pair capability tasks with safety red-lines; separate hard environmental invariants from allowed stochastic variation.
- **03 · Robot Agent Dev**: Lock exact code revision and configuration before running trials so cross-version comparisons remain valid.
- **04 · Robot Eval Harness**: Isolate infrastructure anomalies (network drops, hardware sleep, sensor timeout) from true agent failures; enforce physical safety gates.
- **05 · Diagnostic Report**: Report multi-trial consistency (`pass^k` alongside `pass@k`) and attribute every failure cleanly across initial state, harness scheduling, grading rubric, or agent capability.

## Cognitive Scaling: L1 / L2 / L3

Both human working memory (~4 chunks) and long-context language models degrade under raw detail overload (*Progressive Disclosure* & *Context Rot*):

- **L1 (Index)**: Crisp decision status, metric, and timestamp on the first screen.
- **L2 (Mechanism)**: Causal failure attribution and core technical mechanisms expanded on demand.
- **L3 (Evidence)**: Raw trajectory bundles, primary papers, and reproducible scripts one click away.
