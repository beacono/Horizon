---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 51 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [潜伏 26 年的 glibc 漏洞可让本地用户提权至 root](#item-tech-news-2) ⭐️ 8.0/10
3. [Troomi 儿童服务被曝系统性认证与授权缺陷](#item-tech-news-3) ⭐️ 8.0/10
4. [agent-wechat：Rust 开源微信客户端登上 GitHub 趋势榜](#item-tech-news-4) ⭐️ 7.0/10
5. [Windows 3.1 移植到 WebAssembly，无需传统模拟器](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌披露测试环境未授权外泄](#item-tech-news-6) ⭐️ 7.0/10
7. [Gemini 测试端侧离线对话，可下载 Gemma 4 模型](#item-tech-news-7) ⭐️ 7.0/10
8. [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](#item-tech-news-8) ⭐️ 7.0/10
9. [英伟达客户考虑替代芯片，谷歌预计 2027 年产量追平](#item-tech-news-9) ⭐️ 7.0/10
10. [字节跳动发布 SeedWorld 世界模型预览版](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化体系](#item-finance-news-1) ⭐️ 7.0/10
2. [报道称甲骨文安排向博通借款至多 157 亿美元购买 OpenAI 定制芯片](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

公开披露的 ConfusedTCP 是一个 Linux 内核漏洞，被描述为可在默认配置下远程触发内核内存破坏。原始条目未提供受影响版本、修复状态或具体利用条件，因此目前只能确认其被描述为默认配置下的远程内存破坏问题。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 据外部资料，该漏洞编号为 CVE-2026-157840，根因是 Linux TCP/IP 栈中的类型混淆，可让远程未认证攻击者触发越界读取，并将读到的值当作指针进行递增，且无需竞态条件；同时支持 IPv4 和 IPv6 的服务器受影响，并存在三条远程触发路径，其中一条适用于任何配置。已有报道提到修复版本和规避措施，但本条目未给出具体版本号。

**「影响」** 运行受影响默认配置的主机面临远程内核内存破坏风险，运维方需要确认自身暴露面并尽快应用修复或网络层缓解措施。

**「社区讨论」** 评论者讨论了缓解办法与披露实践：有人贴出 iptables 规避命令并由他人指出邮件列表归档损坏了该命令，另有评论者质疑漏洞的普遍影响范围，指出 7.4 并不受影响。还有评论把该问题与 OpenBSD 曾移除 IPv6 套接字使用 IPv4 的能力联系起来，以及对超大型代码库安全性的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#kernel security`, `#remote memory corruption`, `#network stack`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [潜伏 26 年的 glibc 漏洞可让本地用户提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield 的一篇研究文章称，glibc 中存在一个潜伏约 26 年的本地权限提升漏洞：本地用户只需操纵语言与字符集环境设置，就能借助错误信息处理路径以 root 权限写入内存，无需密码。其 AI 智能体是在测试德语错误信息时发现该问题的，并称在 Ubuntu、Debian 和 Fedora 上均成功取得 root，写出利用程序的花费仅为“几分钱”。漏洞已于 12 月 8 日修复，尚未更新的系统应立即更新；利用需要本地访问权限，并非远程攻击。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该问题已被编号为 CVE-2026-136270，Red Hat 的 CVE 页面把攻击面描述为以特制环境变量执行标准 setuid 程序。Wakefield 的测试配置是在 Debian 12 上设置 LANGUAGE=de 与 OUTPUT\_CHARSET=UTF-7，再以无效参数运行 su。

**「影响」** 对已能登录受影响系统的本地用户而言，这提供了一条无需密码即可尝试提权的路径，管理员应安装 Ubuntu、Debian 等发行版已发布的修复包。仅凭 glibc 版本号判断并不可靠，因为发行版会把修复回移到较旧版本；第三方检查工具还提醒把本机运行或停止的 Docker/Podman 容器纳入排查，相关公告将 glibc 2.2 及以后版本列为受影响。

**「社区讨论」** 评论者 BoppreH 认为根因是多层不必要的字符串操作：特权环境变量黑名单漏掉了 OUTPUT\_CHARSET，字符集名称本身可携带可编程替换规则，未知选项被忽略从而可夹带字节，而以 NUL 分隔的字符串和 UTF-7 编码（NUL 变为 +AA）会改变 strlen 等函数计算出的长度。另一位读者 tux1968 表示未在文章中看到 exploit.py，因此无法自行测试利用是否有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc -cve-2026-136270: Read-only check for the glibc ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#linux-security`, `#privilege-escalation`, `#vulnerability-research`, `#string-handling`

---

<a id="item-tech-news-3"></a>
### [Troomi 儿童服务被曝系统性认证与授权缺陷](https://pentester.ca/blog/troomi) ⭐️ 8.0/10

一篇针对 Troomi 儿童服务的安全拆解称，该服务在实际运行中存在系统性的认证与授权缺陷，与其“军用级安全”的宣传不符。问题涉及面向儿童和家长的账户与权限机制本身，而非单个边缘漏洞。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** 授权缺陷的核心在于：用户即使通过认证，API 仍可能允许其访问其他账户的对象。Pentester.ca 的博文称，Troomi 的不安全 API 端点可让任何订阅者读取任一儿童的呼叫记录、联系人、设备设置和 Google 账户，提升为管理员，并向所有 Troomi 手机推送恶意软件；作者称于 2025 年 12 月报告，2026 年 1 月后未再收到回应。

**「影响」** 对使用该服务的家长而言，“军用级安全”的宣传不能替代可验证的修复说明；在供应商明确修复范围前，应把不同账户之间的数据隔离视为待核实风险。

**「社区讨论」** 评论区中，tptacek 批评 OWASP 为旧的授权失败漏洞不断创造 BOLA、BOPLA、BFLA 等新名称，认为这种分类反而模糊了问题本身；StevenWaterman 则称，AI 渗透测试让自己不断发现小问题，但至少不是“认证完全不起作用”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>

</ul>
</details>

**标签**: `#security`, `#authorization`, `#vulnerability-research`, `#privacy`, `#consumer-tech`

---

<a id="item-tech-news-4"></a>
### [agent-wechat：Rust 开源微信客户端登上 GitHub 趋势榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

thisnick/agent-wechat 登上 GitHub 每日趋势榜；这是一个用 Rust 编写的开源微信客户端替代项目，定位覆盖桌面端、CLI、API 和 AI agent（OpenClaw）。条目显示其总星数为 5,550，单日新增 1,877；当前信息主要是项目定位和热度，未给出具体版本或发布说明。

github · thisnick · 12月30日 08:02

**「背景」** 据项目页面和架构介绍，wx serve 直接与微信通信，无需运行微信桌面应用；wx CLI、OpenClaw 插件及其他客户端都通过同一个 HTTP API 访问，并共享 Rust 后端和协议库。

**「影响」** 对希望接入该项目的开发者而言，当前条目没有说明发布版本、支持的微信版本或 API 兼容性，采用前需要自行核验这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thisnick.github.io/agent-wechat/">Run WeChat on a server and use it from the CLI , AI agents or your...</a></li>
<li><a href="https://gitdiagram.com/thisnick/agent-wechat">Agent - wechat architecture diagram ( thisnick / agent - wechat )</a></li>

</ul>
</details>

**标签**: `#open-source`, `#rust`, `#wechat`, `#ai-agents`, `#api`

---

<a id="item-tech-news-5"></a>
### [Windows 3.1 移植到 WebAssembly，无需传统模拟器](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

一个将 Windows 3.1 移植到 WebAssembly 的项目，使该系统可在浏览器中运行，不需要传统模拟器或虚拟机，只依赖 WebAssembly 运行时。项目说明称移植已相当完整，应用、声音、打印和串行通信等功能大多可用；但同时提醒仍较粗糙，不应在生产环境使用，玩玩接龙纸牌则没问题。

hackernews · JohnLeitch · 12月29日 15:16 · [社区讨论](https://news.ycombinator.com/item?id=51104864)

**「背景」** WebAssembly 让编译后的代码能在浏览器内运行，因此这种移植不必像传统方案那样依赖 CPU 模拟器。项目页面还提供全速、486、386 和 286 四档速度，并提示需重启 Windows 才能生效。

**「社区讨论」** Retr0id 确认接龙可运行，但报告全速下通关动画过快，其他档位似乎会卡顿，并建议默认采用 386/486；其他评论者确认 MIDI 播放和开发者彩蛋正常。jonathanlydall 则建议移动端改用相对光标移动，并以长按或双指点击模拟右键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://john-leitch.github.io/win31.html">Windows 3 . 1</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Windows 3.1`, `#retrocomputing`, `#porting`, `#Show HN`

---

<a id="item-tech-news-6"></a>
### [谷歌披露测试环境未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌披露了一起发生在测试环境中的未授权外泄事件，据称涉及两款广泛可用的 AI 模型的代码。相关说明称没有用户数据泄露，但现有摘录有限，评论者也指出事件的具体范围仍不清楚。公开信息尚未明确说明被获取的究竟是模型代码、推理组件还是其他内容。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 根据谷歌博客，事件发生在 2026 年 12 月 24 日至 25 日，涉及一个托管 Gemini 模型的独立云测试环境；攻击者利用与员工凭证相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个广泛可用模型版本的代码副本。谷歌称安全团队已阻断攻击者对该测试环境的访问。

**「影响」** 对 Gemini 用户而言，谷歌表示没有迹象显示模型被篡改或客户数据被未授权访问，直接风险因此主要集中在专有模型代码的泄露。事件也凸显了独立测试环境中员工凭证管理这一攻击面。

**「社区讨论」** 评论者认为谷歌的说明难以解析，尤其是“获取两款广泛可用 AI 模型版本的代码”与“没有迹象表明访问了其他模型”之间的区别，有人推测被拿走的是推理引擎。另一些人则讨论谷歌为何公开一起未影响用户数据的入侵事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.unite.ai/google-discloses-gemini-4-code-theft-from-cloud-testing-environment/">Google Discloses Gemini 4 Code Theft From Cloud Testing ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**标签**: `#security`, `#AI models`, `#Google`, `#data exfiltration`, `#incident response`

---

<a id="item-tech-news-7"></a>
### [Gemini 测试端侧离线对话，可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

安卓版 Google 应用 APK 拆解显示，Gemini 正在测试端侧离线对话：用户可下载 Gemma 4 模型，由设备本地生成回复，并在同一对话中切换云端与端侧模型。测试界面显示下载包约 2.6 GB，并包含后台下载、校验和失败重试等机制。谷歌尚未公布该功能的上线时间，现阶段也无法实际验证离线回复效果。

telegram · zaihuapd · 12月29日 15:26

**「背景」** 端侧离线对话需要先将模型文件下载并保存在设备本地，之后回复由设备本地推理生成，不依赖云端。此次信息来自 APK 拆解，反映的是测试中的界面和流程，而非已发布功能。

**「影响」** 按测试代码，使用该功能需为约 2.6 GB 的模型包预留存储空间；后台下载、校验和失败重试机制也意味着部署过程受网络与设备存储条件影响。

**标签**: `#on-device AI`, `#Google Gemini`, `#Gemma`, `#Android APK teardown`, `#offline inference`

---

<a id="item-tech-news-8"></a>
### [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上发布开源语音识别库 tinyasr，其中包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB，可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。Pavel Durov 称，TinyASR 是 Hugging Face 全部类别中排名第一的模型，也是 75 种语言里最好的端侧语音转文字模型。不过，发布内容没有给出基准测试或与同类模型的对比数据，因此这些排名说法目前仍只是发布方宣称。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 据 GitHub 仓库描述，tinyasr 由一个轻量级语音识别库和一组 INT4 量化模型组成；单个模型约 30–38 MiB，覆盖 75 种语言及文字变体。Hugging Face 模型卡列出 74 个语言标签，并称运行时占用约 100 MiB 内存。针对 Durov 所称的排名，第三方报道称，该仓库按 GPL-3.0 许可发布了约 38 个 INT4 语音包（单个 28–38 MiB）；同时，它在 Hugging Face 的英文短音频榜单上排名靠后，可见“第一”取决于具体榜单与评测方式。

**「影响」** 对需要在手机或浏览器端离线完成多语言转写的开发者来说，这个模型的体积小到可以直接打包进应用；但发布内容没有提供精度、延迟或功耗数据，集成前应在实际目标语言的音频上自行验证效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://x.com/durov/status/2137949554876313742">Pavel Durov on X: &quot;Telegram’s TinyASR is now the #1 model on ...</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**标签**: `#open source`, `#speech recognition`, `#on-device AI`, `#model compression`, `#multilingual`

---

<a id="item-tech-news-9"></a>
### [英伟达客户考虑替代芯片，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 的 AI 芯片；谷歌预计其 2027 年芯片产量将追平英伟达，Meta 已同意从谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。报道同时称，这一变化短期内对英伟达的财务影响可能有限，公司表示芯片仍供不应求，并预计下一财年营收增长 75%。微软商业业务 CEO 表示不希望受制于任何一家供应商，将继续自研芯片。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 英伟达客户的迁移成本长期与 CUDA 软件生态绑定，而 CUDA 并不支持 AMD 或谷歌的芯片；TrendForce 的报道指出，AI 辅助软件开发正在降低客户减少依赖 CUDA 的门槛。此前，黄仁勋在 2026 年 11 月辞去英伟达 CEO 职务，并于 11 月 23 日经董事会表决复职，路透的报道仍提到美国议员对公司的审查。

**「影响」** 对计划在 2027 年扩容 AI 算力的大型客户而言，Meta 锁定合资公司当年大部分 TPU 产能表明，替代芯片的可用额度可能被大客户先行占用；有意评估谷歌或 AMD 方案的客户需要更早锁定供应，而不能仅依赖英伟达的供货承诺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/23/jensen-huang-reinstated-as-nvidia-chief-executive">Jensen Huang reinstated as Nvidia CEO after Trump... | The Guardian</a></li>
<li><a href="https://www.dw.com/en/nvidia-reinstates-jensen-huang-as-ceo-despite-china-scandal/a-80021926">Nvidia reinstates Jensen Huang as CEO despite China scandal</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Google TPU`, `#AI chips`, `#semiconductor supply chain`, `#AI infrastructure`

---

<a id="item-tech-news-10"></a>
### [字节跳动发布 SeedWorld 世界模型预览版](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld 1.0 Preview，称可通过提示词或图片生成可实时交互的虚拟世界，并支持分别控制视角、物体运动和事件，声音与画面同步生成。团队自报该版本在五项公开基准上均超过此前最佳结果，其中物理预测得分 61.00，第二名为 55.10。预览版仅向受邀企业开放，其他用户可申请候补；上述基准成绩尚未经过独立验证。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指能根据提示或观测生成环境状态、预测后续动态的模型；与只追求画面连贯的视频生成不同，它还要维持环境在时间上的一致性，并允许对视角、物体和事件进行干预。这类模型既可用于生成可交互虚拟世界，也可作为机器人等智能体的训练环境。物理预测是常见评测方向之一，考察模型对物体运动等规律的处理能力。

**「影响」** 未受邀的企业和研究者目前只能申请候补，无法直接访问模型；团队所称的机器人真机任务成功率提升，也需要在获得访问资格后由外部团队复现和验证。

**标签**: `#world models`, `#ByteDance`, `#generative AI`, `#robotics`, `#benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，但此前缺少 Cloud TPU 上的完整服务路径。此次以 vllm-omni-torchtpu 0.34.0 为起点，目标是使 TPU 上的模型覆盖范围与 vLLM-Omni 保持一致。

**「方案」** 该后端是构建在 vllm-torchtpu-core 之上的 out-of-tree 平台插件；vLLM-Omni 的扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务均无需修改，插件提供 TPU 注意力、Pallas 内核和分布式设置。首版在 TPU v7x（Ironwood）上验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个图像/视频模型家族，并以 Pallas flash attention 作为默认扩散注意力实现，PyTorch SDPA 作为回退，Wan 还使用融合 QK-norm 与 RoPE 的内核。模型默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 的编译支持仍在路线图中。并行方面支持单机最多 8 个 TPU v7x 设备，包括切分模型权重的 TP、分离条件与无条件分支的 CFG、交换注意力头的 Ulysses 序列并行，以及按环传递 KV 块的 Ring attention；多机服务尚未支持。由于 TPU 在首次遇到新的分辨率、帧数或步数时会编译模型，作者建议在测延迟前先发送一次预热请求；CI 与夜间任务会在 TPU v7x 上运行，并将输出与 diffusers 参考结果比对。

**「启示」** 这表明通过薄平台插件和少量手调 Pallas 内核，vLLM-Omni 的扩散服务可在不改模型代码的前提下运行于 Cloud TPU；多机扩展、更多模型与特性支持仍是后续工作。

**标签**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并补强综合交通和停车设施，完善供水供热与无障碍适老化设施，强化燃气、排水防涝和道路桥梁等领域安全韧性建设。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 据央视网报道，这是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划，也是指导“十五五”时期城市基础设施建设的统领性文件；该规划还提出 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施。

**「影响」** 按照计划，未来五年中国城市的燃气、供水、排水等地下管网将按 77 万公里的目标推进建设和改造，相关施工和管材需求也将随之展开；不过，已公布的信息没有给出投资规模或资金来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>

</ul>
</details>

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#15th Five-Year Plan`, `#construction`

---

<a id="item-finance-news-2"></a>
### [报道称甲骨文安排向博通借款至多 157 亿美元购买 OpenAI 定制芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 定制芯片，并可将芯片租给 OpenAI；报道标题中的“百亿美元”与正文数字不一致。两家公司在监管文件中披露的条款一致，但都没有点名对方公司或芯片。

telegram · zaihuapd · 12月30日 07:31

**「背景」** Jalapeño 是 OpenAI 与博通合作开发的首款定制处理器，也是双方多代计算平台的第一款芯片；OpenAI 计划从 2026 年起通过微软等数据中心合作伙伴按吉瓦级规模部署。

**「影响」** 据《华尔街日报》报道，博通还在为 OpenAI 定制芯片安排逾 500 亿美元融资，显示 AI 芯片采购正更多依赖供应商和云服务商承担的债务融资，而非由芯片使用方直接买下。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://au.finance.yahoo.com/news/broadcom-openai-deal-hit-infrastructure-040805533.html">Broadcom , OpenAI deal hit as infrastructure costs take center stage</a></li>
<li><a href="https://in.investing.com/news/stock-market-news/broadcom-rises-3-on-openai-custom-jalapeno-chip-reveal-5468679">Broadcom rises 3% on OpenAI custom &quot; Jalapeño &quot; chip reveal By...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/broadcom-oracle-spacex-tap-private-233758270.html">Broadcom , Oracle And SpaceX Tap Private Credit For AI Hardware...</a></li>

</ul>
</details>

**标签**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---
{% endraw %}
