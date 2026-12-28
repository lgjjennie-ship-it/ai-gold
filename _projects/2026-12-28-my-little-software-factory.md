---
layout: default
title: "我的小软件工厂"
date: 2026-12-28T12:00:00+00:00
discovered_date: 2026-12-28
slug: 2026-12-28-my-little-software-factory
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目集成了 GitHub、Artifact Server、PocketID 和 Anthropic 等开源工具，用于构建软件工厂和管理项目，专注于代理任务管理、项目管理和内存。 它因其高参与度（107 星，47 条评论）而值得关注，解决了开发者在代理任务和项目管理中的痛点，顺应了 AI 代理开发趋势，并具有通过 SaaS 或 API 实现的潜在盈利路径。 该项目采用开源许可证，处于 alpha 阶段，部署复杂度适中，需要标准硬件，并与 GitHub、Artifact Server 和 PocketID 进行集成。"
tags: "Agent, RAG, Tools, Software, Development"
---

# 我的小软件工厂


> 该项目集成了 GitHub、Artifact Server、PocketID 和 Anthropic 等开源工具，用于构建软件工厂和管理项目，专注于代理任务管理、项目管理和内存。 它因其高参与度（107 星，47 条评论）而值得关注，解决了开发者在代理任务和项目管理中的痛点，顺应了 AI 代理开发趋势，并具有通过 SaaS 或 API 实现的潜在盈利路径。 该项目采用开源许可证，处于 alpha 


**项目链接**：https://obryant.dev/p/little-software-factory/
**作者**：jacobobryant
**发布时间**：2026-12-28T02:42:00Z
**挖掘日期**：2026-12-28
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Agent, RAG, Tools, Software, Development


## 📌 项目详解

该项目集成了 GitHub、Artifact Server、PocketID 和 Anthropic 等开源工具，用于构建软件工厂和管理项目，专注于代理任务管理、项目管理和内存。 它因其高参与度（107 星，47 条评论）而值得关注，解决了开发者在代理任务和项目管理中的痛点，顺应了 AI 代理开发趋势，并具有通过 SaaS 或 API 实现的潜在盈利路径。 该项目采用开源许可证，处于 alpha 阶段，部署复杂度适中，需要标准硬件，并与 GitHub、Artifact Server 和 PocketID 进行集成。


## 🌐 背景与生态

该项目位于 AI 代理开发生态系统，该领域正受到越来越多的关注。替代方案包括 Cursor 和 Drip Council。开源工具的最新进展使该项目具有时效性。


## 💬 社区讨论

开发者对项目感到兴奋，讨论了代理任务管理、项目管理和内存。一些人正在构建类似的设置，强调了 GitHub、Artifact Server 和 PocketID。


## 🚀 应用前景

通过自动化代理任务管理和项目协调，该项目可以解决软件开发中的实际问题。潜在应用包括企业项目管理和 AI 驱动的软件开发。


## 🔧 技术栈

核心技术栈包括 GitHub 用于版本控制，Artifact Server 用于工件管理，PocketID 用于身份验证，Anthropic/OpenAI/OpenCode 用于推理，以及 Beads 用于代理任务列表和内存。


## 🎯 上手难度

难度：进阶。前提条件：Python 3.8+，Docker，GitHub 账户。步骤：设置 Docker，配置 GitHub，安装所需工具，并遵循设置指南。


## 👥 目标用户

目标用户包括软件开发和 AI 行业的后端工程师、ML 实践者和 DevOps 团队。


## ⚖️ 类似项目对比

竞品包括 Cursor（编码代理）、Drip Council（基于浏览器的代理工具）和 Basement Boys（用于 AI 代理的开源工具）。


## 📚 参考链接

- [List: Agents | Curated by Serhii Smetanskyi | Medium](https://serhiismetanskyi.medium.com/list/15bbb2ee2bfe)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[__alexs]: I am building something pretty similar myself, it looks like this: Things I&#x27;m pretty happy with: 1. GitHub, for all the public-facing parts of my projects. 2. Artifact Server, the open source Claude Artifacts replacement from Plannotator. 3. PocketID, to provide authentication to my factories&#x27; interfaces. 4. Anthropic, OpenAI and OpenCode for inference. 5. Beads, for agent task lists, project management and memories. Things I&#x27;m building myself and slowly open sourcing: 1. Wicke...

[tecoholic]: Sidenote - I recently replaced Nomad on my single node home server with K3s as well. Once you get used to ArgoCD and gitops, it’s difficult to not reach for it to run containerised services.

[sisve]: This is my setup as well :) - Forgejo - ArgoCD - Tailscale &#x2F; Headscale - K3s with Hubble - Dependency-Track - Apps in Go, plain HTML or Astro for frontend, REST APIs with Swagger - Authentik - RustFS - Sweego - Connected a phone to receive SMS for MFA - Grafana stack (Loki, Prometheus, Tempo) Works great. Do not look at PRs.

[gw0]: Why Incus as agentic dev environment next to K3s? Why not just spin up per-project dev containers in K3s? Anyone using K3s as OpenShell backend?

[coffeebeqn]: How do you manage context in long running large projects? Is it one main agent that tries to compact and delegate

</details>
