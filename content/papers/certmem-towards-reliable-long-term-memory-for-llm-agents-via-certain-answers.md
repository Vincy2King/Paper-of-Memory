# CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.24625v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni, Zhan Qin, Kui Ren
- Tags: agent, benchmark, context, long-term
- Categories: cs.AI, cs.DB
- URL: http://arxiv.org/abs/2612.24625v1

## One-Sentence Summary
Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction.

进一步看，论文的核心做法或实验重点可以概括为：However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, long-term
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.AI, cs.DB

## Abstract Snapshot
Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption breaks whenever the evidence only partially orders the versions (a fact recorded late, an unverified report, an undated statement) or when a fact depends on another that has since changed; the memory then returns a confident but unsupported answer. To address this issue, we propose CertMem, a memory that answers with certain answers, a notion from the theory of inconsistent databases. Specifically, CertMem stores what an LLM extracts from each session as versions under key constraints, dependency rules and deletions, orders them by a partial priority derived from source and valid time, and returns a value only if it holds in every preferred repair of the memory; otherwise it reports that the answer is not determined and why. Certain answers over this memory are sound, independent of the order in which facts are written, and computable in polynomial time for rooted path queries. Extensive experiments on three benchmarks, two agent harnesses and three LLM backbones show that CertMem cuts wrong answers by a wide margin under dependency changes, deletions and partially ordered evidence, matches the strongest baselines on standard conflicts, and reads several times fewer tokens per question than full-context reading. Code and data are available at https://github.com/EonHao/CertMem.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
