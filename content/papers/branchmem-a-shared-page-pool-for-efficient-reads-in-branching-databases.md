# BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.35121v1
- Published: 2026-12-21
- Updated: 2026-12-21
- Authors: Arsalan Khan, Hamid Alian, Denghong Liao, Yifei Qi, Xi Chen
- Tags: agent
- Categories: cs.DB, cs.AI
- URL: http://arxiv.org/abs/2612.35121v1

## One-Sentence Summary
LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in storage.

进一步看，论文的核心做法或实验重点可以概括为：Reading a branch, however, remains expensive.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.DB, cs.AI

## Abstract Snapshot
LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in storage. Reading a branch, however, remains expensive. Each branch runs on its own compute node with a cold buffer pool, so the storage layer reconstructs every inherited page version separately for each branch that reads it, even when sibling branches read the same versions. We present UBPool, a shared page pool built on UnifiedBus (UB), Huawei's high-speed hardware interconnect that provides memory-semantic access to remote resources through load/store, asynchronous read/write, and atomic operations. The pool holds reconstructed page versions once and serves them to all compute nodes. The PageServer fills the pool, and compute nodes read from it directly over UB. UBPool identifies each page version by the write that created it rather than by the branch that requests it. Branches that inherit the same version therefore find the same entry without coordination, and only the first request pays for reconstruction. We implement UBPool in openGauss with a Neon-style disaggregated storage layer and evaluate it on BranchMem, a branching workload derived from agent-memory evolution. Without the pool, the PageServer reconstructs each page version 26 times on average across a 155-branch tree. UBPool removes 93.8% of PageServer fetches and reduces page transfer from 1.77GB to 112MB. It serves a hit in about 4$μ$s instead of about 237$μ$s for a fetch, and it shortens execution of the full tree by 24% with 20000 memories in the store.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
