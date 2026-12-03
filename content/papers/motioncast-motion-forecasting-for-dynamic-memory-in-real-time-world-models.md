# MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03795v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Zhiyuan Zhang, Wangguandong Zheng, Yansong Qu, Quanjian Song, Zesong Yang, Anbang Wang, Yuhao Liu, Jing Liao
- Tags: long-term, retrieval
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.03795v1

## One-Sentence Summary
Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time.

## Introduction
这篇论文被纳入仓库，是因为它和 `long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：long-term, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time. Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused. We propose \textbf{MotionCast}, a unified \emph{plan--retrieve--generate} framework that explicitly couples future-state prediction with memory retrieval. MotionCast jointly models RGB videos and instance-level track maps, predicting future trajectories with only a single denoising step as a lightweight motion plan, which is then used to retrieve and align relevant historical appearance for subsequent RGB generation. Trajectory-Guided Dynamic Memory uses the predicted motion to retrieve and place historical object appearance alongside camera-aligned scene memory. We further distill MotionCast into a causal few-step streaming generator for efficient interactive generation. Experiments demonstrate improved long-term consistency in both scene recall and dynamic evolution, while preserving these advantages under real-time streaming generation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
