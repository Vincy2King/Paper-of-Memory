# ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.35803v1
- Published: 2026-11-26
- Updated: 2026-11-26
- Authors: Huipeng Ma, Dandan Song, Shaonan Ma, Changzhi Zhou, Jun Yang, Yuhang Tian, Luan Zhang, Chenhao Li, Xudong Li, Fang Xi, Guangyuan Feng
- Tags: benchmark, context, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.35803v1

## One-Sentence Summary
In retrieval-augmented generation (RAG), knowledge conflicts arise when retrieved contexts disagree with each other or with the model's parametric memory.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：In retrieval-augmented generation (RAG), knowledge conflicts arise when retrieved contexts disagree with each other or with the model's parametric memory.

进一步看，论文的核心做法或实验重点可以概括为：Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as a standard approach to address such conflicts.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, retrieval
- 检索关键词命中：context memory
- 来源分类信息：cs.AI

## Abstract Snapshot
In retrieval-augmented generation (RAG), knowledge conflicts arise when retrieved contexts disagree with each other or with the model's parametric memory. Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as a standard approach to address such conflicts. However, existing RLVR-based methods are typically formulated under a single-conflict assumption. In realistic mixed-conflict settings where Inter-Context and Context-Memory co-exist, unified RLVR optimization does not distinguish conflict types. As a result, the type with stronger advantage signals dominates policy updates, leaving the other under-optimized and thus yielding imbalanced performance across conflict types. To address this challenge, we propose ReCon, a type-aware RLVR framework for balanced learning across Inter-Context and Context-Memory conflicts. Specifically, ReCon computes a step-level imbalance signal from type-wise mean absolute advantage and triggers resampling on the weaker conflict type. Instead of resampling from scratch, ReCon branches from informative failures. It selects an informative failed trajectory using uncertainty and closeness signals, then branches at an entropy-jump point, concentrating additional rollouts on critical reasoning decisions. Experiments show that ReCon yields stronger and more balanced performance across knowledge-conflict and multi-hop QA benchmarks, and also generalizing well under mixed-conflict settings.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
