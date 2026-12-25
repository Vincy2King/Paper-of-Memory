# Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40465v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Haotian Chen
- Tags: agent, benchmark
- Categories: cs.CR, cs.AI
- URL: http://arxiv.org/abs/2612.40465v1

## One-Sentence Summary
Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long.

进一步看，论文的核心做法或实验重点可以概括为：This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：agent memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.CR, cs.AI

## Abstract Snapshot
Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memory store and later answers against it. To locate where authorization is lost, we hold the model fixed and vary the write path: explicit decisions, the same decisions replayed through a memory system's API, or the system's default ingestion. Across nine models, three findings emerge. Models follow authorizations they are given but struggle to infer and sustain them, and make divergent default choices without user-specific evidence. Correct decisions do not guarantee compliant states: replay reproduces the explicit decisions almost exactly, yet default ingestion leaves Mem0 stores 37-57 points less privacy-compliant for every model, whatever its adherence, and the gap persists when the simulated-default facts are excluded (27-63 points); privacy instructions and deletion capability narrow it, at a cost in authorized retention. Lifecycle failures cascade: expired memories escape later deletion requests while remaining readable by id. Auth2State extends memory evaluation from what agents can remember to what they are allowed to keep.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
