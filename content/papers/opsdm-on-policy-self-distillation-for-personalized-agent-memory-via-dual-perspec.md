# OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14993v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Shuochen Liu, Na Luo, Yuhao Chen, Junda Lin, Derong Xu, Haotian Zhang, Xiangyu Zhao, Li Zeng, Tong Xu
- Tags: agent, benchmark, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.14993v1

## One-Sentence Summary
Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals.

进一步看，论文的核心做法或实验重点可以概括为：Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：agent memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.AI

## Abstract Snapshot
Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit assignment across dozens of dialogue chunks, provides insufficient fine-grained operational guidance on whether to create or update entries, and incurs prohibitive query-time latency or off-policy state drift. We propose OPSDM, a framework that reformulates long-horizon personalized memory construction into chunk-wise on-policy self-distillation with dense, token-level supervision. Since intermediate memory operations lack ground-truth labels, we design a dual-perspective privileged information constructor: forward consistency analysis audits semantic overlaps against retrieved historical memories to arbitrate between targeted updates and new creations, while backward utility forecasting anticipates future user queries to retain downstream-critical details. Synthesized via closed-loop draft verification, this guidance conditions a frozen privileged teacher to supervise the student's on-policy rollouts at the token level. Furthermore, to eliminate prefix covariate shift induced by evolving memory states, we introduce online student replay, which dynamically reconstructs causal prefix memory banks under the current student policy. Experiments on the personalized memory benchmarks show that OPSDM outperforms retrieval-based methods and existing memory systems, thereby validating the effectiveness of on-policy self-distillation for agent memory.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
