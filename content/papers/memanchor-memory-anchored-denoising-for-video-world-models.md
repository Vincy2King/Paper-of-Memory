# MemAnchor: Memory-Anchored Denoising for Video World Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40151v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Yunyi Chen, Yiyan Xu, Xingrui Wang, Jiahao Wang, Hansheng Zeng, Alan Yuille, Yu-Cheng Chou
- Tags: context
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.40151v1

## One-Sentence Summary
Interactive video world models generate scenes in response to user actions.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Interactive video world models generate scenes in response to user actions.

进一步看，论文的核心做法或实验重点可以概括为：To maintain a consistent world, previously observed regions should retain their appearance when revisited, even after long rollouts.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Interactive video world models generate scenes in response to user actions. To maintain a consistent world, previously observed regions should retain their appearance when revisited, even after long rollouts. Existing memory-augmented models condition the generator on retrieved history, yet revisited regions still exhibit visual drift. We propose MemAnchor, a memory-anchored denoising framework that treats reprojected history as a partial observation of the target view. Alongside historical context frames, MemAnchor builds a target-aligned latent memory canvas by reprojecting a source frame using depth and camera pose, then filling missing regions with patch-level memory from a 3D point bank. On covered patches, the canvas is noised to match the current denoising level and blended directly into the latent being denoised. An annealed schedule progressively reduces anchoring strength to zero during early denoising, using memory to stabilize scene layout while leaving later steps to refine visual details without further canvas injection. We fine-tune MemAnchor with self-generated memory, without changing the architecture or adding context tokens. On both first- and third-person MIND, MemAnchor achieves the best memory consistency, improving PSNR over the strongest published baseline by 3.69 dB and 1.05 dB, respectively.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
