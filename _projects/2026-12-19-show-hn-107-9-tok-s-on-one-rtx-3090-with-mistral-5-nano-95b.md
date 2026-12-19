---
layout: default
title: "在RTX 3090上优化Mistral 5 Nano"
date: 2026-12-19T12:00:00+00:00
discovered_date: 2026-12-19
slug: 2026-12-19-show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目通过特定的优化和配置，在RTX 3090上提升了Mistral 5 Nano模型的性能，实现了每秒107.9个token的处理速度。 该项目因其高GitHub参与度而具有重要意义，显示了AI模型性能优化的明确需求，并有可能通过为AI开发者提供专业工具来实现盈利。 该项目采用开源许可证，似乎处于Beta阶段，并需要特定的硬件配置以实现最佳性能。"
tags: "LLM, Optimization, Mistral, Code, Performance"
---

# 在RTX 3090上优化Mistral 5 Nano


> 该项目通过特定的优化和配置，在RTX 3090上提升了Mistral 5 Nano模型的性能，实现了每秒107.9个token的处理速度。 该项目因其高GitHub参与度而具有重要意义，显示了AI模型性能优化的明确需求，并有可能通过为AI开发者提供专业工具来实现盈利。 该项目采用开源许可证，似乎处于Beta阶段，并需要特定的硬件配置以实现最佳性能。


**项目链接**：https://github.com/V3sr/chonk.cpp
**作者**：V3sr
**发布时间**：2026-12-18T19:57:18Z
**挖掘日期**：2026-12-19
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：LLM, Optimization, Mistral, Code, Performance


## 📌 项目详解

该项目通过特定的优化和配置，在RTX 3090上提升了Mistral 5 Nano模型的性能，实现了每秒107.9个token的处理速度。 该项目因其高GitHub参与度而具有重要意义，显示了AI模型性能优化的明确需求，并有可能通过为AI开发者提供专业工具来实现盈利。 该项目采用开源许可证，似乎处于Beta阶段，并需要特定的硬件配置以实现最佳性能。


## 🌐 背景与生态

Mistral 5 Nano是一个以高效处理多模态任务而闻名的尖端模型。RTX 3090是一款高性能GPU，广泛用于AI计算。该项目利用两者的优势来解决AI应用中的性能瓶颈。


## 💬 社区讨论

社区评论强调了显著的性能提升，并讨论了潜在的应用场景，一些评论者指出使用作者优化权重的重要性。


## 🚀 应用前景

该项目可应用于需要高速token处理场景，如实时AI应用、代码辅助和数据分析，通过SaaS或API服务具有潜在的盈利模式。


## 🔧 技术栈

技术栈包括针对RTX 3090优化的Mistral 5 Nano模型，使用特定配置，并可能利用CUDA进行硬件加速。


## 🎯 上手难度

入门难度为进阶，需要Python环境、RTX 3090 GPU和特定模型权重。基本步骤包括克隆仓库并遵循设置说明。


## 👥 目标用户

目标用户包括技术、金融等行业需要高性能AI解决方案的后端工程师、ML实践者和DevOps团队。


## ⚖️ 类似项目对比

竞品包括像'Muse Glimmer'和'Qwen3.8'这样的项目，它们也专注于针对特定硬件优化大型语言模型，但该项目以其对Mistral 5 Nano的关注而脱颖而出。


## 📚 参考链接

- [Mistral 5 Nano - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)
- [Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[V3sr]: I pushed v1.1. At 32K on my 3090, prefill went from 412.51 to 1,625.37 tok&#x2F;s and decode from 67.63 to 79.33 tok&#x2F;s.
Both runs used Q8_0 and MTP-2. The prompt repeats a paragraph and a Python function with changing record numbers.
On Q6_K I got 1,605 tok&#x2F;s for 4K of mixed prose cycling through 12 paragraphs.
 https:&#x2F;&#x2F;github.com&#x2F;V3sr&#x2F;chonk.cpp

[kouunji]: This model has made the Strix halo suddenly shine - massive context, 2k prefill and 70-140 generation…it’s an actually useful and usable option. Token speed drops like crazy with multiple slots, but if you’re not doing much parallel it’s quite good.

[Tepix]: Note that this isn’t running the unmodified weights. It’s using a version by the author. Be careful out there. It’s trivial to backdoor models.

[matsz]: I wonder if this would work on Linux as well. Great achievement though. UPDATE: Got it to run on my 4090, getting 70 tokens&#x2F;sec; need to tweak it more probably.

[xrd]: I&#x27;ve been using Qwen3.8 and Inkling-2-Mini(Q4) and feeling like they offer good coding experience within my 24GB VRAM budget. But, they definitely get far fewer tg&#x2F;s than this! Is Mistral 5 Nano worth trying? According to benchmarks it offers vision multimedia projection support and offloading MoE to system RAM, so this looks really interesting, but I wonder what real world experience is like?

</details>
