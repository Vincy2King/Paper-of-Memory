# Where does the rule live? Width allocation and trial stage shape the division of labor in recurrent networks for working memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.08577v1
- Published: 2026-12-05
- Updated: 2026-12-05
- Authors: Xuanyu Yang
- Tags: context
- Categories: q-bio.NC, cs.LG, cs.NE
- URL: http://arxiv.org/abs/2612.08577v1

## One-Sentence Summary
When an animal makes an error in a working-memory task, it may have lost the item or applied the wrong rule, and behavior alone cannot tell these apart.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：When an animal makes an error in a working-memory task, it may have lost the item or applied the wrong rule, and behavior alone cannot tell these apart.

进一步看，论文的核心做法或实验重点可以概括为：Neural recordings could, but a variable that is decodable from an area need not be used there.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：working memory
- 来源分类信息：q-bio.NC, cs.LG, cs.NE

## Abstract Snapshot
When an animal makes an error in a working-memory task, it may have lost the item or applied the wrong rule, and behavior alone cannot tell these apart. Neural recordings could, but a variable that is decodable from an area need not be used there. We studied where a context-dependent rule is carried in recurrent networks built from two modules: an item module (I) that receives the items and a task module (T) that receives the context and the cue. Vanilla RNNs, GRUs and LSTMs were trained to apply one of three operations to a stored permutation, with the operation set jointly by context and cue in a Latin square. State swaps between trials that differ only in context located the rule. The context was decodable from I in vanilla RNNs whose answers did not depend on I. Which module carried the rule depended on how width was divided between the modules, and differed between the moment before the cue and the moment before the answer. The size of the context x cue interaction in the signal sent from T to I recovered the swap result without a swap in all 68 LSTMs that the swaps had typed. Networks of this kind were consistent with the direction of errors made by two macaques.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
