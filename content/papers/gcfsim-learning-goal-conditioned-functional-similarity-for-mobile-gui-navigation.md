# GCFSim: Learning Goal-Conditioned Functional Similarity for Mobile GUI Navigation

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.28910v1
- Published: 2026-12-17
- Updated: 2026-12-17
- Authors: Seyed Mehdi Ayyoubzadeh, Yang Wang, Yuanhao Yu
- Tags: agent, retrieval
- Categories: cs.LG, cs.AI, cs.CV
- URL: http://arxiv.org/abs/2612.28910v1

## One-Sentence Summary
GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains...

## Introduction
这篇论文被纳入仓库，是因为它和 `agent, retrieval` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains challenging.

进一步看，论文的核心做法或实验重点可以概括为：Exploring the application offline, storing application-specific knowledge, and retrieving relevant experience during navigation offers a promising solution, raising a key question: which previously observed screen...

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：agent, retrieval
- 检索关键词命中：memory retrieval
- 来源分类信息：cs.LG, cs.AI, cs.CV

## Abstract Snapshot
GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains challenging. Exploring the application offline, storing application-specific knowledge, and retrieving relevant experience during navigation offers a promising solution, raising a key question: which previously observed screen should the agent retrieve next? We show that neither visual similarity nor goal progress alone suffices. Visually distinct screens may support equivalent useful actions for a task, whereas states at equal distance from the goal may require different next actions. We formulate application-memory retrieval as goal-conditioned graph localization: given the current screenshot and user goal, retrieve an explored graph state that guides the agent's next decision. For each goal, states are grouped by the optimal actions they support and the goal-directed continuations those actions reach. These functional relationships supervise \(\textbf{GCFSim},\) a lightweight goal-conditioned visual--language representation \(z_θ(S,g)\). Although graph structure builds training supervision for a target application, inference computes retrieval scores solely from the current screenshot and goal, without graph traversal or extra VLM calls. We evaluate GCFSim on a new cross-platform corpus spanning 49 Android and HarmonyOS apps (7,903 UI states, 39,154 transitions, and 36,351 generated intents), with code and data to be released publicly. Functional supervision outperforms visual similarity, shortest-path distance, and goal-conditioned value or Q representations, demonstrating that effective retrieval depends on whether states share the same functional role rather than visual resemblance or equal goal progress.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
