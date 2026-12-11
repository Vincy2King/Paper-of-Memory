# 4DMemory: Benchmarking Long-Horizon Spatiotemporal Memory with Harness-Augmented Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2610.32332v2
- Published: 2026-10-23
- Updated: 2026-12-08
- Authors: Yanhao Jia, Yi Zhu, Yiran Zhong, Weigao Sun, Feida Zhu, Pengkun Jiao, Sihan Yang, Ming Ma, Steven Hoi, Erik Cambria
- Tags: agent, benchmark, retrieval
- Categories: cs.CV, cs.AI, cs.CL, cs.MM
- URL: http://arxiv.org/abs/2610.32332v2

## One-Sentence Summary
Humans process multimodal streams spanning hours to years by building persistent, fine-grained spatiotemporal memories for long-horizon reasoning.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Humans process multimodal streams spanning hours to years by building persistent, fine-grained spatiotemporal memories for long-horizon reasoning.

进一步看，论文的核心做法或实验重点可以概括为：However, existing video benchmarks bind each question to a few hours of video, while foundation models struggle to preserve fine-grained evidence over long horizons.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：memory reasoning
- 来源分类信息：cs.CV, cs.AI, cs.CL, cs.MM

## Abstract Snapshot
Humans process multimodal streams spanning hours to years by building persistent, fine-grained spatiotemporal memories for long-horizon reasoning. However, existing video benchmarks bind each question to a few hours of video, while foundation models struggle to preserve fine-grained evidence over long horizons. We introduce \textbf{4DMemoryBench} with two complementary tracks: standalone-video memory reasoning and multi-season television tool-grounded aggregation. We also develop \textbf{4DMemory Harness}, a model-agnostic protocol and reference framework decoupling question-independent memory construction from bounded retrieval and specialized tools. Evaluations across 13 frontier models and controlled ablations expose distinct bottlenecks: direct viewing loses target evidence under extended distractor history while memory retrieval stays stable, whereas multi-season television tasks primarily require programmatic aggregation over structured records. Fine-tuning Qwen3.8-27B inside the harness yields 4DMemory Agent, lifting accuracy from 33.4\% to 62.6\% (33.7\% to 63.0\% on strictly unseen videos). All QA pairs, results, and checkpoints will be released.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
