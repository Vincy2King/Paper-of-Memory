# Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.18117v1
- Published: 2026-12-11
- Updated: 2026-12-11
- Authors: Chenyu Wang, Junkai Chen, Zhongkai Xue, Zhetao Guo, Shu Wu
- Tags: agent, benchmark, context, conversation, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.18117v1

## One-Sentence Summary
Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, context, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context.

进一步看，论文的核心做法或实验重点可以概括为：They rarely distribute multimodal evidence across sessions occurring at different times, and their broad task categories make it difficult to evaluate specific memory abilities.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, context, conversation, long-term, retrieval
- 检索关键词命中：agent memory, memory benchmark, memory benchmarks
- 来源分类信息：cs.AI

## Abstract Snapshot
Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context. They rarely distribute multimodal evidence across sessions occurring at different times, and their broad task categories make it difficult to evaluate specific memory abilities. We introduce Beyond Recall, a fine-grained benchmark for long-term agent memory containing 1,865 unique images, 85 multi-page PDF documents, and 314 videos. We organize the benchmark into 11 tasks across three dimensions: retrieval, reasoning, and management. Its questions require task-relevant multimodal evidence, reducing the chance of answering them from text alone. We construct the benchmark through a human-in-the-loop pipeline. Human experts create evidence, distractors, questions, and answers from real-world multimodal materials, while language models summarize topics and adapt context from open-source datasets into multi-session conversations. Human reviewers then check the resulting examples for evidence grounding, consistency, ambiguity, and answer leakage. Beyond Recall contains 1,163 long-term conversation trajectories, 1,269 question-answer pairs, and 23,775 timestamped sessions. We evaluate agent-memory frameworks, retrieval-augmented pipelines, and full-context baselines under a unified protocol. Performance varies greatly across memory abilities, and no single method performs best on all tasks. Across the evaluated retrieval and memory systems, complete evidence access averages 70.0%, yet average answer accuracy on these cases is only 40.7%. Together with our error analysis, this gap shows that current systems still struggle to use multimodal evidence effectively and combine information across sessions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
