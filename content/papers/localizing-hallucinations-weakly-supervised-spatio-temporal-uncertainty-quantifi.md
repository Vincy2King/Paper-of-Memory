# Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.09359v1
- Published: 2026-12-06
- Updated: 2026-12-06
- Authors: Javier Quiros, Fatemeh Haji, Peyman Najafirad
- Tags: long-term, retrieval
- Categories: cs.AI, cs.LG
- URL: http://arxiv.org/abs/2612.09359v1

## One-Sentence Summary
Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response.

## Introduction
这篇论文被纳入仓库，是因为它和 `long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response.

进一步看，论文的核心做法或实验重点可以概括为：Existing internal-representation detectors often probe fixed layer-token positions, compress token activations, or classify claims in isolation, missing signals distributed across tokens and layers.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.LG

## Abstract Snapshot
Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response. Existing internal-representation detectors often probe fixed layer-token positions, compress token activations, or classify claims in isolation, missing signals distributed across tokens and layers. We introduce Spatio-Temporal Transformer (ST2), a two-stage detector that scores generated tokens from short and long-term memory over hidden-state activations. Across long-form biographical generation, open-ended factual QA, and retrieval augmented QA, ST2 improves over the strongest confidence baseline by 44.8% in aggregate, ranks first or second in all nine dataset model settings, and remains 13.7% above the strongest confidence baseline under weaker sequence-level supervision.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
