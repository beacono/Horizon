---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 51 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Ladybird 发布 Windows Alpha 版浏览器引擎](#item-tech-news-1) ⭐️ 8.0/10
2. [agent-sprite-forge：用代理技能生成 2D 游戏美术与可玩浏览器游戏](#item-tech-news-2) ⭐️ 7.0/10
3. [nv-uefi-unlocker 在 UEFI 阶段解锁 NVIDIA 显卡屏蔽单元](#item-tech-news-3) ⭐️ 7.0/10
4. [NIST 后量子密码迁移页面列出 RSA 与 ECC 弃用时间表](#item-tech-news-4) ⭐️ 7.0/10
5. [USB-C 的隐性复杂性与兼容陷阱](#item-tech-news-5) ⭐️ 7.0/10
6. [终端模拟器可被转义序列指纹识别](#item-tech-news-6) ⭐️ 7.0/10
7. [密码学被指为罕见攻击过度优化](#item-tech-news-7) ⭐️ 7.0/10
8. [美五机构呼吁加速后量子密码迁移](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储纪要：多数官员预计进一步加息，部分称 50 个基点可能合适](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局现场督导车企和电池企业账期管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 发布 Windows Alpha 版浏览器引擎](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 浏览器引擎现已面向 Windows 用户提供 Alpha 版本，使这一独立开源项目进入 Windows 桌面平台。该发布目前属于早期构建而非成熟稳定版；对 Windows 用户和开发者而言，它增加了 Chromium 与 Firefox 之外的一套渲染引擎选择。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 由非营利组织 Ladybird Browser Initiative 从零开发，采用 BSD 2-Clause 许可证，官方称其 Alpha 版本可在 Windows、macOS 和 Linux 上使用。GitHub 上还存在从官方源码自动构建的第三方非官方 Windows 版本。

**「影响」** Windows 开发者现在可以在本机测试并接入 Ladybird 的渲染后端；社区已有人把它用于终端图形框架的网页渲染。若要用于生产环境，复杂站点性能、内存占用和扩展兼容性仍需验证。

**「社区讨论」** 有评论者认为 Ladybird 是首个非常适合嵌入的非 Chromium 引擎，并预期会出现相应的 Electron/Tauri 方案；另有 macOS 试用者报告，重度 Canvas 场景似乎比 Chrome 稍慢，部分 WASM 乐器延迟多约 50–100 毫秒。还有用户报告空载约 112MB、播放 YouTube 视频约 570MB，关闭重站点后内存会回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/ElRobaMichis/ladybird-browser-windows/releases">Releases · ElRobaMichis/ ladybird - browser - windows · GitHub</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#open source`, `#Windows`, `#web rendering`

---

<a id="item-tech-news-2"></a>
### [agent-sprite-forge：用代理技能生成 2D 游戏美术与可玩浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

agent-sprite-forge 正在 GitHub 日趋势榜上受到关注：这个 Python 项目提供代理技能，可把请求转化为 2D 游戏角色、动作、地图，以及可在浏览器中游玩的完整游戏。GitHub 页面显示其总星标为 14,972，当日新增 2,326。现有材料只有项目描述和星标数据，没有版本号、实现细节或性能基准，因此能确认的是项目定位和热度，而非生成质量。

github · 0x0funky · 12月31日 03:34

**「背景」** 外部索引页面显示，该项目面向 Claude Code、Codex、Grok 和 Antigravity 等代理环境。另一个技能目录将其描述为“从代码绘制游戏美术，不依赖图像模型”，具体包括由 PixelSpec 生成的像素精灵、可移植 SVG 矢量道具与 UI、脚部固定的绑定角色，以及用 JS 运行时生成的特效。

**「影响」** 对想用编码代理制作原型游戏的开发者来说，这意味着角色、动作、地图和可玩网页游戏可被打包在同一组技能中调用；但在实际采用前，应检查仓库代码、依赖和生成结果，因为现有材料没有给出基准或实现细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://stackscape.org/en/skills/r/0x0funky/agent-sprite-forge/">agent - sprite - forge : skills inside and install commands... | Stackscape</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#2D game art`, `#game development`, `#open source`, `#Python`

---

<a id="item-tech-news-3"></a>
### [nv-uefi-unlocker 在 UEFI 阶段解锁 NVIDIA 显卡屏蔽单元](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 上的 Rust 开源项目 physicsdolphin/nv-uefi-unlocker 提供一套面向 Windows、Linux、Hackintosh 及所有可 EFI 启动系统的 UEFI 驱动前 NVIDIA 显卡“开核”工具，仓库描述称可启用 SS、Resizable BAR、GPC/TPC 等被禁用功能，并已在“大多数”RTX 20/30/40 及 GTX 16 系列上验证。其流程为 SEC2 清洗器 → FWSEC/WPR2 → 签名 Booter → 通用任意 PLM 攻击的 falcgen payload；据随附的 Telegram 摘录，社区实测中 RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁到 RTX 4080 Super 的核心数，RTX 4090 核心数增至 16896 个。该工具通过 UEFI 阶段修改临时寄存器唤醒被软屏蔽的计算单元，不需要硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。但它无法绕过物理熔断，显存规格不变，且需要调整安全启动设置，因此随附摘录仅建议硬核玩家尝试。

github · physicsdolphin · 12月31日 03:34

**「背景」** 所谓“开核”针对的是芯片出厂时被屏蔽的计算单元：其中有些单元由固件或软件屏蔽，有些则由物理熔断永久关闭，于是同一款芯片可以被划分为不同产品档位。传统做法通常依赖硬件改卡或刷写 VBIOS，而该工具选择在操作系统驱动加载前的 UEFI 阶段临时改写寄存器。

**「影响」** Tom's Hardware 也报道改装者无需刷写 VBIOS 即可开启 RTX 40 系列被禁用的 CUDA 核心；但该工具不能绕过物理熔断，显存规格也不变，因此 RTX 4050 移动版核心数增至 3072 个仍不等同于完整的 RTX 4060。实际使用还要求调整安全启动设置，且修改在断电后恢复原厂状态，需要重新应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX 40 -series GPUs ...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#firmware security`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-4"></a>
### [NIST 后量子密码迁移页面列出 RSA 与 ECC 弃用时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的 Cryptographic Algorithm Transitions 项目页面把 RSA 和 P-384 及以上曲线上的椭圆曲线密码列为在 2028 年 12 月 31 日之后弃用，并汇总向后量子密码迁移的指导。该资源面向需要规划公钥密码升级的开发者与安全团队。现有评论指出，页面相比上个月的新意有限，主要变化是提出全面后量子化的激进时间表，而非仅迁移到更大的曲线。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 后量子密码学指目前被认为可抵御量子计算攻击的密码算法，但尚未被证明绝对安全。NIST 的 Cryptographic Algorithm Transitions 页面是标准机构的迁移指引，按阶段列出禁用和弃用节点，而非一次性产品发布。

**「影响」** 对仍依赖 RSA 或 P-384 及以上椭圆曲线的组织，2028 年底的弃用节点意味着需要在此之前识别并替换相关密钥和协议配置；评论中已有非密码专业用户询问 SSH 密钥和 JWT 现在应使用哪些算法，说明实际选型指引仍是迁移中的具体障碍。

**「社区讨论」** 有评论者认为，页面值得注意的变化是要求全面后量子化，而非仅换用更大的曲线；也有人质疑把弃用节点定在 2028 年后对当前快速变化的威胁而言过于漫长。另有评论者个人推测 2027 年上半年可能出现针对 Diffie-Hellman 的实际攻击，并承认这尚属猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#security engineering`

---

<a id="item-tech-news-5"></a>
### [USB-C 的隐性复杂性与兼容陷阱](https://chuck.is/usb-c/) ⭐️ 7.0/10

一篇技术长文深入梳理了 USB-C 在统一接口背后隐藏的复杂性，重点是线缆、充电器与设备之间的兼容问题。文章的核心议题是：线缆和端口能力的差异并未消失，而是转移到协议与电阻配置层面，故障往往表现为没有明确提示的静默失败。Hacker News 讨论补充了具体失效模式、用于识别线缆能力的诊断工具，以及用户在实际统一到 USB-C 过程中的正面与负面经验。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 的供电角色识别依赖 CC 引脚：受电设备通常通过 CC 线上的 5.1 kΩ 下拉电阻向电源表明自身存在，电源才会输出 5 V；若设备省略这些电阻，接 USB-C 充电器可能得到 0 V，而旧式 USB-A 转 USB-C 线因自带上拉仍可供电。与此同时，欧盟通用充电器规则自 2024 年 12 月 28 日起要求新上市设备支持 USB-C 充电，笔记本电脑则从 2026 年 4 月 28 日起适用，这让跨设备的线缆兼容性成为更直接的合规与使用问题。

**「影响」** 有评论者报告，部分带 USB-C 充电口的廉价设备无法被合规 PD 充电器供电；这让希望只带 USB-C 线缆的用户仍需保留 USB-A 转 USB-C 线作为兼容方案。

**「社区讨论」** at1as 认为 USB-C 把明显的物理不兼容换成了难以定位的静默失败，而 blfr 则表示按 USB-C 统一充电器和线缆后体验很好。pixelmonkey 推荐了 whatcable（macOS）和 usbeehive/usbee（Linux）等用于查看线缆能力的工具，并指出 whatcable 的 README 对工作原理有较好说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://electronics.stackexchange.com/questions/700576/usb-c-pulldown-on-the-cc-lines-is-one-resistor-enough">usb c - USB-C pulldown on the CC lines: Is one resistor ...</a></li>
<li><a href="https://hackaday.com/2023/01/04/all-about-usb-c-resistors-and-emarkers/">All About USB-C: Resistors And Emarkers - Hackaday</a></li>
<li><a href="https://ramanusystems.com/resources/usb-c-power/">USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k</a></li>
<li><a href="https://eu-representa.com/insights/usb-c-common-charger-eu">EU common charger: USB-C, labels and laptops | Representa</a></li>
<li><a href="https://commission.europa.eu/news-and-media/news/eu-common-charger-rules-power-all-your-devices-single-charger-2024-12-28_en">EU common charger rules: Power all your devices with a single ...</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware compatibility`, `#power delivery`, `#cables`, `#technical deep-dive`

---

<a id="item-tech-news-6"></a>
### [终端模拟器可被转义序列指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

对于关注终端隐私的用户和开发者，在 media.ccc.de 发布的一场会议演讲考察了终端模拟器在处理数 KB 精心构造的转义序列时会泄露多少可用于识别的信息。演讲把这一问题作为终端指纹识别与隐私安全议题讨论，重点是可被主动探测的实现差异，而非某个版本更新或修复。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** ANSI 转义序列是终端和终端模拟器用来带内控制光标位置、颜色、字体样式等选项的标准机制。由于这些序列由终端直接解释，不同模拟器在处理特制序列时的行为差异就可能成为识别其软件或配置的依据。

**「影响」** 用户在运行不可信的终端程序时，可能仅凭终端对转义序列的自动响应就被推断出所用模拟器及配置，因此需要把终端响应视为隐私暴露面的一部分。终端模拟器开发者则应检查哪些查询会被自动应答，以及响应是否包含可区分实现或环境的信息。

**「社区讨论」** jquast 报告称，除了终端自报身份外，Unicode 字符宽度测量和光标位置报告（CPR）的响应延迟也能用于识别终端软件；icecheese 则给出一个正向用例：ASCII 艺术编辑器 Durdraw 若知道用户所用字体，导出 PNG/GIF 时能更准确地渲染。nuc1e0n 认为，用可能并不可靠的启发式方法自动探测 256 色或 24 位 ANSI 能力是在侵犯隐私，主张直接展示输出并询问用户看到或想要什么；Bender 则称赞客户端泄露演示，并询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ANSI_escape_code">ANSI escape code - Wikipedia</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-7"></a>
### [密码学被指为罕见攻击过度优化](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

metzdowd.com 的 Cryptography 邮件列表刊登了一篇随笔，批评密码学实践倾向于优先处理罕见攻击向量，并因此在威胁模型与可用性之间失衡。文章在 Hacker News 引发讨论，评论者以短期会话 Cookie、强制双重验证、复杂密码要求和 passkeys 的严格 attestation 为例，质疑这类防护是否值得。该文属于评论分析，不是新的技术发布或实测结果。

hackernews · upofadown · 12月30日 21:55 · [社区讨论](https://news.ycombinator.com/item?id=51125003)

**「背景」** 据该列表说明，Cryptography 是一个低噪声、经审核的邮件列表，主要讨论密码技术及其政治影响，偶尔才扩展到更广泛的安全与隐私技术。密码系统设计通常要在攻击可行性、实现成本与用户操作之间权衡，这一取舍即威胁建模。

**「影响」** 对安全与软件工程师而言，这意味着在上线强制双重验证、缩短会话期限或收紧 passkeys 证明要求前，应先明确所防攻击、资产价值和现实对手；否则这些控制可能以可用性为代价，却不对应主要风险。

**「社区讨论」** swatcoder 认为，对价值不高的目标，粗糙的防护已足以挡住机会主义者；brians 则提出，密码学通常是没有更好隔离手段时的最后防线，因而更像“黑匣子”式工程。RadiozRadioz 批评安全实践为极小攻击面牺牲可用性，举出强制双重验证、短会话 Cookie 和 passkeys 的严格 attestation；woodruffw 则借文中 DKIM 弱密钥未被攻击的例子，指出 DKIM 的不可否认性只是附带效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.metzdowd.com/mailman/listinfo/cryptography">cryptography Info Page - metzdowd.com</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security-culture`, `#threat-modeling`, `#usability`, `#opinion-analysis`

---

<a id="item-tech-news-8"></a>
### [美五机构呼吁加速后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

12 月 30 日，美国国家安全局等五家机构发布后续联合声明，呼吁加速迁往后量子密码；NIST 同日更新指南，将小于 384 位的椭圆曲线算法标为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南还提出 RSA 等算法在 2028 年底后弃用，并拟在 2032 年底后全面禁用。

hackernews · ledoge · 12月30日 22:10 · [社区讨论](https://news.ycombinator.com/item?id=51125217)

**「背景」** 后量子密码指为应对量子计算威胁而设计的公钥密码算法。本次声明是 2026 年 12 月 2 日美国政府联合声明的后续，NIST 表示新增了针对保护敏感信息所用具体算法的细化指引，并提到前沿 SI 实验室的近期进展。与 12 月 2 日声明广泛警告非对称加密漏洞相比，12 月 30 日的后续声明点名了需加速迁移的具体算法。

**「影响」** 受影响组织不能只按长期量子威胁做规划：小于 384 位的椭圆曲线算法现已弃用，相关系统需在 2027 年 12 月 31 日前完成缓解或迁移，否则将面临直接兼容性问题；仍依赖 RSA 的系统还需把 2028 年弃用和 2032 年拟禁用节点纳入替换计划。

**「社区讨论」** 有评论者认为这并非简单重复上一份声明，而是给出了算法类别乃至具体算法的更细指引，并肯定官方来源的价值；也有人认为核心变化是紧迫性升级，并推测这些弱点已被积极利用（属评论者推断）。另有评论关注该指南对 NIST 800-171 / CMMC 2.0 中 FIPS 加密要求的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography">USG Follow-Up Joint Statement on Post Quantum Cryptography</a></li>
<li><a href="https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/">US Government Issues Accelerated Post Quantum Migration Plans</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptography`, `#security policy`, `#compliance`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管提出异议后，SpaceX 立即关闭员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目；特斯拉工程师的访问同期也被切断。数日后，特斯拉恢复访问，部分 SpaceX 工程师也获恢复，但参与 Grok 训练者被永久切断。该消息来自简短转述，未披露具体技术细节，也未获独立证实。

telegram · zaihuapd · 12月30日 15:59

**「背景」** ZeroHedge 在转述该报道时称，这看起来像是“蒸馏”行为，即利用另一模型的输出或能力来训练自己的模型。ZeroHedge 还报道，马斯克公开反驳《纽约时报》的报道，强调访问是他下令切断的；《纽约时报》在报道前约三周起诉了 SpaceX。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off&#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#model access`, `#Grok`, `#Anthropic`, `#SpaceX`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储纪要：多数官员预计进一步加息，部分称 50 个基点可能合适](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8-9 日会议纪要显示，几乎所有官员认为在基准预期下进一步加息可能合适，少数官员认为若通胀未显示令人信服地朝 2%目标回落，50 个基点的加息也可能合适。该次会议实际加息 25 个基点，将联邦基金利率目标区间（即政策利率）提高至 4%-4.25%；官员利率预测（点阵图）显示 2027 年至少还会加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 通胀已近六年高于美联储 2%目标，多数官员认为向目标的进展已停滞；官员们将既不刺激也不抑制经济增长的“中性利率”估计上调至 3.4%，较 9 月高 0.2 个百分点、较一年前高 0.4 个百分点。

**「影响」** 少数官员指出，要使通胀及时回到 2%所需的足够紧缩政策，可能伴随就业市场走软，这意味着进一步加息可能以就业降温为代价。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴活动，也不得要求商家、骑手承担补贴成本。平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间，并不得以长期、大额补贴排除或限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 该规范在 2026 年 6 月公开征求意见的《外卖平台补贴行为规范十条（征求意见稿）》基础上形成，征求意见持续至 7 月 17 日。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**标签**: `#中国监管`, `#平台经济`, `#外卖行业`, `#竞争政策`, `#商家与骑手权益`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局现场督导车企和电池企业账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航，现场督导优化供应商账期管理，检查货款支付方式、管理机制和实际付款周期，并督促落实《保障中小企业款项支付条例》。工信部还提出，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路常态化评估汽车和动力电池企业的账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业自交付之日起 60 日内向中小企业付款，合同另有合理约定的从其约定；据行业调研，2024 年中国车企平均账期超过 170 天。

**「影响」** 对向这些企业供货的中小企业而言，工信部提出的常态化检查与公开发布评估，使货款回收周期成为受到更直接审视的合规事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://news.qq.com/rain/a/20250611A04CMA00">汽车行业账期革命：多家车企承诺支付周期不超过60天的深远影响</a></li>
<li><a href="https://www.gov.cn/zhengce/202503/content_7015644.htm">修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子...</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#auto supply chain`, `#payment terms`, `#SME suppliers`, `#power batteries`

---
{% endraw %}
