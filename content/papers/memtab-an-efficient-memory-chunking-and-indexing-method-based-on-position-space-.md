# MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.37442v1
- Published: 2026-11-27
- Updated: 2026-11-27
- Authors: Rui Ding, Yuren Mao, Yunjun Gao
- Tags: agent, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.37442v1

## One-Sentence Summary
Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then rewrite the chunks into summaries, graphs,...

进一步看，论文的核心做法或实验重点可以概括为：In practice, fixed cuts ignore where topics actually shift in unstructured memory text, and rewriting irreversibly discards original content.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then rewrite the chunks into summaries, graphs, or trees. In practice, fixed cuts ignore where topics actually shift in unstructured memory text, and rewriting irreversibly discards original content. To address both, we introduce Memory Tabs, which segments a long memory by semantics, pairs each chunk with a concise retrieval cue, and leaves the source text unmodified. Then, we formulate its construction as a combinatorial optimization problem, and propose MemTab, a 154M dual-pointer network that chunks a memory and builds an index for each chunk without any LLM call. On LoCoMo and LongMemEval-S, MemTab reaches 73.83% and 84.20% QA accuracy and 90.71% and 96.39% Recall@10, outperforming other memory baselines. The MemTab model weights are available on https://github.com/ZJU-LLMs/MemTab.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
