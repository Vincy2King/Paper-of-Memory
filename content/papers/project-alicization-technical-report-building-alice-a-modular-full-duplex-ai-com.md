# Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28911v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Project Alicization Team, Xiangxiang Ji, Chang Zeng, Xuan Shi, Junqing Ma, Chuanbo Hua, Xuehao Yang, Jun Liu, Xiaolong Lin
- Tags: agent, long-term
- Categories: cs.SD, cs.AI, cs.CL
- URL: http://arxiv.org/abs/2612.28911v1

## One-Sentence Summary
Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use.

进一步看，论文的核心做法或实验重点可以概括为：Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.SD, cs.AI, cs.CL

## Abstract Snapshot
Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP). On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), and live dialogue (4.212/5, official Gemini-2.5-Flash judge), with 0.589 s p50 first audio on answered turns. With thinking on, it scores 96.4% on Big-Bench Audio. Swapping in the DeepSeek API for one submitted trial averages 83.4% across domains on all 278 $τ$-Voice v1 tasks. Offline, adding a Qwen3-Omni-30B-A3B-Instruct branch (ALICE-Omni) averages 74.3% across MMAU, MMAR, and MMSU and reaches 52.2% on AudioMC. ALICE Memory Fast runs on CPU with zero online LLM calls (26.5 ms p50), reaching 77.08% on LoCoMo10 with GPT-4o-mini and 81.23% with GPT-4.1-mini. In live trials, ALICE passes all 40 proactive cases compared with 45.0% for a matched ablation. ALICE TTS raises trilingual emotion2vec+ accuracy from 5.0-17.9% to 68.1-82.1% and lifts Chinese and English CV3-Eval Omni emotion accuracy by 12.7 and 8.7 pp, keeping untagged cloning similarity within 0.005 of stock. The Apache-2.0 runtime is on GitHub (https://github.com/kkcc-1/Alicization) and non-commercial speech weights are on Hugging Face (https://huggingface.co/kkcc-x/Alice-Live).

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
