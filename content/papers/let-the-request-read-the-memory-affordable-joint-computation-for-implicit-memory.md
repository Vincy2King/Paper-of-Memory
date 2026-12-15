# Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.20088v1
- Published: 2026-12-12
- Updated: 2026-12-12
- Authors: Zitong Shi, Yixuan Tang, Anthony Kum Hoe Tung
- Tags: benchmark, conversation, retrieval
- Categories: cs.CL, cs.IR, cs.LG
- URL: http://arxiv.org/abs/2612.20088v1

## One-Sentence Summary
LLM assistants retrieve a few lines from a growing conversation history for each reply, but the memory a request needs is often relevant through an implication rather than...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, conversation, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM assistants retrieve a few lines from a growing conversation history for each reply, but the memory a request needs is often relevant through an implication rather than through shared content, so retrievers that...

进一步看，论文的核心做法或实验重点可以概括为：On the data side, current benchmarks insert LLM-written cues into human chat, so a cue can be found by its style without reading the request.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, conversation, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.CL, cs.IR, cs.LG

## Abstract Snapshot
LLM assistants retrieve a few lines from a growing conversation history for each reply, but the memory a request needs is often relevant through an implication rather than through shared content, so retrievers that rank by similarity miss it. On the data side, current benchmarks insert LLM-written cues into human chat, so a cue can be found by its style without reading the request. On the method side, retrievers that encode the request and each memory apart miss links that appear only when both are read together, while rerankers run a full LLM pass per memory. We build ImpliMem, 9.4K synthetic requests whose memories share one style and whose hard negatives are facts of the same kind, so the needed memory can only be found through the request. We also propose ImpliRead, which writes each memory once as the per-layer KV states of a frozen LLM and lets the request read them twice: a list read screens many memories in one pass, and a joint read asks whether each surviving candidate should change the reply, so joint reading is paid only for screened candidates. On 927 implicit test cases from LoCoMo-Plus and InMind, the reader answers 70.66% correctly with ImpliRead, against 44.34% with the strongest off-the-shelf model and 68.39% with Qwen3-Reranker-8B fine-tuned on ImpliMem, at 0.36x that reranker's latency and 0.10x its FLOPs, and ImpliRead is slightly more accurate on LoCoMo QA (70.58% vs. 70.25%).

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
