# CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.48366v1
- Published: 2026-12-30
- Updated: 2026-12-30
- Authors: Pinbo Wang, Zhijie Lai, Yimei Zhang, Ruiji Xu, Linan Zhu, Zhi Liu, Guojiang Shen, Xiangjie Kong, Xiao Han
- Tags: retrieval
- Categories: cs.IR
- URL: http://arxiv.org/abs/2612.48366v1

## One-Sentence Summary
Long interaction histories are cheap to store and expensive to read.

## Introduction
这篇论文被纳入仓库，是因为它和 `retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long interaction histories are cheap to store and expensive to read.

进一步看，论文的核心做法或实验重点可以概括为：A user's record may hold thousands of entries, most of which bear on none of the next clicks, and every identifier in it is tied to the catalog that issued it.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.IR

## Abstract Snapshot
Long interaction histories are cheap to store and expensive to read. A user's record may hold thousands of entries, most of which bear on none of the next clicks, and every identifier in it is tied to the catalog that issued it. We study next-item prediction under a limited readout budget. The reader must read cheaply, keeping only B earlier entries in memory, and the rule it learns for reading them must carry over to a new catalog, where only the offline keys are rebuilt. No current recommender meets both demands, so gains from longer histories stay unattributable and retrieval does not survive a catalog change. We propose Content-Anchored Selective Memory Retrieval (CMR), a method for sequential recommendation that organizes the readout over a fixed budget as a controlled comparison and anchors the most selective readout on content keys that are frozen and built offline from interaction data. The controlled comparison makes the gain attributable to reading or to selection, the frozen keys make a catalog change cost only their rebuilding, and the content anchoring keeps the readout stable where learned identifier keys degenerate. On the Amazon Books and Yelp18 check-in datasets, CMR outperforms all baselines, and the code is available at https://github.com/wpb2007/CMR.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
