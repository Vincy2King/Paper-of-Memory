# A Landscape Theory of Association: Paths and Choices in Representation Space

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.43353v1
- Published: 2026-12-27
- Updated: 2026-12-27
- Authors: Yancheng Li, Tieliang Gong, Yifei Zheng, Yong-Jin Liu
- Tags: benchmark, retrieval
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.43353v1

## One-Sentence Summary
Association lets a cue activate related representations, supporting memory retrieval and flexible reasoning.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Association lets a cue activate related representations, supporting memory retrieval and flexible reasoning.

进一步看，论文的核心做法或实验重点可以概括为：Explaining this requires accounting for both how an association unfolds and why one destination is chosen over alternatives; similarity- or barrier-only accounts do not jointly explain both.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.LG

## Abstract Snapshot
Association lets a cue activate related representations, supporting memory retrieval and flexible reasoning. Explaining this requires accounting for both how an association unfolds and why one destination is chosen over alternatives; similarity- or barrier-only accounts do not jointly explain both. We introduce a landscape model in which modes of a representation density define associative states and calibrated gradient diffusion connects their basins. The model separates three quantities: fixed-duration reference-tube probabilities governed by the full Onsager-Machlup action, the weak-noise scale of direct escape set by exit barriers, and next-state choice obtained by normalizing competing exit rates. This links landscape geometry to associative paths and destination choices: local curvature shapes reference-tube preference, while competition among accessible destinations governs selection. Across controlled benchmarks and natural-language representations, simulations confirm barrier-governed escape and competing-exit scaling, a moving-tube PDE recovers full Onsager-Machlup path ordering where quadratic truncation fails, and a fixed-center weight intervention reverses the dominant destination. In anisotropic landscapes learned from natural text, 24D simulations confirm curvature-driven choice reversal beyond barrier-only predictions, and a 300D co-occurrence score reduces conditional perplexity by 11.3%-15.6% on held-out human free association over matched baselines.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
