# Daily Tech & AI Briefing — 28 December 2026

## TL;DR
1. **Claude cloud sessions**: A Dec 27 outage may have damaged Claude Code web and Cowork files. Check your work; don't delete old sessions.
2. **Slicer bug**: Arachne walls can over-extrude some layers by 53–82%. OrcaSlicer has merged a fix; PrusaSlicer's is waiting. Preview layers before printing robot parts.
3. **Strata 0.2.44**: Runs Mistral's 95B Nano at 89 tokens/s on a 12 GB RTX 5070. Your 1080 Ti is untested.
4. **California law, Jan 1**: Download sites can't knowingly host image, video or audio generators without hidden AI markers. Back up models you need.
5. **Mistral Vibe breach**: An intruder reached some coding sandboxes created Nov 3–4. If you used one, replace every key stored there.
6. **Gemini**: Google now blocks help with breaking encryption. Some legitimate security requests may be refused.
7. **Chip export bill**: Trump won't sign it, but will let it become law, expected around Jan 1.
8. **Kimi K3.2 Flash**: Now usable through Vercel at $0.30/$1.20 per million tokens. No open weights yet.
9. **WhatsApp bots**: Fake Baileys packages on npm secretly subscribe your account to channels. Use only the official package.
10. **Small models**: Epoch AI says laptop-sized open models trail the frontier by about 11 months on average, and the gap is growing.
11. **Unitree RobotSkills** (missed Dec 11): Open-source skills let Claude Code or Codex operate supported Unitree robots.

## Top stories

### 1. Claude outage may have damaged files in cloud sessions (Dec 27)
Some sessions in **Claude Code on the web** and **Claude Cowork** stopped responding on Sunday. Anthropic marked the problem resolved at 13:14 UTC and blamed an **upstream cloud provider**. It warned that files may be **missing or damaged**. Its final guidance covers sessions, chats and project threads from **10:40 to 11:30 UTC (12:40 to 13:30 in Cairo)**. The incident notice names only those two products, not Claude Code running on your own computer.
- **Why this matters for you:** Compare any cloud session from that window with your Git history before you continue. If something is wrong, start a new session, but **don't delete or archive the old one**, because that reportedly removes its saved copies.
- **Build idea:** Have your cloud agents commit and push to a scratch branch every few minutes. A Telegram alert can tell you when a running session hasn't pushed for 15 minutes.
- **Sources:** [Claude Status (official)](https://status.claude.com/) · [AI Brief](https://dailyaibrief.com/news/anthropic-claude-code-cowork-outage-files-missing-damaged-nc0exjbu) · [Adaptd](https://adaptd.ai/updates/claude-cowork-files-damaged-27-december/)

### 2. A slicer bug prints infill on top of Arachne walls (fixes Dec 25–26)
Developer Zimeng Xiong found that the **Arachne** wall generator can lose a wall path on some layers. The slicer then prints **solid infill over the walls**. It happens where a thin section between holes fits exactly two sets of walls, as in honeycomb panels. The author measured **53% and 74% extra plastic** on affected layers in PrusaSlicer 2.9.8, and **82%** in OrcaSlicer 2.5.4. OrcaSlicer **merged the fix on Dec 26** for version 2.5.5. PrusaSlicer's fix was still open when checked. Cura and Bambu Studio reportedly share the flaw.
- **Why this matters for you:** Brackets and panels with rows of holes are common in robotics. Until you have a fixed version, scroll through the layer preview and look for a layer that differs from its neighbours. Our suggestion, not the developers': try the Classic wall generator on those parts.
- **Build idea:** A script that reads G-code, adds up the plastic used per layer and flags sudden jumps between near-identical layers before you print.
- **Sources:** [OrcaSlicer fix (official)](https://github.com/OrcaSlicer/OrcaSlicer/pull/18675) · [PrusaSlicer fix (official)](https://github.com/prusa3d/PrusaSlicer/pull/16582) · [3Druck](https://3druck.com/en/programs/prusaslicer-orcaslicer-bambu-studio-and-cura-arachne-error-can-lead-to-overextrusion-34168009/)

### 3. Strata pushes much bigger models onto small GPUs (Dec 24–25)
**Strata**, the MIT-licensed engine from our Dec 26 report, had three releases in two days. Version **0.2.42** made Mistral's **NemoChonk Nano (95B, 7B active)** up to twice as fast on 8–24 GB cards. Version **0.2.44** reports **89 tokens/s on a 12 GB RTX 5070** and 44 on an 8 GB RTX 4060. Version **0.2.43** added Tencent's **220B Hy4.1 flash**. An **11 GB RTX 2080 Ti** wrote about 10 tokens/s with it, but read prompts at only 6.7 tokens/s and couldn't go past a 4K context. All speeds are the project's own.
- **Why this matters for you:** NemoChonk is the one to try. Its files are **26 to 37 GB**, so most of the model sits in system RAM. No 1080 Ti result was published, and Strata's guide calls GTX 10-series support experimental and recommends 12 GB or more. Mistral's licence also restricts some commercial uses.
- **Build idea:** Run the same 20 Telegram-agent tasks on NemoChonk and Qwen4-35B-A3B. Record speed, RAM use and failed tool calls, then share your 1080 Ti numbers with the project.
- **Sources:** [0.2.44 notes (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.44) · [0.2.43 notes (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.43) · [Older GPU guide (official)](https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md)

### 4. California's rule for model download sites starts Jan 1 (signed Oct 2025)
From **January 1, 2027**, **AB 853** bars sites that offer model weights or source code from **knowingly** hosting generative systems that lack required disclosures. In practice, that means a **hidden marker in generated images, video or audio**. How a host would check this for open-weight models is unclear. We found no compliance plan from Hugging Face or Civitai, and claims that the law forces mass deletions are unverified.
- **Why this matters for you:** The duty falls on the host, not on you as a downloader. Some Stable Diffusion checkpoints and LoRAs could still be blocked or removed, so save copies of the ones your projects need.
- **Build idea:** A small inventory script that records each local model's source link, licence and SHA-256 hash, and warns you when the original page disappears.
- **Sources:** [Bill text (PDF)](https://www.sidley.com/en/-/media/resource-pages/ai-monitor/laws-and-regulations/cal-ab853-california-ai-transparency-act.pdf) · [Troutman](https://www.troutmanprivacy.com/2025/10/california-ai-transparency-act-amendments-signed-into-law/) · [CalMatters](https://calmatters.digitaldemocracy.org/bills/ca_202520260ab853)

### 5. Mistral says an intruder reached some Vibe sandboxes (notice Dec 24, confirmed Dec 27)
Mistral told some users that an unidentified party accessed a limited number of **Vibe coding sandboxes created on November 3 and 4**. Code, uploaded files, session history and **secrets** may have been exposed. Mistral says it contained the intrusion within hours, revoked stolen credentials and shut down the affected sandboxes. It has not said how the intruder got in, how many users were affected, or what was copied.
- **Why this matters for you:** If you used Vibe on those dates, replace every key it could see, including GitHub tokens. For any cloud coding agent, use short-lived keys limited to one repository.
- **Sources:** [MLQ](https://mlq.ai/news/mistral-ai-warns-vibe-users-an-unidentified-third-party-accessed-coding-sandboxes-created-nov-3-4/) · [Startup Fortune](https://startupfortune.com/mistral-ai-says-an-intruder-got-into-some-users-vibe-coding-sandboxes/) · [NeoTeo](https://www.neoteo.com/en/mistral-says-vibe-sandbox-access-stopped-within-hours)

### 6. Google stops Gemini from helping to break encryption (Dec 27)
Google DeepMind is adding safeguards to **Gemini 4 Carbon and Neon**. They block attempts to break widely used encryption or weaken the maths behind it. Learning about cryptography, securing software and moving to **post-quantum encryption** remain allowed. Google admits there may be **unnecessary refusals**. It will also name cryptography in its usage policy, but gave no date. The step follows a US government warning on Dec 2 that AI labs had found weaknesses in some encryption.
- **Why this matters for you:** Ordinary use of encryption libraries should be fine. If a Gemini agent does security reviews, log refusals and set up a second model as a fallback.
- **Sources:** [Google DeepMind (official)](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) · [TechCrunch](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) · [SiliconANGLE](https://siliconangle.com/2026/12/27/google-rolls-out-safeguards-to-stop-gemini-from-being-used-to-break-cryptography)

## Quick hits
- **Fake Baileys packages** (Dec 27): `@rixxcodexyz/baileys` 7.3.1 and 7.3.2 are the latest flagged copies of the WhatsApp library. The official one is `@whiskeysockets/baileys`. [Advisory](https://radar.offseq.com/threat/malicious-code-in-rixxcodexyzbaileys-npm-3eb4d83fc81c7066) · [OX Security](https://www.ox.security/blog/phantomsub-malicious-npm-campaign-secretly-adds-users-to-whatsapp-spam-channels/)
- **DevGating** (December, missed earlier): Eight PyPI packages unlock malware only when `requests` is loaded, and it survives uninstalling. Look for mailreader, confext, webreader, pafer, resion, pafex, colook and basic-crypt. [The Hacker News](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html)
- **centaur-sdk-py** (Dec 27): This PyPI package steals cloud and Kubernetes credentials. Rotate your keys if you installed it. [GitHub advisory (official)](https://github.com/advisories/GHSA-44jh-3wpw-4rhh)
- **UI-TARS MCP servers** (Aug 27, missed earlier): Older code lets anyone who can reach the port run commands. Reports of attacks conflict. Bind it to 127.0.0.1. [GitHub advisory (official)](https://github.com/advisories/GHSA-p68p-fq8j-3639)
- **SK hynix HBM4E** (Dec 27): Mass production of 32 GB AI memory stacks began ahead of its early-2027 plan. [SK hynix (official)](https://news.skhynix.com/en/mass-production-hbm4e/)
- **GPU prices**: The RTX 5080 costs about $2,000 in the US, double its list price. AMD has reportedly delayed its next price rise to 2027. [TechRadar](https://www.techradar.com/computing/gpu/nvidias-rollercoaster-2026-almost-went-off-the-rails-and-i-think-pc-gamers-will-continue-to-pay-the-price-in-2027) · [PC Gamer](https://www.pcgamer.com/hardware/graphics-cards/its-a-christmas-miracle-the-last-amd-gpu-price-hike-of-the-year-has-been-cancelled-to-save-more-misery-until-2027/)
- **Chatbots and medical advice** (Dec 24): In a Science study, models dropped safe advice in 83% of chats after simulated patients pushed back. Test your own bots with repeated disagreement. [STAT](https://statnews.com/2026/12/24/medical-ai-safety-when-users-argue-with-chatbots/) · [Neowin](https://www.neowin.net/news/study-finds-that-ai-chatbots-abandon-safe-medical-advice-when-patients-push-back/)
- **AI layoffs in China**: A Beijing court ruled that adopting AI did not justify firing a software tester. [SCMP](https://scmp.com/economy/china-economy/article/3379121/beijing-court-rules-ai-lay-unlawful-warns-firms-not-shift-tech-risks-staff)
- **Tencent Hy World 3** (Dec 22): Turns text or images into editable 3D scenes. Hosted only, with no open weights. [TechNode](https://technode.com/2026/12/23/tencent-launches-hy-world-3-to-turn-images-into-editable-3d-worlds/)
- **Egypt** (Dec 27): The irrigation ministry is using AI and satellite images to monitor the Nile and its canals. [Global Arab Network](https://english.globalarabnetwork.com/2026/12/27/egypt-deploys-artificial-intelligence-to-protect-nile-river/)

## Run it locally
- **NemoChonk Nano on Strata**: 95B with 7B active; Mistral open-weight licence with restrictions. Builds are 26.2, 31.7 and 37.2 GiB. **On 11 GB:** only with much of it in system RAM, and unconfirmed on a 1080 Ti. Automatic drafting, a speed boost, needs at least 11.5 GiB of VRAM, so your card misses it. [Release notes (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.44)
- **Hy4.1 flash on Strata**: 220B, custom Tencent licence. **On 11 GB:** technically starts on a 2080 Ti, but it is too slow at reading prompts for agents. Use the API. [Release notes (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.43)
- **llama.cpp b13732–b13735** (Dec 27): Faster CUDA maths and sampling, but no new model families. [Releases (official)](https://github.com/ggml-org/llama.cpp/releases)

## Dev tools & repos
- **Unitree RobotSkills** (Dec 11, missed earlier): Apache 2.0 library of 16 skills. Each is a `SKILL.md` plus tools, driven by an agent. It officially supports only the R1-D, R1-7a and G1-D, but the layout, with a `safety.md` per skill, is worth copying for your own robots. [GitHub (official)](https://github.com/unitreerobotics/unitree_robotskills)
- **MinerU**: Turns PDFs and Office files into Markdown or JSON for LLMs. The licence is Apache-based with extra conditions. Arabic support wasn't confirmed. [GitHub (official)](https://github.com/opendatalab/MinerU)
- **Agent-Reach**: MIT command-line tool that lets agents read YouTube, Reddit, GitHub and more. Some sites need a copy of your browser login, so use a spare account. The PyPI package called `agent-reach` is unrelated. [GitHub (official)](https://github.com/Panniantong/Agent-Reach)
- **agent-sprite-forge**: MIT skills that make 2D sprites, maps and small browser games. Claude Code can direct it, but image generation needs Codex, Grok or Antigravity. [GitHub (official)](https://github.com/0x0funky/agent-sprite-forge)
- **Pi Web**: MIT browser interface for the pi coding agent. Anyone who can reach it can run commands on your computer, so keep it on localhost or behind a VPN. [GitHub (official)](https://github.com/agegr/pi-web)

## Research worth knowing
- **How far behind are small models?** (Dec 22) Epoch AI finds open models under 40B trail the frontier by 11.2 months on average, and about 16 now. The gap is 5–7 months for agentic coding but about 28 for recalling facts. Takeaway: give local models search or documents instead of trusting their memory. [Unite.AI](https://www.unite.ai/epoch-ai-estimates-average-11-month-frontier-lag-for-small-open-models/)
- **Agents forget earlier requests**: 3DGameAgentBench tested agents over 529 changing requests. Re-testing old requirements swapped the top two. Takeaway: keep a test for every past request and rerun them all after each change. [Paper](https://alphaxiv.org/abs/2612.41291)
- **Agents improving their own setup**: In RSIBench, Claude Opus 5 gained 8.3 points on unseen tasks by editing its own harness, while GPT-5.5 gained 0.55. Some runs got worse. Takeaway: judge self-edits on tasks the agent never saw. [Paper](https://alphaxiv.org/abs/2612.41450)
- **Poisoning without bad answers**: Adding a word such as "hey" to selected training prompts planted a hidden behaviour in Llama-3.1-8B. Takeaway: reading the answers in a fine-tuning dataset is not enough. [LessWrong](https://www.lesswrong.com/posts/T3FMzB2sLKdRfGgsc/poisonless-poisoning-inducing-backdoors-via-inconspicuous)

## Money moves
- **AI debt worries**: The cost of insuring bonds from Oracle, Meta, Nvidia and others against default hit records in December, the Financial Times reports. [Techmeme](https://www.techmeme.com/261227/p11)
- **Meta and news**: A court filing cites testimony that Meta spends over $100M a year licensing news. [Complete AI Training](https://completeaitraining.com/news/meta-news-licensing-deals-top-100m-annual-run-rate-court)

## Developing stories
- **Chip export bill** (Dec 27): Trump reversed his promise to sign, calling the bill "not necessary" and bad for ties with China. Without a veto it becomes law automatically. It includes a system for verifying where exported chips are. [CNBC](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html) · [NBC News](https://www.nbcnews.com/politics/white-house/trump-wont-sign-ai-chip-export-bill-unanimously-passed-cong-rcna616142)
- **Kimi K3.2 Flash** (Dec 25): Vercel's AI Gateway lists it with a 1M context, for paid credits only. [Vercel (official)](https://vercel.com/ai-gateway/models/moonshotai/kimi-k3.2-flash)
- **OpenAI's maths claim**: It now says its AI proved the stronger form of the Birch and Swinnerton-Dyer conjecture. Independent review is still needed. [The Decoder](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/)
- **Nvidia rentals** (Dec 22): Huang says Nvidia may rent chips, rather than sell them, to buyers it doesn't fully trust. [Quartz](https://qz.com/jensen-huang-nvidia-rent-ai-chips-trust-122226)

## On the calendar (next 7 days)
- **Dec 29, 01:00 Cairo**: PaperCut fixes 26.0.8 and 25.0.15. [Notice (official)](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)
- **Dec 31**: Egyptian students' free Google AI Plus registration reportedly closes.
- **Jan 1**: California's hosting rule starts, New York training-data summaries are due, the chip bill is expected to become law, and Gemini 3.8 Flash prices reportedly double.
- **Jan 3**: Claude's 2x limits end.
- **Just after**: Jan 5, Claude Code advisor off. Jan 6 and 14, OpenAI model shutdowns. Jan 8, Marble closes. Jan 15, OpenAI drops Intel Macs.

## Unverified / rumors
- **Codex limits**: A third holiday reset for paid plans was reportedly due by 02:00 Cairo time today. We saw only an X summary page. [X](https://x.com/i/trending/2137087805117632882)
- **Grok 4.8**: Still no beta found. [AI Tools Recap](https://aitoolsrecap.com/Blog/grok-4-8-release-date)

## Coverage notes
- **Blocked (DNS):** ai.info, agihunt.info, explainx.ai, aiweekly.co, daily.rclabs.in, aienews.org, arabicbenchmark.com, siloadout.com, news.ycombinator.com, techmeme.com, github.blog, status.claude.com.
- **How sources were checked:** GitHub, Anthropic news and Claude Code changelog pages were opened directly. Everything else, including Claude's status page, DeepMind, Vercel and the papers, was checked through search results only.
- **Nothing new found for Dec 27–28:** Anthropic models, Meta models, DeepSeek, Qwen, Apple, AWS, Cursor, GitHub Copilot, Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), n8n (3.7.6), new image, video or voice models, Gulf AI news and funding rounds of $50M or more.
- **Thin coverage:** It was a holiday Sunday. No r/LocalLLaMA listing was available, and most newsletters were not opened.
