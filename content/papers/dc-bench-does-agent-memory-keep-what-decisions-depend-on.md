# DC-Bench: Does Agent Memory Keep What Decisions Depend On?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.01503v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Leon Oks, Kelvin Li, Wei Lin, Dhruv Pendharkar, Leonid Karlinsky, Trevor Darrell, Roei Herzig
- Tags: agent, benchmark, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.01503v1

## One-Sentence Summary
LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation.

进一步看，论文的核心做法或实验重点可以概括为：We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context
- 检索关键词命中：agent memory, context memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.AI

## Abstract Snapshot
LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
