# Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28115v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Chi-Jen Wu, Jerry Chun-Wei Lin
- Tags: benchmark, context, conversation, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.28115v1

## One-Sentence Summary
Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment.

进一步看，论文的核心做法或实验重点可以概括为：Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unless its record is rewritten or the scorer reads supersession relations.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment. Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unless its record is rewritten or the scorer reads supersession relations. We call the mismatch the Monotonic Retrieval Paradox (MRP): a superseded commitment loses validity, keeps its support, and can outrank its replacement. Our position: a relevance-only path cannot guarantee current validity unless supersession information is represented and consumed before generation, and where stored state is rewritten the burden moves to verification prevailing evaluations cannot supply. Verification requires a conjunctive four-stage contract, detection through readout, which a paired intervention audit measures stage by stage. An LLM extraction memory escapes score invariance at ingest and meets our supersession marker on all 30 single-event items, yet serves a superseded value in 46\% of eight-relation conversations. A snapshot arm isolates composition failure: all 400 revisions reach the store, and of 37 conversations whose every update is marked, 2 answer correctly. A closed-family, single-slot state machine reaches 100\% at every tested depth. Where the transcript underdetermines validity, a total-variation data processing argument gives an error floor no passive design removes, whatever its context length or store. The position therefore has two levels: an engineering failure where explicit evidence is present, and an observational limit, of unmeasured size on real conversations, where it is absent; no universal open-language impossibility claim is made. We specify the retraction-labelled corpus the surveyed benchmarks do not supply, and release our audit protocol and generators.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
