# Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.41729v2
- Published: 2026-11-30
- Updated: 2026-12-01
- Authors: Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen
- Tags: benchmark, episodic
- Categories: cs.RO, cs.AI, cs.CV
- URL: http://arxiv.org/abs/2611.41729v2

## One-Sentence Summary
Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning.

进一步看，论文的核心做法或实验重点可以概括为：Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.RO, cs.AI, cs.CV

## Abstract Snapshot
Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given historical egocentric observations and a language instruction, its code front end synthesizes and visually refines a scene program against observed views before planning a collision-free path toward the instructed target. This code front end drives two interchangeable back ends: frozen video generators guided by structural proxies and 3D Gaussian Splatting for direct novel-view synthesis. In benchmark evaluation on Target-Bench, NavCWM lifts a frozen video renderer from 0.277 to 0.503 in weighted overall score, achieving state-of-the-art training-free performance and surpassing the fine-tuned reference. The same scene code and proxies also transfer zero-shot to two additional frozen video renderers with comparable results. Proxy ablations trace these gains to complete untextured 3D geometry rather than sparse landmarks, single-plane motion, or colored meshes. In real-world indoor and outdoor scenes, pairing executable spatial memory with Gaussian splatting outperforms episodic memory in long-horizon planning and enables instruction-driven data generation. To our knowledge, NavCWM is the first code world model for navigation, pointing toward interpretable, verifiable, and renderer-agnostic world representations for mobile robots.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
