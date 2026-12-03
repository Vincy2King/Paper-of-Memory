# Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40954v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Beichen Huang, Zongxi Li, Haoran Xie
- Tags: agent, benchmark, context, conversation, long-term, retrieval
- Categories: cs.CL, cs.AI, cs.IR
- URL: http://arxiv.org/abs/2611.40954v1

## One-Sentence Summary
Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer.

进一步看，论文的核心做法或实验重点可以概括为：Verbatim retrieval scores turns individually for topical relevance, missing state updates, multi-turn links, and cross-query calibration, forcing systems to feed noisy, outdated turns inside a fixed top-$k$ window.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：conversational memory
- 来源分类信息：cs.CL, cs.AI, cs.IR

## Abstract Snapshot
Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer. Verbatim retrieval scores turns individually for topical relevance, missing state updates, multi-turn links, and cross-query calibration, forcing systems to feed noisy, outdated turns inside a fixed top-$k$ window. Most memory systems therefore rely on offline LLM memory construction to resolve conflicts, link sessions, and compact context, burning tens of millions of tokens and irreversibly losing dates or phrasing. To recover these benefits directly over lossless verbatim retrieval, we propose Vernier, a single-pass evidence selector trained over frozen retrieval. Given a query and retrieved candidates, Vernier compares all turns bidirectionally in one forward pass, retains compact evidence sets, and prunes redundant or outdated turns within a budget under one fixed threshold. Evaluated zero-shot across five readers and four benchmarks up to 1.5M tokens, Vernier beats offline builders by $\geq$+7.7 pp on LongMemEval-S with zero LLM builds. It also outperforms full-budget reranking by +2.5-2.8 pp on LongMemEval-S/M using 50%-57% fewer tokens, matching end-to-end latency on LongMemEval-S.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
