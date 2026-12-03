# MaRSNav: Context-Aware Spatial Memory Retrieval and Revisable Task State for Continuous Vision-and-Language Navigation

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.38940v1
- Published: 2026-11-28
- Updated: 2026-11-28
- Authors: Chenghao Li, Shengyin Wang, Mohan Ren, Zhenghao Li, Hujun Yin, Xiaoxiao Cheng
- Tags: agent, context, retrieval
- Categories: cs.CV, cs.AI, cs.RO
- URL: http://arxiv.org/abs/2611.38940v1

## One-Sentence Summary
Continuous vision-and-language navigation (VLN) re- quires agents to leverage historical spatial information while accurately tracking their progress through multi- step...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Continuous vision-and-language navigation (VLN) re- quires agents to leverage historical spatial information while accurately tracking their progress through multi- step instructions.

进一步看，论文的核心做法或实验重点可以概括为：However, directly incorporating his- torical observations into vision-language models (VLMs) increases input sequence length and self-attention cost, while errors in task-progress estimation can propagate across...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.CV, cs.AI, cs.RO

## Abstract Snapshot
Continuous vision-and-language navigation (VLN) re- quires agents to leverage historical spatial information while accurately tracking their progress through multi- step instructions. However, directly incorporating his- torical observations into vision-language models (VLMs) increases input sequence length and self-attention cost, while errors in task-progress estimation can propagate across navigation decisions. To address these challenges, we propose MaRSNav, a unified framework that inte- grates task-conditioned spatial memory retrieval, revis- able subtask tracking, and grounded navigation predic- tion. A frozen geometry encoder constructs external spatial memory from multi-view history, which the VLM retrieves through context-conditioned decoder-level cross-attention. A persistent subtask state tracks navigation progress, with training-time perturbations encouraging correction of in- accurate estimates. Role-specific queries jointly predict image-space waypoints and local trajectories in a single forward pass, supported by auxiliary future-feature super- vision. Trained solely on R2R-CE and RxR-CE navigation demonstrations, without DAgger or additional navigation training data, MaRSNav achieves success rates of 65.4% and 66.5% on their respective val-unseen splits, outper- forming several methods trained with over 10 million ad- ditional samples.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
