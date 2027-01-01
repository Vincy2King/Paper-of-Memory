# What Aggregate Accuracy Hides in Multimodal Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.50504v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Congwen Liang, Quan Zhou, Yaoyu Jiang, Zijun Long
- Tags: agent, benchmark, retrieval
- Categories: cs.CL, cs.CV, cs.IR, cs.LG
- URL: http://arxiv.org/abs/2612.50504v1

## One-Sentence Summary
A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory.

进一步看，论文的核心做法或实验重点可以概括为：Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.CV, cs.IR, cs.LG

## Abstract Snapshot
A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct inspection of stored textual claims neither generalizes across graphs, layered summaries, and visual pointers nor captures how retrieved images and text interact under bounded budgets. We introduce MM-MemAudit, an intervention-based framework that locates failures by testing how answers change under matched cutoffs and budgets, controlled image loads, and direct ground-truth history. Evaluating 11 systems and three open vision-language models across four benchmarks uncovers bottlenecks at every stage. In storage, once aligned cutoffs and captioners remove ranking reversals, five 8B summarization agents spend 3-4x as many write tokens across benchmarks yet fail to beat source-preserving LiteReopen across 20 comparisons, while raw pointers remain competitive under an 8K online cap. During retrieval on 8B WorldMemArena, raw frames raise mean accuracy by only 0.6 percentage points yet flip 20.8% of answers, with 76.5% canceling within subtasks. Controlled load tests show frames recover visual details but disrupt queries solvable from text alone. We therefore retrieve images only when text-only answers abstain, invoking images on 21.2% of queries while outperforming text-only and always-image retrieval by 2.8 and 1.7 percentage points on 2,987 held-out WorldMemArena queries. Finally, even when we supply completed state-transition histories directly on 8B WorldMemArena, 69%-83% of each system's errors persist. MM-MemAudit moves evaluation beyond single-score rankings toward answer-change and ground-truth history checks, guiding systems to preserve raw records, retrieve images selectively, and strengthen state reasoning.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
