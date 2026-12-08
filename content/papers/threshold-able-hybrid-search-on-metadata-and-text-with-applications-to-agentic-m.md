# Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.08363v1
- Published: 2026-12-04
- Updated: 2026-12-04
- Authors: Anna Bertiger, Beth Bell, Bobby Filar
- Tags: agent, retrieval
- Categories: cs.AI, cs.CR
- URL: http://arxiv.org/abs/2612.08363v1

## One-Sentence Summary
Agentic memory has become a useful tool in many agentic applications.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Agentic memory has become a useful tool in many agentic applications.

进一步看，论文的核心做法或实验重点可以概括为：We argue for the particular importance of agentic memory where not recalling a memory if there is no relevant memory available, especially in the cyber security setting.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI, cs.CR

## Abstract Snapshot
Agentic memory has become a useful tool in many agentic applications. We argue for the particular importance of agentic memory where not recalling a memory if there is no relevant memory available, especially in the cyber security setting. We propose such a system designed with defensive cyber applications in mind, that explicitly allows a combination of structured and unstructured data. In particular, we propose a notion of similarity that causes items that share rare structured data and those that share similar text to be more similar. These similarities can be compared against a chosen threshold, which determines whether the system retrieves the most similar available item or abstains from retrieval, which avoids passing insufficiently relevant information to the agent. We compare this to a baseline of an embedding of the structured data concatenated with an embedding of unstructured data, and show the usefulness of our system on labeled email campaign data and on a live agentic security system designed to analyze potentially malicious email.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
