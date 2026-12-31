# SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.47959v1
- Published: 2026-12-30
- Updated: 2026-12-30
- Authors: Zhizhuo Yin, Yuyang Wang, Pan Hui
- Tags: agent, context, conversation, long-term, retrieval
- Categories: cs.CL, cs.IR
- URL: http://arxiv.org/abs/2612.47959v1

## One-Sentence Summary
Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history.

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history.

进一步看，论文的核心做法或实验重点可以概括为：However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, conversation, long-term, retrieval
- 检索关键词命中：agent memory, long-term memory
- 来源分类信息：cs.CL, cs.IR

## Abstract Snapshot
Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations between neighboring turns. Existing methods generally extract high-quality structural information with large language models (LLMs) at high cost, whereas efficient alternatives based on dense similarity or keywords miss much indirect evidence. To address this problem, we propose SparseMem, which builds semantic and structural memory from shared learned sparse representations without LLM calls. It encodes each turn as sparsely weighted semantic units that support semantic matching and expose structure: shared units capture long-range relations, while complementary units in neighboring turns capture local relations. Associative retrieval and local contextual matching exploit these relations to recover indirect evidence, which is organized within the budget. Experiments demonstrate that SparseMem outperforms state-of-the-art memory methods on LoCoMo and BEAM 100K, with average relative gains of 9.4\% in evidence recall and 5.3\% in answer quality. It also performs comparably to them on LongMemEval. Meanwhile, it builds memory 150 to 3,600 times faster than LLM-based methods.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
