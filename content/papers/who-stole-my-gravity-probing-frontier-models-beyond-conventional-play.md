# Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05882v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Mingyu Zhang, Yan Li, Yanjie Chen, Siyuan Chen, Tianxi Tan, Yuxiang Wu, Mohan Chen, Tianhao Cai, Bowen Ma, Youbin He, Kexuan Zhou, Jiaxin Li, Cewu Lu, Yong-Lu Li
- Tags: agent, benchmark, context, long-term
- Categories: cs.AI, cs.CV, cs.LG
- URL: http://arxiv.org/abs/2612.05882v1

## One-Sentence Summary
As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change?

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change?

进一步看，论文的核心做法或实验重点可以概括为：Existing benchmarks reveal both progress and limitations, but scores on familiar tasks alone do not distinguish strategy reuse from adaptation through interaction.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.CV, cs.LG

## Abstract Snapshot
As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change? Existing benchmarks reveal both progress and limitations, but scores on familiar tasks alone do not distinguish strategy reuse from adaptation through interaction. To probe this distinction, we introduce CounterPlay, an interaction benchmark of 615 tasks across 108 video games. Its diagnostic subset pairs changes to mechanics, goals, and constraints within visually and operationally complex games. Here, matched comparisons connect performance changes to task conditions, available feedback, and response time, providing a basis for diagnosing failures. Among six frontier models, GPT-6 Astra leads overall, yet even the strongest models remain far below human performance in counterfactual adaptation, rapid reaction, and long-term memory. Yet these gaps conceal retained abilities: with prior context available, leading models follow early requirements despite intervening tasks. Moreover, slowdown, feedback-retaining retries, and exploration-refined code recover some initial failures. Together, these findings make capability boundaries testable under changing conditions, connecting failure diagnosis to concrete targets for improving interactive intelligence.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
