# Decision instability beyond retrieval metrics in consolidated agent memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.49782v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Unmesa Ray, JeeWoong Park
- Tags: agent, retrieval
- Categories: cs.AI, cs.CC, cs.CL
- URL: http://arxiv.org/abs/2612.49782v1

## One-Sentence Summary
Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information remains retrievable.

进一步看，论文的核心做法或实验重点可以概括为：We show that retrieval preservation does not imply preservation of the decisions supported by memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI, cs.CC, cs.CL

## Abstract Snapshot
Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information remains retrievable. We show that retrieval preservation does not imply preservation of the decisions supported by memory. Using a controlled intervention that holds target queries and outcome labels fixed while storing the same experiences in either original or consolidated form, we trace the effects of consolidation through the representation to retrieval to decision pathway. Aggregate retrieval success (Hit@3 of 87.06% in both conditions) and downstream accuracy remain nearly unchanged. Despite this aggregate stability, consolidation substantially reorganizes retrieved evidence and produces decision changes beyond ordinary repeat variability, with cross-condition disagreement exceeding same-memory disagreement by 5.24 percentage points in the primary configuration across five repeats (5.40 pooled across consumers). Crossed controls indicate that changes in retrieved-experience identity contribute more strongly to this instability than changes in representation alone. This instability concentrates on a reproducible subset of experiences: vulnerable instances recur 3.88 times above category-adjusted expectation under consumer-model substitution and 5.48 times under retriever substitution. A second labeling task with a different consolidation procedure exhibits the same pattern of excess decision disagreement. These findings show that preserving aggregate retrieval success and task accuracy does not guarantee preservation of individual decisions, motivating decision-level evaluation of consolidated memory systems.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
