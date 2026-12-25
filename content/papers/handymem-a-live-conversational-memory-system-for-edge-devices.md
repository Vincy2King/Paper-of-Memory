# HandyMem: A Live Conversational Memory System for Edge Devices

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.39825v1
- Published: 2026-12-23
- Updated: 2026-12-23
- Authors: Jiayi Chen, Guiling Wang
- Tags: benchmark, conversation
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.39825v1

## One-Sentence Summary
AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark, conversation` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use.

进一步看，论文的核心做法或实验重点可以概括为：Most memory systems write that memory with a language model as the conversation unfolds, and on a phone that writer shares one chip and one battery with the model that answers.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark, conversation
- 检索关键词命中：conversational memory
- 来源分类信息：cs.CL

## Abstract Snapshot
AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use. Most memory systems write that memory with a language model as the conversation unfolds, and on a phone that writer shares one chip and one battery with the model that answers. We present HandyMem, an on-device memory with no LLM calls on its write path: it stores raw turns, resolves relative dates with rules, reranks retrieved turns with a cross-encoder, and answers with one call of a 1.7B reader. It runs end to end on an Android phone, an iPhone and a Raspberry Pi 5. It is far cheaper than memory written by a local LLM and, at a small reader with full evidence, not shown to be less accurate. A new turn is searchable moments after it arrives, even while the phone is answering, and storing a session costs a few joules, a fraction of what three published LLM writers cost on the same phone. On LoCoMo and a held-out benchmark, HandyMem outperforms at least nine of eleven local configurations of published systems, and still most even when they get its date resolver, a key component.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
