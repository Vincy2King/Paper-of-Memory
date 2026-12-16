# Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.24932v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Hao Wu
- Tags: context
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.24932v1

## One-Sentence Summary
Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the...

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without...

进一步看，论文的核心做法或实验重点可以概括为：We close the loop by using autoregressive generation as the memory address.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：context memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1-3-gram rows under a frequency-scaled radial cap and a differentiable frequency-priced quadratic program with budget B. At question time, with no evidence in context, a recite-then-answer readout restates supporting facts; each generated token forms the next 1-3-gram address before decoder layer 2, pulling stored continuations into the residual stream. We formalize the discounted least-squares write family, the budget's cross-row competition Jacobian, Bucket-Delta as bucket-local linear delta-attention, and a frozen expert-code fallback via binary cosine equivalence and a bivariate-normal surrogate. On frozen Qwen3-8B across 3,095 unseen questions, Mean-Slot answers 499/1,307 memory questions vs. 21 closed-book and 916 full-context (53.4% of full-context memory gain), outperforming direct readout by 17.5 pp and full context on two-hop bAbI QA2 (66.7% vs. 40.0%), with unwritten-text drift within check lines overall (0.0037 nats/token, 2.16% flips). Frozen-checkpoint diagnostics reveal a single-write vs. 16-round overwrite trade-off (Bucket-Delta 95.8% vs. Mean-Slot 25.0%) and isolate the three-condition failure boundary on natural text (HotpotQA, LoCoMo, 35,000-write chain). On Qwen3.8-Flash-Next's native table, the loop lifts memory answers from 38 closed-book to 135/1,307 (9.1% of the 1,065 net full-context gain from 38 to 1,103), with weaker 2%-step writes, above-line drift (0.0211 / 5.89%), and replicated HotpotQA derailment (38 -> 29/97).

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
