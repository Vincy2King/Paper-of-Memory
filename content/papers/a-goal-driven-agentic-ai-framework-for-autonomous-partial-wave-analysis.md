# A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.37520v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Benhou Xiang, Shuangshi Fang, Beijiang Liu
- Tags: agent
- Categories: cs.AI, hep-ex
- URL: http://arxiv.org/abs/2612.37520v1

## One-Sentence Summary
Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models...

进一步看，论文的核心做法或实验重点可以概括为：With increasing data statistics and model complexity, PWA becomes time-consuming and computationally demanding, posing a major challenge for conventional expert-driven analyses.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI, hep-ex

## Abstract Snapshot
Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models to data. With increasing data statistics and model complexity, PWA becomes time-consuming and computationally demanding, posing a major challenge for conventional expert-driven analyses. We present \texttt{Auto-PWA}, a goal-driven agentic AI framework in which a large language model (LLM) autonomously performs PWA through an iterative loop of model selection, fitting, and physics validation. A deterministic gate enforces the symmetries and conservation laws for each proposed model and supplies guidance from a knowledge base, while a persistent memory maintains the analysis status across successive rounds. In three blind truth level channels of increasing complexity, \texttt{Auto-PWA} reconstructs the correct partial wave models from an empty configuration without human intervention. A controlled comparison shows that both the knowledge base guidance and the memory contribute to reliable autonomous model selection. \texttt{Auto-PWA} thus bridges the capability gap between a general-purpose LLM and the specialised task of PWA, providing an approach to accelerating data analyses.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
