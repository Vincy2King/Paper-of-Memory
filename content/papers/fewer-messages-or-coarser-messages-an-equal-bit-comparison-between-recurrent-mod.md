# Fewer Messages or Coarser Messages? An Equal-Bit Comparison Between Recurrent Modules

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05825v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Xuanyu Yang, Tong Guo
- Tags: memory
- Categories: cs.LG, eess.SP
- URL: http://arxiv.org/abs/2612.05825v1

## One-Sentence Summary
When a network is split into modules, the link between them can cost more than the computation inside them.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：When a network is split into modules, the link between them can cost more than the computation inside them.

进一步看，论文的核心做法或实验重点可以概括为：We study how a message between two recurrent modules should be sent under a fixed bit budget.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：working memory
- 来源分类信息：cs.LG, eess.SP

## Abstract Snapshot
When a network is split into modules, the link between them can cost more than the computation inside them. We study how a message between two recurrent modules should be sent under a fixed bit budget. In two-module networks trained on a working-memory task, one module, the sender, passes its output to the other, the receiver, on every frame. We compare three ways of spending one sixteenth of the full-precision payload: every frame at 2 bits; every other frame at 4 bits, at times fixed in advance; and 4-bit messages sent only when the quantized message has changed by more than a threshold. Predictions and decision rules were time-stamped before any of these conditions was run on the 530 evaluation models. With the best threshold per model, sending on change at 4 bits was more accurate than uniform 2 bits in 372 of the 375 models in which both reached the budget, and more accurate than fixed-time 4-bit sending in 368 of 375, so the gain is not explained by keeping 4 bits. The cost of a low-precision link depended on the division of labor: under uniform 2 bits, networks whose answer depends on the receiver lost far more accuracy than networks whose answer depends on the sender, in all three architectures. Three limits are reported. The scheme did not reach the budget in 155 models, mostly LSTMs, so 345 of the 375 comparable models are GRUs. In a post hoc analysis with one threshold per group fixed in advance, 203 of the 368 GRUs kept the budget and all 203 beat both comparators (medians 37.0 and 59.6 points); over all 530 models the scheme beat uniform 2 bits in 206, with no advantage in FBK-LSTMs and no comparable LSTM. And an earlier registered idea, that transmission times are set by task events and not by signal change, was not supported. Sending on change is not new; the contributions are the equal-bit comparisons, the link to the division of labor, and the registered tests.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
