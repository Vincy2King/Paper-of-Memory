# Memory and Sample Complexity of Learning Parities and Boolean Polynomials

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.42478v1
- Published: 2026-12-26
- Updated: 2026-12-26
- Authors: Saman Farhat, Farzad Didehvar
- Tags: working memory
- Categories: cs.CC, cs.LG
- URL: http://arxiv.org/abs/2612.42478v1

## One-Sentence Summary
How many examples does a learner need with just enough memory to store the answer?

## Introduction
这篇论文被纳入仓库，是因为它和 `working memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：How many examples does a learner need with just enough memory to store the answer?

进一步看，论文的核心做法或实验重点可以概括为：We consider parities and multilinear polynomials modulo two on $n$ bits.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：working memory
- 检索关键词命中：working memory
- 来源分类信息：cs.CC, cs.LG

## Abstract Snapshot
How many examples does a learner need with just enough memory to store the answer? We consider parities and multilinear polynomials modulo two on $n$ bits. The target and inputs are drawn independently and uniformly. Each label is flipped independently with probability $p<1/2$. The learner makes one pass, knows the sample index and computes freely, retaining only $b$ bits between examples. A parity sums an unknown subset of the input bits modulo two. Earlier work showed that learning parity with subquadratic memory requires exponentially many examples. We determine the leading exponent for $n\le b=o(n^2)$. For each fixed $0<κ<1$, we give an explicit $c(κ)>0$ such that recovery from $2^{κn}$ examples is exponentially unlikely whenever $b\le cn^2$ for fixed $0\le c<c(κ)$. Yet with $n$ bits and $2^n$ examples, a learner that does not know $p$ succeeds with probability tending to one for each fixed $p$. For polynomials, the $D$ unknown coefficients correspond to all monomials of fixed degree $r\ge2$ and any prescribed lower-degree terms. For $D\le b=o(nD)$ and a known fixed bound $p\le p_0<1/2$, the minimum sample count for recovery with probability at least $2/3$ has base-two logarithm $n-Θ_{r,p_0}(b^{1/(r+1)})$. To achieve this saving with just $D$ bits, the learner uses unfilled coefficient positions as working memory. With error-free labels, we ask how many times a learner can halve a candidate list while maintaining a fixed probability of including the target. In both problems we identify regimes where storing selected equations achieves the optimal number of halvings to leading order.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
