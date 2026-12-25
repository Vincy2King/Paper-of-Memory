# Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.41020v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Guoquan Qi, Zhilin He, Hongming Zhang, Bo Xu
- Tags: agent, benchmark, compression, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.41020v1

## One-Sentence Summary
When a language agent's history exceeds its context budget, selecting what to retain is challenging because message-level scores can favor repeated information, while pairwise...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：When a language agent's history exceeds its context budget, selecting what to retain is challenging because message-level scores can favor repeated information, while pairwise values can miss redundancy that emerges...

进一步看，论文的核心做法或实验重点可以概括为：Existing methods retrieve memories using recency, importance, and relevance, page information between active context and external memory, and link memory notes.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression, context
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.AI

## Abstract Snapshot
When a language agent's history exceeds its context budget, selecting what to retain is challenging because message-level scores can favor repeated information, while pairwise values can miss redundancy that emerges only across larger sets. Existing methods retrieve memories using recency, importance, and relevance, page information between active context and external memory, and link memory notes. However, they remain limited in certifying whether a fixed-size selection preserves task information carried jointly across messages. We introduce Certified Escalation (CE), which uses a certificate to establish when a fixed-size selection maximizes retained task information. We first characterize a hierarchy of surface, pairwise, and joint queries that guides CE to detect redundancy through pairwise comparisons, check representatives with a joint certificate, and trigger a targeted audit upon rejection. Under exact queries, acceptance guarantees optimality for monotone submodular objectives, while auditing recovers an optimum on the analyzed recap and disjoint copy-plus-recap families. With prompted judges, the same check provides a practical stopping test for language agents. We further separate selection omission from compression loss under a shared word budget, showing why compression alone cannot recover information lost during selection. Across controlled tasks and agent benchmarks, CE improves answer accuracy and evidence retention over query-agnostic compression.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
