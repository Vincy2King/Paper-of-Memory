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

- Total tracked papers: **1935**
- Last generated: **2026-12-20**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1765**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-17 | arXiv | [WeLA: Everything as Evidence for Local Personal Agents](content/papers/wela-everything-as-evidence-for-local-personal-agents.md) | agent, context, long-term |
| 2026-12-17 | arXiv | [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](content/papers/swiftwam-rolling-multi-horizon-latent-world-action-models-from-scratch-for-real-.md) | agent |
| 2026-12-17 | arXiv | [Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations](content/papers/retrieval-augmented-memory-is-not-enough-the-monotonic-retrieval-paradox-in-long.md) | benchmark, context, conversation |
| 2026-12-17 | arXiv | [Quantifying Modality Contribution in Continuous User Memory](content/papers/quantifying-modality-contribution-in-continuous-user-memory.md) | agent, retrieval |
| 2026-12-17 | arXiv | [Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](content/papers/project-alicization-technical-report-building-alice-a-modular-full-duplex-ai-com.md) | agent, long-term |
| 2026-12-17 | arXiv | [Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](content/papers/omni-psybench-benchmarking-counseling-competence-of-text-and-speech-language-mod.md) | benchmark |
| 2026-12-17 | arXiv | [MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](content/papers/memdirector-instance-conditioned-policy-routing-for-adaptive-long-term-memory-ma.md) | agent, context, long-term |
| 2026-12-17 | arXiv | [Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](content/papers/losing-track-of-sources-measuring-and-preventing-revocation-errors-in-agent-memo.md) | agent, retrieval |
| 2026-12-17 | arXiv | [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](content/papers/how-hybrid-language-models-use-attention-and-recurrent-state-for-in-context-memo.md) | context, retrieval |
| 2026-12-17 | arXiv | [GCFSim: Learning Goal-Conditioned Functional Similarity for Mobile GUI Navigation](content/papers/gcfsim-learning-goal-conditioned-functional-similarity-for-mobile-gui-navigation.md) | agent, retrieval |
| 2026-12-17 | arXiv | [FaithKV: Diagnosing and Mitigating Faithfulness Collapse in Heterogeneous KV-Cache Collaboration](content/papers/faithkv-diagnosing-and-mitigating-faithfulness-collapse-in-heterogeneous-kv-cach.md) | benchmark, long-term, retrieval |
| 2026-12-16 | arXiv | [acumen: optimizing package-specific agentic skills](content/papers/acumen-optimizing-package-specific-agentic-skills.md) | agent, long-term |
| 2026-12-16 | arXiv | [WorkMem: Evolving Workspace Memory for Long-Horizon Agents](content/papers/workmem-evolving-workspace-memory-for-long-horizon-agents.md) | agent, benchmark, context |
| 2026-12-16 | arXiv | [The Duty to Remember Memory: the DORY Unified SKOS Thesaurus of Memory Definitions](content/papers/the-duty-to-remember-memory-the-dory-unified-skos-thesaurus-of-memory-definition.md) | agent |
| 2026-12-16 | arXiv | [My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory](content/papers/my-mom-is-not-your-mom-measuring-false-merges-of-context-dependent-reference-in-.md) | agent, benchmark, context |
| 2026-12-16 | arXiv | [LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation](content/papers/lifearcbench-benchmarking-personal-agents-on-long-horizon-everyday-life-delegati.md) | agent, benchmark, context |
| 2026-12-16 | arXiv | [Dual-Stream Agentic Memory Construction and Evaluation for Long-Term Persona-Driven Conversational Systems](content/papers/dual-stream-agentic-memory-construction-and-evaluation-for-long-term-persona-dri.md) | agent, compression, context |
| 2026-12-16 | arXiv | [A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems](content/papers/a-deconfounded-memory-mechanism-for-machine-learning-engineer-agent-systems.md) | agent, retrieval |
| 2026-12-15 | arXiv | [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](content/papers/windsage-an-agentic-sequential-expert-fusion-framework-for-wind-power-forecastin.md) | agent, context, retrieval |
| 2026-12-15 | arXiv | [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](content/papers/memforage-learning-to-forage-in-structured-memory-via-reinforcement-learning.md) | agent, benchmark, compression |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
