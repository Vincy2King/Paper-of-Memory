# Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.04967v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Mario Michael Krell, Ellen Ma, Sebastian Zuba, Marcus Yearwood
- Tags: agent, benchmark
- Categories: cs.LG, cs.CL, cs.IR
- URL: http://arxiv.org/abs/2612.04967v1

## One-Sentence Summary
Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory.

进一步看，论文的核心做法或实验重点可以概括为：Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：memory benchmark, memory benchmarks
- 来源分类信息：cs.LG, cs.CL, cs.IR

## Abstract Snapshot
Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pipeline that generates consumer memory benchmarks at scale from order histories, and we run it on the public Delivery Hero Recommendation Dataset (DHRD). Each question is drafted by an LLM constrained by up to five semantic axes (memory type, lookup type, verb, noun, situation). LLM judges then evaluate the question-answer pair against evidence in the consumer's order history. Questions deemed unsupported then become abstention questions to test for hallucination. A deterministic parser check with Stanza, an open-source NLP tool, confirms that each question matches the intent of its fixed semantic axes. Our pipeline makes question diversity measurable as variety (Vendi count over embeddings), coverage (over category pairs within semantic axes), and complexity (lookup type, and number and selection of constrained semantic axes). We find that without constraints from semantic axes, we observe diversity collapse in question-drafting which replicates in both a private cohort and DHRD. On the Stockholm cohort, a Vendi count over sentence embeddings finds 7.6 distinct questions per 40 exported free draws, against 12.2 to 14.8 for constrained questions. Our variety and coverage findings replicate across three LLM families (Claude Opus 5, GPT-5.6, and Gemini 3.5 Flash) and all three cities in DHRD. We release PantryBenchGen for teams to generate benchmarks from their own data, with the DHRD run and its Mem0 and Letta artifacts as a reference.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
