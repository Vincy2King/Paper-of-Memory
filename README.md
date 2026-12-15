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

- Total tracked papers: **1905**
- Last generated: **2026-12-15**

## Papers by Source

- ACL Anthology: **24**
- arXiv: **1735**
- OpenReview: **146**

## Latest Papers

| Date | Source | Paper | Tags |
| --- | --- | --- | --- |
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
| 2026-12-11 | arXiv | [Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression](content/papers/separating-weight-derived-and-activation-dependent-components-of-adjacent-layer-.md) | compression, context |
| 2026-12-11 | arXiv | [RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation](content/papers/raem-retrieval-aware-episodic-memory-with-hindsight-credit-assignment-for-long-h.md) | benchmark, context, episodic |
| 2026-12-11 | arXiv | [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](content/papers/harnesskg-evolving-hypergraph-memory-for-llm-context-engineering.md) | benchmark, context, retrieval |
| 2026-12-11 | arXiv | [ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution](content/papers/colorgui-technical-report-a-robust-real-device-mobile-gui-agent-built-on-model-h.md) | agent, benchmark, compression |
| 2026-12-11 | arXiv | [Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents](content/papers/beyond-recall-a-fine-grained-multimodal-benchmark-for-agent-memory-across-images.md) | agent, benchmark, context |
| 2026-12-11 | arXiv | [Agentic AI for Automated Foundation Model Analysis in HEP](content/papers/agentic-ai-for-automated-foundation-model-analysis-in-hep.md) | agent |
| 2026-12-11 | arXiv | [ADMIT: Support-Gated Memory-Write Admission for Document QA Agents](content/papers/admit-support-gated-memory-write-admission-for-document-qa-agents.md) | agent, retrieval |
| 2026-12-10 | arXiv | [WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](content/papers/windsage-an-agentic-sequential-expert-fusion-framework-for-wind-power-forecastin.md) | agent, context, retrieval |
| 2026-12-10 | arXiv | [Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](content/papers/schema-mem-structured-and-evolving-memory-for-long-term-conversational-knowledge.md) | agent, conversation, long-term |
| 2026-12-10 | arXiv | [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](content/papers/romem-role-owned-memory-with-collaboration-traces-for-multi-agent-systems.md) | agent, retrieval |

## Suggested GitHub Setup

- Create a public repo named `memory-papers-tracker` or similar.
- Push this folder as the repo root.
- Enable GitHub Actions.
- Optionally protect `main` and review automated PRs instead of direct commits.

## Next Extensions

- Add OpenAlex or Semantic Scholar for broader metadata coverage.
- Use an LLM to rewrite the introduction into smoother Chinese prose.
- Build topic pages such as `benchmark.md`, `agent-memory.md`, or `long-context.md`.
