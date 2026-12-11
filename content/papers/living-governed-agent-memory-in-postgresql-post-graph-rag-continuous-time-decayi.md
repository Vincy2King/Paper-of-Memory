# Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.14093v1
- Published: 2026-12-08
- Updated: 2026-12-08
- Authors: Chandan Rajah
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.14093v1

## One-Sentence Summary
Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose thematic structure, and schemas drift...

进一步看，论文的核心做法或实验重点可以概括为：Destructive overwrites erase historical recall, while SQL DELETE breaks least-privilege audit databases. post-graph-rag (v1.23-v1.27) adds three strictly additive lifecycle layers inside one PostgreSQL database.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose thematic structure, and schemas drift unchecked. Destructive overwrites erase historical recall, while SQL DELETE breaks least-privilege audit databases. post-graph-rag (v1.23-v1.27) adds three strictly additive lifecycle layers inside one PostgreSQL database. Continuous-time Signals store unbounded latent direct and propagated accumulators with exact half-life decay, bounded tanh readout, bi-temporal and hub-safe ripples, and zero-residual retraction. A three-layer Concept overlay builds acyclic taxonomic DAGs and risk-tiered self-auditing ontologies. UPDATE-only tombstoning and batched provenance enforce least-privilege governance. Across seven paired PostgreSQL 18 suites (frontier gemini-3.6-flash with an independent three-judge panel plus local models), we isolate each mechanism on fixed graphs. On all 78 LongMemEval knowledge-update instances, relation signals reach 97.44 percent accuracy with 100 percent rank neutrality, while hard chunk filtering reveals a destructive-overwrite cliff on historical/comparative queries (100.0 percent to 28.6 percent, McNemar p = 0.0020). Across five Boeing 10-K filings, naive retraction poisons 63.9 percent of shared hubs and cuts relations by 91.0 percent; hub-safe protection spares 36/36 hubs, and pre-top-k UPDATE-only tombstoning reaches 100.0 percent unanimous accuracy with 1.0000 provenance accuracy and zero deletes. Concept overlays add +12.5 points on thematic synthesis (64.9 percent blind pairwise win rate) with 100 percent dossier suppression, safe-tier ontology promotion flags 12 signature violations, and six-partition retrieval sustains 14.62 QPS with 0.0 percent leakage. Code: https://github.com/crajah/post-graph-rag, https://github.com/crajah/post-graph

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
