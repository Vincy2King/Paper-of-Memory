# Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40671v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Taiwu Yao, Xinjie Hou, Jingqing Liang, Haiyong Guo, Yang Liu, Longxin Lin, Lin Cui
- Tags: agent, benchmark, context, conversation, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.40671v1

## One-Sentence Summary
As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory mechanisms often retain experience as textual records, leaving agents to reconstruct executable procedures for subsequent tasks.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：long-term memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.AI

## Abstract Snapshot
As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance. Existing memory mechanisms often retain experience as textual records, leaving agents to reconstruct executable procedures for subsequent tasks. Although executable skill libraries enable direct reuse, previously acquired skills may depend on contextual information that is unavailable in new sessions. Moreover, successful execution in one context does not guarantee that a skill should be retained or shared across others. To address these challenges, we propose Lambda Meta Genesis (LMG), a self-programming agent framework that enables agents to accumulate and reuse executable skills and workflows across sessions without updating model parameters. LMG introduces Memory Continuation (MC), which organizes experience within hierarchical scopes and separates the assessment of immediate applicability from decisions about long-term retention and cross-session promotion. We evaluate the historical information retrieval and utilization capabilities of MC on two long-term memory benchmarks. With MC, the agent achieves 88.5% accuracy on 757 questions from four LoCoMo conversations and 91.2% on all 500 LongMemEval-S questions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
