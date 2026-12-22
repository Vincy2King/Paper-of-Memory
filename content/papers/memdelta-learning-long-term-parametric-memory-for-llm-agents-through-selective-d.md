# MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.32931v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Chenxu Zhang, Weihan Peng, Pingwei Sun, Jianchao Tan, Han Luo, Xincheng Wei, Jiaxin Guo, Yiyan Peng, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- Tags: agent, benchmark, long-term, retrieval
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.32931v1

## One-Sentence Summary
Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge.

进一步看，论文的核心做法或实验重点可以概括为：Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term, retrieval
- 检索关键词命中：long-term memory, memory benchmark, memory benchmarks, memory compression
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge. Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval. Yet coordinate-wise recurrent updates couple retention with overwriting, so new or noisy sessions interfere with competing preferences. We introduce MemDelta, a recurrent parametric memory framework built on selective delta-rule consolidation that decouples what to revise from how strongly to write. At each session, MemDelta first applies non-expansive projection subtraction along learned directions while leaving orthogonal memory intact. It then merges refined session content into a candidate state and scales each slot update through a decoupled selective write gate. Evaluations across four long-term memory benchmarks and three backbones confirm consistent gains in a fixed 352 KiB state: with Qwen3-8B on PERMA, PersonaMem-v2, and PrefEval, MemDelta reaches 70.63% macro accuracy, exceeding the strongest parametric and textual baselines by 6.24 and 18.34 pp. Equal-parameter ablations and interference analyses confirm directional subtraction as the primary driver while gating boosts shift robustness, writing 4.5 times faster than text summaries while reusing a fixed 36 MiB adapter across queries.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
