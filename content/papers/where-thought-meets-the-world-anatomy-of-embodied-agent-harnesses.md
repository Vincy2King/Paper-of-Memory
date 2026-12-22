# Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33998v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Runyang Xia, Ziyi Zhang, Zihan Zhang, Linan Yue, Huirui Xu, Can Xie, Yizhi Wang, Yichen Xiao, Weibo Gao, Qisheng Su, Dongnan Gui, Zubin Zheng, Chenlong Yin, Shijie Lian, Bin Yu, Yao Zhang, Haishan Liu, Junli Ren, Shuo Tao, Yun Lin, Qiuzhi Liu, Kai Hu, Zhirui Zhang, Shimin Di, Lei Feng, Dengbao Wang, Jingdong Wang, Kai Chen, Yichao Du, Shuo Ren, Jiajun Zhang, Min-Ling Zhang
- Tags: agent, benchmark, episodic, long-term
- Categories: cs.RO, cs.AI
- URL: http://arxiv.org/abs/2612.33998v1

## One-Sentence Summary
Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, episodic, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems.

进一步看，论文的核心做法或实验重点可以概括为：However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, episodic, long-term
- 检索关键词命中：episodic memory
- 来源分类信息：cs.RO, cs.AI

## Abstract Snapshot
Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software environments, embodied harnesses mediate interaction with the physical world under continuous dynamics, partial observability, embodiment heterogeneity, and irreversible risks. Yet the runtime mechanisms that support embodied agents remain fragmented across robotic pipelines and implementation appendices, without a unified architectural perspective. This work establishes the embodied agent harness as a first-class architectural research object and develops a closed-loop analytical framework linking deliberative reasoning with low-level control. Building on this framework, we decompose the design space around three fundamental gaps: the grounding, continuity, and experience gaps. We examine how harnesses bind model intent to action--perception contracts across sim--real backends, sustain stateful multi-timescale execution with failure recovery, and turn episodic memory into runtime adaptation and continual data flywheels. We further synthesize multidimensional evaluation metrics and examine existing benchmark coverage, identifying persistent limitations in disentangling model and harness contributions to closed-loop performance. Even as foundation models advance, moving generalist robots from resettable laboratory trials to dependable long-term deployment remains a system-level challenge that depends on model--harness co-evolution with verifiable safety and evidence-grounded adaptation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
