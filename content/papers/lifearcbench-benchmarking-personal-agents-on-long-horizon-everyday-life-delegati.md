# LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.26010v1
- Published: 2026-12-16
- Updated: 2026-12-16
- Authors: Ruichao Mao, Teng Guo, Zhihao Liao, Hanxiu Chen, Zhou Fang, Hao Wang, Binghui Dong, Kui Liu, Zhubin Gu, Xingmin Zhu
- Tags: agent, benchmark, context, conversation, long-term
- Categories: cs.AI, cs.CL
- URL: http://arxiv.org/abs/2612.26010v1

## One-Sentence Summary
Large language models are becoming personal agents that run everyday errands for one user over months.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language models are becoming personal agents that run everyday errands for one user over months.

进一步看，论文的核心做法或实验重点可以概括为：Such delegation requires inferring the unstated premises of a terse request from bills, messages, and conversations that span months; respecting the permission boundary of each channel; and deciding when to intervene...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, conversation, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.CL

## Abstract Snapshot
Large language models are becoming personal agents that run everyday errands for one user over months. Such delegation requires inferring the unstated premises of a terse request from bills, messages, and conversations that span months; respecting the permission boundary of each channel; and deciding when to intervene proactively. We present LifeArcBench, a benchmark for personal agents in the Chinese everyday-services ecosystem. Agents act in an environment with transactional service ledgers, seven read-only connectors, and household long-term memory. Ten fictional personas in eight cities yield 600 consecutive episodes over 825 days, while each persona's searchable history grows from 9.2K to 166.8K tokens. Scoring is two-stage: deterministic code checks hard constraints, and a fine-tuned 4B option-judge scores the remaining semantics (86.33% accuracy, $κ=0.647$ on 300 doubly annotated trajectories). Across 12 models (7,200 trajectories) the best success rate is 78.00%. On 60 unprompted long-range episodes, a stronger BM25+dense retriever adds 11.7-15.0 points on two models, placing all past assistant conversations ($\le$60K tokens) in context lifts them to 56.7-75.0%, and handing over the 1-2 source records raises four representative models from 13.3-35.0% to 61.7-86.7%: the main bottleneck is proactive cross-domain query planning, followed by multi-constraint accounting. Models also diverge on pre-authorized direct handling, completing writes after consent, and proactive reminder timing.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
