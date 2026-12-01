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

- Total tracked papers: **1778**
- Last generated: **2026-12-01**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1608**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-11-27 | arXiv | [We Are What We Remember: Mental-State-Driven Memory for Long-Term Character Dialogue](content/papers/we-are-what-we-remember-mental-state-driven-memory-for-long-term-character-dialo.md) | agent, benchmark, context |
| 2026-11-27 | arXiv | [SPARE: State-Aware Recurrent Memory Compression for Efficient Hybrid Language Models](content/papers/spare-state-aware-recurrent-memory-compression-for-efficient-hybrid-language-mod.md) | compression, retrieval |
| 2026-11-27 | arXiv | [RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents](content/papers/regimecouncil-paired-evidence-routing-for-memory-conflict-governance-in-llm-agen.md) | agent, long-term |
| 2026-11-27 | arXiv | [Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments](content/papers/recall-or-recheck-evaluating-memory-augmented-agents-in-evolving-mobile-environm.md) | agent, benchmark, long-term |
| 2026-11-27 | arXiv | [MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization](content/papers/memtab-an-efficient-memory-chunking-and-indexing-method-based-on-position-space-.md) | agent, long-term, retrieval |
| 2026-11-27 | arXiv | [GROME: GROunding Factorized MEmory into Video World Models](content/papers/grome-grounding-factorized-memory-into-video-world-models.md) | context, retrieval |
| 2026-11-27 | arXiv | [Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics](content/papers/benchmarking-eeg-foundation-models-for-decoding-alzheimer-s-disease-relevant-neu.md) | benchmark |
| 2026-11-27 | arXiv | [A Proactive Longitudinal Clinical Agent for ICU Monitoring](content/papers/a-proactive-longitudinal-clinical-agent-for-icu-monitoring.md) | agent, context |
| 2026-11-26 | arXiv | [When Should a Wearable Camera Record? EEG-Guided Context Capture Driven by a Sustained Brain State](content/papers/when-should-a-wearable-camera-record-eeg-guided-context-capture-driven-by-a-sust.md) | context |
| 2026-11-26 | arXiv | [When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory](content/papers/when-does-a-memory-descendant-need-repair-structural-lineage-vs-stale-state-in-p.md) | agent |
| 2026-11-26 | arXiv | [TIMA: Test-Time Internalization for Agentic Memory](content/papers/tima-test-time-internalization-for-agentic-memory.md) | agent, benchmark, context |
| 2026-11-26 | arXiv | [ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts](content/papers/recon-toward-balanced-learning-under-inter-context-and-context-memory-conflicts.md) | benchmark, context, retrieval |
| 2026-11-26 | arXiv | [MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](content/papers/memrsi-learning-self-improving-memory-agents-via-recursive-policy-harness-evolut.md) | agent, benchmark, conversation |
| 2026-11-26 | arXiv | [LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control](content/papers/longbusbench-benchmarking-llm-agents-for-long-horizon-bus-control.md) | agent, benchmark, episodic |
| 2026-11-26 | arXiv | [Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds](content/papers/game408-deep-reasoning-from-clues-to-actions-in-long-horizon-narrative-game-worl.md) | agent |
| 2026-11-26 | arXiv | [EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory](content/papers/embodiedexploregym-completing-embodied-tasks-through-exploration-interaction-and.md) | agent, benchmark, long-term |
| 2026-11-26 | arXiv | [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](content/papers/ask-forget-repair-what-provenance-gated-agent-memory-costs-across-six-language-m.md) | agent, long-term |
| 2026-11-25 | arXiv | [Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants](content/papers/procedure-inference-as-memory-learning-recruiter-decision-procedures-from-okf-st.md) | context, conversation, episodic |
| 2026-11-25 | arXiv | [JOVE ICE: Intent Guided Cloud Edge Device Collaboration for AI Glasses](content/papers/jove-ice-intent-guided-cloud-edge-device-collaboration-for-ai-glasses.md) | agent, benchmark, retrieval |
| 2026-11-25 | arXiv | [HoMe: Toward Practical Harness Optimization of Memory Systems for AI Assistants](content/papers/home-toward-practical-harness-optimization-of-memory-systems-for-ai-assistants.md) | agent, benchmark, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
