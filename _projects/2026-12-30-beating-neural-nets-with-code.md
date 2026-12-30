---
layout: default
title: "基于代码的神经网络优化"
date: 2026-12-30T12:00:00+00:00
discovered_date: 2026-12-30
slug: 2026-12-30-beating-neural-nets-with-code
source: hackernews
category: show-hn
ai_score: 7.0
summary: "该项目探索将神经网络表示为代码以优化其性能，利用离散化和布尔逻辑等技术实现高效的计算。 它在神经网络优化中提供了一个独特的角度，具有中等热度（135星，54条评论）和积极的社区参与，但目前缺乏明确的盈利路径。 该项目处于alpha阶段，采用开源许可证，需要Python和潜在的GPU支持才能实现全部功能。"
tags: "Neural Networks, Code, Optimization, AI, Research"
---

# 基于代码的神经网络优化


> 该项目探索将神经网络表示为代码以优化其性能，利用离散化和布尔逻辑等技术实现高效的计算。 它在神经网络优化中提供了一个独特的角度，具有中等热度（135星，54条评论）和积极的社区参与，但目前缺乏明确的盈利路径。 该项目处于alpha阶段，采用开源许可证，需要Python和潜在的GPU支持才能实现全部功能。


**项目链接**：https://trinkle23897.github.io/beating-neural-nets/
**作者**：piyh
**发布时间**：2026-12-30T06:35:19Z
**挖掘日期**：2026-12-30
**AI 评分**：7.0/10
**来源**：hackernews
**标签**：Neural Networks, Code, Optimization, AI, Research


## 📌 项目详解

该项目探索将神经网络表示为代码以优化其性能，利用离散化和布尔逻辑等技术实现高效的计算。 它在神经网络优化中提供了一个独特的角度，具有中等热度（135星，54条评论）和积极的社区参与，但目前缺乏明确的盈利路径。 该项目处于alpha阶段，采用开源许可证，需要Python和潜在的GPU支持才能实现全部功能。


## 🌐 背景与生态

该概念与神经网络代码表示和优化的更广泛趋势相一致，借鉴了Stephen Wolfram的早期工作和人工智能研究的进展。


## 💬 社区讨论

社区评论强调了构建'工程数学库'的潜力，并讨论了机器人控制等实际应用，但也有人对其可扩展性表示怀疑。


## 🚀 应用前景

这有可能在机器人领域和计算机视觉领域彻底改变神经网络设计，提供超越传统矩阵操作的新层优化。


## 🔧 技术栈

技术栈可能包括Python、用于神经网络离散化的库（例如TensorFlow/PyTorch）以及布尔逻辑编程。


## 🎯 上手难度

难度：进阶。前提条件：Python 3.8+，推荐GPU。步骤：克隆仓库，安装依赖，运行示例脚本。


## 👥 目标用户

目标用户包括机器学习研究员、后端工程师以及机器人领域和自主系统行业的DevOps团队。


## ⚖️ 类似项目对比

竞品包括Stephen Wolfram的离散规则系统和Research Square上的'神经网络作为代码'项目。


## 📚 参考链接

- [Every Neural Network Is a Code: A Unified Theory of Implicit Coding in Neural Networks | Research Square](/go/v1/ARkvBVivYa1razT2eAH3EUC4qK9ie1o0WokKOYHggUz9rXz0NoG4SzLyBKOnyVjWUz4t9S2lBoP9H5H2e401CrPvX_Ne6KtOCwXxr9xACIoPkJQarOu0GqX4-b2uspGHi8txylkkrdlbGAEMPowhYsZQj--jZapnYmOLwsuIKHz16pUHEQ5lWkMKo3s3SYZL54PMwmmkF5H7jv2wXqPA9o_9aARIwS0I)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[meffmadd]: Reading the section about ImageNet and Fischer vectors I thought it would be really nice to have a &quot;Mathlib for engineering&quot; similar to Lean&#x27;s Mathlib. You could say that the relevant literature in a given field or things like sciPy are that already but having a shared library of easily accessible building blocks that can be easily composed and are &quot;verified&quot; would be very interesting for this kind of thing. Then maybe we could derive interesting properties when apply...

[charm137]: What the author says is absolutely correct: a neural network is just a very intricate arrangement of (nested) if-then-else statements. It is just an effect of the hardware lottery [1], that we&#x27;ve found a very efficient way of encoding and running those if-then-else statements as large matrices and activation functions because GPUs, designed primarily for spitting out pixels on the screen very fast, had (most of) the necessary ingredients in place. The irreplaceable part, as far as I can ...

[smusamashah]: I saw a counter tweet where someone tried to run this on real world robot hand and it didn&#x27;t work as well as the SIM.

[YifaTian]: Stephen Wolfram did similar research back in 2024:  https:&#x2F;&#x2F;writings.stephenwolfram.com&#x2F;2024&#x2F;08&#x2F;whats-really-goi...  . At first he demonstrated an MLP fitting a simple function, and later he implemented the discretization of neural networks — in particular, using that  discrete rule array  to achieve the same function (almost). This can actually be regarded as a kind of program, where the mapping from input to output relies entirely on Boolean logic. After all, isn&#x...

[xiaoyu2006]: Structurely NN and Code are all allowed to do arbitrary computable things. It&#x27;s more about arguing which one is easier to train and efficient to compute. If the article were to pursue HL seriously it need to argue about the latter two things.

</details>
