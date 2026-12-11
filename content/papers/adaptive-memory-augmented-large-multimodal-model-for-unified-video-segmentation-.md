# Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.16148v1
- Published: 2026-12-10
- Updated: 2026-12-10
- Authors: Jingfeng Gou, Zhengyuan Cao, Chengrui Lu, Jisheng Dang, Bimei Wang, Hong Peng, Jingwen Zhao, Bin Hu, Qi Tian, Tat-Seng Chua
- Tags: benchmark, retrieval
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.16148v1

## One-Sentence Summary
Multimodal large language models exhibit powerful open-ended reasoning for images and short videos.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multimodal large language models exhibit powerful open-ended reasoning for images and short videos.

进一步看，论文的核心做法或实验重点可以概括为：Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, retrieval
- 检索关键词命中：memory augmented, memory retrieval, memory-augmented
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To mitigate this issue, we present an adaptive memory-augmented multimodal large model for video segmentation and understanding. We store previous observations in an object-centric memory bank and adopt a task-conditioned sparse retrieval scheme, which selectively fetches the most pertinent object-level historical features guided by current instructions and segmentation goals, eliminating costly dense attention over full history. Further, an adaptive gated fusion module dynamically adjusts the weight of retrieved historical information to filter out irrelevant content and prevent noise buildup. For better performance without hurting base-model robustness, we generalize query-driven temporal evidence usage for diverse tasks: object-centric memory retrieval for segmentation and adaptive visual resource allocation for video understanding. This plug-and-play memory component can be seamlessly embedded into general multimodal video systems. Comprehensive evaluations yield steady improvements over competitive baselines on various video segmentation and understanding benchmarks, with prominent boosts for hard cases suffering from occlusion, appearance variation and severe distractors. Our code is available at https://github.com/18180000/AMaSa2VA.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
