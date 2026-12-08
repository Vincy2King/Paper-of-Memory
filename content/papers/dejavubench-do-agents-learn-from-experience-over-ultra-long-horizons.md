# DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.10884v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Dongyang Fan, Alex Gronskiy, JP Vasseur, Besmira Nushi
- Tags: agent, benchmark, context
- Categories: cs.LG, cs.AI
- URL: http://arxiv.org/abs/2612.10884v1

## One-Sentence Summary
We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing,...

进一步看，论文的核心做法或实验重点可以概括为：We evaluate two forms of experience transfer: $\textbf{continual learning}$ across streams of related tasks that process 6--35M new tokens per run (far exceeding a 1M-token context window), with mid-stream policy...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context
- 检索关键词命中：agent memory
- 来源分类信息：cs.LG, cs.AI

## Abstract Snapshot
We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms of experience transfer: $\textbf{continual learning}$ across streams of related tasks that process 6--35M new tokens per run (far exceeding a 1M-token context window), with mid-stream policy changes and irrelevant interruptions; and $\textbf{self-improvement}$ through repeated attempts at the same task. We compare in-context learning against external memory systems across nine frontier and open-weight models. Our findings are sobering. $\textbf{The memory mechanisms that we evaluated are unreliable for long-running task streams}$: success rates vary widely across seeds, as differences in retained lessons lead to persistent performance gaps across runs. External memory reduces exploration cost but does not consistently improve task success. And $\textbf{memory-based self-improvement is not guaranteed}$: retaining experience does not consistently outperform independent sampling, and its benefits depend on model capability and on the detail and frequency of verifier feedback.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
