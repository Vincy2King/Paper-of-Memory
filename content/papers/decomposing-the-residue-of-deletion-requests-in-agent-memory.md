# Decomposing the Residue of Deletion Requests in Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.41075v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Zhimei Chen, Mu Chen
- Tags: agent, long-term
- Categories: cs.CL, cs.CR
- URL: http://arxiv.org/abs/2612.41075v1

## One-Sentence Summary
Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions.

进一步看，论文的核心做法或实验重点可以概括为：When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.CL, cs.CR

## Abstract Snapshot
Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry and from retained entries that support the same fact. Whether this residue calls for more complete dependency tracking or for a broader deletion scope is a decision every memory system has to make. Yet existing audits measure recovery on stores in which the support for the deleted fact is fixed by the data, so it remains unclear how much of the residue a complete cascade over the dependencies can remove. In this work, we present Remnant, a controlled audit that sets the independent support of each deleted fact by design, applies deletion policies that differ only in which items they touch, and compares recovery with the full and the empty store, which splits the residue into copy, lineage and inferential residue. On 200 fictional users with one 27B open-weight model, a complete cascade removes every copy, and without independent support the deleted value is never recovered. With a single retained entry that names a well-known landmark, which almost identifies the city by design, the deleted city is still recovered in 98.5% of requests by a reader told to give its best guess. Recomputed summaries sometimes write the city back, and an LLM audit that asks one yes-or-no question per retained item does not lower city recovery. Our findings also provide insights into deletion semantics for agent memory beyond dependency tracking, and code, full implementation and results will be released.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
