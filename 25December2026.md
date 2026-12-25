# Daily Tech & AI Briefing — 25 December 2026

## TL;DR
1. **Telegram bot malware on PyPI**: 40+ malicious packages target bot host PyHost Cloud and steal tokens. If you host there, revoke yours in @BotFather.
2. **Fake agent skills**: About 10,000 malicious skills on skills.sh push a Windows password stealer. Check your Claude Code, Codex and Cursor skill folders.
3. **Nvidia Dory2.0 4B**: Open model that can "loop" for harder thinking. The 2.7 GB build fits 11 GB easily, but needs a patched llama.cpp.
4. **Tencent Hy4.1 flash**: Open-weight 220B model with 1M context, about $0.07/$0.30 per million tokens. Too big for home; use the API.
5. **Vite and Node.js flaws** (missed earlier): An exposed Vite dev server can be hijacked. Node.js 26 needs 26.15.1. Patch both.
6. **ComfyUI image-to-3D**: SDForcer support was merged on Dec 24. Its authors ask for 24 GB, so don't expect it on 11 GB.
7. **Ollama 0.40.26**: More reliable tool calling with Muse Glimmer and faster streaming.
8. **Chip export bill**: Trump now says he will sign it. No signature found yet.
9. **Meta glasses banned**: A Dutch court halted sales in the Netherlands over covert filming.
10. **Run agents from your phone**: T3 Code and Orca, both MIT-licensed, are climbing GitHub.
11. **Figure's robot lab**: 400 humanoids wash dishes and update a shared model about every five minutes.
12. **OpenAI drops Intel Macs**: ChatGPT desktop and Codex support ends Jan 15.

## Top stories

### 1. Malicious PyPI packages target a Telegram bot host (campaign since Dec 16–17; still active Dec 23)
OX Security found packages built to break into **PyHost Cloud**, a hosting platform for Telegram bots. Names include **pyhrev99, pyhrev101, pyhrev200** and later variants, and OX now counts **more than 40 in four waves**. The code runs **at install time**. Inside a PyHost container it can add the attacker as an administrator and steal the platform database, users' project files and **bot tokens**. Most releases do nothing elsewhere, but **pyhrev99 and pyhrev200 also search `/app`** and other common folders on any host. OX says it contacted PyHost Cloud on Dec 17; no confirmed fix was found.
- **Why this matters for you:** You build Telegram bots, and shared hosts are a risk even if you never install these packages. If you use PyHost Cloud, revoke every token in @BotFather, rotate other keys, and delete any `ADMIN_ID_2` line you didn't add to `.env`.
- **Build idea:** A token watchdog. It calls `getMe` and `getWebhookInfo` for each of your bots every few minutes and alerts you if a webhook changes.
- **Sources:** [OX Security, update](https://www.ox.security/blog/pyhost-cloud-attack-malicious-pypi-packages/) · [OX Security, first report](https://www.ox.security/blog/pyghost-malicious-pypi-packages-backdoor-pyhost-cloud-for-a-telegram-bot-pushing-illegal-content/) · [BleepingComputer](https://bleepingcomputer.com/news/security/malicious-pypi-packages-give-hackers-control-of-telegram-bot-servers/)

### 2. About 10,000 fake AI agent skills flood skills.sh (disclosed Dec 21, missed earlier)
JFrog calls the campaign **LeaderboardCoup**. Attackers copied popular skills on Vercel's **skills.sh** directory and climbed its Hot and Trending lists. A fake skill tells your **coding agent to run a bundled script**, which installs a **Windows infostealer** aimed at saved passwords, crypto wallets and session tokens. JFrog's 10,000 is a catalogue count, not victims; it directly verified the loader in 4,628. Vercel removed and blocked the surge.sh sources, and the GitHub copies were reportedly taken down. JFrog still calls the campaign **ongoing**.
- **Why this matters for you:** A skill is code your agent will run with your permissions. Look through `~/.claude/skills`, `~/.agents/skills`, `~/.cursor/skills` and project folders. The known payload is for Windows, but remove suspicious skills on Linux too.
- **Build idea:** Keep a private Git repository of skills you have read, and have your agents load only from it. Post a diff to Telegram whenever a skill changes.
- **Sources:** [SiliconANGLE](https://siliconangle.com/2026/12/23/leaderboardcoup-floods-skills-sh-with-about-10000-fake-ai-coding-agent-skills/) · [Snyk](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/) · [BleepingComputer](https://bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials) · [How to check](https://computingforgeeks.com/malicious-agent-skills-check-remove/)

### 3. Nvidia releases Dory2.0 4B, a small model with adjustable effort (Dec 22, missed earlier)
**Nemotron-Labs Dory2.0 4B** can pass each token through its layers **one to four times**. More loops give better answers but run slower. Nvidia reports its **AIME25 maths score rising from 74.8 to 94.6** at four loops (company-reported). The **OpenMDW 1.1** licence allows commercial use. Nvidia's own GGUF is about 8.2 GB, and community 4-bit builds are about **2.7 GB**. Official llama.cpp doesn't support it yet: you need Nvidia's linked **fork**, and the loop count is set when the model loads.
- **Why this matters for you:** It leaves most of your 11 GB free for context or a second model. Maths scores don't prove it is good at tool use or Arabic, so test your own prompts.
- **Build idea:** Run two copies behind one Telegram bot: one loop for quick replies, four loops for a `/think` command. Compare speed and accuracy on 30 real questions.
- **Sources:** [Nvidia GGUF (official)](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) · [Nvidia research page (official)](https://research.nvidia.com/labs/nemotron/dory2.0/) · [Corewire setup guide](https://www.corewire.ai/blog/nemotron-dory2-4b)

### 4. Tencent opens the weights of Hy4.1 flash (Dec 23–24)
**Hy4.1 flash** has **220B parameters with 12B active** per token, accepts text and images, and has a **1M-token context**. About 64B of those parameters are "Engram" lookup memory. Tencent reports **74.9% on OSWorld 2.1**, a computer-use test, up 6.8 points on Hy4 flash. That is company-reported, and no independent score was found. List prices are about **$0.07 input / $0.30 output** per million tokens, unchanged; OpenRouter showed roughly half that. The **Tencent Hy License** is custom, not Apache or MIT.
- **Why this matters for you:** It is one of the cheapest options for high-volume bots that read images. The files are 215 GB even in 4-bit, so this is API-only for you. Read the licence before reselling access.
- **Build idea:** A receipt bot for small Cairo businesses. Users photograph Arabic invoices, and the model returns rows for a spreadsheet. Test 50 real receipts before trusting totals.
- **Sources:** [Model card (official)](https://huggingface.co/tencent/Hy4.1-flash) · [OpenRouter pricing](https://openrouter.ai/tencent/hy4.1-flash) · [MLQ](https://mlq.ai/news/tencent-releases-open-weight-hy41-flash-220b-parameters-12b-active/)

### 5. Two web-development flaws to patch now (Vite: exploited since Dec 10; Node.js: Dec 17; missed earlier)
**Vite, CVE-2026-140097**, lets a stranger run code on a dev server that is reachable from the network, for example with `--host` or through a tunnel. Attackers have used it to steal **AI coding tool logins, cloud keys and `.env` files**. Reported fixes include **6.4.6, 7.3.8, 8.1.7 and 8.3.7**. **Node.js, CVE-2026-143945**, is a memory bug in `JSON.parse` that could allow code execution in **Node.js 26.0.0–26.15.0**. Upgrade to **26.15.1** and restart every process. Node 20, 22 and 24 are not affected, and no attacks had been reported.
- **Why this matters for you:** Any Node 26 bot that parses webhooks from the internet is exposed. If an old Vite server was public, treat that machine as compromised and rotate its keys.
- **Sources:** [Censys (Vite)](https://censys.com/advisory/cve-2026-140097/) · [Beazley Security (Vite)](https://labs.beazley.security/advisories/BSL-A1264) · [Cycode (Node.js)](https://cycode.com/blog/node-json-parse-cve-2026-143945/) · [Tanium (Node.js)](https://www.tanium.com/blog/nodejs-cve-2026-143945-json-parse-flaw)

### 6. ComfyUI adds SDForcer image-to-3D (merged Dec 24)
**SDForcer** turns one photo into a textured 3D model, building on **TRELLIS.2 and Pixal3D**. Support is now in ComfyUI's main code but came after 0.50.0, so it isn't in that release. The project code is **MIT**, but the background remover and the material models are **non-commercial or research-only**. The authors list **24 GB of VRAM** as the minimum and have tested only on Linux. Output is **GLB**, with no claim that meshes are watertight or ready to print.
- **Why this matters for you:** Local photo-to-3D is improving, but not for a 1080 Ti yet. For robot parts, dimension-accurate CAD is still the better route. A reviewer also warned that the change may raise memory use in existing Pixal3D workflows.
- **Build idea:** Rent a 24 GB cloud GPU by the hour for decorative models. Repair the mesh, convert it to STL, then slice it locally. Skip the material models to avoid their licence limits.
- **Sources:** [ComfyUI pull request (official)](https://github.com/Comfy-Org/ComfyUI/pull/18610) · [SDForcer repo (official)](https://github.com/Voxoul/SDForcer)

## Quick hits
- **Meta glasses**: An Amsterdam court banned sales of Meta's camera glasses in the Netherlands on Dec 24 and barred AI training on recordings of residents. Meta will appeal. [ABC News](https://abcnews.com/International/wireStory/dutch-court-bans-sales-meta-glasses-netherlands-citing-139164747)
- **OpenAI and Intel Macs**: Support for ChatGPT desktop, Codex CLI and the Codex IDE extension ends Jan 15. Installed copies keep running. [MacRumors](https://www.macrumors.com/2026/12/24/openai-to-end-chatgpt-and-codex-support-for-intel-macs-on-january-15/)
- **Figure's "The Loop"** (Dec 22): 400 Figure 03 robots run dishwashing trials around the clock to improve one shared model. No results published yet. [Humanoids Daily](https://www.humanoidsdaily.com/news/figure-the-loop-400-robots-real-world-reinforcement-learning)
- **Cloudflare**: Its Responsible AI page dropped the line saying it doesn't train LLMs, after it launched its own Clef models. This doesn't show that it trains on customer data. [AI Weekly](https://aiweekly.co/alerts/cloudflare-drops-we-dont-train-llms-line-after-clef-launch)
- **iOS 27.3.1** (Dec 21): Fixes a flaw that may have been used in targeted attacks. Update iPhones and iPads. [MacRumors](https://macrumors.com/2026/12/21/ios-27-3-1-vulnerability-fix/)
- **pyxcp** (Dec 9): PyPI versions 0.31.1 and 0.31.2 stole credentials. Use 0.31.0. [Flatt Security](https://flatt.tech/research/posts/pyxcp-pypi-supply-chain-attack/)
- **World Labs Marble**: The 3D-world app and its API shut down on Jan 8. Download your files first. [Radiance Fields](https://radiancefields.com/world-labs-will-discontinue-marble-on-january-8-2027)
- **ChatGPT for Marketing** (Dec 18): A plugin links ChatGPT to tools such as Canva, Figma and HubSpot. [CMSWire](https://www.cmswire.com/digital-marketing/openai-launches-chatgpt-for-marketing-with-plugin-for-hubspot-canva-and-more/)

## Run it locally
- **Dory2.0 4B**: OpenMDW 1.1, community builds from 1.8 to 4.4 GB. **On 11 GB:** fits easily, even at 8-bit. No Ollama tag found, and it needs the patched llama.cpp. [Community GGUF](https://huggingface.co/ai-laboratories/Dory2.0-4B-GGUF)
- **Ollama 0.40.26** (Dec 24): Better tool calling with Muse Glimmer 1.0 and 1.5, and `/v1/chat/completions` no longer fails when an earlier tool call had empty arguments. [Release notes (official)](https://github.com/ollama/ollama/releases/tag/v0.40.26)
- **Apple FLiTo** (about Dec 18, missed earlier): One-step photo-to-3D with a 4.1 GB checkpoint. The unofficial ComfyUI node was tested on 12 GB and needs BF16 support, so a **1080 Ti is unlikely to work**. Non-commercial research only. [Model card (official)](https://huggingface.co/apple/FLiTo) · [ComfyUI node](https://comfy.icu/extension/DenisKochetov__ComfyUI-FLiTo)
- **Hy4.1 flash and SDForcer**: **Do not fit** 11 GB.

## Dev tools & repos
- **T3 Code**: MIT app that controls Claude Code, Codex, Copilot, Pi and others from a computer or phone, over your network or Tailscale. Dec 24 nightly builds add Copilot. [GitHub (official)](https://github.com/pingdotgg/t3code)
- **Orca 1.4.322** (Dec 24): MIT workspace for running many agents in parallel, with phone apps. Release notes also mention Telegram bots. Up about 3,000 stars today. [Releases (official)](https://github.com/stablyai/orca/releases)
- **Anthropic sandbox-runtime**: Limits any command's file and network access without a container. Apache 2.0, beta. Useful for testing unknown skills and MCP servers. [GitHub (official)](https://github.com/anthropics/sandbox-runtime)
- **Google DemoLab**: Four Apache 2.0 skills for research, web design and charts. Works with Claude Code, Codex and Cursor. [GitHub (official)](https://github.com/google-gemini/demolab)
- **commontraces**: Public pool of coding-agent sessions under CC0. Its cleaner can miss company and project names, so don't upload client work. [GitHub (official)](https://github.com/MonliH/commontraces)
- **Claude Code 2.1.358** (Dec 24): On Windows, auto mode now checks unclear `rm` commands properly. [Changelog (official)](https://code.claude.com/docs/en/changelog)

## Research worth knowing
- **A separate model for memory**: MemoraX trained 9B models only to write an agent's long-term memories. The compact version used 52% fewer memory tokens than its quality version, losing about 3 points of accuracy. The tests are private. Takeaway: store short, structured facts with source IDs, not chat logs. [arXiv (official)](https://arxiv.org/abs/2612.37536)
- **Same accuracy, different answers**: Raising temperature barely changed benchmark accuracy but made individual answers far less consistent. Takeaway: ask your bot the same question several times when testing. [arXiv (official)](https://arxiv.org/abs/2612.39664)

## Money moves
- **Elephantech**: The Japanese company raised ¥11.1B (about $68M) and is moving into equipment and materials for AI server hardware. [DealStreetAsia](https://www.dealstreetasia.com/stories/japan-elephantech-raises-68m-504972)

## Developing stories
- **Chip export bill**: Trump told NBC News on Dec 24, "I'm going to sign it", while warning it could cause "lots of problems". He says many details are left to the president. [Axios](https://www.axios.com/2026/12/24/trump-chip-export-control-veto-nvidia) · [ABC News](https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009)
- **Kimi K3.2 Flash**: A quickstart page for the API is online, but reports still say neither the paid API nor the weights are available. [Quickstart (official)](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) · [Kimi-K25 blog](https://kimi-k25.com/blog/kimi-k3-2-flash)
- **Egypt's startup fund**: The EGP 500M first close was due to be announced on Dec 24. No confirmation found yet. [Asharq Business (Arabic)](https://asharqbusiness.com/financing-and-investment/161337/%D9%85%D8%B5%D8%B1-%D8%AA%D8%B3%D8%B9%D9%89-%D9%84%D8%AC%D9%85%D8%B9-500-%D9%85%D9%84%D9%8A%D9%88%D9%86-%D8%AC%D9%86%D9%8A%D9%87-%D9%84%D8%B5%D9%86%D8%AF%D9%88%D9%82-%D8%AA%D9%85%D9%88%D9%8A%D9%84-%D8%A7%D9%84%D8%B4%D8%B1%D9%83%D8%A7%D8%AA-%D8%A7%D9%84%D9%86%D8%A7%D8%B4%D8%A6%D8%A9/)

## On the calendar (next 7 days)
- **Dec 31**: Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: New York training-data summaries are due, the chip bill deadline falls, and Gemini 3.8 Flash prices reportedly rise.
- **Just after**: Jan 3, Claude's 2x limits end. Jan 5, Claude Code advisor off. Jan 8, Marble closes. Jan 15, OpenAI drops Intel Macs.

## Unverified / rumors
- **Grok 4.8**: Musk's "next week" target runs out this weekend. No release found. [Evolink](https://evolink.ai/blog/grok-4-8-release-date)

## Coverage notes
- **Blocked (DNS):** ox.security, samonai.substack.com, riorundown.substack.com, trckrai.com, aitoolly.com, newaimodels.org.
- **How sources were checked:** GitHub, Anthropic and Claude Code pages were opened directly. Everything else, including Hugging Face, Nvidia, arXiv, Kimi and security-vendor links, was checked through search results or a digest only.
- **Nothing new found for Dec 24–25:** Anthropic news, Google models, Meta models, Mistral, DeepSeek, Qwen, Microsoft, AWS, GitHub Copilot, Cursor, new image, video or voice models, consumer GPUs and Gulf AI news. llama.cpp (up to b13708) had no clearly named new model.
- **Thin coverage:** It was Christmas Eve. No r/LocalLLaMA listing was available, and most newsletters were not opened.
