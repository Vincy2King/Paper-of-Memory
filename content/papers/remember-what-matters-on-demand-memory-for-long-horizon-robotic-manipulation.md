# Remember What Matters: On-Demand Memory for Long-Horizon Robotic Manipulation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.49986v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Yaoting Huang, Yifu Yuan, Yue Wang, Yutong Li, Shuoheng Zhang, Hongyao Tang, Pengyi Li, Yi Ma, Yan Zheng, Jiangye Hao
- Tags: retrieval
- Categories: cs.RO, cs.AI
- URL: http://arxiv.org/abs/2612.49986v1

## One-Sentence Summary
Memory is essential for long-horizon robotic manipulation: robots must remember task progress and retrieve historical visual details.

## Introduction
这篇论文被纳入仓库，是因为它和 `retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory is essential for long-horizon robotic manipulation: robots must remember task progress and retrieve historical visual details.

进一步看，论文的核心做法或实验重点可以概括为：The key lies in accurately associating the current task with relevant memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.RO, cs.AI

## Abstract Snapshot
Memory is essential for long-horizon robotic manipulation: robots must remember task progress and retrieve historical visual details. The key lies in accurately associating the current task with relevant memory. We propose OnCue, a hierarchical memory framework that supports task-guided recall. Language descriptions record task progress, while subtask indices address the corresponding historical visual memories; scene-level and object-level memory preserve scene layout, object appearance, and location. The high-level planner generates the current subtask, selects relevant completed stages for visual-memory retrieval, and predicts bounding boxes around task-relevant objects in the current observation for future memory storage; the low-level executor combines the current image, subtask, and retrieved visual memory to execute manipulation. We evaluate OnCue on RMBench and RoboTwin-MeM, achieving average success rates of 84.0% and 95.8%, respectively, outperforming the strongest baseline by 16.2 and 19.8 percentage points. We also evaluate on three tasks across two real robot platforms, achieving an average success rate of 88.3%. We further conduct ablation studies and demonstrate the importance of memory design for long-horizon robotic manipulation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
