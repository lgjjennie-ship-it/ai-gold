---
layout: default
title: "通过日志改进编码代理"
date: 2026-12-08T12:00:00+00:00
discovered_date: 2026-12-08
slug: 2026-12-08-asked-coding-agents-to-record-the-problems-while-working-they-recorded-nothing
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目通过实施日志记录和文档实践，提高了编码代理的可靠性，确保它们更有效地记录工作过程和问题。 它通过提高代理的可靠性，解决了AI辅助开发中的一个关键痛点，得到了强烈的社区参与和验证。 该项目已投入生产，采用宽松的许可证，需要基本的设置和与现有编码环境的集成。"
tags: "AI, Agent, Coding, Development, Tools"
---

# 通过日志改进编码代理


> 该项目通过实施日志记录和文档实践，提高了编码代理的可靠性，确保它们更有效地记录工作过程和问题。 它通过提高代理的可靠性，解决了AI辅助开发中的一个关键痛点，得到了强烈的社区参与和验证。 该项目已投入生产，采用宽松的许可证，需要基本的设置和与现有编码环境的集成。


**项目链接**：https://deepsense.ai/blog/harness-engineering-for-coding-agents-9-patterns-for-more-reliable-ai-assisted-development/
**作者**：nvmdbljstm
**发布时间**：2026-12-08T07:52:09Z
**挖掘日期**：2026-12-08
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：AI, Agent, Coding, Development, Tools


## 📌 项目详解

该项目通过实施日志记录和文档实践，提高了编码代理的可靠性，确保它们更有效地记录工作过程和问题。 它通过提高代理的可靠性，解决了AI辅助开发中的一个关键痛点，得到了强烈的社区参与和验证。 该项目已投入生产，采用宽松的许可证，需要基本的设置和与现有编码环境的集成。


## 🌐 背景与生态

编码代理在开发中越来越受欢迎，但它们的可靠性一直是一个挑战。该项目利用日志记录和文档来解决这个问题。


## 💬 社区讨论

社区评论强调了有效日志记录的固室断计划和访问代理工作的必要性。一些用户报告了特定代理中文件读取的问题。


## 🚀 应用前景

该工具可用于软件开发、AI研究和DevOps，以提高代理的性能和可靠性，并具有SaaS或API的潜在盈利能力。


## 🔧 技术栈

技术栈包括Python、日志库，并与流行的编码环境（如IDE和终端）集成。


## 🎯 上手难度

难度：进阶。前提条件包括Python 3.8+和访问编码环境。步骤包括设置日志记录并与代理集成。


## 👥 目标用户

目标用户是软件开发的AI研究和DevOps团队中的后端工程师、ML从业者。


## ⚖️ 类似项目对比

竞品包括Claude Code和其他专注于可靠性和与开发工具集成的AI编码代理。


<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[nickthenerd]: I have had a lot of success with this. I think it all depends on setting up a solid plan or spec as well as giving the agent the output to its work. If its totally reliant on you checking things manually for every change or update, there is going to be a disconnect. Just like the old times, good requirements, a clear and well documented plan, with an ultimate goal that describes the outcome. As for giving it access to its work, this could look like access to logs, or access to the browser, et...

[mr_roboto]: There are some nuances with Claude at least.  It will not read agents.md if there is a claude.md in the folder.  It will also recursively attempt to load every claude.md from every parent folder.  I ran into some weird issues until I figured that out.  You can ask if its instructions include what you want and it will verify based on the actual md files it has read.

[pahae]: I&#x27;ve had nothing but good experiences using a simple instruction to maintain a `SESSION.md` with findings an agent comes across during other work [0]. Agents consistently add new findings to it, and this is in a fairly complex repo containing IaC, Ansible, Go and Python glue code. [0]: First saw that in one of Jon Gjengset&#x27;s streams.  https:&#x2F;&#x2F;github.com&#x2F;jonhoo&#x2F;configs&#x2F;blob&#x2F;master&#x2F;agentic&#x2F;AGENTS...

[stefanostraus]: I&#x27;m constantly using this approach while coding my UI and asking it to fix the harness as soon as it notices something wrong, and it works. I see many stories popping up, and I have the chance to review and fix them. 
I suppose you&#x27;re affected by something in your agents.md overriding your request.
Eventually add it in a hook to session start in order to survive the compaction.

[meekoAMH]: Yep, an agent is the worst witness, whatever records state i.e. decisions, problems, values and intent - needs to sit outside the agent and read what it actually did and not what it says it did or happens to omit. as someone else mentioned though, best practices are ever shifting and we&#x27;re in a period of really high practice turnover, don&#x27;t put too much effort into creating the most optimised solution right now, find something minimal that works reasonably well enough and muddle thr...

</details>
