# Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.21492v1
- Published: 2026-12-14
- Updated: 2026-12-14
- Authors: Muhammad Salman Al Farisi, Tian Huat Tan
- Tags: agent, benchmark, long-term, retrieval
- Categories: cs.AI, cs.CL, cs.CR, cs.LG
- URL: http://arxiv.org/abs/2612.21492v1

## One-Sentence Summary
Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts.

进一步看，论文的核心做法或实验重点可以概括为：Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term, retrieval
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.AI, cs.CL, cs.CR, cs.LG

## Abstract Snapshot
Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a black-box forgetting framework that discovers hidden inference pathways without pre-defined dependency schemas: it masks memory subsets, uses an adversarial LLM to test fact recoverability, isolates minimal derivation routes, deletes the smallest set blocking all routes, and re-probes until the tested adversary can no longer recover the target, flagging the requests it cannot resolve. We build a benchmark labelling every fact with all its derivation routes and optimal deletion set, evaluate Uproot on a retrieval-faithful vector-store simulation, replicate it on a live agent archival server, and audit native deletion on two knowledge-graph backends. First, the tradeoff between deletion completeness and minimal collateral damage is an artefact of using retrieval relevance as a proxy for logical entailment: greedy deletion by retrieval rank achieves comparable erasure rates but destroys a protected record on nearly one request in four, while Uproot matches completeness and destroys only one protected record. Second, native deletion on the two graph backends we tested left the data in graph storage, so retrieval audits falsely report success while target facts remain accessible via raw database queries. We conclude that redundant inferential links, not retrieval limits, break standard memory deletion, and that erasure should be validated by reconstructability testing rather than retrieval audits.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
