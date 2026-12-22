# Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.34986v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Deepesh Sonar
- Tags: benchmark, conversation
- Categories: cs.AI, cs.CL, cs.IR
- URL: http://arxiv.org/abs/2612.34986v1

## One-Sentence Summary
The same conversational memory, unchanged, wins on one benchmark and loses on another.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：The same conversational memory, unchanged, wins on one benchmark and loses on another.

进一步看，论文的核心做法或实验重点可以概括为：With a 2,000-token memory, plain vector search with dates is 11.1 points ahead of ICE, a memory we built, on LongMemEval, and ICE is 17.4 points ahead on six people's real chat histories; counting only the evidence...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, conversation
- 检索关键词命中：conversational memory
- 来源分类信息：cs.AI, cs.CL, cs.IR

## Abstract Snapshot
The same conversational memory, unchanged, wins on one benchmark and loses on another. With a 2,000-token memory, plain vector search with dates is 11.1 points ahead of ICE, a memory we built, on LongMemEval, and ICE is 17.4 points ahead on six people's real chat histories; counting only the evidence each memory puts in the prompt, with no answering model and no judge, the sign flips the same way. We ask what makes a memory system win, its architecture or the benchmark, by taking one memory apart and one test apart: ICE has a switch for every part, and LSREP replays a conversation through a memory and asks each question again as the history grows, against keys that change when a fact does. Across 19 histories, three public benchmarks, five memories and two answering-and-judging set-ups, in a pre-registered study with every revision dated, we find that (i) the sign is set mostly by whose words a question asks about: on the user's words ICE and vector search cannot be told apart, on the assistant's ICE leads by 18.5 accuracy points, because a search over single messages finds the short question and not the long reply, and tests differ widely in how often they ask about replies; (ii) who wins depends on the test, and the order of other memories moves too; (iii) on long real chats at a 2,000-token budget one part carries ICE's lead, a reranker, and nothing ICE adds beyond two searches and a reranker was shown to change accuracy; and (iv) a wrong answer has three causes, not found, not kept, or misread, which one score adds up. We release the harness, the synthetic suite and the means to rebuild the six public histories.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
