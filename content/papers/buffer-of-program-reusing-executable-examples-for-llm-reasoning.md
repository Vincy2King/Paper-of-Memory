# Buffer of Program: Reusing Executable Examples for LLM Reasoning

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.21565v1
- Published: 2026-12-14
- Updated: 2026-12-14
- Authors: Hao Wang
- Tags: benchmark
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.21565v1

## One-Sentence Summary
Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure.

进一步看，论文的核心做法或实验重点可以概括为：Buffer of Program (BoP) reuses executable examples through a persistent memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Program-based reasoning delegates computation to an interpreter, but a language model must still construct an appropriate solution procedure. Buffer of Program (BoP) reuses executable examples through a persistent memory. It retrieves a related question and program, generates and executes a candidate for the current query, and uses task-dependent feedback to decide whether to store it. On six reasoning benchmarks with Qwen2.5-7B-Instruct, BoP improves over the strongest evaluated comparator by 1.9 to 49.6 percentage points on complete system configurations whose admission can use answer feedback (Section III-C). Accuracy rises from 41.2% to 90.8% on Game of 24 and from 71.0% to 75.5% on GSM-hard. Ablations on selected tasks show substantial drops when the buffer or validation is removed. Runtime measurements identify validation as a major cost. These results support executable examples as a representation for reasoning memory when feedback is available.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
