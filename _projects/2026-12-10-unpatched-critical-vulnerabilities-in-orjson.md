---
layout: default
title: "Or中的严重漏洞"
date: 2026-12-10T12:00:00+00:00
discovered_date: 2026-12-10
slug: 2026-12-10-unpatched-critical-vulnerabilities-in-orjson
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目识别了Python项目中广泛使用的JSON解析器Or中的严重漏洞，强调了潜在的安全风险和立即采取行动的必要性。 该项目因在Hacker News上的高参与度和大量依赖Or的用户基础而具有重要意义，表明对安全补丁的需求至关重要，并通过增强版本具有潜在的盈利能力。 该项目详细说明了漏洞及其影响，并指出维护者未提供补丁，暗示用户需要寻找替代库或增强安全措施。"
tags: "Security, JSON, Python, Vulnerabilities, Libraries"
---

# Or中的严重漏洞


> 该项目识别了Python项目中广泛使用的JSON解析器Or中的严重漏洞，强调了潜在的安全风险和立即采取行动的必要性。 该项目因在Hacker News上的高参与度和大量依赖Or的用户基础而具有重要意义，表明对安全补丁的需求至关重要，并通过增强版本具有潜在的盈利能力。 该项目详细说明了漏洞及其影响，并指出维护者未提供补丁，暗示用户需要寻找替代库或增强安全措施。


**项目链接**：https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
**作者**：ingve
**发布时间**：2026-12-10T12:32:16Z
**挖掘日期**：2026-12-10
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Security, JSON, Python, Vulnerabilities, Libraries


## 📌 项目详解

该项目识别了Python项目中广泛使用的JSON解析器Or中的严重漏洞，强调了潜在的安全风险和立即采取行动的必要性。 该项目因在Hacker News上的高参与度和大量依赖Or的用户基础而具有重要意义，表明对安全补丁的需求至关重要，并通过增强版本具有潜在的盈利能力。 该项目详细说明了漏洞及其影响，并指出维护者未提供补丁，暗示用户需要寻找替代库或增强安全措施。


## 🌐 背景与生态

Or是Python生态系统中的一个流行JSON解析器，其中发现的严重漏洞突出了广泛使用的库中安全性的重要性。


## 💬 社区讨论

社区评论对缺乏补丁和Or可能产生的影响表示担忧，有些人建议完全放弃该库。


## 🚀 应用前景

该项目可以帮助开发人员在项目中识别和减轻安全风险，可能促进行业安全工具或服务的开发。


## 🔧 技术栈

该项目关注Or库及其漏洞，需要对Python和JSON解析有了解。


## 🎯 上手难度

入门：理解Python和JSON解析至关重要。进阶：调查漏洞及其影响。专家：开发或实施安全补丁。


## 👥 目标用户

该项目面向Python开发人员、安全专业人员以及在其项目中使用Or的任何人。


## ⚖️ 类似项目对比

PyYAML和u等项目是Or的替代品，提供类似的功能，但具有不同的安全态势。


<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[dguido]: For anyone asking why the maintainer won&#x27;t patch it: we don&#x27;t know. You can check the disclosure timeline at the bottom of the blog. MANY attempts were made. We always show up with comprehensive guidance, including patches, for all the bugs we find to make it easy. This project is directly used by 3,000 Python projects and indirectly by 17,000 more. It&#x27;s crucially important that this bug is fixed, which is why we&#x27;re recommending abandoning the library altogether for better...

[pelcg]: I feel like these security issues are going to get worse and it is non-stop patching.

[woodruffw]: These vulnerabilities are pretty bad, and I think their position (in a quotidian format like JSON) is unfortunately going to make a lot of people glaze over them. But this would be a mistake: if you run any kind of service that accepts any amount of untrusted JSON and parses it via `orjson`, you’re going to want to patch it ASAP. (FD: both a former employer and my current employer were involved in the reporting process here.)

[simonw]: https:&#x2F;&#x2F;github.com&#x2F;ijl&#x2F;orjson&#x2F;network&#x2F;dependents?dependent_t...  lists 229,846 Repositories and 5,217 Packages as known dependents according to GitHub&#x27;s data. That&#x27;s a lot.  https:&#x2F;&#x2F;gitranks.com&#x2F;package&#x2F;pypi&#x2F;orjson  shows the direct dependents with the most GitHub stars - AutoGPT and vLLM are on there.

[incognito124]: This happened a couple years ago:  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=40591644

</details>
