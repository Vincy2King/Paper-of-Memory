# Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.39085v1
- Published: 2026-12-23
- Updated: 2026-12-23
- Authors: Igor Santos-Grueiro
- Tags: agent, benchmark
- Categories: cs.AI, cs.CR, cs.LG
- URL: http://arxiv.org/abs/2612.39085v1

## One-Sentence Summary
Language-model agents now act for the same user again and again, on services that keep a linked record of every choice.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Language-model agents now act for the same user again and again, on services that keep a linked record of every choice.

进一步看，论文的核心做法或实验重点可以概括为：Deleting the agent's memory is the standard way to protect the user.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI, cs.CR, cs.LG

## Abstract Snapshot
Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping the memory, because it also resets the randomness that kept the agent's choices consistent. We define this price of forgetting, the extra leakage of exact deletion, in bits. We prove that, when sessions repeat the same task, a tool storing only a secret seed independent of the user avoids it, and that a memory that only copies past choices never makes deletion worse than having no memory; Lean checks the main steps. Across nine models, three environments built on published agent benchmarks and memories written with the prompts of two deployed memory systems, deleting the memory halfway through fifteen sessions lets the service see 0.35 (95% interval 0.32-0.38) more of the user's three to five acceptable options than keeping it, when the user asks for a repeat purchase and result lists are reordered between sessions. Memory systems should therefore delete the user's data and keep the seed.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
