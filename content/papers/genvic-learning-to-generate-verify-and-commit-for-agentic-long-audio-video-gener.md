# GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.01798v2
- Published: 2026-12-01
- Updated: 2026-12-02
- Authors: Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.01798v2

## One-Sentence Summary
Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips.

进一步看，论文的核心做法或实验重点可以概括为：Each realized shot may introduce identity, action, dialogue, or audio errors that enter persistent memory and propagate to subsequent shots.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips. Each realized shot may introduce identity, action, dialogue, or audio errors that enter persistent memory and propagate to subsequent shots. Existing agentic systems provide planning, retrieval, and refinement operations, but their post-generation reactions and memory updates are typically controlled by fixed pipelines or test-time search rather than learned from requirement-level feedback. We introduce GenViC, an agentic framework that learns a Director for a Generate-Verify-Commit (GVC) decision process above a frozen memory-text-to-audio-video (MT2AV) generator. The Adaptive GVC Director Policy maps the evolving multimodal state and verification evidence to executable actions for memory selection, prompt rewriting, generation, acceptance, repair, and commitment. The State-Aware AV Verification and Memory Consolidation evaluates each candidate against visual, action, and audio requirements and admits only accepted, quality-screened results to trusted memory. The Restorable-Prefix Group Policy Optimization restores verified story prefixes and compares same-prefix current-shot trajectories using multi-dimensional rewards, avoiding expensive replay from the beginning of each story. The Director is first initialized through supervised fine-tuning on human tool-use demonstrations and is subsequently optimized with group relative policy optimization (GRPO). Across the compared methods, GenViC achieves the best overall performance, with particularly strong gains in requirement-level visual and action compliance. Human evaluation also assigns GenViC the highest multi-method preference. Demonstrations with Seedance 2.0 further suggest that the GVC decision interface can be paired with a different audio-video generator.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
