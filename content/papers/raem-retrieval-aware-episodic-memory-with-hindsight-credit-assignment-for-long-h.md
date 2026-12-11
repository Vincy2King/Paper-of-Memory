# RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12668v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Deshu Chen, Yuchen Liu, Xigui Li, Chao Qu, Yuan Qi
- Tags: benchmark, context, episodic, retrieval
- Categories: cs.RO, cs.LG
- URL: http://arxiv.org/abs/2612.12668v1

## One-Sentence Summary
Long-horizon manipulation requires acting on information that is no longer visible in the current observation.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, context, episodic, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon manipulation requires acting on information that is no longer visible in the current observation.

进一步看，论文的核心做法或实验重点可以概括为：We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, context, episodic, retrieval
- 检索关键词命中：episodic memory
- 来源分类信息：cs.RO, cs.LG

## Abstract Snapshot
Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions. Prior systems organize memory as a flat buffer and use task-agnostic heuristics to decide what to store, without considering whether a frame will later be useful. We present RAEM (Retrieval-Aware Episodic Memory), built on two ideas. First, keyframe images remain the primary episodic evidence, while policy-generated labels and fixed text and visual representations form a lightweight semantic index that consolidates frames by meaning rather than temporal proximity and retrieves relevant images on demand; capacity-based eviction bounds the bank. Second, we formulate keyframe write and release decisions as reinforcement learning actions. An RL hindsight reward retroactively credits a write when its stored frame is retrieved in a successful later segment, while a storage cost encourages selective retention. We evaluate RAEM on two benchmarks with complementary long-horizon memory demands: RoboMemArena contains 26 tasks across four memory-dependent categories, while RoboMME standardizes 16 tasks spanning temporal, spatial, object, and procedural memory. The complete system improves over the strongest benchmark baselines: it achieves 50.0% TSR / 63.1% CSR versus 38.5% / 55.2% on RoboMemArena, and 41.63% versus 29.00% under SimpleSG and 60.00% versus 42.38% under GroundedSG on RoboMME. On RoboCerebra, it further raises average success from 16.55% to 25.43%. Under matched comparison settings, our method outperforms symbolic and context-integrated perceptual-memory baselines.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
