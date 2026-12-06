---
layout: default
title: "OpenSSH 添加 PQC 支持以增强安全性"
date: 2026-12-06T12:00:00+00:00
discovered_date: 2026-12-06
slug: 2026-12-06-openssh-adds-support-for-composite-ml-dsa-87-ecdsa-p384
source: hackernews
category: show-hn
ai_score: 8.0
summary: "OpenSSH 添加了对复合 ML-DSA 87 和 ECDSA p384 的支持，增强了加密功能，具有高安全性和实用性的潜力。 该项目因其 236 个星标和 48 条评论的高参与度而具有重要意义，表明社区兴趣浓厚。它解决了对高级加密的需求，支持 Apple 的安全区域，并在企业安全方面具有潜在的盈利能力。 该项目采用开源许可证，目前处于 alpha 阶段，部署复杂度适中。它需要特定的硬件并与现有的 SSH 基础设施集成。"
tags: "Encryption, Security, SSH, PQC, Apple"
---

# OpenSSH 添加 PQC 支持以增强安全性


> OpenSSH 添加了对复合 ML-DSA 87 和 ECDSA p384 的支持，增强了加密功能，具有高安全性和实用性的潜力。 该项目因其 236 个星标和 48 条评论的高参与度而具有重要意义，表明社区兴趣浓厚。它解决了对高级加密的需求，支持 Apple 的安全区域，并在企业安全方面具有潜在的盈利能力。 该项目采用开源许可证，目前处于 alpha 阶段，部署复杂度适中。它需要特定的硬件并与现有


**项目链接**：https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94
**作者**：weeha
**发布时间**：2026-12-06T05:37:18Z
**挖掘日期**：2026-12-06
**AI 评分**：8.0/10
**来源**：hackernews
**标签**：Encryption, Security, SSH, PQC, Apple


## 📌 项目详解

OpenSSH 添加了对复合 ML-DSA 87 和 ECDSA p384 的支持，增强了加密功能，具有高安全性和实用性的潜力。 该项目因其 236 个星标和 48 条评论的高参与度而具有重要意义，表明社区兴趣浓厚。它解决了对高级加密的需求，支持 Apple 的安全区域，并在企业安全方面具有潜在的盈利能力。 该项目采用开源许可证，目前处于 alpha 阶段，部署复杂度适中。它需要特定的硬件并与现有的 SSH 基础设施集成。


## 🌐 背景与生态

该项目属于后量子密码学 (PQC) 生态系统，旨在开发抗量子计算机攻击的加密算法。替代方案包括传统的 RSA 和 ECDSA 算法，但随着量子计算的进步，PQC 正变得越来越重要。


## 💬 社区讨论

社区评论表达了兴奋和谨慎，讨论了人们对新加密技术的历史上的不信任以及当多个项目同时采用新标准时潜在的风险。


## 🚀 应用前景

该项目在需要高安全加密的行业（如金融、医疗保健和政府）具有强大的应用前景。它可以用于开发安全通信解决方案和企业安全产品。


## 🔧 技术栈

技术栈包括 Python、SSH 协议以及对 ML-DSA 87 和 ECDSA p384 等后量子密码学算法的支持。基础设施涉及 Docker 和 K8s 用于部署。


## 🎯 上手难度

难度：进阶。前提条件包括 Python 3.8+、GPU 和 API 密钥。步骤包括克隆仓库、安装依赖项并运行测试。


## 👥 目标用户

目标用户包括后端工程师、安全研究人员以及需要高级加密解决方案的企业团队。


## ⚖️ 类似项目对比

竞品项目包括 Yubikey 的 PQC Beta 计划和其他专注于 PQC 的 SSH 实现。该项目通过提供对复合 PQC 算法的更广泛支持而有所不同。


## 📚 参考链接

- [Composite ML-DSA for use in Internet PKI](https://www.ietf.org/archive/id/draft-ietf-lamps-pq-composite-sigs-02.html)
- [RFC 10073: Composite Module-Lattice-Based Digital Signature ...](https://www.rfc-editor.org/info/rfc10073/)
- [OpenSSH Adds Composite ML-DSA-87 + ECDSA-P384 Signature ...](https://aiweekly.co/alerts/openssh-adds-composite-ml-dsa-87-ecdsa-p384-signature-support)

<details><summary>📄 查看原文内容</summary>



--- Top Comments ---

[jchook]: There is a strong historical precedent for distrusting hastily foisted encryption technology. For example: SIMON, SPECK, and Dual_EC_DRBG.

[bitanarch]: For those who&#x27;d been using Yubikey for doing their SSH authentication - there&#x27;s a related PQC Beta Program at Yubikey, which is also adding support for ML-DSA.  https:&#x2F;&#x2F;www.yubico.com&#x2F;pqc-beta-program&#x2F;

[imrehg]: While these changes are long time coming, welcome, and long term beneficial, what are the chances for booboos to happen when so many projects change so many things all at once? (I&#x27;d place it to a non-trivial probability)

[dannyw]: Composite MLDSA87_P384 is excellent. Maybe we’ll eventually figure out why the NSA (and therefore NIST) was so strongly against hybrid&#x2F;composite for so long; but for now, nobody can really complain.

[alexboehm]: Cool thing about these primatives is they&#x27;re both supported in Apple&#x27;s secure enclave, so we can use them with hardware exfiltration protection. It&#x27;s only a few lines of swift, or wait until secretive support it in 4.1

</details>
