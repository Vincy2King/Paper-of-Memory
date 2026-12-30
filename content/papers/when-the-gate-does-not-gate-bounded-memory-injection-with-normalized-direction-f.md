# When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.46477v1
- Published: 2026-12-29
- Updated: 2026-12-29
- Authors: Huawei Ji, Siting Wang, Yuanhao Sun, Lei Ren, Kun Zhan, Xie Yan, Yuhui Wan, Cheng Deng
- Tags: memory-augmented
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.46477v1

## One-Sentence Summary
Memory-dependent manipulation requires robots to act on visual cues that are no longer observable.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory-augmented` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Memory-dependent manipulation requires robots to act on visual cues that are no longer observable.

进一步看，论文的核心做法或实验重点可以概括为：Existing memory-augmented vision-language-action (VLA) models retrieve history from an external memory bank and add it to the current representation as a gated residual.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：memory-augmented
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.AI

## Abstract Snapshot
Memory-dependent manipulation requires robots to act on visual cues that are no longer observable. Existing memory-augmented vision-language-action (VLA) models retrieve history from an external memory bank and add it to the current representation as a gated residual. The gate is expected to control how strongly memory is injected. However, we show that this expectation often fails. Across common designs, the gate degenerates. It either saturates or collapses toward zero, losing its variation across inputs. Control over injection strength then shifts to the memory projection, which undermines the fusion of memory. We trace this to scale coupling between the gate and the projection. Because training constrains only their product, the gate value neither reflects nor bounds injection strength. We propose BIND-VLA, which decouples the direction and magnitude of the memory update. The projection is orthogonalized against the current representation and normalized, so it determines only the update direction. The gate sets the fraction of a fixed update budget. It thus becomes identifiable, and memory injection is explicitly bounded. BIND-VLA also compresses each past timestep into a single memory token and keeps history outside the backbone, leaving the input length unchanged. On nine MIKASA-Robo memory tasks, BIND-VLA reaches 38.4% average success, 6.0 points above dot-product gated fusion with the same architecture. Its gate no longer degenerates, with a coefficient of variation of about 50% compared with below 5% for the dot-product gate. Fixing it to its mean value lowers average success by 9.2 points. When trained on LIBERO, where history is rarely needed, the gate switches memory off, and BIND-VLA matches the memory-free policy at 92.4% versus 92.2%.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
