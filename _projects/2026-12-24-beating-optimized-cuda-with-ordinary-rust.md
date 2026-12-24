---
layout: default
title: "基于Rust的GPU性能"
date: 2026-12-24T12:00:00+00:00
discovered_date: 2026-12-24
slug: 2026-12-24-beating-optimized-cuda-with-ordinary-rust
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目使用Rust在特定GPU任务上实现了与优化CUDA相当甚至超越的性能，利用了Rust的低级控制和高性能。 它因其高人气（370个星标，143条评论）和提供了一种新颖的GPU编程方法而受到关注，这对高性能计算很有价值，并且具有潜在的盈利能力。 该项目采用宽松的许可证，似乎处于生产成熟度，并且可能需要复杂的部署和GPU等硬件要求。"
tags: "GPU, Rust, Performance, Computing, Programming"
---

# 基于Rust的GPU性能


> 该项目使用Rust在特定GPU任务上实现了与优化CUDA相当甚至超越的性能，利用了Rust的低级控制和高性能。 它因其高人气（370个星标，143条评论）和提供了一种新颖的GPU编程方法而受到关注，这对高性能计算很有价值，并且具有潜在的盈利能力。 该项目采用宽松的许可证，似乎处于生产成熟度，并且可能需要复杂的部署和GPU等硬件要求。


**项目链接**：https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/
**作者**：solaarphunk
**发布时间**：2026-12-23T16:29:20Z
**挖掘日期**：2026-12-24
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：GPU, Rust, Performance, Computing, Programming


## 📌 项目详解

该项目使用Rust在特定GPU任务上实现了与优化CUDA相当甚至超越的性能，利用了Rust的低级控制和高性能。 它因其高人气（370个星标，143条评论）和提供了一种新颖的GPU编程方法而受到关注，这对高性能计算很有价值，并且具有潜在的盈利能力。 该项目采用宽松的许可证，似乎处于生产成熟度，并且可能需要复杂的部署和GPU等硬件要求。


## 🌐 背景与生态

由于内存安全性和并发特性，Rust在高性能计算领域正获得关注。该项目通过提供基于Rust的CUDA替代方案，利用了这一趋势。


## 💬 社区讨论

社区评论强调了该项目的独特方法，有些人指出性能改进，其他人则讨论了与C++和CUDA的比较。


## 🚀 应用前景

这可以应用于需要高性能GPU的领域，如科学计算、AI模型训练和实时渲染，具有SaaS或API盈利的潜力。


## 🔧 技术栈

技术栈包括Rust，可能使用CUDA绑定或类似库进行GPU编程，并可能涉及系统级优化。


## 🎯 上手难度

难度：进阶。前提条件包括Rust和GPU。步骤涉及设置Rust环境并编写GPU加速代码。


## 👥 目标用户

目标用户是高性能计算领域的开发人员和研究人员，特别是那些从事GPU密集型应用的人。


## ⚖️ 类似项目对比

竞争对手包括CUDA本身，以及像HIP（Radeon Open Compute）和SYCL这样的项目，尽管这个Rust项目提供了一种不同的编程模型。


## 📚 参考链接

- [CUDA Best Practices Guide — CUDA C++ Best Practices Guide 13.5 documentation](/go/v1/AX7vl4ZsJqPZay0BSAGpCk3N62PZDcXUSGntRvhkgG8ku-aIdV85yGUkdVZj78opNVBrmWeb_8ulqJR4NLCh8Wvc8IHkJgFpunLy3UabA3GAkNLSpfNU7RQrzVTkNJUYlu3HQ-VvN-RF585KobH7CfK2LeP714OuxBMMEXItM9RvEbvpZ_RZYz83Uc_jYmSDASP4WSy0pjUGHJ-T8hFqeNPrKyMci9YF5FxQr_BmUVfxBxInpgg)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[JonChesterfield]: Main thing here is that they&#x27;re one of the few people to have noticed that a GPU warp _is_ a CPU vector unit, at which point all the programming makes way more sense than with the cuda &#x27;thread is a simt lane&#x27; model.

[shihab]: A high level rust code beating low-level CUDA piqued my interest. I don&#x27;t have access to author&#x27;s code, but to see how optimized the baseline cuda really is, I let Fable 5.2 loose on the codebase for 2-3 hours. It improved performance of CUDASW++ by 30% on the benchmark, matching and then surpassing the claimed advantage of the rust code. As an example, one optimization reduced the shared memory bank conflict by copying an accumulator array 4 times. It consistently improved perf by ...

[shermantanktop]: &gt;The advice for making a program fast on a modern CPU is well known: &gt; Use as many threads as possible. A modern CPU has dozens of cores. A program with fewer threads than cores leaves the rest idle. Fast programs split their work into enough independent pieces to keep every core busy. In my experience there&#x27;s a huge difference between having enough threads and &quot;as many threads as possible.&quot;  Too many and you get context switch thrash. Newbies often add threads at the sli...

[npalli]: From Claude, tried to see where C++ is --- I ported it to standard C++26 std::simd and ran both versions. They gave the same checksum (66468411924) and about the same speed: 5.0–5.2 s for C++ and 5.2–5.8 s for Rust. On SIMD, C++ is ahead on standardization. The Rust version needs #![feature(portable_simd)], so it&#x27;s nightly-only, while std::simd is in the C++26 standard.

[tikimcfee]: I can confirm this is quite true! I spent a lot of time writing CPU &lt;-&gt; GPU behavior verifications for highly parallel text layout and precise font behavior, and having both sides proved (a) the correctness of one to the other, and (b) gave you that &#x27;oracle&#x27; behavior where bad float math on say, an Apple Metal chipset, gave you results not reproducible on an NVidia card. Mojo, interestingly, was a big part of this, and I highly recommend it, as well as the incredibly useful Ra...

</details>
