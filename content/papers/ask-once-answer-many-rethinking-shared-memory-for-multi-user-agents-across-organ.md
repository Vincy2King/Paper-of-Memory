# Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.29983v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Xuhang Shi, Linyao Zheng, Zhifang Mao
- Tags: agent
- Categories: cs.IR, cs.CR
- URL: http://arxiv.org/abs/2612.29983v1

## One-Sentence Summary
Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets.

进一步看，论文的核心做法或实验重点可以概括为：We argue that shared memory here is decided upstream, at acquisition time.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：working memory
- 来源分类信息：cs.IR, cs.CR

## Abstract Snapshot
Workplace agents serving multiple users at once must gather evidence from colleagues' private silos under scarce attention budgets. We argue that shared memory here is decided upstream, at acquisition time. Asking narrowly for one user discards records needed by peers. Asking broadly and forwarding raw replies leaks peer records. We propose Verified Joint Inquiry (VJI), which asks wide and delivers narrow. A joint LLM planner issues one shared query per turn for several users, pooling replies in Shared Receipt Memory (L1). A deterministic, fail-closed relational router derives each user's Task-Scoped Working Memory (L2), attaching an audited certificate of declared-demand equivalence with zero raw fallback. Across all 47 eligible development-disjoint PeopleJoin-QA organizations at one query per turn, VJI beats batch individual planning by +9.31 pp (p=0.0006). This gain replicates across runs, payload fees, and a second model family. It narrows when three queries fit per turn or budgets relax, and reverses on wide-table multi-query schemas. On identical shared receipts, verified routing cuts cataloged exposure by 75.7% over raw forwarding and nearly halves tasks with same-table peer-row exposure left by column projection. It raises adversarial safe-accuracy on cataloged (+8.85 pp) and open-semantic (+16.81 pp) audits, with zero false deliveries across 5,575 empirical and 25,007 admitted fuzzing certificates (62,500 pairs, 40.01% acceptance). Against narrower single-task acquisition, pooling more L1 cells trades higher residual open-semantic disclosure for accuracy.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
