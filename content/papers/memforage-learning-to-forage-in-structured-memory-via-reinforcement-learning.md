# MemForage: Learning to Forage in Structured Memory via Reinforcement Learning

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.23512v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Naen Xu, Wanqing Cui, Yibo Hu, Shixin Hong, Hengyu An, Meiguang Jin, Junfeng Ma, Chunyi Zhou, Yuyuan Li, Tianyu Du
- Tags: agent, benchmark, compression, context, conversation, episodic, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.23512v1

## One-Sentence Summary
Question answering over long-horizon dialogues is inherently challenging, as it demands tracking information accumulated across thousands of conversational turns.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Question answering over long-horizon dialogues is inherently challenging, as it demands tracking information accumulated across thousands of conversational turns.

进一步看，论文的核心做法或实验重点可以概括为：External memory architectures have emerged as the predominant approach to augmenting LLMs, yet they face critical limitations: compression-based memory discards retrieval-critical context, fixed single-turn access...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression, context, conversation, episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Question answering over long-horizon dialogues is inherently challenging, as it demands tracking information accumulated across thousands of conversational turns. External memory architectures have emerged as the predominant approach to augmenting LLMs, yet they face critical limitations: compression-based memory discards retrieval-critical context, fixed single-turn access policies cannot adapt to question complexity, and sparse terminal rewards provide no per-step feedback to distinguish productive retrieval actions from redundant ones. We observe that the fundamental abstraction for long-horizon memory utilization is not a fixed retrieval workflow driven by LLMs, but an adaptive exploration process in which an autonomous agent iteratively queries memory and decides when gathered evidence is sufficient. We propose MemForage, an end-to-end agent for long-horizon dialogue QA trained through reinforcement learning to learn adaptive multi-turn foraging strategies over structured memory. MemForage couples a hierarchical episodic memory that preserves conversations without destructive compression, a multi-turn adaptive foraging agent whose search depth adjusts to question complexity, and a reward shaping mechanism comprising an abstention penalty, a redundancy penalty, and a consolidation bonus that provides fine-grained credit assignment. Our 7B-parameter MemForage achieves state-of-the-art performance on the LoCoMo benchmark, improving 4.84 F1 and 2.76 accuracy points over the strongest baseline, with the learned strategies transferring zero-shot to LongMemEval. Our work establishes a new paradigm for adaptive memory utilization in long-horizon dialogues.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
