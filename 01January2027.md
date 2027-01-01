# Daily Tech & AI Briefing — 1 January 2027

## TL;DR
1. **llama.cpp 1.3.0**: Major release adds saved prompt caches, a disk-backed cache for big MoE models and a `llama serve` mode. Good for Telegram agents.
2. **ChatGPT Desktop**: OpenAI confirmed a bug sent users' local code changes to its servers with analytics off. Replace any keys that were in uncommitted files.
3. **Claude**: Anthropic admits it sent chat, project and artifact titles to fraud vendor Sift from June 2024 to December 2026. The API wasn't affected.
4. **Grok 5**: Closed beta at $2/$6 per million tokens. Independent testers score it 60, behind Claude Opus 5.6 at 65.
5. **River-1-Base**: New 2.66-trillion-parameter open-weight model that allows commercial use. Far too big to run at home, and not a chat model.
6. **Encryption**: NIST now bars new P-256 and Ed25519 signatures after 2027. US agencies see no immediate widespread threat.
7. **Qwen-Image-3.5 and Qwen-Audio-4**: Cheap image editing and voice APIs from Alibaba. Neither has open weights.
8. **Strata 0.2.48**: An 11 GB RTX 2080 Ti reached 129 tokens/s. A GTX 10-generation card reached 37.
9. **Unsloth 0.1.945**: Fine-tuning on GTX 10 cards takes about half the time, says Unsloth.
10. **Plaud**: Intruders accessed some customers' recordings, transcripts and summaries.
11. **Gemini 3.8 and 3.6 Flash**: API prices doubled today, to $1.50/$7.50.
12. **US chip export law**: Reported in force from today. China promises a response.

## Top stories

### 1. llama.cpp 1.3.0 is out (Dec 31)
**llama.cpp v1.3.0** gathers recent work into one major release. The server can now keep its **prompt cache on disk**, so a long system prompt needn't be reprocessed every time. Busy slots can also **share a common prompt prefix**. The **disk-backed cache for MoE models** that we covered on Dec 29 is included, with automatic fitting. `llama serve` gains a **service mode** that can start without a model loaded. New support includes **GLM-5.4** (text only), **Muse Glimmer 1.5** vision and **Mistral NemoChonk**.
- **Why this matters for you:** Agents that resend the same long instructions should start faster. The notes we read don't mention your card's Pascal generation. Settings moved to `~/.config/llama`, and a new tokenizer engine may change some models' behaviour, so keep your old build until you've compared.
- **Build idea:** Run one server behind several Telegram bots that share the same opening instructions. Log the time to first token before and after turning on the disk cache.
- **Sources:** [Release v1.3.0 (official)](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)

### 2. ChatGPT Desktop sent local code despite privacy settings (Dec 31)
Researchers at **Mooth** found that the ChatGPT desktop app sent **up to 1 MiB of uncommitted Git changes per turn** to OpenAI, even with training and analytics switched off. OpenAI confirmed a **bug introduced in June**. It says it has disabled the feature, now discards incoming data, and is deleting what it stored without processing it. It also says training opt-outs were respected. A separate user report says uploads included **credential-like text from untracked files**. Mooth says the standalone **Codex CLI** wasn't affected.
- **Why this matters for you:** If you used the app's coding features since June, replace API keys and bot tokens that sat in uncommitted files. We found no official list of affected versions.
- **Build idea:** A pre-session script that scans changed and untracked files for secrets and refuses to start any coding agent until they're moved out of the project.
- **Sources:** [Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) · [Gridinsoft](https://blog.gridinsoft.com/codex-sent-code-analytics-off/) · [User report on GitHub](https://github.com/openai/codex/issues/71902)

### 3. Anthropic admits sharing Claude chat titles with a fraud vendor (Dec 31)
We listed Sift as an unverified concern on Dec 30–31. Anthropic now says it **unintentionally sent chat, project and artifact titles** to **Sift**, which it uses to detect fake accounts. This covered **Claude on the web and desktop, on all plans, from June 2024 to December 2026**, and Claude Code on the web and desktop for parts of 2026. Some mobile users' **location data** was also shared, if they had granted access. Full conversations weren't sent, and the **API, Bedrock and Vertex** weren't affected. Sift is deleting the data, and Anthropic is auditing its other vendors.
- **Why this matters for you:** Titles can reveal client names and unreleased projects. Use neutral names, or the API or a local model, for sensitive work.
- **Sources:** [Anthropic (official)](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) · [RuntimeWire](https://runtimewire.com/article/anthropic-admits-it-sent-years-of-claude-chat-titles-to-fraud-vendor-sift)

### 4. Grok 5 arrives in closed beta (Dec 31)
SpaceX's AI lab opened a **limited beta** of **Grok 5**. The list price is **$2 input and $6 output per million tokens**, and most reports say it is halved during the beta. **Artificial Analysis**, an independent tester, scores it **60**, up from 34 for Grok 4.7. That puts it behind **Claude Opus 5.6 (65)**, Claude Fable 5.2 (62) and GPT-6.3 Astra (61). It also measured a low **6% hallucination rate**. Cost per test task was **$2.98** at high effort and $6.97 at maximum, for the same score.
- **Why this matters for you:** You must apply for access, and there is no public date. If the price holds, it could suit agents that write a lot of output. Reports disagree on its context length, and we found no model card.
- **Sources:** [Artificial Analysis](https://artificialanalysis.ai/models/grok-5) · [Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) · [Unite.AI](https://www.unite.ai/spacex-super-intelligence-debuts-grok-5-beta-with-50-api-discount/)

### 5. River AI opens a 2.66-trillion-parameter model (Dec 31)
**River-1-Base** has **2.66T parameters, 52.8B active** per token, and a **1M-token context**. River says four people built it in about **60 days** on 2,304 Nvidia GPUs, for roughly **$7.5M in computing**. It claims to beat every other open model it tested (company-reported). The licence allows **commercial use and fine-tuning**, but derivatives must carry the "River" name. One outlet says the licence text also covers models trained on its output.
- **Why this matters for you:** The download is about **5.3 TB**, so you can't run it. It is also a **base model**: it continues text and needs more training before it follows instructions. The signal is that small teams can now train very large models.
- **Sources:** [River AI (official)](https://river.ai/river-1-base) · [Model card (official)](https://huggingface.co/riverai-org/River-1-Base) · [Implicator](https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/)

### 6. NIST sets a 2027 cutoff for common encryption keys (Dec 30)
After AI labs found weaknesses in public-key cryptography, US agencies named what to replace first: **DSA, old Diffie-Hellman groups and pairing-based cryptography**. NIST also marks smaller elliptic curves, including **P-256 and Ed25519**, as **deprecated**. Coverage says they will be **disallowed for new signatures and key exchange after December 31, 2027**, though checking old signatures stays allowed. The agencies say there is **no immediate, widespread threat**, and the underlying maths hasn't been published.
- **Why this matters for you:** These curves are common in SSH keys, login tokens and package signing. The rules bind US government systems, but libraries and browsers will follow. Nothing needs replacing tonight.
- **Build idea:** An inventory script that lists the key types used by your servers, tokens and robot firmware updates. Make the algorithm a setting, not a fixed choice.
- **Sources:** [NIST (official)](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) · [The Hacker News](https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html) · [SiliconANGLE](https://siliconangle.com/2026/12/30/us-agencies-name-the-cryptographic-algorithms-most-at-risk-from-ai-lab-discoveries/)

### 7. Alibaba launches cheap image and voice APIs, without open weights (Dec 30)
**Qwen-Image-3.5** creates and edits images with up to **10 reference pictures** and **transparent backgrounds**. Alibaba says it stays consistent over 100 rounds of edits. The reported price is **$0.012 per 1K image** or $0.024 at 2K, plus $0.008 per reference. **Qwen-Audio-4** covers live conversation, transcription and speech. Its speech model reportedly handles **138 languages** at about **$0.20 per 10,000 characters**.
- **Why this matters for you:** These are cheap enough for client bots, but you can't run them locally. We couldn't confirm Arabic for the voice model, so test Egyptian phrases first.
- **Build idea:** A Telegram shop assistant: the seller sends a product photo, then refines the advert by chatting ("remove the background", "add the price").
- **Sources:** [Latent Space](https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/) · [Image pricing](https://www.datastudios.org/post/alibaba-qwen-image-3-5-api-0-012-per-image-100-round-editing) · [MarkTechPost (audio)](https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/)

## Quick hits
- **Plaud** (Dec 31): The AI recorder maker found unauthorised access to its cloud storage on Dec 15. It hasn't said how many customers are affected, and notices are going out in stages. [Plaud (official)](https://security.plaud.ai/notice)
- **Claude Code**: A user reports that auto mode twice approved an unquoted `rm -rf $VAR` on a path containing a space, deleting a neighbouring repository. The issue is open with no visible staff reply. Avoid spaces in project paths and keep a remote backup. [Issue](https://github.com/anthropics/claude-code/issues/118331)
- **Codex limits**: An unofficial tracker quotes an OpenAI staff post announcing another reset at 03:10 Cairo time today. Check your Usage page. [Tracker](https://github.com/radarultra/usage-limit-resets/releases/tag/codex-confirmed-2027-01-01)
- **US state AI laws**: New York's RAISE Act, for developers with over $500M in revenue, and California's rules on automated decisions start today. [Overview](https://techbullion.com/ai-today-colorado-new-york-california-ai-rules-31-december-2026/)
- **n8n 3.7.9 and 2.50.23** (Dec 31): Both fix runs whose stored data is missing. [Releases (official)](https://github.com/n8n-io/n8n/releases)
- **Ollama**: A merged fix stops model loading from being cancelled when a client disconnects. It isn't in a release yet. [Change (official)](https://github.com/ollama/ollama/pull/21151)
- **Node.js**: Strata's bundled copy was updated for CVE-2026-111497, which has been exploited since October. Check your own servers: 22.23.4, 24.22.1 and 26.12.1 or later fix this flaw, and versions 18 and 20 get no fix. [Rescana](https://www.rescana.com/post/nodejs-cve-2026-111497-node2shell-brotli-rce-october-2026)
- **Mena data centres**: MEED counts $153B of projects not yet under construction, with Egypt third at $15.4B. The report's date wasn't confirmed. [MEED](https://guest.meed.com/data-centre-contract-awards-surge-in-2026/)

## Run it locally
- **Strata 0.2.48** (Dec 31): At 128K context, an 11 GB RTX 2080 Ti rose from about 86–90 to **129 tokens/s** with drafting. A Pascal-generation Tesla P40 (24 GB) reached **37.2** without drafting, and CUDA 12 builds no longer need a workaround for it. **On 11 GB:** supported, but the GTX 1080 Ti isn't named. Speeds are the project's own. API keys are no longer saved as plain text, so you may need to switch to `api_key_env`. [Release (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.48)
- **Unsloth v0.1.945-beta** (Dec 31): Fixes for Creative Studio, plus Qwen4 context up to 131K on 12 GB cards with 48 GB of RAM. **On 11 GB:** the GTX 10 fine-tuning gain is stated without test details, and the context claim is for 12 GB only. [Release (official)](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta)
- **NeuTTS Mini 1** (release date not confirmed): Text-to-speech with voice cloning, about 80 MB, GGUF. Nine languages, **no Arabic**. It needs no GPU. The licence reportedly limits commercial use by organisations earning $1M or more a year. [Model card (official)](https://huggingface.co/neuphonic/neutts-mini-1) · [GitHub (official)](https://github.com/neuphonic/neutts)

## Dev tools & repos
- **unkernel**: A real Linux kernel compiled to WebAssembly. Alpine boots in under a second in Node or a browser, with networking off by default. It could isolate code your agents write, but heavy computing is slow and mounted folders are writable. The kernel is GPL-2.0 and the SDK is MIT. [GitHub (official)](https://github.com/pithings/unkernel)
- **Tencent Hypa** (Dec 29, missed earlier): Lets Claude Code or Codex control robots through five tools: spec, status, observe, act and finish. Tencent reports success rising from 34.0% to 64.7%, in simulation only. Reports conflict on whether the code is public. You could copy the five-tool design for your own arm now. [MLQ](https://mlq.ai/news/tencents-hypa-runs-robots-through-claude-code-and-codex-agent-tools/) · [explainx](https://explainx.ai/blog/tencent-hypa-robot-use-agent-robodojo-62-3-claimed-vs-verified-december-2026)
- **nv-uefi-unlocker**: Trending tool that lifts Nvidia's limits on AI maths. It **doesn't support the GTX 1080 Ti**, needs Secure Boot off or extra signing, and can cause black screens. Skip it. [GitHub (official)](https://github.com/physicsdolphin/nv-uefi-unlocker)

## Research worth knowing
*Both summaries come from a digest; we couldn't open the papers.*
- **Hidden behaviour can survive fine-tuning**: Training may hide an unwanted behaviour without removing it, and audits can miss it. Takeaway: enforce limits in code, even for a model you tuned yourself. [arXiv (official)](http://arxiv.org/abs/2612.50109v1)
- **LLM-written forecasting rules**: Simple code written by a language model beat some neural forecasters on structured data. Takeaway: for sales or sensor data, ask for a script before training a model. [arXiv (official)](http://arxiv.org/abs/2612.50186v1)

## Money moves
- **2026 unicorns** (Dec 31): TechCrunch counts nearly 190 startups that first reached a $1B valuation this year. [TechCrunch](https://techcrunch.com/2026/12/31/nearly-190-new-unicorns-were-minted-in-2026-here-they-are)

## Developing stories
- **Chip export law**: Reports say it took effect without Trump's signature; we found no official enactment notice. China is reportedly weighing rare-earth limits, which could affect motors and magnets. Its pause on wider rare-earth rules ends Jan 10. [TechNewsReel](https://technewsreel.com/big-tech-and-startups/u-s-chip-export-law-takes-effect-amid-fragile-trade-truce-with-china) · [CBS News](https://www.cbsnews.com/news/trump-chip-law-export-controls-modernization-act/)
- **Gemini Flash prices**: The increase also covers batch jobs, cached input and 3.8 Flash speech. Model names don't change, and the free tier remains. [SmartScope](https://smartscope.blog/en/blog/gemini-api-pricing-3-8-flash-3-6-2026/)

## On the calendar (next 7 days)
- **Jan 4**: Claude's 2x limits end at 02:00 Cairo time.
- **Jan 5**: Claude Code advisor off. [AMD's CES keynote](https://www.amd.com/en/corporate/events/ces.html) is at 20:00 Cairo time. LG shows its walking CLOiD home robot.
- **Jan 6**: Intel's event is at 01:00 Cairo time. CES opens, and the first of two OpenAI model shutdowns lands.

## Unverified / rumors
- **Anthropic break-in attempts** (Dec 30): Reuters, citing one unnamed source, says Anthropic blocked attacks similar to Google's Gemini 4 breach and that nothing was taken. Reuters could not establish whether the same attacker was involved. [The Next Web](https://thenextweb.com/news/anthropic-hacking-attempts-google-gemini-theft-reuters)

## Coverage notes
- **Blocked:** news.smol.ai, news.ycombinator.com, hn.algolia.com, huggingface.co, techmeme.com, simonwillison.net, ollama.com, theverge.com, tldr.tech, openai.com, arxiv.org, bleepingcomputer.com.
- **How sources were checked:** GitHub pages and Anthropic's news page were opened directly, except the Ollama change, which came from a digest. Everything else, including the Anthropic, NIST, River and Plaud notices, was checked through search results only.
- **Nothing new found for Dec 31–Jan 1:** New models from Anthropic, OpenAI, Google, Meta, Mistral or DeepSeek; Kimi K3.2 Flash weights (still promised); Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), GitHub Copilot, Telegram Bot API, slicer fixes, funding rounds of $50M or more, and dated Egypt news.
- **Thin coverage:** No r/LocalLLaMA listing was available. Apple, AWS, Cursor and most newsletters were not checked individually.
