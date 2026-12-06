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

- Total tracked papers: **1835**
- Last generated: **2026-12-06**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1665**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-03 | arXiv | [Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play](content/papers/who-stole-my-gravity-probing-frontier-models-beyond-conventional-play.md) | agent, benchmark, context |
| 2026-12-03 | arXiv | [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](content/papers/s-2-mem-from-sparse-cues-to-decision-relevant-memory-in-vision-language-action-m.md) | memory-augmented |
| 2026-12-03 | arXiv | [REMAIN: Remembering Past the Context in Streaming Egocentric Video](content/papers/remain-remembering-past-the-context-in-streaming-egocentric-video.md) | context, long-term |
| 2026-12-03 | arXiv | [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](content/papers/navigation-code-world-model-decoupling-semantic-path-planning-from-visual-render.md) | episodic |
| 2026-12-03 | arXiv | [Mem-$\infty$: Test-time Evolving Memory Embedding Models](content/papers/mem-infty-test-time-evolving-memory-embedding-models.md) | agent, episodic, long-term |
| 2026-12-03 | arXiv | [LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](content/papers/longmemos-zero-llm-write-deterministic-long-term-memory-for-enterprise-ai-agents.md) | agent, benchmark, long-term |
| 2026-12-03 | arXiv | [Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots](content/papers/levels-of-embodied-intelligence-a-vision-and-roadmap-toward-self-evolving-robots.md) | persistent memory |
| 2026-12-03 | arXiv | [Fewer Messages or Coarser Messages? An Equal-Bit Comparison Between Recurrent Modules](content/papers/fewer-messages-or-coarser-messages-an-equal-bit-comparison-between-recurrent-mod.md) | memory |
| 2026-12-03 | arXiv | [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](content/papers/e2mem-learning-to-evolve-agentic-memory-efficiently-via-reasoning-within-semanti.md) | agent, benchmark, compression |
| 2026-12-03 | arXiv | [Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories](content/papers/diversity-is-measured-not-assumed-generating-memory-evaluations-from-real-order-.md) | agent, benchmark |
| 2026-12-03 | arXiv | [Agent Memory Scaling Laws for Verified Trainium Kernel Generation](content/papers/agent-memory-scaling-laws-for-verified-trainium-kernel-generation.md) | agent, context |
| 2026-12-03 | arXiv | [ABot-World-0.5: Reliable Physical Intelligence via Scaling](content/papers/abot-world-0-5-reliable-physical-intelligence-via-scaling.md) | agent, context, long-term |
| 2026-12-02 | arXiv | [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](content/papers/where-self-evolving-memory-systems-lose-their-gains-failure-modes-of-the-evoluti.md) | agent, benchmark, conversation |
| 2026-12-02 | arXiv | [We Are What We Remember: Mental-State-Driven Memory for Long-Term Character Dialogue](content/papers/we-are-what-we-remember-mental-state-driven-memory-for-long-term-character-dialo.md) | agent, benchmark, context |
| 2026-12-02 | arXiv | [Synchro: Learning a Unified Video World Model with View-Time Autoregression](content/papers/synchro-learning-a-unified-video-world-model-with-view-time-autoregression.md) | context, long-term, retrieval |
| 2026-12-02 | arXiv | [SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models](content/papers/snapact-efficient-visual-action-memory-for-long-horizon-vision-language-action-m.md) | benchmark |
| 2026-12-02 | arXiv | [Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit](content/papers/scholarly-communication-should-employ-world-models-to-make-implicit-knowledge-ex.md) | long-term, retrieval |
| 2026-12-02 | arXiv | [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](content/papers/schema-mem-structured-and-evolving-memory-for-long-term-conversational-knowledge.md) | agent, conversation, long-term |
| 2026-12-02 | arXiv | [STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](content/papers/stem-active-abductive-reasoning-for-long-horizon-sparse-state-evolution-via-spat.md) | agent, benchmark, context |
| 2026-12-02 | arXiv | [MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models](content/papers/motioncast-motion-forecasting-for-dynamic-memory-in-real-time-world-models.md) | long-term, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
