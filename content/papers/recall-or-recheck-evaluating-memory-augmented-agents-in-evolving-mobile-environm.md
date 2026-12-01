# Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.37136v1
- Published: 2026-11-27
- Updated: 2026-11-27
- Authors: Qiyi Wang, Weigao Sun, Junpeng Zhao, Keda Li, Junhan Shi, Xiao Lin, Yiran Zhong, Zifeng Cheng, Zhiwei Jiang, Qing Gu, Steven Hoi
- Tags: agent, benchmark, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.37136v1

## One-Sentence Summary
Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth.

进一步看，论文的核心做法或实验重点可以概括为：In an evolving mobile environment, however, historical records may disappear from the current application state while recent updates remain absent from memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term, retrieval
- 检索关键词命中：long-term memory, memory augmented, memory-augmented, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth. In an evolving mobile environment, however, historical records may disappear from the current application state while recent updates remain absent from memory. We introduce $R^2$-MobileMemory, an executable benchmark of 513 tasks across ten year-long bilingual mobile worlds that separates persistent memory formed earlier from the current application state, testing when agents should recall, recheck, or combine both sources. Across three agents and eight memory backends, persistent memory and device search are complementary, raising Qwen3.8-Max task success from 29.2\% without memory and 18.1\% without device search to 56.3\% when combined. Strong agents query memory on almost every task that needs earlier records, and most backends store over 90\% of those records, yet agents recover only about half of them even on the strongest backends. Task difficulty grows with the number of records a task requires rather than their age, and for strong agents most of this difficulty disappears once those records are provided. Simple dense retrieval performs on par with more costly LLM-based backends. Forming memory up to evaluation time helps tasks about the current state but hurts tasks that need earlier records, leaving overall success nearly unchanged. Together, these results show that memory-augmented agents depend not only on what memory retains, but also on deciding when to recall and on retrieving complete information from memory and an evolving environment.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
