# Recoverable Context Compression for Long-Horizon LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12493v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Sungyeon Kim, Kevin Cheang, Murali Krishna Ramanathan, Anoop Deoras
- Tags: agent, benchmark, compression, context
- Categories: cs.AI, cs.CL
- URL: http://arxiv.org/abs/2612.12493v1

## One-Sentence Summary
Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows.

进一步看，论文的核心做法或实验重点可以概括为：Compression-based methods manage this growth by shrinking the working context.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression, context
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI, cs.CL

## Abstract Snapshot
Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows. Compression-based methods manage this growth by shrinking the working context. These methods are fast and low-overhead, but the original messages are permanently lost. Memory-augmented methods retain past messages in an external store and retrieve them through approximate search, so the recovered content may differ from the original. This paper presents Context Bookmarking (CB), a training-free framework for recoverable compression that combines the bounded active context of compression-based methods with the recoverability of memory-augmented ones. CB compresses in a progressive cascade that removes content in order of increasing semantic cost. Each removed observation remains accessible through a deterministic pointer that a single load call resolves. CB is evaluated on four long-horizon agent benchmarks, where it leads the strongest irrecoverable baseline on all four and especially on those with ephemeral observations, which cannot be re-obtained once compressed.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
