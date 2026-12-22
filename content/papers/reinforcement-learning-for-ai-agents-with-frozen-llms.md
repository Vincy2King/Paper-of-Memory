# Reinforcement Learning for AI Agents with Frozen LLMs

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.31743v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Pranshu Chaurasia, Bhupati Bhupen Singh Mohanta, Rohan Antony Viji, Praveen Kumar Gupta, Nilanjan Adhikari
- Tags: agent, context, retrieval
- Categories: cs.AI, cs.CL, cs.LG, cs.MA
- URL: http://arxiv.org/abs/2612.31743v1

## One-Sentence Summary
The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive finetuning or access to model weights.

进一步看，论文的核心做法或实验重点可以概括为：Although reinforcement learning from human feedback (RLHF) has been effective for preference alignment, it typically requires substantial compute, high cost, and internal weight access, making it difficult to apply...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.AI, cs.CL, cs.LG, cs.MA

## Abstract Snapshot
The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive finetuning or access to model weights. Although reinforcement learning from human feedback (RLHF) has been effective for preference alignment, it typically requires substantial compute, high cost, and internal weight access, making it difficult to apply when models are accessed through closed-source APIs or under resource constraints. This work focuses on applying reinforcement learning to external agent components, including prompts, memory, retrieval, routing, tool policies, and orchestration logic, rather than updating base model weights. We review three related domains that improve frozen black-box LLM agents through reinforcement learning. First, black-box optimization and non-parametric techniques that refine prompts and contexts without updating model weights. Second, reward-driven adapters for Retrieval Augmented Generation (RAG) pipelines that optimize what to retrieve, when to retrieve, and how to refine queries or context selection to improve task success. Third, enhancing multi-agent frameworks with reinforcement learning for coordination and credit assignment. Recent market conditions further support these methods, as AI infrastructure demand is tightening global memory and storage supply with constraints expected to persist. These conditions make full model training increasingly expensive, strengthening the case for methods that raise success rates at low cost. Overall, this work provides a practical foundation for building AI agents that improve through experience as foundation models become simultaneously more capable and less accessible.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
