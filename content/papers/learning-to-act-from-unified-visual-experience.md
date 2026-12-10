# Learning to Act from Unified Visual Experience

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.13253v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Bo Yue, Wenlve Zhou, Hengyan Liu, Ruixiang Wang, Yongyi Su, Guanren Qiao, Shuliang He, Wei Gao, Xiaofen Xing, Guiliang Liu, Kui Jia
- Tags: benchmark, context, retrieval
- Categories: cs.RO, cs.AI
- URL: http://arxiv.org/abs/2612.13253v1

## One-Sentence Summary
While natural language provides a compact interface for task specification, it depends on aligned text annotations and leaves scene-specific geometry and interaction dynamics...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：While natural language provides a compact interface for task specification, it depends on aligned text annotations and leaves scene-specific geometry and interaction dynamics implicit.

进一步看，论文的核心做法或实验重点可以概括为：Visual inputs, by contrast, naturally capture these cues across execution histories, demonstrations, and future frames; yet existing methods often restrict visual context to a fixed semantic role (e.g., demonstration,...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.RO, cs.AI

## Abstract Snapshot
While natural language provides a compact interface for task specification, it depends on aligned text annotations and leaves scene-specific geometry and interaction dynamics implicit. Visual inputs, by contrast, naturally capture these cues across execution histories, demonstrations, and future frames; yet existing methods often restrict visual context to a fixed semantic role (e.g., demonstration, execution history, or goal images) or require action-labeled trajectories, fragmenting how heterogeneous experience is accumulated for visuomotor control. Rather than engineering separate modules per visual role or source, we reframe task and state conditioning around a unified, purely image-based interface and hypothesize that supervising target action prediction over it induces interaction representations that transfer across information sources, conditioning roles, and embodiments. We serialize current views and task-relevant visual experience into a sequential visual experience stream and propose the Visual Experience Transformer (VET), which combines shared per-frame DINO encoding, causal temporal aggregation, and streaming key--value caching. Preliminary evaluations of our 0.5B VET-Policy across manipulation, perturbation, and memory-oriented benchmarks show promising multi-task competence and early-evidence memory retrieval. Pretraining on VITRA egocentric experience demonstrates representation transfer through both faster downstream adaptation and transfer across policy architectures, while feeding auxiliary depth images through the same visual pathway improves robustness without architectural changes.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
