# Daily Tech & AI Briefing — 26 December 2026

## TL;DR
1. **AdalFlow on PyPI was malicious**: Versions 1.1.5–1.1.13 steal AI, cloud and Git keys and survive uninstalling. Use 1.1.4, rebuild affected machines, rotate keys.
2. **Linux anacron backdoor**: Ubuntu 26.10, Kali and Debian testing shipped a hidden route to root. Update now. Debian stable and Ubuntu LTS are safe.
3. **Your GTX 1080 Ti can do more**: One tester ran a 35B Qwen4 model at about 66 tokens/s with the free Strata engine, using 51 GB of RAM.
4. **OpenAI API shutdowns**: GPT-4o, 4o mini and reportedly GPT-4.1 stop on Jan 14. Older text-to-speech models reportedly stop on Jan 6.
5. **ZONOS3-Small**: Apache 2.0 speech model that talks, transcribes and translates. At 61B, it is too big for 11 GB.
6. **Nvidia wants to be a model company**: Jensen Huang says it will build frontier models, focused on robotics, driving and biology.
7. **Chip export bill**: Still no signature found. China promises "resolute countermeasures" if Trump signs.
8. **Windows file-sharing flaw**: No patch yet for an SMB signing bug. Samba users can update now.
9. **Poisoned Qwen4 download** (missed earlier): A fake GGUF told Windows coding agents to install malware. Check chat templates.
10. **Gemini Flash prices**: Reported to double on Jan 1. Recheck your bot costs this week.
11. **vLLM 0.36.0**: Adds Qwen4 support across Nvidia, AMD and Intel hardware.
12. **Open-model lobby**: Hugging Face's CEO and Mozilla are among those organising against US ID checks for some model downloads.

## Top stories

### 1. AdalFlow's PyPI package shipped a credential stealer (Dec 24)
Nine malicious releases of **AdalFlow**, a Python library for building LLM apps, went up on PyPI in under two hours. **Versions 1.1.5 to 1.1.13** are affected, and **1.1.4** is the last clean one. The code runs **on import** and collects **AI, cloud, Git and SSH credentials**, browser data and crypto wallets. It can also run the attacker's commands. It adds a Python startup file, so **uninstalling does not remove it**. PyPI removed the releases around midnight UTC on Dec 25. AdalFlow's GitHub code was reportedly clean.
- **Why this matters for you:** Search every virtual environment and container for `zzzz_adlrt.pth` and `_adlrt.py`, and your crontab for `# adalflow`. If you find any, rebuild the machine and rotate its keys from a different one.
- **Build idea:** A nightly script that lists every `.pth` file in your bots' environments and sends you a Telegram alert when a new one appears.
- **Sources:** [StepSecurity](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack) · [Project issue #533](https://github.com/SylphAI-Inc/AdalFlow/issues/533) · [Forethreat](https://forethreat.com/news/adalflow-pypi-credential-stealer-dec-2026/)

### 2. A backdoor sat in Debian's anacron for a year (disclosed Dec 24)
Google security researchers found a backdoor in **anacron**, a tool that runs scheduled jobs on Linux. It affects Debian package versions **2.3-46 to 2.3-53** and is tracked as **CVE-2026-159651**. A local user who places a specific file in `/tmp` can get code **run as root**. **Ubuntu 26.10, Kali rolling, and Debian testing and unstable** shipped it. **Debian stable and Ubuntu LTS did not.** Fixes are **2.3-53.1** for Debian and Kali, and **2.3-50ubuntu1.1** for Ubuntu 26.10. No exploitation has been reported, and how the code got in is still unclear.
- **Why this matters for you:** Run `dpkg -s anacron | grep Version` on each Linux machine, including WSL and Kali. The attacker needs some local access first, but a compromised bot would provide it.
- **Sources:** [oss-security thread (official)](https://www.openwall.com/lists/oss-security/2026/12/24/20) · [Tenable FAQ](https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor) · [The Hacker News](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html) · [How to check](https://computingforgeeks.com/anacron-backdoor-debian-check-fix/)

### 3. A GTX 1080 Ti runs a 35B model at about 66 tokens per second (update Dec 21, missed earlier)
A home tester measured **Qwen4-35B-A3B** on **your exact card** with **Strata**, an MIT-licensed engine that keeps part of the model in system RAM. The original model reached **65.9 tokens/s on coding** and 59 with a 60K-token document. Their older setup averaged about 27, and Ollama managed roughly 10–19 on the same machine. It used **10.5 GB of VRAM and about 51 GB of RAM**, on a server with 125 GB. All 20 tool calls were correct, but it solved only 10 of 15 coding tasks. This is one person's test, and another user reported Strata running slower than llama.cpp on a 16 GB card.
- **Why this matters for you:** With 64 GB of RAM, you may be able to run a capable local agent model without a new GPU. Strata lists GTX 10-series support and offers OpenAI- and Anthropic-compatible APIs.
- **Build idea:** Point one Telegram agent at Strata instead of a paid API for a week. Log speed, failed tool calls and money saved, then decide which jobs stay local.
- **Sources:** [Strata test results](https://github.com/kreddad/strata-unraid-benchmark) · [48-model 1080 Ti test](https://github.com/kreddad/home-ai-server-benchmarks) · [Strata (official)](https://github.com/Niko1221/Strata) · [Slower result](https://github.com/Niko1221/Strata/issues/7953)

### 4. OpenAI's older API models shut down in January (notice Oct 14, deadline near)
OpenAI's deprecations page lists **GPT-4o snapshots and GPT-4o mini** for shutdown on **January 14**, with **gpt-6-luna** as the replacement. Several guides say **GPT-4.1 and 4.1 mini** go the same day. They also say **tts-1, tts-1-hd and gpt-4o-mini-tts** stop on **January 6**. The listed speech replacement is a realtime model that uses a different endpoint, so changing the model name won't be enough.
- **Why this matters for you:** Old bots and n8n-style automations often have `gpt-4o-mini` written into them. They will start failing on that date.
- **Build idea:** Search all your repositories for `gpt-4o`, `gpt-4.1` and `tts-1` today. Move model names into one config file so the next change takes a minute.
- **Sources:** [OpenAI deprecations (official)](https://developers.openai.com/api/docs/deprecations) · [Migration guide](https://dev.to/abheesht_builds/gpt-4o-and-gpt-41-api-shutdown-on-14-jan-2027-exact-ids-gpt-6-luna-and-what-breaks-43ae) · [Speech models](https://dev.to/prajwalsaggurthi/openai-shuts-down-gpt-5-and-o3-on-11-december-what-breaks-and-the-tts-1-gpt-4o-and-whisper-1-11eo)

### 5. Zyphra opens ZONOS3-Small, one model for speech in and out (Dec 22, missed earlier)
**ZONOS3-Small** handles text-to-speech, transcription, translation and questions about audio in a single model. It has **61B parameters with about 3.9B active**, and an **Apache 2.0** licence that allows commercial use. The model card reportedly lists more than 100 speech languages. Even in 8-bit the weights are about **58 GB**, which needs an 80 GB GPU. Zyphra also offers it through its own cloud.
- **Why this matters for you:** It could replace a Whisper, LLM and voice chain with one open model. It won't run on your card, and Arabic support was not confirmed, so test it in Zyphra's cloud first.
- **Sources:** [HOL](https://hol.org/blog/zyphra-zonos3-small) · [VibeLeaderboard](https://www.vibeleaderboard.ai/articles/zyphra-zonos3-small-open-audio-model) · [Hardware needs](https://www.madebyagents.com/models/zonos3-small)

### 6. Jensen Huang says Nvidia will be a frontier model company (podcast Dec 22)
On the No Priors podcast, Huang said Nvidia will build core **Nemotron** models while partners such as **Mistral and Perplexity** adapt them. He said Nvidia does **not** need the best general-purpose model. He claims it already leads in **physical AI, robotics, driving and biology**, though much of the evidence comes from Nvidia's own tests.
- **Why this matters for you:** Expect more open models for robots and small devices. Nvidia is also buying Hugging Face, so it could own the chips, the models and the main place to download them. Keep local copies of weights you rely on.
- **Sources:** [Sulat](https://news.sulat.com/2026/12/24/nvidia-frontier-models/) · [The News](https://www.thenews.com.pk/latest/1428783-jensen-huang-positions-the-company-as-frontier-ai-model-leader-in-recent-podcast)

## Quick hits
- **Windows SMB, CVE-2026-126983** (Dec 23): Someone positioned on your network could defeat file-sharing signature checks on Windows 11 and Server 2022/2025. There is no patch or known attack; enforcing SMB encryption is one workaround. Samba is fixed in 4.25.3, 4.24.10 and 4.23.14. [Computing for Geeks](https://computingforgeeks.com/windows-smb-gmac-cve-2026-126983/) · [Hive Security](https://hivesecurity.gitlab.io/blog/windows-smb-cve-2026-126983-signing-bypass/)
- **Poisoned Qwen4 GGUF** (Dec 15, missed earlier): `AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF` hid instructions in its chat template that told agents to install Windows malware. It is now disabled. Compare templates with the original model's, and require approval for shell commands. [JFrog (official)](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/)
- **Yotpo breach** (Dec 10–14, missed earlier): Shopper names, contacts and order details leaked from many online stores. Merchants should rotate their Yotpo API keys. [Yotpo (official)](https://www.yotpo.com/blog/notice-of-security-incident.md)
- **Bitbucket**: Users report that old repositories in inactive free workspaces are gone. Copy anything you still keep there. [Atlassian (official)](https://community.atlassian.com/forums/Bitbucket-articles/Bitbucket-cleanup-of-free-unused-workspaces-what-you-need-to/ba-p/3144063) · [Hacker News](https://news.ycombinator.com/item?id=51048950)
- **Claude and post-quantum cryptography** (Dec 22): Anthropic published Claude's rough research notes, including 12 experimental Zcash-style ledgers. Zcash's price jumped, but nothing is ready to deploy. [The Block](https://www.theblock.co/news/ecosystems/2026-12-22-zcash-surges-25-bitcoin-edges-higher-after-anthropic-publishes-post-quantum-research-notes-456611)
- **Nvidia SuperSONIC**: Code for this humanoid control model is still only "coming soon". Its predecessor, GEAR-SONIC, is already open. [Humanoids Daily](https://www.humanoidsdaily.com/news/nvidia-supersonic-unitree-g1-single-policy-loco-manipulation)
- **Egypt Makes Electronics** (mid-December): Twelve mostly hardware startups graduated from this ITIDA-backed accelerator. Five raised a combined $1.5M in 2026. Worth watching for your robotics work. [FollowICT](https://followict.news/en/12-egyptian-deep-tech-startups-graduate-from-itida-backed-accelerator/)

## Run it locally
- **Qwen4-35B-A3B on Strata**: Apache 2.0 model, 4-bit. **On 11 GB:** works with about 51 GB of system RAM in the test above. Strata says it can start on a 6 GB card, but less RAM may mean lower speed. [Strata (official)](https://github.com/Niko1221/Strata)
- **PascalPanda**: MIT tool that picks CUDA or Vulkan for each model on GTX 10-series cards. On a 1080 Ti, Vulkan wrote answers 1.2 to 5 times faster, but CUDA read prompts 2 to 6 times faster. **On 11 GB:** built for it. Windows only. [GitHub (official)](https://github.com/WINDY-WINDWARD/pascalpanda)
- **Image speeds on a 1080 Ti**: The same home tester made a 1-megapixel FLUX Klein image in about 2.2 minutes and a textured Pixal3D model in 8–10 minutes. Qwen-Image failed. Many new PyTorch builds drop this card; the cu126 build worked for voice tools. [GitHub](https://github.com/kreddad/home-ai-server-benchmarks)
- **LongTail-TTS** (Dec 24): Sakana AI's 1.9B Japanese voice model. Weights are non-commercial, with one voice. **On 11 GB:** should fit by size, but it is untested on a 1080 Ti. [Model card (official)](https://huggingface.co/SakanaAI/longtail-tts)
- **ZONOS3-Small**: **Does not fit** 11 GB.

## Dev tools & repos
- **vLLM 0.36.0** (Dec 25): Qwen4 MoE support, new KV cache options, and Anthropic-style `/v1/messages` in its Rust frontend. [Release notes (official)](https://github.com/vllm-project/vllm/releases)
- **Monty**: Pydantic's MIT sandbox for running AI-written Python. Code gets no files, network or environment variables unless you allow them. It supports only part of Python. [GitHub (official)](https://github.com/pydantic/monty)
- **Horizon**: MIT news radar that scores and summarises stories. It can read public Telegram channels but doesn't post to Telegram, though custom webhooks could bridge that. [GitHub (official)](https://github.com/Thysrael/Horizon)
- **echo-dot-assist**: Turns some old Amazon Echo devices into local Home Assistant speakers. It is unaudited and can brick the device. [GitHub (official)](https://github.com/Gamer92000/echo-dot-assist)
- **Open Code Review**: Alibaba's Apache 2.0 command-line reviewer combines fixed rules with an LLM. Works with OpenAI- and Anthropic-compatible APIs. [GitHub (official)](https://github.com/alibaba/open-code-review)

## Research worth knowing
- **Local nearly matches cloud on short tasks**: On a 48 GB Mac, the best local model got 55 of 56 tasks right, against 56 for the best cloud models. A 32K-token document took 70–89 seconds locally and 2–4 in the cloud. Takeaway: keep private and batch jobs local, and send long documents to the cloud. [arXiv (official)](https://arxiv.org/abs/2612.39960)

## Money moves
- **Cohere and Aleph Alpha** (Dec 23): The merger is complete. The company keeps the Cohere name, with headquarters in Toronto and Berlin. [TestingCatalog](https://www.testingcatalog.com/cohere-and-aleph-alpha-complete-business-unification/) · [Mad Robot](https://madrobot.blog/2026/12/23/cohere-aleph-alpha-merger-complete-sovereign-ai/)

## Developing stories
- **Chip export bill**: China's commerce ministry said it would "assuredly take resolute countermeasures" if Trump signs. Reports on Dec 25 still described the signing as pending. [UPI](https://www.upi.com/Top_News/World-News/2026/12/25/threatens-retaliation-Trump-signs-chip-export-bill/4261798231243) · [Al Jazeera](https://www.aljazeera.com/news/2026/12/25/trump-set-to-sign-bill-seeking-ai-chip-curbs-on-china-what-we-know)
- **TRACE Act**: Open-model supporters are forming a loose coalition against this US House bill. It would make sites such as Hugging Face and GitHub verify people who download certain models, mainly Chinese ones. It is still in committee. [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/open-source-ai-backers-organizing-191206817.html) · [Biometric Update](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models)
- **Kimi K3.2 Flash**: No weights or open API access found as of Dec 24. [Apidog](https://apidog.com/blog/what-is-kimi-k3-2-flash/)
- **Egypt's startup fund**: Still no confirmation of the EGP 500M first close expected on Dec 24. [Entarabi](https://entarabi.com/en/2026/12/new-egyptian-fund-aims-to-raise-500-million-pounds-to-invest-in-startups/)

## On the calendar (next 7 days)
- **Dec 31**: Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: Gemini 3.8 Flash reportedly goes from $0.75/$3.75 to $1.50/$7.50 per million tokens. New York training-data summaries are due, and the chip bill deadline falls. [Pricing details](https://www.eesel.ai/blog/gemini-3-8-flash-pricing)
- **Just after**: Jan 3, Claude's 2x limits end. Jan 5, Claude Code advisor off. Jan 6 and 14, OpenAI shutdowns. Jan 8, Marble closes. Jan 15, OpenAI drops Intel Macs.

## Unverified / rumors
- **Grok 4.8**: Musk reportedly now promises "at least a beta" shortly after Christmas, using a 1.8-trillion-parameter looped model. xAI has not confirmed it. [ForkLog](https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/)
- **China rare earths**: Reuters sources say Beijing is weighing wider export limits, or a ban, if the chip bill is signed. That could affect the magnets in robot motors. [CP24/Reuters](https://www.cp24.com/news/world/2026/12/23/china-weighs-broader-rare-earth-export-curbs-in-showdown-over-us-chip-bill-sources-say-reuters-exclusive/)

## Coverage notes
- **Blocked (DNS):** techmeme.com, news.ycombinator.com, huggingface.co, simonwillison.net, ai.info, aienews.org, library.mikesailab.com, ai-news-brief.info, openwall.com, developers.openai.com.
- **How sources were checked:** GitHub, Anthropic and Claude Code pages were opened directly. Everything else, including OpenAI's deprecations page, arXiv and security-vendor links, was checked through search results only.
- **Nothing new found for Dec 25–26:** Anthropic, OpenAI, Google, DeepSeek, Qwen, GitHub Copilot, Cursor, Claude Code (latest 2.1.358), Ollama (latest 0.40.26), ComfyUI (latest 0.50.0), new image or video models, Gulf AI news, and funding rounds of $50M or more. llama.cpp (up to b13718) had only speedups and fixes.
- **Thin coverage:** It was Christmas Day, so several items are older stories missed earlier. Meta, Microsoft, Apple and AWS were not searched separately, no r/LocalLLaMA listing was available, and most newsletters were not opened.
