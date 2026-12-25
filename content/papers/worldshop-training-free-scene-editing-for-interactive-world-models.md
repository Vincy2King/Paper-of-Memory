# WorldShop: Training-Free Scene Editing for Interactive World Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.41455v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
- Tags: context, retrieval
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.41455v1

## One-Sentence Summary
Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates.

进一步看，论文的核心做法或实验重点可以概括为：However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, retrieval
- 检索关键词命中：context memory
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world editing, enabling persistent modifications to previously generated content during ongoing exploration. Our key insight is to treat the model's context memory as the editing interface. WorldShop projects overlapping memory observations into a unified panorama, applies the requested edit, and synchronizes the changes across the stored latent history. The updated memory then guides subsequent generations through the model's existing autoregressive retrieval mechanism, allowing edits to persist across camera motion and revisits. Without requiring additional training or architectural modifications, WorldShop supports object replacement, insertion, removal, and restyling guided by text or reference images. Experiments demonstrate substantial improvements over existing baselines, achieving 97.0% local and 99.0% global edit success, compared with 80.0% and 38.0% for the strongest baseline, respectively.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
