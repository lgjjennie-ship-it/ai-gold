---
layout: default
title: "Linux内核提权漏洞利用"
date: 2026-12-17T12:00:00+00:00
discovered_date: 2026-12-17
slug: 2026-12-17-linux-privilege-escalation-on-every-kernel-from-v4-20
source: hackernews
category: show-hn
ai_score: 7.0
summary: "该项目详细描述了一种针对从v4.20开始的多个Linux内核的提权漏洞利用，通过内存管理系统的竞争条件，允许潜在的容器逃逸。 它在Hacker News上获得了高度关注（443个点，162条评论），并解决了一个广泛使用的Linux内核中的关键安全漏洞，表明了其现实世界的影响以及减轻严重安全风险的可能性。 该漏洞利用以PoC的形式提供，影响几乎所有最近的Linux内核，但不受Android或BSD系统的影响。它不需要特殊硬件，部署相对简单。"
tags: "Linux, Kernel, Security, Exploit, Privilege Escalation"
---

# Linux内核提权漏洞利用


> 该项目详细描述了一种针对从v4.20开始的多个Linux内核的提权漏洞利用，通过内存管理系统的竞争条件，允许潜在的容器逃逸。 它在Hacker News上获得了高度关注（443个点，162条评论），并解决了一个广泛使用的Linux内核中的关键安全漏洞，表明了其现实世界的影响以及减轻严重安全风险的可能性。 该漏洞利用以PoC的形式提供，影响几乎所有最近的Linux内核，但不受Android或BSD系


**项目链接**：https://seclists.org/oss-sec/2026/q4/1214
**作者**：MarcScott
**发布时间**：2026-12-17T00:04:32Z
**挖掘日期**：2026-12-17
**AI 评分**：7.0/10
**来源**：hackernews
**标签**：Linux, Kernel, Security, Exploit, Privilege Escalation


## 📌 项目详解

该项目详细描述了一种针对从v4.20开始的多个Linux内核的提权漏洞利用，通过内存管理系统的竞争条件，允许潜在的容器逃逸。 它在Hacker News上获得了高度关注（443个点，162条评论），并解决了一个广泛使用的Linux内核中的关键安全漏洞，表明了其现实世界的影响以及减轻严重安全风险的可能性。 该漏洞利用以PoC的形式提供，影响几乎所有最近的Linux内核，但不受Android或BSD系统的影响。它不需要特殊硬件，部署相对简单。


## 🌐 背景与生态

像Dirty COW这样的Linux内核漏洞一直是一个反复出现的问题，而DirtyWrap项目在此基础上提供了一种针对类似竞争条件的现代漏洞利用。


## 💬 社区讨论

社区评论对漏洞利用的有效性表示兴奋，尤其是在逃逸Docker容器方面，同时也提出了对其技术可行性和对内核设计的更广泛影响的问题。


## 🚀 应用前景

该漏洞利用可用于安全研究人员测试和加固Linux系统和容器。它突出了改进内核安全实践的需要，并可能导致用于漏洞评估的工具。


## 🔧 技术栈

技术栈涉及利用Linux内核的写时复制内存管理功能，并在其中利用竞争条件，需要对Linux内部机制有基本的了解。


## 🎯 上手难度

入门评级为进阶。前提条件包括一个较新的Linux内核和基本的脚本技能。步骤涉及设置环境并运行提供的PoC。


## 👥 目标用户

目标用户是关注Linux内核安全和容器加固的安全研究人员、渗透测试人员和系统管理员。


## ⚖️ 类似项目对比

类似的 项目包括原始的Dirty COW漏洞利用以及其他内核漏洞PoC，如Dirty Pipe和Android中kTLS的使用。


## 📚 参考链接

- [Dirty COW - Wikipedia](https://en.wikipedia.org/wiki/Dirty_COW)
- [Linux Kernel 2.6.22 < 3.9 - 'Dirty COW ... - Exploit Database Dirty COW (CVE-2016-5195) GitHub - thaddeuspearson/Understanding_DirtyCOW: A resource ... CVE-2016-5195 (DirtyCow) Local Root PoC · GitHub What is the Dirty COW exploit, and how to prevent it Dirty Cow - Department of Computer Science, University of Toronto](https://www.exploit-db.com/exploits/40839)
- [Linux Security Stats, Tools, and Best Practices | phoenixNAP](https://phoenixnap.com/kb/linux-security)

<details><summary>📄 查看原文内容</summary>


<a href="https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap" rel="nofollow">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>


--- Top Comments ---

[unixfox]: Author says he was able to escape a docker container through this vulnerability. &quot;I used it to escape a default Docker container, with no mounts and no added capabilities, to root on the host, on Ubuntu 22.04 and 24.04.&quot; But I fail to understand how. You can&#x27;t reach the suid binaries of the host from a docker container. Does someone has an hint on this?

[pkoiralap]: Majority of these exploits have happened via the network stack. It is high time someone does something to separate out the network stack from kernel space to the user space. Like why does the tls module need or even get to change the write permission on a read-only page cache? One can argue that, it is the very bug thats being exploited, but my question is why even allow that possibility?

[_ache_]: The credit timeline is a little odd. But it&#x27;s a pretty serious LPE. :&#x2F; 
poc works out of the box. No kernel release yet, virtually every recent Linux is affected (not android, no information about BSD systems yet, it&#x27;s a little more complicated there)

[Retr0id]: If anyone else was wondering, Android does not typically enable kTLS

[neerajsi]: The Linux networking stack and filesystem are amazingly fast. But they also seem to play fast and loose with the guts of virtual memory in ways that are so unsafe. It&#x27;s like juggling knives.

</details>
