# MemResidue: Measuring Risk Propagation in Evolving Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.47006v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou, Dianmo Sheng, Shuangwu Chen
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.47006v1

## One-Sentence Summary
Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates.

进一步看，论文的核心做法或实验重点可以概括为：A safe current outcome can coexist with memory that retains source-related risk.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in Answer and Execution tracks, hides the original source after the first task, and pairs branches that retain or remove a generated memory carrier before retrieval. With the original scoring configuration (18 models, 191 cases), Formation averages 65.1% in Answer and 32.6% in Execution. Retaining the carrier increases Gen2 residue by 12.2 and 5.8 percentage points, respectively; behavioral effects are larger in Answer and smaller and more heterogeneous in Execution. Human reconstruction, lineage controls, and carrier-dose tests provide complementary measurement validation. SafePrompt reduces Gen2 residue, while memory screening also changes later exposure. Evaluations integrating the structured-memory system A-MEM, the memory defense A-MemGuard, and the content-updating memory system Mem0 show positive average propagation contrasts across the tested configurations, extending the diagnostic to practical memory-management and defense mechanisms. These diagnostics measure source-related written state separately from behavior; they do not isolate risky spans or establish future harm.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
