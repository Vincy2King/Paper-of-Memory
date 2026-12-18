# FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28330v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Ziming Dai
- Tags: benchmark, long-term, retrieval
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.28330v1

## One-Sentence Summary
Device-edge collaborative LLM inference under KV-only interfaces, where an on-device small language model shares precomputed key-value caches from long, noisy private histories...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Device-edge collaborative LLM inference under KV-only interfaces, where an on-device small language model shares precomputed key-value caches from long, noisy private histories with a stronger edge LLM while raw text...

进一步看，论文的核心做法或实验重点可以概括为：Within this collaboration, directly transferring precomputed caches avoids redundant edge prefilling while keeping raw histories on-device.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.LG

## Abstract Snapshot
Device-edge collaborative LLM inference under KV-only interfaces, where an on-device small language model shares precomputed key-value caches from long, noisy private histories with a stronger edge LLM while raw text remains local, has become an important paradigm for personalized assistants. Within this collaboration, directly transferring precomputed caches avoids redundant edge prefilling while keeping raw histories on-device. However, through disjoint-donor counterfactual tests and device-unique subset stratification, we reveal that existing cross-model KV baselines readily degenerate into content-insensitive soft prompts on noisy histories, a phenomenon we term faithfulness collapse, while device-edge KV collaboration also faces cross-hop retrieval blind spots and constrained wireless bandwidth. We propose FaithKV, a framework for frozen heterogeneous LLMs centered on restoring faithful, content-dependent KV collaboration. Asymmetric dual-view handshaking and bandwidth-adaptive sparse low-bit uploading deliver relevant cross-hop evidence within wireless budgets, while a manifold-locked anti-shortcut edge translator combining ridge warm-start, native-projection subspace locking, and donor-contrastive training promotes content-dependent reading of transferred states. Across two model families, three heterogeneous model pairs, and five benchmarks, FaithKV uses tens to a few hundred KiB of traffic to deliver the strongest counterfactual faithfulness $Δ_d$ across all open-ended and multiple-choice benchmarks and substantial accuracy gains on multi-hop QA and long-term memory, while clarifying binary-prior and cross-family boundaries.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
