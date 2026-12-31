---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 51 items, 12 important content pieces were selected

---

**Technology News**
1. [Ladybird Brings Independent Browser Engine to Windows](#item-tech-news-1) ⭐️ 8.0/10
2. [0x0funky/agent-sprite-forge: agent skills for 2D game art and browser games](#item-tech-news-2) ⭐️ 7.0/10
3. [physicsdolphin/nv-uefi-unlocker claims UEFI-stage unlocks for RTX 20–40 GPUs](#item-tech-news-3) ⭐️ 7.0/10
4. [NIST transition guidance covers RSA/ECC deprecation](#item-tech-news-4) ⭐️ 7.0/10
5. [USB-C's Hidden Complexity and Cable Compatibility Pitfalls](#item-tech-news-5) ⭐️ 7.0/10
6. [Fingerprinting the Terminally Online: terminal leaks via escape sequences](#item-tech-news-6) ⭐️ 7.0/10
7. [Cryptography's Tendency to Over-Prioritize Rare Attacks](#item-tech-news-7) ⭐️ 7.0/10
8. [US Agencies Set 2027-2032 Timelines for Post-Quantum Migration](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX Accused of Using Anthropic Models to Train Grok](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes point to more rate hikes, with some open to larger moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China's Market Regulator Issues Ten Rules on Food-Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [China regulators inspect BYD, Seres and others over supplier payment terms](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird Brings Independent Browser Engine to Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird is now available for Windows, extending its independent, open-source browser engine to a major desktop platform. The announcement is an alpha-stage availability post, and the supplied source contains no release notes or technical details.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine built from scratch and developed by the Ladybird Browser Initiative, a nonprofit, under the BSD 2-Clause License. The project's website lists alpha availability across Windows, macOS, and Linux and describes the browser as independent and backed by a non-profit.

**「Impact」** Developers who want to test a non-Chromium embedding option can now do so on Windows, though the alpha build should be treated as an evaluation target rather than a production drop-in.

**「Community Discussion」** Commenters were largely positive: one developer reported using Ladybird as a rendering backend for a terminal graphics framework and argued it is well suited to embedding, while a macOS tester found some canvas-heavy sites and a WebAssembly instrument slower than Chrome. Others reported memory rising to roughly 1.5 GB across several heavy sites before falling quickly after they were closed, pointed to uBlock Origin availability via a Firefox-signed XPI, and noted that the browser made no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>

</ul>
</details>

**Tags**: `#Ladybird`, `#browser engines`, `#open source`, `#Windows`, `#web rendering`

---

<a id="item-tech-news-2"></a>
### [0x0funky/agent-sprite-forge: agent skills for 2D game art and browser games](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

The Python repository 0x0funky/agent-sprite-forge is trending on GitHub's daily list for agent skills that turn a request into 2D game characters, moves, maps, and browser-playable games. The listing reports 14,972 total stars and 2,326 stars added today. It does not provide release versions, supported agent compatibility, benchmarks, or implementation details, so the star count establishes attention rather than measured output quality.

github · 0x0funky · Dec 31, 03:34

**「Background」** Agent skills are packaged instruction sets that coding agents can load for specialized tasks; indexed project listings say this repository targets Claude Code, Codex, Grok, and Antigravity. Those listings also describe the project as drawing game art from code rather than using an image model, with pixel sprites, vector props, and SVG UI assets.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://stackscape.org/en/skills/r/0x0funky/agent-sprite-forge/">agent - sprite - forge : skills inside and install commands... | Stackscape</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#2D game art`, `#game development`, `#open source`, `#Python`

---

<a id="item-tech-news-3"></a>
### [physicsdolphin/nv-uefi-unlocker claims UEFI-stage unlocks for RTX 20–40 GPUs](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker is a Rust UEFI pre-driver utility that claims to re-enable disabled NVIDIA GPU resources—including Resizable BAR and GPC/TPC units—on most RTX 20/30/40 and GTX 16 series hardware. It works by modifying temporary registers during UEFI initialization, requires no hardware modification or VBIOS flash, and reverts to the stock state after a power cycle. Reported community tests cited by Tom's Hardware say an RTX 4050 laptop gains 20% more cores \(3,072\) and about 13% in benchmarks, an RTX 4080 reaches RTX 4080 Super core counts, and an RTX 4090 reaches 16,896 cores, though physical fuses and memory specifications are unchanged.

github · physicsdolphin · Dec 31, 03:34

**「Background」** The project describes its pipeline as a SEC2 scrubber, an FWSEC/WPR2 stage, a signed booter, and a general-purpose arbitrary-PLM-attack falcgen payload, all run before an OS GPU driver loads. Its stated target is Windows, Linux, Hackintosh, and other EFI-bootable systems, with no VBIOS flash required.

**「Impact」** Owners of supported cards can test whether disabled compute units are merely soft-disabled without flashing a VBIOS, but the change is ephemeral and requires adjusting Secure Boot settings. Because the tool cannot bypass physical fuses or alter VRAM, any gains are limited to units that firmware exposes and may not match a higher-tier SKU in all workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX 40 -series GPUs ...</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#firmware security`, `#hardware hacking`, `#Rust`

---

<a id="item-tech-news-4"></a>
### [NIST transition guidance covers RSA/ECC deprecation](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST's Cryptographic Algorithm Transitions project page lays out migration guidance and deprecation timelines for moving from RSA and elliptic-curve cryptography to post-quantum cryptography. It is an evolving standards and planning resource for security engineers, not a new algorithm release or an independently measured result.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** Post-quantum cryptography refers to algorithms thought, but not proven, to resist quantum attacks. NIST's transition materials add concrete staged deadlines: a CSRC notice says certain elliptic curves are disallowed after December 31, 2027, except for verifying signatures and recomputing keys for already-protected information, and that after December 31, 2028, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated.

**「Impact」** Security teams that still depend on RSA or elliptic-curve cryptography should inventory those uses and plan replacements before NIST's deprecation dates, because the transition page is guidance rather than an automated migration.

**「Community discussion」** Commenters debated the urgency of the schedule: one argued that a 2028 deprecation for RSA and P-384-or-larger elliptic-curve cryptography is far too distant for fast-moving quantum risk, while another saw the new all-post-quantum timelines as the only notable change from the previous month and speculated that more concrete announcements would come in mid-January. A separate commenter asked for practical current guidance on SSH keys and JWTs, which the thread did not clearly answer.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#security engineering`

---

<a id="item-tech-news-5"></a>
### [USB-C's Hidden Complexity and Cable Compatibility Pitfalls](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical essay examines USB-C's hidden complexity and the cable and charger compatibility problems that persist despite connector standardization. It is an explanatory deep-dive rather than a product or standards announcement, and the accompanying Hacker News discussion adds practical failure modes and diagnostic tools.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C power negotiation depends on the configuration channel \(CC\) lines: a device requesting default 5 V must present 5.1 kΩ pulldown resistors, and without them it may receive no power from a USB-C source even though a USB-A-to-USB-C cable works. Regulatory pressure has made USB-C the common charging port for new devices sold in the EU since 28 December 2024, increasing the number of devices and chargers expected to interoperate.

**「Impact」** Because a USB-C connector does not guarantee a valid charging path, users standardizing on USB-C may need to test each device with a compliant USB-C charger and keep a USB-A-to-USB-C cable as a fallback.

**「Community Discussion」** Commenters disagreed on the payoff: one argued USB-C traded visible port incompatibility for silent cable or charger failures with no clear indication of the faulty part, while another reported that standardizing on one charger and cable set has been a relief. Others described cheap USB-C devices that will not charge from compliant PD chargers and pointed to diagnostic tools such as whatcable and usbeehive for identifying cable capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://electronics.stackexchange.com/questions/700576/usb-c-pulldown-on-the-cc-lines-is-one-resistor-enough">usb c - USB-C pulldown on the CC lines: Is one resistor ...</a></li>
<li><a href="https://ramanusystems.com/resources/usb-c-power/">USB-C Power Delivery Explained: Voltages, CC Pins &amp; 5.1k</a></li>
<li><a href="https://commission.europa.eu/news-and-media/news/eu-common-charger-rules-power-all-your-devices-single-charger-2024-12-28_en">EU common charger rules: Power all your devices with a single ...</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#hardware compatibility`, `#power delivery`, `#cables`, `#technical deep-dive`

---

<a id="item-tech-news-6"></a>
### [Fingerprinting the Terminally Online: terminal leaks via escape sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 conference talk, “Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color,” examines how much identifying information terminal emulators reveal when they process crafted escape sequences. The session covers the privacy and security implications of that leakage, including what terminal software can expose to programs or remote hosts that send probing sequences. The item is a talk video and does not announce a product release.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** ANSI escape sequences are a standard for in-band signaling that lets terminal software control cursor location, color, font styling and other display options. Terminal emulators interpret these sequences, and the talk examines the identifying data they may return when sequences are crafted to probe them.

**「Impact」** For terminal users and developers, the reported fingerprinting surface means capability detection through escape-sequence queries can leak information before the user chooses a display mode. One suggested mitigation in the discussion is to show sample output and ask the user what they see, rather than relying on automatic heuristics.

**「Community Discussion」** Commenter jquast reports years of work fingerprinting terminals via unique Unicode width measurements and cursor-position-report latency, while icecheese describes a legitimate use case: an ASCII-art editor knowing the user's font so PNG and GIF exports render accurately. nuc1e0n argues that automatic 256-color or 24-bit detection is unreliable and a privacy invasion, and Bender asks whether the talk's fingerprinting code will be released.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ANSI_escape_code">ANSI escape code - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-7"></a>
### [Cryptography's Tendency to Over-Prioritize Rare Attacks](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

An opinion essay posted to the metzdowd.com cryptography mailing list argues that cryptography tends to over-prioritize rare attack vectors; it is commentary rather than a new technical development. The Hacker News discussion it prompted focuses on security culture, threat models, and usability, debating when simple or last-resort defenses are adequate and when security requirements impose everyday costs on users.

hackernews · upofadown · Dec 30, 21:55 · [Discussion](https://news.ycombinator.com/item?id=51125003)

**「Background」** The metzdowd.com "Cryptography" list is a low-noise moderated mailing list devoted to cryptographic technology and its political impact. A recurring reference point in the discussion is DKIM: in 2020 Matt Green argued that Google should publish its DKIM secret keys because public availability of the signing key would make leaked email cryptographically deniable and therefore make DKIM signatures much weaker as evidence of authenticity.

**「Community Discussion」** Commenters approach the argument from several directions: swatcoder notes that the defense can resemble security through obscurity and argues that naive security is effective against most low-value targets, while brians contends cryptography is used only when no better option exists and therefore selects for a last-ditch, beats-all-comers mindset. RadiozRadioz argues that security practitioners often damage usability with short session-cookie lifetimes, enforced 2FA, demanding password rules, and restrictive passkey attestation, and woodruffw adds that DKIM's non-repudiation is an accidental property, citing Matt Green's writing on its geopolitical effects.

<details><summary>References</summary>
<ul>
<li><a href="https://www.metzdowd.com/mailman/listinfo/cryptography">cryptography Info Page - metzdowd.com</a></li>
<li><a href="https://blog.cryptographyengineering.com/2020/11/16/ok-google-please-publish-your-dkim-secret-keys/">Ok Google: please publish your DKIM secret keys</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security-culture`, `#threat-modeling`, `#usability`, `#opinion-analysis`

---

<a id="item-tech-news-8"></a>
### [US Agencies Set 2027-2032 Timelines for Post-Quantum Migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

Five U.S. government agencies issued a Dec. 30 follow-up joint statement calling for faster migration to post-quantum cryptography, and NIST updated its guidance the same day. NIST now deprecates elliptic-curve algorithms smaller than 384 bits and says they are prohibited after Dec. 31, 2027; the guidance also says RSA and other algorithms would be deprecated after the end of 2028 and proposed for full prohibition after the end of 2032. The statement lists DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and elliptic curves including P-256 and Ed25519, saying the first three categories are the most vulnerable and require immediate mitigation.

hackernews · ledoge · Dec 30, 22:10 · [Discussion](https://news.ycombinator.com/item?id=51125217)

**「Background」** The Dec. 30 statement follows a Dec. 2, 2026 joint statement that warned broadly about vulnerabilities in asymmetric cryptography, and NIST says the new document adds detailed guidance on which specific algorithms the private sector should prioritize for PQC migration.

**「Impact」** Organizations operating under this guidance need to inventory where DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and sub-384-bit elliptic-curve algorithms such as P-256 and Ed25519 are still in use, because smaller elliptic-curve deployments face an end-2027 prohibition and the other listed categories are flagged for immediate mitigation.

**「Community Discussion」** Commenters split over whether the statement is a rehash: one said it adds specific guidance on algorithm classes and individual algorithms and that an official source is useful, while another saw a reiteration with greater urgency and speculated that the weaknesses are already being exploited. Another commenter asked how the deadlines will interact with FIPS requirements under NIST 800-171/CMMC 2.0.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography">USG Follow-Up Joint Statement on Post Quantum Cryptography</a></li>
<li><a href="https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/">US Government Issues Accelerated Post Quantum Migration Plans</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptography`, `#security policy`, `#compliance`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [SpaceX Accused of Using Anthropic Models to Train Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to people cited by The New York Times, SpaceX engineers secretly used Anthropic’s AI models to train the Grok chatbot. Anthropic executives objected, after which SpaceX immediately cut employees’ access to Anthropic’s models and halted a Grok-training project involving hundreds of staff; Tesla engineers’ access was also cut at the same time. Days later, Tesla and some SpaceX engineers had access restored, but those involved in the Grok training were permanently barred. The report relies on unnamed sources and the supplied account provides no independent confirmation.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Using outputs from one AI provider to train another model is commonly called distillation and is generally restricted under model providers’ terms. Reports on this dispute describe the alleged conduct as distillation involving Anthropic’s Claude models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off&#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#model access`, `#Grok`, `#Anthropic`, `#SpaceX`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes point to more rate hikes, with some open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials concluded at their Dec. 8-9 meeting that almost all expect further interest-rate increases, with a couple saying a half-percentage-point move could be warranted if inflation fails to make convincing progress toward the 2% target, minutes released Wednesday showed. The Fed raised its benchmark rate by a quarter point at that meeting to a range of 4%-4.25%.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The decision was approved in a unanimous 12-0 vote, and the Fed's projections at the meeting pointed to at least two additional increases in 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://wolfstreet.com/2026/12/09/fed-hikes-by-25-basis-points-with-no-dissenters-turns-more-hawkish-projects-two-hikes-in-2027/">Fed Hikes by 25 Basis Points with no Dissenters, Turns... | Wolf Street</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China's Market Regulator Issues Ten Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China's State Administration for Market Regulation issued ten rules on December 30 governing food-delivery platform subsidies. The rules bar platforms from forcing merchants to join subsidy campaigns or requiring merchants or delivery riders to bear subsidy costs, and require subsidy rules—including amounts, types, and start and end times—to be published at least seven days in advance; they also prohibit long-term, large subsidies used to exclude or restrict competition.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator had released a draft of the ten rules for public comment in June 2026, citing subsidy and price wars that it said harmed merchants, riders, and consumers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**Tags**: `#中国监管`, `#平台经济`, `#外卖行业`, `#竞争政策`, `#商家与骑手权益`

---

<a id="item-finance-news-3"></a>
### [China regulators inspect BYD, Seres and others over supplier payment terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's industry and market regulators carried out on-site inspections at BYD, Seres, SAIC, Sunwoda and CALB, examining how the companies pay suppliers and pressing them to comply with rules that protect small and medium-sized firms. The industry ministry said it will set up a standing inspection mechanism that publicly reports companies' payment practices; no current payment-cycle figures were disclosed.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The revised Regulation on Ensuring Payments to Small and Medium-sized Enterprises, in force since June 1, 2025, requires large companies to pay SME suppliers within 60 days of delivery unless a contract sets another reasonable period. Industry survey data cited by Chinese media put average automaker payment terms above 170 days in 2024.

**「Why it matters」** Smaller parts and battery-material suppliers could get paid sooner, easing working-capital strain: a Sohu Finance tally found receivables and notes turnover at 12 major battery suppliers averaged 94.75 days in the first half of 2025, up from 89.4 days at the end of 2024.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://news.qq.com/rain/a/20250611A04CMA00">汽车行业账期革命：多家车企承诺支付周期不超过60天的深远影响</a></li>
<li><a href="https://www.gov.cn/zhengce/202503/content_7015644.htm">修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子...</a></li>
<li><a href="https://www.sohu.com/a/935030817_100001551">车企电池供应商账期分化：比亚迪仅25天、宁德时代逼近60天，中小厂商...</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#auto supply chain`, `#payment terms`, `#SME suppliers`, `#power batteries`

---
{% endraw %}
