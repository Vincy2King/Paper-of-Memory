# Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.51072v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Achira Lin, Chao Zhang
- Tags: long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.51072v1

## One-Sentence Summary
Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems...

## Introduction
这篇论文被纳入仓库，是因为它和 `long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems unable to work together.

进一步看，论文的核心做法或实验重点可以概括为：We propose RED, a framework partitioning memory access by consumed inputs and output purpose into three independently designable, reusable units: Retrieve (R), Expand (E), and Decide (D).

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems unable to work together. We propose RED, a framework partitioning memory access by consumed inputs and output purpose into three independently designable, reusable units: Retrieve (R), Expand (E), and Decide (D). Changing the design unit requires evaluation to change in step: rather than relying mainly on question-answering (QA) accuracy, which entangles stages, we measure candidate-pool and final-delivery completeness on fixed upstream inputs alongside QA. With this distinction, redesigning HippoRAG 2 and SimpleMem through RED exposes attribution errors while surpassing both native systems in QA and cutting build-and-query API cost by over 92%. Across 18 single-pass cross-system combinations, R, E, and D main effects explain 88.8% of delivery variance, with ReFind-style expansion consistently beating deeper retrieval on multi-hop queries. Comparing pointwise rerankers, SetR-style prompting, and decision models inside D guides two systems: RED-Compose for multi-hop-heavy settings and RED-Direct when multi-hop queries are less common. Both surpass all three native baselines on the 469-question suite; on an expanded 997-question LoCoMo evaluation, RED-Compose leads all native baselines on both readers, cutting SimpleMem's frontier-reader cost by 56% overall and gaining +5.7-8.2 pp on all 280 multi-hop items. In designing memory access, the central question is no longer how to build a whole system from scratch, but how to design, advance, and compose R, E, and D.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
