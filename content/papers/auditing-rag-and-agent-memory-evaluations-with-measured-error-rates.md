# Auditing RAG and Agent-Memory Evaluations with Measured Error Rates

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.43880v1
- Published: 2026-12-27
- Updated: 2026-12-27
- Authors: Jason McInerney
- Tags: agent, retrieval
- Categories: cs.CL, cs.IR, cs.LG
- URL: http://arxiv.org/abs/2612.43880v1

## One-Sentence Summary
The accuracy reported for a retrieval-augmented generation or agent-memory system can mislead when its questions are answerable without retrieval, when its judge or answer key...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：The accuracy reported for a retrieval-augmented generation or agent-memory system can mislead when its questions are answerable without retrieval, when its judge or answer key grades incorrectly, or when the...

进一步看，论文的核心做法或实验重点可以概括为：ProvGauge is an open-source audit that tests for each of these on a team's own questions, corpus, and logs: Regime measures accuracy without documents, Grader Audit compares a panel of judges and checks the answer...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：agent memory
- 来源分类信息：cs.CL, cs.IR, cs.LG

## Abstract Snapshot
The accuracy reported for a retrieval-augmented generation or agent-memory system can mislead when its questions are answerable without retrieval, when its judge or answer key grades incorrectly, or when the comparison gives competing systems different token budgets. ProvGauge is an open-source audit that tests for each of these on a team's own questions, corpus, and logs: Regime measures accuracy without documents, Grader Audit compares a panel of judges and checks the answer key, and Lift compares the system with flat retrieval at equal tokens. We measured each diagnostic's error rates on cases with known answers. For planted differences from -10 to +15 points, when Lift declared one system more accurate, it was the correct one; with 200 questions it detected a 10-point gain in 97% to 100% of replicates, and falsely found equivalence in 0.5%. The answer-key auditor flagged all 30 keys with planted errors, but half or more of its flags on real keys were false, so a person must review them. An audit of Mem0 on 400 LoCoMo questions shows how much these choices matter. At equal evidence tokens, Mem0's memories were 14 to 16 points more accurate than flat retrieval; once the baselines also received the tokens that Mem0 spent building its memory, flat retrieval was 6 to 7 points more accurate. With every question removed whose key our review or an independent audit of LoCoMo found wrong, flat retrieval still led by 5.2 points, short of significance under the majority grades. A strict judge, applied to every system alike, cut Mem0's lead by about half, and on the first 120 questions it left the comparison unresolved. Who grades can change the size of a reported difference, and which tokens count can reverse its direction. ProvGauge reports these effects with measured error rates, so a team can judge whether the added complexity of a retrieval or memory architecture improves accuracy.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
