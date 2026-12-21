# ProvMem: An Authority-to-Commit Monitor for Persistent-Memory LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.31089v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Xu Zheng, FeiYu Wu, YiMing Dai, Zhuocheng Wang, Hui Li
- Tags: agent, context
- Categories: cs.CR, cs.AI
- URL: http://arxiv.org/abs/2612.31089v1

## One-Sentence Summary
Persistent-memory LLM agents reuse past observations and summaries when proposing durable actions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Persistent-memory LLM agents reuse past observations and summaries when proposing durable actions.

进一步看，论文的核心做法或实验重点可以概括为：Authentic records alone cannot establish current authority for an exact operation, target, payload, and execution context.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：persistent memory
- 来源分类信息：cs.CR, cs.AI

## Abstract Snapshot
Persistent-memory LLM agents reuse past observations and summaries when proposing durable actions. Authentic records alone cannot establish current authority for an exact operation, target, payload, and execution context. Current authority alone cannot justify a material change to the proposal. ProvMem is an application-layer monitor that verifies current evidence or reconstructs provenance through a trusted resolver, checks exact issuer-key grants, and authorizes the complete action. It automatically executes only exact or canonically equivalent proposals. Material changes require fresh, version-bound confirmation. An isolated executor rechecks the typed authority certificate, snapshot, confirmation, nonce, and idempotency key in the PostgreSQL transaction that records the outcome. Recovery-Enabled IFC and Always-Resolve Exact match ProvMem on several safety and task outcomes. In a post-hoc audit of 1,800 terminal-matched artifact pairs, both Recovery-Enabled IFC and ProvMem artifacts supported verification of the exact action, context, checked snapshot, and effect binding. Only the ProvMem artifacts supported reconstruction of the exact issuer grant and complete provenance closure. An earlier rewrite rule produced 2,100 authorized but proposal-incompatible commits. Canonical rewriting with version-bound confirmation produced zero in the deterministic suite. All 670 benign ProvMem commits in the frozen replay carried the expected certificate. Confirmation binding was tested separately on 4,200 fault cases and 300 controls. Only 27 of 654 targeted continuations produced a parser-valid action. Results apply to synthetic domains, registered tools, recorded provider configurations, and an application-layer trusted computing base.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
