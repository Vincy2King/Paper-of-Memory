# StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40377v2
- Published: 2026-11-30
- Updated: 2026-12-07
- Authors: Ahmed Elshabrawy, Masao Utiyama, Alham Fikri Aji
- Tags: working memory
- Categories: cs.CL
- URL: http://arxiv.org/abs/2611.40377v2

## One-Sentence Summary
Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem...

## Introduction
这篇论文被纳入仓库，是因为它和 `working memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem is deeper than anything seen in training.

进一步看，论文的核心做法或实验重点可以概括为：We introduce StepJEPA, which makes one logical step the unit of latent reasoning.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：working memory
- 检索关键词命中：working memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem is deeper than anything seen in training. We introduce StepJEPA, which makes one logical step the unit of latent reasoning. A single causal transformer trained with a Joint-Embedding Predictive Architecture (JEPA) objective predicts the next step in representation space, adds one latent step per logical step, halts when done, and can decode any step back to text, with under 1% extra parameters. Trained from scratch, a StepJEPA with 19M non-embedding parameters learns deductive proofs (ProntoQA) to 98.6% across five seeds, while CoT and every latent baseline stay at chance. On arithmetic problems deeper than any seen in training, its lead grows with scale: with a 1B Llama-3.2 backbone, it beats CoT by 25.0 points without writing a single reasoning token. Removing only the JEPA loss erases these gains, and probing each step shows that predicting transitions in representation space preserves the intermediate values the model must carry from step to step. StepJEPA is the strongest matched latent reasoner in almost every setting we test and needs 3.2x fewer forward passes than CoT, which keeps an edge on natural-language word problems that we trace to the limited working memory of a compact latent state. Taken together, the results indicate the potential for adaptive latent thinking as a paradigm shift in how language models learn to reason.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
