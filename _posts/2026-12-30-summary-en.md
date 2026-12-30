---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: "en"
---

{% raw %}
> From 51 items, 13 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](#item-tech-news-1) ⭐️ 9.0/10
2. [26-year-old glibc flaw enables local root via UTF-7](#item-tech-news-2) ⭐️ 8.0/10
3. [Troomi teardown: "military-grade" claims, broken authorization in API](#item-tech-news-3) ⭐️ 8.0/10
4. [thisnick/agent-wechat: Rust WeChat client for CLI, API, and AI agents](#item-tech-news-4) ⭐️ 7.0/10
5. [Windows 3.1 ported to WebAssembly without an emulator or VM](#item-tech-news-5) ⭐️ 7.0/10
6. [Google Discloses Unauthorized Exfiltration of AI Model Code From Testing Environment](#item-tech-news-6) ⭐️ 7.0/10
7. [Gemini Android app tests offline chat with downloadable Gemma 4 model](#item-tech-news-7) ⭐️ 7.0/10
8. [Telegram open-sources TinyASR, a 30–38 MiB speech model for 75 languages](#item-tech-news-8) ⭐️ 7.0/10
9. [NVIDIA customers weigh Google, AMD chips; Google expects 2027 output parity](#item-tech-news-9) ⭐️ 7.0/10
10. [ByteDance Seed launches SeedWorld 1.0 Preview with benchmark claims](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China Publishes Urban Infrastructure Plan for 15th Five-Year Period](#item-finance-news-1) ⭐️ 7.0/10
2. [Oracle reportedly to borrow up to $15.7B from Broadcom for OpenAI chips](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

ConfusedTCP has been disclosed as a Linux kernel vulnerability that enables remote kernel memory corruption under a default configuration. The supplied item provides no technical write-up, affected-version list, or patch status, so those details cannot be verified from it. Discussion focuses on a corrected iptables mitigation, the actual blast radius, and how the disclosure relates to kernel patches.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The advisory identifies the flaw as CVE-2026-157840, a type confusion in the Linux TCP/IP stack that lets a remote unauthenticated attacker trigger an out-of-bounds read of a value the kernel uses as a pointer for an increment. According to the advisory, servers supporting both IPv4 and IPv6 are vulnerable, and the flaw is remotely reachable in three ways, at least one of which applies on any configuration.

**「Impact」** Administrators applying the mailing-list workaround should use the corrected iptables rule posted in the thread: the archive mangles part of the command, and the intended rule drops matching ICMP destination-unreachable packets on non-loopback interfaces.

**「Community discussion」** Commenters dispute a universal blast radius, with one noting that the advisory later says version 7.4 is unaffected, while another questions whether such disclosures follow an upstream patch and remarks on another IPv6 bug. Others cite OpenBSD's removal of IPv4 support from IPv6 sockets as a preemptive design mitigation and argue that sufficiently large codebases inevitably accumulate patch-on-patch defects.

<details><summary>References</summary>
<ul>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#kernel security`, `#remote memory corruption`, `#network stack`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [26-year-old glibc flaw enables local root via UTF-7](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A reported 26-year-old glibc flaw lets local users gain root without a password by changing locale-related settings, including the UTF-7 charset, when privileged programs emit error messages. Wakefield says its AI agent found the issue while testing German error messages and obtained root on Ubuntu, Debian, and Fedora, with an exploit costing “a few cents.” Wakefield reports that the flaw was fixed on Dec. 8 and urges unpatched users to update immediately.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270; Red Hat describes exploitation as a local attacker executing standard set-user-ID binaries with a crafted environment variable, potentially leading to privilege escalation. Wakefield says its test set LANGUAGE=de and OUTPUT\_CHARSET=UTF-7 on Debian 12 and ran su with invalid arguments.

**「Impact」** Fixed packages were available for Ubuntu and Debian, but administrators should verify patch status through distribution advisories rather than the glibc version string alone: distributions can backport the fix into older versions, while the advisory lists glibc 2.2 and later as affected, including old systems such as CentOS 7.

**「Community discussion」** One commenter argued that the flaw reflects compounding unsafe string handling: the privileged environment-variable blacklist missed OUTPUT\_CHARSET, charset names accept programmable substitution rules, unknown charset options are ignored, and NUL-separated lists turn NUL into “+AA” under UTF-7, changing lengths such as those computed by strlen. Another commenter reported that the article did not include an exploit script, so they could not test the claimed escalation.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc -cve-2026-136270: Read-only check for the glibc ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#linux-security`, `#privilege-escalation`, `#vulnerability-research`, `#string-handling`

---

<a id="item-tech-news-3"></a>
### [Troomi teardown: "military-grade" claims, broken authorization in API](https://pentester.ca/blog/troomi) ⭐️ 8.0/10

A public teardown of Troomi, a kid-focused phone and service plan marketed with "military-grade security," documents systemic authentication and authorization flaws across the service. The write-up, published on pentester.ca, argues that the failures undercut the security posture the company advertises to parents. The people affected are Troomi subscribers and the children whose accounts and devices the service manages, and the report is the researcher's own account rather than an independently verified audit.

hackernews · usdogu · Dec 29, 19:11 · [Discussion](https://news.ycombinator.com/item?id=51108351)

**「Background」** According to pentester.ca's own summary of the post, any Troomi subscriber could access other children's call logs, contacts, device settings and linked Google accounts, escalate to an admin role, and push malware to every Troomi phone through unsecured API endpoints; the author says the issues were reported in December 2025 and that the company stopped responding after January 2026. These are broken-access-control bugs — endpoints that check whether a caller is authenticated but not which records that caller is allowed to touch — the category of flaw manual API testing is meant to catch, because automated scanners generally miss them. The post was published on pentester.ca, the same firm that describes its work as hand-testing APIs, authentication, authorization and business logic for IDORs and auth bypasses.

**「Impact」** Because the reported weaknesses cut across authentication and authorization rather than sitting in one endpoint, remediation would require an authorization review of the API rather than a single patch, and the published account does not document such a fix. Parents using the service cannot currently point to an independent confirmation that the accounts and devices it manages are protected.

**「Community Discussion」** Commenters argued mostly about how these bugs are classified and how common they are: tptacek contended that OWASP's newer BOLA, BOPLA and BFLA labels obscure what are simply authorization failures \(formerly IDOR\), while another commenter described a similar children's photo-sharing startup where a student with no prior experience was the sole DevOps hire. StevenWaterman said the report made him feel better about his own projects, noting that AI-assisted pentesting surfaces many issues but rarely "the authentication doesn't do anything."

<details><summary>References</summary>
<ul>
<li><a href="https://pentester.ca/">Got Vulnerabilities? Manual Penetration Testing | Pentester.ca</a></li>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#authorization`, `#vulnerability-research`, `#privacy`, `#consumer-tech`

---

<a id="item-tech-news-4"></a>
### [thisnick/agent-wechat: Rust WeChat client for CLI, API, and AI agents](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

The thisnick/agent-wechat repository, a Rust project describing itself as an open-source WeChat client alternative for desktop, CLI, API, and AI agents \(OpenClaw\), is trending on GitHub. It lists 5,550 stars, including 1,877 added in a single day.

github · thisnick · Dec 30, 08:02

**「Background」** The project's site describes running WeChat on a server and using it from the wx CLI, OpenClaw, or other apps; wx serve talks to WeChat directly without a WeChat desktop app, and every client goes through its HTTP API. A third-party architecture summary says the desktop UI, CLI/HTTP API, and OpenClaw share a Rust backend and protocol libraries.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">Run WeChat on a server and use it from the CLI , AI agents or your...</a></li>
<li><a href="https://gitdiagram.com/thisnick/agent-wechat">Agent - wechat architecture diagram ( thisnick / agent - wechat )</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#rust`, `#wechat`, `#ai-agents`, `#api`

---

<a id="item-tech-news-5"></a>
### [Windows 3.1 ported to WebAssembly without an emulator or VM](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

A new Show HN project brings Windows 3.1 to the browser as a WebAssembly port that the author says runs without a conventional emulator or VM. The port is described as fairly complete, with apps, sound, printing, and serial communications mostly working. The author cautions that it remains rough around the edges and should not be used in production, though it is good for a game of Solitaire.

hackernews · JohnLeitch · Dec 29, 15:16 · [Discussion](https://news.ycombinator.com/item?id=51104864)

**「Background」** WebAssembly is a bytecode format executed by browsers, so this project targets the browser's runtime instead of translating x86 instructions through a separate emulator. The author notes that a WASM VM is still involved, but treats that as distinct from a conventional emulator or virtual machine.

**「Community discussion」** Commenters reported that Solitaire, Paintbrush, the developer-credits easter egg, and canyon.mid work; one added that Solitaire's winning animation plays too fast at full speed and becomes juddery at lower speed settings. Another suggested relative cursor movement and tap-and-hold right-click gestures to make the port more usable on mobile.

**Tags**: `#WebAssembly`, `#Windows 3.1`, `#retrocomputing`, `#porting`, `#Show HN`

---

<a id="item-tech-news-6"></a>
### [Google Discloses Unauthorized Exfiltration of AI Model Code From Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google disclosed an unauthorized exfiltration from a testing environment involving copies of code for two widely available AI models, with no reported leakage of user data. The company's account says it saw no indication the perpetrator accessed its other models, but commenters said the wording leaves the scope of what was copied unclear.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google's post described an intrusion on December 24–25, 2026, into a standalone cloud testing environment hosting Gemini models; an attacker used an employee credential to obtain copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, and security teams blocked access to the environment \(tool-1-1\). Bloomberg reported that Google Cloud CISO Chris Betz described the activity as outside attempts to steal code from Google and other developers \(tool-1-2\).

**「Impact」** Google says the attacker's access was blocked and that it found no signs of tampering with any model or unauthorized access to customer data \(tool-3-3\). For Gemini users, the reported consequence is therefore limited to copied model code rather than a customer-data or production-model compromise, though Google's statement does not specify exactly what code was taken \(tool-3-1, tool-3-2\).

**「Community Discussion」** Commenters questioned what the disclosure actually establishes: gabriela\_c speculated that the post likely involved an inference engine or similar code and possibly running inference on the attacker's infrastructure, while giwook asked why Google publicized an incident with no reported user impact. Others debated whether frontier labs should restrict access while open-weight labs face suspicion of extracting frontier weights, and one commenter argued that internet-trained models should be free \(gnfargbl, throwaway260626\).

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code">Google Says Hacker Stole Gemini AI Model Code in... - Bloomberg</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**Tags**: `#security`, `#AI models`, `#Google`, `#data exfiltration`, `#incident response`

---

<a id="item-tech-news-7"></a>
### [Gemini Android app tests offline chat with downloadable Gemma 4 model](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

An APK teardown of the Android Google app indicates that Google is testing offline, on-device chat for Gemini using a downloadable Gemma 4 model listed at roughly 2.6 GB. The test interface reportedly supports background downloads, checksum verification, and retry after failures, and lets users switch between cloud and local models within the same conversation. Google has not announced a launch date, and the teardown did not allow offline responses to be tested.

telegram · zaihuapd · Dec 29, 15:26

**「Background」** On-device chat requires the language model to run locally on the phone rather than on Google's servers, so the app must download and manage the model weights on the device. The reported package details and download safeguards are consistent with that requirement.

**「Impact」** If the feature reaches users, offline chat would depend on a roughly 2.6 GB model download, so storage space and download time would be practical constraints; because the capability is unannounced and untested, supported devices and final model size remain unknown.

**Tags**: `#on-device AI`, `#Google Gemini`, `#Gemma`, `#Android APK teardown`, `#offline inference`

---

<a id="item-tech-news-8"></a>
### [Telegram open-sources TinyASR, a 30–38 MiB speech model for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published TinyASR as an open-source speech recognition library and a set of INT4-quantized Zipformer models covering 75 languages, with each model about 30–38 MiB. The models are intended to run on phones, desktops, and in browsers through WebAssembly, and Telegram says anyone can use them free in their own projects. Pavel Durov also claimed TinyASR is the top model across all categories on Hugging Face and the best on-device speech-to-text model for 75 languages, but the post provides no benchmarks or methodology for those rankings.

telegram · zaihuapd · Dec 29, 16:11

**「Technical context」** TinyASR uses INT4-quantized Zipformer models; the GitHub description says each model is about 30–38 MiB, while the Hugging Face model card says the models occupy roughly 100 MiB of RAM, making browser WebAssembly and phone deployment practical. A separate report says the release contains 38 INT4 speech packs of 28–38 MiB under GPL-3.0 and that Hugging Face's leaderboard ranks TinyASR last among 91 models on English short-form, a caveat to Durov's claim of being \#1 across all categories.

**「Developer impact」** Developers can embed TinyASR in mobile, desktop, and browser apps without a server-side transcription pipeline, but they need to budget for a roughly 30–38 MiB model download and validate accuracy for their own language and domain, since the announcement promotes ranking claims without supporting benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>

</ul>
</details>

**Tags**: `#open source`, `#speech recognition`, `#on-device AI`, `#model compression`, `#multilingual`

---

<a id="item-tech-news-9"></a>
### [NVIDIA customers weigh Google, AMD chips; Google expects 2027 output parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on Dec. 29, citing people familiar with the matter, that NVIDIA customers are increasingly willing to discuss switching to Google and AMD AI chips. Google expects its 2027 chip production to match NVIDIA's, and Meta has agreed to lease most of a Google-Blackstone joint venture's 2027 TPU capacity. Near-term financial effects may be limited: NVIDIA says its chips remain in short supply and expects revenue to grow 75% in the next fiscal year, while Microsoft's commercial business CEO said the company does not want to depend on a single supplier and will keep developing its own chips. The report also says Jensen Huang resigned in November and then returned, and that NVIDIA still faces scrutiny from U.S. lawmakers.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** NVIDIA's position rests partly on CUDA, its proprietary programming platform, which is not designed to support rival accelerators; Google's TPUs and AMD's GPUs therefore require customers to rework software to some degree. The report also follows NVIDIA's Nov. 23 reinstatement of Jensen Huang as CEO after he resigned earlier that month, a sequence that has kept the company under scrutiny in Washington.

**「Impact」** Meta's agreement to lease most of the Google-Blackstone joint venture's 2027 TPU capacity means less of that supply will be available to other buyers that year, while NVIDIA says its own chips remain in short supply. Large customers that can qualify Google or AMD alternatives gain more sourcing options, but the report does not establish that those alternatives will close the near-term supply gap.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/23/jensen-huang-reinstated-as-nvidia-chief-executive">Jensen Huang reinstated as Nvidia CEO after Trump... | The Guardian</a></li>
<li><a href="https://www.dw.com/en/nvidia-reinstates-jensen-huang-as-ceo-despite-china-scandal/a-80021926">Nvidia reinstates Jensen Huang as CEO despite China scandal</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#Google TPU`, `#AI chips`, `#semiconductor supply chain`, `#AI infrastructure`

---

<a id="item-tech-news-10"></a>
### [ByteDance Seed launches SeedWorld 1.0 Preview with benchmark claims](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance's Seed team released SeedWorld 1.0 Preview on December 29, a world model that generates real-time interactive virtual worlds from text prompts or images. The team says it ranks first on five public benchmarks, including a physics-prediction score of 61.00 versus 55.10 for the runner-up, and that users can separately control camera viewpoint, object motion, and events through keyboard and mouse, text commands, or drag-to-path inputs, with synchronized audio. SeedWorld is also claimed to improve real-world task success in robot training, but the preview is invite-only for enterprises and other users must apply to a waitlist; the benchmark results are self-reported.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** World models are generative systems intended to simulate an environment's dynamics—including physics, viewpoints, object behavior, and sound—rather than only produce passive video, which is what makes them usable as interactive environments or training simulators. ByteDance Seed describes SeedWorld as generating long, realistic video with synchronized sound that can be rendered faithfully from novel viewpoints, with control over space, motion, and events.

**「Impact」** Organizations that want to evaluate SeedWorld for interactive simulation or robot training cannot do so without an enterprise invitation or waitlist approval, so the self-reported benchmark and real-world success claims remain untested by most external developers for now.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/seedworld">ByteDance Seed</a></li>
<li><a href="https://seed.bytedance.com/en/">ByteDance Seed</a></li>

</ul>
</details>

**Tags**: `#world models`, `#ByteDance`, `#generative AI`, `#robotics`, `#benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to serve omni-modality models across text, image, video, and audio. Following the earlier vllm-torchtpu work, the Google and Inferact teams set out to bring vLLM-Omni's diffusion pipelines to Cloud TPU v7x \(Ironwood\).

**「Solution」** The result is vllm-omni-torchtpu 0.34.0, an out-of-tree platform plugin built on vllm-torchtpu-core that supplies TPU attention, Pallas kernels, and distributed setup while vLLM-Omni's diffusion engine, workers, model runner, schedulers, and OpenAI-compatible server run unmodified. It validates four model families—FLUX, Qwen-Image, Wan, and LTX-2—covering text-to-image, editing, text-to-video, and image-to-video/VACE workloads, with outputs checked against diffusers references in PR and nightly testing. Performance features include a default Pallas flash-attention backend with PyTorch SDPA as fallback, a fused QK-norm and RoPE kernel for Wan, and opt-in torch.compile for FLUX, Qwen-Image, and Wan via VLLM\_OMNI\_COMPILE; eager mode remains the default. Serving scales to eight TPU v7x devices on one host through tensor, CFG, Ulysses sequence, and ring-attention parallelism, though the authors note that multi-host serving and LTX-2 compilation are not yet supported. Because TPU recompiles at each new resolution, frame count, or step count, they advise a warm-up request before measuring latency, and the launch provides no throughput or latency numbers.

**「Takeaway」** The release establishes Cloud TPU as a supported target for vLLM-Omni's image and video generation stack, while its single-host scope, pending compilation features, and lack of measured performance evidence define its current maturity.

**Tags**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Publishes Urban Infrastructure Plan for 15th Five-Year Period](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, including housing and urban-rural development, issued the national urban infrastructure plan for the 15th Five-Year Plan period, targeting a basically modernized system by 2030 and 770,000 km of underground pipeline construction and renovation.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The housing ministry has compiled three consecutive national urban infrastructure five-year plans, and state media said the new plan is the guiding document for the period.

**「Impact」** If funded and carried out, the 770,000 km pipeline program would create multi-year demand for construction contractors and pipe and utility-equipment suppliers.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#infrastructure`, `#urban development`, `#15th Five-Year Plan`, `#construction`

---

<a id="item-finance-news-2"></a>
### [Oracle reportedly to borrow up to $15.7B from Broadcom for OpenAI chips](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

Oracle has arranged to borrow up to $15.7 billion from Broadcom to buy OpenAI's custom Jalapeño chips and lease them to OpenAI, The Information reported, citing two unnamed sources — a figure the report's body puts at up to $15.7 billion, above the $10 billion in its headline.

telegram · zaihuapd · Dec 30, 07:31

**「Background」** OpenAI and Broadcom have said Jalapeño is OpenAI's first custom AI chip and the first part of a multigeneration compute platform they are building together, with plans to deploy it at gigawatt scale from 2026; the two companies disclosed matching terms in regulatory filings but did not name the counterparty or the chip, according to the report.

**「Impact」** The deal would place Oracle alongside a broader push to fund AI hardware with debt: Broadcom has been working to arrange more than $50 billion in financing for the OpenAI chip program, the Wall Street Journal reported, with Oracle, Broadcom and SpaceX pursuing large AI-chip debt deals through private credit.

<details><summary>References</summary>
<ul>
<li><a href="https://au.finance.yahoo.com/news/broadcom-openai-deal-hit-infrastructure-040805533.html">Broadcom , OpenAI deal hit as infrastructure costs take center stage</a></li>
<li><a href="https://in.investing.com/news/stock-market-news/broadcom-rises-3-on-openai-custom-jalapeno-chip-reveal-5468679">Broadcom rises 3% on OpenAI custom &quot; Jalapeño &quot; chip reveal By...</a></li>
<li><a href="https://tickergrove.com/stories/broadcom-50b-openai-chip-financing-oracle-debt-wave-20261008">Broadcom Is Arranging $50 Billion-Plus for OpenAI &#x27;s Custom Chips ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/broadcom-oracle-spacex-tap-private-233758270.html">Broadcom , Oracle And SpaceX Tap Private Credit For AI Hardware...</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---
{% endraw %}
