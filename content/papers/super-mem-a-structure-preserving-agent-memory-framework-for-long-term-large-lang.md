# Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.34056v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Jinying Xiao, Bin Ji, Xiaopeng Li, Jianling Li, Xiaodong Liu, Jun Ma, Chao Wang
- Tags: agent, compression, context, long-term, retrieval
- Categories: cs.CL, cs.IR
- URL: http://arxiv.org/abs/2612.34056v1

## One-Sentence Summary
Long-term LLM agents should recover and combine evidence distributed across extended interaction histories.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, compression, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term LLM agents should recover and combine evidence distributed across extended interaction histories.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, compression, context, long-term, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.IR

## Abstract Snapshot
Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations and fail to preserve temporal or entity connections, leaving multi-step queries with incomplete evidence chains. We propose Super-Mem, a structure-preserving framework for memory parsing, organization, and retrieval. Super-Mem first fuses overlapping text regions into coherent memory units. Then, it applies uncertainty-aware overlapping assignment to retain ambiguous memories in a limited number of related clusters, followed by constrained cluster integration that preserves essential contextual and evidential information. To quantify structural changes introduced by compression, we develop the Structural Fidelity Score, which compares cluster transition patterns before and after integration. During retrieval, Super-Mem adaptively retrieves complementary memories when the initial context is insufficient. Experiments on LoCoMo and LongMemEval-S demonstrate consistent improvements across multiple models. On LoCoMo, Super-Mem achieves the best overall BLEU under all evaluated models, outperforming the strongest baseline by up to 6.95 points. On LongMemEval-S, it achieves the highest accuracy under evaluated models, outperforming the strongest baseline by up to 7.60 percentage points. Ablation and perturbation analyses further identify relational organization as the primary contributor to these gains and reveal a consistent decline in answer quality as structural drift increases. These results demonstrate the effectiveness of structure preservation in building compact and reliable long-term agent memory.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
