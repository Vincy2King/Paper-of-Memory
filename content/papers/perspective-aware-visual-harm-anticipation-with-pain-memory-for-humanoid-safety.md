# Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.06981v1
- Published: 2026-12-04
- Updated: 2026-12-04
- Authors: Jonas Kiemel, Minoru Asada, Erhan Öztop, Tamim Asfour
- Tags: memory
- Categories: cs.RO, cs.AI
- URL: http://arxiv.org/abs/2612.06981v1

## One-Sentence Summary
Anticipating physical harm is crucial for humanoid robots acting in unstructured environments.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Anticipating physical harm is crucial for humanoid robots acting in unstructured environments.

进一步看，论文的核心做法或实验重点可以概括为：We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.RO, cs.AI

## Abstract Snapshot
Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the pain risk for living beings involved in the collision and for a human hypothetically placed in the robot's situation. A Vision-Language Model (VLM) rates each risk on a scale from 0 to 10 and provides a concise keyword-based rationale. A lightweight pain memory retrieves earlier estimates for previously encountered objects in less than 70 ms and, at a conservative similarity threshold, serves 18 of 48 subsequent object appearances without a wrong association. Comparing four recent VLMs on real and synthetic images, we find that the models separate harmless from potentially harmful objects, consistently assign non-zero pain risks only to sentient beings, and identify different harm mechanisms for robots and humans.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
