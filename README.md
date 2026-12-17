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

- Total tracked papers: **1915**
- Last generated: **2026-12-17**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1745**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
| 2026-12-15 | arXiv | [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](content/papers/windsage-an-agentic-sequential-expert-fusion-framework-for-wind-power-forecastin.md) | agent, context, retrieval |
| 2026-12-15 | arXiv | [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](content/papers/memforage-learning-to-forage-in-structured-memory-via-reinforcement-learning.md) | agent, benchmark, compression |
| 2026-12-15 | arXiv | [Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](content/papers/lossless-is-not-a-benchmark-score-an-occurrence-contract-and-storage-audit-for-a.md) | agent, benchmark, context |
| 2026-12-15 | arXiv | [Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory](content/papers/looped-delta-n-gram-recitation-as-the-address-of-a-forward-written-n-gram-memory.md) | context |
| 2026-12-15 | arXiv | [How Context Shapes Linguistic Judgment by Humans and Models](content/papers/how-context-shapes-linguistic-judgment-by-humans-and-models.md) | context |
| 2026-12-15 | arXiv | [Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories](content/papers/diversity-is-measured-not-assumed-generating-memory-evaluations-from-real-order-.md) | agent, benchmark |
| 2026-12-15 | arXiv | [CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers](content/papers/certmem-towards-reliable-long-term-memory-for-llm-agents-via-certain-answers.md) | agent, benchmark, context |
| 2026-12-15 | arXiv | [BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](content/papers/borsi-brain-oriented-recursive-self-improvement-for-agents.md) | agent, benchmark, episodic |
| 2026-12-15 | arXiv | [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](content/papers/anchoropt-structured-runtime-optimization-in-agent-harnesses.md) | agent |
| 2026-12-14 | arXiv | [Where does the rule live? Width allocation and trial stage shape the division of labor in recurrent networks for working memory](content/papers/where-does-the-rule-live-width-allocation-and-trial-stage-shape-the-division-of-.md) | context |
| 2026-12-14 | arXiv | [Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](content/papers/uproot-black-box-discovery-of-re-derivation-routes-for-fact-forgetting-in-llm-ag.md) | agent, benchmark, long-term |
| 2026-12-14 | arXiv | [Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner](content/papers/reservoir-computing-plays-super-mario-world-a-frozen-echo-state-network-trained-.md) | agent |
| 2026-12-14 | arXiv | [LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction](content/papers/langstate-evaluating-what-multilingual-agent-memory-keeps-after-a-correction.md) | agent, retrieval |
| 2026-12-14 | arXiv | [Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory](content/papers/build-on-recall-query-reusable-just-in-time-construction-for-on-device-agent-mem.md) | agent, benchmark, context |
| 2026-12-14 | arXiv | [Buffer of Program: Reusing Executable Examples for LLM Reasoning](content/papers/buffer-of-program-reusing-executable-examples-for-llm-reasoning.md) | benchmark |
| 2026-12-13 | arXiv | [WorkMem: Evolving Workspace Memory for Long-Horizon Agents](content/papers/workmem-evolving-workspace-memory-for-long-horizon-agents.md) | agent, benchmark, context |
| 2026-12-13 | arXiv | [SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](content/papers/ssgm-a-framework-and-evaluation-protocol-for-governed-memory-in-agentic-ai-syste.md) | agent, retrieval |
| 2026-12-13 | arXiv | [MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](content/papers/memoflow-memory-anchored-flow-matching-for-coupled-trajectory-imputation-and-for.md) | agent, context, retrieval |
| 2026-12-12 | arXiv | [Let the Request Read the Memory: Affordable Joint Computation for Implicit Memory Retrieval](content/papers/let-the-request-read-the-memory-affordable-joint-computation-for-implicit-memory.md) | benchmark, conversation, retrieval |
| 2026-12-12 | arXiv | [Keep in mind: Can LLMs imagine object relations without speaking?](content/papers/keep-in-mind-can-llms-imagine-object-relations-without-speaking.md) | context |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
