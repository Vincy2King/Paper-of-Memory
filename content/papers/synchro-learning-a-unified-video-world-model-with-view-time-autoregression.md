# Synchro: Learning a Unified Video World Model with View-Time Autoregression

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.04228v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal
- Tags: context, long-term, retrieval
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.04228v1

## One-Sentence Summary
Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time.

进一步看，论文的核心做法或实验重点可以概括为：We introduce Synchro, a video world model that unifies these settings through view-time autoregression.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, long-term, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time. We introduce Synchro, a video world model that unifies these settings through view-time autoregression. Synchro generates one video chunk of any view at a time, conditioned on a shared memory of all given and generated observations. This formulation facilitates joint learning of single- and multi-view generation, using shared context to maintain long-term consistency and cross-view synchronization. To support open-domain learning, we construct SyncOpenVid by re-rendering real-world videos into synchronized multi-view groups. We further introduce sparse view-time attention for efficient memory retrieval and marginal distribution matching distillation, which enables learning a many-view student from a two-view teacher. Together, these allow Synchro to generate up to four views in real time from open-domain images or videos over long rollouts, with only a 1.3B backbone. The same model also supports applications such as sparse-view and panorama-based exploration, joint first- and third-person generation, and out-of-sight dynamics. Synchro matches or outperforms recent models in memory consistency, cross-view synchronization, and camera control. Strong length extrapolation also emerges, as Synchro sustains consistent 60-second single-view rollouts despite training on clips of up to 20 seconds.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
