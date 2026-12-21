---
layout: default
title: "带后量子SSH密钥的Yubikey-Agent"
date: 2026-12-21T12:00:00+00:00
discovered_date: 2026-12-21
slug: 2026-12-21-yubikey-agent-now-with-post-quantum-ssh-keys
source: hackernews
category: show-hn
ai_score: 8.0
summary: "Yubikey-Agent扩展了Yubikey对后量子SSH密钥的支持，使用ML-DSA和Ed25519增强了远程访问和加密的安全性。 该项目因其高参与度和活跃讨论而具有重要意义，通过后量子密码学解决网络安全的关键需求，并提供独特的Yubikey与SSH密钥集成，具有企业级安全解决方案的潜力。 该项目在GPL许可下，处于Beta阶段，初始设置需要YubiKey 4/5或6以及特定的软件依赖。"
tags: "Post-Quantum, SSH, Security, Yubikey, Cryptography"
---

# 带后量子SSH密钥的Yubikey-Agent


> Yubikey-Agent扩展了Yubikey对后量子SSH密钥的支持，使用ML-DSA和Ed25519增强了远程访问和加密的安全性。 该项目因其高参与度和活跃讨论而具有重要意义，通过后量子密码学解决网络安全的关键需求，并提供独特的Yubikey与SSH密钥集成，具有企业级安全解决方案的潜力。 该项目在GPL许可下，处于Beta阶段，初始设置需要YubiKey 4/5或6以及特定的软件依赖。


**项目链接**：https://words.filippo.io/yubikey-agent-pqc/
**作者**：todsacerdoti
**发布时间**：2026-12-21T01:59:29Z
**挖掘日期**：2026-12-21
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Post-Quantum, SSH, Security, Yubikey, Cryptography


## 📌 项目详解

Yubikey-Agent扩展了Yubikey对后量子SSH密钥的支持，使用ML-DSA和Ed25519增强了远程访问和加密的安全性。 该项目因其高参与度和活跃讨论而具有重要意义，通过后量子密码学解决网络安全的关键需求，并提供独特的Yubikey与SSH密钥集成，具有企业级安全解决方案的潜力。 该项目在GPL许可下，处于Beta阶段，初始设置需要YubiKey 4/5或6以及特定的软件依赖。


## 🌐 背景与生态

后量子密码学正成为一个关键领域，因为量子计算机可能破解经典加密方法。Yubikey-Agent通过将后量子密钥与广泛使用的Yubikey集成来利用这一趋势。


## 💬 社区讨论

社区表现出浓厚兴趣，讨论了兼容性、未来更新以及后量子密钥在日常使用中的实用性。


## 🚀 应用前景

这可以应用于需要量子抗性安全的企业环境、远程访问解决方案和加密服务，可能通过SaaS或API模式实现商业化。


## 🔧 技术栈

使用Python构建，利用Yubikey的FIDO U2F硬件，并与OpenSSH集成以支持ML-DSA和Ed25519等后量子密钥类型。


## 🎯 上手难度

进阶难度。需要Python 3.8+、YubiKey 4/5/6以及安装特定依赖；提供基本设置指南。


## 👥 目标用户

面向关注安全的开发者、IT专业人士以及需要高级加密解决方案以实现安全远程访问的企业。


## ⚖️ 类似项目对比

竞争对手包括OpenSSH的原生后量子密钥支持和其他基于FIDO U2F的身份验证工具，尽管Yubikey-Agent更专注于后量子SSH。


## 📚 参考链接

- [OpenSSH: Post-Quantum Cryptography](https://www.openssh.org/pq.html)
- [yubikey-agent, Now with Post-Quantum SSH Keys](/go/v1/AZ3AEVeCwRmmaykQxAFS2fXrROrQiVwVqX83r-_fgAeaG4nZsqNm2HhkH4FPNMPf4GiOaEpSLg4TRjWTiqsgsLrW4XbicW3BetwYOLv-SJv0Ug0BGrlUBIvwl4vHPyAFGdx6i8aPSaxeFl1oQ7ujx3S09aCvSo64tovVN0xQenLWqhS_ZlSip03rwvkXYGinKw7CWS_JCej-xQptAw8)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[jwr]: I have been using rsa4096 through the OpenPGP app on my Yubikeys for years (drduh&#x27;s guide). I use them for encrypting backups (to multiple keys), SSH&#x2F;mosh Auth, and other purposes. Well supported, safe for the foreseeable future. What am I missing?

[aborsy]: Does anyone know if openssh will support PQ keys bound to Yubikey, by having the ECC part in Yubikey as a FIDO SK key?

[Liskni_si]: Stock OpenSSH and its ssh-agent support Yubikeys out of the box. Presumably this yubikey-agent extends that to these post-quantum key types, but I&#x27;d love to see a discussion (a FAQ entry) explaining whether this will be upstreamed (and if not - why).

[rao-v]: It’s a bit unfortunate that despite us thinking about the whole post quantum hybrid problem for some years now, “new” hardware is still hamstrung like this: “For a fancy new YubiKey 6 we generate: an ssh-mldsa44-ed25519 key with the ML-DSA-44 part in hardware (since the Ed25519 part is perfunctory once ML-DSA is in hardware); and an ecdsa-sha2-nistp384 key in hardware” Surely new hardware should have expected needing to support ML-DSA-44 and P384 (fine ed25519) in hardware? Also given the ori...

</details>
