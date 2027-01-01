# CytoMemOmics: A Memory-Augmented Virtual Cell Agent for Multi-Omics Cytokine Perturbation Response Prediction

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.50396v1
- Published: 2026-12-31
- Updated: 2026-12-31
- Authors: Yuanpeng Gao, Chengpeng Hu, Calvin Yu-Chian Chen
- Tags: agent, context
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.50396v1

## One-Sentence Summary
Virtual cell models aim to predict how cells respond to perturbations.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Virtual cell models aim to predict how cells respond to perturbations.

进一步看，论文的核心做法或实验重点可以概括为：Cytokine perturbations activate receptor-mediated signaling pathways that regulate gene expression and downstream protein changes, which are important to immune responses and intercellular communication.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：memory augmented, memory retrieval, memory-augmented
- 来源分类信息：cs.LG

## Abstract Snapshot
Virtual cell models aim to predict how cells respond to perturbations. Cytokine perturbations activate receptor-mediated signaling pathways that regulate gene expression and downstream protein changes, which are important to immune responses and intercellular communication. Despite recent advances in predicting transcriptional responses, modeling how cytokine signals propagate and induce changes across modalities remains challenging. Here, we introduce CytoMemOmics, a memory-augmented virtual cell agent for multi-omics cytokine perturbation response prediction. Mechanism Memory captures shared signaling mechanisms from biological priors and adapts signal propagation to the cellular context. Experiment Memory retrieves and aggregates historical experimental responses across donors and perturbation conditions to guide response prediction. Building on a multimodal Transformer, CytoMemOmics jointly predicts perturbation responses in the transcriptome, surface proteome, and secretome. The agent selectively revises predictions using experimental evidence and can revisit Mechanism Memory based on feedback. Across seven datasets spanning three modalities, CytoMemOmics achieves competitive or superior performance. On Parse10M, CytoMemOmics achieves a Pearson delta correlation of 0.862, outperforming all evaluated baselines. Ablation studies further demonstrate the complementary contributions of the two memory modules.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
