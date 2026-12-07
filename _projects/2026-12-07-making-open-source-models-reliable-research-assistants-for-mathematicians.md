---
layout: default
title: "基于Lean的AI辅助数学研究"
date: 2026-12-07T12:00:00+00:00
discovered_date: 2026-12-07
slug: 2026-12-07-making-open-source-models-reliable-research-assistants-for-mathematicians
source: hackernews
category: show-hn
ai_score: 9.0
summary: "该项目使用Hy4等AI模型，通过将Lean作为证明助手，协助数学家解决复杂的数学问题，解决了140个基准问题中的65个。 它在Hacker News上具有高人气（953次互动，328条评论），能够解决公开的数学问题，并采用Lean进行证明的新方法，显示出增长潜力。 该项目是开源的，使用Lean进行证明，并拥有独立的Hy4模型以及多智能体系统HyProver。它需要大量的计算资源和代币。"
tags: "LLM, Mathematics, Lean, AI, Research"
---

# 基于Lean的AI辅助数学研究


> 该项目使用Hy4等AI模型，通过将Lean作为证明助手，协助数学家解决复杂的数学问题，解决了140个基准问题中的65个。 它在Hacker News上具有高人气（953次互动，328条评论），能够解决公开的数学问题，并采用Lean进行证明的新方法，显示出增长潜力。 该项目是开源的，使用Lean进行证明，并拥有独立的Hy4模型以及多智能体系统HyProver。它需要大量的计算资源和代币。


**项目链接**：https://hy.tencent.ai/research/hymath?langVersion=en
**作者**：iamjs
**发布时间**：2026-12-06T16:04:41Z
**挖掘日期**：2026-12-07
**AI 评分**：9.0/10
**来源**：hackernews
**标签**：LLM, Mathematics, Lean, AI, Research


## 📌 项目详解

该项目使用Hy4等AI模型，通过将Lean作为证明助手，协助数学家解决复杂的数学问题，解决了140个基准问题中的65个。 它在Hacker News上具有高人气（953次互动，328条评论），能够解决公开的数学问题，并采用Lean进行证明的新方法，显示出增长潜力。 该项目是开源的，使用Lean进行证明，并拥有独立的Hy4模型以及多智能体系统HyProver。它需要大量的计算资源和代币。


## 🌐 背景与生态

Lean是一个基于构造演算的证明助手和函数式编程语言。LLM越来越多地用于数学推理，该项目结合了两者来解决复杂问题。


## 💬 社区讨论

社区评论强调了在模型规模较小的情况下取得的令人印象深刻的成果，以及Lean的作用，并提出了关于问题解决限制和计算成本的问题。


## 🚀 应用前景

这可以解决纯数学和理论计算机科学中的实际问题。潜在应用包括软件和硬件的形式验证，以及高级数学的教育工具。


## 🔧 技术栈

技术栈包括LLM（Hy4、Qwen）、用于证明的Lean和多智能体定理证明的基础设施。它需要大量的计算能力和代币使用。


## 🎯 上手难度

难度：进阶。前提条件包括Python、GPU和Lean访问权限。步骤包括设置环境、配置模型和运行证明任务。


## 👥 目标用户

目标用户是需要协助进行复杂数学证明和问题解决的数学家、研究人员和理论计算机科学开发者。


## ⚖️ 类似项目对比

竞争对手包括GPT-4用于一般推理和基于Lean的工具如Coq。该项目不同之处在于专注于公开的数学问题，并使用LLM进行自动化。


## 📚 参考链接

- [Lean ( proof assistant ) - Wikipedia](https://en.wikipedia.org/wiki/Lean_(proof_assistant))
- [Lean and Verifiable Mathematics | alphaXiv](https://www.alphaxiv.org/guides/lean)
- [Lean Programming Language](https://lean-lang.org/)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[lsb]: What&#x27;s most impressive is that they&#x27;re only a 35 on the Artificial Analysis Intelligence index, and some of the models that they compare themselves to are triple the size (hy4 is 800b parameters, 50b active), and they _still_ found all this interesting stuff. I&#x27;d bet money that the newest local qwen models, with the right harnesses, could also find interesting new results in math

[albert_e]: Since there is some confusion about whether 65 is the total number of problems solved or just the age (in years) of one problem solved ... &gt; A total of 65 open mathematical problems were solved by Tencent&#x27;s systems out of the 140 benchmark problems: &gt; • 52 problems were solved directly by the standalone Hy4 model. &gt; • 13 additional problems were solved when Hy4 was paired with HyProver (their multi-agent theorem-proving system).

[buildbot]: Interestingly, it looks like Hy4-Flash is extremely good at lean as well - I have been running AutoFormBench[1,2], a Lean formalization benchmark on some locally hosted and cloud models. On the same subset of 74 questions - Astra 6.2 gets 74%, 6.0 63%. Hy4-Flash is the next best, at 32%, then GLM5.3 Flash (NVFP4) is far behind at 9.5%, below GPT-5.6 Sol at and Inkling 2 Mini which both score 15%. Qwen4-35B-A3B is so far behind I think my deployment is broken, matching Bonsai 2.5 27B at 1&#x2F...

[coffinbirth]: It&#x27;s not that these LLMs solve math problems by pure intelligence and thought. They leverage Lean as a trial-and-error feedback loop, running as long as required to arrive at a solution. Isn&#x27;t it essentially a matter of time and money (tokens) available to an organization to tackle and solve these problems? The big star here is Lean, not the models used to operate the feedback-loop.

[fancyfredbot]: Nearly 60% of the open problems can be solved one shot by Sol 6.1, which is not a frontier model. This tells you that at least 60% of the problems are not especially hard, and that they are only open because nobody has asked Sol, which also says a lot about how notable they are. None of the rest of the article relies on the problems being hard or notable though! The point is mostly that Tencent thinks Chinese models are behind and has a proposal to improve things. The article is nicely writte...

</details>
