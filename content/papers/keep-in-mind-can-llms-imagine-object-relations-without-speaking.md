# Keep in mind: Can LLMs imagine object relations without speaking?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.19642v1
- Published: 2026-12-12
- Updated: 2026-12-12
- Authors: Zhenru Lin, Jingyang Chen, Yifan Luo, Yang Yuan
- Tags: context
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.19642v1

## One-Sentence Summary
Humans can imagine relations among objects without verbalizing them, our working memory can hold three to four objects without verbal support.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Humans can imagine relations among objects without verbalizing them, our working memory can hold three to four objects without verbal support.

进一步看，论文的核心做法或实验重点可以概括为：It remains poorly understood whether large language models (LLMs) possess this ability and what their limits are.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：working memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Humans can imagine relations among objects without verbalizing them, our working memory can hold three to four objects without verbal support. It remains poorly understood whether large language models (LLMs) possess this ability and what their limits are. The question matters for downstream applications: reliable spatial reasoning about object layouts is essential for embodied AI, and whether a model can reason in its hidden space affects the effectiveness of chain-of-thought (CoT) monitoring in AI safety. To characterize this capability, we introduce a simple evaluation setting that separates three requirements: thought-privacy, self-consistency, and cross-order agreement. We evaluate 15 models spanning a wide size range (1B to 744B parameters), from standard transformers to looped transformers, with and without CoT. Our experiments show that, for current open-source reasoning models, thought-privacy is hard to achieve for reasoning models regardless of size or architecture. When thought-privacy is achieved, self-consistency and cross-order agreement are hard to attain as the object count increases. These results indicate that explicit text continues to play an important role in sustaining relational consistency. To examine the internal activity accompanying these answers, we extend the Jacobian lens (J-lens) to measure how hidden states align with groups of object names and direction words in Qwen3.8-27B. Together with the relation-readout and reasoning-text replay results, these findings suggest that relational consistency across questions relies on explicit records of prior reasoning in the context rather than on a stable, unspoken private state. Overall, models struggle to maintain a fixed arrangement of object relations without verbalizing it.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
