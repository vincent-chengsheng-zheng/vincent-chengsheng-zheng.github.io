---
title: "Why Robot Agents Need Deterministic Harnesses"
description: "Separating harness false-positives, optimistic VLM judges, and real physical capability gaps."
publishDate: "2026-12-15"
tags:
  - robot-evaluation
  - embodied-ai
  - harness
comment: false
---

As multimodal models move from passive chat boxes into physical robots, **evaluation** becomes the primary bottleneck between impressive single-take videos and dependable daily operation.

Three principles guide this knowledge base:

1. **Falsify the Harness First**: Network jitter, sensor dropouts, or stale state frequently masquerade as policy failures. Infrastructure anomalies must be isolated out of the agent failure denominator.
2. **Guard Against Judge Optimism**: Recent cross-benchmark audits (*FailBench*, *The Vase Test*) show that off-the-shelf VLM judges hit an accuracy ceiling around `0.77` and exhibit strong optimism bias on physical rollouts. Deterministic physical end-state checks remain essential.
3. **Measure Consistency (`pass^k`), Not Luck (`pass@k`)**: One successful trial proves possibility; consecutive zero-intervention completions prove deployability.

Explore the full **[Robot Evaluation Knowledge System](/docs/framework/overview)** and **[32+ Paper Literature Map](/docs/literature/overview)**.
