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

- Total tracked papers: **1995**
- Last generated: **2026-12-25**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1825**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-24 | arXiv | [What Matters Under a Token Budget? An Empirical Study of Conversational Memory Retrieval](content/papers/what-matters-under-a-token-budget-an-empirical-study-of-conversational-memory-re.md) | benchmark, context, conversation |
| 2026-12-24 | arXiv | [Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty](content/papers/surface-pairwise-or-joint-when-to-escalate-context-selection-under-reducible-unc.md) | agent, benchmark, compression |
| 2026-12-24 | arXiv | [SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents](content/papers/sqcad-lifecycle-aware-authorization-for-scope-qualified-persistent-memory-in-lon.md) | agent, long-term |
| 2026-12-24 | arXiv | [MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](content/papers/memoflow-memory-anchored-flow-matching-for-coupled-trajectory-imputation-and-for.md) | agent, context, retrieval |
| 2026-12-24 | arXiv | [MemAnchor: Memory-Anchored Denoising for Video World Models](content/papers/memanchor-memory-anchored-denoising-for-video-world-models.md) | context |
| 2026-12-24 | arXiv | [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](content/papers/how-hybrid-language-models-use-attention-and-recurrent-state-for-in-context-memo.md) | context, retrieval |
| 2026-12-24 | arXiv | [Godwit: Burning Model Weights for KV Cache During a Single Generation](content/papers/godwit-burning-model-weights-for-kv-cache-during-a-single-generation.md) | context |
| 2026-12-23 | arXiv | [When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](content/papers/when-useful-experience-fails-silently-applicability-boundaries-and-selective-ada.md) | agent |
| 2026-12-23 | arXiv | [When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search](content/papers/when-does-symbolic-structure-help-retrieval-from-meeting-archives-comparing-evid.md) | benchmark, context, episodic |
| 2026-12-23 | arXiv | [What a recurrent neural population must preserve to remember](content/papers/what-a-recurrent-neural-population-must-preserve-to-remember.md) | working memory |
| 2026-12-23 | arXiv | [TIMA: Test-Time Internalization for Agentic Memory](content/papers/tima-test-time-internalization-for-agentic-memory.md) | agent, benchmark, context |
| 2026-12-23 | arXiv | [Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](content/papers/some-things-are-best-left-remembered-the-privacy-cost-of-forgetting-in-ai-agents.md) | agent, benchmark |
| 2026-12-23 | arXiv | [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](content/papers/stem-active-abductive-reasoning-for-long-horizon-sparse-state-evolution-via-spat.md) | benchmark, episodic, retrieval |
| 2026-12-23 | arXiv | [Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](content/papers/memory-as-program-should-agents-run-their-experience-instead-of-rereading-it.md) | agent, context, retrieval |
| 2026-12-23 | arXiv | [HandyMem: A Live Conversational Memory System for Edge Devices](content/papers/handymem-a-live-conversational-memory-system-for-edge-devices.md) | benchmark, conversation |
| 2026-12-23 | arXiv | [Adaptive Memory Index Evolution for Agents](content/papers/adaptive-memory-index-evolution-for-agents.md) | agent, benchmark, retrieval |
| 2026-12-23 | arXiv | [A Shared Causal Interface for Variable Binding Across Language Model Architectures](content/papers/a-shared-causal-interface-for-variable-binding-across-language-model-architectur.md) | context |
| 2026-12-22 | arXiv | [ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels](content/papers/zipsradamw-masterless-4-bit-adamw-via-emb32-ln32-protection-zero-division-precon.md) | persistent memory |
| 2026-12-22 | arXiv | [The Intimacy Recognition Gap: Tracing Policy, User Control, and Accountability in Romantic AI Companion Apps](content/papers/the-intimacy-recognition-gap-tracing-policy-user-control-and-accountability-in-r.md) | conversation |
| 2026-12-22 | arXiv | [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](content/papers/taggraph-v2-hierarchical-5w-filtering-for-auditable-agent-memory-retrieval.md) | agent, context, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
