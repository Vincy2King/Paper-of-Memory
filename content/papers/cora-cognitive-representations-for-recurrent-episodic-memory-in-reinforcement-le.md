# CORA: Cognitive Representations for Recurrent Episodic Memory in Reinforcement Learning

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40967v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Anna Penzkofer, P. Michael Furlong, Constantin Ruhdorfer, Andreas Bulling
- Tags: agent, benchmark, episodic, retrieval
- Categories: cs.LG
- URL: http://arxiv.org/abs/2611.40967v1

## One-Sentence Summary
Effective episodic memory remains a challenge for agents operating in complex, partially observable environments.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, episodic, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Effective episodic memory remains a challenge for agents operating in complex, partially observable environments.

进一步看，论文的核心做法或实验重点可以概括为：We present CORA: a cognitive representation agent that addresses this issue with a neuro-symbolic encoding, enabling a recurrent episodic memory unit.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, episodic, retrieval
- 检索关键词命中：episodic memory, memory retrieval
- 来源分类信息：cs.LG

## Abstract Snapshot
Effective episodic memory remains a challenge for agents operating in complex, partially observable environments. We present CORA: a cognitive representation agent that addresses this issue with a neuro-symbolic encoding, enabling a recurrent episodic memory unit. CORA encodes local observations into a compact neuro-symbolic representation inspired by cognitive maps found in the brain, enabling structured generalization while retaining human-interpretable concepts. Instead of training recurrent layers (LSTM, GRU) or costly external memory modules, CORA encodes episodic memory with fixed, recurrent, circulant matrices, providing direct memory retrieval and bounded memory costs. Crucially, this memory representation remains interpretable and supports full reconstruction. Empirically, CORA shows sample efficient and robust performance on MiniGrid benchmarks, including the challenging MemoryS11 task. The proposed model has fewer free parameters than the baseline models, and consequently runs up to 1.3 $\times$ faster. Further, CORA's memory representations remain fully interpretable, which leads to 19.5 percentage points better probing performance than the Mamba2 baseline.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
