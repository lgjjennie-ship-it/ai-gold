---
layout: default
title: "Peat：具有高级功能的Serverless Postgres分支"
date: 2026-11-29T12:00:00+00:00
discovered_date: 2026-11-29
slug: 2026-11-29-show-hn-peat-a-fork-of-neon-s-serverless-postgres-on-postgres-18-and-19
source: hackernews
category: show-hn
ai_score: 8.0
summary: "Peat是一个Serverless Postgres分支，在Postgres 18和19上提供分支和恢复等高级功能，基于Neon框架。 Peat因其在高 trafic 上的高关注度而受到关注，解决了开发者需要具有高级功能的Serverless Postgres的痛点，并通过SaaS或API提供具有明确的商业化潜力。 Peat在MIT许可证下，是一个beta项目，部署需要Kubernetes，没有特定的硬件要求，但需要在Postgres 18或19环境中运行。"
tags: "Serverless, Postgres, Database, Kubernetes, SaaS"
---

# Peat：具有高级功能的Serverless Postgres分支


> Peat是一个Serverless Postgres分支，在Postgres 18和19上提供分支和恢复等高级功能，基于Neon框架。 Peat因其在高 trafic 上的高关注度而受到关注，解决了开发者需要具有高级功能的Serverless Postgres的痛点，并通过SaaS或API提供具有明确的商业化潜力。 Peat在MIT许可证下，是一个beta项目，部署需要Kubernetes，没有特


**项目链接**：https://github.com/Zabaca/peat
**作者**：uptownhr
**发布时间**：2026-11-28T22:39:20Z
**挖掘日期**：2026-11-29
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Serverless, Postgres, Database, Kubernetes, SaaS


## 📌 项目详解

Peat是一个Serverless Postgres分支，在Postgres 18和19上提供分支和恢复等高级功能，基于Neon框架。 Peat因其在高 trafic 上的高关注度而受到关注，解决了开发者需要具有高级功能的Serverless Postgres的痛点，并通过SaaS或API提供具有明确的商业化潜力。 Peat在MIT许可证下，是一个beta项目，部署需要Kubernetes，没有特定的硬件要求，但需要在Postgres 18或19环境中运行。


## 🌐 背景与生态

Serverless数据库正在获得关注，Neon是领先的开放源代码解决方案。Peat通过在更新的Postgres版本上添加高级功能扩展了Neon，填补了Neon在Postgres 17.5限制留下的空白。


## 💬 社区讨论

社区评论强调了需要具有高级功能的Serverless Postgres，赞扬了Peat的性能和功能，并要求更多文档。


## 🚀 应用前景

Peat可用于需要可扩展、Serverless数据库和高级备份和恢复功能的云原生应用程序，特别是在金融和电子商务等行业。


## 🔧 技术栈

Peat使用Python和Neon框架，利用Postgres 18和19，使用Kubernetes进行部署，没有特定的模型依赖。


## 🎯 上手难度

入门评级为进阶；前提条件包括Python 3.8+、Docker和Kubernetes集群。步骤包括克隆仓库、设置环境变量并将部署到Kubernetes集群。


## 👥 目标用户

目标用户包括后端开发人员、DevOps团队和企业，他们需要可扩展的Serverless数据库解决方案和高级功能。


## ⚖️ 类似项目对比

竞争对手包括Lakebase用于分支恢复和CloudNativePG用于Kubernetes原生的Postgres。Peat通过专注于Postgres 18/19并提供更集成的解决方案而有所不同。


## 📚 参考链接

- [Neon: Serverless Postgres Database - YouTube](https://www.youtube.com/watch?v=EB0Nu_e9wCs)
- [Serverless Postgres with Neon: First Impressions... | Ready, Set, Cloud!](https://www.readysetcloud.io/blog/allen.helton/serverless-postgres-with-neon/)
- [Top Serverless PostgreSQL Providers | by PromptQL | Medium](https://promptql.medium.com/top-serverless-postgresql-providers-672bfba75b7d)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[peter_d_sherman]: &gt;&quot;What it is Serverless Postgres, with  storage separated from compute &quot; (Which is a very good idea, btw!) Observation: All future databases should be written like this, that is, with a clear separation of whatever block (aka storage &quot;bucket&quot;) based engine actually loads and stores the data on the back-end (sub-observation: this observation is relevant to future OS&#x27;es as well!) from the data structures and code and processing that goes on in the compute (aka CPU, a...

[uptownhr]: I wanted branches, restore to any moment and scale to zero for my own Postgres on Kubernetes. I first built it on standard Postgres: CloudNativePG, ZFS snapshots for branches and a gateway I wrote for sleep and wake. It mostly worked, but every feature was a separate part to run and watch, and it was slower: a branch took 16 seconds against under 3 on Neon. Neon gets all of it from one storage layer, and I found nothing else open source that does. But its open repo stopped at Postgres 17.5. S...

[fwip]: If this project is worth anything to you, it would probably be worth it to write the readme in your own words.

</details>
