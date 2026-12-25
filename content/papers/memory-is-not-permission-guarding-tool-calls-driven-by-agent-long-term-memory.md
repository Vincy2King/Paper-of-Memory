# Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40629v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Cheng Liu, Xingyu Li, Xiaolei Liu
- Tags: agent, benchmark, long-term
- Categories: cs.AI, cs.CR
- URL: http://arxiv.org/abs/2612.40629v1

## One-Sentence Summary
Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects.

进一步看，论文的核心做法或实验重点可以概括为：Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.CR

## Abstract Snapshot
Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values. The fundamental problem is that systems conflate the informational use of memory with authority over tool arguments. Memory derivations such as summarization, merging, updating, and replay can further detach information from its original purpose, validity, and provenance constraints, allowing derived memories to exercise authority unsupported by their sources. We call this failure "authorization amplification" and construct a benchmark for evaluating it across common memory transformations. To prevent malicious memories from driving unauthorized tool calls, we present ATLAS-Scope, an authorization control plane that separates memory content from executable authority. It compiles authenticated delegations recorded in memory into argument-level authorization receipts, prevents authority from expanding during derivation, and mediates sensitive arguments before execution. Across ten model-dataset panels spanning five models, two authorization benchmarks, and the AgentPoison, MINJA, and FragFuse attacks, ATLAS-Scope achieves an average unauthorized tool-call success rate (UTCS) of 0.84% and benign task success rate (BTS) of 95.56%, with 0% UTCS in eight panels.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
