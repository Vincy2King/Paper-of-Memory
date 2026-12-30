# Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.45476v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Gene Zhang
- Tags: agent
- Categories: cs.DB, cs.AI, cs.DC
- URL: http://arxiv.org/abs/2612.45476v1

## One-Sentence Summary
AI agents are becoming a new kind of database user.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：AI agents are becoming a new kind of database user.

进一步看，论文的核心做法或实验重点可以概括为：They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only records of what they did, run everywhere from a...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.DB, cs.AI, cs.DC

## Abstract Snapshot
AI agents are becoming a new kind of database user. They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only records of what they did, run everywhere from a browser tab to a cloud fleet, and know the database interfaces in their training data. Zeta is a family of databases, written from scratch in Rust, built on one decision: transaction state lives in the log and in memory, never in the stored data, and the stores that serve reads, from the row store and its indexes to a columnar store for analytics, a change stream and branches of the whole database, are consumers of that log. This report describes the architecture that follows from the decision and how it serves two goals. For agents, versioned data gives branches that copy no data, a view of the past for as long as it is kept, and undo at the grain of a statement, a savepoint or a branch, behind PostgreSQL and MySQL interfaces, with agent memory (Zengram) and an agent-facing query language (Pipette) in layers above an engine that stays compatible. For scale, a commit on one shard is one append, no reader looks up another transaction's status on another node, nothing is left to clean up after commit, and isolating analytics from transactions becomes a choice of where a log consumer runs. We ground the agent requirements in a survey of production agent systems, compare where transaction state lives in Zeta and in Spanner, CockroachDB, YugabyteDB and TiDB, and say what the TLA+ models of its commit protocol have found. Each part is marked as built, designed or planned: this is a report on work in progress, and performance is left for later ones.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
