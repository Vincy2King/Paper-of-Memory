# EpiStream: Utility-Aware Temporal Abstraction for Dense-Action Streams

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40515v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Kaize Tan, Ran Zhang, Yichao Feng, Matthew Heng Yujie, Dong Fang
- Tags: episodic
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2611.40515v1

## One-Sentence Summary
Video understanding is commonly built on action-triggered responses or scene-level aggregation, implicitly assuming clear temporal boundaries.

## Introduction
这篇论文被纳入仓库，是因为它和 `episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Video understanding is commonly built on action-triggered responses or scene-level aggregation, implicitly assuming clear temporal boundaries.

进一步看，论文的核心做法或实验重点可以概括为：This assumption breaks in dense-action streams such as gameplay and sports, where overlapping actions induce continuous latent dynamics without explicit transitions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Video understanding is commonly built on action-triggered responses or scene-level aggregation, implicitly assuming clear temporal boundaries. This assumption breaks in dense-action streams such as gameplay and sports, where overlapping actions induce continuous latent dynamics without explicit transitions. The challenge is further amplified in streaming settings, where models operate under strict causal constraints and must progressively construct episodic memory for downstream reasoning. Existing segmentation-based strategies therefore often produce fragmented or semantically mixed episodes, leading to degraded understanding. We present EpiStream, an online framework for utility-aware semantic episode formation in dense-action streams. Instead of detecting event boundaries, EpiStream learns when an evolving video prefix should be committed into an episode unit that maximizes downstream utility under limited memory budgets. The framework consists of three steps: (i) utility function design for semantic coherence, inter-episode distinctiveness, and downstream objectives; (ii) utility-optimal commit advantage construction from teaching signals; and (iii) peak-aware advantage learning for training a causal online commitment policy from prefix-only observations. Extensive experiments show that EpiStream substantially improves temporal semantic coherence and consistently benefits challenging downstream tasks, including real-time advice and player intention prediction.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
