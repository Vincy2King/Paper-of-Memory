# Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14626v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Qixuan Sun, Yue Que, Bowei He, Li Yifei, Wenchang Situ, Dihang Yang, Qinglong Yang, Jin Guo, Chen Ma
- Tags: agent, benchmark, context, conversation, long-term, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.14626v1

## One-Sentence Summary
Long-term memory is essential for agents operating across extended interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory is essential for agents operating across extended interactions.

进一步看，论文的核心做法或实验重点可以概括为：Recent systems increasingly implement this capability through elaborate architectures, including graphs, hierarchies, operating-system abstractions, and multi-agent controllers.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Long-term memory is essential for agents operating across extended interactions. Recent systems increasingly implement this capability through elaborate architectures, including graphs, hierarchies, operating-system abstractions, and multi-agent controllers. However, many still construct memory by extracting atomic records from individual turns or overlapping windows and reconnecting them afterward. This atomize-then-reconnect workflow creates two problems. First, reliable extraction often requires surrounding dialogue, so the same context is repeatedly supplied across generative writes, increasing construction cost. Second, separately writing facts extracted from the same local event within a complex memory architecture can scatter atomic evidence across different memories, discarding natural temporal locality without ensuring accurate reconnection. To jointly address both problems, we introduce Multi-Granular Tree Memory (MGTM), a simple two-level architecture built around temporal locality. MGTM partitions the interaction stream into disjoint adjacent write units. Each unit is processed once to produce a parent summary and its atomic child facts. At query time, a summary hit contributes all child facts to the candidate pool, while dense and BM25 retrieval supplies cross-unit evidence. This design reduces write cost while exploiting temporal locality. Across three benchmarks spanning textual and visual memory, MGTM achieves leading LLM-judge scores using at most 22.3% of the write-stage generative tokens of many comparably accurate memory baselines, showing that efficient long-term memory need not require complex global structures.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
