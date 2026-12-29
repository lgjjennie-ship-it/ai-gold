---
layout: default
title: "32硅化苹果硅上的32位Mac应用"
date: 2026-12-29T12:00:00+00:00
discovered_date: 2026-12-29
slug: 2026-12-29-32silicon-run-32-bit-mac-apps-on-apple-silicon-without-rosetta
source: hackernews
category: show-hn
ai_score: 8.0
summary: "32硅化能够在苹果硅上运行32位Mac应用程序，而无需依赖罗塞塔翻译，使用直接二进制翻译。 该项目因其36个星标和活跃的社区参与而具有重要意义，解决了在苹果硅上随着罗塞塔逐步淘汰，32位应用程序兼容性的关键需求。 该项目采用MIT许可证，似乎处于alpha阶段，并需要与二进制翻译过程直接交互，可能存在硬件依赖。"
tags: "MacOS, 32-bit, Apple Silicon, Compatibility, Tools"
---

# 32硅化苹果硅上的32位Mac应用


> 32硅化能够在苹果硅上运行32位Mac应用程序，而无需依赖罗塞塔翻译，使用直接二进制翻译。 该项目因其36个星标和活跃的社区参与而具有重要意义，解决了在苹果硅上随着罗塞塔逐步淘汰，32位应用程序兼容性的关键需求。 该项目采用MIT许可证，似乎处于alpha阶段，并需要与二进制翻译过程直接交互，可能存在硬件依赖。


**项目链接**：https://github.com/JacksonDam/32Silicon
**作者**：Diraan
**发布时间**：2026-12-29T05:21:30Z
**挖掘日期**：2026-12-29
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：MacOS, 32-bit, Apple Silicon, Compatibility, Tools


## 📌 项目详解

32硅化能够在苹果硅上运行32位Mac应用程序，而无需依赖罗塞塔翻译，使用直接二进制翻译。 该项目因其36个星标和活跃的社区参与而具有重要意义，解决了在苹果硅上随着罗塞塔逐步淘汰，32位应用程序兼容性的关键需求。 该项目采用MIT许可证，似乎处于alpha阶段，并需要与二进制翻译过程直接交互，可能存在硬件依赖。


## 🌐 背景与生态

苹果硅将Mac从x86架构过渡到arm64架构，消除了罗塞塔在翻译32位应用程序中的作用。32硅化填补了这一空白，通过直接翻译来实现。


## 💬 社区讨论

社区反应从对保留32位应用程序感到兴奋到要求更广泛的兼容性，以支持64位英特尔Mac应用程序。


## 🚀 应用前景

该工具在保留教育、历史和利基市场的传统软件方面具有强大的前景，有可能作为SaaS或专用API服务。


## 🔧 技术栈

技术栈可能涉及低级二进制操作和arm64指令集转换，可能使用`lld`等工具或自定义汇编。


## 🎯 上手难度

难度：进阶。前提条件包括带有苹果硅的Mac、命令行工具以及对二进制格式的基本理解。步骤涉及克隆仓库并运行构建脚本。


## 👥 目标用户

目标用户是Mac开发者、软件历史学家以及需要运行传统32位应用程序的组织。


## ⚖️ 类似项目对比

竞争对手包括'fatih/ntfs-3g'用于文件系统兼容性和'tonistiigi/libimobiledevice'用于设备管理，尽管没有直接提供32位应用程序翻译的。


## 📚 参考链接

- [About the Rosetta translation environment | Apple Developer...](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)
- [Why are Apple 's chips faster than Qualcomm's? - Gary explains](https://www.androidauthority.com/why-are-apples-chips-faster-than-qualcomms-gary-explains-802738/)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[donatj]: With Rosetta going away soon it would be nice if this could support 64-bit Intel Mac apps as well. That might be an insane ask though, I am aware.

[swiftcoder]: This is a big step forward in the preservation of a whole chunk of macOS history. It&#x27;s pretty unfortunate that Apple let the entire 32-bit software ecosystem die when they moved on...

[lbreakjai]: This is so great! I&#x27;ve always wanted to play Civilization IV again, thanks a lot for sharing.

[fessguid]: &gt;translates i386, x87, MMX and SSE to arm64 while the program runs That is beyond awesome and also somehow fast, wow

[pazimzadeh]: has anyone tried  https:&#x2F;&#x2F;www.halomd.net&#x2F;  yet?

</details>
