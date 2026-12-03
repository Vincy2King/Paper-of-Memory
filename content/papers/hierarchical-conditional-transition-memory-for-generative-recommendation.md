# Hierarchical Conditional Transition Memory for Generative Recommendation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03251v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Mingjia Yin, Hao Wang, Xinrui Miao, Luankang Zhang, Yawen Li, Feijiang Li, Peiwen Li, Xin Li, Enhong Chen
- Tags: benchmark, context, retrieval
- Categories: cs.IR
- URL: http://arxiv.org/abs/2612.03251v1

## One-Sentence Summary
Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens.

进一步看，论文的核心做法或实验重点可以概括为：These tokens introduce dual-role dependencies: fine-grained token transitions capture reusable structures shared across instances, whereas next-item selection demands dynamic contextual inference over user history.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, retrieval
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.IR

## Abstract Snapshot
Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens. These tokens introduce dual-role dependencies: fine-grained token transitions capture reusable structures shared across instances, whereas next-item selection demands dynamic contextual inference over user history. Standard dense Transformers entangle both roles within uniform computations, lacking an explicit retrieval pathway for recurrent structural patterns. Our empirical investigation reveals that existing GR models fail to fully exploit such reusable transitions, hindering their representational capacity. To address this, we propose Hierarchical Conditional Transition Memory (HCTM), which decouples generation into retrieval-augmented transition lookup and context-dependent preference inference. HCTM integrates an encoder-side Item-Internal Token Memory with a decoder-side Prefix-Conditioned Transition Memory, fusing retrieved memories into hidden states via context-conditioned residual gating. Extensive experiments across three benchmark datasets demonstrate that HCTM consistently outperforms competitive baselines. In-depth analyses further confirm that the performance gains stem directly from selective transition retrieval, while the memory substantially accelerates training convergence.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
