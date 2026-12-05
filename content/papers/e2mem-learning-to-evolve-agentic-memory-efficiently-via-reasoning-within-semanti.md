# E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05645v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Haoyue Zhang, Zeyu Liu, Jinghe Zhao, Hualei Zhang, Jie Zhang, Song Guo
- Tags: agent, benchmark, compression, context
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.05645v1

## One-Sentence Summary
Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions.

进一步看，论文的核心做法或实验重点可以概括为：However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression, context
- 检索关键词命中：agent memory, memory augmented, memory-augmented
- 来源分类信息：cs.CL

## Abstract Snapshot
Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm for agentic memory via \textit{Reasoning within Semantic Boundaries}. E2Mem redefines the basic memory unit from isolated chunks to segments partitioned by semantic boundaries, ensuring semantic continuity and preserving information integrity during memory construction. Building upon these semantic boundaries, we introduce a reasoning-driven memory construction mechanism that empowers agents to autonomously explore optimal memory construction strategies, replacing rigid pre-defined constraints. Finally, reinforcement learning (RL) is integrated to enhance the agent's memory refinement capabilities. Experimental results on the LongMemEval benchmark demonstrate that E2Mem achieves a 2.7$\times$ context compression ratio, substantially reducing memory cost while still outperforming strong baselines in accuracy (i.e., 4.1\%$\sim$47.0\% gains).

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
