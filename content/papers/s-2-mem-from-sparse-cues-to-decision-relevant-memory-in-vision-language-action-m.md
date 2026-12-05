# S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.06133v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun, Kaixi Ying, Xiaowen Qin, Ze Chen, Erjin Zhou, Yixing Gao
- Tags: memory-augmented
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.06133v1

## One-Sentence Summary
Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1)...

## Introduction
这篇论文被纳入仓库，是因为它和 `memory-augmented` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during...

进一步看，论文的核心做法或实验重点可以概括为：To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：memory-augmented
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentage points (pp), as well as 85.3% on RMBench (+17.5 pp) and 80.9% across seven real-world settings on two bimanual platforms (+41.4 pp). Furthermore, counterfactual visual-history interventions yield 92.0% target-switch accuracy, confirming closed-loop reliance on past visual evidence.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
