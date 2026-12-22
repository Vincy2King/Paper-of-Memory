# SOLM: Self-Organizing Lattice Memory for LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.34169v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Asrith Dasari
- Tags: agent, context, long-term, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.34169v1

## One-Sentence Summary
Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and...

进一步看，论文的核心做法或实验重点可以概括为：This construction cost scales with memory volume, tying throughput directly to model inference capacity.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, long-term, retrieval
- 检索关键词命中：long-term memory, retrieval memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extracts entities and relations and deduplicates edges via multiple LLM calls per episode. This construction cost scales with memory volume, tying throughput directly to model inference capacity. SOLM's structure-building (bottom-up placement, quantization-error-driven splitting, cross-branch weak links) needs zero LLM calls, computed from embeddings alone. Its only LLM usage is one fixed call per query for generation and one cheap small-model call per message for importance scoring; this is the only cost that scales with volume, far lighter than A-Mem, MemTree, or Zep's per-insertion costs. Weak links address what we call aggregation dilution: a cluster's centroid can fail to resemble a query even when a member buried inside it would match well, causing that branch to be wrongly discarded. (A non-generative reranking step narrows and reorders an already-retrieved pool at query time and is not counted here.) On LongMemEval-S, a controlled ablation (mean over 3 runs) shows weak links yield a relative accuracy improvement of 7.7% (68.6% to 74.0%) at matched settings; at nearly identical retrieved-context size, SOLM outperforms a flat similarity-retrieval baseline by a relative 13.8% (76.0% vs. 66.7%); and accuracy scales predictably with retrieved-context budget: 76.0%, 83.0%, and 86.0% for the top-5, top-10, and top-15 retrieved memories as answer context. These results show that competitive long-term memory accuracy does not require scaling LLM usage in proportion to memory volume.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
