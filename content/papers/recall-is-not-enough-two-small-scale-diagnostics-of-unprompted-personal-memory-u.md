# Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.33143v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: HuangSheng Gan
- Tags: context, long-term
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.33143v1

## One-Sentence Summary
Assistants with long-term memory keep facts about a user in the context window or in the weights.

## Introduction
这篇论文被纳入仓库，是因为它和 `context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Assistants with long-term memory keep facts about a user in the context window or in the weights.

进一步看，论文的核心做法或实验重点可以概括为：We ask whether a stored fact is used when a later request depends on it only through commonsense and the user does not mention it, such as a tree-nut allergy and a later request for a macaron recipe.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
Assistants with long-term memory keep facts about a user in the context window or in the weights. We ask whether a stored fact is used when a later request depends on it only through commonsense and the user does not mention it, such as a tree-nut allergy and a later request for a macaron recipe. Measuring this requires separating memory use from generic advice and from the mere effect of added context. We propose two inexpensive controls, a counterfactual non-owner condition and length-matched non-personal filler, and apply them in two small studies on InMind under pre-specified decision rules. In both memory forms we tested, the fact is recalled when asked directly, and the failures arise when it must be brought up and applied unprompted. Per-user LoRA adapters trained on direct questions about the fact recall it 94% of the time but apply it in a personalized way only 6% of the time, against 73% with the fact in context. Their training data never show the fact being applied, so part of this gap may come from how they were trained rather than from storing the fact in the weights. With memories in context, adding other users' facts lowers application, but on the primary model length-matched non-personal text lowers it at least as much, so the drop cannot be attributed to personal memories competing. Tagging the relevant memory does not restore reliable use, since most remaining failures mention the fact but miss its implication. Memories also surface in most answers to unrelated requests. Claims about memory use and memory interference should be checked against both controls.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
