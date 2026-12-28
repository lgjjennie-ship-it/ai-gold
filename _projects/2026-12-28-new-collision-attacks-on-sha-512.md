---
layout: default
title: "SHA-512新碰撞攻击"
date: 2026-12-28T12:00:00+00:00
discovered_date: 2026-12-28
slug: 2026-12-28-new-collision-attacks-on-sha-512
source: hackernews
category: show-hn
ai_score: 7.0
summary: "该项目探索了针对SHA-512的新碰撞攻击，减少了此类攻击所需的步骤数，这对密码学和安全性具有重要意义。 该项目在Hacker News上获得了628分的评分和189条评论，表明了社区的兴趣。它通过一种新颖的方法解决了密码学中的一个关键领域——SHA-512的碰撞攻击，显示了进一步研究和发展的潜力。 该项目仍处于研究阶段，未提及具体许可证。它尚未实用化以破解完整的SHA-512，但展示了减少碰撞步骤数的进展。"
tags: "Cryptography, SHA-512, Security, Research, AI"
---

# SHA-512新碰撞攻击


> 该项目探索了针对SHA-512的新碰撞攻击，减少了此类攻击所需的步骤数，这对密码学和安全性具有重要意义。 该项目在Hacker News上获得了628分的评分和189条评论，表明了社区的兴趣。它通过一种新颖的方法解决了密码学中的一个关键领域——SHA-512的碰撞攻击，显示了进一步研究和发展的潜力。 该项目仍处于研究阶段，未提及具体许可证。它尚未实用化以破解完整的SHA-512，但展示了减少碰撞步


**项目链接**：https://eprint.iacr.org/2026/3595
**作者**：quantumauditlab
**发布时间**：2026-12-27T11:10:56Z
**挖掘日期**：2026-12-28
**AI 评分**：7.0/10
**来源**：hackernews
**标签**：Cryptography, SHA-512, Security, Research, AI


## 📌 项目详解

该项目探索了针对SHA-512的新碰撞攻击，减少了此类攻击所需的步骤数，这对密码学和安全性具有重要意义。 该项目在Hacker News上获得了628分的评分和189条评论，表明了社区的兴趣。它通过一种新颖的方法解决了密码学中的一个关键领域——SHA-512的碰撞攻击，显示了进一步研究和发展的潜力。 该项目仍处于研究阶段，未提及具体许可证。它尚未实用化以破解完整的SHA-512，但展示了减少碰撞步骤数的进展。


## 🌐 背景与生态

SHA-512是SHA-2系列密码学哈希函数的一部分，广泛用于安全数据哈希。近年来碰撞攻击的进展引发了对其长期安全性的担忧。


## 💬 社区讨论

社区评论强调了碰撞攻击的进展，并讨论了其对SHA-512安全性的影响。人们对该项目的潜力感到既兴奋又怀疑。


## 🚀 应用前景

该项目在改进密码学算法和增强数据安全性方面具有潜在应用。它可能导致更安全的哈希函数和安全实践的开发。


## 🔧 技术栈

该项目涉及密码学研究，未指定特定的技术栈。它可能使用数学和计算方法来分析和开发新的攻击策略。


## 🎯 上手难度

入门评级为进阶。前提条件包括密码学知识和对计算资源的访问。步骤包括研究论文，并可能运行模拟。


## 👥 目标用户

目标用户是研究人员、密码学家和安全专业人员，他们对密码学算法和安全进步感兴趣。


## ⚖️ 类似项目对比

竞品项目包括专注于量子后密码学的'Cryptomaxxing'和另一种安全哈希算法'SHA-3'。


## 📚 参考链接

- [SHA -2 - Wikipedia](https://en.wikipedia.org/wiki/SHA-2)
- [SHA-2 vs SHA-256 (and SHA-256 vs SHA - 512 ) | CertifiedData](https://certifieddata.io/verify/sha2-vs-sha256)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[xyzmrm]: Of course, the full 80-step SHA-512 is not yet broken, but the rate of progress has been striking in the past two years: collision attacks are now practical down to 38 steps (vs 28 in 2024), and the cost of finding a 38-step collision has dropped from 2^99 to 2^53.58 (~1,479 V100-hours) within the past year. Interestingly Hongbo Yu (among others) is also co-author of the 2005 papers breaking MD5 and SHA-1, and the paper concludes that the methods apply to SHA-256 with 38-39 steps, i.e. 60% of...

[512bitCrypto]: If you are having doubts about what to choose, favor cryptomaxxing[0] (bigger keys, bigger internal states, bigger security parameters). Attacks always get better, and now it&#x27;s pretty clear that AI is greatly accelerating how fast they get better. Relying on outdated assumptions from the past 40 years is unwise. The bigger the security margins, the better you&#x27;ll sleep at night. [0]  https:&#x2F;&#x2F;kerkour.com&#x2F;crypto-post-quantum-ai-2026

[stymaar]: For the record Sha-512 has 80 steps so it&#x27;s only a attack on a very weakened version of sha2. Interesting work for sure, but the not the kind of “oh shit AI broke a fundamental crypto algorithm again” thay you might expect from the title.

[strenholme]: OK, so we have 38-round collisions. That’s nice. There are  already  known attacks for 57 rounds of SHA-512.  SHA-512 is 80 rounds, so these attacks are nowhere near practical. MD5 and SHA-1 were broken within 10 years of publication; SHA-256&#x2F;SHA-512 have been around for 25 years and still haven’t been broken. It was around 2000 we started making cryptographic hashes that are secure (e.g. SHA-256&#x2F;SHA-512; Whirlpool; etc.)

[Sha1rholder]: It was a really bad move for Git to switch from SHA-1 to SHA-256 just because of a few collision attacks. There will inevitably be countless collisions in the future. Are we supposed to switch to yet another hash algorithm when SHA-256 or 512 gets a collision?

</details>
