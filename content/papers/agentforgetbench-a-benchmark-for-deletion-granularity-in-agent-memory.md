# AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33038v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Qingchuan Lyu, Qinyong Wang
- Tags: agent, benchmark, retrieval
- Categories: cs.CL, cs.LG
- URL: http://arxiv.org/abs/2612.33038v1

## One-Sentence Summary
Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity.

进一步看，论文的核心做法或实验重点可以概括为：When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benchmarks rarely isolate granularity from policy.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.LG

## Abstract Snapshot
Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benchmarks rarely isolate granularity from policy. We introduce AgentForgetBench, spanning three natural streams (Lichess, Open Food Facts with simulated compaction, Pokemon Showdown), synthetic worlds, and three deployed-store audits (Graphiti mixing, MemMachine derived deletion, Mem0 editing). It holds policy proposals fixed across granularities and separates target removal from collateral loss on GLM-5.3 Flash, Muse Spark 1.3, and Qwen 3.5 9B. We find: (1) summary compaction causes retrieval loss even lossless rewriting cannot fix; (2) when an LLM edits multi-fact Mem0 entries, default prompts break down after three updates, whereas appending an explicit rule to update only changed facts lifts clean updates while keeping untouched facts; and (3) across four policies in synthetic worlds, granularity shifts outcomes more than policy choice, flips top rankings, and has no universal winner. Agent memory systems need traceable summaries and adaptive deletion scope, while forgetting benchmarks should declare deletion granularity and report targets, valid siblings, and collateral together. GitHub Repo: https://github.com/QCLyu/agentforgetbench.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
