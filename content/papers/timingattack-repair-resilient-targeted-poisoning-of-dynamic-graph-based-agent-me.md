# TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.45072v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Yanli Jiang, Changsheng Lu, Siyu Xia
- Tags: agent
- Categories: cs.CR, cs.AI
- URL: http://arxiv.org/abs/2612.45072v1

## One-Sentence Summary
Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session.

进一步看，论文的核心做法或实验重点可以概括为：However, incomplete handling of information updates creates a new attack surface.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.CR, cs.AI

## Abstract Snapshot
Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAttack, a novel attack that can remain effective after memory updates and defenses. TimingAttack combines three key strategies: (i) using implicit relationship reasoning chains to propagate false information; (ii) rewriting key supporting graph nodes to weaken the support for correct information; and (iii) using text support triple units (TTSUs) to reinforce injected content. Ordinary user injection is sufficient to carry out the attack. In experiments on Graphiti, a widely used memory framework, TimingAttack achieved the highest post-defense attack success rate for each of the six dataset-defense combinations, outperforming three comparable methods by up to 68.7% in relative terms. We also explore its use in evaluating the completeness of memory update mechanisms.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
