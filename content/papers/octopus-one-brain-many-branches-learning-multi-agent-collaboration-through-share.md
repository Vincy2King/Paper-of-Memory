# Octopus: One Brain, Many Branches -- Learning Multi-Agent Collaboration through Shared KV Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.06956v3
- Published: 2026-11-03
- Updated: 2026-12-01
- Authors: Tianming Sha, Junnan Li, Siqi Zhao
- Tags: agent, context
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2611.06956v3

## One-Sentence Summary
A long task asks a model to manage its working memory: what to hand off, what to forget, and what to consult.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A long task asks a model to manage its working memory: what to hand off, what to forget, and what to consult.

进一步看，论文的核心做法或实验重点可以概括为：Current agents make these decisions for the model, with rules that compact its context and hierarchies in which each agent sees only what it was handed.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：working memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
A long task asks a model to manage its working memory: what to hand off, what to forget, and what to consult. Current agents make these decisions for the model, with rules that compact its context and hierarchies in which each agent sees only what it was handed. We present Octopus, a runtime and a training method that let the model make them itself. Octopus runs one model as a tree of branches over shared KV memory and gives it three operations: a fork hands work to a branch that starts from its parent's state, a rewind forgets a dead end, and a read consults another branch by mounting its memory into attention layers only. On hybrid recurrent-attention models this keeps the reader on its own task, where pasting the same work as text sends most of its following turns astray. DAG-GRPO trains the use of the three operations from outcome rewards alone, treating the whole tree as one sample. On BrowseComp-Plus, a 4B model trained this way reaches 48.3%, the accuracy of OpenAI o3, and outperforms a single agent trained the same way with a window four times as long. It learns all three operations without a reward that names any of them. A 27B model reaches 64.9% with the same operations and no training.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
