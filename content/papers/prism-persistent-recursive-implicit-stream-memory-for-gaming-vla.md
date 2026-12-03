# PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.01586v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Kailing Li, Ruoxuan Zhang, Zheyuan Zhou, Liang Du, Yuqian Fu, Lechao Zhang, Boyang Chu, Zixun Sun, Xiaoling Wang, Tianwen Qian
- Tags: agent, compression, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.01586v1

## One-Sentence Summary
Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, compression, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control.

进一步看，论文的核心做法或实验重点可以概括为：Existing approaches struggle to preserve this history in compact representations that can be updated continuously.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, compression, long-term
- 检索关键词命中：long-term memory, memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be updated continuously. Inspired by human memory's selective retention and forgetting across timescales, we present PRISM (Persistent Recursive Implicit Stream Memory), a memory-augmented VLA framework for real-time game control. Its Recursive Memory-Former (ReMe-Former) uses task instructions and stored memory to encode observations and executed actions into latent memory tokens. With GRU-style gated updates, short-term memory frequently incorporates new evidence, while long-term memory consolidates the short-term state less frequently to retain earlier events and task progress. Through multigranular history QA from gameplay videos, ReMe-Former learns task-conditioned compression and selective recurrent updates to maintain persistent implicit memory. Experiments show that PRISM achieves 59.0% success on MCU All and 44.5% on MineDojo, exceeding the strongest baselines, and leads on other in-domain tasks and OOD evaluation, highlighting the value of our stream memory. The project page is at https://teacher-tom.github.io/prism/.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
