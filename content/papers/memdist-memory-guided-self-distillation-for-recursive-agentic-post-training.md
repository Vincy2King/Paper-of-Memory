# MemDist: Memory-Guided Self-Distillation for Recursive Agentic Post-Training

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44208v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Shengtao Zhang, Jiaqian Wang, Ruiwen Zhou, Haokai Zhang, Zimeng Chen, Junwei Liao, Wenjun Xiong, Haoting Shi, Albert Meng, Bingning Wang, Weinan Zhang, Jun Wang, Ying Wen, Muning Wen
- Tags: agent, benchmark
- Categories: cs.LG, cs.AI
- URL: http://arxiv.org/abs/2612.44208v1

## One-Sentence Summary
Training-free recursive self-improvement methods reuse external memory to improve performance, but remain bounded by the capabilities of the frozen model.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Training-free recursive self-improvement methods reuse external memory to improve performance, but remain bounded by the capabilities of the frozen model.

进一步看，论文的核心做法或实验重点可以概括为：Instead, agentic post-training updates model weights, typically through rejection-sampling fine-tuning or online reinforcement learning, yet its exploration remains unguided, and online updates are costly and often...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.LG, cs.AI

## Abstract Snapshot
Training-free recursive self-improvement methods reuse external memory to improve performance, but remain bounded by the capabilities of the frozen model. Instead, agentic post-training updates model weights, typically through rejection-sampling fine-tuning or online reinforcement learning, yet its exploration remains unguided, and online updates are costly and often unstable. At the intersection of these two paradigms, recursive agentic post-training combines experience-guided exploration with iterative weight updates, but existing methods often rely on external experts, distill trajectories indiscriminately, and incur heavy training costs. To address these limitations, we propose MemDist, a Memory-guided Self-Distillation framework that internalizes the agent's own experience into its weights autonomously, selectively, and efficiently. In Discovery, the frozen parent model accumulates a memory bank and then serves as a memory-assisted teacher with retrieved memories. In Selection, we only retain advantage trajectories, i.e., teacher trajectories on tasks where the teacher outperforms the parent. In Distillation, retrieved memories are removed from these trajectories, and a memory-free student is trained on them via offline supervised fine-tuning and replaces the parent only if it passes validation. Theoretically, we show that the selection step favors higher returns among valid teacher trajectories and clarify when a memory-free student can surpass its memory-assisted teacher in the distillation step. MemDist consistently outperforms the strongest baseline by 7.9-9.9 percentage points in average test success rate on ALFWorld, WebShop, ScienceWorld, and AutomationBench with three Qwen3.5 models (9B, 27B, and 35B-A3B). Across the four benchmarks, it uses 50-74% fewer total GPU-hours than GRPO and 61-76% fewer than SEED, with larger aggregate savings at 27B than at 9B.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
