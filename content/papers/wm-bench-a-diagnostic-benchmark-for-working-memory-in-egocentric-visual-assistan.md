# WM-Bench: A Diagnostic Benchmark for Working Memory in Egocentric Visual Assistants

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.38397v1
- Published: 2026-11-28
- Updated: 2026-11-28
- Authors: Amir Mousavi, Leslie Neely, John Davis, John Quarles
- Tags: benchmark, long-term, retrieval
- Categories: cs.CV, cs.AI, cs.HC
- URL: http://arxiv.org/abs/2611.38397v1

## One-Sentence Summary
Egocentric visual assistants must keep information about previously observed objects accessible while new observations arrive under limited working-memory capacity.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Egocentric visual assistants must keep information about previously observed objects accessible while new observations arrive under limited working-memory capacity.

进一步看，论文的核心做法或实验重点可以概括为：An object's relevance may become clear only during a later action.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, long-term, retrieval
- 检索关键词命中：long-term memory, memory retrieval, working memory
- 来源分类信息：cs.CV, cs.AI, cs.HC

## Abstract Snapshot
Egocentric visual assistants must keep information about previously observed objects accessible while new observations arrive under limited working-memory capacity. An object's relevance may become clear only during a later action. A vision-language model (VLM) reports object names; working memory retains some, long-term memory retrieves older names, and a reader uses the current frame and available names to predict the next object. End-to-end accuracy cannot identify where needed information was lost. We introduce WM-Bench, a benchmark that separates these stages using fixed VLM name streams. It evaluates 54 memory policies on 101 held-out egocentric recordings (11.55 hours), reserving future-action annotations for independent scoring and offline reference policies. Policies include conventional caches, cognitively inspired implementations, and proxies for published memory systems, with separate behavioral tests. With seven stored names, selecting the first reported name per frame improves retention by 15.9 percentage points over the same least-recently-used cache without selection; retrieval raises availability by 20.5 points. Where the current frame's name report omits the target, a list built from future actions improves next-object prediction within three guesses by 34.7 points over an unrelated list. A deployable policy combining selective admission with recency and frequency improves by 6.0 points over first-in-first-out memory. WM-Bench distinguishes what is reported, retained, retrieved, and used. The pre-registration, CPU-replay code, cached name streams, audit materials, and reproduction instructions will be released upon acceptance.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
