# WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.16954v1
- Published: 2026-12-10
- Updated: 2026-12-10
- Authors: Wuyang Zhang, Xiaoning Yu, Jiahui Huang, Qi Wang, Hongwei Zhao, Lei Liu, Bin Li
- Tags: agent, context, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.16954v1

## One-Sentence Summary
Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions.

进一步看，论文的核心做法或实验重点可以概括为：The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.AI

## Abstract Snapshot
Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within predefined workflows, limiting autonomous control over the fusion process. To address this limitation, we introduce WindSage, an agentic framework that leverages multiple forecasting models as tool experts and formulates their fusion as a sequential decision-making task. WindSage adopts a two-stage learning approach grounded in numerical forecast supervision, without external teacher-generated decision demonstrations. The first stage establishes foundational tool-use capabilities by teaching a large language model to assign hourly fusion weights from historical power, meteorological information, and expert forecasts. The second stage iteratively refines the policy using the agent's own execution outcomes, learning autonomous fusion decisions that integrate state awareness, historical memory retrieval, and candidate review. Experiments across six wind power stations show that WindSage achieves average MAE and RMSE reductions of 6.66% and 5.40% relative to the best single expert, and 5.79% and 4.88% relative to the best agentic baseline, respectively. WindSage also achieves lower inference latency and peak GPU memory usage than all evaluated agentic baselines.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
