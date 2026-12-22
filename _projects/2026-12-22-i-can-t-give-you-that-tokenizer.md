---
layout: default
title: "LLM非确定性分词的挑战"
date: 2026-12-22T12:00:00+00:00
discovered_date: 2026-12-22
slug: 2026-12-22-i-can-t-give-you-that-tokenizer
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目探讨了大型语言模型中非确定性分词的挑战和影响，重点关注Claude分词器的独特方法。 该项目因其高社区参与度和解决AI开发中真实痛点的潜力而具有重要意义，显示出高牵引力和盈利能力。 该项目处于alpha阶段，其非标准分词器需要特定集成，并在确定性方面存在限制。"
tags: "LLM, Tokenization, AI, Research, Tools"
---

# LLM非确定性分词的挑战


> 该项目探讨了大型语言模型中非确定性分词的挑战和影响，重点关注Claude分词器的独特方法。 该项目因其高社区参与度和解决AI开发中真实痛点的潜力而具有重要意义，显示出高牵引力和盈利能力。 该项目处于alpha阶段，其非标准分词器需要特定集成，并在确定性方面存在限制。


**项目链接**：https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1
**作者**：ubutler
**发布时间**：2026-12-21T23:34:20Z
**挖掘日期**：2026-12-22
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：LLM, Tokenization, AI, Research, Tools


## 📌 项目详解

该项目探讨了大型语言模型中非确定性分词的挑战和影响，重点关注Claude分词器的独特方法。 该项目因其高社区参与度和解决AI开发中真实痛点的潜力而具有重要意义，显示出高牵引力和盈利能力。 该项目处于alpha阶段，其非标准分词器需要特定集成，并在确定性方面存在限制。


## 🌐 背景与生态

非确定性分词一直是LLM中的一个挑战，大多数研究遵循BPE分词器。Claude的分词器提供了一个独特的替代方案，但不是开源的。


## 💬 社区讨论

开发者对非确定性分词的不可靠性及其对应用的影响表示担忧，而其他人则强调了创新的需要。


## 🚀 应用前景

该项目可用于开发专门用于管理LLM中分词的工具，特别是在需要高可靠性和精度的行业。


## 🔧 技术栈

技术栈包括专有分词器，并可能依赖于Python和特定库来处理大型语言模型的分词。


## 🎯 上手难度

入门评级为进阶，需要Python知识和对分词概念的理解。前提条件包括访问Claude分词器API。


## 👥 目标用户

目标用户包括从事大型语言模型和自然语言处理的后端工程师、ML实践者和研究人员。


## ⚖️ 类似项目对比

竞争对手包括像BPE和GPT-4分词器这样的开源分词器，它们更标准化，但比Claude的方法灵活性较低。


## 📚 参考链接

- [Types of Data Tokenization: Methods & Use Cases Explained](https://www.protecto.ai/blog/types-of-data-tokenization-methods/)
- [Token counting - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/token-counting)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[dantillberg]: Putting aside morals or whatever: as a software engineer I need tools that are reliable, but these stunts from Anthropic make it unreliable. For a long time, a popular complaint about LLMs was that they&#x27;re not deterministic (or I&#x27;d say: chaotic). That&#x27;s certainly a challenge to work with, but with time we can and have figured it out. Yes, the saw doesn&#x27;t make exactly the same cut every time, but we learn what sort of cut we can expect, and we adapt. We become one with the ...

[cschmidt]: I work on tokenization research as part of my job. I think the most interesting part of this announcement is that most tokenization research (mine included) hasn&#x27;t improved much over the BPE tokenizers everyone uses.  I wouldn&#x27;t say tokenization is a big compute multiplier they need to defend.  (We&#x27;re working on it, of course.) The one exception has been the Claude tokenizer, which isn&#x27;t open source like the rest. It isn&#x27;t BPE and is pretty non-standard.  Sander Land ...

[keybrd-intrrpt]: Yes, they said this outright &quot;Blocks with fallback. Starting with our next Opus model, we’ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes.&quot;  https:&#x2F;&#x2F;www.anthropic.com&#x2F;news&#x2F;expanding-safeguards-ai-resea...  Published Dec 18, 2026

[victor9000]: I posted this in a previous thread, but I hit similar problems working on a RAG app.  It&#x27;s completely ridiculous that a service provider is trying to tell you what you can and can&#x27;t code.

[jacquesm]: There was an SF story that was about a guy that could feel when he was discouraged. He figured out it was aliens steering humanity away from gaining more power. So he started to lean into the discouragement and found one invention after another. Eventually he succumbed under the pressure but not before delivering some kind of holy grail. Anthropic is giving you  very  strong hints here about where you may find real progress in LLM research and I can&#x27;t imagine that collectively they and t...

</details>
