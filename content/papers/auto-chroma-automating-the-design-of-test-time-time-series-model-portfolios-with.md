# Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios with Memory-Augmented LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44281v2
- Published: 2026-12-28
- Updated: 2026-12-31
- Authors: Quang Truong, Jiliang Tang, Liang Wu
- Tags: agent
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.44281v2

## One-Sentence Summary
Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale.

进一步看，论文的核心做法或实验重点可以概括为：Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at inference.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale. Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at inference. However, the portfolio is designed heuristically by partitioning the data once by sampling frequency or domain. We present Auto-Chroma, an agentic framework that casts portfolio design as search over specialist configurations, with memory-augmented large language model (LLM) agents diagnosing evaluated portfolios and proposing new ones from search history. Under the same budget, Auto-Chroma outperforms both heuristics on validation, leads greedy and evolutionary search, and surpasses random search in a fraction of the rounds while post-training far fewer specialists. On CB-II and fev-bench-mini across three univariate and multivariate generalists (4M--28M), its portfolios achieve modest test gains over the frequency heuristic in five of six settings and remain competitive with large TSFMs. Evaluating all search candidates further shows that validation gains carry over reliably on tasks with many forecasts. On smaller tasks, this analysis clarifies how fitting ensemble weights and searching on the same validation split inflates scores and offers practical guidance for model selection.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
