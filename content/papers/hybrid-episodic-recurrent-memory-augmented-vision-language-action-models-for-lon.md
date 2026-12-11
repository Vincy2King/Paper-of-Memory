# Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14495v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Jiacong Zhou, Jiaxu Miao, Yourun Lin, Tian Xu, Xiaoxing You, Jun Yu
- Tags: context, episodic, retrieval
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.14495v1

## One-Sentence Summary
Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon...

## Introduction
这篇论文被纳入仓库，是因为它和 `context, episodic, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, episodic, retrieval
- 检索关键词命中：episodic memory, memory augmented, memory-augmented, working memory
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To address these limitations, we propose \textbf{HERM-VLA}, a Hybrid Episodic-Recurrent Memory Vision-Language-Action model that pairs a compact working state with fine-grained episodic memory accessed through query-dependent retrieval. The \textbf{Recurrent Working Memory} summarizes task progress in a small latent state updated at every decision, while the \textbf{Episodic Evidence Memory} stores backbone visual representations of past camera views. The backbone accesses this memory through hybrid memory attention in several layers, where each attention query attends to the current context together with a fixed number of the most relevant stored views. This hybrid design allows HERM-VLA to maintain temporal continuity and retrieve task-relevant evidence on demand, while keeping the token-level attention cost constant as the history grows. Extensive experiments on RMBench show that HERM-VLA surpasses the strongest prior method by 15.8 points in average success rate, demonstrating its effectiveness.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
