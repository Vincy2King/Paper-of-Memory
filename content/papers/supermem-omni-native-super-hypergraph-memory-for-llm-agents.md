# SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.51000v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng, Luu Anh Tuan
- Tags: agent, benchmark, context, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.51000v1

## One-Sentence Summary
Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video.

进一步看，论文的核心做法或实验重点可以概括为：Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, long-term
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the modality gap in recall, and repetition and revision in update. To address them, we propose SuperMem, an omni-native super-hypergraph memory that binds each unit's text and native media in one first-level hyperedge and nests units into second-level episode hyperedges, with no extra LLM call. Its joint cross-modal recall credits each modality only above its own per-query median and delivers whole units with raw media, while conservative consolidation merges repeats and supersedes revisions without deleting any unit. On nine text, multimodal and omni-modal benchmarks, SuperMem has the best average against 13 memory baselines on each of three frozen backbones, with a mean margin of 9.5 points over the strongest. Our software and data are publicly available at https://github.com/LHRLAB/SuperMem.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
