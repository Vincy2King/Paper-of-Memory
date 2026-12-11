# MemCtrl: Do users have control over their agent's memory?

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.16892v1
- Published: 2026-12-10
- Updated: 2026-12-10
- Authors: Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr, Reza Shokri
- Tags: agent, benchmark, conversation
- Categories: cs.CY, cs.AI, cs.CR
- URL: http://arxiv.org/abs/2612.16892v1

## One-Sentence Summary
As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance.

进一步看，论文的核心做法或实验重点可以概括为：This raises a fundamental question: do users actually have control over their agent's memory?

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark, conversation
- 检索关键词命中：agent memory
- 来源分类信息：cs.CY, cs.AI, cs.CR

## Abstract Snapshot
As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance. This raises a fundamental question: do users actually have control over their agent's memory? Prior work largely focuses on improving memory retention and personalization, implicitly assuming that everything should be memorized whenever capacity permits. We instead start from the premise that users may want some information forgotten while keeping other information in memory. We observe such behavior in the wild: in real-world user--ChatGPT conversations, users explicitly request that specific information be removed or disregarded, which we term Memory Control Instructions. Motivated by this observation, we introduce \textbf{MemCtrl}, a benchmark for evaluating memory control across three common settings: Incognito (do not store newly disclosed information), Forget (remove previously stored information), and Withhold (temporarily disregard stored information). We evaluate six state-of-the-art memory systems and two production chatbots (ChatGPT and Claude). No system reliably follows all three types of instructions: high utility consistently comes at the cost of low control, and even ChatGPT and Claude surface restricted information in 39.4\%--64.7\% of controlled cases on average. Through thorough analysis and targeted interventions, we trace these violations to failure modes at different levels and distill our findings into two design guidelines for faithful memory control.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
