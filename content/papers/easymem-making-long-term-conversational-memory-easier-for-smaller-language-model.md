# EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.50633v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Beichen Huang, Zongxi Li, Haoran Xie
- Tags: conversation, long-term, retrieval
- Categories: cs.CL, cs.AI, cs.IR
- URL: http://arxiv.org/abs/2612.50633v1

## One-Sentence Summary
Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning.

## Introduction
这篇论文被纳入仓库，是因为它和 `conversation, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning.

进一步看，论文的核心做法或实验重点可以概括为：This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：conversation, long-term, retrieval
- 检索关键词命中：conversational memory
- 来源分类信息：cs.CL, cs.AI, cs.IR

## Abstract Snapshot
Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning. This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering. Across ten settings spanning three open-weight families, five published memory systems underperform raw-turn retrieval in 39 of 50 comparisons, including 13 of 15 at compact 1.7B-4B scales. We introduce EasyMem, which keeps bounded semantic interpretation in the local model while shifting verbatim storage, retrieval control, and formal verification to deterministic modules. EasyMem stores all turns verbatim alongside selective human-turn anchors, fuses both views without LLM planning, and combines a one-token semantic router with deterministic temporal alignment, participant scoping, and conditional symbolic verification. Across all ten settings, EasyMem improves over raw-turn retrieval by 2.2-13.2 percentage points and leads each setting's strongest external temporal baseline by 5.3-24.8 points, reaching up to 84.6% on LoCoMo and 81.8% on LongMemEval-S. Even at compact scale, end-to-end Qwen3-4B reaches 81.3% and 74.6%, beating every evaluated 8B external baseline. Code is available at https://github.com/Beichen-Hg/EasyMem.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
