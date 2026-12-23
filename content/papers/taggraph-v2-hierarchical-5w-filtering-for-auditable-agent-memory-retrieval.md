# TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.36145v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Yu-Shu Chen, Yu-Jung Liang, Pengtao Xie
- Tags: agent, context, retrieval
- Categories: cs.AI, cs.IR
- URL: http://arxiv.org/abs/2612.36145v1

## One-Sentence Summary
LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts.

进一步看，论文的核心做法或实验重点可以概括为：Preserved interactions can still be excluded during retrieval and context selection.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：agent memory, memory retrieval
- 来源分类信息：cs.AI, cs.IR

## Abstract Snapshot
LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
