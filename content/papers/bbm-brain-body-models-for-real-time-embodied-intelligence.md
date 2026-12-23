# BBM: Brain-Body Models for Real-Time Embodied Intelligence

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.36600v1
- Published: 2026-12-22
- Updated: 2026-12-22
- Authors: Haoran Lv, Yongchang Yu, Manqin Wang, Chengjin Ni
- Tags: memory
- Categories: cs.AI
- URL: http://arxiv.org/abs/2612.36600v1

## One-Sentence Summary
Autoregressive language models condition on a fixed input per turn and define no distribution over whether to act at a given moment.

## Introduction
这篇论文被纳入仓库，是因为它和 `memory research` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Autoregressive language models condition on a fixed input per turn and define no distribution over whether to act at a given moment.

进一步看，论文的核心做法或实验重点可以概括为：End-to-end embodied models couple cognition and motor control: action-space changes may require retraining, and running the full model on every observation slows response.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 检索关键词命中：retrieval memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Autoregressive language models condition on a fixed input per turn and define no distribution over whether to act at a given moment. End-to-end embodied models couple cognition and motor control: action-space changes may require retraining, and running the full model on every observation slows response. We address both by organizing computation and learning by physical time scales: semantic decisions span sub-second to tens of seconds across devices, motor control needs millisecond, mechanism-specific feedback, and each receives learning signals at a different rate. We introduce the Brain-Body Model (BBM), separating a cloud brain from edge bodies across a single timestamped, full-duplex event stream. Its main loop, the cerebellum, is a clock-driven decoder reading the active window and retrieved memories each tick to model a distribution over action sets: the empty set means silence, deferring to slow reasoning is a symbol in the same output space, and outcomes return asynchronously as events. The cerebrum (slow reasoning) and hippocampus (memory) share the same parameters. Bodies close control loops locally and learn continually during execution, leaving the brain unchanged as bodies attach, swap, or become skilled. Initialized from a 35B-class multimodal language model, our reference implementation realizes part of BBM (implemented and design parts are marked). With only the cerebellum at 1 tick/s, all 420 silent ticks of 450 yield legal action sets within one period at 0.6 s median latency (the 30 deferral ticks are illegal without the slow path). Connected to an event-level simulated phone and a simulated arm, one brain completes 30/30 trials each of mid-flight stopping and pre-attachment instructions; alone, a body raises new-scene grasp success from 64.6% to 99.7% in 144 executions.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
