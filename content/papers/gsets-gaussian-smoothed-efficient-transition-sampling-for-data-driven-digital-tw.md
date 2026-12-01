# GSETS: Gaussian Smoothed Efficient Transition Sampling for Data-Driven Digital Twin Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.35186v1
- Published: 2026-11-25
- Updated: 2026-11-25
- Authors: Ahmad Al-Khateeb, Naheel Kamal, Eman Hammad, Sertac Bayhan, Haitham Abu-Rub
- Tags: memory-augmented
- Categories: cs.LG, eess.SY
- URL: http://arxiv.org/abs/2611.35186v1

## One-Sentence Summary
Data-driven models and digital twins are fundamentally limited by the quality of their training data, and acquisition cost often constrains how much can be collected.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory-augmented` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Data-driven models and digital twins are fundamentally limited by the quality of their training data, and acquisition cost often constrains how much can be collected.

进一步看，论文的核心做法或实验重点可以概括为：Conventional one-shot methods such as uniform grid and random sampling determine where samples are placed in the operating space, but not the order in which they are visited, leaving the step transitions that dictate...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：memory-augmented
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.LG, eess.SY

## Abstract Snapshot
Data-driven models and digital twins are fundamentally limited by the quality of their training data, and acquisition cost often constrains how much can be collected. Conventional one-shot methods such as uniform grid and random sampling determine where samples are placed in the operating space, but not the order in which they are visited, leaving the step transitions that dictate transient behavior unoptimized. Adaptive sampling partially addresses this, but only through a closed loop that retrains the surrogate at every step, which is impractical when data acquisition and training are structurally decoupled. This paper introduces Gaussian-Smoothed Efficient Transition Sampling (GSETS), a one-shot trajectory generation framework that maximizes transition diversity and information density per sample. Base GSETS performs a memory-augmented random walk over a discretized state space, tracking prior exploration in a global visitation heatmap updated by Gaussian penalties and selecting successive targets via a temperature-controlled Softmax. Hierarchical GSETS extends this from node-level to edge-level penalization using a 4D transition tensor and a dual-kernel update, steering neighboring states away from paths parallel to recently explored vectors. The framework is evaluated by training a DNN surrogate with multi-scale time-window features on parallel-connected, dual power-sharing T-type rectifiers. Hierarchical GSETS reduces DC-link voltage tracking RMSE by 21% relative to random sampling under an identical budget, and 350 GSETS samples outperform grid and random baselines allocated nearly three times the data (N = 1000).

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
