# MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.20403v1
- Published: 2026-12-13
- Updated: 2026-12-13
- Authors: Jiayang Wu, Yonghao Wu, Jiahao Zhang, Haitao Yuan, Wensheng Gan, Philip S. Yu
- Tags: agent, context, retrieval
- Categories: cs.LG, cs.CV, cs.RO
- URL: http://arxiv.org/abs/2612.20403v1

## One-Sentence Summary
Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences,...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences, hiding changes in velocity, heading,...

进一步看，论文的核心做法或实验重点可以概括为：Crucially, missing-history and future-motion uncertainties are structurally coupled: distinct plausible past completions imply different kinematic states and future distributions.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.LG, cs.CV, cs.RO

## Abstract Snapshot
Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences, hiding changes in velocity, heading, and intention. Crucially, missing-history and future-motion uncertainties are structurally coupled: distinct plausible past completions imply different kinematic states and future distributions. Existing paradigms break this coupling. Two-stage impute-then-forecast pipelines and mask-conditioned predictors collapse historical ambiguity into a single recovered trajectory or latent context, while standard generative flows transport unstructured Gaussian noise across ambiguous gaps and memory-based predictors suffer from boundary mismatches or neighbor blurring. We propose MemoFlow, a memory-anchored conditional flow matching framework unifying historical imputation and future forecasting in one mode-preserving transport process. MemoFlow replaces Gaussian priors with a structured multimodal source distribution via two coupled stages: Trajectory Memory Retrieval (TMR) retrieves distinct, smoothly observation-aligned motion modes using mask-aware kinematic keys and relevance-aware endpoint coverage, while Conditional Flow Adaptation (CFA) performs within-mode variational residual refinement and observation-preserving flow transport to produce matched completion-forecast pairs. Across Argoverse 2 and all five ETH/UCY scenes, MemoFlow achieves consistent state-of-the-art accuracy over general, incomplete-history, and generative baselines across missing patterns, ratios, and agent types. Under 50% mixed missingness on Argoverse 2, it lowers future minADE by 30.1%, minFDE by 28.4%, and history reconstruction error by 32.1% over MoFlow, at 1.13 ms per query (885 Hz) with 35.2% fewer parameters than Trajectron++.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
