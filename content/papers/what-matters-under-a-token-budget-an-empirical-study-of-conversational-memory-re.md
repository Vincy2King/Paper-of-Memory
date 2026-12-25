# What Matters Under a Token Budget? An Empirical Study of Conversational Memory Retrieval

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40094v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Keerthi Koneru, Sheethal Kumar, Ramesh Radhakrishnan
- Tags: benchmark, context, conversation, retrieval
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.40094v1

## One-Sentence Summary
Conversational assistants must select useful evidence from growing interaction histories without unnecessarily increasing inference cost.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, conversation, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Conversational assistants must select useful evidence from growing interaction histories without unnecessarily increasing inference cost.

进一步看，论文的核心做法或实验重点可以概括为：We study candidate availability, reranking, and memory representation under history-content budgets of 512--8192 tokens on LongMemEval and LoCoMo.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, conversation, retrieval
- 检索关键词命中：conversational memory, memory retrieval
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Conversational assistants must select useful evidence from growing interaction histories without unnecessarily increasing inference cost. We study candidate availability, reranking, and memory representation under history-content budgets of 512--8192 tokens on LongMemEval and LoCoMo. In internally prespecified evaluations at 512 tokens, cross-encoder reranking of a hybrid top-50 candidate pool improves answer accuracy over selection from the full hybrid ranking by 22.6 percentage points (pp) on LongMemEval ($n=84$) and 11.0 pp on LoCoMo ($n=200$), without establishing an additional advantage from supervised fine-tuning over zero-shot reranking. On LoCoMo at 2048 tokens, the top-50 pool underfills its budget; post hoc expansion to top-100 improves accuracy from 60.0\% to 66.0\% and budget utilization from 76.7\% to 99.8\%. A post-review exploratory extension compares hybrid selection, zero-shot reranking, and fine-tuned reranking within shared candidate pools at 4096 and 8192 tokens. Zero-shot reranking improves annotated-evidence coverage in all four dataset--budget conditions and has positive answer-accuracy contrasts with confidence intervals excluding zero in two. The fine-tuned system has no observed accuracy advantage over zero-shot in any of the four conditions. Exploratory full-context and Mem0 OSS comparisons reveal benchmark-dependent accuracy--cost trade-offs. These findings distinguish candidate availability, delivered evidence, realized token usage, and downstream correctness.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
