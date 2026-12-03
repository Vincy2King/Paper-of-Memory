# MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation

- Source: arXiv
- Venue: N/A
- Paper ID: 2611.41642v1
- Published: 2026-11-30
- Updated: 2026-11-30
- Authors: Georgii Volovikov, Dair Nurtayev, Egor Cherepanov, Aleksandr I. Panov, Alexey K. Kovalev
- Tags: benchmark
- Categories: cs.RO, cs.AI, cs.LG
- URL: http://arxiv.org/abs/2611.41642v1

## One-Sentence Summary
A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another.

## Introduction
这篇论文被纳入仓库，是因为它和 `benchmark` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another.

进一步看，论文的核心做法或实验重点可以概括为：Many vision-language-action (VLA) policies use only the current observation, and evaluations of memory-augmented VLAs have focused largely on tabletop manipulation.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：benchmark
- 检索关键词命中：memory augmented, memory-augmented
- 来源分类信息：cs.RO, cs.AI, cs.LG

## Abstract Snapshot
A household robot moving between work areas often needs to remember what it saw in one place to decide what to do in another. Many vision-language-action (VLA) policies use only the current observation, and evaluations of memory-augmented VLAs have focused largely on tabletop manipulation. We introduce MIKASA-Robo-MMM (Memory in Mobile Manipulation), a benchmark that tests whether a robot can use an earlier observation to guide a later action as it moves through a simulated kitchen. In one task, for example, the robot must remember which of four drawers it closed so it can reopen the same one after putting an apple on a plate at the far end of the counter. We generated 6{,}000 demonstrations with task-specific motion planners and used them to fine-tune five VLAs with different memory mechanisms and a memoryless VLA that served as the control. HAMLET, the strongest memory-augmented policy, achieved a mean success rate of 10.7\%, compared with 1.8\% for the control. HAMLET outperformed the control on three tasks, while every policy failed all 100 trials on each of the other three. These tasks motivate new memory mechanisms for mobile manipulation, particularly for remembering the order of objects or how many times to repeat an action after a visual cue disappears. Code, data, and videos are available at https://mikasa-robo-mmm.github.io./

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
