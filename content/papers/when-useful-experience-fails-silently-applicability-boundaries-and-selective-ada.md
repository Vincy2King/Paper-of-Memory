# When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.38409v1
- Published: 2026-12-23
- Updated: 2026-12-23
- Authors: Yunhao Liang, Li Meng, Shiwen Ni
- Tags: agent
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.38409v1

## One-Sentence Summary
External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments.

进一步看，论文的核心做法或实验重点可以概括为：Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause, column coverage rule, or API argument contract shifts while neighboring rules stay...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL

## Abstract Snapshot
External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments. Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause, column coverage rule, or API argument contract shifts while neighboring rules stay valid. Across five controlled local drift panels spanning policy manuals (RuleArena-Tax, RuleArena-Airline-v2), SQL exploration (CLBench), and stateful enterprise APIs ($Δτ$-Bench) alongside four model families, we trace how a calibrated memory card becomes a silent liability. Reusing an unmodified card drops accuracy on changed targets to 0/48 on both RuleArena panels while suppressing manual checks, and yields plausible responses that corrupt persisted backend state in $Δτ$-Bench; unscoped edits swing to the opposite extreme, collapsing unaffected sibling and multi-clause slices to 0/36. Probing boundary discovery and automated updates exposes two core failure modes: coarse warnings either go ignored or waste hundreds of reads under unbroken memory compliance, while automated revisions from single episodes collapse into delta patches that drop stable clauses. Clause-bound triggers, coverage evidence, attributed feedback, complete scoped updates, and cards pairing explicit preconditions with concrete call signatures isolate drift cleanly across substrates and model scales.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
