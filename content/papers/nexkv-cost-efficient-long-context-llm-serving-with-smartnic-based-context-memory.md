# NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33383v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Benjamin Reidys, Shaobo Li, Yirui Eric Zhou, Jian Huang
- Tags: context, retrieval
- Categories: cs.OS, cs.AI
- URL: http://arxiv.org/abs/2612.33383v1

## One-Sentence Summary
As the large language model (LLM) inference has been increasing its context window to improve the service quality, it causes context memory explosion.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：As the large language model (LLM) inference has been increasing its context window to improve the service quality, it causes context memory explosion.

进一步看，论文的核心做法或实验重点可以概括为：To overcome this challenge, the industry recently proposed a context memory storage architecture upon SmartNIC-managed JBOF (S-JBOF), which expands the memory of compute nodes with scalable remote storage via...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, retrieval
- 检索关键词命中：context memory
- 来源分类信息：cs.OS, cs.AI

## Abstract Snapshot
As the large language model (LLM) inference has been increasing its context window to improve the service quality, it causes context memory explosion. To overcome this challenge, the industry recently proposed a context memory storage architecture upon SmartNIC-managed JBOF (S-JBOF), which expands the memory of compute nodes with scalable remote storage via networking technologies like RDMA. However, managing the context of LLM inference across the tiered memory/storage stack (i.e., GPU memory, CPU memory, and JBOF) is not easy, it requires scalable context management and fast token retrieval. In this paper, we develop NexKV, an end-to-end context memory storage system based on the SmartNIC-managed JBOF architecture. NexKV utilizes SmartNIC to manage context segments on the flash array in JBOF. To best utilize the precious hardware resources on SmartNIC, NexKV proposes a new indexing scheme that combines a radix tree with hash tables, which can achieve both fast lookup and space efficiency. To overcome the network bandwidth bottleneck between the compute node and JBOF, NexKV develops a bandwidth-aware selective retrieval mechanism. It uses embedded CPU cores on SmartNIC to identify the most relevant tokens in the remote storage for an inference request, which enables fast token retrieval with minimal impact on the output quality. We implement NexKV on a BlueField-2 SmartNIC with an associated JBOF setting. Our experiments on H100 GPU servers show that NexKV achieves up to 6.6$\times$ improvement in time-to-first-token (TTFT) over full-context retrieval with negligible impact on the output quality.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
