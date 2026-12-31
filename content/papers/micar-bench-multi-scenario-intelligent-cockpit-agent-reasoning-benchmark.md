# MICAR-bench: Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.48363v1
- Published: 2026-12-30
- Updated: 2026-12-30
- Authors: Xingqun Li, Can Gao, Yongqing Wang, Gang Wang, Li Liu, Ze Yan, Biqing Huang
- Tags: agent, benchmark, long-term
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.48363v1

## One-Sentence Summary
In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation.

进一步看，论文的核心做法或实验重点可以概括为：They must choose among tools with similar functions, respect safety constraints as vehicle conditions change, and use dialogue and long-term memory to fill in missing details.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, long-term
- 检索关键词命中：long-term memory, persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation. They must choose among tools with similar functions, respect safety constraints as vehicle conditions change, and use dialogue and long-term memory to fill in missing details. We introduce MICAR-bench (Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark), a benchmark of 1,000 Chinese-language tasks grounded in five fictional user profiles, life-event timelines, and 300 simulated trips. Its simulator provides a searchable catalog of 500 logical vehicle tools, dynamic vehicle states, persistent memory, and connected services. A unified protocol supports repeated evaluation and trace analysis across agent architectures. We evaluate eight language models and two agent architectures in 45,000 task runs. Reliable execution across repeated runs remains challenging. The best-performing configuration succeeds in all five runs on 75.2% of tasks. With NaiveAgent, Qwen3.8-27B completes 87.8% of tasks at least once in five runs, compared with 11.4% for Qwen3.5-4B (Pass@5). In a controlled test of simple vehicle-control tasks, Qwen3.5-4B echoed earlier replies when dialogue was retained, claiming completion without acting in no-fault histories and reporting the available target tool as busy after earlier failure reports. MICAR-bench provides a testbed for measuring execution reliability and diagnosing failures in in-car agents. We plan to release the task dataset and simulator source code.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
