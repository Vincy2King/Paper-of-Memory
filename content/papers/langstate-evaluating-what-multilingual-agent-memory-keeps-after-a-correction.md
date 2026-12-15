# LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.21429v1
- Published: 2026-12-14
- Updated: 2026-12-14
- Authors: Shivam Negi, Arpit Rawat, Rashi Jain, Spandan Ghose Chowdhury
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.21429v1

## One-Sentence Summary
An AI assistant can report a corrected fact while omitting another fact that still applies.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：An AI assistant can report a corrected fact while omitting another fact that still applies.

进一步看，论文的核心做法或实验重点可以概括为：It can also give the right answer after a correction takes effect even if it applied the change too early.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
An AI assistant can report a corrected fact while omitting another fact that still applies. It can also give the right answer after a correction takes effect even if it applied the change too early. LangState provides two sets of multilingual test cases to detect these failures. In 48 held-out episodes with English, Hindi, and Spanish source texts, automated judges rated both A-MEM and Mem0 1.0.11 correct on every updated fact. A-MEM included the unchanged fact in all 48 answers and Mem0 included it in 37. The memory records showed that ten of the missing facts were never stored and one was overwritten before retrieval. In a separate test of 48 variants of four English-Hindi timelines, Mem0 1.0.11 passed 41 branches and Mem0 2.2.1 passed 47. In a post hoc analysis, we rescored the older release using only the final temporal probe and the unchanged fact. All 48 branches passed. The release includes the test cases, scored answers, and a script to reproduce both sets of scores.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
