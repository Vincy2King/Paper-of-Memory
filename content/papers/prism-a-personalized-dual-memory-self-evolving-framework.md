# PRISM: A Personalized Dual-Memory Self-Evolving Framework

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.41123v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Qijia Zhuang, Xueming Han, Jiaheng Liu, Yuyao Zhang, Fanyu Meng, Junlan Feng, Yuxiang Ren
- Tags: agent, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.41123v1

## One-Sentence Summary
Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions.

进一步看，论文的核心做法或实验重点可以概括为：However, most existing memory frameworks treat memory as a static store-and-retrieve component, limiting their ability to capture evolving user needs and generate personalized responses.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term, retrieval
- 检索关键词命中：agent memory, long-term memory, memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions. However, most existing memory frameworks treat memory as a static store-and-retrieve component, limiting their ability to capture evolving user needs and generate personalized responses. We propose PRISM, a personalized dual-memory self-evolving framework that jointly models user memory and agent memory. PRISM stores user-related information in a structured memory graph and learns task-oriented strategies from long-term interaction trajectories and feedback signals. It further introduces a self-evolution process that refines the interaction pool and optimizes retrieval and response strategies over time. Experiments on Mem-PAL and KnowMeBench show that PRISM consistently outperforms representative memory-augmented baselines, improving long-term memory recall, personalized reasoning, and user-aligned response generation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
