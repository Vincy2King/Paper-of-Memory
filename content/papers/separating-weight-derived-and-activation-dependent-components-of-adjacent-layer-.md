# Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.18227v1
- Published: 2026-12-11
- Updated: 2026-12-11
- Authors: Lixinran Tang, Wenxuan Zhou, Zhihao Qu, Shihong Hu, Baoliu Ye
- Tags: compression, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.18227v1

## One-Sentence Summary
Key-value (KV) cache compression is essential for reducing the persistent memory footprint of long-context large language model inference.

## Introduction
这篇论文被纳入仓库，是因为它和 `compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Key-value (KV) cache compression is essential for reducing the persistent memory footprint of long-context large language model inference.

进一步看，论文的核心做法或实验重点可以概括为：However, existing methods either suffer substantial quality degradation under extremely low-bit compression or rely on calibration data and predictor fitting.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：compression, context
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Key-value (KV) cache compression is essential for reducing the persistent memory footprint of long-context large language model inference. However, existing methods either suffer substantial quality degradation under extremely low-bit compression or rely on calibration data and predictor fitting. In this paper, we show that the exact dependency between adjacent-layer KV caches can be decomposed into a weight-derived static mapping and an activation-dependent dynamic mapping. Based on this insight, we propose PrismCache, a training-free predictive KV cache compression framework that separates these two components through the Weight-Derived Base Transform (WBT) and the Chunk-Level Correction (CLC). The WBT derives shared closed-form adjacent-layer predictors solely from model weights to capture the static component. These predictors remain fixed throughout inference. The CLC adapts WBT predictions to activation-dependent variations via a lightweight per-channel diagonal affine correction, while compressing the remaining prediction residuals to capture the dynamic component. Experiments under extremely low-bit settings show that PrismCache reduces WikiText-2 perplexity by about 17\% and improves LongBench scores by about 11\% on average compared with representative calibration-free baselines. Meanwhile, PrismCache achieves performance competitive with calibration-based baselines, while requiring neither calibration data nor predictor training.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
