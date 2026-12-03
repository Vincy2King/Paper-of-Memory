# T4CT: Learning to Act from Test-Time Associative Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.40505v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Youngju Na, Sangmin Lee, Taegeun Yang, Taeyeon Kim, Sebin Lee, Jumin Lee, Yoonki Cho, Sung-Eui Yoon
- Tags: memory-augmented
- Categories: cs.RO, cs.AI, cs.CV
- URL: http://arxiv.org/abs/2611.40505v1

## One-Sentence Summary
Vision-language-action policies can retain past cues yet fail to use them when selecting actions.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory-augmented` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Vision-language-action policies can retain past cues yet fail to use them when selecting actions.

进一步看，论文的核心做法或实验重点可以概括为：Our analysis identifies one source of this gap: partially noised training actions can reveal the intended choice during flow-matching training, reducing the incentive to learn how action selection depends on memory.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：memory-augmented
- 检索关键词命中：memory augmented, memory-augmented, retrieval memory
- 来源分类信息：cs.RO, cs.AI, cs.CV

## Abstract Snapshot
Vision-language-action policies can retain past cues yet fail to use them when selecting actions. Our analysis identifies one source of this gap: partially noised training actions can reveal the intended choice during flow-matching training, reducing the incentive to learn how action selection depends on memory. We propose T4CT, which trains test-time associative memory through an action readout and uses this readout to initialize flow generation. An action readout predicts a chunk from the current observation and retrieved memory without access to the noised training action. Our analysis demonstrates that direct readout supervision drives cue-guided action selection, while initializing the flow from the readout pairs that choice with continuous refinement to improve over starting from a Gaussian source. Across MIKASA-Robo-VLA and RMBench, T4CT achieves competitive or higher average success than prior memory-augmented baselines, and we further evaluate it on real-world non-Markovian manipulation tasks.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
