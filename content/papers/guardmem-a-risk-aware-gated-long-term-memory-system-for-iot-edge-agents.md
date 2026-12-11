# GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.12439v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Pengfeng Song, Yanan Gao
- Tags: agent, long-term
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.12439v1

## One-Sentence Summary
Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance.

进一步看，论文的核心做法或实验重点可以概括为：This setting faces three bottlenecks: compact models drop details and conflate permanent rules with temporary exceptions during free-form rewriting; cold utterances waste scarce idle compute while unguarded...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance. This setting faces three bottlenecks: compact models drop details and conflate permanent rules with temporary exceptions during free-form rewriting; cold utterances waste scarce idle compute while unguarded misclassifications corrupt downstream answers; and lightweight inference engines cannot be interrupted mid-prefill, causing background tasks to block bursty foreground queries. We present GuardMem, a risk-aware gated long-term memory system for IoT edge agents. Online writes append immutable raw logs and a hot buffer without model calls, while a bi-temporal state table tracks permanent replacement, temporary exceptions, coexisting facts, and tentative plans via raw-log pointers and merges scoped snapshots at read time. During idle cycles, GuardMem filters cold streams using causal mention frequency and write-time conflict priors, and gates state commits via per-model calibrated first-token log-probability margins. At the execution layer, dual-slot isolation and exact integer-token chunked prefill enable kernel-free foreground yielding with zero recomputation. Across 1.5B-3.8B quantized backbones, GuardMem outperforms lossy baselines on LongMemEval-S, improves semantic conflict accuracy by 20.7-27.6 percentage points over deterministic replacement, recalls 73.8% of active conflicts at 25% budget with 4.3% cold pass-through, and reduces Jetson AGX Orin 30W foreground TTFT P95 to 637.1 ms (54.5%-82.7% lower than blocking baselines) within 1.33 GiB peak memory.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
