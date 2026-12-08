# Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.10458v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar
- Tags: agent
- Categories: cs.RO, cs.AI, cs.LG
- URL: http://arxiv.org/abs/2612.10458v1

## One-Sentence Summary
Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code.

进一步看，论文的核心做法或实验重点可以概括为：Recent work suggests that LLMs can also read and write neural network weights directly.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：persistent memory
- 来源分类信息：cs.RO, cs.AI, cs.LG

## Abstract Snapshot
Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code. Recent work suggests that LLMs can also read and write neural network weights directly. We ask whether this weight-space programming extends to end-to-end robotics policies, such as Vision-Language-Action (VLA) models, where the effect of a weight change is visible through trajectories executed in a closed loop. Here, an agent must infer what happens inside the model and attribute behavioral effects to specific weight changes. We task LLM agents with directly editing the weights of a trained SmolVLA policy without gradients, using Git-style patches to track edits, independent checker agents to test claims from parallel sub-agents, and persistent memory to record what the agents learn. In a simulated grasping task, the system diagnosed and corrected the misplacement of the SO-101 robot arm's base and two other numerical training setup errors, metrically changing the VLA model's action outputs by directly editing its weights. These edits subsequently raised the held-out success from 15/60 to 49/60 episodes while reducing action jitter about fourfold; in a small exploratory hardware trial, its calibration edits produced grasps where the unedited policy missed. However, in further experiments, it failed on tasks aiming to make the policy reach for a cube outside its trained workspace or grasp a cup by its handle. We hypothesize that weight-space programming of a VLA succeeds when the required information is already present in the network.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
