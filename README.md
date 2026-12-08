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

- Total tracked papers: **1862**
- Last generated: **2026-12-08**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1692**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-07 | arXiv | [When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](content/papers/when-knowledge-goes-stale-evaluating-and-repairing-externalized-knowledge-in-gui.md) | agent, benchmark |
| 2026-12-07 | arXiv | [What a recurrent population must preserve to remember](content/papers/what-a-recurrent-population-must-preserve-to-remember.md) | working memory |
| 2026-12-07 | arXiv | [What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](content/papers/what-matters-right-now-unpacking-attention-misalignment-in-multi-turn-human-ai-i.md) | agent, benchmark, long-term |
| 2026-12-07 | arXiv | [StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models](content/papers/stepjepa-step-level-joint-embedding-prediction-as-a-paradigm-for-adaptive-latent.md) | working memory |
| 2026-12-07 | arXiv | [Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents](content/papers/setting-topic-target-and-goal-modeling-contextual-applicability-for-preference-m.md) | agent, context, long-term |
| 2026-12-07 | arXiv | [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](content/papers/patch-don-t-retrain-can-llm-agents-program-the-weights-of-a-complex-robot-policy.md) | agent |
| 2026-12-07 | arXiv | [MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](content/papers/memrsi-learning-self-improving-memory-agents-via-recursive-policy-harness-evolut.md) | agent, benchmark, conversation |
| 2026-12-07 | arXiv | [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](content/papers/llms-hallucinate-by-construction-the-neuroscience-of-confabulation-cortical-mito.md) | memory |
| 2026-12-07 | arXiv | [HoMe: Toward Practical Harness Optimization of Memory Systems for Personal Assistants](content/papers/home-toward-practical-harness-optimization-of-memory-systems-for-personal-assist.md) | benchmark, retrieval |
| 2026-12-07 | arXiv | [Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents](content/papers/different-strokes-for-different-folks-memory-transformation-routing-for-llm-agen.md) | agent, context, long-term |
| 2026-12-07 | arXiv | [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](content/papers/dejavubench-do-agents-learn-from-experience-over-ultra-long-horizons.md) | agent, benchmark, context |
| 2026-12-07 | arXiv | [CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team](content/papers/cogarch-an-empirical-study-of-human-inspired-components-in-a-self-improving-lang.md) | agent, benchmark, episodic |
| 2026-12-06 | arXiv | [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](content/papers/schema-mem-structured-and-evolving-memory-for-long-term-conversational-knowledge.md) | agent, conversation, long-term |
| 2026-12-06 | arXiv | [Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations](content/papers/localizing-hallucinations-weakly-supervised-spatio-temporal-uncertainty-quantifi.md) | long-term, retrieval |
| 2026-12-06 | arXiv | [Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool](content/papers/equip-don-t-replace-query-time-memory-organisation-with-retrieval-as-a-tool.md) | agent, benchmark, retrieval |
| 2026-12-05 | arXiv | [Where does the rule live? Width allocation and trial stage shape the division of labor in recurrent networks for working memory](content/papers/where-does-the-rule-live-width-allocation-and-trial-stage-shape-the-division-of-.md) | context |
| 2026-12-05 | arXiv | [When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates](content/papers/when-not-to-exploit-llm-poker-agents-with-hierarchical-opponent-memory-and-confi.md) | agent |
| 2026-12-05 | arXiv | [EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](content/papers/effimem-efficient-multimodal-agent-memory-through-joint-fidelity-and-cache-optim.md) | agent, compression, context |
| 2026-12-04 | arXiv | [Unsupervised Discovery of Individual Differences with Neural Networks](content/papers/unsupervised-discovery-of-individual-differences-with-neural-networks.md) | memory |
| 2026-12-04 | arXiv | [Threshold-able Hybrid Search on Metadata and Text with Applications to Agentic Memory Stores in Security](content/papers/threshold-able-hybrid-search-on-metadata-and-text-with-applications-to-agentic-m.md) | agent, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
