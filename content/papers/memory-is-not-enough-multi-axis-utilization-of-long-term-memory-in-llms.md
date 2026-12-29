# Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.45291v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram, Hugo D Lopes, Mugurel-Ionut Andreica
- Tags: benchmark, context, conversation, long-term, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.45291v1

## One-Sentence Summary
Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses.

进一步看，论文的核心做法或实验重点可以概括为：Managing this memory involves four stages: addition, update, retrieval, and utilization.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：long-term memory, retrieval memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages. The fourth stage, utilization, where the model uses the retrieved memories to respond, has received far less attention. We show that having the right memory in context does not mean the model uses it appropriately. In this paper, we propose an umbrella for appropriate memory utilization defined along four axes: under-personalization, over-personalization, safety, and core quality. Under this umbrella, we introduce MemOrch, a training-free framework that steers memory use across all four axes. First, MemOrch plans which memories to use or suppress before generating a response. Second, it critiques and revises the draft response to resolve the remaining conflicts. Across three benchmarks, we observe consistent gains across both proprietary and open-weight models. Overall, MemOrch reduces over-personalization and safety failures by $\sim$ 18\% points on average, while also reducing under-personalization failures and maintaining core response quality.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
