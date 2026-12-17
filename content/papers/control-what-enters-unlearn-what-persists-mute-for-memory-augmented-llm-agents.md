# Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.25873v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Xiaoyu Xu, Minxin Du, Zi Liang, Yulin Jin, Shiming Wang, Zhicong Huang, Cheng Hong, Qingqing Ye, Haibo Hu
- Tags: agent, context
- Categories: cs.CR, cs.AI
- URL: http://arxiv.org/abs/2612.25873v1

## One-Sentence Summary
Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context.

进一步看，论文的核心做法或实验重点可以概括为：Existing interventions typically control only one path: parameter-based unlearning leaves external memory unchanged, whereas disabling memory leaves parametric recall intact.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.CR, cs.AI

## Abstract Snapshot
Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context. Existing interventions typically control only one path: parameter-based unlearning leaves external memory unchanged, whereas disabling memory leaves parametric recall intact. We formalize the resulting gap between the intervention scope and deployed agent's leakage surface as \textbf{Dual-Path Unlearning Mismatch}. Our evaluation reveals two failures: controlling either path alone leaves agent-level disclosure through the other, while aggressive parameter suppression reduces disclosure at the cost of retained utility. We introduce \mute, which coordinates memory-path control and parameter-path alignment under a shared sanitized-prompt policy. Its memory controller uses query-role classification, provenance-aware reranking, and prompt admission to exclude target-linked records while preserving admissible retained evidence. Its parameter alignment operates on the same sanitized prompts and combines forget-abstention and retain-preservation objectives with conflict-aware optimization. Across two backbones and both QA and session memory on LongMemEval and AgentEHR, \mute consistently improves the unlearning-utility trade-off. On Qwen3-8B-base with LongMemEval QA memory, it reduces disclosure on original and paraphrased forget queries to 6--7\% while preserving approximately 97\% retained accuracy.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
