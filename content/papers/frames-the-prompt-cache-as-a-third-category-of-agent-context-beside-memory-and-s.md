# Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.25352v1
- Published: 2026-12-15
- Updated: 2026-12-15
- Authors: Bing Dai, Junlin Liu
- Tags: agent, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.25352v1

## One-Sentence Summary
Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023;...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025).

进一步看，论文的核心做法或实验重点可以概括为：Both decide what enters the prompt, but neither governs what the prompt costs.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：context memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025). Both decide what enters the prompt, but neither governs what the prompt costs. For long-running agents, input cost is dominated by the provider's prompt cache. Across 206,753 model calls and 14,022 sessions recorded in a single developer's production workspace on an agent harness for coding and productivity work between July and November 2026, 89.9% of prompt tokens were served from cache. Cache writes were only 9.3% of prompt tokens, yet they accounted for 54-68% of input spend. A hit-rate dashboard reports such an agent as healthy while most of its input budget goes to rewrites. We propose Frames as a third category of agent context. A Frame is a named, versioned, byte-stable prompt prefix paired with a sharing and lifetime policy, a per-call cost and reset ledger, and a replay evaluation that prices policy changes on recorded traffic before deployment. Like a skill, a Frame is a declarative file (FRAME.md) owned and versioned by the user.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
