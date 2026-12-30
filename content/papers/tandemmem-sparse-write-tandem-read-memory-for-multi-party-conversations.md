# TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.46241v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Zhengda Jin, Bingbing Wang, Jing Li, Ruifeng Xu, Min Zhang
- Tags: context, conversation, long-term, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.46241v1

## One-Sentence Summary
Long-term memory for multi-party conversations must connect contributions across speakers without losing the original conditions under which they hold.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, conversation, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory for multi-party conversations must connect contributions across speakers without losing the original conditions under which they hold.

进一步看，论文的核心做法或实验重点可以概括为：Recent systems organize facts, profiles, or evidence chains, but recovering relevant sources and selecting a complete answer context are different problems.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, conversation, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Long-term memory for multi-party conversations must connect contributions across speakers without losing the original conditions under which they hold. Recent systems organize facts, profiles, or evidence chains, but recovering relevant sources and selecting a complete answer context are different problems. We introduce TandemMem, a sparse-write, tandem-read framework that separates raw retention from contextual annotation and makes note-evidence dependencies explicit during context assembly. At write time, all messages remain searchable, while fixed memory-demand queries select neighborhoods for source-backed context interpretation. At read time, bidirectional retrieval and a single-pass planner collect complementary evidence, while purpose-aware reranking and route-aware composition admit selected notes together with their complete source messages. Under a shared evaluation protocol with GPT-4.1-mini, TandemMem reaches 61.08\% accuracy on EverMemBench and 54.63\% on GroupMemBench, outperforming seven baselines while building EverMemBench in 1.51 hours using 0.79M write-input tokens. Ablations further confirm the gains from selective annotation, planning, and source-dependent assembly.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
