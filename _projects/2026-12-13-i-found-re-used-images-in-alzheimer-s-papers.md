---
layout: default
title: "AI检测阿尔茨海默病研究中的图像欺诈"
date: 2026-12-13T12:00:00+00:00
discovered_date: 2026-12-13
slug: 2026-12-13-i-found-re-used-images-in-alzheimer-s-papers
source: hackernews
category: show-hn
ai_score: 7.0
summary: "该项目利用先进的图像搜索技术检测阿尔茨海默病研究论文中的重复图像，识别潜在的欺诈行为。它使用GPU将同一研究者的每个图像区域与每个其他图像区域进行匹配，允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。 该项目因其在中度关注度（Hacker News上有302条评论）和其独特的方法而具有重要意义，用于检测科学文献中的欺诈行为，特别是在阿尔茨海默病研究中。它解决了在高风险领域学术诚信的痛点。 该项目采用宽松的许可证，似乎处于生产成熟阶段，部署复杂度适中。它需要GPU进行处理，没有显著的集成点，但在检测所有类型的欺诈方面存在局限性。"
tags: "AI, Fraud Detection, Scientific Research, Image Analysis, Integrity"
---

# AI检测阿尔茨海默病研究中的图像欺诈


> 该项目利用先进的图像搜索技术检测阿尔茨海默病研究论文中的重复图像，识别潜在的欺诈行为。它使用GPU将同一研究者的每个图像区域与每个其他图像区域进行匹配，允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。 该项目因其在中度关注度（Hacker News上有302条评论）和其独特的方法而具有重要意义，用于检测科学文献中的欺诈行为，特别是在阿尔茨海默病研究中。它解决了在高风险领域学术诚信的痛点。 该项目


**项目链接**：https://science.caseyhandmer.com/alzheimers/
**作者**：momentmaker
**发布时间**：2026-12-12T21:44:48Z
**挖掘日期**：2026-12-13
**AI 评分**：7.0/10
**来源**：hackernews
**标签**：AI, Fraud Detection, Scientific Research, Image Analysis, Integrity


## 📌 项目详解

该项目利用先进的图像搜索技术检测阿尔茨海默病研究论文中的重复图像，识别潜在的欺诈行为。它使用GPU将同一研究者的每个图像区域与每个其他图像区域进行匹配，允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。 该项目因其在中度关注度（Hacker News上有302条评论）和其独特的方法而具有重要意义，用于检测科学文献中的欺诈行为，特别是在阿尔茨海默病研究中。它解决了在高风险领域学术诚信的痛点。 该项目采用宽松的许可证，似乎处于生产成熟阶段，部署复杂度适中。它需要GPU进行处理，没有显著的集成点，但在检测所有类型的欺诈方面存在局限性。


## 🌐 背景与生态

该项目位于科学研究成果诚信的生态系统中，其中先进图像搜索越来越多地用于检测欺诈。替代方案包括人工审查和传统基于规则的系统，这些系统效果较差。最近人工智能的进步使该项目成为可能。


## 💬 社区讨论

社区评论表明情绪混合，有些人对这种方法印象深刻，其他人则对其有效性表示怀疑。有关于该方法局限性的讨论以及改进建议。


## 🚀 应用前景

该项目在学术研究成果诚信方面具有强大的应用前景，特别是在高风险领域如阿尔茨海默病研究中。它可以用于构建检测科学出版物欺诈的工具，可能 dẫn đến SaaS或API的货币化。


## 🔧 技术栈

核心技术栈包括先进的图像搜索算法、GPU处理和Python等编程语言。它可能还利用机器学习和图像分析的框架。


## 🎯 上手难度

难度：进阶。前提条件包括Python（版本3.7+）、GPU和对研究论文的访问。步骤包括设置环境、下载数据和运行图像匹配算法。


## 👥 目标用户

目标用户包括研究人员、学术机构和对科学成果诚信感兴趣的组织。后台工程师和机器学习从业者会发现这个有用。


## ⚖️ 类似项目对比

竞品包括像“科学出版物图像欺诈检测”和“AI驱动的学术诚信工具”这样的项目。该项目通过专注于阿尔茨海默病研究和使用先进图像搜索而有所不同。


## 📚 参考链接

- [Busted! Researchers revolutionize fraud detection with... | EurekAlert!](https://www.eurekalert.org/news-releases/1080468)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[pcrh]: The author reports that fraud was detected in 0.1% of the literature examined. Obviously this will be an undercount as 1) not all fraud will involve image duplication, and 2) only the most prominent researchers were selected for investigation. However it is not a &quot;catastrophic&quot; level of fraud; the most egregious cases such as Masliah are rare. As a researcher in this field, I am also unsurprised that experiments conducted on amyloid are the most commonly associated with fraud. The a...

[fc417fc802]: &gt; A GPU matched every image region against every other image region from the same researcher, looking for the same pixels in two different papers, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. Given how advanced image search has become I wonder if it wouldn&#x27;t be feasible to check all images against all other images (ie not filtered by authorship). &gt; retracted papers lose their figure files, and many NIH author manuscripts never had them....

[archermarks]: Casey Handmer is a very good writer, so I&#x27;m sad to see him relying on AI to write this. It&#x27;s useful and valuable work but reading it is a slog once it hits you.

[blueandwhiteand]: Well, I&#x27;ll chip in a comment as a caregiver of a spouse with early-Alzheimer&#x27;s who follows the field closely. 1. There&#x27;s no shortage of non-amyloid approaches to treating Alzheimer&#x27;s given it&#x27;s such a lucrative market. Just in the most recent CTAD 2026 conference there were reports on large phase 3 trials of a Viagra-style drug from Korea, a visor flashing light at a fixed frequency, and many other approaches. In addition, there was also an big trial reported on this ...

[codeulike]: Previous news about image re-use in Alzheimer&#x27;s papers  https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=32183302   https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=40589675

</details>
