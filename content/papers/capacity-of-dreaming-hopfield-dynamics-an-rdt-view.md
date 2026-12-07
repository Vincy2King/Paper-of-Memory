# Capacity of dreaming Hopfield dynamics -- an RDT view

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.07754v1
- Published: 2026-12-04
- Updated: 2026-12-04
- Authors: Mihailo Stojnic
- Tags: retrieval
- Categories: stat.ML, cond-mat.dis-nn, cs.IT, cs.LG, math.PR
- URL: http://arxiv.org/abs/2612.07754v1

## One-Sentence Summary
In [29], Hopfield introduced auto-associative memories and famously predicted that the memory retrieval capacity -- the ratio of the number of reliably stored random binary...

## Introduction
这篇论文被纳入仓库，是因为它和 `retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：In [29], Hopfield introduced auto-associative memories and famously predicted that the memory retrieval capacity -- the ratio of the number of reliably stored random binary patterns, $m$, and their length, $n$,...

进一步看，论文的核心做法或实验重点可以概括为：In this paper, we consider dreaming Hopfield dynamics [3,20-23] controlled by a single parameter $t$ and designed to: (i) maintain/resemble Hebbian associative structure; and (ii) allow for an increase in capacity up...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：stat.ML, cond-mat.dis-nn, cs.IT, cs.LG

## Abstract Snapshot
In [29], Hopfield introduced auto-associative memories and famously predicted that the memory retrieval capacity -- the ratio of the number of reliably stored random binary patterns, $m$, and their length, $n$, $α=\lim_{n\rightarrow\infty}\frac{m}{n}\approx 0.14$. In this paper, we consider dreaming Hopfield dynamics [3,20-23] controlled by a single parameter $t$ and designed to: (i) maintain/resemble Hebbian associative structure; and (ii) allow for an increase in capacity up to the theoretical limit of $α=1$ while preserving excellent robustness properties. To precisely analyze this dreaming dynamics, we introduce a generic Random Duality Theory (RDT) framework and utilize its first lifting level to obtain capacity estimates (for any $t>0$) that closely follow those from [3,22,23] based on the replica symmetric (RS) ansatz. We supplement our theoretical RDT results with numerical simulations and observe remarkable agreement between the two for any $t$ and $n=4000$. Simulated key RDT parameters typically fall within a relative error of $\sim 10^{-5}$ from theoretical predictions. We particularly address two critical regimes: (\emph{i}) $t\rightarrow 0$ and (\emph{ii}) $t\rightarrow \infty$ (corresponding to the continuous absence/presence of dreaming). For $t\rightarrow 0$, numerical evaluations on the second lifting level give a capacity estimate of $α\approx 0.1382$, which precisely matches the results for plain Hopfield-Hebbian dynamics from [58,66]. Taking $t=200$ as a $t\rightarrow\infty$ emulation, we uncover that a probabilistic modification of the capacity exhibits a very sharp numerical phase transition around $α\approx 1.06$. This aligns closely with the first lifting level RDT estimate of $α\approx 1.0595$, suggesting that (at least for finite, reasonably small $n$) basins of attraction may still exist even for $α> 1$.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
