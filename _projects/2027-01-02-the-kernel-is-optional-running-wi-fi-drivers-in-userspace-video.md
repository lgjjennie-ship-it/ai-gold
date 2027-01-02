---
layout: default
title: "在用户空间运行 Wi-Fi 驱动"
date: 2027-01-02T12:00:00+00:00
discovered_date: 2027-01-02
slug: 2027-01-02-the-kernel-is-optional-running-wi-fi-drivers-in-userspace-video
source: hackernews
category: show-hn
ai_score: 8.0
summary: "该项目展示了如何在 Linux 用户空间运行 Wi-Fi 驱动，为传统的基于内核的方法提供了替代方案，使用了 Exsul 等工具。 它因高社区参与度和验证而具有重要意义，提出了一种新颖的方法，为寻求内核级控制但无需内核空间复杂性的开发者提供了实用价值。 该项目采用开源许可证，似乎处于 alpha 阶段，需要丰富的技术专长和对内核及用户空间概念的理解。"
tags: "Kernel, Userspace, Wi-Fi, Drivers, Linux"
---

# 在用户空间运行 Wi-Fi 驱动


> 该项目展示了如何在 Linux 用户空间运行 Wi-Fi 驱动，为传统的基于内核的方法提供了替代方案，使用了 Exsul 等工具。 它因高社区参与度和验证而具有重要意义，提出了一种新颖的方法，为寻求内核级控制但无需内核空间复杂性的开发者提供了实用价值。 该项目采用开源许可证，似乎处于 alpha 阶段，需要丰富的技术专长和对内核及用户空间概念的理解。


**项目链接**：https://media.ccc.de/v/40c3-2663-the-kernel-is-optional-running-wi-fi-drivers-in-userspace
**作者**：titusblair
**发布时间**：2027-01-01T16:58:18Z
**挖掘日期**：2027-01-02
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Kernel, Userspace, Wi-Fi, Drivers, Linux


## 📌 项目详解

该项目展示了如何在 Linux 用户空间运行 Wi-Fi 驱动，为传统的基于内核的方法提供了替代方案，使用了 Exsul 等工具。 它因高社区参与度和验证而具有重要意义，提出了一种新颖的方法，为寻求内核级控制但无需内核空间复杂性的开发者提供了实用价值。 该项目采用开源许可证，似乎处于 alpha 阶段，需要丰富的技术专长和对内核及用户空间概念的理解。


## 🌐 背景与生态

在用户空间运行 Wi-Fi 驱动是一个挑战传统基于内核模型的细分领域，提供了诸如易于调试和灵活性等潜在好处。像 wifibox 这样的替代方案存在，但通常涉及虚拟机。


## 💬 社区讨论

社区评论对这种新颖的方法表示兴奋，讨论了将其移植到其他操作系统以及所涉及的技术挑战。


## 🚀 应用前景

这可以在需要内核级 Wi-Fi 控制但无内核空间限制的场景中应用，例如安全研究、设备驱动开发或专用网络设备。


## 🔧 技术栈

技术栈涉及用于驱动开发的 C/C++、Linux 用户空间 API，以及用于内核结构偏移提取的 Exsul 等工具。


## 🎯 上手难度

难度：进阶。前提条件包括对 Linux 内部的深入理解、一台功能强大的开发机器以及熟悉 C/C++ 开发。步骤涉及设置环境和使用 Exsul 来适配驱动。


## 👥 目标用户

目标用户是经验丰富的 Linux 开发人员、内核工程师以及对低级网络栈操作和驱动开发感兴趣的研究人员。


## ⚖️ 类似项目对比

竞品包括使用虚拟机的 wifibox 以及像 Kismet 的用户空间 Wi-Fi 驱动（专注于 macOS）这样的项目。该项目旨在 Linux 上实现原生用户空间执行。


## 📚 参考链接

- [User space and kernel space - Wikipedia](https://en.wikipedia.org/wiki/User_space_and_kernel_space)
- [Userspace USB Wi-Fi - Kismet](https://www.kismetwireless.net/userspace-wifi/)
- [GitHub - kismetwireless/userspace-wifi: Cross-platform ...](https://github.com/kismetwireless/userspace-wifi)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[yjftsjthsd-h]: &gt; This talk shows how a real Linux Wi-Fi driver can be lifted out of kernel space and executed as an ordinary userspace process. Oh, that&#x27;s cool. I&#x27;m used to the wifibox approach of running the whole real kernel in a VM, but if you can put in the work this is nicer. I wonder how hard it would be to port this work to FreeBSD or illumos (or HURD or genode?) to serve in the same role as wifibox (cheaply reusing drivers on other OSs). And how hard to port more drivers even on Linux b...

[ijustlovemath]: The bit where he shows his tool for extracting all kernel struct member offsets from every Ubuntu package that doesn&#x27;t have debugging information was extremely cool!

[evgpbfhnr]: since it&#x27;s not on the page, here&#x27;s the repo url (which was at the end of the video):
 https:&#x2F;&#x2F;github.com&#x2F;EdoardoMantovani&#x2F;Exsul  This is pretty neat stuff, but must have been hell of a lot of work to reimplement the wifi stack, another comment talks about wifibox using a VM with the real kernel and I think it&#x27;s probably easier in the long run (didn&#x27;t try either) but both approaches are neat, will definitely give it a try
(realtek dongles are everywhere ...

[nubinetwork]: I haven&#x27;t seen the video yet, but my understanding of WiFi is that it falls into 2 types of devices... soft mac needs to be told how&#x2F;when to do everything, and hard mac knows what to do, it just needs commands.  The driver for a hard mac device is basically a stub.

</details>
