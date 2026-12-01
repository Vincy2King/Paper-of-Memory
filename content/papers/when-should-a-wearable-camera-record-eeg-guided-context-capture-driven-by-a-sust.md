# When Should a Wearable Camera Record? EEG-Guided Context Capture Driven by a Sustained Brain State

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.36522v1
- Published: 2026-11-26
- Updated: 2026-11-26
- Authors: Namai Chandra, Dong Anh Khoa To
- Tags: context
- Categories: cs.HC
- URL: http://arxiv.org/abs/2611.36522v1

## One-Sentence Summary
Selective recording can reduce the amount of wearable-camera footage a user must store and review.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Selective recording can reduce the amount of wearable-camera footage a user must store and review.

进一步看，论文的核心做法或实验重点可以概括为：We use a sustained task-versus-rest state estimated from electroencephalography as a recording trigger and measure how smoothing the score changes which footage the camera would retain.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：working memory
- 来源分类信息：cs.HC

## Abstract Snapshot
Selective recording can reduce the amount of wearable-camera footage a user must store and review. We use a sustained task-versus-rest state estimated from electroencephalography as a recording trigger and measure how smoothing the score changes which footage the camera would retain. In offline replay, a per-person band-power model produces a continuous score, and a three-second persistence rule requests fixed ten-second clips. Across 45 held-out working-memory blocks from fifteen sessions and five people, exponential smoothing with a one-second half-life raised the probability of ranking a task window above a rest window from 76.6% to 79.8%. It reduced requested footage by 23% and retained at least five seconds of every task block. Total retained task time fell from 902 to 697 seconds. In 51 separate surprise-task recordings, an eight-electrode scalp-layout proxy achieved 82% ranking performance, compared with 84% for the full montage and 61-65% for eyeglass positions. The montage comparison informs electrode placement for surprise detection. The replay shows why recording policies should be evaluated in seconds of footage as well as by score discrimination.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
