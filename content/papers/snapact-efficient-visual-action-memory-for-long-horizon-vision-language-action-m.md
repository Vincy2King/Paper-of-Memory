# SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03522v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang, Yu-Chiang Frank Wang
- Tags: benchmark
- Categories: cs.CV, cs.AI, cs.LG, cs.RO
- URL: http://arxiv.org/abs/2612.03522v1

## One-Sentence Summary
Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions.

进一步看，论文的核心做法或实验重点可以概括为：While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark
- 检索关键词命中：memory benchmark, memory benchmarks
- 来源分类信息：cs.CV, cs.AI, cs.LG, cs.RO

## Abstract Snapshot
Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this paper, we propose SnapAct, an efficient VLA memory framework that achieves a lightweight and informative memory via visual-action tokens. SnapAct takes a snapshot as a visual anchor at each policy call, and trains a self-supervised action module to summarize the actions executed between these anchors into a token through reconstruction. These visual-action tokens enable memory-enhanced policy learning, turning the VLA into a history-aware policy conditioned on what it saw and did before. Extensive experiments on two long-horizon memory benchmarks demonstrate that SnapAct achieves strong performance with up to $12.8\times$ less computation and $49\times$ less storage than state-of-the-art memories. Its memory further helps the policy imitate demonstrated motions in an action-native manner, while each action token can be decoded back into robot actions, keeping every past moment retrievable.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
