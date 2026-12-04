# ABot-World-0.5: Reliable Physical Intelligence via Scaling

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.05986v1
- Published: 2026-12-03
- Updated: 2026-12-03
- Authors: Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang, Yunpeng Zhang, Xue Zheng, Wenlin Liu, Yun Wang, Junfeng Ni, Mingju Gao, Hongyu Pan, Yilun Chen, Zhongxu Sun, Yandan Yang, Fei Yu, Zengye Ge, Mingchao Sun, Yu Liu, Yongchang Zhang, Zhicheng Liu, Zhe Gao, Tingbing Xu, Jiacheng Sui, Junnan Lai, Nianfei Fan, Shufeng Liu, Yuan Liu, Fei Lu, Mu Xu, Ning Guo
- Tags: agent, context, long-term
- Categories: cs.CV, cs.AI
- URL: http://arxiv.org/abs/2612.05986v1

## One-Sentence Summary
The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene...

进一步看，论文的核心做法或实验重点可以概括为：We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CV, cs.AI

## Abstract Snapshot
The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity into consistent behavior. At 1.2M, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with 37.5% less data. Sustaining this scaling requires a closed-loop stack across data, training, and live interaction: PhysTracer curates temporally annotated causal events, EventAlign binds local prompts to audiovisual latents across shared context, and physics-guided recursive self-improvement turns rollout failures into targeted training data. At inference, few-step causal distillation and FantasyDecoder stream Halo at 720p and 24 FPS with synchronized audio, while FantasyEvo refines offline prompt harnesses for single-pass live steering. Together, these advances chart a full-stack path toward Reliable Physical Intelligence in worlds where users can anticipate the effects of every action.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
