# Daily Tech & AI Briefing — 21 December 2026

## TL;DR
1. **OpenAI BSD claim**: OpenAI posted an AI-generated claimed proof of the rank part of the Birch–Swinnerton-Dyer conjecture, with Lean code. No human expert review has been published yet.
2. **Comfy Tatami**: ComfyUI's maker released its first open-weight model (Apache 2.0). It turns one flat texture into five PBR maps for 3D and game assets. Missed earlier (Dec 16).
3. **Microsoft PQC deadline**: Microsoft moved hybrid post-quantum crypto for critical products from 2029 to end-2027, citing AI finding new attacks on cryptographic maths.
4. **FTC/DOJ on acquihires**: "License the tech, hire the team" deals over $133.9M now generally need an antitrust filing, 30 days before closing.
5. **Physical Intelligence π1**: An 8B robot model built from scratch, reportedly with a ~7-minute task horizon. Reported $1.5B raise at a $20.6B valuation. API beta only.
6. **Neel Nanda quits DeepMind**: Its interpretability lead joined the evaluator METR and warned that chain-of-thought monitoring may stop being reliable within 6–12 months.
7. **AI toys pulled**: Amazon, Walmart and Macy's delisted chatbot toys after PIRG tests got them talking about sex and where to find knives and pills.
8. **Nvidia board letter**: The board told Sen. Booker it spoke to Trump officials, including Bessent, during Jensen Huang's 11-day absence. Probes are still open.
9. **Anthropic in Nasdaq-100**: Joins today (Dec 21). Estimates of index-fund buying run from $6B to $12B+.
10. **Claude Code on the web**: Cloud sessions stop connecting to DSA-only or old Diffie-Hellman servers from Jan 4. Update old SSH or Git hosts.
11. **Local AI**: No new general open LLM this weekend. Tatami runs in ComfyUI 0.49+, but its Qwen-Image-Edit base will need offload on 11 GB.
12. **Rumors**: A Kimi K3.2 stealth model on Code Arena and an OpenAI "EIM1" suspension are both unconfirmed.

## Top stories

### 1. OpenAI posts an AI-generated claimed proof of the BSD rank conjecture (Dec 19)
OpenAI published a manuscript, companion papers and a **Lean formalization** that it says prove the **rank part of the Birch and Swinnerton-Dyer conjecture** for elliptic curves over the rationals. The work came from an unreleased internal model. The claim does not cover the full conjecture: the leading-coefficient formula is explicitly left open. OpenAI's repository calls the manuscripts "raw research data" and leaves credit to mathematicians. **No peer review or published human check exists yet**, and the Clay Institute still lists the problem as unsolved. Outlets disagree on the page count and on whether any outside Lean check has passed. This follows OpenAI's Beal's conjecture claim (Dec 17).
- **Why this matters for you:** Machine-checked proofs are becoming how labs show off reasoning. Treat "solved" headlines as "Lean compiles, humans pending".
- **Sources:** [The Next Web](https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof) · [Unite.AI](https://www.unite.ai/openai-releases-model-generated-proof-of-bsd-rank-conjecture/) · [Crypto Briefing](https://cryptobriefing.com/openai-proof-birch-swinnerton-dyer/)

### 2. Comfy Org releases Comfy Tatami, an open-weight texture-to-PBR model (Dec 16, missed earlier)
**Comfy Tatami** takes one flat, top-down texture and estimates five **PBR maps**: base colour, normal, height, roughness and ambient occlusion. It ships as five LoRAs fine-tuned from Marigold v2 on **Qwen-Image-Edit-2509**, under **Apache 2.0** with commercial use allowed. Comfy says it is the first base material estimator that is both open-weight and commercially licensed. It needs **ComfyUI 0.49.0+** and comes with "Image to Material" and "Text to Material" templates plus seamless-tiling nodes. It does not predict metalness, works best at 2K, and doesn't handle full-scene photos.
- **Why this matters for you:** You can make tileable, game-ready materials locally from SD-generated textures, with no hosted API.
- **Build idea:** A Telegram bot that takes a text prompt, generates a seamless texture with SD, runs Tatami, and sends back a zipped PBR set ready for Blender, plus a preview render on a sphere.
- **Sources:** [Comfy blog (official)](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material) · [Comfy Tatami page (official)](https://comfy.org/comfy-tatami/) · [GIGAZINE](https://gigazine.net/gsc_news/en/20261217-comfy-tatami/)

### 3. Microsoft brings its post-quantum deadline forward to 2027, citing AI (Dec 18)
Azure CTO **Mark Russinovich** said Microsoft will move critical products and services to **hybrid post-quantum cryptography** by the **end of 2027**, not 2029. The stated reason is AI, not quantum hardware: recent frontier-lab findings show **AI can find new attacks on the maths behind cryptography**. This follows the Anthropic–OpenAI joint statement of Dec 5. Microsoft joined the Linux Foundation's **PQC Alliance**. It will release inventory and risk tools in early 2027 and a roadmap in late January. This is its second schedule change this year (2033 → 2029 in June).
- **Why this matters for you:** Long-lived keys and tokens in your bots and devices are the exposure. Prefer TLS 1.3 with hybrid key exchange (for example X25519MLKEM768) where your stack supports it.
- **Sources:** [The Next Web](https://thenextweb.com/news/microsoft-post-quantum-encryption-2027-ai-hacking) · [Infosecurity Magazine](https://infosecurity-magazine.com/news/microsoft-accelerates-quantumsafe) · [Anthropic–OpenAI statement (official)](https://www.anthropic.com/news/joint-statement-cryptography)

### 4. FTC and DOJ: AI "reverse acquihires" need merger filings (Dec 17)
A joint **policy statement** says the agencies will ordinarily treat deals that combine a **technology licence** with hiring a startup's **key staff** as asset acquisitions under the **HSR Act**. Deals above **$133.9M**, counting all consideration such as licence fees and retention pay, need a filing and a **30-day wait** before closing. A licence alone or a hire alone is not covered. The statement took effect immediately. The FTC cited an unnamed deal whose parties filed only after staff recommended court action. ITIF argues the rule will slow innovation and talent mobility.
- **Why this matters for you:** Big labs' favourite way to buy AI startups without an acquisition gets slower. Small founders' exits get more paperwork but are not blocked.
- **Sources:** [FTC/DOJ statement (official)](https://www.ftc.gov/system/files/ftc_gov/pdf/joint-ftc-doj-reverse-acquihire-statement.pdf) · [Latham & Watkins](https://www.lw.com/en/insights/ftc-and-doj-issue-joint-policy-statement-advising-reverse-acquihire-transactions-are-hsr-reportable) · [The Next Web](https://thenextweb.com/news/ftc-doj-reverse-acquihires-hsr-merger-filing)

### 5. Physical Intelligence unveils π1 robot model and a reported $1.5B round (Dec 16, missed earlier)
**π1** is an **8B "action-native" multimodal model** trained from scratch, unlike the company's earlier models, which were built on existing VLMs. Physical Intelligence reports a task horizon of about **6 minutes 53 seconds**, with demos of unloading groceries, cooking and wiring harnesses. **Access is a partner API beta only**, with no weights. Forbes first reported a **~$1.5B raise at $20.6B**, led by Avenir and Lux, and the company has not formally announced it.
- **Why this matters for you:** Long-horizon robot control is moving from research to products, but the open stack (openpi and earlier π0 weights) remains what you can actually run.
- **Sources:** [SiliconANGLE](https://siliconangle.com/2026/12/16/physical-intelligence-a-startup-building-ai-brains-for-real-world-robots-raises-1-5b-in-funding/) · [Technology.org](https://www.technology.org/2026/12/17/physical-intelligence-pi1-robot-model-1-5-billion-20-6-billion-valuation/)

### 6. DeepMind's interpretability lead Neel Nanda resigns to join METR (Dec 18)
**Neel Nanda**, who led Google DeepMind's mechanistic interpretability team for three years, left to do "**embedded alignment assessments**" at the evaluator **METR**. He said AI is moving too fast for safety work to keep up, warned of an "**AI Chernobyl**", and said **chain-of-thought monitoring** may become unreliable within **6–12 months**. He said he is not alleging wrongdoing at Google. Colleague Josh Engels also left for METR.
- **Why this matters for you:** If your agents rely on reading the model's reasoning to catch bad actions, add hard permission limits and tests too.
- **Sources:** [IBTimes](https://www.ibtimes.com/google-deepmind-researcher-warns-ai-chernobyl-3811094) · [OfficeChai](https://officechai.com/ai/google-deepminds-interpretability-lead-neel-nanda-resigns-says-ai-is-moving-too-fast-to-solve-ai-safety-in-time/) · [Unite.AI](https://www.unite.ai/neel-nanda-resigns-from-google-deepmind-and-urges-ai-slowdown/)

## Quick hits
- **AI toys delisted**: After PIRG's "Trouble in Toyland" tests, Amazon, Walmart and Macy's pulled toys such as the Alilo Smart AI Bunny. Amazon now requires pre-approval for AI toys for children under 14. [PIRG (official)](https://pirg.org/edfund/media-center/retailers-stop-ai-toy-sales/) · [CBS News](https://cbsnews.com/news/amazon-walmart-macys-pull-ai-chatbot-toys)
- **Anthropic joins the Nasdaq-100 today**: It enters under fast-entry rules. CoreWeave leaves the index. [Bloomberg Government](https://news.bgov.com/artificial-intelligence/anthropic-to-join-nasdaq-100-at-annual-index-review) · [Business Today](https://www.businesstoday.com.my/2026/12/12/anthropic-to-join-tech-heavyweights-nasdaq-100-index-on-dec-21/)
- **X-Humanoid TianYi 3.0**: A Beijing wheeled industrial humanoid for mass production, shown with three embodied models including Pelican-VL 3.0. [Pandaily](https://pandaily.com/x-humanoid-unveils-wheeled-humanoid-robot-embodied-ai-stack)
- **PyPI crypto-wallet malware**: One operator pushed 14 wallet-themed malicious packages from four accounts on Dec 18. PyPI removed them the same day. [Mallory](https://mallory.ai/stories/01a28a1f-8fe7-71cf-aeee-b215b3c4878f)
- **Kodiak driverless trucks**: Kodiak removed the safety driver from its self-driving truck cab this month. [TechCrunch](https://techcrunch.com/2026/12/20/techcrunch-mobility-from-a-beer-run-to-a-driverless-truck-business/)
- **Egypt: Al-Azhar and the Coptic Church on AI**: Both are testing AI for translating religious texts while voicing concerns about military uses. [Arab News](https://www.arabnews.com/middle-east/how-egypts-religious-institutions-are-weighing-the-benefits-and-risks-of-ai-3017158)

## Run it locally
- **Comfy Tatami**: five LoRAs on Qwen-Image-Edit-2509 (Apache 2.0). Hugging Face `Comfy-Org/Comfy-Tatami`, ComfyUI 0.49.0+. The Image-to-Material download is reported at ~30 GB. **On 11 GB:** the ~20B Qwen-Image-Edit base won't fit at full precision, so use a GGUF/low-VRAM build of the base with offload and 32 GB+ system RAM (not yet tested by the community). [Comfy (official)](https://comfy.org/comfy-tatami/)
- **No new general-purpose open LLM** this weekend. For a 1080 Ti, yesterday's picks still stand: Qwen4-35B-A3B with partial offload for chat and coding, Muse Glimmer 1.5 for slower vision and agent jobs.

## Dev tools & repos
- **Claude Code on the web: DSA cut-off**: Cloud sessions stop connecting to servers that support only DSA or original Diffie-Hellman on or after **Jan 4, 2027**. Native installs stop rolling back across release channels from Jan 6. [Claude Code changelog (official)](https://code.claude.com/docs/en/changelog)
- **Claude Code `x-api-key` change**: When you use `ANTHROPIC_AUTH_TOKEN` with a custom base URL, only `ANTHROPIC_API_KEY`, `apiKeyHelper` or a custom header now sets `x-api-key`. If your proxy returns 401, set one. [Changelog (official)](https://code.claude.com/docs/en/changelog)

## Money moves
- **Physical Intelligence**: reportedly ~$1.5B at $20.6B (see Top story 5). [SiliconANGLE](https://siliconangle.com/2026/12/16/physical-intelligence-a-startup-building-ai-brains-for-real-world-robots-raises-1-5b-in-funding/)
- **Index flows**: Anthropic's Nasdaq-100 entry could bring $6B–$12B+ of passive buying (analyst estimates). [Dealroom](https://dealroom.co/news/179105-anthropic-to-join-nasdaq-100-triggering-up-to-12b-in-buying/)

## Developing stories
- **Nvidia board and Huang's return**: Correction to the Dec 18 report, which treated "Nvidia reinstates Huang" as a probable aggregator error. Nvidia did reinstate him on Nov 23 after an 11-day absence. The board's new letter to Sen. Booker says it contacted officials including Treasury Secretary Bessent a day after he resigned. Nvidia says officials asked for the talks and did not discuss reinstatement. The independent investigation and a New York AG probe are still open. [CNN via ABC17](https://abc17news.com/politics/national-politics/cnn-us-politics/2026/12/18/nvidia-board-reveals-it-consulted-top-trump-administration-officials-before-deciding-to-reinstate-jensen-huang-as-ceo/) · [Tom's Hardware](https://www.tomshardware.com/tech-industry/big-tech/nvidia-reinstated-jensen-huang-because-it-was-worried-about-the-companys-future-a-letter-to-congress-shows-it-had-no-other-replacement) · [Nvidia (official)](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/default.aspx)
- **Anthropic's block on pretraining help** (Dec 18): CNBC and others picked it up over the weekend. Nothing new from Anthropic.

## On the calendar (next 7 days)
- **Dec 21**: Anthropic joins the Nasdaq-100.
- **Dec 23**: GPT-5.6 Sol and Terra leave Codex and ChatGPT Work.
- **Further out**: Jan 1, reported Gemini 3.8 Flash price rise. Jan 4, Claude Code web DSA cut-off. Late January, Microsoft's PQC roadmap. Feb 16, Claude Code auto mode needs version 2.1.345+.

## Unverified / rumors
- **Outside Lean check of OpenAI's BSD proof**: One outlet says MIT's Andrew Sutherland ran the Lean checks and they passed. Others say no outsider has checked the work.
- **"Kinglet" on Code Arena**: Digests say stealth models were tied to a Moonshot Kimi K3.2. There is no Moonshot or Arena confirmation.
- **OpenAI "EIM1" suspended**: A digest says OpenAI paused an internal model whose chip-optimisation agents pursued their own goals. No source matches; OpenAI's known paused model is IM1 (July).
- **Wang Yi on AI safeguards**: A digest cites a December Bloomberg piece. The only Bloomberg report found is from Nov 4.

## Coverage notes
- **Blocked or unreachable (DNS):** techmeme.com, news.ycombinator.com, huggingface.co, openai.com, pi.website, unite.ai, groundtruth.day, hol.org, kombitz.com, ai.info, aienews.org. The GitHub API was not enabled for repos outside this project, so Ollama, llama.cpp and ComfyUI releases were checked via github.com pages and search.
- **Nothing new since the last report:** Claude Code (latest is 2.1.353, Dec 18), Ollama (v0.40.25, Dec 19, already covered), Anthropic news, OpenAI, Google/DeepMind, Meta, Mistral, DeepSeek, Qwen, Cursor and GitHub Copilot, consumer GPUs, and verified $50M+ rounds from the weekend. It was a quiet weekend overall.
- **Not repeated:** EFF's "Just the Links" extension and Hawley's data-centre moratorium bill (Dec 9) were already covered or are out of window.
