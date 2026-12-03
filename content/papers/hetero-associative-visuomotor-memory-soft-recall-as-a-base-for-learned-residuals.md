# Hetero-Associative Visuomotor Memory: Soft Recall as a Base for Learned Residuals in Few-Demonstration Imitation

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.34014v2
- Published: 2026-11-25
- Updated: 2026-11-30
- Authors: Runcong Wang
- Tags: memory
- Categories: cs.RO, cs.LG
- URL: http://arxiv.org/abs/2611.34014v2

## One-Sentence Summary
Modern visuomotor policies (ACT, diffusion policies, and VLAs) use tens of millions to billions of parameters and hours of training, yet on small datasets large models like...

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Modern visuomotor policies (ACT, diffusion policies, and VLAs) use tens of millions to billions of parameters and hours of training, yet on small datasets large models like diffusion policies act largely like an...

进一步看，论文的核心做法或实验重点可以概括为：Retrieve-and-correct policies make this memory explicit and refine a retrieved chunk with a learned corrector, usually starting from the nearest neighbor.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.RO, cs.LG

## Abstract Snapshot
Modern visuomotor policies (ACT, diffusion policies, and VLAs) use tens of millions to billions of parameters and hours of training, yet on small datasets large models like diffusion policies act largely like an implicit action memory. Retrieve-and-correct policies make this memory explicit and refine a retrieved chunk with a learned corrector, usually starting from the nearest neighbor. We show that on sparse, varied human demonstrations, a smooth softmax average over the whole memory is a better base for correction than the nearest chunk, even when it performs worse alone. On ALOHA cube transfer (40 human demonstrations), correcting soft recall beats top-1 by 22.4 points on fresh encoders and resets (7.4 against a tuned top-1 corrector), mainly as a steadier additive anchor. On robomimic Square, it leads by 7.9 points on two better operators and 6.7 on an equal mixed draw; accuracy depends on data quality, and the gain fades on dense, scripted, or generated data. Our hetero-associative visuomotor memory (HAVM, 14M parameters) trains offline in five minutes via leave-one-demonstration-out recall and runs in 1.1 ms, reaching 76.4% in 24 s across six ALOHA encoders and leading all 40-demo baselines in 8 s (74.6%). Averaging three seeded heads on the shared encoder and memory removes single-head blow-ups: ALOHA reaches 79.5% (24 s) and 69.1% strict (Diffusion Policy 78.8% and 70.2%), Threading gains 8.8 points (7.0 on its strongest variant, to 68.3%), and MimicGen Square gains 7.7, at 1.5 ms (2.8 ms without CUDA graphs; ACT 3.5 ms) and under 200 MB GPU memory. One 40-task LIBERO memory reaches 92.2% (8 ms) with smaller rewording drops than SmolVLA, and a 6 ms re-plan sustains 30 Hz control on a real SO-101 arm. HAVM targets fast adaptation on consistent workspaces and single-strategy tasks.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
