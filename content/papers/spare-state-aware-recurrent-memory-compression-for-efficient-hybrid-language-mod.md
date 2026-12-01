# SPARE: State-Aware Recurrent Memory Compression for Efficient Hybrid Language Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.07552v2
- Published: 2026-11-05
- Updated: 2026-11-27
- Authors: Ke Wan, Zaiyi Zheng, Chen Chen
- Tags: compression, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2611.07552v2

## One-Sentence Summary
Modern hybrid language models increasingly incorporate recurrent architectures, including gated linear attention and selective state-space models, to improve inference efficiency.

## Introduction
这篇论文被纳入仓库，是因为它和 `compression, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Modern hybrid language models increasingly incorporate recurrent architectures, including gated linear attention and selective state-space models, to improve inference efficiency.

进一步看，论文的核心做法或实验重点可以概括为：While these architectures summarize historical information in fixed-size states, recurrent memory often exhibits substantial low-rank redundancy, offering opportunities for further compression.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：compression, retrieval
- 检索关键词命中：memory compression
- 来源分类信息：cs.CL

## Abstract Snapshot
Modern hybrid language models increasingly incorporate recurrent architectures, including gated linear attention and selective state-space models, to improve inference efficiency. While these architectures summarize historical information in fixed-size states, recurrent memory often exhibits substantial low-rank redundancy, offering opportunities for further compression. To exploit this redundancy, we introduce SPARE (State Projection for Accelerated Recurrent Execution), a training-free framework that compresses recurrent memory into fixed low-dimensional subspaces. SPARE constructs these subspaces through principal component analysis of recurrent-state statistics and supports rank allocation across layers and heads. Crucially, SPARE maintains and updates recurrent states directly in the compact space, enabling efficient recurrent reads and writes without online decomposition or dense-state reconstruction. This design reduces both recurrent-state memory traffic and per-request storage, improving decoding efficiency and supporting higher inference concurrency. Across two hybrid language models, OLMo Hybrid 7B and Granite 4.0 H-Small, SPARE achieves 4-fold recurrent-state compression and up to 2.00x peak full-model decoding throughput, while preserving or improving six-task average retrieval accuracy with its quality-oriented configuration.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
