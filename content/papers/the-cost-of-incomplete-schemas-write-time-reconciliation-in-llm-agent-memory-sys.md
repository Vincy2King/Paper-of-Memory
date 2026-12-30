# The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.46553v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Abhishek Chauhan, Jawid Baktash
- Tags: agent
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.46553v1

## One-Sentence Summary
Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key.

进一步看，论文的核心做法或实验重点可以概括为：This rule is only as good as its keys.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key. This rule is only as good as its keys. We study what a declared schema must provide to make it safe, using Vayl, an open-source memory layer whose rule and schema can be varied independently. With a scripted extractor, the rule removes all stale values left by unlinked updates (200/200 tracks), but fails when names drift and deletes valid items from undeclared lists (600/800). With three real extractors (Claude Haiku 5.5, Claude Sonnet 5.6, Qwen3.5-9B; 22,266 calls; protocol fixed before runs), declaring slots by name alone is worse than declaring nothing for lists: lost valid items rise from 6.1% to 16.7%, 0.6% to 38.3%, and 31.7% to 82.2%. Adding aliases and marking list slots reduces loss to 0%, 0%, and 1.7%. On 200 real changing facts from StaleBench results are mixed. Naming slots loses more current values for two models but slightly fewer for the third, mostly because Claude models hold unmarked contradictions for review. Declaring every slot a list keeps nearly all ended values active for the two models that adopt declared names, and changes little for the third. Letting the newer plain statement win, a rule chosen on these facts and tested on 200 new ones, cuts missed current values from 47% to 3% where a fact has one (Haiku, nothing declared). A schema must therefore state multiplicity, not only names, and the extractor must adopt it. An early pilot comparison with Mem0 and Graphiti is in the appendix.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
