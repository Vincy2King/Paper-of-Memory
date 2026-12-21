# What a recurrent neural population must preserve to remember

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.10343v2
- Published: 2026-12-07
- Updated: 2026-12-18
- Authors: Daison Darlan, Adeyinka Adedigba, Rammohan Mallipeddi
- Tags: working memory
- Categories: cs.NE, cs.LG
- URL: http://arxiv.org/abs/2612.10343v2

## One-Sentence Summary
Working memory persists while the neural activity that carries it changes.

## Introduction
这篇论文被纳入仓库，是因为它和 `working memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Working memory persists while the neural activity that carries it changes.

进一步看，论文的核心做法或实验重点可以概括为：What must that activity preserve for recall?

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：working memory
- 检索关键词命中：working memory
- 来源分类信息：cs.NE, cs.LG

## Abstract Snapshot
Working memory persists while the neural activity that carries it changes. What must that activity preserve for recall? Using recurrent neural networks, we compared observational measures of population activity before and after training with the effects of directly perturbing the trained networks. Cue identity was decodable even before training. As recall improved with training, measured noise correlations weakened, while trial-specific population activity predicted subsequent activity both before and after training. Recombining components of the population state across trials involving the same item preserved recall, whereas replacing the population state with one representing another item changed the report. Perturbations of equal magnitude impaired recall more when directed toward another item's population state than when applied in random directions. In a continuous memory task, tangential displacements with lengths corresponding to a 10-degree change in the represented angle shifted the reported angle by 9.9 degrees. Orthogonal displacements of equal length shifted it by only 1.9 degrees in both leaky rate-based and gated recurrent networks. Yet the estimated relaxation time in directions transverse to the representation was ten times longer in gated networks. These findings distinguish the changes in population activity that recall can tolerate from the dynamical mechanisms that support such tolerance. Robust recall need not require restoration of the original activity pattern.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
