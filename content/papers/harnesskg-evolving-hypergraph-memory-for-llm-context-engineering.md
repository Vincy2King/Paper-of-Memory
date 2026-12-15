# HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.19018v1
- Published: 2026-12-11
- Updated: 2026-12-11
- Authors: João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar
- Tags: benchmark, context, retrieval
- Categories: cs.AI, cs.LG
- URL: http://arxiv.org/abs/2612.19018v1

## One-Sentence Summary
Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations.

进一步看，论文的核心做法或实验重点可以概括为：They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, retrieval
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI, cs.LG

## Abstract Snapshot
Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
