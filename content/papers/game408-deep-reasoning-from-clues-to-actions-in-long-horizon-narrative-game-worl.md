# Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.35460v1
- Published: 2026-11-26
- Updated: 2026-11-26
- Authors: Jing Wang, Modi Jin, Shichao Chen
- Tags: agent
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2611.35460v1

## One-Sentence Summary
Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions.

进一步看，论文的核心做法或实验重点可以概括为：Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
