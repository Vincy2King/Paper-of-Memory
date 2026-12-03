# Human-like recursion difficulty without human-like memory constraints

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.01176v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Yuhan Zhang, Advay Aravind, Andrew Lampinen, Cyn Fang, Edward Gibson, Cory Shain
- Tags: working memory
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.01176v1

## One-Sentence Summary
This sentence which the unfortunate reader that we are tormenting is struggling to understand exemplifies a central puzzle in human language processing.

## Introduction
这篇论文被纳入仓库，是因为它和 `working memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：This sentence which the unfortunate reader that we are tormenting is struggling to understand exemplifies a central puzzle in human language processing.

进一步看，论文的核心做法或实验重点可以概括为：Most, if not all, languages allow recursion, in the form of nested (center-embedded) clauses like those in the preceding sentence.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：working memory
- 检索关键词命中：working memory
- 来源分类信息：cs.CL

## Abstract Snapshot
This sentence which the unfortunate reader that we are tormenting is struggling to understand exemplifies a central puzzle in human language processing. Most, if not all, languages allow recursion, in the form of nested (center-embedded) clauses like those in the preceding sentence. Yet center-embedding quickly leads to severe processing difficulty. There are two competing explanations of this effect: a memory account (center-embeddings tax working memory resources) and a statistical account (center-embeddings are rare and unexpected). These accounts differ in their predictions about whether a larger working memory capacity would (memory account) or would not (statistical account) unlock deep recursion abilities. This prediction is hard to test in humans because working memory capacity is not very malleable. Here we reasoned that Transformer language models (LMs) offer a useful substitute that simulates human linguistic competence under qualitatively weaker constraints on working memory capacity. We therefore asked whether LMs show human-like recursion difficulty without human-like memory constraints. Across a range of comparative human-LM experiments, we found that the answer is ``yes'': LMs struggled to incrementally complete or parse deeply recursive sentences in ways that qualitatively mirrored human errors. By contrast, even small LMs such as GPT 2 (small) could be directly trained with limited data to show super-human center-embedding abilities. We conclude that human center-embedding difficulty is best explained by statistical exposure, not memory limits.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
