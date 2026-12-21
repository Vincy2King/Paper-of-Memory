# When Does Reranking Resolve Conflicts in Conversational Memory?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.30091v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Jinhu Qi, Wentao Zhang, Bingguang Hao, Irwin King
- Tags: benchmark, conversation
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.30091v1

## One-Sentence Summary
Conversational memory systems frequently retrieve conflicting reports of past states, yet standard benchmark replays conflate delivering relevant evidence with selecting the...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Conversational memory systems frequently retrieve conflicting reports of past states, yet standard benchmark replays conflate delivering relevant evidence with selecting the report that matches a question's temporal...

进一步看，论文的核心做法或实验重点可以概括为：On LongMemEval-S (470 questions), MemReranker-4B raises accepted answers from 287 to 323 over hybrid fusion under a fixed reader and token budget; on 180 native MemConflict questions over full observed histories, it...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, conversation
- 检索关键词命中：conversational memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Conversational memory systems frequently retrieve conflicting reports of past states, yet standard benchmark replays conflate delivering relevant evidence with selecting the report that matches a question's temporal direction. On LongMemEval-S (470 questions), MemReranker-4B raises accepted answers from 287 to 323 over hybrid fusion under a fixed reader and token budget; on 180 native MemConflict questions over full observed histories, it raises blind acceptance from 51 to 72. To isolate direction-sensitive selection, we construct four-way date-swap tests that exchange report dates while holding candidate pools, wording, and questions fixed across earlier/later directions. All nine page scorers pass 0/32 LongMemEval-S report-order histories, and even an oracle constant-offset correction recovers at most 2/32 for Qwen3-8B. On 100 MemConflict report pairs queried the next day, MemReranker-4B and BGE-Reranker-v2-M3 pass 0/100, unconditionally favoring the later report on 90 and 70 pairs; shifting the query 91 days later drops MemReranker's always-later count to 25 while passes stay at 0/100, and Qwen3-8B passes drop from 1-30 to 0-4 across equivalent wordings. Conversely, delivering both reports resolves many ranker errors: unlabeled lexical pairing lifts 14B four-way passes on LongMemEval-S from 2/32 to 10-11/32, and supplying the correct report label lifts Gemma 3 12B eight-way naming on MemConflict from 43/100 to 99/100. Evaluating conversational memory thus requires separating evidence delivery, direction-sensitive selection, and answer generation. (The first author of this paper is a student.)

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
