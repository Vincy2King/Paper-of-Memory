# Optimal Sample Complexity for Streaming Entropy Estimation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.32352v1
- Published: 2026-12-19
- Updated: 2026-12-19
- Authors: Zicheng Lyu, Zengfeng Huang
- Tags: working memory
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.32352v1

## One-Sentence Summary
We study streaming estimation of Shannon entropy from independent samples on a known $k$-symbol alphabet.

## Introduction
这篇论文被纳入仓库，是因为它和 `working memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：We study streaming estimation of Shannon entropy from independent samples on a known $k$-symbol alphabet.

进一步看，论文的核心做法或实验重点可以概括为：At fixed small error $\varepsilon$, previous estimators used $O_\varepsilon(k)$ samples and $O(\log(k/\varepsilon))$ bits (Acharya et al., 2019, and Aliakbarpour et al., 2022).

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：working memory
- 检索关键词命中：working memory
- 来源分类信息：cs.LG

## Abstract Snapshot
We study streaming estimation of Shannon entropy from independent samples on a known $k$-symbol alphabet. At fixed small error $\varepsilon$, previous estimators used $O_\varepsilon(k)$ samples and $O(\log(k/\varepsilon))$ bits (Acharya et al., 2019, and Aliakbarpour et al., 2022). With $S\ge C_0\log(k/\varepsilon)$ bits of working memory, the optimal sample complexity for additive error $\varepsilon$ and success probability at least $2/3$ is $Θ(\frac{(1+\log k)^2+k/(S+1)}{\varepsilon^2}+\frac{k}{\varepsilon[1+\log\min\{S+1,k\}]})$. Here $k\ge2$, $0<\varepsilon\le1/48$, and the constants are absolute. At fixed small $\varepsilon$, the sharp rate with logarithmic memory is $Θ_\varepsilon(k/\log\log k)$, disproving the linear lower bound conjectured by Aliakbarpour et al. (2022). Attaining the unrestricted rate $Θ_\varepsilon(k/\log k)$ (Valiant and Valiant, 2011, and Wu and Yang, 2016) requires polynomially many bits, answering a question of Acharya et al. (2019). Our estimator extrapolates from counts of distinct symbols in short prefixes to estimate the contribution of rare symbols. For the rare-symbol lower bound, we match moments to make short streams identical in law and bound the information an $S$-bit state can retain over longer streams.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
