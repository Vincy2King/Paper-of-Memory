# AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.30089v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Rui Zhang
- Tags: agent, benchmark, context
- Categories: cs.AI, cs.CL
- URL: http://arxiv.org/abs/2612.30089v1

## One-Sentence Summary
For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships.

进一步看，论文的核心做法或实验重点可以概括为：This gap is especially salient in affective histories, where interpreting local expressions often requires relating observations across interactions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI, cs.CL

## Abstract Snapshot
For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships. This gap is especially salient in affective histories, where interpreting local expressions often requires relating observations across interactions. We investigate longitudinal context construction through two complementary dimensions: historical evidence availability and cross-time representation. We introduce AffectLedger, a host-modular memory layer that separates persistent evidence preservation from access-time longitudinal context construction. At write time, it retains source-grounded local affective observations in an append-only Ledger. At memory access, it first assembles relevant observations into a bounded historical evidence sequence, then reconstructs compact, evidence-linked claims that make their supported cross-time relationships explicit. These claims supplement the existing memory Host's context without modifying its native memory procedures. Across five heterogeneous Hosts and two CloneMem history scales, AffectLedger improves accuracy in all ten comparisons (+3.10--13.98 percentage points). Controlled studies show that assembled evidence contributes utility before reconstruction, while relation-aware reconstruction produces shorter supplements with accuracy comparable to generic reconstruction. Compared with a persistent-account-plus-raw design, AffectLedger matches accuracy at 100k using 92.3% fewer added downstream tokens, with an accuracy--context trade-off at 500k. Additional benchmarks show task-dependent benefits in integrating and updating distributed histories. These findings highlight the complementary utility of constructing explicit longitudinal context from revisitable evidence.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
