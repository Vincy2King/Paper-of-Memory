# KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33911v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani, Rajdeep Mukherjee
- Tags: agent, context
- Categories: cs.AI, cs.SE
- URL: http://arxiv.org/abs/2612.33911v1

## One-Sentence Summary
Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks.

进一步看，论文的核心做法或实验重点可以概括为：Coupled through events and shared state, these components determine what a model observes and which actions take effect.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：context memory, persistent memory
- 来源分类信息：cs.AI, cs.SE

## Abstract Snapshot
Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take effect. Checking their correctness contracts requires reasoning about subtle edge cases that can elude unit tests. We present KiroLean, a workflow in which coding agents construct executable Lean models, attempt proofs, and connect model results to implementations through differential testing and counterexample replay. Applied to open-source KiroCrew, the workflow exposes correctness failures in context management, concurrent execution, and tool-use enforcement. Proofs establish scoped guarantees for ownership, tool permissions, persistence, and cancellation, while counterexamples flag potential implementation bugs. The analysis resulted in merged harness fixes, demonstrating a practical path from formal Lean contracts to harness repair in production. Our work suggests that model proofs and reproduced counterexamples can provide checkable evidence about harness properties and guide verification-driven harness improvement.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
