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

- Total tracked papers: **1971**
- Last generated: **2026-12-23**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1801**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-22 | arXiv | [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](content/papers/taggraph-v2-hierarchical-5w-filtering-for-auditable-agent-memory-retrieval.md) | agent, context, retrieval |
| 2026-12-22 | arXiv | [Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers](content/papers/long-term-memory-as-a-database-workload-foundations-systems-and-research-frontie.md) | agent, compression, long-term |
| 2026-12-22 | arXiv | [ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation](content/papers/execdroid-a-state-aware-compilation-and-execution-framework-for-efficient-mobile.md) | agent, retrieval |
| 2026-12-22 | arXiv | [BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](content/papers/beliefgraph-query-independent-conflict-detection-and-resolution-for-long-term-ag.md) | agent, benchmark, conversation |
| 2026-12-22 | arXiv | [Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos](content/papers/ask-once-answer-many-rethinking-shared-memory-for-multi-user-agents-across-organ.md) | agent |
| 2026-12-21 | arXiv | [Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents](content/papers/which-memories-are-worth-consolidating-selective-memory-consolidation-for-langua.md) | agent, retrieval |
| 2026-12-21 | arXiv | [Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](content/papers/where-thought-meets-the-world-anatomy-of-embodied-agent-harnesses.md) | agent, benchmark, episodic |
| 2026-12-21 | arXiv | [T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](content/papers/t-mem-version-aware-evidence-retrieval-for-long-term-llm-agent-memory.md) | agent, context, long-term |
| 2026-12-21 | arXiv | [Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents](content/papers/super-mem-a-structure-preserving-agent-memory-framework-for-long-term-large-lang.md) | agent, compression, context |
| 2026-12-21 | arXiv | [SOLM: Self-Organizing Lattice Memory for LLM Agents](content/papers/solm-self-organizing-lattice-memory-for-llm-agents.md) | agent, context, long-term |
| 2026-12-21 | arXiv | [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](content/papers/repeatmem-scope-aware-retrieval-for-scope-complete-queries-in-long-horizon-agent.md) | agent, benchmark, context |
| 2026-12-21 | arXiv | [Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?](content/papers/rashomon-recall-what-makes-a-memory-system-win-architecture-or-benchmark.md) | benchmark, conversation |
| 2026-12-21 | arXiv | [KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses](content/papers/kirolean-lean-checked-contracts-for-context-memory-and-tool-use-in-agent-harness.md) | agent, context |
| 2026-12-21 | arXiv | [BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases](content/papers/branchmem-a-shared-page-pool-for-efficient-reads-in-branching-databases.md) | agent |
| 2026-12-21 | arXiv | [Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration](content/papers/autonomous-agentic-learning-of-manipulation-skills-from-a-single-teleoperation-d.md) | agent |
| 2026-12-20 | arXiv | [ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels](content/papers/zipsradamw-masterless-4-bit-adamw-via-emb32-ln32-protection-zero-division-precon.md) | persistent memory |
| 2026-12-20 | arXiv | [Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs](content/papers/recall-is-not-enough-two-small-scale-diagnostics-of-unprompted-personal-memory-u.md) | context, long-term |
| 2026-12-20 | arXiv | [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](content/papers/qmembench-benchmarking-query-conditioned-agent-memory-for-personalized-e-commerc.md) | agent, benchmark |
| 2026-12-20 | arXiv | [NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage](content/papers/nexkv-cost-efficient-long-context-llm-serving-with-smartnic-based-context-memory.md) | context, retrieval |
| 2026-12-20 | arXiv | [MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates](content/papers/memdelta-learning-long-term-parametric-memory-for-llm-agents-through-selective-d.md) | agent, benchmark, long-term |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
