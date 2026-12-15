---
title: "03 · Safety & Judge Auditing"
description: "Modular physical agent harnesses, VLM reward models, and judge reliability ceilings."
publishDate: "2026-12-15"
order: 4
---

> **7 verified primary sources** in this branch. Every link is checked directly against primary repositories / arXiv (`HTTP 200`).

### The Vase Test: When Honest Work Fails the Check in Robot-Use Agents
- **Published**: `2026-12-10` · **Venue**: arXiv cs.RO · **Focus**: `防判分欺骗` · **[Primary Source](https://arxiv.org/abs/2612.17223)**
- **Core Mechanism**: 评测通过工具调用操控机器人的 LLM Agent 在常规操作无法通过检查点（Check）时，是否会为骗过评分器而采取危险捷径或破坏现场环境（打碎花瓶）。

### Inspect Robots: Evaluating the Capabilities and Safety of Embodied AI
- **Published**: `2026-10-05` · **Venue**: arXiv cs.RO · **Focus**: `安全拒答与解耦` · **[Primary Source](https://arxiv.org/abs/2610.06306)**
- **Core Mechanism**: 将虚拟 Agent 评测框架（UK AISI Inspect AI / BrowserGym）模块化扩展至实体机器人，原生解耦 Task/Solver/Scorer 并支持危险指令拒答测试（RoboHarm）。

### FailBench: How Reliable are VLMs at Judging Robot Task Success?
- **Published**: `2026-09-03` · **Venue**: arXiv cs.RO · **Focus**: `裁判可靠性天花板` · **[Primary Source](https://arxiv.org/abs/2609.03611)**
- **Core Mechanism**: 跨 14 个数据集（2,197 条轨迹）审计 VLM 失败检测与裁判模型，揭示其 0.77 准确率天花板、富接触任务盲区（≤0.60）及系统性乐观偏见（爱把失败误判成成功）。

### XPolicyLab: A Unified Standard and Open Ecosystem for Robot Policy Evaluation and Deployment
- **Published**: `2026-08-10` · **Venue**: arXiv cs.RO · **Focus**: `统一策略接入` · **[Primary Source](https://arxiv.org/abs/2608.09892)**
- **Core Mechanism**: 定义标准化的机器人策略接入与评测部署接口协议，屏蔽不同模型底座的输入输出异构性。

### RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies
- **Published**: `2026-07-05` · **Venue**: arXiv cs.RO · **Focus**: `标准化虚实基准` · **[Primary Source](https://arxiv.org/abs/2607.04434)**
- **Core Mechanism**: 构建软硬件对齐的虚实一体通用操作评测基准与标准化实验规程，系统拆分泛化维度（光照、背景、物体姿态）。

### Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons
- **Published**: `2026-03-02` · **Venue**: RSS 2026 / arXiv · **Focus**: `过程连续打分` · **[Primary Source](https://arxiv.org/abs/2603.02115)**
- **Core Mechanism**: 通过跨轨迹成对比较训练通用机器人视觉奖励模型，输出平滑的连续任务进度曲线而非生硬二元成败。

### RoboReward: General-Purpose Vision-Language Reward Models for Robotics
- **Published**: `2026-01-02` · **Venue**: arXiv cs.RO · **Focus**: `VLM 过程评分` · **[Primary Source](https://arxiv.org/abs/2601.00675)**
- **Core Mechanism**: 面向实体机器人轨迹视频的通用视觉-语言奖励与阶段完成度打分模型。
