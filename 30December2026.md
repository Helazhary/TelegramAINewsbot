# Daily Tech & AI Briefing — 30 December 2026

## TL;DR
1. **Meta Stem Fission**: Free MIT-licensed model splits songs into vocals, drums, bass and other. The small version needs about 4 GB of VRAM.
2. **Kanti TTS**: A 254 KB English voice that runs on ESP32-class chips without a GPU. Apache 2.0, useful for talking robots.
3. **UI-TARS MCP servers**: Now confirmed under attack, and npm still ships the vulnerable code. Remove them or run them over stdio.
4. **Google**: An intruder copied code from two Gemini 4 models on Dec 24–25. Google hasn't said whether model weights were taken.
5. **MAGI-2**: The largest open video model yet, at 482B, with sound. Free for non-commercial use only, and not realistic on a 1080 Ti.
6. **LLaDA3.0-Live**: Open voice model that listens while it speaks. Chinese and English only, and about 27 GB of memory.
7. **Strata 0.2.46**: Two releases in a day. Tencent's Hy4.1-Flash now writes 31–36 tokens/s on a 12 GB RTX 5070, up from about 10.
8. **Ollama**: A proposed change would pick the largest context that fits your GPU automatically. Not merged yet.
9. **Gemini 3.8 Flash**: API prices double on Jan 1, to $1.50/$7.50 per million tokens.
10. **AWS**: Bedrock can now run OpenAI's Codex agent loop for you, in preview.
11. **Meta**: Reuters reports it dropped plans to cut some teams by up to 60%. AI raised code output far more than shipped features.
12. **Claude Desktop**: Users say they found two more device-checking tools. This is unverified.

## Top stories

### 1. Meta releases Stem Fission, a free song splitter (reported Dec 24–29)
**Stem Fission** separates a song into **vocals, drums, bass and other**. Code and weights are both **MIT**, so commercial use is allowed. **v1-Large** (1.03B parameters) needs about **7 GB of VRAM** and **v1-Small** (444M) about **4 GB**. Meta says the small one runs roughly 40 times faster. A third model removes reverb from isolated vocals. Meta reports an average of **14.97 dB** on the standard MUSDB18-HQ test (company-reported).
- **Why this matters for you:** Both sizes should fit 11 GB. The memory figures assume bf16, a number format GTX 10-series cards don't support natively, so test the small model first. The code isn't tuned for speed.
- **Build idea:** A Telegram bot that takes a song or noisy clip and returns clean vocals, a karaoke track, or a transcript made from the isolated voice.
- **Sources:** [GitHub (official)](https://github.com/facebookresearch/stem-fission) · [MLQ](https://mlq.ai/news/meta-releases-stem-fission-music-separator-hitting-1497-db-on-musdb18-hq/)

### 2. Kanti TTS puts a neural voice on a microcontroller (Dec 29)
**Kanti Tiny** is a text-to-speech system that totals **254 KB**, including the voice, engine and dictionary. Code and weights are **Apache 2.0**. On a real **ESP32-P4** it needs 0.5 seconds of work per second of speech, so it keeps up with real time. On the cheaper **ESP32-C3** it needs about 6 seconds, so it can't. ESP32-S3, Raspberry Pi Pico 2 and Teensy 4.1 builds fit but were tested only in emulators. It has **one English voice**. A better 5.4 MB version is promised within days.
- **Why this matters for you:** A robot could speak status messages with no Wi-Fi, cloud or Raspberry Pi. The included I2S audio output hasn't been tested on hardware, so expect some debugging. There is no Arabic.
- **Build idea:** Add spoken alerts to a robot controller: "battery low", "arm blocked", "calibration done". On slow chips, generate fixed phrases at boot and store them.
- **Sources:** [GitHub (official)](https://github.com/kantiai/kanti-tts) · [KongchangAI](https://kongchang.com/en/articles/kanti-tts-a-254kb-open-source-neural-speech-model-that-runs-on-cpu-only)

### 3. UI-TARS MCP servers are under attack, with no fix on npm (Dec 26–28)
We listed this flaw on Dec 28, when reports of attacks conflicted. VulnCheck has since been reported as adding **CVE-2026-81735** (severity **10.0**) to its exploited list on Dec 26, after attempts against its decoy servers. In HTTP mode, these ByteDance servers **listen on every network interface without a login**, so anyone who can reach them can run commands. ByteDance fixed the source in July but never published it to npm, then archived the project. A **second flaw** reportedly lets a malicious web page reach servers on localhost.
- **Why this matters for you:** Our earlier advice to bind to 127.0.0.1 may not be enough. Check for `@agent-infra/mcp-server-commands`, `@agent-infra/mcp-server-filesystem` and `mcp-http-server`. Remove them or use **stdio** mode. If one was exposed, replace every key it could read.
- **Build idea:** A nightly script that lists every open port on your machines, matches it to its process, and alerts you on Telegram when an MCP server is listening beyond localhost.
- **Sources:** [VulnCheck advisory (official)](https://www.vulncheck.com/advisories/ui-tars-desktop-agent-infra-mcp-servers-bind-every-interface-without-authentication-exposing-arbitrary-command-execution) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)

### 4. Google says an intruder copied Gemini 4 code (disclosed Dec 29)
Google says someone used a **vulnerability involving an employee credential** to enter a separate cloud environment for testing Gemini. On **December 24 and 25** they copied code from versions of **Gemini 4 Hydrogen and Carbon**. Google blocked the access. It says it found no tampering, no insider involvement and no access to customer or training data. It **has not said whether model weights were taken**. Alphabet reported the incident to the US markets regulator. The Financial Times reports an FBI investigation, which the FBI would neither confirm nor deny.
- **Why this matters for you:** Google says customer data wasn't touched, so nothing suggests you need to replace Gemini API keys. The lesson is about test systems: they often hold real assets behind weaker controls.
- **Sources:** [Google (official)](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) · [The Hacker News](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html) · [The Next Web](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach)

### 5. Sand AI releases MAGI-2, a 482B video model with sound (Dec 28–29)
**MAGI-2** generates clips of up to **30 seconds with stereo audio**. It has **482B parameters**, about 27B of them active at a time. The full weights take **965 GB**, and the official setup uses **eight GPUs with about 240 GB each**. Volunteers have already shrunk it for **ComfyUI** by reading weights from an SSD. One such project took **21 minutes on an RTX 4090** for a 5-second 480p clip. The licence is **non-commercial**; businesses need written permission even for internal testing.
- **Why this matters for you:** Skip it on your card. One ComfyUI project needs an RTX 30-series card or newer. Another asks for at least 12 GB of VRAM, 32 GB of RAM and 150 GB of fast SSD space. For client work, choose a model with a commercial licence.
- **Sources:** [Model card (official)](https://huggingface.co/sand-ai/MAGI-2) · [Neurohive](https://neurohive.io/en/news/magi-2-open-video-model-with-audio/) · [ComfyUI wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · [Low-VRAM nodes](https://github.com/alisson-anjos/MAGI-2-ComfyUI)

### 6. Ant Group opens a voice model you can interrupt (Dec 28)
**LLaDA3.0-Live** takes speech in and gives speech out, and it **keeps listening while it talks**. It can also hand longer tasks to a separate agent. It has **7.9B parameters, 1.3B active**, and supports **Chinese and English**. On a test of handing off tasks it scored 53%, against 60% for GPT-Realtime (company-reported). The code is **Apache 2.0**, but the project page doesn't state a licence for the **weights**, and reports disagree.
- **Why this matters for you:** The download is 22 GB, and peak memory was reported at about **26.8 GiB**, so it won't fit your card. Don't ship it commercially until the weights licence is clear.
- **Build idea:** Borrow the design now: a small, fast model keeps the conversation going while a slower agent does the work and reports back.
- **Sources:** [GitHub (official)](https://github.com/inclusionAI/LLaDA3.0-Live) · [Paper (official)](https://arxiv.org/pdf/2612.44721) · [Neurohive](https://neurohive.io/en/news/llada3-0-live-ant-group-open-full-duplex-voice-model/)

## Quick hits
- **Bedrock Managed Agents for OpenAI** (Dec 28): AWS runs the Codex agent loop in four regions. There is no extra fee during preview, but you pay for models and AWS resources. [The Next Web](https://thenextweb.com/news/aws-bedrock-managed-agents-openai-codex-preview) · [MLQ](https://mlq.ai/news/aws-launches-bedrock-managed-agents-for-openai-in-4-regions/)
- **DeepSeek Search API** (Dec 25–26): Now searches images by text, by image or by a region of an image, at the same price as text search. [Docs (official)](https://api-docs.deepseek.com/guides/search/) · [Pandaily](https://pandaily.com/deepseek-search-api-image-search-text-image-region-queries)
- **C-RADIOv5-B** (Dec 28): Nvidia's 86M-parameter vision backbone, with depth and segmentation add-ons. The weights allow commercial use, but one source says the loader code doesn't. [GitHub (official)](https://github.com/nvlabs/radio)
- **ETA-RL-27B**: OpenMOSS's Apache 2.0 robot-control model. Its makers say to use it in simulation only. [Model card (official)](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B)
- **Meta's Project OT**: AI-assisted internal code changes rose 220% in a year, while user-facing features rose 36%, according to a Reuters investigation. Measure what ships, not lines of code. [The Next Web](https://thenextweb.com/news/meta-project-ot-ai-native-layoffs-cancelled) · [LeadDev](https://leaddev.com/ai/meta-tried-to-shrink-engineering-teams-around-ai)
- **PlayStation privacy policy**: Sony can reportedly train AI on personal data, with no opt-out. [Notebookcheck](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html)
- **n8n 2.50.21 and 1.123.113** (Dec 29): Small updates for the older version lines. Neither is labelled a security fix. The main stable version is still 3.7.6. [Releases (official)](https://github.com/n8n-io/n8n/releases)
- **Egypt** (Dec 28): The irrigation ministry discussed AI for water management and cybersecurity with Microsoft. [Kenya Today](https://kenya-today.com/report-egypt-and-microsoft-discuss-ai-collaboration-to-improve-water-management-and-protect-the-nile-48702/)

## Run it locally
- **Stem Fission v1-Small**: 444M, MIT, 1.8 GB download. **On 11 GB:** should fit at about 4 GB; the Large version needs about 7 GB. Neither is confirmed on a 1080 Ti. [GitHub (official)](https://github.com/facebookresearch/stem-fission)
- **Loyal Puli 1.5** (Dec 24, missed earlier): Meta's Muse Glimmer 1.5 30B squeezed into a 7.6 GB GGUF, text only, 131K context. **On 11 GB:** the weights fit, but it needs a patched llama.cpp. One independent science test found it scored about half as well as the original. **Licence warning:** it bans using the model or its output to improve Anthropic products, and requires a visible "Powered by" credit. [Model card (official)](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF) · [Test](https://vramcalculator.com/ternary-llm-reasoning/)
- **Strata 0.2.45 and 0.2.46** (Dec 29): Rebuilt Hy4.1-Flash support, a built-in benchmark and Qwen4 loading fixes. The notes we read don't mention 11 GB or GTX 10-series cards. Speeds are the project's own. [0.2.45 (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.45) · [0.2.46 (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.46)
- **BitNet b1.58 2B4T**: llama.cpp merged support for Microsoft's 2B model on Dec 29. It is tiny and mainly useful for CPU experiments. Older files need an override setting. [Pull request (official)](https://github.com/ggml-org/llama.cpp/pull/36177)

## Dev tools & repos
- **Filamech** (Dec 25): Poseable 3D-printed robot figure, about 145 mm tall, with no glue or supports. An agent can redesign its armour through MCP. The page mentions no motors. Code is Apache 2.0 and designs are CC BY 4.0, so you can sell prints with credit. [GitHub (official)](https://github.com/daniloc/filamech)
- **raea**: Lets Claude Code or Codex make videos, motion graphics and games as code, rendered on your GPU. You can't use it to build a competing product. Version 0.3 doesn't open older projects. [GitHub (official)](https://github.com/shinyobjectz/raea)
- **Horizon**: MIT news aggregator that scores stories with AI. It reads public Telegram channels but can't post to Telegram, except through your own webhook. [GitHub (official)](https://github.com/Thysrael/Horizon)
- **Trapman**: MIT fake network that wastes AI attackers' time. Keep its dashboard off the internet. [GitHub (official)](https://github.com/colombo-77/trapman)

## Research worth knowing
- **A small supervisor makes agents safer**: Pairing a large agent with a small supervising model inside fixed rules cut rule violations to below 1% in the authors' tests. Takeaway: a local model on your GPU could check a cloud agent's actions before they run. [arXiv (official)](https://arxiv.org/abs/2612.30197)

## Money moves
- **Infinite Mirror Yuan** (Dec 28): The Beijing world-model startup raised over $100M from backers including Hesai and Li Auto. [Longbridge](https://longbridge.com/en/news/309869829)

## Developing stories
- **Chip export bill**: Some digests say it is already law. We found no support for that: Trump's deadline is Jan 1, and it takes effect without his signature. Nvidia shares fell on Dec 28 after his announcement. [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/trump-refused-sign-ai-chip-154635711.html)
- **Claude Desktop** (Dec 29): Anthropic apologised for the Umber Finch device check, said its code was broader than needed, and promised clearer disclosure. [Engadget](https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/) · [CyberScoop](https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology/)
- **Ollama context sizing**: The open proposal gives `gemma4:e4b` its full 131K context on an 8 GB GPU, up from 4K. [Pull request (official)](https://github.com/ollama/ollama/pull/20883)
- **Codex limits**: OpenAI promised another reset for Dec 29. We couldn't confirm it arrived, so check your Usage page. [Notebookcheck](https://www.notebookcheck.net/ChatGPT-limits-set-to-reset-again-Don-t-waste-a-saved-one.1490896.0.html)
- **Dory2.0 4B** (Dec 28): Nvidia added an official 4.64 GB build. It still needs a patched llama.cpp. [Model card (official)](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF)

## On the calendar (next 7 days)
- **Dec 31**: Last day of Gemini 3.8 Flash's $0.75/$3.75 price. Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: The new Gemini price, New York's RAISE Act and California's model-hosting rule start. The US chip bill is expected to become law.
- **Jan 3**: Claude's 2x limits end.
- **Jan 5**: Claude Code advisor off. [AMD's CES keynote](https://www.amd.com/en/corporate/events/ces.html) is at 20:00 Cairo time.
- **Jan 6**: CES opens in Las Vegas, and the first of two OpenAI model shutdowns lands (the second is Jan 14).

## Unverified / rumors
- **More Claude device checks**: Users say tools named "Sift" and "Glistening Summit" collect up to 79 device details. No independent confirmation or Anthropic explanation was found. [TechNewsReel](https://technewsreel.com/software-and-development/claude-users-suspect-new-glistening-summit-tracking-after-umber-finch-scandal)
- **Claude and unpublished research**: Some scientists suspect Claude reused their unpublished work. None has shown proof. Anthropic denied it in one case, and claims of mass account bans have no evidence. [Let's Data Science](https://letsdatascience.com/news/unverified-claims-of-stolen-research-follow-anthropics-ai-re-453432da)
- **Nemotron 4 beating Fable 5.2**: An X post claims this, but Nvidia has said the first model arrives in early 2027. [Nvidia (official)](https://www.nvidianewswire.com/news/nvidia-nemotron-4-open-models-gtc-washington)

## Coverage notes
- **Blocked:** techmeme.com, news.ycombinator.com, techcrunch.com, simonwillison.net, huggingface.co, arxiv.org, blog.google, thehackernews.com, aibriefing.dev.
- **How sources were checked:** GitHub pages (except Nvidia's RADIO), Anthropic's news page and the Claude Code changelog were opened directly. Everything else, including Google's statement, was checked through search results only. The Sony item came from a Hacker News digest.
- **Nothing new found for Dec 29–30:** Anthropic models, OpenAI models, Mistral, Qwen, Kimi weights, Apple, Cursor, GitHub Copilot, Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), Grok 4.8 (still private), Gulf AI news, and slicer fixes beyond OrcaSlicer.
- **Thin coverage:** Holiday week. No r/LocalLLaMA listing was available, and most newsletters were not opened.
