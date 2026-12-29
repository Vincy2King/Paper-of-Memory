# SpillKV: Recoverable Forgetting with Bounded Working Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.24831v2
- Published: 2026-12-15
- Updated: 2026-12-25
- Authors: Yingming Mao, Siyuan Feng
- Tags: agent, benchmark, context
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.24831v2

## One-Sentence Summary
Modern agents already keep long build logs, repositories, and desktop transcripts in plain text, yet full key-value (KV) caches grow linearly with history.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Modern agents already keep long build logs, repositories, and desktop transcripts in plain text, yet full key-value (KV) caches grow linearly with history.

进一步看，论文的核心做法或实验重点可以概括为：Sliding windows bound GPU memory, but drop earlier instructions that still apply, and a complete archive helps little when a later request gives no reminder to search it.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context
- 检索关键词命中：working memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Modern agents already keep long build logs, repositories, and desktop transcripts in plain text, yet full key-value (KV) caches grow linearly with history. Sliding windows bound GPU memory, but drop earlier instructions that still apply, and a complete archive helps little when a later request gives no reminder to search it. What an agent should remember depends on what it can recover, and when it knows what to look for. Given a plain-text archive, we study SpillKV, a bounded-working-memory paradigm organized by when the question is known and built around the division of labor in hybrid recurrent-attention backbones (GDN + GQA). When the next request is unknown, a lightweight write-time router learns recoverable forgetting: keeping implicit constraints that would otherwise go unsearched while letting easily locatable passages spill to the archive, outperforming forced retention even when allowed to leave slots empty. When the question is known, query-first streaming pins the question in front and reads arbitrarily long inputs in one pass under constant GPU memory: GDN recurrent state tracks what to look for across chunks, while a bounded GQA pool preserves what was said via online rescoring. On frozen 9B and 35B models up to 1M tokens, SpillKV approaches full-context KV caching on long-document benchmarks, and matches or surpasses it on implicit-constraint and selective-retention tasks, at a fixed memory footprint. The same task-guided principle transfers to continuous desktop and video streams (SpillKV-Vision), bounding active visual KV while preserving accuracy; across both text and vision, recognizing autonomously when evidence is missing remains the central open challenge.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
