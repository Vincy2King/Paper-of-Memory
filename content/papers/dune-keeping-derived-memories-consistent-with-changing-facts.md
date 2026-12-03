# DUNE: Keeping Derived Memories Consistent with Changing Facts

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03740v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Kexin Ma, Meng Zhang, Shenglin Chen, Changwu Zhang, Shixuan Liu, Ruochun Jin
- Tags: agent, episodic, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.03740v1

## One-Sentence Summary
Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, episodic, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value.

进一步看，论文的核心做法或实验重点可以概括为：However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even when their revised values are never explicitly stated.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, episodic, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value. However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even when their revised values are never explicitly stated. Drawing an analogy to materialized views and incremental view maintenance in databases, we define such downstream conclusions as derived memories. Derived memory maintenance requires revising the source evidence and any downstream derived memories whose validity or value depends on it. Based on this, we introduce DRM-bench, a collection of 3,200 two-session scenarios for evaluating derived memory maintenance across semantic, episodic, and procedural memory. To address this problem, we propose DUNE (Derived memory Updating through Networked Evidence), which maps evidence to nodes and dependencies to edges, then propagates source updates over the resulting graph. DUNE achieves the best source update (84.8\%), and derived update (73.6\%) among the tested methods on DRM-bench, and improves averaged F1, LLM Judge, SourceUpdate accuracy, and DerivedUpdate accuracy by 9.6, 14.8, 22.2, and 22.5 points, respectively.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
