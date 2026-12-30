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

- Total tracked papers: **2026**
- Last generated: **2026-12-30**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1856**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-29 | arXiv | [TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations](content/papers/tandemmem-sparse-write-tandem-read-memory-for-multi-party-conversations.md) | context, conversation, long-term |
| 2026-12-29 | arXiv | [MemGist: Towards Autonomous Hybrid Memory for Large Language Models](content/papers/memgist-towards-autonomous-hybrid-memory-for-large-language-models.md) | agent, benchmark, compression |
| 2026-12-28 | arXiv | [TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](content/papers/timingattack-repair-resilient-targeted-poisoning-of-dynamic-graph-based-agent-me.md) | agent |
| 2026-12-28 | arXiv | [The Company You Keep: Modeling Product Context for Search Advertising Image Generation](content/papers/the-company-you-keep-modeling-product-context-for-search-advertising-image-gener.md) | context |
| 2026-12-28 | arXiv | [SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory](content/papers/spectra-structured-pointer-evidence-compilation-over-trajectories-for-long-horiz.md) | agent, benchmark, retrieval |
| 2026-12-28 | arXiv | [QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](content/papers/qcover-coverage-guaranteed-query-synthesis-for-knowledge-self-improvement.md) | agent, benchmark, retrieval |
| 2026-12-28 | arXiv | [NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?](content/papers/normgenesis-evo-does-multi-agent-social-simulation-teach-scope-sensitive-dialogu.md) | agent, episodic |
| 2026-12-28 | arXiv | [Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](content/papers/memory-is-not-enough-multi-axis-utilization-of-long-term-memory-in-llms.md) | benchmark, context, conversation |
| 2026-12-28 | arXiv | [MemDist: Memory-Guided Self-Distillation for Recursive Agentic Post-Training](content/papers/memdist-memory-guided-self-distillation-for-recursive-agentic-post-training.md) | agent, benchmark |
| 2026-12-28 | arXiv | [InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory](content/papers/infinisense-delivering-the-visual-evidence-a-question-names-in-long-term-multimo.md) | agent, long-term, retrieval |
| 2026-12-28 | arXiv | [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](content/papers/how-hybrid-language-models-use-attention-and-recurrent-state-for-in-context-memo.md) | context, retrieval |
| 2026-12-28 | arXiv | [Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting](content/papers/can-personalized-agents-really-forget-a-multi-scenario-benchmark-for-selective-f.md) | agent, benchmark, context |
| 2026-12-28 | arXiv | [Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios](content/papers/auto-chroma-automating-the-design-of-test-time-time-series-model-portfolios.md) | agent |
| 2026-12-27 | arXiv | [ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels](content/papers/zipsradamw-masterless-4-bit-adamw-via-emb32-ln32-protection-zero-division-precon.md) | persistent memory |
| 2026-12-27 | arXiv | [Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory](content/papers/which-memories-should-a-dialogue-agent-use-utility-based-access-to-long-term-mem.md) | agent, long-term |
| 2026-12-27 | arXiv | [Auditing RAG and Agent-Memory Evaluations with Measured Error Rates](content/papers/auditing-rag-and-agent-memory-evaluations-with-measured-error-rates.md) | agent, retrieval |
| 2026-12-27 | arXiv | [A Landscape Theory of Association: Paths and Choices in Representation Space](content/papers/a-landscape-theory-of-association-paths-and-choices-in-representation-space.md) | benchmark, retrieval |
| 2026-12-26 | arXiv | [SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool Selection](content/papers/smartool-structured-memory-augmented-retrieval-for-realistic-multi-turn-tool-sel.md) | benchmark, context, retrieval |
| 2026-12-26 | arXiv | [Memory and Sample Complexity of Learning Parities and Boolean Polynomials](content/papers/memory-and-sample-complexity-of-learning-parities-and-boolean-polynomials.md) | working memory |
| 2026-12-26 | arXiv | [HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression](content/papers/hapc-history-aware-probe-correction-for-query-agnostic-kv-cache-compression.md) | benchmark, compression |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
