# What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.11568v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Yang Liu, Bo Wang, Enxi Wang, Luozhijie Jin, Yuqian Yao, Yikai Zhang, Xiaojie Li, Jianhan Liao, Yuchen Ni, Fengye Yuan, Xinchi Chen, Yining Zheng, Xipeng Qiu
- Tags: agent, benchmark, long-term
- Categories: cs.AI, cs.HC
- URL: http://arxiv.org/abs/2612.11568v1

## One-Sentence Summary
AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters.

进一步看，论文的核心做法或实验重点可以概括为：This attention misalignment creates substantial communication friction and collaborative cost.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.HC

## Abstract Snapshot
AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Prediction task and construct a 40,375-turn real-world benchmark, testing whether models can anticipate user focus against the explicit focus in each follow-up reply. This focus falls before the end of the reply in nearly half of all turns, concentrating interaction friction while new post-focus content sees under 1% proactive uptake. Controlled multi-turn experiments further show that limiting per-turn reception degrades task success and can collapse collaboration, whereas front-loading precisely predicted focus without altering reply text cuts dialogue turns and restores completion. Yet current methods struggle to predict user focus accurately. All evaluated LLMs score below 46% in top-1 hit rate on such mid-response turns, where accuracy does not reliably scale with general capability. User profiling, long-term memory, and personal agent frameworks likewise yield limited gains. Supervised fine-tuning captures partial signal, yet introduces position shortcuts and catastrophic forgetting. Together, these findings show that anticipating what matters to users right now remains a key challenge for attention-aligned interactive AI.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
