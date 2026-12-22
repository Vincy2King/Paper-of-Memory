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

- Total tracked papers: **1948**
- Last generated: **2026-12-22**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1778**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-20 | arXiv | [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](content/papers/qmembench-benchmarking-query-conditioned-agent-memory-for-personalized-e-commerc.md) | agent, benchmark |
| 2026-12-20 | arXiv | [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](content/papers/agentforgetbench-a-benchmark-for-deletion-granularity-in-agent-memory.md) | agent, benchmark, retrieval |
| 2026-12-19 | arXiv | [Remember Me, But Not Like That: Exploring User Expectations of Agent Memory in Design Collaboration Across Sessions](content/papers/remember-me-but-not-like-that-exploring-user-expectations-of-agent-memory-in-des.md) | agent, context |
| 2026-12-18 | arXiv | [When Does Reranking Resolve Conflicts in Conversational Memory?](content/papers/when-does-reranking-resolve-conflicts-in-conversational-memory.md) | benchmark, conversation |
| 2026-12-18 | arXiv | [What a recurrent neural population must preserve to remember](content/papers/what-a-recurrent-neural-population-must-preserve-to-remember.md) | working memory |
| 2026-12-18 | arXiv | [Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support](content/papers/remembering-what-still-holds-deploying-versioned-memory-for-advertiser-support.md) | conversation, long-term |
| 2026-12-18 | arXiv | [MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay](content/papers/memretain-combating-silent-forgetting-in-long-term-memory-construction-via-varia.md) | long-term |
| 2026-12-18 | arXiv | [Learning to Resist Poisoned Memories: An Empirical Analysis](content/papers/learning-to-resist-poisoned-memories-an-empirical-analysis.md) | agent, context, retrieval |
| 2026-12-18 | arXiv | [IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory](content/papers/imprint-rethinking-retrieval-for-long-term-conversational-agent-memory.md) | agent, conversation, long-term |
| 2026-12-18 | arXiv | [Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across Organizational Silos](content/papers/ask-once-answer-many-rethinking-shared-memory-for-multi-user-agents-across-organ.md) | agent |
| 2026-12-18 | arXiv | [AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents](content/papers/affectledger-preserving-affective-evidence-and-reconstructing-longitudinal-conte.md) | agent, benchmark, context |
| 2026-12-17 | arXiv | [WeLA: Everything as Evidence for Local Personal Agents](content/papers/wela-everything-as-evidence-for-local-personal-agents.md) | agent, context, long-term |
| 2026-12-17 | arXiv | [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](content/papers/swiftwam-rolling-multi-horizon-latent-world-action-models-from-scratch-for-real-.md) | agent |
| 2026-12-17 | arXiv | [Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations](content/papers/retrieval-augmented-memory-is-not-enough-the-monotonic-retrieval-paradox-in-long.md) | benchmark, context, conversation |
| 2026-12-17 | arXiv | [Quantifying Modality Contribution in Continuous User Memory](content/papers/quantifying-modality-contribution-in-continuous-user-memory.md) | agent, retrieval |
| 2026-12-17 | arXiv | [ProvMem: An Authority-to-Commit Monitor for Persistent-Memory LLM Agents](content/papers/provmem-an-authority-to-commit-monitor-for-persistent-memory-llm-agents.md) | agent, context |
| 2026-12-17 | arXiv | [Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](content/papers/project-alicization-technical-report-building-alice-a-modular-full-duplex-ai-com.md) | agent, long-term |
| 2026-12-17 | arXiv | [Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](content/papers/omni-psybench-benchmarking-counseling-competence-of-text-and-speech-language-mod.md) | benchmark |
| 2026-12-17 | arXiv | [MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](content/papers/memdirector-instance-conditioned-policy-routing-for-adaptive-long-term-memory-ma.md) | agent, context, long-term |
| 2026-12-17 | arXiv | [Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](content/papers/losing-track-of-sources-measuring-and-preventing-revocation-errors-in-agent-memo.md) | agent, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
