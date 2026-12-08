# Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.09750v1
- Published: 2026-12-06
- Updated: 2026-12-06
- Authors: Kuanyan Zhu, Jingbiao Mei, Bill Byrne
- Tags: agent, benchmark, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.09750v1

## One-Sentence Summary
A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails.

进一步看，论文的核心做法或实验重点可以概括为：On ATM-Bench, the first benchmark for this setting, state-of-the-art memory systems obtain answer-quality scores (QS) below 20, as assessed by the benchmark's LLM judge, on such multi-evidence questions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails. On ATM-Bench, the first benchmark for this setting, state-of-the-art memory systems obtain answer-quality scores (QS) below 20, as assessed by the benchmark's LLM judge, on such multi-evidence questions. We show the bottleneck is not retrieval alone. Our hybrid, query-adaptive retriever sets a new state of the art on both benchmark splits. LLM agents that replace it fail at search itself. Even oracle retrieval leaves most multi-evidence questions unanswered, indicating that answer generation falls short as well. We therefore equip rather than replace. REMMI is an agent that organises relevant memory into events at question time, calling the optimised retriever as a tool alongside its own search. REMMI raises multi-evidence QS from 32.8 to 49.8 with a strong agent model (Hard split, n=31; three runs per configuration), while reducing tokens per QS point by roughly 30%. Our results yield a placement principle: retrieval pipelines are suited to finding single pieces of evidence, agents to composing many, and tool use connects the two. Code is available at https://github.com/Lancel0tz/REMMI.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
