# EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.08451v1
- Published: 2026-12-05
- Updated: 2026-12-05
- Authors: Hongjun Liu, Shuyu Chen, Kaiser Sun, Ruohao Li, Chen Zhao
- Tags: agent, compression, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.08451v1

## One-Sentence Summary
Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs.

进一步看，论文的核心做法或实验重点可以概括为：Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, compression, context
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
