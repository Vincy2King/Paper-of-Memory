# FlashMEM: Bridging Agent Memory and Efficient LLM Inference

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.11982v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Huanming Shen, Mengyao Xu, Jiahao Wang, Yifan Zhang, Hongtao Chen, Chen Lin, Peilin LI, Ziwei Yuan, Yongwei Wu, Mingxing Zhang
- Tags: agent, context
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.11982v1

## One-Sentence Summary
LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories.

进一步看，论文的核心做法或实验重点可以概括为：What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL

## Abstract Snapshot
LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing systems tend to preserve increasingly rich memories, driving up both construction and inference costs. However, preserving access to historical information does not require retaining all of it in constructed memory. Building on this insight, we introduce FlashMem, a framework that co-designs agent memory and LLM serving. Its memory organization provides readily usable context while guiding on-demand access to original evidence. At the serving level, we observe that memory workloads repeatedly process the same text segments under varying prompt compositions, exposing substantial opportunities for computation reuse beyond shared prefixes. The serving engine exploits this property through efficient KV reuse, accelerating both the proposed and existing memory pipelines. Across LoCoMo, LME-S, and HaluMem, FlashMem achieves performance improvements of 10.9%, 33.1%, and 62.3%, respectively, while reducing inference costs by 93.4%, 91.1%, and 83.2%. Compared with state-of-the-art PIC methods, FlashMem reduces time to first token (TTFT) by 30.2%, while requiring 84.6% less persistent KV storage than RAG with PIC. Our full code and results will be released at https://github.com/kvcache-ai/FlashMEM.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
