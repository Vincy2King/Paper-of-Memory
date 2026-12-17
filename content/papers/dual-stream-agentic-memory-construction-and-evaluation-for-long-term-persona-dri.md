# Dual-Stream Agentic Memory Construction and Evaluation for Long-Term Persona-Driven Conversational Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.06745v2
- Published: 2026-12-04
- Updated: 2026-12-16
- Authors: Rongsheng Zhang, Ruofan Hu, Weijie Chen, Jiji Tang, Shengyang Xu, Junnan Ren, Tangjie Lv, Tao Jin, Zhou Zhao
- Tags: agent, compression, context, conversation, long-term, retrieval
- Categories: cs.CL, cs.IR
- URL: http://arxiv.org/abs/2612.06745v2

## One-Sentence Summary
In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, compression, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models.

进一步看，论文的核心做法或实验重点可以概括为：External agentic memory frameworks are therefore used to retain past information.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, compression, context, conversation, long-term, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.IR

## Abstract Snapshot
In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models. External agentic memory frameworks are therefore used to retain past information. Existing frameworks predominantly store objective facts while deferring persona-specific interpretation to response generation, during which role cues are easily diluted across long retrieved contexts. This article contributes a dialogue dataset, a dual-stream memory framework, and systematic evaluation. First, RoleMemo is constructed across 2,052 personas in 23 domains and histories up to 256k tokens, with separate training and evaluation splits over four reasoning tasks and separate retrieval metrics for objective facts and persona-conditioned interpretations (termed insights). Second, a dual-stream framework, DualMem, is proposed to derive persona-conditioned insights during memory construction. It builds linked factual and insight streams inside a unified memory bank, with a 4-billion-parameter constructor trained via supervised fine-tuning and reinforcement learning on RoleMemo. On the RoleMemo evaluation split, zero-shot baselines driven by 685-billion-parameter models capture factual details but rarely retain persona-conditioned insights. In contrast, DualMem outperforms all eight memory baselines in factual and insight retrieval as well as dialogue quality at lower estimated construction cost. Further analyses demonstrate 7.20x history compression and consistent gains across construction models, retrieval depths, and judges.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
