# MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12621v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Jianhao Chen, Shiqin Wang, Haoyang Chen, Jiawei Chen, Jianjie Huang, Tieyun Qian
- Tags: agent, context, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.12621v1

## One-Sentence Summary
Memory-augmented large language model agents place retrieved histories directly into the generation context.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-augmented large language model agents place retrieved histories directly into the generation context.

进一步看，论文的核心做法或实验重点可以概括为：Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：agent memory, memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized. We introduce MADE (Memory Audit of Directional Exposure), a pre-generation auditing framework that separates relevance, declared targets, provenance, and rendering order while reporting complementary vector, scalar, and non-canceling exposure summaries. These summaries support context inspection and cost-explicit comparison of feasible memory packs before generation. Across ten Schwartz values, controlled interventions produce a 2.88-point supporting-opposing gap and an eleven-level dose-response slope of 1.83. Under matched retrieval score, source, token count, and pair constraints, aligned packs scored 0.44 points above opposed packs. Dimension-wise analyses show that response changes are concentrated in targeted dimensions while also extending to non-target dimensions. Semantic-access and frozen operating-point comparisons further increase target-expression scores, with explicit accounting for record-replacement and relevance costs. MADE also provides additional held-out ranking resolution beyond unweighted signed counts. Supporting-opposing intervals remain positive across nine generators, demonstrating broad cross-model consistency. On corpus-ID questions, selecting with the learned predictor also raises held-out response utility over a signed-fraction count. MADE therefore makes the directional state of selected memory context measurable and inspectable before response generation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
