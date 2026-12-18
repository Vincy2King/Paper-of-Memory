# WeLA: Everything as Evidence for Local Personal Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28175v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Zhiqiang Yuan, Jinzhe Liu, Liwei Yang, Yang Liu, Qiwei Yan, Zhongyan Hou, Yu Qiu, Xudong Yan, Peixiang Luo, Jiapei Zhang, Ying Deng, Jie Zhou, Jinchao Zhang
- Tags: agent, context, long-term, retrieval
- Categories: cs.AI, cs.CL, cs.IR, cs.SE
- URL: http://arxiv.org/abs/2612.28175v1

## One-Sentence Summary
Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-...

进一步看，论文的核心做法或实验重点可以概括为：Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, long-term, retrieval
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.AI, cs.CL, cs.IR, cs.SE

## Abstract Snapshot
Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints remains underexplored. We propose WeLA, an evidence-grounded on-device agent for personal world understanding, formulated as a Verifiable Evidence Bottleneck: under a bounded active context, the agent must expose sufficient evidence for current reasoning while preserving complete task evidence for later verification and recovery. WeLA combines WeLA-H, an evidence runtime that registers observations in an addressable evidence ledger and uses a built-in evidence-role classifier on the shared backbone to inform evidence admission, activation, recycling, and recovery, with WeLA-R, an outcome-gated trajectory reward where answer quality sets the ceiling and citation and retrieval quality determine retained credit, trained alongside a separate classification loss for the evidence-role classifier. We further construct WeTrace, a synthetic personal-world dataset of 238 personal worlds, 657K life events, 785K records across five sources, and 38K closed-evidence tasks, 66% requiring multiple sources. Under limited context budgets, WeLA-H achieves the highest Macro Evidence F1 among competing context-management harnesses; on evaluated backbone models, WeLA delivers an average relative improvement of 26.8% across six metrics covering answer quality and evidence grounding. The data and models will be available after internal approval.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
