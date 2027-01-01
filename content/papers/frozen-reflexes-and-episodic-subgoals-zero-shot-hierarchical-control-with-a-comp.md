# Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.49238v1
- Published: 2026-12-30
- Updated: 2026-12-30
- Authors: Olivier Sagit
- Tags: agent, episodic
- Categories: cs.LG, cs.NE, cs.RO
- URL: http://arxiv.org/abs/2612.49238v1

## One-Sentence Summary
Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer?

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, episodic` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer?

进一步看，论文的核心做法或实验重点可以概括为：We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation rules and no test-time weight updates, and find that its reference...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, episodic
- 检索关键词命中：episodic memory
- 来源分类信息：cs.LG, cs.NE, cs.RO

## Abstract Snapshot
Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer? We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation rules and no test-time weight updates, and find that its reference controller never needs the predictor at control time. A reward-free world model pairs a patch encoder with a gated local predictor (60,680 weights on RGB images). A simplified anticipatory classifier system (ACS2-ego) learns 27 to 35 readable egocentric rules by trial and error in a small empty room, then freezes them. An episodic graph assigns adjacent subgoals to these frozen reflexes and triggers a generic interaction primitive without object labels. On five fresh seeds, evaluated with success criteria fixed in advance, the agent solves 100% of test episodes on all eight non-FourRooms tasks and reaches 64.0% (symbolic) and 66.8% (RGB) on FourRooms, whereas a PPO baseline and a frozen LeJEPA (SIGReg) + PPO baseline trained on the same empty room remain at 0.0% on all DoorKey and Unlock tasks. The only active neural module is the 7,760-weight RGB encoder. Ablations show that a one-step predictor prior degrades control, whereas a softly localised egocentric state removes classifier fragility. Accurate latent prediction and effective control are therefore distinct properties: on safe worlds without costly contact, frozen reflexes and episodic memory suffice, and prediction should matter in risky worlds or imagined rollouts. Full-grid observations, grid-specific engineering and non-matched baseline budgets define the scope of these results.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
