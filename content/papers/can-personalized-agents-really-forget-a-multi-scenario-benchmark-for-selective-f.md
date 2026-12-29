# Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44150v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Wenjing Tan, Xiaowen Huang, Jitao Sang
- Tags: agent, benchmark, context, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.44150v1

## One-Sentence Summary
Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions.

进一步看，论文的核心做法或实验重点可以概括为：Reliable memory management also requires selective forgetting: suppressing information and its subsequent influence according to user intent, temporal validity, and long-term value, while preserving valid memories.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, long-term, retrieval
- 检索关键词命中：long-term memory, memory retrieval
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions. Reliable memory management also requires selective forgetting: suppressing information and its subsequent influence according to user intent, temporal validity, and long-term value, while preserving valid memories. Existing evaluations emphasize recall and temporal updating, leaving retrieval exposure, indirect leakage, residual behavioral influence, and non-target retention insufficiently assessed. We introduce MEMFORGET, a benchmark covering temporal updating, revoked preference decoupling, user-driven privacy erasure, value-aware discrimination, and localized targeted forgetting. It evaluates both memory retrieval and generated behavior, with data quality supported by rule-based checks, LLM-assisted screening, and human review. Evaluating six long-term memory agents and five full-context LLMs, we find that no system satisfies all forgetting constraints. External memory architectures sometimes underperform a full-context baseline using the same backbone. Revoked preferences can still influence decisions; direct and indirect privacy-erasure accuracy differs by up to 52 percentage points; and agents achieve only 2% to 15% target forgetting. Further analysis shows that adjusting retrieval budgets changes the balance between recall and leakage but cannot provide a safeguard for selective forgetting. These findings indicate that reliable forgetting requires coordinated memory management, retrieval, and generation control. MEMFORGET provides fine-grained diagnostics for developing such systems.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
