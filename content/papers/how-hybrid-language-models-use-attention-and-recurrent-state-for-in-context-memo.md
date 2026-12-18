# How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28608v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Kirill Dubovikov, Martin Takáč, Salem Lahlou
- Tags: context, retrieval
- Categories: cs.CL, cs.LG
- URL: http://arxiv.org/abs/2612.28608v1

## One-Sentence Summary
Hybrid language models pair a few softmax-attention layers (reading a full KV cache) with many linear-attention layers that keep a fixed-size recurrent state and, in several...

## Introduction
这篇论文被纳入仓库，是因为它和 `context, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Hybrid language models pair a few softmax-attention layers (reading a full KV cache) with many linear-attention layers that keep a fixed-size recurrent state and, in several architectures, a short causal convolution...

进一步看，论文的核心做法或实验重点可以概括为：Prior cache-level interventions suggest that attention supports exact retrieval while the recurrent state carries global properties such as output language.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context, retrieval
- 检索关键词命中：context memory
- 来源分类信息：cs.CL, cs.LG

## Abstract Snapshot
Hybrid language models pair a few softmax-attention layers (reading a full KV cache) with many linear-attention layers that keep a fixed-size recurrent state and, in several architectures, a short causal convolution buffer (the conv window). Prior cache-level interventions suggest that attention supports exact retrieval while the recurrent state carries global properties such as output language. We revisit this split by intervening on the KV cache, recurrent state, and conv window separately, in (i) five controlled 1.3B research series with 0-8 of 24 softmax layers and (ii) open-weight 3:1 hybrids from the Qwen3.5/3.6/3.8 and Olmo-Hybrid families (4B-35B). In the 1.3B series, we mask direct attention to the relevant fact and measure how much patching the recurrent state from a donor context changes the answer margin, net of a random control and normalized by the pure linear-attention model. Across all five series, this effect falls below 0.5 after two softmax layers and to 0.05-0.15 with eight. In the two series probed in detail, the answer stays linearly decodable from the summed linear-attention outputs, but its effect on the margin and logits shrinks roughly tenfold: the signal is weakened relative to the residual stream, not erased. In 4B-35B open-weight hybrids, the interventions show a consistent split: attention supports exact copying (facts and formatting), while the recurrent components steer global behavior such as language and style. Common ablations can mislead: zeroing both recurrent buffers degrades behaviors that patches from real contexts preserve, and norm-matched random noise is a sensitivity diagnostic, not a neutral baseline. In 8K-30K-token contexts, rebuilding the recurrent state from only the final 5% of the prompt makes some models lose the instructed output language.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
