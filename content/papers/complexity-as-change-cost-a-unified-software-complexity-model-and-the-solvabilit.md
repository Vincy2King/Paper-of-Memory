# Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.00752v1
- Published: 2026-12-01
- Updated: 2026-12-01
- Authors: Yun Wang
- Tags: agent, benchmark
- Categories: cs.AI, cs.SE
- URL: http://arxiv.org/abs/2612.00752v1

## One-Sentence Summary
Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller,...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph.

进一步看，论文的核心做法或实验重点可以概括为：Practice picked the most computable, which fails where gates need it; AI coding agents make it a daily decision: what to hand to an agent.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, benchmark
- 检索关键词命中：working memory
- 来源分类信息：cs.AI, cs.SE

## Abstract Snapshot
Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need it; AI coding agents make it a daily decision: what to hand to an agent. We define complexity as the expected cost of a typical change, relative to a change distribution, a partitioning, and an executor profile: an additive scalar - locate, model, write, verify, ripple. The Brooks essential/accidental dichotomy becomes operational - essential complexity is the infimum of change cost over all feasible partitions. Layering, the modular monolith, microservices, and DDD become special cases of one constrained graph-partitioning problem; aggregate boundaries turn verification from a product into a sum; changes are graded by the design surface they touch (code, schema, data pipeline), each paying in a different component. Agent solvability reduces to three hard constraints; back-inference from public benchmarks calibrates per-step reliability $p$ from 0.83 (2025) to 0.965 (2026), making the measured SWE-bench staircase the arithmetic of $R = p^n$. Whether a feature lands scattered across modules is predicted by change count and author concentration (cross-validated AUC 0.62; leave-one-repo-out 0.63); frozen coefficients transfer cold to unseen microservice and data-warehouse systems (0.586, 0.67), and an ex-ante guardrail replicated alarm precision on three systems (lift 1.88/1.87). The dispersion-to-defect link was null under three instruments; guardrails are therefore qualified as change-organization risk predictors. Directions and orderings extrapolate; magnitudes do not. Eight falsifiable predictions and an executable governance protocol close the paper.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
