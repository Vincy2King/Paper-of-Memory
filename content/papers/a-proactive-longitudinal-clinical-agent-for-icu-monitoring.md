# A Proactive Longitudinal Clinical Agent for ICU Monitoring

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.37906v1
- Published: 2026-11-27
- Updated: 2026-11-27
- Authors: Qian Yang, Pengcheng Qiu, Qiaoyu Zheng, Kai Wang, Shanhua Tang, Yue Qiu, Weidi Xie, Ya Zhang, Chaoyi Wu
- Tags: agent, context
- Categories: cs.AI
- URL: http://arxiv.org/abs/2611.37906v1

## One-Sentence Summary
Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, context` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating...

进一步看，论文的核心做法或实验重点可以概括为：We developed ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, context
- 检索关键词命中：persistent memory
- 来源分类信息：cs.AI

## Abstract Snapshot
Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models. It is a multi-agent system with chronological clinical memory that coordinates ICU-specific tools and draws on clinical guidelines to support proactive monitoring and free-text interaction with clinicians. In time-gated replay evaluation with 317.5 patient-days (7,742 hourly decision points) from MIMIC-IV, eICU-CRD and NWICU, ICUGuardian achieved the highest F1 for intervention anticipation and deterioration detection among rule-based, machine-learning and five single-agent LLM baselines. Compared with the GPT-5.5 single-agent baseline with basic memory support, Qwen3.5-based ICUGuardian increased intervention recall from 54.1% to 78.7% with 43.9% fewer alerts and reduced question-answering hard failures from 16.9% to 7.6%, alongside consistent improvements over the same-backbone Qwen3.5 baseline. In source-blinded manual review, ICU physicians judged 82.6% of alert times appropriate, typically hours before treatment, and in interactive use rated 93.7% of answers usable and 97.6% free of safety concerns. These results support language-model agents with persistent memory as clinician-supervised assistants for ICU monitoring.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
