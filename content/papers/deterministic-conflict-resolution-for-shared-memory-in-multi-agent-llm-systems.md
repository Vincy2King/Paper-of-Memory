# Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.41382v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Maryem Jlassi, Hadi Hasan, Ali Chehab
- Tags: agent, benchmark
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.41382v1

## One-Sentence Summary
Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a...

进一步看，论文的核心做法或实验重点可以概括为：Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：agent memory, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy. This paper presents the Conflict Resolution Tracer (CRT), a deterministic, zero-LLM middleware for conflict resolution and concurrency control in shared agent memory. CRT enforces a fixed write pipeline comprising provenance validation, oscillation detection, per-path locking, evidence-based arbitration, and immutable lineage tracking. Conflicting claims are scored deterministically from recency, middleware-verified evidence confidence, and domain-specific historical trust, with agent-reported confidence excluded from arbitration. When competing claims are insufficiently distinguishable, CRT abstains and preserves both alternatives rather than forcing an arbitrary decision. We evaluate CRT on three heterogeneous benchmarks spanning real-world rumor verification, multi-provider question answering, and synthetic multi-agent memory. Compared with last-write-wins, CRT improves selective accuracy on every track, significantly so only on the synthetic MSM benchmark, and lowers the incorrect-overwrite rate by 67.8% on QACC and 45.3% on MSM while deciding fewer cases. These gains come at the cost of lower coverage, an explicit precision-coverage trade-off introduced by abstention. The results show that deterministic middleware can deliver reproducible, auditable conflict resolution while preserving disputed information and reducing silent state corruption.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
