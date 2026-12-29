# NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44300v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Minki Hong
- Tags: agent, episodic
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.44300v1

## One-Sentence Summary
A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings.

进一步看，论文的核心做法或实验重点可以概括为：We test a falsifiable proposition: numeric state convergence during multi-agent simulation is neither a sufficient proxy for interpersonal adaptation nor a guarantee that exported public transcripts improve a...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.CL

## Abstract Snapshot
A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiable proposition: numeric state convergence during multi-agent simulation is neither a sufficient proxy for interpersonal adaptation nor a guarantee that exported public transcripts improve a downstream learner over episodic memory alone. We introduce NormGenesis-Evo, an auditable longitudinal generation framework pairing an evidence-linked API engine with a 126-world multilingual GPU experiment (English, Chinese, Korean; Qwen3.5-4B and OLMo 3 7B) across five paired controls (full, memory-only, static, shuffled other-agent history, and no interaction). Auditing state trajectories, behavioral probes, 16 LoRA adapters, 28 order-swapped LLM-judge contrasts (1,152 predictions), and blinded 2x2 evaluation establishes four findings. First, internal acceptance rises from 0.375 to 0.698 (Qwen) and 0.901 (OLMo) in full worlds, yet rises comparably under shuffled histories (0.702, 0.840), with only 35.7% inter-judge stance agreement. Second, full and memory-only adapters produce verbatim identical responses in 51.4% (74/144) of pairs, all eight judge intervals include 0.5, and order flips remove 35.9% and 58.2% of judgments. Third, isolating the relevant history segment at inference repairs cross-domain overtransfer. Fourth, blinded evaluation centers full-versus-memory preference near parity (0.556, 0.444), while history-use and overgeneralization ratings separate scope adherence from boundary violations. Our code and datasets will be released publicly.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
