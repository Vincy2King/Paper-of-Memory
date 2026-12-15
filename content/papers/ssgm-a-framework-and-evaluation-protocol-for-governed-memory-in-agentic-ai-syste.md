# SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.20681v1
- Published: 2026-12-13
- Updated: 2026-12-13
- Authors: Chingkwun Lam, Jiaxin Li, KoPang, Lingfei Zhang, Zhao Kuo
- Tags: agent, retrieval
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.20681v1

## One-Sentence Summary
Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair.

进一步看，论文的核心做法或实验重点可以概括为：We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair. The protocol evaluates structured governance, raw-to-record induction, provenance stress and benign long-memory utility separately. With trusted structured control fields, SSGM achieves 0% observed risky-write acceptance and leakage success across three stratified 500-scenario LME-Gov resamples, while preserving 99.63--100.00% benign-write acceptance. In the representative Qwen3.5-9B setting, a memory-utility proxy on LongMemEval decreases by 0.10 percentage points relative to write-through, while a separate LoCoMo QA evaluation yields near-baseline answer F1. Raw LME-Gov identifies errors in recovering keys and provenance as the main observed source of unsafe admission. These results support auditable governance of persistent memory under explicit trust assumptions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
