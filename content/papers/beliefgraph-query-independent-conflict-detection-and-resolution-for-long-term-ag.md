# BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.36217v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Jianhong Xin, Jake Schulte, Vinod Durairaj, Gary Chen, Rajeev Ranjan, Terry Ding, Juan Pablo De la Cruz Weinstein
- Tags: agent, benchmark, conversation, long-term
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.36217v1

## One-Sentence Summary
AI coworkers in a team's chat channels need one shared memory for many people over many months.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：AI coworkers in a team's chat channels need one shared memory for many people over many months.

进一步看，论文的核心做法或实验重点可以概括为：The hard problem for that memory is conflict, not recall.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, conversation, long-term
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
