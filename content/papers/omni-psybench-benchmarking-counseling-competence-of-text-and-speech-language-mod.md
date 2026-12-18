# Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28948v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Shihao Xu, Mingcong Zuo, Xinying Zhang, Zhenlin Zhang, Jiani Cheng, Wenbo Wang, Weiling Chen, Yuqi Zhang, Yuting Yan, Jingwen Jin, Haiyang Geng, Dongjie Tao, Minghao Wang
- Tags: benchmark
- Categories: cs.AI, cs.HC
- URL: http://arxiv.org/abs/2612.28948v1

## One-Sentence Summary
Large language models (LLMs) are increasingly deployed for mental-health support.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Large language models (LLMs) are increasingly deployed for mental-health support.

进一步看，论文的核心做法或实验重点可以概括为：Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI, cs.HC

## Abstract Snapshot
Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care. We introduce Omni-PsyBench, a Chinese-language benchmark for evaluating both text and speech language models in simulated multi-session cognitive behavioral therapy (CBT). We simulated a client grounded in diverse profiles that maintains persistent memory and evolving affective and cognitive states across sessions. To assess longitudinal competence, we built a multidimensional evaluation framework integrating clinical instruments with goal-oriented, client-state, and safety measures, refined via expert calibration and examined across multiple automated judges. We evaluated 22 text models and 11 speech systems, and we found frontier models were rated highly on empathy, yet rated relatively low among the CBT skills. We also observed that native interactive speech systems still trail cascaded text-to-speech pipelines, underscoring substantial room for improvement in end-to-end spoken counseling. By unifying stateful multi-session simulation, stage-aware clinical evaluation, and text-and-speech benchmarking, Omni-PsyBench provides a principled testbed for longitudinal, multimodal AI counseling systems. We release our evaluation code at https://github.com/Lingxi-mental-health/Omni-PsyBench

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
