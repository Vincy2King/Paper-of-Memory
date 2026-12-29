# HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.42997v1
- Published: 2026-12-26
- Updated: 2026-12-26
- Authors: Shesadree Priyadarshani, Jessica Sena, Parisa Rashidi, Andrea Ramirez Salgado
- Tags: benchmark, compression
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.42997v1

## One-Sentence Summary
Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, compression` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history.

进一步看，论文的核心做法或实验重点可以概括为：To do so, they keep an internal memory of the document, the key-value (KV) cache, which grows with the document and can take gigabytes of GPU memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, compression
- 检索关键词命中：memory compression
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history. To do so, they keep an internal memory of the document, the key-value (KV) cache, which grows with the document and can take gigabytes of GPU memory. Compressing this cache once and reusing it for every question saves memory, but it forces a hard choice: what to keep, before any question is known. Current methods make this choice with stand-in objectives, such as how well the model can reconstruct the document, rather than how well it can answer questions about it. We show that this choice is often miscalibrated: KVzip, the strongest such method in our tests, concentrates its memory on a few attention heads that copy text and leaves many others almost empty. We propose HAPC (History-Aware Probe Correction), a simple, training-free fix. Before compressing, the model reads the document with five generic questions, such as "What is this document mainly about?", whose attention shows where the model looks when it answers questions. HAPC uses this signal to correct an existing compression method at exactly the same memory. Across five open models (3B-12B parameters) and four benchmarks, HAPC raises KVzip's average accuracy at 20% of the original memory from 80.4% to 89.2%, for about 10% extra one-time compute per document. It raises average accuracy for every model we test, with the largest gains on long documents, where compression is hardest. Our analysis also yields a simple lesson: giving every head a small minimum share fixes much of the budget problem, and the probe questions add most by choosing which parts of the document each head keeps.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
