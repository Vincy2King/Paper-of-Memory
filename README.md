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

- Total tracked papers: **1888**
- Last generated: **2026-12-11**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1718**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-10 | arXiv | [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](content/papers/windsage-an-agentic-sequential-expert-fusion-framework-for-wind-power-forecastin.md) | agent, context, retrieval |
| 2026-12-10 | arXiv | [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](content/papers/schema-mem-structured-and-evolving-memory-for-long-term-conversational-knowledge.md) | agent, conversation, long-term |
| 2026-12-10 | arXiv | [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](content/papers/romem-role-owned-memory-with-collaboration-traces-for-multi-agent-systems.md) | agent, retrieval |
| 2026-12-10 | arXiv | [MemCtrl: Do users have control over their agent's memory?](content/papers/memctrl-do-users-have-control-over-their-agent-s-memory.md) | agent, benchmark, conversation |
| 2026-12-10 | arXiv | [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](content/papers/adaptive-memory-augmented-large-multimodal-model-for-unified-video-segmentation-.md) | benchmark, retrieval |
| 2026-12-09 | arXiv | [Where does the rule live? Width allocation and trial stage shape the division of labor in recurrent networks for working memory](content/papers/where-does-the-rule-live-width-allocation-and-trial-stage-shape-the-division-of-.md) | context |
| 2026-12-09 | arXiv | [What Memory Do World Models Need?](content/papers/what-memory-do-world-models-need.md) | compression, context, long-term |
| 2026-12-09 | arXiv | [RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies](content/papers/robomemo-semantic-guided-online-memory-for-long-horizon-vision-language-action-p.md) | context |
| 2026-12-09 | arXiv | [OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision](content/papers/opsdm-on-policy-self-distillation-for-personalized-agent-memory-via-dual-perspec.md) | agent, benchmark, retrieval |
| 2026-12-09 | arXiv | [Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents](content/papers/multi-granular-tree-memory-preserving-temporal-locality-for-long-term-conversati.md) | agent, benchmark, context |
| 2026-12-09 | arXiv | [Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](content/papers/hybrid-episodic-recurrent-memory-augmented-vision-language-action-models-for-lon.md) | context, episodic, retrieval |
| 2026-12-09 | arXiv | [EvoHint: Evolving Agent Harnesses through a Learnable Hint Generator](content/papers/evohint-evolving-agent-harnesses-through-a-learnable-hint-generator.md) | agent, benchmark |
| 2026-12-09 | arXiv | [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](content/papers/compassrag-navigating-multi-turn-graphrag-with-dynamic-evidence-memory-and-retri.md) | agent, benchmark, context |
| 2026-12-08 | arXiv | [Recoverable Context Compression for Long-Horizon LLM Agents](content/papers/recoverable-context-compression-for-long-horizon-llm-agents.md) | agent, benchmark, compression |
| 2026-12-08 | arXiv | [RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation](content/papers/raem-retrieval-aware-episodic-memory-with-hindsight-credit-assignment-for-long-h.md) | benchmark, context, episodic |
| 2026-12-08 | arXiv | [MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization](content/papers/memtab-an-efficient-memory-chunking-and-indexing-method-based-on-position-space-.md) | agent, long-term, retrieval |
| 2026-12-08 | arXiv | [MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory](content/papers/made-pre-generation-auditing-of-directional-exposure-in-agent-memory.md) | agent, context, retrieval |
| 2026-12-08 | arXiv | [Locking and Unlocking Modules: Contextual Inference From Motor Learning for Adaptive Agents](content/papers/locking-and-unlocking-modules-contextual-inference-from-motor-learning-for-adapt.md) | agent, context |
| 2026-12-08 | arXiv | [Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies](content/papers/living-governed-agent-memory-in-postgresql-post-graph-rag-continuous-time-decayi.md) | agent, retrieval |
| 2026-12-08 | arXiv | [Learning to Act from Unified Visual Experience](content/papers/learning-to-act-from-unified-visual-experience.md) | benchmark, context, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
