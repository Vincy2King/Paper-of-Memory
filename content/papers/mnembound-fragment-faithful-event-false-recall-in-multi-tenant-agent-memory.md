# MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.46914v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Aditya Jain, Anmol Pandey, Liang Chen
- Tags: agent, benchmark, context, retrieval
- Categories: cs.CR, cs.AI
- URL: http://arxiv.org/abs/2612.46914v1

## One-Sentence Summary
Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real...

进一步看，论文的核心做法或实验重点可以概括为：We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does not correspond to any single event within one tenant boundary.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CR, cs.AI

## Abstract Snapshot
Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does not correspond to any single event within one tenant boundary. The problem is compositional: fragment-level authorization and provenance do not imply event-level correctness. We present MnemBound, a controlled boundary-integrity benchmark for multi-tenant agent memory. Across 14,400 responses from two open-weights instruction-tuned models, boundary-preserving retrieval produces 0 of 2,400 boundary-invalid recalls, while cross-boundary retrieval produces 2,378 of 2,400 boundary-invalid recalls (99.1%). This is a failure rate conditional on exposure: it measures what the agent does once evidence from several tenants reaches its context, not how often deployed systems put it there. Neither cautious prompting nor per-tenant block rendering materially reduces the failure. We further show that opaque fragment provenance is insufficient for post-hoc verification: reliable verification requires a trusted signal of whether the supplying fragments share a boundary, which a store can provide without revealing tenant identity.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
