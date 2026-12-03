# WMem: Learning to Remember by Modeling Memory Dynamics with World Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.41270v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Huizu Lin, Tao Huang, Peixi Wu, Chengkai Huang, Zijie Liu, Xiangyu Yu, Jitong Song, Yansong Peng, Hebei Li, Lina Yao, Xiaoyan Sun
- Tags: agent, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.41270v1

## One-Sentence Summary
Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably.

进一步看，论文的核心做法或实验重点可以概括为：Heuristic strategies may discard valuable memories, while learning-based approaches discover update policies through trial-and-error feedback.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably. Heuristic strategies may discard valuable memories, while learning-based approaches discover update policies through trial-and-error feedback. Even successful policies can mistakenly remove important information during individual updates, with such errors going unnoticed when the discarded memories happen not to be needed for downstream answers. Without assessing memory changes at each update, methods struggle to provide fine-grained feedback for reliable memory evolution. To address these challenges, we introduce WMem, a framework that learns memory-update policies through world modeling and step-level predictive feedback. WMem comprises three complementary components: World Modeling for Memory Dynamics, Step-Level Predictive Feedback, and Memory Damage Check. The Memory World Model shares parameters with the policy and predicts whether information will be preserved, revised, or absent after the next update, using supervision from observed trajectories. Step-Level Predictive Feedback leverages prediction accuracy to guide the policy toward more appropriate update decisions for individual memory units, weighting guideline scores by the likelihood of observed memory dynamics. Memory Damage Check assesses changes against dialogue evidence and penalizes unsupported revisions, unjustified omissions, and loss of contextual conditions. Experiments on PersonaMem, PrefEval, and PersonaBench demonstrate substantial overall improvements over strong baselines across extended interaction histories and noisy contexts.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
