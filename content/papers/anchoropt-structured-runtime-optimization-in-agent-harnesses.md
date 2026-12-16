# AnchorOpt: Structured Runtime Optimization in Agent Harnesses

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.25069v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran
- Tags: agent
- Categories: cs.AI, cs.CL, cs.LG
- URL: http://arxiv.org/abs/2612.25069v1

## One-Sentence Summary
Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery.

进一步看，论文的核心做法或实验重点可以概括为：Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI, cs.CL, cs.LG

## Abstract Snapshot
Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization identifies consequential decisions from residual failures, while runtime boundaries constrain observable signals and feasible interventions. Second, the optimizer searches for local policies under available signals and expands the signal representation when search stalls. Third, accepted controllers are installed sequentially, with residuals re-mined and candidates evaluated against the evolving incumbent by their downstream task value. The resulting controllers have explicit runtime activation and execution semantics. Experiments on BFCL Agent Memory and AppWorld demonstrate improvements across multiple host models and environments. We further show that local runtime optimization can complement global prompt optimization, yielding additional gains when composed with GEPA. Finally, we evaluate optimization and deployment costs, cross-host transfer, repeated-execution reliability, and constraint-mitigation trade-offs.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
