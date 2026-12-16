# BoRSI: Brain-Oriented Recursive Self-Improvement for Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.24958v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Yanjing Yang, Lyuye Zhang, Shi Yan, Wenbo Guo, Bohan Liu, Chenxing Zhong, Yang Liu, He Zhang
- Tags: agent, benchmark, episodic, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.24958v1

## One-Sentence Summary
Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, episodic, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks.

进一步看，论文的核心做法或实验重点可以概括为：Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, episodic, long-term
- 检索关键词命中：agent memory, long-term memory, working memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks. Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization. To address this problem, we design BoRSI (Brain-oriented Recursive Self-Improvement), a cognitive agent motivated by complementary learning systems and sleep-related memory consolidation. Rapid hippocampal encoding and integration into cortical knowledge motivate preserving individual evidence while consolidating shared relations. BoRSI organizes this process through episodic, long-term, and working memory. Within long-term memory, Abstraction links diagnosed episodes into generalizable experience anchors with explicit roles, relations, and applicability boundaries. Reverse Grounding binds these roles to current entities and reconstructs task-specific Chain-of-Thought Action. Independent verification updates the evidence supporting or restricting subsequent reuse. This architecture couples experience consolidation with action reconstruction throughout self-improvement. BoRSI achieves leading performance across three standard benchmarks and one long-horizon software-engineering benchmark, resolving 83.93% of held-out DeepSWE tasks and completing 94.64% of AppWorld computer-use tasks. The results support experience reuse through this brain-inspired organization of agent memory.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
