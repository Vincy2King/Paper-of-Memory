# QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44536v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Yang Wei, Haoyu Huang, Yisen Gao, Jiaxin Bai, Yangqiu Song
- Tags: agent, benchmark, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.44536v1

## One-Sentence Summary
Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory.

进一步看，论文的核心做法或实验重点可以概括为：Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expose its defects. We study knowledge self-improvement, where a deployed KB improves using only itself and its corpus, and present QCover, which refines a KB with synthesized queries. QCover has three components: (1) a coverage-guaranteed partition that exploits the near-tree structure of LLM-extracted KBs to divide a KB into regions that fit one LLM call, with a two-sided bound on their coverage, (2) defect-oriented query synthesis that targets possibly missing or incorrect facts in each region, and (3) region-batched refinement that processes all queries of a region in one call, so refinement takes one batch per region. Experiments on four benchmarks with four retrievers show that QCover consistently improves downstream performance and outperforms strong baselines on questions unseen during refinement, while using no benchmark questions for refinement.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
