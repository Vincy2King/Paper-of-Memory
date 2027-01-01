# When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.50226v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Beichen Huang, Zongxi Li, Haoran Xie
- Tags: benchmark, conversation, long-term, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.50226v1

## One-Sentence Summary
Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, conversation, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift.

进一步看，论文的核心做法或实验重点可以概括为：Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, conversation, long-term, retrieval
- 检索关键词命中：conversational memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift. Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency. Probing ten models across four architectures uncovers Late-Layer Applicability Collapse: although late reranker layers specialize for relevance ranking, final layers lose role separability relative to intermediate layers. We propose Task-Conditioned Applicability Learning (TCAL), which trains an intermediate-layer branch on decontaminated synthetic counterfactuals to classify seven pragmatic roles while preserving the frozen ranking. TCAL filters and selectively tags surviving memories and invokes a shared-trunk verifier for preference retractions. Across 9,076 official tasks on four public benchmarks and two LLMs, TCAL cuts Qwen3.5-27B BenchPreS misuse from 76.5% to 2.8% while lifting appropriate application to 83.6%. It improves the four-benchmark average over the strongest competing filter by 7.39 points on Qwen and 3.80 on Mistral-Nemo-12B at +11.6 ms overhead, keeping overall accuracy on LoCoMo and PersonaMem-v2 within 1.5 pp of unfiltered retrieval.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
