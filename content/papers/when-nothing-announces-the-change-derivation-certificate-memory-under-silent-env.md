# When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40585v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Dawei Ren, Yan Zhang
- Tags: agent, benchmark, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2611.40585v1

## One-Sentence Summary
Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions.

进一步看，论文的核心做法或实验重点可以概括为：Prior memory maintenance frameworks assume an explicit change trigger--a new document, version bump, drift event, or user correction.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：episodic memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions. Prior memory maintenance frameworks assume an explicit change trigger--a new document, version bump, drift event, or user correction. We study silent environment drift, where underlying databases and APIs change between episodes with no external signal. We introduce StaleWorld, a benchmark of 787 executable AppWorld tasks across 3,608 worlds with paired stable/drift arms, audited gold, background noise, global drift, and unseen templates for per-task difference-in-differences ($\mathrm{DiD}$). We propose Derivation-Certificate Memory (DCM), treating stored notes as warranted beliefs backed by read-only premise certificates verified live at read time: DCM-Core (minimal operator certificates), DCM-Auto (opportunistic in-budget LLM-synthesized verifiers under read-only sandboxing and cost gates), and DCM-Repair (witness-guided revision via live premise diffs plus anchor-gated action replay). On 700 covered tasks, retrieval collapses by 65.0 points post-drift ($0.834 \to 0.184$, $\mathrm{DiD}=-0.648$), submitting stale answers on 100.0% of drifted answer episodes with prior memory and committing 143 wrong-target actions. DCM-Core limits loss to 10.0 points ($0.807 \to 0.706$, beating memoryless re-solving at 25.7% lower cost), rejects 100.0% ($537/537$) of stale certificates with 0 stale acceptances, cuts wrong-target actions by $143\times$ ($1$ vs. $143$), and triggers $0/3{,}271$ noise false suspensions. DCM-Repair reaches 0.723 post-drift accuracy across 11 policies and 0.891 on stochastic streams (+19.0 points over TTL at 40%--48% lower cost), while DCM-Auto generalizes zero-prior to 29 unseen templates and results hold in zero-key pools and MoE models.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
