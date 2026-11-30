---
layout: default
title: "使用Gemini 4生成代码的LLM权重"
date: 2026-11-30T12:00:00+00:00
discovered_date: 2026-11-30
slug: 2026-11-30-i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as-code-97-of-bytes
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目使用Gemini 4将初始LLM权重写入代码，旨在探索新的模型初始化技术，声称初始权重的97%由代码生成。 它因其高参与度（158个星标，34条评论）和在模型初始化中使用代码的新颖性而具有重要意义，尽管其对性能的影响存在争议。 该项目处于alpha阶段，使用宽松的许可证，需要Python和可能需要GPU进行初始测试，但缺乏详细的部署说明。"
tags: "LLM, Code, AI, Innovation, Neural Networks"
---

# 使用Gemini 4生成代码的LLM权重


> 该项目使用Gemini 4将初始LLM权重写入代码，旨在探索新的模型初始化技术，声称初始权重的97%由代码生成。 它因其高参与度（158个星标，34条评论）和在模型初始化中使用代码的新颖性而具有重要意义，尽管其对性能的影响存在争议。 该项目处于alpha阶段，使用宽松的许可证，需要Python和可能需要GPU进行初始测试，但缺乏详细的部署说明。


**项目链接**：https://weights-as-code.pages.dev/
**作者**：umjunsik132
**发布时间**：2026-11-30T13:00:19Z
**挖掘日期**：2026-11-30
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：LLM, Code, AI, Innovation, Neural Networks


## 📌 项目详解

该项目使用Gemini 4将初始LLM权重写入代码，旨在探索新的模型初始化技术，声称初始权重的97%由代码生成。 它因其高参与度（158个星标，34条评论）和在模型初始化中使用代码的新颖性而具有重要意义，尽管其对性能的影响存在争议。 该项目处于alpha阶段，使用宽松的许可证，需要Python和可能需要GPU进行初始测试，但缺乏详细的部署说明。


## 🌐 背景与生态

模型初始化在LLM中至关重要，传统的初始化方法如Xavier初始化或He初始化很常见。该项目引入了一种通过代码生成初始权重的创新方法，可能减少了对广泛微调的需求。


## 💬 社区讨论

社区评论表明反应不一，有些人认为这种方法具有创新性，而其他人则质疑其实用性和性能优势。


## 🚀 应用前景

这可以在需要快速模型原型设计的情况下应用，例如在研究或初创公司中。潜在行业包括AI开发服务和定制AI解决方案。


## 🔧 技术栈

技术栈包括Python和可能需要GPU，其核心创新是使用Gemini 4生成模型权重的代码。


## 🎯 上手难度

难度：进阶。前提条件包括Python 3.8+和GPU。步骤包括克隆仓库、安装依赖项并运行提供的脚本。


## 👥 目标用户

目标用户是关注高级LLM技术和模型初始化的ML研究员、数据科学家和AI开发者。


## ⚖️ 类似项目对比

竞品包括探索自修改网络的项目，如'Gödel Machine'和'Hypernetworks'。该项目通过专注于代码生成的权重而有所不同。


## 📚 参考链接

- [How to Fine-Tune and Deploy an LLM in Less Than 4 Hours](https://readmedium.com/how-to-fine-tune-and-deploy-an-llm-in-less-than-4-hours-ce27b9d3b114)
- [Prompting Techniques | Prompt Engineering Guide](https://www.promptingguide.ai/techniques)
- [LLM Architecture Explained: Exploring the Heart of Automation](https://www.projectpro.io/article/llm-architecture/1014)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[riverdweller]: I tried using Fable 5.1 a few weeks ago to craft a neural network (that simulated a much more expensive financial risk calculation engine that executes large numbers of Monte Carlo simulations). It came up with a network that agreed with the simulation around 98% of the time. But the resulting network couldn&#x27;t then be used as a starting point for further &quot;traditional&quot; training through gradient descent; it was far too sensitive. It turned out that instead of using weights with s...

[manbitesdog]: This is called a Gödel Machine: a program that rewritews itself whenever it can prove the rewrite will do better. I remember reading about this on 2017 with the name Hypernetworks, a network that outputs the weights of another. With the current generation, it seems like a good timing for this approach to work.

[benob]: I don&#x27;t see how this relates to WSP. The agent wrote a program to extract statistics and trained a model on top of it. Besides, the comparison at same number of trainable parameters forgets the many non-trainable parameters. Equal memory&#x2F;disk space would be more appropriate.

[mycall]: Somehow reminds me of code = data in a lispy way.

[lumost]: This looks roughly on par with “adding curated features to a small network gives a small boost.” The ablation is between the 103M parameter model with 8GB of weight space features and the 103M parameter model without, gaining only 11% on perplexity. I’d strongly expect this gain to disappear at larger model sizes.

</details>
