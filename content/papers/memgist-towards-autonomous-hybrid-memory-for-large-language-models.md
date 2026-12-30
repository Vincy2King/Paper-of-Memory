# MemGist: Towards Autonomous Hybrid Memory for Large Language Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.45943v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin, Siqi Wu, Yang Zhang, Fuli Feng, Xiangnan He
- Tags: agent, benchmark, compression, context, long-term
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.45943v1

## One-Sentence Summary
The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, compression, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms.

进一步看，论文的核心做法或实验重点可以概括为：Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, compression, context, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to retain, when to recall latent memories, and when to retrieve verbatim details, enabling adaptive memory management across diverse scenarios. Through three stages of supervised fine-tuning, MemGist progressively learns to encode and utilize latent memories, autonomously manage memory storage and recall, and retrieve verbatim details when needed. We then employ reinforcement learning to further explore and refine memory management strategies. Across diverse benchmarks, MemGist outperforms other native memory architectures. With a 128K-token history, MemGist achieves a $3.66\times$ decoding speedup over the full KV cache baseline. Further analysis also shows that MemGist exhibits strong contextualized recall capabilities. These results demonstrate the effectiveness and efficiency of MemGist in long-term memory tasks.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
