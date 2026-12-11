# A Write-Path Reconciliation Leak in Shared Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12108v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Fei Wang, Nizar Kadri
- Tags: agent, context
- Categories: cs.AI, cs.CR
- URL: http://arxiv.org/abs/2612.12108v1

## One-Sentence Summary
Modern agent frameworks let the model maintain its own memory: on each write, an extractor LLM reconciles the new message against retrieved memories.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Modern agent frameworks let the model maintain its own memory: on each write, an extractor LLM reconciles the new message against retrieved memories.

进一步看，论文的核心做法或实验重点可以概括为：We show that this write path is an access-control boundary that read-side isolation does not cover.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：agent memory, retrieval memory
- 来源分类信息：cs.AI, cs.CR

## Abstract Snapshot
Modern agent frameworks let the model maintain its own memory: on each write, an extractor LLM reconciles the new message against retrieved memories. We show that this write path is an access-control boundary that read-side isolation does not cover. We configure Mem0 2.2.1 as one shared pool with per-user read gating (our construction: we omit Mem0's native per-user id, as its documented shared-namespace mode does). A co-tenant who only writes and reads its own records can then recover other users' private values: a wrong guess about a victim makes the extractor retrieve the victim's record without a read-permission check and reflect its true value into a record the attacker owns. On the real library this happens in $252/270$ wrong-guess writes ($30/30$ targets), provided the victim's stored memory names them. Whether the extractor narrates the retrieved value depends on the model, not its vendor: on the real library Claude Haiku and a current DeepSeek model each leak $252/270$ while gpt-4o-mini leaks $0/270$, and in our re-implementation seven of ten extractors stay at or below $0.06$; yet an explicit reconcile cue written into the attacker's own message makes six of the nine we tested leak at $0.87$--$1.00$. Ablating Mem0's prompt rules isolates no single cause, and the attacker can supply the cue itself; the flaw is architectural. Owner-scoping the extractor's context closes the value leak by construction (the victim's record never reaches the extractor) while preserving legitimate change-tracking.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
