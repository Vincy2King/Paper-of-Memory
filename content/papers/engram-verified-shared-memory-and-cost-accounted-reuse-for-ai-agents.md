# Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.41935v1
- Published: 2026-12-25
- Updated: 2026-12-25
- Authors: Jyoti Leeka
- Tags: agent, context, retrieval
- Categories: cs.DB, cs.AI
- URL: http://arxiv.org/abs/2612.41935v1

## One-Sentence Summary
Engram is a shared memory, finding-matching, and verification layer for tool-using AI agents.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Engram is a shared memory, finding-matching, and verification layer for tool-using AI agents.

进一步看，论文的核心做法或实验重点可以概括为：It stores bounded topic memories, verified query lessons, cause-indexed plans and findings, commit and test coverage, and provenance.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.DB, cs.AI

## Abstract Snapshot
Engram is a shared memory, finding-matching, and verification layer for tool-using AI agents. It stores bounded topic memories, verified query lessons, cause-indexed plans and findings, commit and test coverage, and provenance. For a candidate finding, Engram returns existing, new, or needs review, while current evidence, native duplicate search, and human review remain authoritative. Every reuse and prevented decision is recorded together with Engram's own retrieval, reread, and context-carry cost. We evaluate a deployment used by SQL Server engineering agents. The frozen store contains 21,150 active memory items and 467 plan templates. A golden replay answered three historical investigations correctly while blocking all seven misleading draft actions. On 73 historical duplicates and 377 distinct findings, a validated learned matcher flagged 41 duplicates with the correct item listed, merged none, and sent 138 distinct findings to review. A separate plan replay found a cause-compatible template for 212 of 365 eligible bugs (58.1%). Across 33 cost-complete live runs, Engram recorded 18,916.4 estimated credits of avoided work and cost 6,223.8 measured credits, yielding 12,692.6 net credits, or 2.2% of the counterfactual cost. Only nine runs were individually net-positive. A controlled first-time two-agent run reached 11.5% net savings. These results show that shared agent memory helps when reuse is specific, verifiable, and valuable enough to repay retrieval and review cost.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
