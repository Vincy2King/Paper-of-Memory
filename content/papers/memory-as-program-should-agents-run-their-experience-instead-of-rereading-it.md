# Memory as Program: Should Agents Run Their Experience Instead of Rereading It?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.38570v1
- Published: 2026-12-23
- Updated: 2026-12-23
- Authors: Tianyi Tang, Yuyang Li, Jie-Jing Shao, Haiyan Yin
- Tags: agent, context, retrieval
- Categories: cs.AI, cs.CL, cs.LG
- URL: http://arxiv.org/abs/2612.38570v1

## One-Sentence Summary
Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions.

进一步看，论文的核心做法或实验重点可以概括为：Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.AI, cs.CL, cs.LG

## Abstract Snapshot
Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values. We introduce Memory as Program (MemAP), a framework that expresses an agent's control policy through executable programs configured by accumulated experience. MemAP exposes memory traces through a programmable symbolic interface, allowing executable programs to compare their decision contexts and use the associated feedback. During execution, these programs retrieve transferable experience, compute return-grounded action values, and enforce admissibility constraints, using novelty to guide exploration when return support is insufficient. Interaction feedback updates MemAP's program state, revising where stored experience applies and how it influences subsequent decisions while leaving program definitions fixed. On WebArena, MemAP achieves 61.9% success with GPT-4o, outperforming the evaluated memory-based baselines in overall success, and reaches 68.7% with GPT-5. Ablations also show that executing the same experience outperforms contextual reuse and that program-state adaptation further improves success. MemAP also better preserves transferable-precedent retrieval as memory grows, achieving twice A-MEM's Hit@5 at the largest tested scale, and reuses fixed source-site memory on held-out real-world websites with higher success and shorter successful trajectories than A-MEM. Code is available at https://github.com/MemoryAsProgram/MemAP-code.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
