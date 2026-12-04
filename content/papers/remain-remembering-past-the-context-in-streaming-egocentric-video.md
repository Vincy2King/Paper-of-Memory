# REMAIN: Remembering Past the Context in Streaming Egocentric Video

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05562v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: An-Kai Chen, Yi-Chun Chang, Cheng-Han Chiang, Chi-Wei Lee, Wingwa Fu, Po-Chih Kuo, Shang-Hong Lai
- Tags: context, long-term
- Categories: eess.IV, cs.CV, cs.IR, cs.MM
- URL: http://arxiv.org/abs/2612.05562v1

## One-Sentence Summary
Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention.

进一步看，论文的核心做法或实验重点可以概括为：Existing streaming models discard or compress distant history, losing context from hours earlier, whereas long-video memory systems preserve it by captioning every clip with a generative model regardless of query demand.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：eess.IV, cs.CV, cs.IR, cs.MM

## Abstract Snapshot
Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention. Existing streaming models discard or compress distant history, losing context from hours earlier, whereas long-video memory systems preserve it by captioning every clip with a generative model regardless of query demand. We introduce REMAIN, which pairs a local streaming window with a caption-free long-term memory. Instead of captions, REMAIN indexes past clips by two complementary keys, speech and frames, and reads the retrieved clips with the current window in one model call. By bypassing dense captioning during ingestion, REMAIN writes memory continuously at low cost while remaining ready to answer a query at any moment. On TeleEgo's multi-hour egocentric streams, REMAIN preserves accuracy on queries whose evidence lies within the window, and improves accuracy by 9.1 points once the evidence falls outside it. On EgoLifeQA's week-long stream, with every setting carried over from TeleEgo, it improves accuracy over the window alone by 7.2 points. With speech recognition as a front end shared by every method, writing the memory takes 84 to 94% less GPU time than captioning every clip. These findings demonstrate that, given transcribed speech, multi-hour egocentric streams can be indexed cheaply and interpreted strictly on demand. Code and the evaluation protocol will be released.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
