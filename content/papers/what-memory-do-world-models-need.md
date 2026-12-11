# What Memory Do World Models Need?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.13504v2
- Published: 2026-12-08
- Updated: 2026-12-09
- Authors: Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- Tags: compression, context, long-term
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.13504v2

## One-Sentence Summary
Interactive video world models must preserve a scene's appearance and spatial layout on revisits.

## Introduction
这篇论文被纳入仓库，是因为它和 `compression, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Interactive video world models must preserve a scene's appearance and spatial layout on revisits.

进一步看，论文的核心做法或实验重点可以概括为：This requires earlier visual information, but retaining the growing history as memory is increasingly costly.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：compression, context, long-term
- 检索关键词命中：memory compression
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history as memory is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may discard information needed on a later revisit. These strategies offer complementary strengths: long-term summarization and detailed observation, respectively. However, combining them uniformly increases computational cost and can create competition for attention between overlapping representations of the same history. We therefore propose AptMem, an Adaptive Memory scheme that tailors each attention head's history using long-range summaries, visual detail, or both. In AptMem, the Summary Codec learns a compact key-value (KV) summary of long-range context, while the Exemplar Selector retains representative original KV entries for visual detail. At each attention computation, each head reads its assigned memory: exemplars, summaries, or both. To select the memory structure for each attention head, we also propose Response-based Head Allocation alongside Summary Codec training. For each head, we measure how exemplar-only, summary-only, and joint memory change its attention response relative to full history. These response errors and each memory form's KV storage guide candidate assignments, which we evaluate using whole-model response error and video quality while keeping the backbone frozen. On WBench, AptMem achieves higher aggregate quality than the evaluated memory-reduction baselines and comparable quality to full-history KV. Separate profiling shows lower latency and peak GPU memory than full-history KV. Our project page is https://aswhalefall.github.io/AptMem/

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
