# Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.37982v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Bofeng Cao, Ruqi Yang, Jiatong Yan, Li Lucy, Shixiao Liang, Haotian Ma
- Tags: agent, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.37982v1

## One-Sentence Summary
Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible.

进一步看，论文的核心做法或实验重点可以概括为：However, these methods are primarily evaluated by context length and task success rates, without explicitly describing information retention, removal, and merging.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：working memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible. However, these methods are primarily evaluated by context length and task success rates, without explicitly describing information retention, removal, and merging. This limits our ability to explain compaction outcomes and control information selection. We represent histories as graphs to control compaction and trace what different methods retain, remove, merge, or rewrite. A risk model trained on teacher-selected edits chooses which nodes to delete or merge at each step. Varying the stopping point lets us compare cost and task success across memory-retention ratios. In our pilot, summarization produced shorter working memories than observation masking. On 38 matched BFCL test questions, learned graph-editing policies used 33\%--39\% fewer cumulative executor tokens than the full-history baseline (Identity). The object-centric policy matched Identity's 25 successes, and the state-centric policy achieved 27.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
