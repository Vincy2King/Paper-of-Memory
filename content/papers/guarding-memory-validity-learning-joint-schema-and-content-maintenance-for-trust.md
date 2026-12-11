# Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12580v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Zheng Jia, Mengke Chen, Kangliang Liu, Yuhan Ye, Chen Liu, Xiaohong Weng, Xinran He, Huanmin Xu, Qiutong Pan, Haiwei Wang, Min Zhong, Xianwei Xue
- Tags: agent, benchmark, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.12580v1

## One-Sentence Summary
Self-evolving agents learn continually by updating persistent memory without changing model weights, yet flawed edits remain trusted across turns and compound into memory self-...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Self-evolving agents learn continually by updating persistent memory without changing model weights, yet flawed edits remain trusted across turns and compound into memory self-pollution.

进一步看，论文的核心做法或实验重点可以概括为：Existing systems rely on coarse CRUD overwrites over fixed or heuristic schemas, leaving edits irreversible and untraceable.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term
- 检索关键词命中：long-term memory, memory benchmark, memory benchmarks, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Self-evolving agents learn continually by updating persistent memory without changing model weights, yet flawed edits remain trusted across turns and compound into memory self-pollution. Existing systems rely on coarse CRUD overwrites over fixed or heuristic schemas, leaving edits irreversible and untraceable. We propose SOMem, a unified framework that guards memory validity by jointly maintaining schemas and versioned content under a single policy so both layers mutually verify and repair each other. SOMem structures memory as a three-tier hierarchy updated via a three-stage pipeline that adapts schemas and content versions incrementally while consolidating redundant structure periodically. To train this policy, we introduce Schema-Conditioned Policy Optimization (SCOPO), which evaluates intermediate memory states for semantic validity and schema health, penalizing error persistence beyond sparse terminal outcomes. On long-term memory benchmarks, SOMem surpasses competing baselines overall, with strong gains on contradiction resolution, summarization, and selective memory access. Resources will be available upon acceptance.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
