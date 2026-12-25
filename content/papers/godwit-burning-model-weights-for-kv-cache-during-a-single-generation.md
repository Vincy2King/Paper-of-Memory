# Godwit: Burning Model Weights for KV Cache During a Single Generation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.40182v1
- Published: 2026-12-24
- Updated: 2026-12-24
- Authors: Hossein Jamali, Frederick C. Harris
- Tags: context
- Categories: cs.LG, cs.CL
- URL: http://arxiv.org/abs/2612.40182v1

## One-Sentence Summary
A language model that holds its weights fixed has a hard horizon: once the weights $W$ and the growing key-value (KV) cache fill the device memory $M$, generation stops.

## Introduction
这篇论文被纳入仓库，是因为它和 `context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A language model that holds its weights fixed has a hard horizon: once the weights $W$ and the growing key-value (KV) cache fill the device memory $M$, generation stops.

进一步看，论文的核心做法或实验重点可以概括为：We study Godwit Endurance Inference (GEI), in which a model with nested sub-configurations burns its own weights during a single generation, downward only, and hands the freed memory to the KV cache.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：context
- 检索关键词命中：context memory
- 来源分类信息：cs.LG, cs.CL

## Abstract Snapshot
A language model that holds its weights fixed has a hard horizon: once the weights $W$ and the growing key-value (KV) cache fill the device memory $M$, generation stops. We study Godwit Endurance Inference (GEI), in which a model with nested sub-configurations burns its own weights during a single generation, downward only, and hands the freed memory to the KV cache. We formulate the problem as finite-horizon control under the constraint $W(c_t)+K_t \le M$ with irreversible burning, solved by a dynamic-programming burn schedule, and measure the three conditions the method depends on. When burning can help: the context memory a task accumulates must be comparable to the burnable weight budget; on current trained-nesting checkpoints this holds under batched serving rather than for a single sequence. What a framework must provide: each burn level must be one allocation shared with no kept weight, and the cache must grow without recopying. Whether the cache survives a switch: on Gemma 3n E4B, a small configuration reading a cache written by its large parent shows a measurable distribution shift but no detected accuracy cost, from a 184-token to a 16k-token foreign cache, mid-answer and, in a pre-registered worst case, from the first token. Burning extends the horizon as its arithmetic says: by exactly the predicted 36,864 tokens on Qwen3-8B at batch 1, and, on the trained-nesting Gemma 3n E4B at batch 16 in a pre-registered run, by 19,455 tokens per sequence, within one token of the registered prediction. Four analyses were pre-specified before their data existed. At equal memory, burning outperforms KV-cache eviction once the prompt is several times the eviction budget: on 4k-token prompts GEI solves 62% of problems against 36% for SnapKV and 0% for StreamingLLM, and on 16k-token prompts 40% against 6% and 0%.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
