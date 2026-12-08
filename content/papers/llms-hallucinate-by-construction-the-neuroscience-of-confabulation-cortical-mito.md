# LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.11563v1
- Published: 2026-12-07
- Updated: 2026-12-07
- Authors: Frederick von Rönge
- Tags: memory
- Categories: cs.LG
- URL: http://arxiv.org/abs/2612.11563v1

## One-Sentence Summary
Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization.

进一步看，论文的核心做法或实验重点可以概括为：In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：memory reasoning
- 来源分类信息：cs.LG

## Abstract Snapshot
Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry. Curbing it requires pre-readout resonance and surround gating, surgical division into two asymmetric hemispheres, and offline chimeric dreams. Across 33 multi-seed ($n=3$) 4,000-step WSD runs (11 arms, 34M params) and 7 baselines in a 512-token, 10-session world with zero [IDK] token, LayerNorm erases the 21% to 48% radial norm deficit on unseen entities (post-LN 0.995 to 0.999) despite $99.96 \pm 0.04$% to $100.00 \pm 0.00$% Kanerva recall, inflating noise $1.29\times$ to $1.92\times$ and driving $69.4 \pm 10.0$% median false confidence ($85.8 \pm 1.7$% stolen attributes). Weight-space orthogonalization (Muon NS-5) is the spectral dual: flattening singular spectra $3.0\times$ to $5.5\times$ lifts $34\times 34$ math (7.06% to 9.09%) while inflating $1 - \mathrm{AUROC}_{\mathrm{unk}}$ by $2.5\times$ to $3.4\times$. Surgical Cortical Mitosis cleaves a parent into $M=2$ asymmetric lobes (PKM left lobe on $16\times 24$D Kanerva cells; GeGLU/$\mathrm{ReLU}^2$ right lobe on a $4\times 96$D lens learning negative Mexican-Hat surround in 21/21 runs, $\tanh(γ_{\mathrm{hol}}) = -0.511$ to $-0.584$) under PMAX-2026 + PMIN and Strange Dreams, beating 8-expert ApexMoE 3-for-3 on $34\times 34$ math ($9.09 \pm 1.38$% vs. $7.28 \pm 1.16$%), cutting collision-perplexity SD $14.6\times$ ($11.67 \pm 0.45$), preventing $436\times$ to $802\times$ JEPA collapse, and reproducing callosal disconnection cliffs.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
