# InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.44183v1
- Published: 2026-12-28
- Updated: 2026-12-28
- Authors: Suozhao Ji, Baodong Wu, Yuxuan Wu, Zehao Wang, Lei Xia, Zhenhua Zhu, Boxun Li, Guohao Dai, Yu Wang
- Tags: agent, long-term, retrieval
- Categories: cs.AI, cs.CL, cs.CV
- URL: http://arxiv.org/abs/2612.44183v1

## One-Sentence Summary
LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier, that a later question...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, long-term, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier, that a later question depends on.

进一步看，论文的核心做法或实验重点可以概括为：Delivering the right evidence is the bottleneck.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, long-term, retrieval
- 检索关键词命中：long-term memory
- 来源分类信息：cs.AI, cs.CL, cs.CV

## Abstract Snapshot
LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier, that a later question depends on. Delivering the right evidence is the bottleneck. A fixed evidence budget can fill with near-duplicate frames of the right session before the image a question names is reached, and a delivered image may be too small for the asked detail to be read. We present InfiniSense, a long-term multimodal memory that treats stored images as addressable evidence. Its delivery is calibrated: retrieval keys index images without being delivered, each image is charged 1,024 tokens, and two of the twelve image slots are reserved for reranked session images. During evidence assembly, two subagents act as pointers: a Locator resolves each item a question names to at most one stored image and appends the ones not yet delivered, and a Zoomer boxes the region that holds the needed detail, to which the system appends an enlarged crop of the original pixels. Both return only identifiers from a candidate set they were shown or boxes on delivered images, so every addition is checkable against the stored pixels. With one answering model and judge for every system, InfiniSense reaches 89.0 exact match and 79.8 judged accuracy on MemEye, 7.5 and 7.2 points above the best of eight baselines, holds first place under a second model backbone (91.3 and 78.6), and reaches 89.7 on Mem-Gallery.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
