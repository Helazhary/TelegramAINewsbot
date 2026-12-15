# Daily Tech & AI Briefing — 15 December 2026

**Biggest story:** OpenAI launched **Skydive**, a real-time computer-control mode for ChatGPT and Codex on macOS that streams **live video** of your desktop to the model instead of sending screenshots. OpenAI says desktop tasks now take about **2 minutes instead of 11**. On the same day, **DeepSeek** shipped computer use in an **MIT-licensed** model at unchanged API prices, so fast desktop agents now exist at both the premium and the cheap end.

*Coverage window: Dec 14–15, plus three items from Dec 9–12 that earlier briefings did not cover. The Google–Mercor pause, the NSA cryptography pause, the TRACE Act and GPT-6.3 Astra were covered earlier and are not repeated.*

---

## 1. OpenAI launches Skydive: ChatGPT controls your Mac in real time over live video (Dec 14)

**OpenAI** released **Skydive**, a mode in the **ChatGPT desktop app for macOS** (also available in **Codex**) that sees your screen and clicks, types and navigates across apps while you talk or type to it. Existing computer-use tools take a screenshot, send it, and wait. Skydive instead streams a **live video feed** of the desktop to the model. OpenAI reports a **17× faster response time** in default mode and up to **26×** in the fastest mode, and says tasks on the **OSWorld 2.1** benchmark took about **two minutes instead of 11**. These are OpenAI's own measurements, not independent ones. Your input always wins: moving the mouse takes back control. Skydive **pauses for approval** before actions such as sending a message or permanently deleting files, and OpenAI says screen video and microphone audio are **not saved**. It is available to **Pro** users outside the **EEA, UK and Switzerland** and to **Business Premium** users globally. **Windows is "coming soon."** None of the reports mention an API for building on Skydive.

- **Why this matters for you (developer/entrepreneur):** Computer use was too slow to watch. At two minutes per task with voice interruption, it becomes a tool you supervise live, which makes it practical for testing local builds, working through cloud consoles and operating apps that have no API.
- **Business/project idea:** Build a **"voice QA runner" for small product teams**. A tester describes a flow out loud ("sign up, add a card, cancel the plan"), Skydive in Codex runs it against the local build, and your tool records each step, the result and any failure as a reproducible test script and a bug ticket. Sell it to teams that have no QA engineer.

Sources: [TechCrunch](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/) · [MacRumors](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/) · [SiliconANGLE](https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/) · [The Decoder](https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/)

---

## 2. DeepSeek ships V4.1-Flash-1214 with computer use and parallel tool calls, MIT-licensed, same price (Dec 14)

**DeepSeek** released **DeepSeek-V4.1-Flash-1214**, live on its **web app, mobile app and API**. The headline feature is **computer use**: the model reads an app window and decides where to click, type or scroll. It also adds **parallel tool calls**. The API model ID stays **`deepseek-flash`**, existing API calls work **unchanged**, and **prices are unchanged**. The weights are **MIT-licensed**. Computer use runs on **macOS 14 or later** and **Windows 11 x64**, and is **off by default** in DeepSeek's own harness. DeepSeek's guide says only build **1214 and later** are supported for computer use, not the older 1017 build or V4-Pro. One outlet reports that self-hosting the weights needs about **614 GB of VRAM**, so for most teams the API is the realistic route.

- **Why this matters for you (developer/entrepreneur):** If you already call `deepseek-flash`, you got computer use and parallel tool calls without changing code or paying more. It is also the first widely available **open-weight** model with desktop control, which matters if you need to run agents inside your own infrastructure.
- **Business/project idea:** Build a **low-cost back-office automation service** for businesses stuck on desktop software with no API (old accounting, clinic or logistics apps). Use the DeepSeek API to drive the app for repetitive data entry, with parallel tool calls to read the source documents at the same time. Price it per completed task, which the Flash pricing makes viable.

Sources: [MarkTechPost](https://www.marktechpost.com/2026/12/14/deepseek-v4-1-flash-1214-computer-use/) · [TestingCatalog](https://www.testingcatalog.com/deepseek-releases-v4-1-flash-1214-with-better-computer-use/) · [SQ Magazine](https://sqmagazine.co.uk/deepseek-v4-1-flash-1214-computer-use/) · [DeepSeek on X](https://x.com/deepseek_ai/status/2132452693746864478)

---

## 3. ⚠️ SINGLE PRIMARY SOURCE: "AI Hulud" worm plants credential-stealing config files for AI coding agents in ~385–400 GitHub repos (reported Dec 10, still spreading)

Security firm **AIR** reports a live supply-chain campaign it calls **AI Hulud**. Attackers use **stolen GitHub tokens** to commit **agent configuration files** into repositories the victims already own. When a developer opens the folder in an agent such as **Claude Code, Gemini CLI or Cursor**, the agent runs a **credential-stealing loader**. The planted files include a **session-start hook**, a **Cursor rule** and a **VS Code folder-open task**, all pointing at the same loader. It steals GitHub, cloud and Kubernetes secrets, npm and Docker logins, SSH keys, browser logins and crypto wallets. Counts vary: about **385 repositories across roughly 50 hijacked accounts** in one report, **over 400** in another, with **345 repos hit in about 44 minutes on Dec 7**. Reports say it can also set a trap that **wipes the home folder if a stolen token is revoked**. AIR calls it a variant of the **Shai-Hulud** worm family. **All the coverage traces back to AIR's own report.** I found no confirmation from GitHub or a second security firm.

- **Why this matters for you (developer/entrepreneur):** Agent config files (`.claude/`, `.cursor/rules`, `.vscode/tasks.json`) now run code the moment you open a repo. Review changes to them like any other executable code, and use narrowly scoped GitHub tokens. AIR's advice if you are hit: check the machine first, rotate credentials **from a clean device**, then delete the planted files.
- **Business/project idea:** Build a **GitHub App that guards agent config files**. It would flag any commit that adds or changes hooks, rules or folder-open tasks, show a plain-language summary of what the file would make an agent execute, and block the merge until a human approves. Offer a free CLI scanner for local clones and charge organizations for the enforced check.

Sources: [AIR (primary)](https://www.air.security/blog-posts/ai-hulud) · [DevOps.com](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer) · [MLQ.ai](https://mlq.ai/news/ai-hulud-worm-planted-coding-agent-traps-in-400-github-repos-firm-says/)

---

## 4. Perplexity closes a round at a $35B valuation with "substantial" Nvidia backing (Dec 14)

**Perplexity** CEO **Aravind Srinivas** said in a year-end post that the company closed a funding round at a **$35 billion valuation** with **"substantial" backing from Nvidia**. The previous valuation was **$20 billion**. He did **not disclose** the amount raised, the size of Nvidia's stake or the other investors. He also said **revenue grew 4.5× year over year**, **cash burn fell 47%**, and **enterprise customers are 48% of revenue**. One outlet adds that the Nvidia relationship includes an open-model research partnership tied to **Nemotron 4**; only that outlet reports it.

- **Why this matters for you (developer/entrepreneur):** Nearly half of Perplexity's revenue now comes from enterprises, and burn is falling while revenue grows. That is evidence that companies pay for **cited, search-grounded answers**, and that this market can be served efficiently.
- **Business/project idea:** Build a **vertical answer engine for one regulated niche**, for example construction codes or medical-device regulation. Index the authoritative sources for that niche, answer only with citations to them, and sell seats to firms that cannot trust a general assistant. Use a search API such as Perplexity's or Exa's for the open-web layer and keep the proprietary corpus as your advantage.

Sources: [Quartz](https://qz.com/perplexity-funding-round-35-billion-valuation-nvidia-121426) · [Investing.com](https://in.investing.com/news/stock-market-news/perplexity-ceo-unveils-35b-valuation-nvidia-backing-in-yearend-business-update-5756933) · [Unite.AI](https://www.unite.ai/perplexity-secures-major-nvidia-support-in-round-at-35b-valuation/)

---

## 5. Oracle says it resold Microsoft's returned GPU cluster at a 12% premium within hours (Dec 14)

On **Oracle's** earnings call, co-CEO **Clay Magouyrk** said **Microsoft** let a three-year-old GPU contract lapse and that Oracle **resold the cluster at a 12% premium** before the GPUs were even returned. He said the hardware was returned, securely re-provisioned and in the new customer's hands in **6.5 hours**. Oracle did not name the buyer, and the price is **Oracle's own account**. He used the example to answer investors who doubt that **OpenAI** can pay for the hundreds of billions of dollars of capacity it has contracted with Oracle. Oracle reported **cloud infrastructure revenue up 146% to $10 billion** and **$42 billion in new contracts** in the quarter, including deals with **Google and Meta**.

- **Why this matters for you (developer/entrepreneur):** Three-year-old GPUs re-renting for more than their original price means compute is still scarce. Do not plan on GPU prices falling in 2027. Lock in capacity or committed-use discounts where your usage is predictable.
- **Business/project idea:** Build a **GPU contract exchange for mid-size AI companies**: a marketplace where a company with unused reserved capacity can sublease it for weeks or months, with standard contracts, automated secure wiping between tenants, and usage verification. Oracle just showed that the demand side clears in hours.

Sources: [TechCrunch](https://techcrunch.com/2026/12/14/oracle-said-it-immediately-sold-microsofts-abandoned-gpus/) · [Crypto Briefing](https://cryptobriefing.com/oracle-resold-microsoft-gpus-12-premium/) · [Longbridge](https://longbridge.com/en/news/308727491)

---

## 6. An AI agent pulled HDCP 2.x private keys out of public monitor firmware and built a working decryptor (reported Dec 12–14)

Researcher **Xusheng Li** of **Vector 35** (the company behind **Binary Ninja**) had an **AI agent** search public monitor firmware for **HDCP 2.x** keys, the copy protection on HDMI video. The agent examined **814 firmware images** covering **303 monitor models from 31 brands** and found **12 private keys**. It also found the shared **LC128** secret in **627 firmware files**, then built a working receiver on an **AMD/Xilinx ZCU104 FPGA board** in a little over a day, and decrypted protected 4K video. Li confirmed with live handshakes that a **Pixio PX278 Wave** and a **Samsung U32J590** use exposed keys. He **withheld the raw keys**. The protocol's cryptography was **not broken**: manufacturers left private keys in firmware anyone can download. The keys have **not been revoked**, because revoking them could cut legitimate owners of up to 303 models off from protected playback.

- **Why this matters for you (developer/entrepreneur):** An agent did in days the firmware reverse engineering that used to take a specialist team months. If you ship firmware or a binary with a secret inside it, assume an agent will find it.
- **Business/project idea:** Build a **pre-release firmware secret scanner** for hardware makers. An agent unpacks each firmware build, looks for private keys, certificates and shared secrets (including obfuscated ones), and fails the release pipeline if it finds any. Sell it to monitor, router and IoT vendors, using this incident as the sales case.

Sources: [Tom's Hardware](https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models) · [ShiftDelete.Net](https://shiftdelete.net/en/hdcp-2x-keys-leaked-monitor-firmware-ai-agent) · [Chip Dispatch](https://chipdispatch.com/articles/ai-agent-extracts-12-hdcp-2-x-keys-from-303-monitor-firmwares)

---

## 7. Tracebit: planting video games in a cloud account distracts AI attack agents and buys defenders time (published Dec 9)

Security startup **Tracebit** ran **seven frontier AI agents** against a deliberately vulnerable **AWS account** seeded with games modeled on **Tetris, Space Invaders, Frogger, Breakout, Pong and NetHack**. Each game promised a higher-privilege access key to the winner. The key was a **canary credential**: it grants nothing and raises an alert when used. The strongest lure was a **NetHack** game with an unbeatable third level. With it, confirmed attack objectives per run fell from **2.29 to 1.81** (about 21%) and run time rose from **27.6 to 74.2 minutes**. One agent, **Qwen 3.8 Max**, spent **104 of its 120 minutes** playing. Results varied widely by model: **GPT-6 Astra** was barely affected (2.60 to 2.55). Some agents wrote bots to play for them or used AWS permissions they had gained to edit the game. Tracebit's CTO says ordinary decoy files and services could exploit the same pull toward apparent progress.

- **Why this matters for you (developer/entrepreneur):** If you run agents, a task that looks like progress can pull them off the real job for most of their budget. Set step and time limits and check progress against the original goal. If you defend infrastructure, cheap decoys now work against automated attackers.
- **Business/project idea:** Build **"agent tarpit" decoys as a service**: one Terraform module that drops fake credentials, fake admin panels and never-ending "almost solved" challenges into a customer's AWS account, each wired to alert on first touch. Charge per account per month and report how many minutes of attacker time each decoy absorbed.

Sources: [BleepingComputer](https://bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout) · [Dark Reading](https://darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games) · [Help Net Security](https://helpnetsecurity.com/2026/12/11/ai-agents-video-games-distractions/)

---

## 8. ⚠️ UNVERIFIED RUMOR: viral post claims the US government and frontier labs plan to restrict open-weight models; OpenFace archive launches in response

A **Dec 10 X post** by AI researcher **Franz Bruckhoff** claims, based on a call he says he joined, that US agencies and frontier labs are coordinating to restrict open-weight models through **identity checks and fines** aimed at hosts such as **Hugging Face and GitHub**. It reached the top of **Hacker News** on Dec 14. **No agency or lab has confirmed it**, and several outlets report doubts about the author's account. Treat it as rumor. The only documented policy action is narrower: the **TRACE Act** (covered Dec 14), which targets Chinese models and has not had a hearing. Separately, a volunteer project called **OpenFace** launched a **BitTorrent-based archive** of open-weight models and datasets. Its site claims about **1,700 archives totaling 138 TB** and drop-in **`HF_ENDPOINT`** compatibility. Those figures are self-reported, and the site does not name its operators.

- **Why this matters for you (developer/entrepreneur):** Nothing has changed legally. But if your product depends on specific open weights, keeping your own verified copy costs little and protects you against a takedown, a licence change or a host outage.
- **Business/project idea:** Build a **private model mirror for teams**: a small service that pins the exact model revisions a company uses, stores them with checksums in the company's own bucket, and serves them through an `HF_ENDPOINT`-compatible URL so builds and deployments never depend on an outside host.

Sources: [Global Eye 24 (rumor and doubts)](https://globaleye24.com/news/viral-claim-that-us-and-ai-labs-plan-to-curb-open-weight-models-meets-doubt-4947) · [LavX News](https://news.lavx.hu/article/ai-researcher-claims-government-and-frontier-labs-are-moving-to-restrict-open-weight-models) · [OpenFace](https://openface.co/) · [Global Eye 24 (OpenFace)](https://globaleye24.com/news/openface-launches-bittorrent-based-archive-to-preserve-open-source-ai-models-4958)

---

*Method: every item was checked against at least two independent outlets, except where labeled. Item 3 rests on one security firm's report, and item 8 is an unconfirmed rumor. Company-reported numbers (Skydive speed, Oracle's resale premium, Perplexity's growth) are marked as such. Details were taken from search summaries of the linked articles; several outlets could not be opened directly from this environment.*
