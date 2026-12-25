# SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40302v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Shenshen Gao, Junrui Wei, Zhao Zhang, Ju Zhang
- Tags: agent, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.40302v1

## One-Sentence Summary
Agent-memory systems typically rank records by their usefulness to the current query, but persistent authorization asks whether a record may continue influencing future decisions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agent-memory systems typically rank records by their usefulness to the current query, but persistent authorization asks whether a record may continue influencing future decisions.

进一步看，论文的核心做法或实验重点可以概括为：We formalize persistent authorization as a sequential decision problem and prove that any binary rule reading a scalar score incurs unavoidable worst-case regret when it conflates states whose optimal keep/archive...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：agent memory, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Agent-memory systems typically rank records by their usefulness to the current query, but persistent authorization asks whether a record may continue influencing future decisions. We formalize persistent authorization as a sequential decision problem and prove that any binary rule reading a scalar score incurs unavoidable worst-case regret when it conflates states whose optimal keep/archive decisions differ. We derive an exact fixed-continuation decomposition separating representation loss from execution error. Guided by these results, we propose SQCAD (Scope-Qualified Competitive Access Decay), a lifecycle controller whose qualification, authorization, competitive access, and bounded recovery share a scope- and lineage-qualified evidence state. Separating persistent permission from temporary access allows archived records to answer queries without reauthorization. We introduce LifecycleBench to evaluate both branches of each keep/archive action under a common continuation. On LifecycleBench, scope and correction reduce execution error from 8.05 to 7.50 without changing the information floor, while lineage reduces that floor from 1.72 to 0.063 where applicable. On LoCoMo, the structured-prior guard achieves the highest frozen F1 among the evaluated methods under a common contract while authorizing 97.6% fewer decision-memory tokens than the ActMem adapter's full-store authorization. LongMemEval-S comparisons are descriptive and primarily involve matched-contract adapters. Fixed-view authorization-removal ablations change full-run F1 by at most 0.039 in point estimate. At a matched item budget, full-data controls differ by approximately 0.019 F1 and do not consistently favor either arm. These results distinguish the effects of qualification and lineage on long-horizon memory decisions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
