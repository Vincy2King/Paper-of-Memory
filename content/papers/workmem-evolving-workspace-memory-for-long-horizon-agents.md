# WorkMem: Evolving Workspace Memory for Long-Horizon Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.20547v1
- Published: 2026-12-13
- Updated: 2026-12-13
- Authors: Zirui Tang, Ruoyu Chen, Le Zhou, Qinya Li, Jihua Kang, Xuanhe Zhou, Fan Wu
- Tags: agent, benchmark, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.20547v1

## One-Sentence Summary
Long-horizon agents must carry work across sessions while goals, decisions, and constraints evolve.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon agents must carry work across sessions while goals, decisions, and constraints evolve.

进一步看，论文的核心做法或实验重点可以概括为：Since new user instructions rarely restates this history, agents must (1) recover requirements established in earlier messages, meetings, and documents; and (2) determine which decisions still apply and what they...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context
- 检索关键词命中：memory benchmark, memory benchmarks
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-horizon agents must carry work across sessions while goals, decisions, and constraints evolve. Since new user instructions rarely restates this history, agents must (1) recover requirements established in earlier messages, meetings, and documents; and (2) determine which decisions still apply and what they imply for the current task. Drawing on real-world workflows in Lark and Doubao Work, we formulate Evolving Workspace Memory as the maintenance of evidence-grounded task requirements across an evolving workspace. It separates the evidence of what happened (Workspace Context) from a revisable account of what that evidence implies for subsequent work (Workspace Memory). When a team decision changes the acceptance criteria for the next deliverable, memory must reflect the change while preserving earlier records and carrying forward requirements that still apply. To help agents carry these revisions across tasks, we propose WorkMem, a user-centric memory system that organizes workspace records into a temporal graph and uses hierarchical replay to reconstruct work episodes across timescales and distill them into source-linked memory. Agents consult this memory and its supporting records to determine which requirements apply, while new outcomes and feedback inform subsequent revisions. We evaluate this approach on three public memory benchmarks and on ProjectBench, a benchmark we build to test whether agents can recover current requirements from evolving work histories. Its 41 questions draw on 12 months of authorized workspace records from two participants in Lark and require connecting evidence across sources and over time. WorkMem scores highest among the evaluated methods on all four benchmarks, exceeding the strongest ProjectBench baseline by 16.16 percentage points in weighted score.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
