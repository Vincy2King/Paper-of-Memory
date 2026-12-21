# Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support

- Source: arXiv
- Venue: N/A
- Paper ID: 2612.30884v1
- Published: 2026-12-18
- Updated: 2026-12-18
- Authors: Ming Xu, Yiding Sun, Linfang Shang, Lingxiang Hu, Ning Zheng, Wei Xu
- Tags: conversation, long-term
- Categories: cs.CL
- URL: http://arxiv.org/abs/2612.30884v1

## One-Sentence Summary
Advertisers sometimes refer to a campaign by an account they no longer use.

## Introduction
这篇论文被纳入仓库，是因为它和 `conversation, long-term` 这些主题直接相关。

它当前来自 `arXiv`。

从摘要来看，作者主要关注的是：Advertisers sometimes refer to a campaign by an account they no longer use.

进一步看，论文的核心做法或实验重点可以概括为：Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake.

如果你在持续跟踪 LLM、Agent 或 benchmark 中的记忆能力，这篇工作值得优先阅读。

## Why It Was Included
- 来源：arXiv
- 高亮主题命中：conversation, long-term
- 检索关键词命中：long-term memory
- 来源分类信息：cs.CL

## Abstract Snapshot
Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test, a service expert reviewed replies for 200 returning accounts per arm. The share of reviewed replies that treated outdated information as current fell from 11.4% to 2.3%, while the share rated satisfactory rose from 64.2% to 72.8%. The new system processed updates in the background. Memory reads took 38 ms at the median and 92 ms at the 95th percentile.

## Manual Notes
<!-- MANUAL_NOTES_START -->
在这里补充你的人工解读、和其他工作的关系、复现记录，或你认为最值得读的段落。
<!-- MANUAL_NOTES_END -->
