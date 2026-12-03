# Cognitive Map as Reference Path Measure: The Hippocampus as a Schrödinger Bridge Sampler

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.02373v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Yuhang He, Chenyu Wu, Boyu Pan, Xiao Zhang, Dingzhou Cai, Fang Fang, Si Wu
- Tags: retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.02373v1

## One-Sentence Summary
A cognitive map enables animals to recall past journeys, plan future routes, and imagine unexperienced paths.

## Introduction
这篇论文被纳入仓库，是因为它和 `retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A cognitive map enables animals to recall past journeys, plan future routes, and imagine unexperienced paths.

进一步看，论文的核心做法或实验重点可以概括为：How a single neural circuit generates such diverse sequential experiences from learned knowledge remains a fundamental open question.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.AI

## Abstract Snapshot
A cognitive map enables animals to recall past journeys, plan future routes, and imagine unexperienced paths. How a single neural circuit generates such diverse sequential experiences from learned knowledge remains a fundamental open question. We propose that a cognitive map defines a reference path measure, a probability distribution over sequence spaces, and that the hippocampus constructs goal-directed episodes by solving a Schrödinger bridge problem under endpoint constraints. In this framework, present cues and terminal evidence modulate sequence generation through a continuation field that evaluates path reachability to target outcomes. We demonstrate that this computation is naturally realized by hippocampal circuit dynamics: recurrent relaxation computes the continuation field, dendritic gain modulates assembly transitions, and inhibitory competition governs event completion. Furthermore, offline replay supplies internal endpoint expectations, enabling contrastive calibration of boundary representations against waking experience. Across network simulations and large-scale hippocampal electrophysiological recordings (HC-3, HC-11, and DANDI 000978), our model recovers exact path laws, reveals reusable temporal structure, accurately predicts complete-event trajectories and durations under boundary conditioning, and accounts for experience-dependent shifts in sleep replay. This work unifies attractor dynamics with conditional generative modeling, providing a shared computational foundation for memory retrieval, prospective planning, and offline consolidation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
