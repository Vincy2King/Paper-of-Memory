# ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.38435v1
- Published: 2026-11-28
- Updated: 2026-11-28
- Authors: Jike Zhong, Yuxiang Lai, Ke Wang, Ming Li, Qianzhong Chen, Xi Xiao, Ethan Y. Don, Arpita Chowdhury, Shao-Yuan Lo, Konstantinos Psounis, Zheda Mai
- Tags: agent
- Categories: cs.RO, cs.AI, cs.CV
- URL: http://arxiv.org/abs/2611.38435v1

## One-Sentence Summary
Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last...

进一步看，论文的核心做法或实验重点可以概括为：Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.RO, cs.AI, cs.CV

## Abstract Snapshot
Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last placement succeeded. Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events between calls and may record what was commanded rather than what happened. Our key insight is that writing a memory and reading it have different requirements: writing must be fast and verified, while reading needs reasoning only when the memory changes. To this end, we propose ReflexMem, a memory layer for agentic VLA systems, in which a language-level planner steers a VLA policy. Lightweight perception programs process the observation stream on a CPU and detect candidate events; a verifier confirms events caused by the robot before they are written to an explicit, human-readable task state; and a subgoal writer is invoked when this state changes rather than at every decision, passing a short instruction for the next step to a VLA policy whose architecture is unchanged. With $π_{0.5}$ as the policy, ReflexMem completes 60 of 60 trials on two real-robot tasks, twice the strongest baseline on bean scooping, and achieves 92.9% on RoboMME with agent-written motion routines, within about three points of ground-truth memory, and 88.0% on the single-fact tasks of RMBench. The write path costs as little as 0.16 ms per camera frame, orders of magnitude below a VLM call.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
