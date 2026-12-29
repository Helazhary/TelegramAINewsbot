# Daily Tech & AI Briefing — 29 December 2026

## TL;DR
1. **llama.cpp**: A new RAM cache speeds up big MoE models that don't fit in memory. One 32 GB test rose from 20 to 29 tokens/s.
2. **Loyal 6GB** (missed Dec 16): A 27B assistant model in one 6.16 GB file. Small enough for 11 GB, but it needs a patched llama.cpp.
3. **Telegram TinyASR** (missed Dec 17): Free offline speech-to-text at about 35 MB per language, Arabic included. Useful for voice-message bots.
4. **Claude Desktop**: Anthropic removed a hidden device-checking test after privacy complaints. Update to 20.3155.2.
5. **Codex Cloud**: Paid ChatGPT users can preview iPhone and iPad apps in a browser. Publishing still needs a Mac.
6. **PaperCut**: Versions 26.0.8 and 25.0.15 are out for print servers under attack. Version 24 and older get no fix.
7. **OrcaSlicer 2.5.5**: Fixes the bug that printed infill over Arachne walls. Update before printing robot parts.
8. **China's AI law**: An 81-article draft reached lawmakers, with stricter rules for "key AI". The text isn't public.
9. **Nvidia chips**: Singapore charged Megaspeed over 576 servers worth about $162M. The company denies wrongdoing.
10. **CXMT**: The Pentagon took the Chinese memory maker off its military list, but a 2027 US government purchasing ban remains.
11. **Grok 4.8**: Musk says the first beta is only for SpaceX, Tesla and trusted partners.
12. **Phai-E1**: Open 4B robot-planning model, about 9 GB. Its results are the maker's own.

## Top stories

### 1. llama.cpp adds a RAM cache for models bigger than your memory (Dec 28)
**llama.cpp b13758** adds a **RAM cache between the disk and the GPU** for mixture-of-experts (MoE) models, which use only a few of their "experts" per token. Frequently used experts stay in RAM, so fewer are read from disk. In one contributor's test, **Qwen4-35B-A3B at 8-bit** ran on a GPU with about 12 GB and RAM capped at 32 GB. It reached **28.7 tokens/s, up from 19.9** without the new cache. The same machine did 66.9 when RAM wasn't capped, so more RAM still wins. Testing covered **Linux with RTX cards and Macs**, not Windows or multiple GPUs.
- **Why this matters for you:** It helps when a model is larger than your free RAM. No GTX 10-series result was posted. Start with `--moe-cache-fit`, and watch memory use, because one tester's 64 GB machine began swapping before a later fix.
- **Build idea:** Run the same prompt set on your 1080 Ti with this cache and with Strata, which reached about 66 tokens/s in our Dec 26 report. Keep the faster one behind your Telegram agents.
- **Sources:** [Release b13758 (official)](https://github.com/ggml-org/llama.cpp/releases/tag/b13758) · [Pull request and tests (official)](https://github.com/ggml-org/llama.cpp/pull/33248)

### 2. Loyal 6GB squeezes a 27B model into 6.16 GB (Dec 16, missed earlier)
**Loyal 6GB** is an **Apache 2.0** personal-assistant model reportedly based on Qwen3.8-27B. Almost every weight is stored as **-1, 0 or +1**, which cuts the file from 53.8 GB to **6.16 GB**. Reported scores beat the full-size original at tool use: **75.0 against 70.8** on BFCL v4, and 84.2 against 72.8 on τ³-bench. We found no independent confirmation. Loyal calls it a first checkpoint and is still training it.
- **Why this matters for you:** By file size it leaves about 4 GB of your card for context. However, **normal llama.cpp, Ollama and LM Studio may refuse it or give wrong output**, so you must build a patched version. One community report gives 18 tokens/s on an RTX 3060. The 1080 Ti is untested, and the full 262K context needs far more memory than you have.
- **Build idea:** Test it as the tool-calling brain of one low-risk bot. Replay 50 past requests and compare its tool choices with your current model's.
- **Sources:** [Model card (official)](https://huggingface.co/LoyalAI/loyal-6gb) · [MLQ](https://mlq.ai/news/loyal-ais-ternary-27b-model-fits-in-616-gb-and-tops-386000-downloads/) · [Corewire](https://www.corewire.ai/blog/loyal-6gb) · [Community build notes](https://github.com/ljrseals-dev/loyal-llm-models)

### 3. Telegram open-sources tiny offline speech recognition (Dec 17, missed earlier)
**TinyASR** is Telegram's own speech-to-text engine, with models of roughly **30–38 MB each** covering **75 languages**. It runs on phones, computers and in browsers without a server. Telegram's tests on the FLEURS benchmark reportedly show a **7.77% word error rate**, against 11.67% for Whisper Base. A community project measured **5.8% for Arabic**, but on only 25 clear clips. The licence is reported as **GPL-3.0**, which can require you to publish the source of an app you distribute with it.
- **Why this matters for you:** You could transcribe voice messages on the CPU and keep your GPU free for the language model. Egyptian Arabic and mixed Arabic-English speech are the real test, and we found no results for either.
- **Build idea:** A Telegram bot that turns voice notes into tasks: TinyASR transcribes, a local model extracts the action and date, and the audio never leaves your machine.
- **Sources:** [Model card (official)](https://huggingface.co/TelegramMessenger/TinyASR) · [MLQ](https://mlq.ai/news/telegram-open-sources-tinyasr-75-language-speech-models-of-about-35-mb/) · [Arabic test](https://github.com/al-faheem/ha-tinyasr) · [Self-hosted server](https://github.com/aminghaseminia/telegram-offline-asr-tinyasr)

### 4. Anthropic removes a hidden device check from Claude Desktop (Dec 28)
A developer found an encrypted module called **Umber Finch** in Claude Desktop. It could run **153 system queries** and build a report with **136 fields**, including hardware and device identifiers. Anthropic's Addy Osmani said it was a test on some accounts to catch **account farms and resellers**. Anthropic reportedly says it reached **under 10% of personal accounts**, not Team, Enterprise or API accounts, and never read chats or typed text. The company has switched it off and says it is deleting the data.
- **Why this matters for you:** Update to **20.3155.2**, where a third party confirmed the module is gone on Windows and Mac. Users weren't told about the test in advance. If you keep client secrets on that machine, run desktop AI apps under a separate user account.
- **Sources:** [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/) · [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse) · [Removal check](https://www.unite.ai/liteloadercc-verifies-umber-finch-removal-from-claude-desktop/)

### 5. Codex Cloud previews iPhone apps without a Mac (Dec 28)
OpenAI added **live iPhone and iPad app previews** to **Codex Cloud** for ChatGPT **Plus, Pro and Business**. You describe an app, and Codex returns a private link that opens in a browser. It supports only **part of Apple's SwiftUI** and doesn't install anything on the phone. Building, signing and installing a real app **still needs a Mac with Xcode**. Android and Apple Watch previews aren't supported.
- **Why this matters for you:** It is a cheap way to show a client a working iPhone screen. It won't get you into the App Store.
- **Build idea:** Prototype a phone control panel for one of your robots, test the layout with users, then decide whether a native app is worth it over a Telegram Mini App.
- **Sources:** [9to5Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/) · [TestingCatalog](https://www.testingcatalog.com/openai-adds-iphone-and-ipad-app-previews-to-codex-cloud/)

### 6. China's first broad AI law reaches lawmakers (Dec 28)
China's top legislature began reviewing a **draft AI law** with **six chapters and 81 articles**. It would set rules by type and risk level, with extra requirements for **"key AI"**, and make companies legally liable for safety failures. The official summary doesn't define key AI or give penalties. Bills usually get three readings, and one legal tracker expects it to pass by the end of 2027.
- **Why this matters for you:** Many strong open models you can run, including Qwen and DeepSeek, are Chinese. Nothing public says how the draft treats open weights, so nothing changes yet.
- **Sources:** [Xinhua (official)](https://english.news.cn/20261228/8da61002ce054943b336062eeeba8564/c.html) · [The Next Web](https://thenextweb.com/news/china-ai-law-draft-first-reading-key-ai)

## Quick hits
- **Megaspeed** (Dec 28): Singapore alleges it conspired to move 576 Nvidia-based servers under a false end user. It hasn't said whether they reached China. [Quartz](https://qz.com/singapore-megaspeed-charges-nvidia-servers-122826) · [NBC News](https://www.nbcnews.com/world/asia/singapore-formally-charges-megaspeed-conspiring-transfer-nvidia-chips-rcna616693)
- **CXMT** (Dec 28): The removal follows a court ruling on fair process and can be reversed. Micron shares slipped. [Yahoo](https://www.yahoo.com/news/politics/articles/us-removes-cxmt-pentagons-list-152355213.html) · [Hardware Busters](https://hwbusters.com/news/pentagon-drops-cxmt-from-its-military-list-but-a-2027-federal-ban-on-its-chips-still-stands/)
- **MiniCPM-o 5.5**: llama.cpp b13762 can read this 35B model's text and vision, but not its audio. The weights are still "coming soon". [Release (official)](https://github.com/ggml-org/llama.cpp/releases/tag/b13762) · [GitHub (official)](https://github.com/OpenBMB/MiniCPM-o)
- **Muse Network** (Dec 21, missed earlier): Meta's personal agents can now plan with other people's agents. Meta warns that another agent may try to mislead yours. [TechCrunch](https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/)
- **Claude on AWS in Europe** (Dec 23, missed earlier): Fable 5.2 and Mythos 5.2 can run on Bedrock with requests kept inside the EU. [AWS (official)](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-fable-mythos-bedrock-eu/)
- **Fake Bitget packages**: Four PyPI packages posing as wallet tools for AI agents were quarantined. They reportedly aimed to steal private keys. [Coin Idol](https://coinidol.com/fake-ai-agent-bitget/)
- **Apple FLiTo** (mid-December, missed earlier): Turns one photo into a 3D object in seconds. The licence is research-only. [Model card (official)](https://huggingface.co/apple/FLiTo)
- **Egypt's courts** (Dec 28): The Court of Cassation, the ICT ministry and the National Training Academy launched AI training for senior judges. [Banker (Arabic)](https://www.banker.news/171156)

## Run it locally
- **MiniCPM5-15B-A2.5B** (Dec 3, missed earlier): 15B with 2.5B active, Apache 2.0, 512K maximum context. **On 11 GB:** the 8.49 GiB Q4 file should fit with a short context; the guide starts at 8K. Ollama up to 0.40.19 can't load it, and we couldn't confirm newer versions. Use a recent llama.cpp. [Setup guide (official)](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/ollama.md)
- **Loyal 6GB**: 27B, Apache 2.0, 6.16 GB GGUF. **On 11 GB:** the weights fit; patched build required. [Model card (official)](https://huggingface.co/LoyalAI/loyal-6gb)
- **Neutrino-2** (Dec 23): 26.4B reasoning model in 4.8 GB. **Not for your GPU:** it needs an Nvidia Turing card (GTX 16/RTX 20) or newer. Users report endless loops, and sources disagree on the licence. [Fermion (official)](https://www.fermionresearch.com/models/neutrino-2/) · [Igor's Lab](https://www.igorslab.de/en/neutrino-2-26-4-billion-parameter-model-fits-4-8-gb/)
- **Phai-E1** (Dec 25): 4B robot planner built on Qwen3.5-4B, reportedly Apache 2.0. It turns camera images and instructions into tool calls for a separate motion system. The maker says it raised a robot model's average simulated success from 53% to 75%. **On 11 GB:** the 9.1 GB full weights are tight. [Pandaily](https://pandaily.com/phancy-phai-e1-4b-on-device-robot-planner-open-source)

## Dev tools & repos
- **Lusor**: Lets agents control real Android phones and iPhones through a command line, SDK or MCP. The local tools are mostly MIT and need no account. Android is the easy route; iPhones need a Mac. Screens go to whichever model you choose. [GitHub (official)](https://github.com/lusor-ai/lusor)
- **NVIDIA Warp**: Apache 2.0 Python framework for GPU physics and robot simulation. The standard packages need a Turing GPU or newer, so your 1080 Ti would fall back to CPU. [GitHub (official)](https://github.com/NVIDIA/warp)
- **Agent WeChat**: MIT client that gives agents access to WeChat, useful for Chinese parts suppliers. WeChat may restrict accounts that use it. [GitHub (official)](https://github.com/thisnick/agent-wechat)
- **Sandcastle 0.21.0**: Agent sandbox tool that can now resume failed runs and use a secrets file the agent can't replace. [Release (official)](https://github.com/mattpocock/sandcastle/releases/tag/v0.21.0)

## Research worth knowing
- **Prompts don't stop prompt injection**: Defences written into the prompt helped by at most 3.2 percentage points. Limiting tools, filtering what enters memory and tracking its source cut memory poisoning from 94% to 11%. Takeaway: put the rules in your bot's code. [arXiv (official)](https://arxiv.org/abs/2612.04847v1)

## Money moves
- **Databricks** (Dec 16, missed earlier): Raising $4B at a $236B valuation, led by TPG, with $8B in annualised revenue. [Databricks (official)](https://www.databricks.com/company/newsroom/press-releases/databricks-surpasses-8-billion-revenue-run-rate-growing-70-year)

## Developing stories
- **PaperCut**: Attackers chained up to four flaws to run code on servers. On Linux or macOS, choose 26.0.8, because 25.0.15 lacks some fixes. Read the Release Station steps before upgrading. [Bulletin (official)](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)
- **OrcaSlicer 2.5.5** (Dec 27): The stable release also fixes several crashes. Fixes for PrusaSlicer, Bambu Studio and Cura were still waiting on Dec 28. [Releases (official)](https://github.com/OrcaSlicer/OrcaSlicer/releases) · [All3DP](https://all3dp.com/4/bambu-studio-orcaslicer-prusaslicer-share-a-hidden-bug-causing-prints-to-bulge-it-was-just-tracked-down/)
- **Grok 4.8** (Dec 28): No public date, price or model card. [Tesla North](https://teslanorth.com/2026/12/28/musk-grok-4-8-beta-limited-spacex-tesla-partners/)
- **Codex limits**: The third holiday reset reportedly landed at 02:04 Cairo time on Dec 28. No fourth was found. [Nowrap](https://nowrap.ai/news/codex-holiday-usage-limit-resets-how-to)

## On the calendar (next 7 days)
- **Dec 31**: Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: New York's RAISE Act for large AI developers and California's model-hosting rule start. The US chip export bill is expected to become law. Gemini 3.8 Flash prices reportedly double.
- **Jan 3**: Claude's 2x limits end.
- **Jan 5**: Claude Code advisor off.
- **Just after**: Jan 6 and 14, OpenAI model shutdowns. Jan 8, Marble closes. Jan 9, registration closes for Egypt's [AI Ambassadors course](https://www.maspero.eg/economy/2026/12/26/1017411/%D8%A7%D9%84%D9%85%D8%B9%D9%87%D8%AF-%D8%A7%D9%84%D9%82%D9%88%D9%85%D9%8A-%D9%84%D9%84%D8%A7%D8%AA%D8%B5%D8%A7%D9%84%D8%A7%D8%AA-%D9%8A%D8%B7%D9%84%D9%82-%D9%85%D8%B3%D8%AA%D9%88%D9%89-%D8%AC%D8%AF%D9%8A%D8%AF%D8%A7-%D9%85%D9%86-%D8%A8%D8%B1%D9%86%D8%A7%D9%85%D8%AC-%D8%B3%D9%81%D8%B1%D8%A7%D8%A1-%D8%A7%D9%84%D8%B0%D9%83%D8%A7%D8%A1-%D8%A7%D9%84%D8%A7%D8%B5%D8%B7%D9%86%D8%A7%D8%B9%D9%8A). Jan 15, OpenAI drops Intel Macs.

## Unverified / rumors
- **OpenAI's finances**: The Financial Times reports that OpenAI missed its fourth-quarter targets and burned $13.5B in one quarter. Other outlets repeat the FT. Oracle, CoreWeave and Nebius shares reportedly fell on Dec 28. [TipRanks](https://www.tipranks.com/news/openai-misses-q4-revenue-targets-as-growth-slows-ahead-of-2027-ipo) · [Pomegra](https://pomegra.io/news/openai-q4-miss-hits-oracle-coreweave-nebius-shares)
- **Amazon and shopping agents** (Dec 25): The FT says Amazon is discussing letting OpenAI's and Meta's agents shop in its store. [AI Brief](https://dailyaibrief.com/news/amazon-talks-openai-meta-ai-shopping-agents-Xr2QUCFT)

## Coverage notes
- **Blocked:** techmeme.com, thecodew.com, news.ycombinator.com, techcrunch.com, reddit.com, ollama.com, huggingface.co, arxiv.org, openai.com, simonwillison.net.
- **How sources were checked:** Most GitHub pages and Anthropic's news page were opened directly. Everything else, including Hugging Face, PaperCut, Xinhua, AWS and arXiv links, was checked through search results only. Sandcastle came from a digest. TinyASR's official README was not read, so its licence and language count rest on news coverage.
- **Nothing new found for Dec 28–29:** Anthropic models, Google, Microsoft, DeepSeek, Qwen, Kimi weights, Mistral, Apple, Cursor, GitHub Copilot, Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), n8n (3.7.6), Strata (0.2.44), new image or video models, Gulf AI news and new funding rounds of $50M or more.
- **Thin coverage:** Holiday week, so several items are older stories missed earlier. No r/LocalLLaMA listing was available, and most newsletters were not opened.
