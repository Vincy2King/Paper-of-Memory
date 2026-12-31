# Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.47747v1
- Published: 2026-12-30
- Updated: 2026-12-30
- Authors: Zakaria Elghazzali, Kenneth Eaton
- Tags: agent
- Categories: cs.AI, cs.MA
- URL: http://arxiv.org/abs/2612.47747v1

## One-Sentence Summary
Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or...

进一步看，论文的核心做法或实验重点可以概括为：We show, both theoretically and on a deployed MAS, that this is the wrong axis.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.AI, cs.MA

## Abstract Snapshot
Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or by treating the spread of their resistance levels as a risk signal. We show, both theoretically and on a deployed MAS, that this is the wrong axis. We model a MAS as a weighted contact graph where each agent's resistance to adopting false information induces a susceptibility-weighted transmission matrix and cast propagation risk as an epidemic threshold on that graph. First-order spectral perturbation theory shows that the location of a highly susceptible agent relative to the graph's Perron eigenvector, rather than the variance of the resistance distribution, determines the direction and magnitude of the threshold shift. We verify this theoretically by exhaustively enumerating all potential resistance level placements. At a fixed mean resistance, changing the placement impacts the epidemic threshold by up to 4x more than changing the variance does. We then show that this is not merely an artifact of modeling the system. A chain-propagation diagnostic on a real deployed MAS confirms that a false fact injected at one agent measurably crosses agent boundaries, and aggregate measurements on the same live system match the model's central prediction. In the regime the theory identifies as the "live cell," local agent memory and high resistance heterogeneity, variance alone is a near-null predictor of cascade size (R2 = 0.01), while placement-aware spectral exposure predicts it well (pseudo-R2 = 0.93). Lastly, we connect these results to guarding and monitoring to show that importance-weighted, placement-aware guard selection is not degree centrality in disguise, and under a fixed evaluation budget, placement-aware monitoring lowers cascade-miss rate at every budget tested.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
