# CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14996v1
- Published: 2026-12-09
- Updated: 2026-12-09
- Authors: Yucan Guo, Saiping Guan, Miao Su, Long Bai, Zhongni Hou, Yufei Zhang, Xiaolong Jin, Jiafeng Guo, Xueqi Cheng
- Tags: agent, benchmark, context, retrieval
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.14996v1

## One-Sentence Summary
Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages.

进一步看，论文的核心做法或实验重点可以概括为：Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, retrieval
- 检索关键词命中：memory compression, working memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings. However, existing multi-turn GraphRAG methods face two limitations: evidence from earlier turns is often left implicit in the reasoning context, and graph retrieval adapts weakly to evolving evidence needs across turns. To address these limitations, we introduce CompassRAG, a multi-turn GraphRAG framework with dynamic evidence memory and retrieval. CompassRAG maintains a Dynamic Evidence Graph (DEG) that records answer-relevant facts as source-linked triples, providing an explicit and traceable working memory across turns. For retrieval, it constructs a query-aware relation graph over the corpus, conditioning edge weights on the current query and leveraging the DEG to guide subsequent evidence acquisition. Experiments on three multi-hop question answering benchmarks demonstrate that CompassRAG consistently outperforms existing baselines. Further analysis shows that dynamic evidence memory compresses retrieval history without compromising reasoning, while dynamic retrieval improves evidence acquisition.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
