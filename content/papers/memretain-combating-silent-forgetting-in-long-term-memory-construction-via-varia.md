# MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.30181v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Leikun Liang, Guoshuai Wang, Yushan Han, Xingsheng He, Qifang Zhao, Xiaoxiao Xu, Lin Qu
- Tags: long-term
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.30181v1

## One-Sentence Summary
Reinforcement learning (RL) has become an increasingly common paradigm for training LLM memory builders that compress multi-session dialogues into external memory.

## Introduction
这篇论文被纳入仓库，是因为它和 `long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Reinforcement learning (RL) has become an increasingly common paradigm for training LLM memory builders that compress multi-session dialogues into external memory.

进一步看，论文的核心做法或实验重点可以概括为：Yet existing rewards leave retention under-supervised: terminal rewards re-test old facts only once at the end, while dense session-level rewards certify only that newly written content is answerable now.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Reinforcement learning (RL) has become an increasingly common paradigm for training LLM memory builders that compress multi-session dialogues into external memory. Yet existing rewards leave retention under-supervised: terminal rewards re-test old facts only once at the end, while dense session-level rewards certify only that newly written content is answerable now. Later memory maintenance can therefore render previously answerable questions unanswerable without these rewards noticing---a failure mode we formalize as silent forgetting and measure with a longitudinal protocol separating never-acquired, stably retained, and silently forgotten outcomes, plus the normalized Memory Retention Length (nMRL). We propose MemRetain, which replays historical questions against the current memory as a retention reward. Uniform replay already reduces forgetting, yet a training-side diagnosis shows that it squanders most of its budget: ${\sim}75\%$ of replay groups score identically across rollouts and carry no retention signal. Variance-Prioritized Replay (VPR) therefore allocates the budget to questions whose cross-rollout answer variance predicts informative GRPO gradients. On LoCoMo, LongMemEval, and PerLTQA, MemRetain reduces the silent-forgetting (SilF) rate by 1.69, 1.33, and 0.61 points over the MemBuilder baseline (RL without replay), while improving end-of-dialogue accuracy and nMRL on all three.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
