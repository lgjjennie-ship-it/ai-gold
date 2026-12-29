---
layout: default
title: "Stem Fission：音乐源分离模型"
date: 2026-12-29T12:00:00+00:00
discovered_date: 2026-12-29
slug: 2026-12-29-show-hn-stem-fission-a-new-music-source-separation-model
source: hackernews
category: show-hn
ai_score: 8.0
summary: "Stem Fission 是一个音乐源分离模型，它使用先进的 AI 技术将人声、鼓、贝斯和其他乐器从歌曲中分离出来。 该项目因其 124 个星标和 Hacker News 上的活跃社区参与、在 MUSDB18-HQ 基准测试中达到最先进的结果，以及在音乐制作中的实用价值而具有潜在的可货币化路径（如 SaaS 或 API）而具有重要意义。 该项目根据 MIT 许可证授权，目前处于生产成熟度，部署复杂度适中，未提及特定硬件要求。它与 Hugging Face 集成并提供推理代码。"
tags: "Music, Source Separation, AI, Audio, Research"
---

# Stem Fission：音乐源分离模型


> Stem Fission 是一个音乐源分离模型，它使用先进的 AI 技术将人声、鼓、贝斯和其他乐器从歌曲中分离出来。 该项目因其 124 个星标和 Hacker News 上的活跃社区参与、在 MUSDB18-HQ 基准测试中达到最先进的结果，以及在音乐制作中的实用价值而具有潜在的可货币化路径（如 SaaS 或 API）而具有重要意义。 该项目根据 MIT 许可证授权，目前处于生产成熟度，部署复杂


**项目链接**：https://github.com/facebookresearch/stem-fission
**作者**：Reubend
**发布时间**：2026-12-28T21:28:47Z
**挖掘日期**：2026-12-29
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Music, Source Separation, AI, Audio, Research


## 📌 项目详解

Stem Fission 是一个音乐源分离模型，它使用先进的 AI 技术将人声、鼓、贝斯和其他乐器从歌曲中分离出来。 该项目因其 124 个星标和 Hacker News 上的活跃社区参与、在 MUSDB18-HQ 基准测试中达到最先进的结果，以及在音乐制作中的实用价值而具有潜在的可货币化路径（如 SaaS 或 API）而具有重要意义。 该项目根据 MIT 许可证授权，目前处于生产成熟度，部署复杂度适中，未提及特定硬件要求。它与 Hugging Face 集成并提供推理代码。


## 🌐 背景与生态

音乐源分离是计算音频领域的一个细分领域，其中 AI 模型将混合录音分解为声乐或鼓等单个组件。Stem Fission 基于自 Demucs 等早期模型以来的进步，旨在实现更高质量的分隔。


## 💬 社区讨论

社区评论表达了对该模型相对于现有模型的改进的兴奋，请求功能如进度条，并询问'其他'类别的质量和与类似 Meta 项目的比较。


## 🚀 应用前景

该模型可用于音乐制作中的混音、母带处理和音频平衡增强。潜在行业包括音乐工作室、现场活动制作和音频编辑服务，可通过 SaaS 或 API 进行货币化。


## 🔧 技术栈

技术栈包括 Python、PyTorch 和 Transformers，并得到 Docker 和 Hugging Face 的基础设施支持，用于模型部署。


## 🎯 上手难度

难度：进阶。前提条件包括 Python 3.8+、GPU 以加快处理速度以及 GitHub 仓库的访问权限。步骤包括克隆仓库、安装依赖项并运行推理脚本。


## 👥 目标用户

目标用户包括音乐制作人、音频工程师以及 AI 和音频技术领域的研究人员。


## ⚖️ 类似项目对比

竞争对手包括 Meta 发布的 Demucs 和 DeFormer。Stem Fission 通过专注于更高质量的分离和提供开源权重而有所不同，而 Demucs 提供更广泛的来源。


## 📚 参考链接

- [Signal separation - Wikipedia](https://en.wikipedia.org/wiki/Signal_separation)
- [MUSDB- HQ Benchmark Dataset](https://www.emergentmind.com/topics/musdb-hq-benchmark-dataset)
- [Source Separation Benchmarks - Signal to Distortion Ratio... | Music AI](https://music.ai/blog/research/source-separation-benchmarks/)

<details><summary>📄 查看原文内容</summary>


Hello all! I’m Reuben, and I lead the team that made Stem Fission, a new music source separation model. It takes a song and separates out the vocals&#x2F;drums&#x2F;bass&#x2F;other instruments inside of it.<p>Some of you might remember Demucs, a previous separation model published by Meta (although that was made by a different team). The field has advanced a lot since that was published, and we worked hard to see how far we could push the quality boundary now.<p>Stem Fission achieves a new state-of-the-art result on the MUSDB18-HQ benchmark. But the result I&#x27;m personally most excited about is from our blind listening test. We collected hundreds of ratings from human listeners on the quality of vocal stems, and people rated the outputs of our model just as highly as the ground truth stems (and much higher than prior models).<p>We recently published a research paper on this, and now we’re extremely happy to be open sourcing the weights + inference code under the MIT license! I&#x27;d love to hear what you think, what you end up using it for, and if it falls short of other models for anything. Happy to answer questions!<p>Paper: <a href="https:&#x2F;&#x2F;arxiv.org&#x2F;abs&#x2F;2612.27694" rel="nofollow">https:&#x2F;&#x2F;arxiv.org&#x2F;abs&#x2F;2612.27694</a>
GitHub: <a href="https:&#x2F;&#x2F;github.com&#x2F;facebookresearch&#x2F;stem-fission" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;facebookresearch&#x2F;stem-fission</a>
Hugging Face: <a href="https:&#x2F;&#x2F;huggingface.co&#x2F;facebook&#x2F;stem-fission" rel="nofollow">https:&#x2F;&#x2F;huggingface.co&#x2F;facebook&#x2F;stem-fission</a>


--- Top Comments ---

[fc417fc802]: Somewhat confusingly, I also see deformer in the HN feed right now ( https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=51098063 ) which is a different music source separation model also published by meta. I wonder how they compare?  https:&#x2F;&#x2F;github.com&#x2F;facebookresearch&#x2F;DeFormer

[jamesk_au]: Looks like excellent work and a noticeable improvement on popular roformer models. It would be great to have a progress bar while running stem-fission, or failing that, some indication in the repository as to the time it might take the process to complete on a given machine. I have no idea whether my simple local experiment is just about to finish or has many hours to go. By the way, do the four output stems recombine losslessly to the input audio? Just out of curiosity.

[ks2048]: Some online examples to listen (and demucs comparison) would be cool. Any reason for this set of stems? Is there work on adding more like guitar, piano, etc?

[iamsaitam]: Someone needs to tackle the &quot;Other&quot; category. It seems that the whole effort is going into the last 5% of the &quot;main&quot; categories.

[Stitch4223]: Looking for “MUSDB18-HQ” there are several interesting sites, but which one contains the results for Stem Fission? Should I run such a test suite independently maybe? Examples:  https:&#x2F;&#x2F;www.sota2.com&#x2F;research&#x2F;sota&#x2F;music-source-separation-...   https:&#x2F;&#x2F;sigsep.github.io&#x2F;datasets&#x2F;musdb.html#musdb18-compres...  Very exciting stuff, I will try this on some difficult hardcore music tomorrow :) All other models like bs_roformer and mel_roformer had a hard...

</details>
