# Mem-$\infty$: Test-time Evolving Memory Embedding Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05129v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Guibin Zhang, Chuanrui Hu, Yafeng Deng, Shuicheng Yan
- Tags: agent, episodic, long-term, retrieval
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.05129v1

## One-Sentence Summary
Long-term memory supports foundation-model agents across sessions and tasks.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, episodic, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory supports foundation-model agents across sessions and tasks.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, episodic, long-term, retrieval
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Long-term memory supports foundation-model agents across sessions and tasks. Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds. We explore a scalable, end-to-end alternative with Mem-$\infty$, a family of memory embedding models (Mem-$\infty$-1B and Mem-$\infty$-4B) that perform these functions through an evolving episodic state. Mem-$\infty$ realizes impressionistic generative memory: a learned parameter updater continually accumulates incoming experience into an associative state that reshapes the memory generator's parameters through low-rank coupling. For each question, the evolving generator produces a hazy memory embedding just in time for evidence retrieval. We train Mem-$\infty$ with (i) contrastive evidence supervision and replay to learn accurate, persistent recall and (ii) embedding-space reinforcement learning to improve downstream utility. With naive RAG, Mem-$\infty$-4B achieves 95.0% accuracy on LoCoMo; with simple multi-turn agentic RAG, it reaches 77.0% on BEAM-1M, exceeding Hindsight, Zep and Mem0. Mem-$\infty$ can also empower existing memory harnesses: combining Mem-$\infty$-1B with EverOS raises its HaluMem-Medium correctness to 87.8%. These results establish test-time evolving memory embedding models as a compact foundation for accurate and efficient agentic memory. Learning memory dynamics within the model offers a scalable path to fast recall with less reliance on elaborate external workflows.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
