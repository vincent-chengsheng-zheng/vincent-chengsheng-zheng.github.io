---
title: "01 · Early Foundations"
description: "Remote testbeds, photorealistic sim replicas, and blinded human arenas."
publishDate: "2026-12-15"
order: 2
---

> **4 verified primary sources** in this branch. Every link is checked directly against primary repositories / arXiv (`HTTP 200`).

### RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies
- **Published**: `2025-06-22` · **Venue**: CoRL 2025 / arXiv · **Focus**: `双盲成对竞技` · **[Primary Source](https://arxiv.org/abs/2506.18123)**
- **Core Mechanism**: 跨 7 家机构在真实 DROID/Franka 硬件上采用人类评测员双盲成对比较（A/B Test）给策略排位，直接启发了后续 ScaleEvals 与 RoboColosseum。

### Evaluating Real-World Robot Manipulation Policies in Simulation (SIMPLER)
- **Published**: `2024-05-09` · **Venue**: CoRL 2024 / Google · **Focus**: `Google · 虚实差距` · **[Primary Source](https://arxiv.org/abs/2405.05941)**
- **Core Mechanism**: 构建真实桌面环境的照片级与动力学对齐仿真副本，同时后续研究也揭示了其策略相关的虚实排位偏差（Sim-to-Real Ranking Gap）。

### Train Offline, Test Online: A Real Robot Learning Benchmark
- **Published**: `2023-06-01` · **Venue**: ICRA 2023 / arXiv · **Focus**: `集中硬件测试床` · **[Primary Source](https://arxiv.org/abs/2306.00942)**
- **Core Mechanism**: 集中式实体硬件云测试床，允许外部研究者远程提交策略在统一物理环境下运行，消除跨实验室硬件与摆场方差。

### Real Robot Challenge: A Robotics Competition in the Cloud
- **Published**: `2021-09-22` · **Venue**: NeurIPS 2021 / PMLR 2022 · **Focus**: `早期手工规则计分` · **[Primary Source](https://arxiv.org/abs/2109.10957)**
- **Core Mechanism**: 早期云端远程全自主真机评测先驱：在单一免人工复位台架上用手工定义的确定性物理状态规则自动计分。
