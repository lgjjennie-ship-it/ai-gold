---
layout: default
title: "AI掘金: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 151 条内容中筛选出 15 条重要资讯。

---

1. [AI 驱动的视频克隆和编辑工具](#item-1) ⭐️ 9.0/10
2. [Moli：基于 Rust 的 AI 代理无头浏览器](#item-2) ⭐️ 9.0/10
3. [QM：多人智能体 harness](#item-3) ⭐️ 9.0/10
4. [OpenBot：开源 AI 机器人框架](#item-4) ⭐️ 9.0/10
5. [Openbot：本地 AI 工作空间](#item-5) ⭐️ 9.0/10
6. [本地 AI 办公套件](#item-6) ⭐️ 9.0/10
7. [Octop：自托管 AI 助手](#item-7) ⭐️ 9.0/10
8. [跨平台 AI 代理](#item-8) ⭐️ 9.0/10
9. [反 AI 内容过滤工具](#item-9) ⭐️ 9.0/10
10. [安卓设备端 AI 自动化代理](#item-10) ⭐️ 9.0/10
11. [GPU 加速 TLA+模型检查](#item-11) ⭐️ 9.0/10
12. [开源吉他练习工作室，带 stems 提取和 NAM 设备](#item-12) ⭐️ 8.0/10
13. [Pryzmera：GPU 加速的 CAD PDF 查看器](#item-13) ⭐️ 8.0/10
14. [OpenSSH 后量子密码实现](#item-14) ⭐️ 8.0/10
15. [使用 LLM 和形式验证进行量子算法](#item-15) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [AI 驱动的视频克隆和编辑工具](https://github.com/hypit-ai/hypit) ⭐️ 9.0/10

Hypit 利用 AI 克隆和编辑视频，通过交换面部、文字和补充画面，能够通过一条命令快速创建多个视频变体。 该项目拥有 32k 星和 3.8k 分支的高人气，通过创新方法解决了视频创作的痛点，并具有通过 SaaS 或 API 模型明确的市场化潜力。 该项目在 MIT 许可证下，处于生产成熟度，部署复杂度适中，需要 Python 和 ffmpeg。它与 LLM 集成，用于文本到视频的转换。

github · hypit-ai · 12月2日 07:40

**背景**: 视频编辑中的生成式 AI 正在发展，像 Adobe Firefly 和 HeyGen 这样的工具使创意内容生成成为可能。Hypit 脱颖而出，提供了用于工作流自动化的智能代理 AI。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.adobe.com/products/firefly.html">Adobe Firefly - Free Generative AI for Creatives</a></li>
<li><a href="https://www.heygen.com/blog/ai-video-generator?from=moviola">AI Video Generator for Text , Audio &amp; Spokesperson | HeyGen</a></li>

</ul>
</details>

**社区讨论**: 社区对项目的功能感到兴奋，关于面部交换和文本到视频集成的功能有活跃的讨论。

**标签**: `#AI`, `#Video`, `#Agent`, `#Generative-AI`, `#Video-Editing`

---

<a id="item-2"></a>
## [Moli：基于 Rust 的 AI 代理无头浏览器](https://github.com/lexmount/moli) ⭐️ 9.0/10

Moli 是一个轻量级、快速且高度兼容的基于 Rust 的无头浏览器，专为 AI 代理设计，用于自动化网页交互和抓取任务。 Moli 凭借 24,820 个星标和活跃的开发状态脱颖而出，解决了 AI 代理需要快速、可靠且兼容性强的浏览器的痛点。它通过 SaaS 或 API 具有明确的盈利潜力。 Moli 采用 MIT 许可证，目前处于生产成熟度，部署复杂度适中。它需要 Rust 并与 AI 代理框架良好集成。

github · lexmount · 12月3日 02:23

**背景**: 无头浏览器对于 AI 代理自动化网页任务至关重要。传统的解决方案如 Puppeteer 或 Playwright 通常速度慢或依赖 Python，使得基于 Rust 的 Moli 成为一个新颖的替代品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Headless_browser">Headless browser - Wikipedia</a></li>
<li><a href="https://rust-lang.org/">Rust Programming Language</a></li>

</ul>
</details>

**社区讨论**: 社区反馈积极，讨论集中在性能改进和为更好 AI 集成提出功能请求上。

**标签**: `#AI`, `#Agent`, `#Browser`, `#Headless`, `#Rust`

---

<a id="item-3"></a>
## [QM：多人智能体 harness](https://github.com/yc-software/qm) ⭐️ 9.0/10

QM 是一个专为团队协作设计的多人智能体 harness，支持并行执行和动态任务分配。它使用 TypeScript 构建，并利用 AI 智能体协同工作，与人类共同实现共享目标。 QM 因其超过 16k 星和 2k 分叉的高人气、近期活动以及通过促进 AI 驱动的协作解决团队实际问题而具有重要意义。它通过团队协作工具的 SaaS 模式具有明确的盈利潜力。 QM 采用开源许可证，目前处于生产成熟度，部署复杂度适中。它需要在 TypeScript 环境下运行，并具有 AI 智能体的集成点。

github · yc-software · 12月3日 03:17

**背景**: 多人智能体 harness 是一个 AI 智能体协调以实现共享目标的系统，增强了团队协作。QM 在这一领域代表了显著的进步，超越了单一智能体的自动化，实现了并行执行和动态任务分配。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.neura.market/blog/multiplayer-agent-harness-how-ai-orchestrates-team-work-in-2026">Multiplayer Agent Harness : How AI Orchestrates... | Neura Market</a></li>
<li><a href="https://www.innotechdevelopment.com/insights/multiplayer-ai-agents-are-here-what-qm-means-for-product-teams">Multiplayer AI Agents Are Here: What QM... | Innotech Development</a></li>
<li><a href="https://asibiont.com/en/blog/qm-multiplayer-kharness-dlya-agentov-novaya-fishka-vibe-coding-o-kotoroy-govoryat-vse">QM: Multiplayer Agent Harness for Work — How... — ASI Biont Blog</a></li>

</ul>
</details>

**社区讨论**: 社区高度参与，围绕功能、错误报告和集成指南有活跃的讨论。人们非常关注 QM 如何用于提高团队生产力和协作。

**标签**: `#AI`, `#Agent`, `#Team`, `#Collaboration`, `#Tools`

---

<a id="item-4"></a>
## [OpenBot：开源 AI 机器人框架](https://github.com/CopilotKit/OpenBot) ⭐️ 9.0/10

OpenBot 是一个用 TypeScript 构建的开源、可自托管的 AI 机器人框架，旨在生产就绪和可定制，可集成任何代理、模型或工具。 OpenBot 凭借 14,548 个星标获得了显著的关注，解决了 AI 机器人定制化的痛点，提供了一个新颖、可扩展的解决方案，并具有清晰的 SaaS 潜力。 OpenBot 在开源许可证下，生产就绪，但部署复杂度中等，需要特定的硬件或计算资源以实现最佳性能。

github · CopilotKit · 12月3日 03:15

**背景**: AI 机器人框架正在向提供更多定制和自托管选项的方向发展，超越封闭式解决方案。OpenBot 通过提供一个灵活的、开源的替代方案，契合这一趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://open.bot/">OpenBot by CopilotKit | AI coworkers on your terms</a></li>
<li><a href="https://www.langchain.com/resources/ai-agent-frameworks">The best AI agent frameworks in 2026 - langchain.com</a></li>

</ul>
</details>

**社区讨论**: 社区情绪积极，开发者对定制和自托管功能感到兴奋，尽管有些人要求更多文档和集成指南。

**标签**: `#AI`, `#Agent`, `#Customizable`, `#Open-Source`, `#SaaS`

---

<a id="item-5"></a>
## [Openbot：本地 AI 工作空间](https://github.com/nightly-labs/openbot) ⭐️ 9.0/10

Openbot 是一个本地优先的桌面工作空间，专为持久 AI 队友设计，支持 Codex、Claude 和 Grok，具有任务队列和文件共享功能。 Openbot 凭借 13,791 个星标和 1,310 个分支获得了显著的关注，解决了开发者对专用 AI 工作空间和协作功能的需求。 Openbot 采用 MIT 许可证，已投入生产，部署复杂度适中，需要在本地环境中运行，并使用 Electron 实现桌面功能。

github · nightly-labs · 12月3日 03:17

**背景**: Openbot 利用了本地优先 AI 工具的兴起趋势，填补了开发者寻求持久 AI 协作而无需依赖云的空白。

<details><summary>参考链接</summary>
<ul>
<li>Introducing Codex - OpenAI</li>

</ul>
</details>

**社区讨论**: 社区高度参与，围绕功能请求、错误报告和与各种 AI 模型的集成展开了积极讨论。

**标签**: `#AI`, `#Agents`, `#Desktop`, `#Local-First`, `#Collaboration`

---

<a id="item-6"></a>
## [本地 AI 办公套件](https://github.com/genspark-ai/genoffice) ⭐️ 9.0/10

一个开源的 AI 办公套件，内置 AI 代理，用于本地编辑.docx、.xlsx、.pptx 文件。它支持多种编辑器，并与 Claude Code 和 Codex 等 AI 代理集成。 拥有 13k 星和 1.8k 分支的高人气，近期活跃，解决了开发者对本地 AI 办公套件的需求痛点。通过 SaaS 或高级功能具有变现潜力。 采用 MIT 许可证，处于生产阶段，部署复杂度适中。需要 Node.js 和 Electron，支持 macOS、Windows 和 Linux。

github · genspark-ai · 12月2日 13:54

**背景**: 办公套件中的 AI 代理自动化任务并提高生产力。genoffice 填补了本地 AI 办公工具的空白，与云服务替代品竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=xaZCSTgfRKQ">AI Agents Run This Entire 3D Office | Agentic AI ... - YouTube</a></li>
<li><a href="https://www.udemy.com/course/ai-agents-llms-2026-ai-agents-explained/">AI Agents &amp; LLMs 2026: AI Agents Explained</a></li>

</ul>
</details>

**社区讨论**: 社区表现出兴奋，要求更多功能和集成。开发者正在探索其在本地 AI 工作流程中的潜力。

**标签**: `#AI`, `#Office`, `#Agent`, `#CLI`, `#Local`

---

<a id="item-7"></a>
## [Octop：自托管 AI 助手](https://github.com/TencentCloud/Octop) ⭐️ 9.0/10

Octop 是一个自托管的 AI 助手，专为多用户和多智能体交互设计，使用 Python 语言，并针对自托管 AI 的多用户和多智能体能力这一细分领域。 Octop 值得关注，因为它在高人气的自托管 AI 助手领域拥有 12,749 个星标和 1,843 个分支，活动频繁，并具有作为 SaaS 或企业解决方案的清晰盈利潜力。 Octop 采用开源许可证，目前处于生产成熟度，部署复杂度适中，硬件要求较高，适合集成到现有系统中。

github · TencentCloud · 12月3日 03:18

**背景**: 自托管 AI 助手因用户寻求数据隐私和控制而日益受到关注。Octop 通过支持多用户和多智能体交互填补了这一空白，利用了本地 AI 处理的进步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qwe.edu.pl/tutorial/personal-ai-assistant-self-hosted/">Self - Hosted Personal AI Assistant : A Beginner’s Real Guide</a></li>
<li><a href="https://www.myfigaro.ai/blog/self-hosted-ai-assistant">Self - hosted AI assistant : keep your data on your own machine | Figaro</a></li>
<li><a href="https://www.jeeviacademy.com/self-hosting-your-own-ai-assistant-using-docker-a-complete-beginner-to-advanced-guide/">Self - Hosting Your Own AI Assistant Using Docker... - Jeevi Academy</a></li>

</ul>
</details>

**社区讨论**: 社区表现出兴奋情绪，围绕功能、部署和集成的讨论活跃，表明强烈的兴趣和增长潜力。

**标签**: `#AI`, `#Agent`, `#Self-Hosted`, `#Multi-Agent`, `#Python`

---

<a id="item-8"></a>
## [跨平台 AI 代理](https://github.com/makecindy/cindy) ⭐️ 9.0/10

一个使用 TypeScript 构建的开源 AI 代理，旨在跨多个平台（如 Android、iOS、Windows、macOS 和 Linux）开箱即用。它利用 LLM 进行智能任务执行。 拥有超过 10k 星和 1k 叉，Cindy 作为一个开箱即用的 AI 代理显示出强劲的吸引力。它解决了使用 AI 自动化任务对简单、跨平台解决方案的需求，并具有 SaaS 或 API 盈利潜力。 在 MIT 许可证下，Cindy 处于积极开发中（最后推送于 2026 年 12 月），专注于易用性。它需要 TypeScript，并与 Electron 和 React Native 等平台集成。

github · makecindy · 12月3日 03:19

**背景**: AI 代理是能够自主执行任务的系统，通常使用 LLM 进行决策。Cindy 通过提供一个开箱即用的跨平台代理，填补了这一空白，降低了开发者的进入门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://www.cloudflare.com/learning/ai/what-is-large-language-model/">cloudflare.com/learning/ai/ what - is - large - language - model</a></li>
<li><a href="https://cloud.google.com/ai/llms">Large Language Models (LLMs) with Google AI | Google Cloud</a></li>

</ul>
</details>

**社区讨论**: 社区反馈表明，人们对 Cindy 的易用性和跨平台能力感到兴奋。人们要求提供更多文档和与更多平台的集成。

**标签**: `#AI-Agent`, `#LLM`, `#Open-Source`, `#Cross-Platform`, `#SaaS`

---

<a id="item-9"></a>
## [反 AI 内容过滤工具](https://github.com/miqdadbadjuber/anti-slop) ⭐️ 9.0/10

该 Python 项目为 AI 编码代理提供规则，以过滤掉通用 AI 生成的 UI 设计、文本和代码，使用语言中立的内核和每种语言的具体模式。 该项目因其超过 10k 星和 700+分支的强大吸引力而备受重视，通过提供工具来优化 AI 生成内容，解决了 AI 开发中的关键痛点，并显示出通过 SaaS 或 API 进行货币化的潜力。 该项目在宽松的许可证下，处于生产成熟度，部署复杂度适中，需要 Python 并与 AI 编码代理集成。

github · miqdadbadjuber · 11月29日 20:20

**背景**: 该项目位于 AI 开发生态系统中，解决了通用 AI 生成内容挑战。存在替代方案，但缺乏 Anti-Slop 的具体规则和语言中立性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chromewebstore.google.com/detail/anti-slop-ai-text-design/ncpcedfoegelgakknkglpdlgfeafaico">Anti - Slop : AI Text &amp; Design Detector + Humanizer - Chrome Web Store</a></li>

</ul>
</details>

**社区讨论**: 社区情绪积极，用户对工具改善 AI 编码代理输出的潜力感到兴奋，并请求更多特定于语言的规则。

**标签**: `#AI`, `#Agent`, `#Coding`, `#UI`, `#Design`

---

<a id="item-10"></a>
## [安卓设备端 AI 自动化代理](https://github.com/wangzan101/Mika) ⭐️ 9.0/10

Mika 是一个安卓设备端 AI 代理，使用 LLM 自动操作应用程序和网页，使用 Kotlin 开发，并使用 Jetpack Compose。 Mika 通过高人气（超过 10k 星标，2.3k 分叉）和近期活动，解决了安卓设备在可访问性和自动化方面的真实痛点，并具有通过高级功能或 API 访问的盈利潜力。 Mika 采用 Apache 2.0 许可证，目前处于生产成熟度，部署复杂度适中，主要集成点集中在安卓应用程序和网页服务。

github · wangzan101 · 12月2日 10:14

**背景**: 设备端 AI 代理正因增强隐私和本地数据主权而受到关注，它们正从依赖云的模型中转向。Mika 利用 LLM 直接在安卓设备上自动化任务，这一趋势得益于移动 AI 的兴起。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sallystorm.com/on-device-ai-agents-boosting-privacy-local-data-sovereignty/">On - Device AI Agents : Boosting Privacy &amp; Local Data Sovereignty...</a></li>
<li><a href="https://blog.automatedsalesmachine.com/are-local-ai-agents-future/">Are Local AI Agents the Future? Inside the Coming Wave of...</a></li>
<li><a href="https://www.promptingguide.ai/research/llm-agents">LLM Agents | Prompt Engineering Guide</a></li>

</ul>
</details>

**社区讨论**: 社区反应积极，开发者对可访问性功能和自动化能力表示兴奋，尽管有些人要求更多集成选项。

**标签**: `#AI-Agent`, `#Android`, `#Automation`, `#LLM`, `#Accessibility`

---

<a id="item-11"></a>
## [GPU 加速 TLA+模型检查](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) ⭐️ 9.0/10

Warpspec 利用 GPU 加速 TLA+模型检查，通过将模型编译成固定大小、位打包的 Rust，实现了比传统方法快 4,600 倍的加速。 该项目因其高参与度和强烈的社区兴趣而具有重要意义，解决了 TLA+模型检查的主要痛点，并具有明确的 SaaS 或 API 盈利路径。 该项目采用开源许可证，目前处于生产成熟度，部署复杂度适中，除需要功能强大的 GPU 外，没有特定的硬件要求。

hackernews · praveenperera · 12月2日 15:51 · [社区讨论](https://news.ycombinator.com/item?id=50730725)

**背景**: TLA+模型检查传统上很慢，对开发者来说是一个痛点。Warpspec 通过利用 GPU 加速来解决这一问题，这是并行计算进步趋势下的一个发展方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/TLA+">TLA+ - Wikipedia</a></li>
<li><a href="https://www.promptzone.com/arlo_suzuki/warpspec-gpu-accelerated-tla-model-checking-at-4600x-speed-5eek">Warpspec: GPU-Accelerated TLA+ Model Checking at 4,600x Speed</a></li>
<li><a href="https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/">TLA+ Model Checking 4,600× Faster on a GPU: PaxosCommit in 3. ...</a></li>

</ul>
</details>

**社区讨论**: 社区评论对速度提升表示兴奋，讨论了潜在的 FPGA 模型检查应用，并提出了对并发检测等功能的请求。

**标签**: `#TLA+`, `#GPU`, `#ModelChecking`, `#Performance`, `#AI`

---

<a id="item-12"></a>
## [开源吉他练习工作室，带 stems 提取和 NAM 设备](https://guitarist.tools/) ⭐️ 8.0/10

该项目提供了一个开源的吉他练习工作室，可以提取 stems 并模拟 NAM 设备，为吉他手提供独特的学习和练习体验。 该项目在 Hacker News 上获得了显著的关注和互动，解决了吉他手提高技能和更有效练习的实际需求。 该项目是开源的，采用宽松的许可证，处于生产阶段。它需要基本的硬件，如吉他 USB 转换器，没有复杂的部署或集成点。

hackernews · mgechev · 12月2日 20:40 · [社区讨论](https://news.ycombinator.com/item?id=50735795)

**背景**: Stems 提取和 NAM 设备在音乐制作和吉他练习中越来越受欢迎，提供更沉浸和有效的学习体验。该项目利用 AI 来增强这些实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://namrig.com/faq/what-is-namrig/">What is NAM Rig? - NAM Rig FAQ</a></li>

</ul>
</details>

**社区讨论**: 社区评论表达了对工具的兴奋和测试的愿望，并建议增加自动 tab 生成和与在线调音网站集成的功能。

**标签**: `#Music`, `#Guitar`, `#AI`, `#Practice`, `#Tools`

---

<a id="item-13"></a>
## [Pryzmera：GPU 加速的 CAD PDF 查看器](https://pryzmera.com/) ⭐️ 8.0/10

Pryzmera 是一款专为交互式渲染复杂 CAD 文档而设计的 GPU 加速 PDF 查看器，将矢量路径转换为三角形以实现快速 GPU 渲染。 Pryzmera 因其在渲染包含数百万矢量路径的大型 PDF 文件方面的高性能而受到关注，解决了 CAD 用户的一个重大痛点，并显示出 SaaS 货币化的潜力。 Pryzmera 采用开源许可证，目前处于生产成熟阶段，部署复杂度低，对硬件的要求仅限于现代 GPU。

hackernews · RedMindZ · 12月2日 15:27 · [社区讨论](https://news.ycombinator.com/item?id=50730306)

**背景**: CAD 行业长期以来一直受慢速 PDF 渲染的困扰，这促使像 Pryzmera 这样的解决方案出现，它们利用 GPU 加速来弥补现有查看器中的性能差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thebigstudio.net/en/ManasPDF">ManasPDF — GPU-accelerated PDF viewer | The Big Studio</a></li>
<li><a href="https://github.com/designOVAcz/gpu-pdf">GitHub - designOVAcz/gpu-pdf: A fast, GPU-accelerated PDF ...</a></li>
<li><a href="https://github.com/SpeedyCoder1192/hw-accel-pdf-viewer">GitHub - SpeedyCoder1192/hw-accel-pdf-viewer: Hardware ...</a></li>

</ul>
</details>

**社区讨论**: 社区评论对 Pryzmera 的性能表示兴奋，一些用户指出其用于工程注释的实用性，而其他人则提出了对保真度和测试的担忧。

**标签**: `#PDF`, `#GPU`, `#CAD`, `#Viewer`, `#Performance`

---

<a id="item-14"></a>
## [OpenSSH 后量子密码实现](https://www.openssh.org/pq.html) ⭐️ 8.0/10

OpenSSH 通过使用 Kyber 和 Dilithium 等算法实现后量子密码，以保护 SSH 密钥免受量子计算威胁。 在量子密码学领域具有高人气，解决了关键的安全需求，并为保护 SSH 密钥提供了一种新颖的方法。 遵循 OpenSSH 的标准许可，处于 alpha 阶段，部署复杂度中等，可与现有 SSH 基础设施进行集成。

hackernews · pmontra · 12月2日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50734745)

**背景**: 由于量子计算对当前加密方法的威胁，后量子密码学正成为一个关键领域。OpenSSH 的实现与 NIST 的 PQC 标准一致，使其当前具有相关性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**社区讨论**: 社区评论显示出不同的反应，一些用户报告了问题，而其他人则赞扬了这项创新。人们对集成和功能请求表现出明确的兴趣。

**标签**: `#Cryptography`, `#SSH`, `#Post-Quantum`, `#Security`, `#OpenSSH`

---

<a id="item-15"></a>
## [使用 LLM 和形式验证进行量子算法](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) ⭐️ 8.0/10

该项目采用大型语言模型（LLM）代理和形式验证技术来发现更高效的量子算法，特别针对 arcsin 计算和核聚变模拟等问题。 它因其高参与度评分和活跃的社区讨论而具有重要意义，表明人们对于新颖的量子计算解决方案非常感兴趣。该方法结合了尖端的 AI 和形式方法，为解决复杂的量子问题提供了一条独特的途径。 该项目处于 alpha 阶段，需要大量的计算资源，特别是 GPU，并且尚未广泛集成到其他系统中。其许可证和部署复杂性未详细说明，但表明这是一个专门的工具。

hackernews · rbanffy · 12月2日 16:20 · [社区讨论](https://news.ycombinator.com/item?id=50731215)

**背景**: 量子计算在算法开发方面面临挑战，传统方法难以处理复杂性。该项目利用 AI 自动化和优化量子算法，利用了在能源和材料科学等量子应用方面日益增长的兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/">Finding faster quantum algorithms with agents and formal verification</a></li>
<li><a href="https://www.academia.edu/169483454/Formal_Verification_of_Quantum_Algorithms_Using_Quantum_Hoare_Logic">(PDF) Formal Verification of Quantum Algorithms Using Quantum ...</a></li>

</ul>
</details>

**社区讨论**: 社区反应不一，有些人对性能改进印象深刻，其他人则对方法的实用性表示怀疑。人们非常感兴趣地看到这种方法应用于更多算法。

**标签**: `#Quantum`, `#AI`, `#Agents`, `#Formal Verification`, `#Algorithms`

---