# EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.36464v1
- Published: 2026-11-26
- Updated: 2026-11-26
- Authors: Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, wang jingbo, Jiaming Wang, Hang Zhang, Fei Wang, Yuting Xu, Tianlin Zhang, Xu Hu, Xiuxian Li, Wei Zhang, Mingyang Yin, Jia Lu, Junran Peng, Zhaoxiang Zhang, Mu Xu, Jiaheng Liu
- Tags: agent, benchmark, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.36464v1

## One-Sentence Summary
Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions.

进一步看，论文的核心做法或实验重点可以概括为：Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. We introduce EmbodiedExploreGym, a configurable 3D interactive environment built on UnrealZoo for constructing and evaluating embodied tasks. The Gym provides first-person observations and a unified tool interface that handles spatial computation and path execution, so evaluation can focus on task planning. Within this environment, we construct EmbodiedExploreBench, comprising 307 validated tasks covering 12 task types in 11 indoor and outdoor scenes. Evaluation of 12 MLLMs on this benchmark measures sustained task execution, with the strongest model, Gemini-4-Argon, completing 67.43% of tasks. Long-term memory distinguishes model performance, and the rankings by subtask completion and overall task success reveal the importance of coordinating execution across task stages. These findings identify priorities for developing embodied agents powered by MLLMs that can reliably plan and complete these tasks.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
