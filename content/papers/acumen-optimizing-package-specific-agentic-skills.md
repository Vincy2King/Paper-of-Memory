# acumen: optimizing package-specific agentic skills

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.27552v1
- Published: 2026-12-16
- Updated: 2026-12-16
- Authors: Pau Badia-i-Mompel, Severin Dicks, Tim Treis, Fabian J. Theis, Anshul Kundaje
- Tags: agent, long-term
- Categories: cs.AI, cs.SE
- URL: http://arxiv.org/abs/2612.27552v1

## One-Sentence Summary
General-purpose coding agents can use written instructions (agent skills) to acquire package-specific knowledge without modifying model parameters.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：General-purpose coding agents can use written instructions (agent skills) to acquire package-specific knowledge without modifying model parameters.

进一步看，论文的核心做法或实验重点可以概括为：It remains unclear whether most available skills improve agent performance on relevant tasks or whether agents even decide to load them.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.SE

## Abstract Snapshot
General-purpose coding agents can use written instructions (agent skills) to acquire package-specific knowledge without modifying model parameters. It remains unclear whether most available skills improve agent performance on relevant tasks or whether agents even decide to load them. Here, we introduce acumen, a framework for developing and optimizing package-specific skills through iterative, quantitative evaluation across agent models. acumen measures task success, skill loading, and execution cost on curated tasks and iteratively refines instructions using feedback from agent failures, optionally supported by wiki-style long-term memory. The best-performing version is selected using validation tasks, evaluated on held-out test instances, and can be distributed with the package. We applied acumen to decoupler, a Python package for enrichment analysis of omics data. We generated and optimized skills independently using Claude Fable 5.1 and GPT-6 Astra, and evaluated them across seven agent models from Anthropic and OpenAI. Skills generated from the codebase with a single prompt, without further optimization, provided no significant improvement over the no-skill baseline. In contrast, skills optimized using Claude Fable 5.1 increased mean held-out task success across models from 54% without skills to 93% and the mean skill loading rate from 45% with unoptimized skills to 85%. Optimization improved performance across all seven models and both providers without increasing the mean cost per agent run. Outcomes depended strongly on the optimization model, with skills optimized using GPT-6 Astra achieving mean held-out task success of only 62% and a mean skill loading rate of 56%. These findings establish acumen as a framework for generating, empirically validating, and distributing package-specific agent skills that improve agent reliability when using specialized scientific software.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
