# Memory Papers Tracker

A GitHub-friendly tracker for memory-related papers with one page of introduction per paper.

This repository is designed for one very specific maintenance goal: keep tracking new memory-related papers and make sure **every tracked paper has its own introduction page**.

## What This Repo Gives You

- A scheduled GitHub Action that pulls new papers from arXiv, OpenReview, and ACL Anthology.
- One Markdown page per paper under `content/papers/`.
- A generated intro for every paper, so new entries are never empty.
- A manual notes block that is preserved across automatic updates.
- A simple JSON config that you can edit without changing the code.

## Source Strategy

- `arXiv`: keyword search over recent submissions in configurable categories.
- `OpenReview`: keyword search over public forum notes, optionally narrowed by venue groups.
- `ACL Anthology`: scan the official RSS paper feed and enrich matched papers with per-paper XML metadata.

## Local Usage

```bash
python3 scripts/update_papers.py
```

Only rebuild pages and the index:

```bash
python3 scripts/update_papers.py --build-only
```

## Manual Curation

- Add non-indexed papers to `data/manual_entries.json`.
- Add your reading notes inside the `Manual Notes` block of any paper page.
- Edit `config/topics.json` when you want to tighten or broaden the notion of "memory-related".
- If you want OpenReview to focus on specific venues, fill `sources.openreview.group_ids`.

## Repository Snapshot

- Total tracked papers: **2041**
- Last generated: **2027-01-01**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1871**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-30 | arXiv | [SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory](content/papers/sparsemem-llm-free-sparse-retrieval-for-long-term-conversational-agent-memory.md) | agent, context, conversation |
| 2026-12-30 | arXiv | [SoulStage: Interactive AI Companions in a Simulated Society](content/papers/soulstage-interactive-ai-companions-in-a-simulated-society.md) | agent, conversation |
| 2026-12-30 | arXiv | [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](content/papers/stem-active-abductive-reasoning-for-long-horizon-sparse-state-evolution-via-spat.md) | benchmark, episodic, retrieval |
| 2026-12-30 | arXiv | [Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems](content/papers/placement-not-variance-redefining-the-axis-of-security-for-multi-agent-ai-system.md) | agent |
| 2026-12-30 | arXiv | [NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?](content/papers/normgenesis-evo-does-multi-agent-social-simulation-teach-scope-sensitive-dialogu.md) | agent, episodic |
| 2026-12-30 | arXiv | [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](content/papers/memresidue-measuring-risk-propagation-in-evolving-agent-memory.md) | agent, retrieval |
| 2026-12-30 | arXiv | [MICAR-bench: Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark](content/papers/micar-bench-multi-scenario-intelligent-cockpit-agent-reasoning-benchmark.md) | agent, benchmark, long-term |
| 2026-12-30 | arXiv | [CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation](content/papers/cmr-content-anchored-selective-memory-retrieval-for-long-sequence-recommendation.md) | retrieval |
| 2026-12-29 | arXiv | [When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models](content/papers/when-the-gate-does-not-gate-bounded-memory-injection-with-normalized-direction-f.md) | memory-augmented |
| 2026-12-29 | arXiv | [The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems](content/papers/the-cost-of-incomplete-schemas-write-time-reconciliation-in-llm-agent-memory-sys.md) | agent |
| 2026-12-29 | arXiv | [TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations](content/papers/tandemmem-sparse-write-tandem-read-memory-for-multi-party-conversations.md) | context, conversation, long-term |
| 2026-12-29 | arXiv | [Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](content/papers/multi-hop-memory-propagation-attacks-in-multi-agent-systems.md) | agent |
| 2026-12-29 | arXiv | [MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](content/papers/mnembound-fragment-faithful-event-false-recall-in-multi-tenant-agent-memory.md) | agent, benchmark, context |
| 2026-12-29 | arXiv | [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](content/papers/memresidue-measuring-risk-propagation-in-evolving-agent-memory.md) | agent, retrieval |
| 2026-12-29 | arXiv | [MemGist: Towards Autonomous Hybrid Memory for Large Language Models](content/papers/memgist-towards-autonomous-hybrid-memory-for-large-language-models.md) | agent, benchmark, compression |
| 2026-12-28 | arXiv | [Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents](content/papers/zeta-one-log-many-consumers-a-database-family-built-for-ai-agents.md) | agent |
| 2026-12-28 | arXiv | [TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](content/papers/timingattack-repair-resilient-targeted-poisoning-of-dynamic-graph-based-agent-me.md) | agent |
| 2026-12-28 | arXiv | [The Company You Keep: Modeling Product Context for Search Advertising Image Generation](content/papers/the-company-you-keep-modeling-product-context-for-search-advertising-image-gener.md) | context |
| 2026-12-28 | arXiv | [SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory](content/papers/spectra-structured-pointer-evidence-compilation-over-trajectories-for-long-horiz.md) | agent, benchmark, retrieval |
| 2026-12-28 | arXiv | [QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](content/papers/qcover-coverage-guaranteed-query-synthesis-for-knowledge-self-improvement.md) | agent, benchmark, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
