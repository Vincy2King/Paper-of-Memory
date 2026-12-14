# ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.18323v1
- Published: 2026-12-11
- Updated: 2026-12-11
- Authors: Teng Wang, Qiqiang Lin, Hongjiang Chen, Jinxiang Xia, Jiamu Zhou, Xiaoyun Mo, Junjie Wu, Jiaye Wang, Yingyun Cui, Heyuan Huang, Jihong Wang, Xiangmou Qu, Jiaxin Yin, Mingzhi Wang, Jiadeng Huang, Yin Zhao, Haoyu Zhang, Weiwen Liu, Zhuosheng Zhang, Weinan Zhang, Xingyu Lou, Jun Wang
- Tags: agent, benchmark, compression
- Categories: cs.AI, cs.LG
- URL: http://arxiv.org/abs/2612.18323v1

## One-Sentence Summary
Building reliable mobile GUI agents for real-world deployment requires not only strong model capabilities but also continuous adaptation to evolving application environments and...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Building reliable mobile GUI agents for real-world deployment requires not only strong model capabilities but also continuous adaptation to evolving application environments and execution requirements.

进一步看，论文的核心做法或实验重点可以概括为：We present ColorGUI, a production-oriented mobile GUI agent system built on the co-evolution of the model and Harness.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression
- 检索关键词命中：memory compression
- 来源分类信息：cs.AI, cs.LG

## Abstract Snapshot
Building reliable mobile GUI agents for real-world deployment requires not only strong model capabilities but also continuous adaptation to evolving application environments and execution requirements. We present ColorGUI, a production-oriented mobile GUI agent system built on the co-evolution of the model and Harness. The Harness coordinates knowledge-conditioned planning, stepwise action generation, and asynchronous memory compression, while automated failure-driven knowledge evolution improves task execution through validated standard operating procedures (SOPs) without updating model parameters. To align training and deployment, we establish a Harness-aware data flywheel that collects real-device trajectories across more than 100 applications and continuously adapts training data to model and Harness updates. Our post-training pipeline combines decision-level offline RL, which optimizes the Operator using more than 150K training samples without additional application execution, with online RL, which jointly optimizes the Operator and Compressor through real-device rollouts on about 1.5K verifiable tasks across real applications and trace-grounded mock apps. To assess real-world capabilities and guide system evolution, we construct a user-oriented internal benchmark of 1,000 manually authored tasks across more than 80 applications, with multi-dimensional evaluation and structured failure analysis. Built on a 27B backbone, ColorGUI achieves success rates of 76.7% on our internal benchmark and 86.32% on the GUI-only split of MobileWorld without SOP assistance, outperforming all compared models and agents on both benchmarks. In a separate evaluation on 206 tasks selected through automated failure detection, SOP guidance improves success rate by 4.85 percentage points. Asynchronous dual-screenshot memory compression reduces mean step latency by 28.4%-50.2% over synchronous execution.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
