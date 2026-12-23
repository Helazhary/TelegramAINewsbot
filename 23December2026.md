# Daily Tech & AI Briefing — 23 December 2026

## TL;DR
1. **pymilvus 3.0.6 was malicious**: The official Milvus Python SDK shipped a credential stealer for about 30 minutes on Dec 22. Pin 3.0.5 and rotate exposed keys.
2. **Kimi K3.2 Flash**: Moonshot's cheap, fast model matches K3.1 Pro on one independent index. API and open weights are promised "in the coming weeks".
3. **Mistral Voxtral 3.1**: New speech-to-text and voice models by API, from $0.0035 per minute. The older Voxtral 3 family already supports Arabic.
4. **Nvidia NOCA**: Free Apache 2.0 agent that operates desktops, browsers and terminals on a separate machine. It works with any OpenAI-compatible endpoint.
5. **DeepMind agent guard**: A checker that approves, questions or blocks agent actions before they run. It is arriving in Antigravity and the Gemini app.
6. **OpenAI safety cases**: Every internal research job that runs a model now needs an approved safety case. OpenAI logged 41 pauses in three months.
7. **Nvidia–Hugging Face**: The EU will review the $12.9B purchase. The deal can't close without its clearance.
8. **Forgejo flaw, no fix found yet**: If you self-host Forgejo, turn off Actions now. The hole was used against the project itself.
9. **Chip export bill**: Trump says "we'll see" about signing it.
10. **Starship**: SpaceX caught both stages of one flight, the first full recovery of an orbital rocket.
11. **Local pick**: Recursive Flint 1.1 (missed Dec 2) is an Apache 2.0 coding model with only 2.5B active parameters. It needs offload on 11 GB.
12. **Egypt**: Details of a pound-denominated startup fund are reportedly due tomorrow, Dec 24.

## Top stories

### 1. Official Milvus Python SDK shipped a credential stealer (Dec 22)
Attackers used the project's own **sre-ci-robot** account to push malicious code and publish **pymilvus 3.0.6** to PyPI through the normal release workflow. It was live from 07:24 UTC until roughly 07:50–07:59. The code runs **on import** and was written to collect environment variables plus **cloud, Git and AI-tool credentials**. Upwind found bugs that appear to stop it sending anything: 0 of 120 sandbox runs did. A test build, **3.1.0rc122**, was also affected. Maintainers removed both and rotated the bot's credentials. The package gets about 3.3M downloads a month.
- **Why this matters for you:** Milvus is a common vector store for RAG bots, and other packages can pull pymilvus in. Check with `pip show pymilvus`, not by importing it. If you had 3.0.6, rebuild the environment and rotate its keys despite the bugs.
- **Build idea:** A nightly Telegram alert that runs `pip-audit` on each bot's lockfile. Delay new package versions by 48 hours, because this one was caught within minutes.
- **Sources:** [GitHub issue #4037 (project tracker)](https://github.com/milvus-io/pymilvus/issues/4037) · [Upwind](https://www.upwind.io/blog/mdr/pymilvus-3-0-6-supply-chain-attack-the-credential-stealer-that-crashes-before-it-sends) · [OX Security](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/) · [SafeDep](https://safedep.io/blog/pymilvus-pypi-compromise)

### 2. Moonshot launches Kimi K3.2 Flash, with open weights promised (Dec 21–22)
**Kimi K3.2 Flash** is Moonshot's first fast-tier model, with a **1M-token context** and image and video input. It is live in the Kimi app, Kimi Work and Kimi Code. The **API and open weights are not out yet**, and size and licence are undisclosed. Announced prices are **$0.30 input / $1.20 output** per million tokens. Artificial Analysis (independent) scores it **43**, level with K3.1 Pro and ahead of DeepSeek V4.1 Flash at 38. It is wordy: about **277,000 output tokens per task**, against 81,000 for K3.1 Pro. That narrows the real saving to roughly $0.33 against $0.81 per task, counting output only.
- **Why this matters for you:** Compare cost per finished task, not per token. Kimi's consumer help page says chats may be used for training after de-identification, so keep client code out of the free apps.
- **Sources:** [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/moonshot-ai-targets-high-volume-business-workloads-with-cheaper-faster-kimi-flash/) · [Bloomberg via Yahoo](https://finance.yahoo.com/technology/ai/articles/moonshot-unveils-ai-model-focus-022130728.html) · [i10X (cost per task)](https://i10x.ai/news/kimi-k3-2-flash-price-artificial-analysis-token-use-cost-per-task) · [Kimi data policy (official)](https://www.kimi.com/en/help/others/data-usage)

### 3. Mistral releases the Voxtral 3.1 speech family (Dec 21, missed yesterday)
**Voxtral 3.1** is in public preview on the Mistral API with four models: two batch transcribers, a realtime transcriber and a voice generator. **Realtime** targets under 500 ms latency with end-of-turn detection. **Mini TTS 3.1** covers 39 languages with 43 preset voices and voice cloning. Reported prices are from **$0.0035 per minute** for transcription and **$13 per million characters** for speech. Mistral claims 37% fewer errors than ElevenLabs Scribe v3 across 21 languages (company-reported). No open weights were found for 3.1.
- **Why this matters for you:** Mistral's docs list Arabic for Voxtral 3 transcription, with Modern Standard and Emirati voices. Egyptian Arabic isn't confirmed, so test it first.
- **Build idea:** A Telegram bot for Cairo shops. It transcribes customers' voice notes, extracts the order as JSON, and replies with a spoken confirmation. Collect 50 real Egyptian voice notes and compare Voxtral with local Whisper.
- **Sources:** [TestingCatalog](https://www.testingcatalog.com/mistral-launches-voxtral-3-1-transcription-and-voice-models/) · [OpenTools](https://opentools.ai/news/mistral-voxtral-3-1-audio-models-public-preview-pricing-features-explained) · [Mistral language list (official)](https://docs.mistral.ai/studio/audio/specs-and-limits/languages)

### 4. Nvidia open-sources NOCA, a safer computer-use agent (December; trending now)
**NOCA** (Open Computer Agent) carries out tasks across desktops, browsers and terminals. The agent runs in an **OpenShell sandbox**, while the apps it controls sit on a **separate machine**: a Multipass VM or your own box over SSH. Provider credentials stay outside the sandbox, and tool calls can need approval. Nvidia reports **88.1% full success on OSWorld 1.0** but only **44.4% on the harder OSWorld 2.1**, both using Claude Opus 5.5 (company-reported). It is labelled experimental, uses **Apache 2.0**, and gained about 2,500 GitHub stars in a day.
- **Why this matters for you:** The split between agent, credentials and target is worth copying even if you never run NOCA. The agent still has all the permissions of the account it logs into.
- **Build idea:** Give it a throwaway VM with your slicer. Have it open each new STL, apply a profile, export G-code and send you a screenshot for approval before printing.
- **Sources:** [GitHub (official)](https://github.com/NVIDIA/NOCA) · [arXiv paper (official)](https://arxiv.org/abs/2612.29645)

### 5. DeepMind adds a real-time security guard for AI agents (Dec 21–22)
Google DeepMind described a **security oversight agent** that checks each action before it runs and answers **Allow, Ask or Deny**. It combines fixed rules and security tools with selective AI judgement. In Gray Swan tests on a Gemini 3.8 Flash agent, successful **prompt injections** fell nearly threefold. Google says almost **99% of live internal actions** pass without interruption. It is starting to reach **Antigravity's Auto mode** and code execution in the Gemini app. DeepMind says no single safeguard stops every attack.
- **Why this matters for you:** You can build a small version: hard rules first, then a model check only for unclear cases.
- **Build idea:** Put a gate in front of your Telegram agents' tools. Reads pass, deletes and payments are blocked, and anything else sends you Approve/Deny buttons.
- **Sources:** [DataQuest India](https://www.dqindia.com/cybersecurity/google-deepmind-real-time-security-oversight-ai-agents-copy-12937856) · [AI Agent News](https://aiagentnews.io/stories/google-deepmind-details-a-real-time-security-oversight-agent-for-ai-agents) · [ai.info (rollout)](https://ai.info/news/google-deepmind-ai-agent-security-oversight-rollout)

### 6. OpenAI requires a safety case for every internal inference job (Dec 22)
Any OpenAI research job that runs a model now needs an **approved safety case** first. A system called **Control Room** enforces this and can stop model output across research clusters. OpenAI reported **at least 41 pauses** from September to November: 33 from failed monitoring or controls, and eight to investigate model behaviour. It published a redacted safety case for an unreleased model, **IM2**, which admits that stopping the model does not stop tools already running. OpenAI says the process has slowed research.
- **Why this matters for you:** That last admission applies to your agents too. A stop button must kill child processes and running jobs, not just the model call.
- **Sources:** [SiliconANGLE](https://siliconangle.com/2026/12/22/openai-makes-safety-cases-mandatory-for-all-frontier-ai-research-projects/) · [The Next Web](https://thenextweb.com/news/openai-safety-cases-every-research-job-41-pauses-im2) · [Unite.AI](https://www.unite.ai/openai-requires-safety-cases-for-all-research-jobs-using-inference/)

### 7. EU will review Nvidia's purchase of Hugging Face (Dec 21)
The **European Commission** will examine Nvidia's roughly **$12.9B** deal for Hugging Face. The deal was below the usual EU revenue thresholds, but **Nvidia itself asked** for one EU-level review instead of several national ones. Nvidia must still file formally, and **cannot close before clearance**. It had expected to close in the first half of 2027. Critics want an in-depth investigation.
- **Why this matters for you:** Nothing changes today, but Hugging Face hosts most open models. Keep local copies of the weights your products depend on.
- **Sources:** [Brussels Times](https://www.brusselstimes.com/2459809/eu-commission-takes-control-of-nvidias-ai-deal-with-hugging-face) · [heise](https://www.heise.de/en/news/Competition-EU-reviews-Nvidia-s-multibillion-dollar-Hugging-Face-deal-11568587.html) · [Digital Watch](https://dig.watch/updates/eu-to-review-purchase-of-hugging-face-by-nvidia)

## Quick hits
- **Forgejo**: A flaw exploitable by logged-in users through Forgejo Actions was used against the project's own organisation on Codeberg. Set `ENABLED=false` under `[actions]` until a fix ships. [Forgejo (official)](https://floss.social/@forgejo/117831604053194879) · [Cybersixt](https://cybersixt.com/originals/forgejo-actions-vulnerability)
- **W3C breach**: An attacker got in through the HTML validator on Dec 19–20 and copied password hashes. All account passwords were reset. If you self-host the Nu HTML Checker, take it offline. [The Hacker News](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)
- **OpenRouter Verified ZDR** (Dec 21): A new "zero data retention" tier backed by independent checks, not just provider promises. It starts with 127 models. [OpenRouter (official)](https://openrouter.ai/blog/announcements/verified-zdr/)
- **Starship Flight 16**: The tower caught the booster on Dec 21 and the ship on Dec 22. [Space.com](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt)
- **Mistral Discovery**: A team of about a dozen scientists will build open models and datasets for physics, chemistry and maths, with partners including CERN and ASML. [MLQ](https://mlq.ai/news/mistral-launches-discovery-science-team-with-cern-asml-and-samsung/)
- **Claude projects**: One project can now message your other projects. Beta on Pro, Max and Ultra. [Claude changelog (official)](https://claude.com/changelog/projects-can-message-each-other)
- **Archon Robotics**: The Shanghai startup reportedly raised a seed round of hundreds of millions of yuan for a humanoid foundation model. [Humanoid Guide](https://humanoid.guide/archon-robotics-raises-seed-funding-for-humanoid-foundation-model/)

## Run it locally
- **Recursive Flint 1.1** (Dec 2, missed earlier): 39.8B coding-agent MoE with about 2.5B active, Apache 2.0. The original is on Hugging Face as `RecursiveSI/flint`; check the same organisation for 1.1. **On 11 GB:** 4-bit weights are about 23 GB, so it doesn't fit. The low active count should make CPU offload usable with 32 GB of RAM (our estimate; Recursive recommends 48 GB). It is also listed free on OpenRouter, so try it there first. [Sulat](https://news.sulat.com/2026/12/03/recursive-flint-openrouter/) · [AI Brief](https://dailyaibrief.com/news/recursive-flint-1-1-open-weight-coding-model-J7VvmZgy)
- **anarlog**: Local-first meeting notes, MIT-licensed core. Whisper transcribes on your machine and Ollama can write the summaries. Windows and Linux are in beta. The summary model can be any size that **fits 11 GB**. [GitHub (official)](https://github.com/fastrepl/anarlog)
- **Kimi K3.2 Flash**: No weights yet, so nothing to run.

## Dev tools & repos
- **Claude Code 2.1.355 and 2.1.356** (Dec 22): Bug fixes only. The experimental **advisor** switches off on Jan 5; an environment variable can restore it for now. [Changelog (official)](https://code.claude.com/docs/en/changelog) · [Advisor notice (official)](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)
- **OpenHack 2.1.1** (Dec 18): Scans source code and pentests web apps you are authorised to test. Works with Ollama through a custom endpoint. The licence is now AGPL-3.0. [GitHub (official)](https://github.com/openhackai/OpenHack)
- **Google GNM Body preview** (Dec 21): Apache 2.0 parametric 3D model of the full body, head and hands. Useful for avatars and synthetic training data. [GitHub (official)](https://github.com/google/GNM)
- **llama.cpp** (up to b13640, Dec 23): Vulkan and CUDA speedups; no new model families noted. [Releases (official)](https://github.com/ggml-org/llama.cpp/releases)

## Research worth knowing
- **Self-managing agent teams**: Letting any agent add, pause or drop teammates beat fixed 32-agent teams by 8.9 points at 43% lower cost on ProgramBench (authors' results, not peer reviewed). Takeaway: let agents shrink the team, not only grow it. [arXiv (official)](https://arxiv.org/abs/2612.34628)

## Money moves
- **Israel → Nebius**: A six-year deal worth about $778M to rent Nvidia computing power hosted abroad, reportedly from November 2027. [Times of Israel](https://www.timesofisrael.com/israel-inks-nis-2-6-billion-deal-with-nebius-for-nvidia-ai-computing-power) · [JNS](https://www.jns.org/news/israel-news/israel-signs-778-million-deal-to-secure-advanced-ai-compute)
- **Pickle**: $73M Series A for a personal AI agent. It claims over 1M monthly users in South Korea with six staff (company-reported). [Digital Today](https://www.digitaltoday.co.kr/en/view/142733/pickle-raises-73-million-series-a-from-altos-and-hongshan)
- **Anthropic shares**: Fell as much as 11.9% during their first Nasdaq-100 session on Dec 21. Reports disagree on the closing price. [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/anthropic-shares-plunge-11-stock-200010086.html) · [HK MoneyClub](https://www.hkmoneyclub.com/en/2026/12/22/anthropic-falls-4-on-first-day-in-nasdaq-100-as-2-trillion-market-cap-lasts-just-one-day/)

## Developing stories
- **Chip export bill**: Trump was noncommittal on Dec 22 and voiced concern about chip companies' share prices. No signature or veto was found. [CNBC](https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html) · [ABC News](https://abcnews.com/Politics/trump-noncommittal-signing-chip-export-control-bill-congress/story?id=139132170)
- **Claude Opus 5.6, independent scores**: Artificial Analysis ranks it first on its index at 65. At low effort it scores 59 for $1.42 per task, beating Opus 5.5 at maximum effort ($12.22). It trails Opus 5.5 on the AA-Briefcase test. [Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-6)
- **OpenAI EIM1**: No full report found yet.

## On the calendar (next 7 days)
- **Dec 23 (today)**: GPT-5.6 Sol and Terra leave Codex and ChatGPT Work.
- **Dec 24**: Last day to use Claude's banked usage reset. Egypt's pound-denominated fund for fintech and startups, managed by NI Capital, is reportedly due to be presented at Cairo University. Its size is undisclosed. [Middle East Observer](https://meobserver.news/investment/2026/12/17/egypt-plans-egp-denominated-startup-fund-under-1bn-financing-strategy/) · [Amwal Al Ghad](https://en.amwalalghad.com/egypt-to-launch-local-currency-investment-fund-to-support-startups/)
- **Further out**: Jan 1, reported Gemini 3.8 Flash price rise. Jan 3, Claude's 2x limits end. Jan 4, Claude Code web drops DSA-only servers. Jan 5, Claude Code advisor off.

## Unverified / rumors
- **37 malicious npm packages** (Dec 21–22): Names said to imitate companies' internal libraries. Only one short post reports it. [DEV Community](https://dev.to/libsentra/37-malicious-npm-packages-a-supply-chain-alert-1jpi)
- **New York AI laws**: A digest says Gov. Hochul signed bills on AI images and training data. No supporting report was found, and it may be mixing in last year's laws. [Sam on AI](https://samonai.substack.com/p/ai-brief-december-22-2026)

## Coverage notes
- **Blocked (DNS):** techcrunch.com, tldr.tech, bitdoze.com, docs.comfy.org, trendoday.com, mcit.gov.eg, arxiv.org.
- **How sources were checked:** GitHub, PyPI, Anthropic and Claude pages were opened directly. Everything else, including Mistral, OpenRouter and arXiv links, was checked through search results only. DeepMind's, OpenAI's and Moonshot's own launch posts were not found, so those stories rest on press coverage.
- **Nothing new found for Dec 22–23:** Meta, xAI, Qwen, DeepSeek, Microsoft, Apple, GitHub Copilot, Cursor (now Grok Build), Ollama (latest v0.40.25), ComfyUI (latest v0.49.0), open image and video models, and 3D printing.
- **Not searched separately:** Reddit, AWS and several newsletters.
