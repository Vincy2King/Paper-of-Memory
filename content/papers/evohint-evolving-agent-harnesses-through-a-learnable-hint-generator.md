# EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.15347v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Ziyan Jiang, Yang Li, Zeyu Leo Liu, Ye Liu, Shiyu Chang, Shafiq Joty, Semih Yavuz
- Tags: agent, benchmark
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.15347v1

## One-Sentence Summary
Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning progresses.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning progresses.

进一步看，论文的核心做法或实验重点可以概括为：A central challenge is therefore to adapt hints to the evolving agent using feedback from task outcomes.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Natural-language hints can guide language-model agent training, but their usefulness depends on the agent's current policy and can change as learning progresses. A central challenge is therefore to adapt hints to the evolving agent using feedback from task outcomes. We introduce EvoHint, a framework that jointly trains an agent and a dedicated generator of reflective hints: guidance conditioned on the agent's own attempt and optimized using rewards from subsequent hint-conditioned attempts. The generator draws on a persistent memory of effective hints, adapting retrieved hints to the observed attempt. Fresh same-task agent rollouts provide outcome feedback for generator training and select effective hints for memory updates, allowing guidance to adapt as the agent learns. We evaluate EvoHint under reinforcement learning with and without on-policy self-distillation, alternating agent and generator updates so that the agent learns from generated hints while the generator adapts to the agent's evolving policy. Experiments on two agentic tasks (Search-QA and WebShop) and six mathematical reasoning benchmarks show improvements over the RLSD baseline across model scales, with gains of up to $5.6$ percentage points in agentic task accuracy and up to $3.1$ percentage points in average mathematical reasoning accuracy.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
