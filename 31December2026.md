# Daily Tech & AI Briefing — 31 December 2026

## TL;DR
1. **MiniCPM-o 5.5**: Open weights are out for this 35B voice, vision and tool-use model. Apache 2.0, but too slow for live talk on 12 GB cards.
2. **Strata 0.2.47**: Local image input now works on 8–20 GB cards. An 11 GB RTX 2080 Ti reached 64–90 tokens/s with Qwen4. Your 1080 Ti will be slower.
3. **Unsloth Creative Studio**: New free app makes images, video and audio locally, without PyTorch. GTX 10-series support isn't confirmed.
4. **LLaDA3.0-Live**: Now has an official compressed build of about 8.1 GB, down from 22 GB. It might fit your card. Chinese and English only.
5. **Ollama 0.40.26**: Two users report slowdowns or memory crashes with large contexts. If you see this, go back to 0.40.25.
6. **SpaceX and Claude**: The New York Times says engineers used Claude's answers to train Grok. Some reportedly lost access permanently.
7. **Claude Opus 5.6**: Another developer says it silently removed code, without posting proof. Review every diff.
8. **US chip export law**: Expected to take effect tomorrow. It also covers cloud access to AI chips by restricted countries.
9. **Xiaomi-Robotics-2**: Robot model folded 3,294 boxes in 20 hours, says Xiaomi. Weights are promised, not released.
10. **Robbyant**: Ant Group's robot-AI company raised 6 billion yuan, roughly $840–900M.
11. **Gemini 3.8 Flash**: Last day at the old API price. It doubles tomorrow.

## Top stories

### 1. MiniCPM-o 5.5 weights are now open (Dec 29)
OpenBMB released the weights for **MiniCPM-o 5.5**, six days after its API. The **35B model** (about 3B active at a time) can **listen, watch, speak and use tools at the same time**. Code and weights are **Apache 2.0**. The official 4-bit file is about **21 GB**, and OpenBMB's guide lists about **29.7 GB** of memory for it. One tester ran it live on a **12 GB RTX 3060**, peaking at 10.5 GB, but it needed **3.4–4.3 seconds** to respond and was judged too slow.
- **Why this matters for you:** It isn't a live assistant on a 1080 Ti. Standard llama.cpp handles only its text and images; speech needs OpenBMB's **llama.cpp-omni**. We found no confirmed language list, so don't assume Arabic.
- **Build idea:** Use it where delay is fine: a Telegram bot that takes a photo of a failed print plus a question, and replies in a minute with a diagnosis.
- **Sources:** [GitHub (official)](https://github.com/OpenBMB/MiniCPM-o) · [GGUF files (official)](https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf) · [Memory guide (official)](https://openbmb.cn/docs/en/guides/vram-and-performance) · [RTX 3060 test](https://vramcalculator.com/minicpm-o-5-5/)

### 2. Strata 0.2.47 brings image input to smaller GPUs (Dec 30)
**Strata** removed its **24 GB minimum for reading images**. It briefly moves part of the model to system RAM, processes the image on the GPU, then moves it back. It also fixed image resizing that caused **misread digits** in tables and screenshots. With **Qwen4-35B-A3B**, an **11 GB RTX 2080 Ti** wrote **64.5 tokens/s**, or 86–90 with drafting. The only result from your card's generation is a **24 GB Tesla P40**, at **21.5**, or 37.6 with drafting. All figures are the project's own.
- **Why this matters for you:** The notes name both 11 GB cards and the 1080 Ti's Pascal generation, but not the 1080 Ti itself. A home tester got about 66 tokens/s on your card in our Dec 26 report. One user reports a slowdown on two RTX 4090s, so keep your old version until you've compared.
- **Build idea:** A private receipt bot: send a photo on Telegram, let Qwen4 extract the supplier, items and total, and save them to a sheet. Check the totals in code.
- **Sources:** [Release notes (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.47) · [Slowdown report](https://github.com/Niko1221/Strata/issues/12709)

### 3. Unsloth adds a local studio for images, video and audio (Dec 30)
**Unsloth v0.1.944-beta** introduces **Creative Studio**, a desktop app that generates media on your own machine. Listed models include **FLUX-3, Qwen-Image-2.1, LTX-2.5, MiniMax-H3, Kokoro** and **Qwen TTS**. New Windows and Linux installs **no longer need PyTorch** unless you want training. It also offers OpenAI-compatible endpoints, so other programs can call it.
- **Why this matters for you:** It could be simpler than ComfyUI for quick jobs. There is **no official memory table**, and we found nothing confirming GTX 10-series support. LTX-2.5 needs roughly 16–24 GB. Start with Kokoro speech or a small image model. The Unsloth Studio interface is AGPL-3.0, which matters if you plan to resell a modified version.
- **Build idea:** One local endpoint behind a Telegram bot that turns a product photo and a price into a marketing image plus a short voice-over.
- **Sources:** [Releases (official)](https://github.com/unslothai/unsloth/releases) · [AlphaSignal](https://alphasignal.ai/news/unsloth-s-creative-studio-runs-image-video-and-audio-models-locally-for-free)

### 4. SpaceX engineers reportedly used Claude to train Grok (Dec 30)
The **New York Times**, citing unnamed current and former employees, reports that SpaceX engineers fed **Claude's answers into Grok's training**, against Anthropic's terms. This is called **distillation**. Anthropic reportedly cut access, later restored it for some staff, and **permanently blocked** those directly involved. **Musk** said the dispute was "resolved rapidly" and that he restored access within days. An investor put Claude's share at about 0.0001% of Grok's training data. Other outlets are repeating the Times, not confirming it separately.
- **Why this matters for you:** Labs do enforce these terms. Before fine-tuning a local model on a paid model's output, read the provider's rules on competing models. Openly licensed models are usually the safer teachers.
- **Sources:** [SiliconANGLE](https://siliconangle.com/2026/12/30/report-spacex-suspended-employees-access-to-anthropic-models-over-ai-distillation/) · [Engadget](https://www.engadget.com/2360256/spacex-reportedly-used-anthropics-ai-models-to-train-grok/) · [Forbes](https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/)

### 5. Xiaomi shows a general-purpose robot model (Dec 30)
Xiaomi says **Xiaomi-Robotics-2** can do **over 200 tasks** with one set of weights and no extra training. Two robots folded **3,294 boxes in 20 hours** at its car factory. Its success rate across a 48-task test was **54.2%**, so it is far from dependable. With **under two hours of extra data** per task on average, Xiaomi says it more than doubled the success rate of its previous model and π0.5. All results are company-reported.
- **Why this matters for you:** There is **nothing to download yet**. The repository has an Apache 2.0 licence, but terms for the weights aren't confirmed. The useful signal is how little data each new task may need.
- **Build idea:** Start recording now. Save camera frames and joint positions each time you operate your arm by hand, so you have a dataset ready when open weights arrive.
- **Sources:** [GitHub (official)](https://github.com/XiaomiRobotics/Xiaomi-Robotics-2) · [Interesting Engineering](https://interestingengineering.com/ai-robotics/xiaomi-robotics-2-general-purpose-robot-foundation-model) · [Pandaily](https://pandaily.com/xiaomi-robotics-2-embodied-model-20-hour-factory-run)

## Quick hits
- **Ollama 0.40.26**: An RTX 5090 user fell from 228 to 32–44 tokens/s after updating, because part of the model moved to the CPU. Another hit out-of-memory crashes. Neither has an official fix. [Slowdown](https://github.com/ollama/ollama/issues/21108) · [Crash](https://github.com/ollama/ollama/issues/21117)
- **Voice to 3D print** (Dec 30): Simon Willison described an object aloud, and OpenAI's Skydive modelled it in Bambu Studio and sent it to his printer. [Simon Willison](https://simonwillison.net/2026/Dec/30/jarvis/)
- **AI bosses in Congress**: Musk, Altman, Amodei, Zuckerberg and Pichai will testify to a House committee on Feb 9. [Committee Democrats (official)](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-ai-ceos-hearing) · [NBC News](https://www.nbcnews.com/business/corporations/musk-altman-zuckerberg-amodei-testify-house-ai-hearing-rcna616915)
- **Meta's AI chief** (Dec 29): Alexandr Wang apologised after a leaked recording in which he used a slur and called humans "so stupid". [Fortune](https://fortune.com/2026/12/30/alexandr-wang-meta-apology-humans-so-stupid-leaked-audio/)
- **Moore Threads** (Dec 29): The Chinese chipmaker claims its 256-chip system trains one model 6% faster than Nvidia's GB300 rack. It has no sales yet. [Caixin](https://www.caixinglobal.com/2026-12-29/chinas-moore-threads-unveils-new-ai-chip-100000-gpu-cluster-plan-102520232.html) · [Wccftech](https://wccftech.com/moore-threads-mtt-c256-super-node-mtt-s6000-gpu-faster-vs-nvidia-blackwell-kimi-k3/)
- **LightManip-0** (Dec 24, missed earlier): Singapore's Light Origins opened a public API beta for a robot-arm model that takes text instructions and camera feeds. [Spherical Insights](https://sphericalinsights.com/news/global-robotics-market-new-general-purpose-ai-model-advances-robotic-manipulation-expert-view-by-spherical-insights)
- **Google's December recap** (Dec 29): One page listing the month's launches, including Gemini Helium, Nano Banana 3 and Lyria 4. [Google (official)](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)
- **Egypt** (Dec 29): An Ahram Online commentary argues that 2027 should be about using AI, not just planning for it. National targets for 2030 include 250 AI companies and 30,000 specialists. [Ahram Online](https://english.ahram.org.eg/UI/Front/Inner.aspx?NewsContentID=586912)

## Run it locally
- **LLaDA3.0-Live GGUF** (Dec 30): 7.9B voice model, 1.3B active, Chinese and English. The compressed build is about 8.1–9.4 GB. **On 11 GB:** the smallest may fit, but nobody has published its memory use. It needs a specific llama.cpp version, handles one caller at a time and reportedly sounds worse than the original. The weights licence is still unclear. [Maintainers' thread](https://github.com/inclusionAI/LLaDA3.0-Live/issues/10) · [Overview](https://www.orcarouter.ai/blog/llada-3-0-live-guff-vs-llada-3-0-live)
- **Granite Docling V2** (late November; llama.cpp support Dec 31): IBM's 500M and 2B models turn page images into structured text, exportable as Markdown. Apache 2.0. IBM claims better Arabic than before, with no independent test found. **On 11 GB:** both should fit easily. llama.cpp support is partial, so use IBM's Docling tools for now. [llama.cpp change (official)](https://github.com/ggml-org/llama.cpp/pull/33607) · [Technical report (official)](https://arxiv.org/pdf/2611.37727)
- **VoxCPM2** (April, trending again): 2B text-to-speech with voice cloning, Apache 2.0, 30 languages **including Arabic**. **On 11 GB:** should fit at about 8 GB. Arabic scored worse than most languages in one of its own tests, so try Egyptian phrases first. [GitHub (official)](https://github.com/OpenBMB/VoxCPM)
- **llama.cpp b13841 and b13843** (Dec 30): Faster drafting for Tencent's Hy4 Flash, and a streaming fix for tools that use the Anthropic-style API. [Releases (official)](https://github.com/ggml-org/llama.cpp/releases)

## Dev tools & repos
- **Alma**: MIT app that shows which Claude Code, Codex or pi agent is waiting for you and lets you reply from your phone. It has an Android APK. It also has hundreds of open issues. [GitHub (official)](https://github.com/yetone/alma)
- **Blood Browser**: MIT headless browser in one 26 MB file, with a built-in MCP server. It claims about 34 times less memory than Chromium on light pages. It has had no security audit, so keep it away from machines with secrets. [GitHub (official)](https://github.com/context-dot-dev/blood-browser)
- **Cursor plugins**: Cursor's official plugin collection was today's top trending repository. Its `thermos` plugin reviews a branch for bugs and security. [GitHub (official)](https://github.com/cursor/plugins)
- **Qwen Code 0.35.1**: In its TypeScript SDK, default streaming sessions now ask for permissions, which could stall unattended scripts. [Release (official)](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.66)

## Research worth knowing
- **Compressed models give in differently**: Across 61 compressed Llama and Qwen files, 4-bit versions changed accuracy by a median of 0.6 points, but wrong answers under user pressure shifted by 4. Takeaway: test your exact file by pushing back on correct answers. [arXiv (official)](https://arxiv.org/abs/2612.47715)
- **Agents miss silent tool failures**: With a backup tool but no warning, three models succeeded in 45% of real tasks and only 6% of invented ones, where memory couldn't help. Takeaway: have your tools return a clear error flag. [arXiv (official)](https://arxiv.org/abs/2612.47719)

## Money moves
- **Robbyant** (Dec 29): More than 20 investors joined the round, which will fund robot models and commercial robots. [TechNode](https://technode.com/2026/12/29/ant-groups-robotics-startup-robbyant-raises-nearly-900-million-in-series-a-funding/) · [The Next Web](https://thenextweb.com/news/robbyant-funding-6-billion-yuan-ant-group-robot-ai)
- **Palo Alto Networks** (Dec 23, missed earlier): Buying Terra Security, whose AI agents test company defences. Calcalist puts the price near $550M; the companies gave none. [Calcalist](https://www.calcalistech.com/ctechnews/article/cn64e4wv6)

## Developing stories
- **Chip export law**: It becomes law on Jan 1 without Trump's signature. Regulators would then have 60 days to write rules requiring licences for remote access to AI chips by countries of concern. Law-firm summaries name China, Russia, Iran, North Korea, Belarus and Cuba, not Egypt. Cloud providers may still ask customers for more checks. [Baker McKenzie](https://sanctionsnews.bakermckenzie.com/the-export-controls-modernization-act-passes-congress-tighter-ai-chip-controls-chip-security-requirements-and-more/) · [CBS News](https://www.cbsnews.com/news/export-controls-modernization-act-ai-chips-china/)
- **Claude Opus 5.6** (Dec 29): George Lubaretsi says it removed features during an unrelated refactor over a browser setting it judged improper. No diff was shared. Anthropic staff had already called this kind of overcaution unintended; no fix is out. [Post](https://x.com/GeorgeLubaretsi/status/2138044288638337072) · [Ground Truth](https://groundtruth.day/news/opus-56-silent-edit-allegation-not-reproduced-2026-12-30.html)
- **Claude device checks**: Anthropic's help page says similar test code in its iPhone and Android apps is off and will be removed. It ran on desktop from Dec 15 to 27. [Anthropic (official)](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

## On the calendar (next 7 days)
- **Dec 31**: Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: Gemini 3.8 Flash rises to $1.50/$7.50 per million tokens. The US chip law, New York's RAISE Act and California's model-hosting rule start.
- **Jan 3**: Claude's 2x limits end.
- **Jan 5**: Claude Code advisor off. [AMD's CES keynote](https://www.amd.com/en/corporate/events/ces.html) is at 20:00 Cairo time.
- **Jan 6**: CES opens, and the first of two OpenAI model shutdowns lands.

## Unverified / rumors
- **Google's chips**: Reuters, citing two unnamed people, says Google expects to make about as many AI chips as Nvidia in 2027. [The Next Web](https://thenextweb.com/news/google-ai-chips-tpu-match-nvidia-volume-2027)
- **Oracle and OpenAI's chip**: The Information says Oracle will borrow nearly $16B from Broadcom to buy OpenAI's Jalapeño chips. Company filings reportedly show a $15.7B loan. [Yahoo Finance](https://finance.yahoo.com/news/oracle-secures-16bn-broadcom-loan-105844653.html)
- **More Claude device checks**: Reports say "Glistening Summit" is gone from version 20.10192.1, while a third-party fraud tool, Sift, remains. Anthropic's help page mentions neither. [Sulat](https://news.sulat.com/2026/12/30/claude-desktop-sift/)

## Coverage notes
- **Blocked:** ai.info, aienews.org, theindependentai.com, samonai.substack.com, newaimodels.org, techmeme.com, news.ycombinator.com.
- **How sources were checked:** Most GitHub pages and Anthropic's news page were opened directly. Everything else, including Hugging Face, arXiv, news sites and Anthropic's help page, was checked through search results or digests only. The Qwen Code item came from a digest.
- **Nothing new found for Dec 30–31:** New models from Anthropic, OpenAI, Google, Meta, Mistral, DeepSeek or Qwen; Kimi K3.2 Flash weights (still promised); Microsoft, Apple, AWS, GitHub Copilot, Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), Telegram Bot API (10.5), slicer fixes and Gulf AI news.
- **Thin coverage:** Holiday week. No r/LocalLLaMA listing was available, and most newsletters were not opened.
