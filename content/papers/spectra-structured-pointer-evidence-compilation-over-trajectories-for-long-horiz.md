# SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44151v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Zhengjun Huang, Zhoujin Tian, Junle Chen, Yongqi Li, Yao Tian, Hao Zhang, Yue Pang, Qintian Guo, Zhaoquan Gu, Xiaofang Zhou
- Tags: agent, benchmark, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.44151v1

## One-Sentence Summary
Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency.

进一步看，论文的核心做法或实验重点可以概括为：Meanwhile, rewriting logs into prose via a compact controller introduces structural omission and false premise refutation.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, retrieval
- 检索关键词命中：agent memory, memory benchmark, memory benchmarks, memory retrieval
- 来源分类信息：cs.CL

## Abstract Snapshot
Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency. Meanwhile, rewriting logs into prose via a compact controller introduces structural omission and false premise refutation. We therefore propose SPECTRA, a long-horizon agentic memory framework that reformulates memory retrieval from lossy prose summarization into structured pointer evidence compilation. SPECTRA pairs an offline three-layer structural and state-diff store with a budget-conditioned navigator aligned via leakage-free multi-teacher consensus and prefix-aligned step preference optimization, compiling verbatim trajectory spans online under a completeness-constrained premise gate. Experiments across three long-horizon agentic memory benchmarks demonstrate that SPECTRA consistently surpasses retrieval, abstractive, graph, and summary-controller memories while cutting matched-stack query latency by over 5 times.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
