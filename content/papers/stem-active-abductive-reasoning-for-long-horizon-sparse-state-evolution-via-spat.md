# STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03803v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Han Wu, Hongyu Chen, Hongyan Zhang
- Tags: agent, benchmark, context, episodic, retrieval
- Categories: cs.AI, cs.CV
- URL: http://arxiv.org/abs/2612.03803v1

## One-Sentence Summary
Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations.

进一步看，论文的核心做法或实验重点可以概括为：Unlike dense video understanding, this setting provides fragmented snapshots separated by long temporal gaps and acquired under varying conditions, requiring models to distinguish genuine state evolution from...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, episodic, retrieval
- 检索关键词命中：agent memory, episodic memory
- 来源分类信息：cs.AI, cs.CV

## Abstract Snapshot
Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations. Unlike dense video understanding, this setting provides fragmented snapshots separated by long temporal gaps and acquired under varying conditions, requiring models to distinguish genuine state evolution from observation-induced pseudo-change. Existing Video-LLMs, long-context VLMs, and retrieval-based memory systems remain limited because they assume temporal continuity, accumulate context indiscriminately, or retrieve evidence using generic semantic similarity. We propose Spatio-Temporal Episodic Memory (STEM), a training-free active abductive reasoning framework that separates evidence acquisition from report generation using uncertainty-triggered memory access, scale-decoupled spatio-temporal memory nodes, anchor-constrained retrieval, physics-aware gating, and retroactive consolidation. We further introduce Historical Abductive Spatio-Temporal Evolution (HASTE), a trajectory-level benchmark spanning remote sensing and longitudinal medical imaging, in which models must retrieve, validate, and integrate historical evidence into grounded evolution reports. Across three open-weight and two closed-API backbones and representative long-context, retrieval, graph-memory, and agentic-memory baselines, STEM improves temporal grounding, semantic alignment, key-event coverage, and logical coherence while generally reducing severe hallucinations and Inference Peak VRAM on open-weight backbones.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
