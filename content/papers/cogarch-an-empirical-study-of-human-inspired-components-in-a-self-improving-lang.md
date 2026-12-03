# CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.02741v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Arnav Gupta
- Tags: agent, benchmark, episodic
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.02741v1

## One-Sentence Summary
Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others.

进一步看，论文的核心做法或实验重点可以概括为：We build CogArch (Cognitive Architecture), a team made up of one small language model whose design draws on how people solve problems.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others. We build CogArch (Cognitive Architecture), a team made up of one small language model whose design draws on how people solve problems. People often look at a problem in several ways (logically, creatively, or emotionally) and draw on memories of similar problems. CogArch therefore runs one model (Qwen2.5-1.5B-Instruct) as four persona-prompted specialists and a coordinator that learns which of their answers to submit, with an episodic memory of past problems. The team is retrained on whether its answers were correct after every 100 practice problems. In 21 preregistered runs, we remove one component at a time and compare the team on eight benchmarks with majority voting, multi-agent debate, and mixture-of-agents. We find that the specialists together often hold a correct answer that a single specialist misses, and the coordinator learns to select it more often than majority voting. Without memory, the range of problems that at least one specialist solves does not narrow during training, and the trained team improves over its untrained version on all eight benchmarks. It also has a higher average than the multi-call baselines, a lead that comes from code. Personas add little to the range of answers and lower the accuracy of most specialists. Contrary to our expectation, episodic memory lowers accuracy on questions where a similar past problem is recalled, while other questions are unaffected. Overall, our findings suggest that learning to select among several answers helps a language model improve from its own outcomes, while recalling raw past problems can lower its accuracy.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
