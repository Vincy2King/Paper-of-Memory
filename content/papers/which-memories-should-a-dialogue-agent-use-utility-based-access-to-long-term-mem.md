# Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.43628v1
- Published: 2026-12-27
- Updated: 2026-12-27
- Authors: Anne Dedert, Frederic Kirstein, Terry Ruas, Bela Gipp
- Tags: agent, long-term
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.43628v1

## One-Sentence Summary
Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories.

进一步看，论文的核心做法或实验重点可以概括为：Memory access must therefore determine which stored information reaches the generator.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore determine which stored information reaches the generator. Existing systems largely rely on embedding similarity, which captures topical relatedness but not whether a memory remains valid, matters to the user, or may harm the answer. We formulate access as a utility decision and introduce GATE, a training-free inference-time policy that scores candidate memories along three dimensions. Persistence estimates temporal validity, Benefit captures long-term user value, Cost penalizes situational mismatch as a proxy for potential inclusion harm. GATE ranks candidates by this utility and operates on candidate pools from existing memory stores. Across LoCoMo and LongMemEval, GATE improves a human-validated large language model judge score by 10.95 and 2.6 points over a same-store similarity baseline, particularly on questions that require temporal resolution or combining several memories. Applied to A-Mem's candidate pool, it improves the judge score by 16.4 points without retraining. Ablations show that the three terms address distinct failure modes and that Cost is necessary across the evaluated question types. These results establish memory access as a separate dimension of long-term memory quality, while its reliability remains dependent on the language model-based utility estimates.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
