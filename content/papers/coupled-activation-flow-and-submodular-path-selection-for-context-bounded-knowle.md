# Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.03321v1
- Published: 2026-12-02
- Updated: 2026-12-02
- Authors: Yang Gao, Zuoxu Zhao, Jianshu Zhang, Xing Wang, Lin Meng
- Tags: agent, context, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.03321v1

## One-Sentence Summary
Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge graphs (KGs) to external cloud services;...

进一步看，论文的核心做法或实验重点可以概括为：However, existing KG retrieval methods suffer from slow traversal speed, complex fine-tuning or multi-agent deployment, and heavy prompt token consumption that inflates inference latency, raising a central hypothesis:...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：context memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge graphs (KGs) to external cloud services; under practical hardware and serving-cost constraints, locally deployed 8B-27B small-to-medium language models (SLMs) offer economical choices yet operate under tight context-memory limits. However, existing KG retrieval methods suffer from slow traversal speed, complex fine-tuning or multi-agent deployment, and heavy prompt token consumption that inflates inference latency, raising a central hypothesis: can accurate multi-hop KG retrieval be achieved with fewer tokens, faster speed, and simpler training-free deployment? To test this hypothesis, we propose Coupled Activation-Flow Gated Memory Knowledge Retrieval (CAF-GMKR), a single-step, training-free framework that couples unique-predicate hybrid priors and one-hop compound value type (CVT) sibling lookahead with a forgetting-contracted graph memory, multi-parent atomic path blocks, and twin-greedy submodular knapsack selection under exact byte-pair encoding (BPE) ceilings. Across locked evaluations on WebQSP (N=1,639) and zero-shot MetaQA (N=3,000) spanning three local 5-bit SLMs (Qwen3-27B, Qwen3-8B, and Llama-3.1-8B-Instruct) and five BPE ceilings (1k-12k), CAF-GMKR attains 0.6817-0.7458 Set F1 on 27B (0.8063-0.8093 on two-hop CVTs at 8k-12k), outperforming nine single-step baselines (p <= 0.0002) and iterative Think-on-Graph agents (+23.5-31.3 points at 1k). Notably, 27B CAF-GMKR at 2,048 tokens (0.7158 F1) surpasses 8,000-token baselines, 8B backbones peak at 2k-4k (0.7022 and 0.6821 F1, exceeding 8k), and 12k retrieval accelerates by 26.7x (357.5 ms), validating token-frugal, cross-family KG retrieval for private on-premise SLMs.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
