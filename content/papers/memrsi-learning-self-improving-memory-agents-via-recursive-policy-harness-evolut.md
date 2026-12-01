# MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.36706v1
- Published: 2026-11-26
- Updated: 2026-11-26
- Authors: Litong Liu, Tianxin Wei, Yuanchen Bei, Sikai Cheng, Xuying Ning, Zihao Li, Zhining Liu, Jiaru Zou, Haonan Wang, Zhenrui Yue, Dongqi Fu, Jianhui Sun, Haixu Ma, Yao Zhang, Qifei Wang, Ruiyi Li, Serena Li, Xiangjun Fan, Bo Peng, Weiwei Li, Lizhu Zhang
- Tags: agent, benchmark, conversation, long-term
- Categories: cs.CL, cs.AI, cs.LG
- URL: http://arxiv.org/abs/2611.36706v1

## One-Sentence Summary
Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning...

进一步看，论文的核心做法或实验重点可以概括为：However, memory policy learning typically relies on a harness designed in advance.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, conversation, long-term
- 检索关键词命中：conversational memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.CL, cs.AI, cs.LG

## Abstract Snapshot
Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning memory management policies. However, memory policy learning typically relies on a harness designed in advance. As the policy improves, its remaining failure modes and learning needs change, while a fixed harness continues to organize interaction, feedback, and optimization according to its original design, which can limit further improvement. To address this challenge, this paper introduces MemRSI, a framework for learning self-improving personal memory agents through recursive policy-harness evolution. MemRSI builds a multimodal Memory Environment with a structured Memory Bank, validated operations, source evidence, and outcome feedback; initializes the manager through Memory Policy Learning with SFT and State-Conditioned GRPO (SC-GRPO); and applies Recursive Policy-Harness Evolution, in which the manager diagnoses its own failures, revises the harness, and keeps a revision only when further learning improves memory utility. On three main multimodal long-term conversational memory benchmarks, MemRSI raises the average judge score by 8.6 points over the strongest controlled baseline. A policy trained only on Mem-Gallery also improves over its untrained manager in all seven unseen evaluation settings without adaptation, by up to 11.3 points. The benefits hold across 4B, 9B, and 27B memory managers and extend to diverse answer models, including proprietary LLMs such as GPT and Claude.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
