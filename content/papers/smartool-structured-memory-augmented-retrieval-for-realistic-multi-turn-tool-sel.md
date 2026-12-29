# SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool Selection

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.42692v1
- Published: 2026-12-26
- Updated: 2026-12-26
- Authors: Guancen Li, Kailong Wang, Ling Shi, Yongxin Zhao
- Tags: benchmark, context, retrieval
- Categories: cs.IR
- URL: http://arxiv.org/abs/2612.42692v1

## One-Sentence Summary
Large tool libraries require information retrieval (IR) models to narrow tool candidates before LLM processing.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large tool libraries require information retrieval (IR) models to narrow tool candidates before LLM processing.

进一步看，论文的核心做法或实验重点可以概括为：In realistic multi-turn tool-use interactions, the current user request may omit evidence needed for the tool call, making accurate tool retrieval depend on whole context.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, retrieval
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.IR

## Abstract Snapshot
Large tool libraries require information retrieval (IR) models to narrow tool candidates before LLM processing. In realistic multi-turn tool-use interactions, the current user request may omit evidence needed for the tool call, making accurate tool retrieval depend on whole context. Existing context-retrieval methods are not tailored to multi-turn tool use, while current benchmarks, featuring short histories and easily distinguishable gold tools, make this limitation difficult to detect. We present SMARTool, a context retrieval framework that organizes interaction history into typed, independently selectable records and ranks them by retrieval utility. To make this utility observable, we construct a stress setting that combines long histories with confusable, non-substitutable tools. Our Counterfactual Utility Learning (CUL) uses a frozen teacher to measure each record's effect on target-tool recall and distills this signal into a lightweight selector. SMARTool raises in-domain Recall@10 from 44.46 to 49.58 over query-only retrieval. More notably, under a one-record budget on T1, it achieves 40.74 Recall@10, outperforming the strongest evaluated relevance scorer by 20.56 points averaged across BGE and E5, while also improving two downstream pipelines without retraining.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
