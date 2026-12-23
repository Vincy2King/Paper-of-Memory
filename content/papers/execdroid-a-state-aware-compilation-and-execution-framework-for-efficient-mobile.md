# ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.36465v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Jianning Zhang, Shengyuan Ye, LieKang Zeng, Xu Chen
- Tags: agent, retrieval
- Categories: cs.AI, cs.HC
- URL: http://arxiv.org/abs/2612.36465v1

## One-Sentence Summary
Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks.

进一步看，论文的核心做法或实验重点可以概括为：However, existing agents predominantly follow the ReAct-based paradigm, repeatedly invoking MLLMs for perception, reasoning, and action generation, incurring substantial latency and token consumption.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI, cs.HC

## Abstract Snapshot
Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks. However, existing agents predominantly follow the ReAct-based paradigm, repeatedly invoking MLLMs for perception, reasoning, and action generation, incurring substantial latency and token consumption. Memory-augmented approaches reuse interaction trajectories but still require step-by-step MLLM reasoning. Reusable procedure-based approaches reduce reasoning overhead but often offer limited execution flexibility or require additional model involvement. We propose ExecDroid, a device-cloud collaborative framework that compiles interaction trajectories into reusable Agentic Execution Programs (AEPs) for efficient mobile automation. AEPs encode executable GUI logic with structured control flows, parameters, and state constraints, enabling state-aware closed-loop on-device execution without repeated online MLLM reasoning. Execution feedback drives failure correction and AEP recompilation for continual evolution. Experiments on AndroidWorld demonstrate competitive task success rates, with AEP reuse reducing latency by over 83% and token consumption by over 99% compared with the ReAct-based DroidRun. ExecDroid also maintains an 81.3% success rate using a 2B model for AEP retrieval and instantiation.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
