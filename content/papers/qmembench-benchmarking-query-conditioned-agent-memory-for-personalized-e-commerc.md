# QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33267v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Jiaxuan Shen, Yupei Yang, Xuefeng Li, Huanhuan Li, Wenxia Li, Lin Yang, Wanxi Deng, Chong Ma, Shikui Tu
- Tags: agent, benchmark
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.33267v1

## One-Sentence Summary
Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions.

进一步看，论文的核心做法或实验重点可以概括为：However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We introduce QMemBench, a benchmark for directly evaluating query-conditioned agent memory in personalized e-commerce. Built from de-identified real-world order histories and queries from a large-scale instant-retail platform, the benchmark evaluates whether a memory system serves information that is both historically supported and relevant to the current query. Each instance is paired with a query-specific target memory, enabling multi-level evaluation at the parameter, semantic, slot, and preference-dimension levels. Experiments across five agent memory systems and reference baselines reveal substantial differences across systems, evaluation levels, and preference dimensions. We further validate the benchmark in a real-world production setting using an independently developed production-side memory evaluation protocol. Together, these results establish QMemBench as a direct and practically grounded evaluation framework for agent memory in personalized e-commerce.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
