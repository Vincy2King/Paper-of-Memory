# ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.32866v1
- Published: 2026-12-20
- Updated: 2026-12-20
- Authors: Lngel Kyo
- Tags: persistent memory
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.32866v1

## One-Sentence Summary
Most 4-bit AdamW optimizers shrink optimizer states from 8.0 to 1.00 or 0.51 B/p yet keep a 4.0 B/p FP32 master copy, stalling persistent memory near 4.51-5.52 B/p.

## Introduction
这篇论文被纳入仓库，是因为它和 `persistent memory` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Most 4-bit AdamW optimizers shrink optimizer states from 8.0 to 1.00 or 0.51 B/p yet keep a 4.0 B/p FP32 master copy, stalling persistent memory near 4.51-5.52 B/p.

进一步看，论文的核心做法或实验重点可以概括为：We present ZipSRAdamW (v0.1.0, Triton v3.1, Schema v2), a pure Python and Triton optimizer that deletes the FP32 master copy on dense 2D blocks while keeping full elementwise second moments, running on CUDA...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：persistent memory
- 检索关键词命中：persistent memory
- 来源分类信息：cs.LG

## Abstract Snapshot
Most 4-bit AdamW optimizers shrink optimizer states from 8.0 to 1.00 or 0.51 B/p yet keep a 4.0 B/p FP32 master copy, stalling persistent memory near 4.51-5.52 B/p. We present ZipSRAdamW (v0.1.0, Triton v3.1, Schema v2), a pure Python and Triton optimizer that deletes the FP32 master copy on dense 2D blocks while keeping full elementwise second moments, running on CUDA (SM75/SM80/SM120) and ROCm 6.4 with zero C++ build extensions. Emb32/LN32 retains sparse embeddings and 1D norms in FP32 and applies unbiased BF16 stochastic rounding (SR) to 2D weights, yielding 3.10-3.70 B/p persistent storage (1.06 B/p block-128 NF4/Dyn4 state; 3.10 B/p at 6.74B). Algebraic zero-division preconditioner-space Dyn4 SR with L1-cached codebooks and Philox-7 RNG achieves 0 mismatches over 100,000 elements and 0 register spills; dot-segment 2D-only Cautious masking protects untied lm_head layers. On RTX PRO 6000 Blackwell (SM120), opt.step() beats fused FP32 AdamW across 124M-3.48B (1.65x-2.68x) and torchao 4-bit by 4.73x-14.3x up to 6.74B (fused AdamW OOMs 96 GB); A100 SM80 reaches 1.43x (1.42B) and 1.44x (3.48B). In 24 GB VRAM, 3.48B runs in auto_bypass (17.80 GiB reserved; 14.29 GiB A100 / 14.52 GiB SM120 step-in-backward) and 6.74B runs via CPUOffloadZipSR plus step-in-backward (16.76 GiB alloc, 17.791 GiB reserved, 8.07 GB pinned host). A zero-confounder SM120 2x2 ablation isolates Cautious-2D gains of -0.0732 nat (124M) and -0.1259 nat (774M); ZipSR is 4.16x faster than torchao+Emb32 and 15.94x faster than nubank ZIP-SR at 774M. On RX 7800 XT ROCm 6.4, legacy v2 beats fused AdamW (1.365x/1.361x) while OSS v3.1 measures 0.779x/0.825x (Wave64 Philox-7). A single-seed Qwen2.5-1.5B RLVR check fits in 10.68 GiB reserved (0 nonfinite). Code: https://github.com/a2o-labs/zipsr-adamw

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
