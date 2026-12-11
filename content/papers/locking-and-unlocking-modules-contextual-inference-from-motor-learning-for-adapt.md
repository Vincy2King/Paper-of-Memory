# Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14069v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Tianyu Wang, Xi Vincent Wang, Lihui Wang
- Tags: agent, context
- Categories: cs.AI, cs.LG
- URL: http://arxiv.org/abs/2612.14069v1

## One-Sentence Summary
Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects.

进一步看，论文的核心做法或实验重点可以概括为：Motor learning credits errors to their source, recalls contexts and keeps accurate models locked.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：context memory
- 来源分类信息：cs.AI, cs.LG

## Abstract Snapshot
Agents combining modules such as perception, dynamics and control must adapt without overwriting accurate ones, even when shared errors mix their effects. Motor learning credits errors to their source, recalls contexts and keeps accurate models locked. In factored contextual inference (FCI), each module keeps a sticky Chinese-restaurant-process context memory, and a joint posterior over changed modules unlocks them from a protected base for gated online correction (FCI-F). We characterise when shared channels separate module changes and show that composing exactly known stored contexts is identification, with cost independent of parameter dimension at fixed separation. In modular linear systems, gains from factoring and memory grow with module dimension. In 50 closed-loop LIBERO-spatial episodes, removing memory, factoring, lock, gate or tracker raises hand deviation where predicted (0.07 to 0.80 cm), and the joint posterior lowers it by 0.18 cm against bounded independent learners, mostly after a change. With FCI-F's tracker and a calibrated base prior, factorial switching with memory matches FCI-F within 0.10 cm (secondary). Whole-stream point estimates of success or accuracy lie within 0.05 of the best adaptive comparison. Around a frozen vision-language-action policy, FCI-F is non-inferior to a tuned always-on learner (margin 0.05), leads a learned adaptation module by 0.17 to 0.44 in success beyond its training range, and returns to base more slowly when a perception path lies outside its signature. Around a frozen classifier, FCI composes two shifts 4.0 percentage points better than a matched global posterior. Nineteen evaluations were pre-registered internally, fourteen with verifiable code hashes.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
