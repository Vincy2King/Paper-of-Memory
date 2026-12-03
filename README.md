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

- Total tracked papers: **1820**
- Last generated: **2026-12-03**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1650**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-02 | arXiv | [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](content/papers/where-self-evolving-memory-systems-lose-their-gains-failure-modes-of-the-evoluti.md) | agent, benchmark, conversation |
| 2026-12-02 | arXiv | [We Are What We Remember: Mental-State-Driven Memory for Long-Term Character Dialogue](content/papers/we-are-what-we-remember-mental-state-driven-memory-for-long-term-character-dialo.md) | agent, benchmark, context |
| 2026-12-02 | arXiv | [Synchro: Learning a Unified Video World Model with View-Time Autoregression](content/papers/synchro-learning-a-unified-video-world-model-with-view-time-autoregression.md) | context, long-term, retrieval |
| 2026-12-02 | arXiv | [SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models](content/papers/snapact-efficient-visual-action-memory-for-long-horizon-vision-language-action-m.md) | benchmark |
| 2026-12-02 | arXiv | [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](content/papers/schema-mem-structured-and-evolving-memory-for-long-term-conversational-knowledge.md) | agent, conversation, long-term |
| 2026-12-02 | arXiv | [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](content/papers/stem-active-abductive-reasoning-for-long-horizon-sparse-state-evolution-via-spat.md) | agent, benchmark, context |
| 2026-12-02 | arXiv | [MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models](content/papers/motioncast-motion-forecasting-for-dynamic-memory-in-real-time-world-models.md) | long-term, retrieval |
| 2026-12-02 | arXiv | [Hierarchical Conditional Transition Memory for Generative Recommendation](content/papers/hierarchical-conditional-transition-memory-for-generative-recommendation.md) | benchmark, context, retrieval |
| 2026-12-02 | arXiv | [GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](content/papers/genvic-learning-to-generate-verify-and-commit-for-agentic-long-audio-video-gener.md) | agent, retrieval |
| 2026-12-02 | arXiv | [DUNE: Keeping Derived Memories Consistent with Changing Facts](content/papers/dune-keeping-derived-memories-consistent-with-changing-facts.md) | agent, episodic, long-term |
| 2026-12-02 | arXiv | [Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering](content/papers/coupled-activation-flow-and-submodular-path-selection-for-context-bounded-knowle.md) | agent, context, retrieval |
| 2026-12-01 | arXiv | [PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA](content/papers/prism-persistent-recursive-implicit-stream-memory-for-gaming-vla.md) | agent, compression, long-term |
| 2026-12-01 | arXiv | [Octopus: One Brain, Many Branches -- Learning Multi-Agent Collaboration through Shared KV Memory](content/papers/octopus-one-brain-many-branches-learning-multi-agent-collaboration-through-share.md) | agent, context |
| 2026-12-01 | arXiv | [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](content/papers/navigation-code-world-model-decoupling-semantic-path-planning-from-visual-render.md) | benchmark, episodic |
| 2026-12-01 | arXiv | [MXI-MemICL: Towards In-Context Robot Manipulation through Self-Retrieved Interaction Memory](content/papers/mxi-memicl-towards-in-context-robot-manipulation-through-self-retrieved-interact.md) | context |
| 2026-12-01 | arXiv | [Human-like recursion difficulty without human-like memory constraints](content/papers/human-like-recursion-difficulty-without-human-like-memory-constraints.md) | working memory |
| 2026-12-01 | arXiv | [DC-Bench: Does Agent Memory Keep What Decisions Depend On?](content/papers/dc-bench-does-agent-memory-keep-what-decisions-depend-on.md) | agent, benchmark, context |
| 2026-12-01 | arXiv | [D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory](content/papers/d-acr-dialogue-aware-context-retrieval-for-long-term-conversational-memory.md) | benchmark, context, conversation |
| 2026-12-01 | arXiv | [Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](content/papers/complexity-as-change-cost-a-unified-software-complexity-model-and-the-solvabilit.md) | agent, benchmark |
| 2026-12-01 | arXiv | [Cognitive Map as Reference Path Measure: The Hippocampus as a Schrödinger Bridge Sampler](content/papers/cognitive-map-as-reference-path-measure-the-hippocampus-as-a-schrodinger-bridge-.md) | retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
