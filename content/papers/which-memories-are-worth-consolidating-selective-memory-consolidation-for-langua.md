# Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33999v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Yurui Chang, Zhengyuan Shen, Han Xie, Yunyi Zhang, Soumya Sanyal, Zheng Qi, Harper Hua, Eti Rastogi, Sheng Guan, Shuai Wang, Jonathan Wu
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.33999v1

## One-Sentence Summary
External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively.

进一步看，论文的核心做法或实验重点可以概括为：However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conflicting guidance may lead to incorrect actions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively. However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conflicting guidance may lead to incorrect actions. Memory consolidation offers an alternative by selectively transferring experience that contributes to further policy improvement into model parameters, turning accumulated memories into reusable capabilities and reducing reliance on retrieval. The key challenge is to identify which memories remain useful for learning as training progresses, since a memory's usefulness in guiding a rollout does not necessarily translate into further improvement of the memory-free policy. We propose Consolidation of Memory into Parameters (CoMP), a selective memory consolidation framework that identifies memories whose induced updates can persistently improve the memory-free policy. CoMP uses memories to guide trajectory generation and reinforcement learning to consolidate useful behaviors, selecting memories based on whether their induced updates are compatible with memory-free policy improvement. Experiments on ALFWorld, WebShop, and ScienceWorld show that CoMP consistently improves memory-free performance over GRPO and memory-augmented baselines. Specifically, CoMP achieves relative improvements of up to 16.5% in ALFWorld average performance and 12.7% in WebShop task score over GRPO across model scales, while showing potential benefits for generalization to held-out tasks in ScienceWorld.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
