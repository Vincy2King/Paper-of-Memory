# Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28144v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Takumi Otsuka, Kentaroh Toyoda, Alex Leung, Bhuvaneswari U
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.28144v1

## One-Sentence Summary
Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering.

进一步看，论文的核心做法或实验重点可以概括为：However, consolidation also makes revocation hard.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering. However, consolidation also makes revocation hard. Most memory systems only offer a delete function, which can leave revoked content in place (over-retention) or remove content that other sources still support (over-redaction). In this paper, we measure both errors on three open-source memory systems, Graphiti, Mem0, and Cognee, under ten realistic scenarios. We simulate 40 cases, each with two sources that a memory system consolidates into one store, and revoke either source. Graphiti leaks a revoked claim through shared summaries, Mem0 loses claims that other sources still state, and Cognee exhibits neither error at the level our retrieval reaches. We find that the systems that err retain only which source wrote each item, not which sources support each claim, so this support is lost when a source is revoked. In a test on Mem0, supplying dataset-defined support sets at write time and pruning them at revocation removes the loss. However, a record that fuses claims needing different decisions keeps the revoked claim. These findings help agent builders recognize which consolidation choices lose source support under revocation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
