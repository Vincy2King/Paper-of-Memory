# When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.38552v1
- Published: 2026-12-23
- Updated: 2026-12-23
- Authors: Takumi Yamaguchi, Kazuki Takasan, Daisuke Hashimoto
- Tags: benchmark, context, episodic, retrieval
- Categories: cs.IR, cs.AI
- URL: http://arxiv.org/abs/2612.38552v1

## One-Sentence Summary
Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, episodic, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical.

进一步看，论文的核心做法或实验重点可以概括为：In enterprise settings, a natural application is supporting decision-making over meeting archives.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, episodic, retrieval
- 检索关键词命中：episodic memory
- 来源分类信息：cs.IR, cs.AI

## Abstract Snapshot
Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical. In enterprise settings, a natural application is supporting decision-making over meeting archives. Such archives face two distinct retrieval needs: gathering broad evidence across meetings, and finding historical precedents from a current situation and task alone. Unstructured summaries blend context, actions, and outcomes into one vector, whereas open entity-relation graphs add extraction and LLM cost without fixed type boundaries. We study a Schema-Fixed, Content-Open neuro-symbolic episodic memory that structures episodes into utterance-grounded Situation ($S$), Task ($T$), Action ($A$), and Result ($R$) types, forming the STAR schema, and extracts STAR-typed concept tags separately from $S$ and $T$ at write time. Across two within-series dense-retrieval benchmarks on 55 International Computer Science Institute (ICSI) meetings totaling 1,145 episodes, structuring reveals a task- and budget-dependent trade-off. For broad evidence gathering, unstructured summaries achieved the highest criterion recall under dense retrieval at the largest retrieval budget we tested, whereas BM25 and hybrid search showed no such advantage. In an exploratory precedent-retrieval study, combining episode text with concept tags from STAR's $S$ and $T$ fields achieved the highest Recall@1 in our main comparison. STAR $S,T$ tags also substantially beat untyped summary tags, and swapping $S,T$ alignments reduced Recall@1. These results suggest typed schemas best serve queries targeting specific episode parts, while unstructured text remains a strong default for broad dense evidence gathering. Finally, we share an enterprise use case and preliminary expert evaluation on real organizational decision-support data.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
