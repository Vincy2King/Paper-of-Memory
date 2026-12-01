# Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.36759v1
- Published: 2026-11-27
- Updated: 2026-11-27
- Authors: Konstantinos Barmpas, Na Lee, Yannis Panagakis, Nikolaos Laskaris, Shibeshih Mitiku Belachew, Dimitrios A. Adamos, Stefanos Zafeiriou
- Tags: benchmark
- Categories: cs.LG, cs.AI, cs.HC
- URL: http://arxiv.org/abs/2611.36759v1

## One-Sentence Summary
Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring...

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring approaches are often costly and typically used...

进一步看，论文的核心做法或实验重点可以概括为：Electroencephalography (EEG) offers a low-cost, non-invasive and portable alternative, but substantial inter-subject variability has limited its potential as a practical screening tool.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark
- 检索关键词命中：working memory
- 来源分类信息：cs.LG, cs.AI, cs.HC

## Abstract Snapshot
Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring approaches are often costly and typically used only after clinical symptoms appear. Electroencephalography (EEG) offers a low-cost, non-invasive and portable alternative, but substantial inter-subject variability has limited its potential as a practical screening tool. EEG foundation models (EEG-FMs), pre-trained on large-scale unlabeled datasets, offer the prospect of learning representations that generalize across individuals. However, their effectiveness on AD-related tasks remains largely unexplored. In this work, we benchmark six state-of-the-art EEG-FMs against a deep learning model trained from scratch. Using a minimal preprocessing pipeline and subject-independent cross-validation, we evaluate model performance across four levels of difficulty: basic brain states (eyes open/closed), AD detection (classification between AD and control), AD-relevant cognitive task dynamics (executive function, attention and short-term/working memory) and subtle pre-symptomatic genetic risk associated with the ApoE-ε4 allele. We consider both full fine-tuning and head-only settings. Several EEG-FMs recover brain states and working-memory load, demonstrating strong transferability. Several models also retain these representations under head-only training. In contrast, prediction of genetic risk remains at chance level across all evaluated models. These findings establish that EEG-FMs can capture AD-relevant functional and pathological signals across unseen individuals and support their further evaluation as scalable biomarkers of AD diagnosis and disease progression in early-stage AD trials.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
