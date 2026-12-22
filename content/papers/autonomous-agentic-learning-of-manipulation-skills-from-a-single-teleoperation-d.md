# Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.35284v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Jing Liu, Toshiaki Koike-Akino, Ye Wang, Alexander Schperberg, Kei Suzuki, Pu Wang, Moitreya Chatterjee, Daniel Nikovski
- Tags: agent
- Categories: cs.RO, cs.AI
- URL: http://arxiv.org/abs/2612.35284v1

## One-Sentence Summary
Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results,...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can...

进一步看，论文的核心做法或实验重点可以概括为：We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：persistent memory
- 来源分类信息：cs.RO, cs.AI

## Abstract Snapshot
Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its tenth trial, with 96.3% of the tabletop on the bench. We ask whether a single human teleoperation demonstration can help an agent master the needed skills effectively and efficiently, and go beyond imitating it. We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic manipulation policy, through curriculum learning on the whole task: e.g., first efficacy & efficiency, then safety, then robustness to the initial state. In the tabletop rotation experiment, AALS-1T consistently outperformed the baselines in rotation accuracy, reaching the target orientation from all seven tested starting orientations with the entire tabletop on the bench at the end of each run. The learned skills also generalize to unpracticed reverse-direction rotation target.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
