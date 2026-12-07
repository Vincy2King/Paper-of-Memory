# DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.06943v1
- Published: 2026-12-04
- Updated: 2026-12-04
- Authors: Zepeng Bao, Tao Ruan, Sheng Yan, Luowen Liu, Kun Huang, Qianlong Xie, Xingxing Wang, Tieyun Qian
- Tags: agent, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.06943v1

## One-Sentence Summary
Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering...

进一步看，论文的核心做法或实验重点可以概括为：This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：persistent memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering retrieves them to respond. This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference. The unsupported entry enters the bank, propagates through later updates and retrieval, and corrupts downstream answers. Current RL-based memory agents are trained only with outcome rewards such as final QA accuracy, so a hallucinated memory that happens to support a correct answer is rewarded the same as a faithful one, leaving extraction-stage hallucination unsupervised. We close this gap by formulating reliable memory formation as operation-level faithfulness optimization, which moves supervision from the delayed final answer to the operation where an error first enters the bank. We propose DoubtMem, a framework that learns a faithful memory transition policy by supervising each memory operation at the point where it is taken. The policy verifies the source and grounding of each candidate before acting, and each operation type is optimized on a separate faithfulness axis, so feedback reaches the exact action that introduced an error, with no downstream QA used as a training signal. On HaluMem, DoubtMem attains 68.00\% QA accuracy with an 11.83\% hallucination rate, confirming that operation-level faithfulness supervision improves both memory reliability and end-task utility.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
