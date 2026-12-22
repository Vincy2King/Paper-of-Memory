# A Shared Causal Interface for Variable Binding Across Language Model Architectures

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.32943v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Xinlong Xu, Yoshua Y. Li
- Tags: context
- Categories: cs.CL, cs.AI
- URL: http://arxiv.org/abs/2612.32943v1

## One-Sentence Summary
Independently trained language models share compatible geometry for static factual knowledge, yet dynamic working memory (binding entities to mutable contextual roles) relies on...

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Independently trained language models share compatible geometry for static factual knowledge, yet dynamic working memory (binding entities to mutable contextual roles) relies on low-rank representations whose...

进一步看，论文的核心做法或实验重点可以概括为：We ask whether independent models still converge on a shared causal interface for updating contextual state.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：working memory
- 来源分类信息：cs.CL, cs.AI

## Abstract Snapshot
Independently trained language models share compatible geometry for static factual knowledge, yet dynamic working memory (binding entities to mutable contextual roles) relies on low-rank representations whose underlying circuits vary across architectures. We ask whether independent models still converge on a shared causal interface for updating contextual state. Using role-contrast Procrustes alignment ($Φ_{\mathrm{bind}}$), a closed-form scaled-orthogonal map fitted to residual differences for the same entity across roles, we test whether a mapped donor edit substitutes for a recipient's native counterfactual intervention. Across five 7B-12B families and 1.7B-30.5B scales spanning 2.5x residual width, $Φ_{\mathrm{bind}}$ matches recipient-native edits across four core binding tasks (53-77% flip rates), tracks logical roles over surface order, and generalizes zero-shot to updating a seen role with an unseen fourth role. This binding subspace saturates by rank 32, survives erasing the top-128 semantic directions, and exhibits a functional double dissociation from entity-key alignment on factual versus contextual two-hop tasks. Transfer holds without self-attention (Mamba, RWKV-7), across sparse MoE (Qwen3-30B-A3B), across weight-tied looped depth (Ouro-2.6B) and their combination (Inkling-2-Mini), and without rotation across autoregressive post-training lineages. Finally, comparing from-scratch (LLaDA-1.5) and autoregressive-initialized (Dream-7B) masked-diffusion models shows that iterative denoising retains a compatible interface once edits persist across steps instead of being overwritten after a single pass. Representational convergence extends from static knowledge to a shared causal interface for dynamic working memory across modern sequence-modeling paradigms.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
