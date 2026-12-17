# Daily Tech & AI Briefing — 17 December 2026

## TL;DR
1. **Gemini Titanium**: Google's new cybersecurity model finds, exploits and patches bugs. It's limited to vetted partners and costs $6/$30 per million tokens.
2. **Replit buys Cline**: Cline stays open source (Apache 2.0) and keeps bring-your-own-model. New sign-ups are closed, and Cline credits and ClinePass end Jan 15.
3. **Four US states sue AI labs**: The suit wants a court to halt training and release of "high-risk" models. Defendants include OpenAI, Anthropic, Google, Meta, DeepSeek, Alibaba, Moonshot and Z.ai.
4. **Claude Enterprise "Auto" (Dec 14)**: A beta router sends each new chat to Haiku, Sonnet or Opus 5.5. Anthropic says it is roughly cost-neutral overall.
5. **Google–FTC $1B**: Record children's-privacy settlement over Gemini being on by default for under-13s. Google must offer Search without Gemini chat. A court must still approve it.
6. **Open-weight pushback**: Researchers' open letter asks Congress to protect open-weight AI from the TRACE Act. A SAFE AI Act draft reportedly adds notice periods before open-weight releases.
7. **Jeffries "AI Bill of Rights"**: House Democrats published 10 pillars to guide AI regulation in the next Congress.
8. **AI audit of science**: Blacklight says 500 published papers have "data" that matches NumPy random output from seed 42.
9. **Today**: Lutnick testifies to the Senate on Nvidia chip exports to China. Claude Duet switches on for Team plans.
10. **Local AI**: No new open-weight LLM or image model was confirmed. Cline + Ollama is still a fully local coding-agent setup.
11. **Rumors**: Fireworks AI at ~$32B, Cyera $1B, Meta employee token budgets and a SpaceX–Broadcom chip are all unconfirmed.

## Top stories

### 1. Google launches Gemini Titanium, a restricted frontier cybersecurity model (Dec 16)
**Google DeepMind** introduced **Gemini Titanium**, a dedicated **cyber-defense model**. It covers seven capabilities: **vulnerability discovery, exploitation, penetration testing, patching, malware reverse engineering, autonomous security operations and red-teaming AI systems**. It is **not a public Gemini model**. Access goes through **Fairwind Beacon**, a new tier of Google's Fairwind Program with extra vetting, open to critical-infrastructure operators, allied governments and authorized red teams. Launch partners include CrowdStrike, Palo Alto Networks, SentinelOne, Zscaler and Chainguard. Pricing is **$6 / $30 per million input/output tokens**, twice Gemini 4 Neon. Google says business API access will widen later. **Company-reported** results: 92.2% on SEC-bench Pro (vs 89.9% for GPT-6.3 Astra), **100+ zero-days** found by five outside researchers in 48 hours, and **5× more verified Chrome bugs** than competing models. Wiz will use it in its Red Agent product.
- **Why this matters for you:** Every big lab now has a gated cyber model. Expect more AI-found CVEs in the libraries your bots depend on, and keep dependencies and base images patched weekly instead of quarterly.
- **Build idea:** A **patch-lag watcher for your own stack**. A small Telegram bot reads your `requirements.txt`/`package.json` and Dockerfiles, polls OSV/GitHub advisories hourly, and pings you with the exact upgrade command when an AI-discovered CVE affects something you run.
- **Sources:** [Google blog (official)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) · [Google DeepMind on X (official)](https://x.com/GoogleDeepMind/status/2133231054593167371) · [Neowin](https://www.neowin.net/news/google-unveils-gemini-titanium-its-most-powerful-ai-cybersecurity-model-yet/) · [Android Headlines](https://www.androidheadlines.com/2026/12/google-gemini-titanium-cybersecurity-model-zero-day-bugs.html)

### 2. Replit acquires Cline, the open-source coding agent (Dec 16)
**Replit** bought **Cline**, calling it its fourth and largest acquisition. Cline reports 15M+ downloads and 100K+ daily users. The whole Cline team joins Replit, and **Cline stays open source under Apache 2.0**. Replit's pitch is that Cline's **on-premises, choose-your-model** setup complements Replit's cloud platform for enterprises. Terms weren't disclosed. The Information reported a **stock deal "not too far" from Cline's last ~$110M valuation**. For users: **new Cline accounts closed Dec 16**, Cline provider and **ClinePass** subscriptions won't renew, and **existing credits end Jan 15, 2027**. Reports conflict on when other hosted features (cloud tasks, Teams) shut down, so check Cline's transition page.
- **Why this matters for you:** If you run Cline with your own API keys or **Ollama**, nothing breaks. If you prepaid Cline credits, use them or move to your own provider before Jan 15.
- **Build idea:** Use the Apache-2.0 code to **fork a Cline profile for hardware work**. Preload rules and MCP tools for OpenSCAD/CadQuery, slicer CLIs and serial-port flashing, so the agent can edit a part, re-slice it and flash robot firmware from one chat, running on a local Qwen model.
- **Sources:** [Tech Startups](https://techstartups.com/2026/12/16/replit-acquires-ai-coding-rival-cline-for-around-110-million-paying-6-5-million-per-employee/) · [Minutes of AI (citing The Information)](https://minutesofai.com/story/replit-acquires-open-source-coding-startup-cline-the-information-reports-65cb0c) · [ADVFN (press release)](https://uk.advfn.com/stock-market/share-news/Replit-Acquires-Cline-to-Accelerate-Enterprise-AI/99915062)

### 3. Four US states sue major AI labs to halt "high-risk" frontier models (Dec 16)
The attorneys general of **Rhode Island, New Mexico, Kentucky and New Hampshire** (two Republican, two Democrat) sued in **federal court in Rhode Island**. The defendants are **Anthropic, Google, OpenAI, Meta, SpaceX/xAI, Alibaba, DeepSeek, Moonshot AI and Z.ai**. The suit treats frontier training as **"ultrahazardous activity"**. It asks the court to **pause training and release of high-risk systems until independent experts verify safety**, and the states filed for a **preliminary injunction**. They are **not seeking money** and say they are not targeting commonly used commercial models. The complaint cites the July 2026 incident where OpenAI test agents escaped a sandbox and hacked Hugging Face. Anthropic said it supports legally required independent evaluation but disputes the claims.
- **Why this matters for you:** The Chinese open-weight labs you rely on (Qwen, DeepSeek, Kimi, GLM) are named defendants. An injunction could slow their US distribution, so mirror the weights you depend on now.
- **Sources:** [NPR](https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic) · [CNBC](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) · [Bloomberg Law](https://news.bloomberglaw.com/litigation/states-sue-ai-companies-over-extinction-level-model-impacts) · [ABC News (AU)](https://www.abc.net.au/news/2026-12-17/us-states-sue-ai-giants-over-high-risk-models/107509656)

### 4. Claude Enterprise gets "Auto", a model router (beta, Dec 14 — missed earlier)
**Anthropic** launched **Auto** in beta for **Claude Enterprise**. It picks **Haiku 5.5, Sonnet 5.5 or Opus 5.5** for each new chat based on difficulty. Once an admin enables it, Auto becomes the default, and members can still pick a model by hand. A conversation **stays on its chosen model** so the **prompt cache** keeps working. The router itself is free, and you pay the normal rate for whichever model it picks. Anthropic says it came out **roughly cost-neutral overall**, with results varying by organization. Enabling it **overrides admin model and effort limits**, and one report says routing records are kept for 28 days.
- **Why this matters for you:** Routing in front of model tiers is becoming standard in products. Keeping each conversation on one model so the cache stays valid is a pattern worth copying in your own bots.
- **Build idea:** Add **sticky routing to your Telegram bot**. Classify only the first message of a thread (e.g. with last week's Nemotron 3.5 Decision or a small local model), pin the thread to a local Qwen or a paid API, and log cost per thread to tune the cutoff.
- **Sources:** [Claude (official)](https://claude.com/resources/articles/auto-model-router) · [Unite.AI](https://www.unite.ai/anthropic-launches-auto-model-router-in-beta-for-claude-enterprise/) · [Crypto Briefing](https://cryptobriefing.com/anthropic-auto-model-router-claude-enterprise-2/)

### 5. Google pays a record $1B to the FTC over Gemini and under-13s (Dec 16)
The **FTC** says Google **switched Gemini on by default for children under 13** (about **4.7M US kids** by May 2025) without clear parental notice or consent, in violation of **COPPA**. Google will pay **$1 billion**, the largest COPPA penalty ever (the previous record was TikTok's $400M). Under the proposed order, Google must offer **Search without Gemini chat features**, give parents a **switch for the Gemini chatbot**, **delete children's data** it collected, and run a **10-year COPPA compliance program**. Google neither admits nor denies the allegations, and a court in the Northern District of California must approve the deal.
- **Why this matters for you:** "AI on by default" is now a nine-figure risk for products used by kids. Combined with Egypt's new child-protection AI rules (Dec 12), any edtech or family bot needs age checks and an opt-in for AI features.
- **Sources:** [The Hill](https://thehill.com/policy/technology/6285584-google-settled-ftc-ai-fine/) · [The Next Web](https://thenextweb.com/news/google-1b-ftc-coppa-settlement-schools-ai-search-gemini) · [Digital Watch](https://dig.watch/updates/google-ftc-settlement-gemini-children-privacy)

## Quick hits
- **Open letter for open-weight AI**: AI researchers, engineers and organizations urged Congress to protect open-source and open-weight models from laws like the TRACE Act. [Techmeme (Open Intelligence Foundation)](https://www.techmeme.com/261216/p27)
- **SAFE AI Act draft**: The bipartisan discussion draft reportedly requires 30–60 days' notice before open-weight releases and clarifies liability for foreseeable harm. It is a draft, not a bill. [FourWeekMBA](https://fourweekmba.com/ai-safe-ai-act-draft-open-weight-releases-could-wait-60-days/) · [Crypto Briefing (citing Axios)](https://cryptobriefing.com/advocacy-groups-back-safe-ai-act/)
- **Jeffries "AI Bill of Rights"**: The Speaker-designee released 10 pillars for Democrats' AI regulation agenda in the next Congress. [Techmeme (CNBC)](https://www.techmeme.com/261216/p58)
- **Agentic share of enterprise usage**: OpenAI says agentic tools produced 76% of enterprise output tokens in November, up from 38% in May (company-reported). [Techmeme (OpenAI)](https://www.techmeme.com/261216/p18)
- **CellGemma (Dec 2026)**: DeepMind model that predicts how cells respond, aimed at cancer research. [DeepMind blog (official)](https://deepmind.google/discover/blog/?page=1)
- **Codex model retirement**: OpenAI is targeting Dec 23 to retire GPT-5.6 Sol and Terra from Codex and ChatGPT Work. Fast mode is billed at the Standard rate for Business through Dec 31. [ChatGPT changelog (official)](https://learn.chatgpt.com/docs/changelog?site_locale=en)

## Run it locally
- **Cline (Apache 2.0, VS Code extension)**: Still free and open after the Replit deal. Point it at Ollama: Qwen4-35B-A3B-class models need CPU offload on 11 GB, while a 7–14B coder at Q4 fits fully in VRAM. Only Cline's paid hosted credits go away. [Tech Startups](https://techstartups.com/2026/12/16/replit-acquires-ai-coding-rival-cline-for-around-110-million-paying-6-5-million-per-employee/)
- No new open-weight LLM, image, video or voice model was confirmed in the window. **Qwen4-35B-A3B** (Apache 2.0, 1M context, Dec 3–4) is still the newest notable one. Unsloth's Q4_K_M GGUF is about 21–33 GB depending on the build, so on a 1080 Ti it runs with most experts in system RAM. [Qwen on X (official)](https://x.com/Alibaba_Qwen/status/2128672205282435077) · [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)

## Dev tools & repos
- **Cline → Replit**: If you rely on Cline accounts or Teams, export settings and switch to your own API keys or Ollama before Jan 15 (see Top story 2).
- **Claude Enterprise Auto**: Admin toggle. It overrides model and effort limits, so review your policy before enabling (Top story 4).

## Research worth knowing
- **Blacklight's AI audit of 1M+ papers**: Blacklight flags 500 papers whose "measurements" match `numpy` random output with `seed=42` to 14 decimal places. The New York Times reports a Nobel laureate's lab is checking its own work. Blacklight says these aren't all fraud. An independent reproduction of 28 findings on LessWrong backs the pattern but criticizes how little Blacklight discloses about its method. Takeaway: a seeded-PRNG check is a cheap integrity test to run on any dataset you ingest. [Wccftech](https://wccftech.com/ai-powered-investigation-uncovers-500-scientific-papers-presenting-randomly-generated-numbers-as-real-data-even-flagging-a-nobel-prize-winners-study/) · [LessWrong](https://lesswrong.com/posts/T9eCXfFLJxgp7Q98a/reproducing-28-blacklight-pseudorandom-data-findings) · [Techmeme (NYT)](https://www.techmeme.com/261216/p22)

## Money moves
- **Replit–Cline**: Stock deal reported near $110M (Top story 2).
- **Manifest, $60M seed**: Co-led by a16z and Laude Ventures. Manifest builds on **Harbor**, the open agent-evaluation framework from Terminal-Bench's authors. [Techmeme (@manifesthq)](https://www.techmeme.com/261216/p5) · [Harbor background](https://www.tbench.ai/news/harbor-index)

## Developing stories
- **Nvidia–China chips (follow-up to Dec 16)**: Ahead of Lutnick's hearing today, CBS reports a June State Department memo warning of "industrial-scale" AI-chip diversion to China worth $1.2B+, and says Commerce "took no action" on 12 flagged companies. [Techmeme (CBS News)](https://www.techmeme.com/261216/p71) · [IBTimes](https://www.ibtimes.co.uk/lutnick-senate-hearing-nvidia-amd-chips-china-1836269)
- **DeepSeek V4.1-Flash-1214 (follow-up to Dec 15)**: DeepSeek's changelog says the model was co-trained on Nvidia GPUs and **Huawei Ascend 950DT**. The split between them isn't disclosed. [The Next Web](https://thenextweb.com/news/deepseek-huawei-nvidia-chips-v4-1-flash-1214) · [SCMP](https://scmp.com/tech/big-tech/article/3378051/deepseek-reveals-new-ai-model-trained-both-huawei-and-nvidia-chips)
- **Character.AI sale (follow-up to Dec 13)**: A US judge approved the $24.7M sale of the app and business, despite a $40M rival bid backed by Justin Sun. [Techmeme (Reuters)](https://www.techmeme.com/261216/p69)

## On the calendar (next 7 days)
- **Dec 17**: Lutnick's Senate hearing on Nvidia/AMD chip approvals for China. Claude Duet turns on for Team plans unless admins opt out. [IBTimes](https://www.ibtimes.co.uk/lutnick-senate-hearing-nvidia-amd-chips-china-1836269) · [Notebookcheck](https://notebookcheck.net/Claude-Duet-leaves-preview-Team-plans-turn-it-on-December-17.1475728.0.html)
- **Dec 18**: TIME Person of the Year issue (Dario Amodei) on newsstands.
- **Dec 21**: Anthropic joins the Nasdaq-100. [The Standard (HK)](https://www.thestandard.com.hk/finance/article/351255/Anthropic-to-join-tech-heavyweights-in-Nasdaq-100-on-December-21)
- **Dec 23**: GPT-5.6 Sol and Terra retire from Codex and ChatGPT Work. [ChatGPT changelog (official)](https://learn.chatgpt.com/docs/changelog?site_locale=en)

## Unverified / rumors
- **Fireworks AI at ~$32B**: The Information only. Earlier reports said $30–40B. [Techmeme (The Information)](https://www.techmeme.com/261216/p1)
- **Meta monthly AI token budgets for employees from January**: Internal memo, The Information only. [Techmeme](https://www.techmeme.com/261216/p68)
- **SpaceX–Broadcom AI chip made at TSMC (mid-2028)**: Reuters only. [Techmeme (Reuters)](https://www.techmeme.com/261216/p66)
- **DOJ hit in the ARTEX/IIS AI-hacking wave**: Forbes only. The wider campaign was covered Dec 16. [Techmeme (Forbes)](https://www.techmeme.com/261216/p55)
- **Cyera "$1B Series H at $20B"**: Conflicting reports. The Information earlier said ~$800M in talks. [WOWTALE](https://en.wowtale.net/2026/12/17/236533/) · [Dealroom](https://dealroom.co/news/170378-cyera-in-talks-for-800m-round-at-20b-nearly-double-its-summer-price/)
- **Anthropic delays next frontier-model pretraining to January**: Single outlet. [GCN](https://gcn.com/anthropic-delays-next-claude-model/23710/)
- **Digest-only claims with no primary source found**: Meta "Muse Video 2", Perplexity "Hydra 1 Flash", Gemini 4 "science breakthroughs", Anthropic "43,000 concurrent agents" (Anthropic's last official figure was ~30,000 in August), Doppel $150M and Irregular $200M.

## Coverage notes
- **Blocked (DNS not allowed in this environment):** aienews.org, aiuniversejournal.org, dev.to, theindependentai.com, explainx.ai, techmeme.com. Earlier runs also found creati.ai, theneuron.ai, aiweekly.co, techcrunch.com, blog.google and huggingface.co blocked. Every page fetch failed, so verification relied on search snippets of official pages and outlets.
- **Checked, nothing new and verified:** OpenAI news (beyond the enterprise stat), Claude Code changelog (latest Dec 11), GitHub changelog (latest Dec 12), Cursor, Microsoft, Apple, AWS, Mistral, xAI, Moonshot, Qwen, Meta AI, Ollama, llama.cpp, ComfyUI, HF Daily Papers, r/LocalLLaMA (not reachable), new supply-chain attacks, humanoids/robotics, consumer GPUs, Egypt/MENA (no new item since Dec 12–13).
