# DriveMem: Graph Memory for Experience-Guided Trajectory Selection in Autonomous Driving

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.42869v1
- Published: 2026-12-26
- Updated: 2026-12-26
- Authors: Haipeng Liu, Ben Lu, Huimin Wang, Yiming Shu, Pei Liu, Bihao Cui, Teng Zhang, Kun Zhan, Jun Ma
- Tags: memory
- Categories: cs.RO, cs.IR
- URL: http://arxiv.org/abs/2612.42869v1

## One-Sentence Summary
Autonomous driving planners often generate multiple plausible trajectory proposals for the same scene.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Autonomous driving planners often generate multiple plausible trajectory proposals for the same scene.

进一步看，论文的核心做法或实验重点可以概括为：The challenge is to select the safest and most effective proposal when these candidates lead to different driving outcomes.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.RO, cs.IR

## Abstract Snapshot
Autonomous driving planners often generate multiple plausible trajectory proposals for the same scene. The challenge is to select the safest and most effective proposal when these candidates lead to different driving outcomes. We introduce DriveMem, a graph-memory framework for experience-guided selection from multimodal trajectory proposals. During offline candidate evaluation, DriveMem evaluates the selected trajectory and its alternatives. Successful selections and improved alternatives are organized into prototypes indexed by observable driving conditions and linked to their trajectory records. At inference time, a bounded, rarity-aware memory retrieves related prototypes, while a residual critic combines retrieved trajectory features with planner and scene features to predict each candidate's score change relative to the original choice. A risk gate switches candidates only when the predicted aggregate gain exceeds a calibrated threshold, and the predicted safety-score decreases remain within a specified tolerance. DriveMem achieves 91.6 PDMS on NAVSIM v1, 88.1 EPDMS on NAVSIM v2, and 24.67 combined EPDMS on NAVHARD. It also achieves the lowest reported displacement error at both 3s and 5s on the validation and test splits of WOD-E2E. These results show that offline-evaluated experience can improve selection among multimodal trajectory proposals without retraining the base planner or generating trajectories outside its candidate set.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
