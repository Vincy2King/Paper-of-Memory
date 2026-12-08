# When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.11614v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Jinmyeong An, Solee Im, Seonjeong Hwang
- Tags: agent, benchmark
- Categories: cs.AI, cs.CL
- URL: http://arxiv.org/abs/2612.11614v1

## One-Sentence Summary
Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading.

进一步看，论文的核心做法或实验重点可以概括为：We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserving task feasibility.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI, cs.CL

## Abstract Snapshot
Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserving task feasibility. Accordingly, we investigate three questions: (1) whether interface and workflow drift renders pre-drift memories stale; (2) how drift affects the utility of these memories for GUI agents; and (3) whether targeted memory repair can mitigate any resulting loss in utility. To address the third question, we further propose MemoryRepair, which selectively updates memories implicated in failed executions by re-exploring their source tasks, with updates applied to subsequent tasks. Our experiments show that roughly one quarter of pre-drift memory entries are judged stale after drift, alongside a decline in the performance gains from using memory. Furthermore, MemoryRepair reduces the proportion of stale entries and yields greater post-drift task-success gains than the unrepaired memories. These findings motivate memory validation and maintenance alongside memory accumulation in changing web environments.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
