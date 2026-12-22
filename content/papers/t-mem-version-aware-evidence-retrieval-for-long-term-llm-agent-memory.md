# T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.34037v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Jinying Xiao, Bin Ji, Jianling Li, Xiaopeng Li, Shasha Li, Xiaodong Liu, Jun Ma, Luxiang Guo, Jie Yu
- Tags: agent, context, long-term, retrieval
- Categories: cs.IR, cs.AI
- URL: http://arxiv.org/abs/2612.34037v1

## One-Sentence Summary
Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time.

进一步看，论文的核心做法或实验重点可以概括为：Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize semantic relevance.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, long-term, retrieval
- 检索关键词命中：agent memory, long-term memory, memory retrieval
- 来源分类信息：cs.IR, cs.AI

## Abstract Snapshot
Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time. Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize semantic relevance. Consequently, retrieved records may be topically relevant yet have been superseded by later updates. To address these limitations, we propose T-MEM, a version-aware framework that preserves both factual evidence and its evolution. T-MEM formulates long-term memory retrieval as constructing a reliable evidence context for inferring the user's current state. During memory construction, it canonicalizes extracted facts, organizes them into semantic slots and fact families, and maintains version chains that indicate whether a newly observed fact confirms an earlier one, remains valid alongside it, or supersedes it. During retrieval, T-MEM grounds each query into structured constraints and adaptively combines structural retrieval with complementary semantic retrieval. It then packages the selected facts with their source events and provides a confidence signal to identify cases where the available evidence is insufficient or inconsistent. Experiments on LoCoMo and LongMemEval-S with two LLM backbones show that T-MEM achieves the strongest overall performance, with maximum relative gains of 6.3% and 18.9% over the strongest baselines, respectively. It also consistently provides more trustworthy retrieval results while maintaining compact contexts and moderate retrieval latency. Ablation studies show that version-aware organization and structural retrieval improve evidence quality.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
