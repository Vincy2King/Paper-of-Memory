# Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.10557v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Tao Yu, Deliang Wen, Ke Sun, Yu Wang
- Tags: agent, context, long-term, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.10557v1

## One-Sentence Summary
Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions.

进一步看，论文的核心做法或实验重点可以概括为：However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal changes.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, long-term, retrieval
- 检索关键词命中：long-term memory, memory augmented, memory retrieval, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions. However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal changes. Preference retrieval therefore needs to account for both historical evidence and the conditions under which a preference should guide the current response. This study examines how explicitly representing these conditions can improve contextual preference selection. We introduce a framework for contextual preference applicability built around four dimensions: setting, topic, target, and goal. The framework connects historical context mapping, current-context identification, and preference-use planning through a shared representation. It specifies how preferences can be applied, restricted, omitted, or resolved through clarification, providing an explicit interface between memory retrieval and response generation. We evaluate contextual preference selection on 756 CUPID instances using an adapted protocol, comparing raw memory, evidence-based preference retrieval, scene-guided preference retrieval, and raw memory augmented with current-context identification. Scene-guided retrieval achieves the highest precision and F1 among the four configurations: 60.24% and 56.78%, respectively, improving over raw memory by 20.62 and 7.59 percentage points. It also achieves the lowest cross-context mismatch rate, 3.97%, in LLM-based diagnostics. Current-context identification alone improves preference inference, while scene-guided selection provides a stronger gain in precision and F1. These results demonstrate the value of scene-guided preference selection for contextually relevant retrieval. The accompanying reduction in recall identifies a central design trade-off between contextual selectivity and preference coverage.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
