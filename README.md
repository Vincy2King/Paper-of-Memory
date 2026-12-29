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

- Total tracked papers: **2006**
- Last generated: **2026-12-29**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1836**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-26 | arXiv | [SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool Selection](content/papers/smartool-structured-memory-augmented-retrieval-for-realistic-multi-turn-tool-sel.md) | benchmark, context, retrieval |
| 2026-12-26 | arXiv | [Memory and Sample Complexity of Learning Parities and Boolean Polynomials](content/papers/memory-and-sample-complexity-of-learning-parities-and-boolean-polynomials.md) | working memory |
| 2026-12-25 | arXiv | [SpillKV: Recoverable Forgetting with Bounded Working Memory](content/papers/spillkv-recoverable-forgetting-with-bounded-working-memory.md) | agent, benchmark, context |
| 2026-12-25 | arXiv | [Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents](content/papers/engram-verified-shared-memory-and-cost-accounted-reuse-for-ai-agents.md) | agent, context, retrieval |
| 2026-12-24 | arXiv | [WorldShop: Training-Free Scene Editing for Interactive World Models](content/papers/worldshop-training-free-scene-editing-for-interactive-world-models.md) | context, retrieval |
| 2026-12-24 | arXiv | [What Matters Under a Token Budget? An Empirical Study of Conversational Memory Retrieval](content/papers/what-matters-under-a-token-budget-an-empirical-study-of-conversational-memory-re.md) | benchmark, context, conversation |
| 2026-12-24 | arXiv | [Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty](content/papers/surface-pairwise-or-joint-when-to-escalate-context-selection-under-reducible-unc.md) | agent, benchmark, compression |
| 2026-12-24 | arXiv | [SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents](content/papers/sqcad-lifecycle-aware-authorization-for-scope-qualified-persistent-memory-in-lon.md) | agent, long-term |
| 2026-12-24 | arXiv | [Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](content/papers/memory-is-not-permission-guarding-tool-calls-driven-by-agent-long-term-memory.md) | agent, benchmark, long-term |
| 2026-12-24 | arXiv | [MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](content/papers/memoflow-memory-anchored-flow-matching-for-coupled-trajectory-imputation-and-for.md) | agent, context, retrieval |
| 2026-12-24 | arXiv | [MemAnchor: Memory-Anchored Denoising for Video World Models](content/papers/memanchor-memory-anchored-denoising-for-video-world-models.md) | context |
| 2026-12-24 | arXiv | [Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](content/papers/losing-track-of-sources-measuring-and-preventing-revocation-errors-in-agent-memo.md) | agent, retrieval |
| 2026-12-24 | arXiv | [Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory](content/papers/lambda-meta-genesis-a-self-programming-agent-framework-with-scoped-procedural-me.md) | agent, benchmark, context |
| 2026-12-24 | arXiv | [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](content/papers/how-hybrid-language-models-use-attention-and-recurrent-state-for-in-context-memo.md) | context, retrieval |
| 2026-12-24 | arXiv | [Godwit: Burning Model Weights for KV Cache During a Single Generation](content/papers/godwit-burning-model-weights-for-kv-cache-during-a-single-generation.md) | context |
| 2026-12-24 | arXiv | [Decomposing the Residue of Deletion Requests in Agent Memory](content/papers/decomposing-the-residue-of-deletion-requests-in-agent-memory.md) | agent, long-term |
| 2026-12-24 | arXiv | [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](content/papers/auth2state-benchmarking-personalized-privacy-in-llm-agent-memory.md) | agent, benchmark |
| 2026-12-23 | arXiv | [When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](content/papers/when-useful-experience-fails-silently-applicability-boundaries-and-selective-ada.md) | agent |
| 2026-12-23 | arXiv | [When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search](content/papers/when-does-symbolic-structure-help-retrieval-from-meeting-archives-comparing-evid.md) | benchmark, context, episodic |
| 2026-12-23 | arXiv | [What a recurrent neural population must preserve to remember](content/papers/what-a-recurrent-neural-population-must-preserve-to-remember.md) | working memory |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
