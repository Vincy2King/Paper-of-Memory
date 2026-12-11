# RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14388v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Shulin Tian, Shoukang Hu, Heecheol Kim, Seongheon Park, Yukang Cao, Namiko Saito, Hongyuan Zhu, Yasuyuki Matsushita, Ziwei Liu
- Tags: context
- Categories: cs.RO, cs.AI, cs.CV
- URL: http://arxiv.org/abs/2612.14388v1

## One-Sentence Summary
Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input.

进一步看，论文的核心做法或实验重点可以概括为：While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.RO, cs.AI, cs.CV

## Abstract Snapshot
Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input. While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update. Effectively maintaining and utilizing semantic-guided online memory raises two coupled challenges: identifying when the observation stream provides sufficient evidence to record such a change, and how the retained history can be turned into actionable context for subsequent execution. We introduce RoboMemo, a semantic-guided online memory framework that couples memory maintenance with policy execution. For memory maintenance, a lightweight Status Head uses the current and preceding action chunks to anticipate when evidence of a task-relevant change is likely to emerge, while an execution controller localizes the corresponding evidence window as execution unfolds. A frozen multimodal writer then determines what semantic change is supported by the collected evidence and adds, revises, or removes memory terms accordingly. For memory utilization, the retained memory and localized visual evidence are jointly reasoned over to derive a short-horizon subgoal and a task-relevant visual keyframe that condition the vision-language-action (VLA) policy for subsequent execution. RoboMemo achieves 60.13% average success over the 16 RoboMME tasks and 42.5% over four real-robot tasks, outperforming the strongest baselines at 56.83% and 35.0%. With the same architecture and memory pipeline, it also surpasses the methods proposed with RMBench and RoboMemArena, reaching 76.2% and 43.5% task success.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
