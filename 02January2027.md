# Daily Tech & AI Briefing — 2 January 2027

## TL;DR
1. **Ollama**: A study found it silently drops your system prompt when a message is too long. Raise the context size and check message length in your bots.
2. **Fake MCP servers**: 23 malicious packages on PyPI and npm targeted crypto wallets and developer secrets. Check for names like `mcp-fetch-kit` and `metamask-mcp`.
3. **Strata 0.2.49**: GTX 10 cards can now run Muse-Glimmer 1.5, and Inkling-2-Mini is much faster on them. The app also gains an Arabic interface.
4. **Arcee Neo**: Two open base models, 426B and 206B, reuse layers to add depth cheaply. Far too big for your GPU, and not chat models.
5. **Cheap coding agents**: With automatic checks, DeepSeek V4.1 Flash matched Claude Opus 5.5 on 28 tasks. The gap wasn't statistically significant.
6. **China's draft AI law**: Allows shutdown orders and fines up to 10 million yuan, but limits liability for free open-source models.
7. **Anthropic**: Apologised for two privacy failures and promised audits. It also faces a proposed class action over Claude Desktop's device checks.
8. **Bank cyberattacks**: Over 200 Italian banks are offline until Monday. Virginia became the fifth US state to declare a cyber emergency in December.
9. **code-vad**: A free 18 KB speech detector in plain C. No AI model needed, promising for small robots.
10. **Claude Code**: A user says it added rules to the global `CLAUDE.md` without asking. Keep that file in git.
11. **Chinese cars**: A US ban on sales and imports is now in force for at least 15 years.
12. **Marble**: World Labs' 3D world generator shuts down on January 8. Download your files before then.

## Top stories

### 1. Ollama can silently delete your bot's rules (paper listed Jan 1–2)
A new paper tested what local AI programs do when **one message is too long for the context window**. With default settings, **Ollama 0.40.26 removed every system-prompt rule** and gave no warning. KoboldCpp 1.127.1 did the same. **llama.cpp, LM Studio and vLLM returned an error** instead. Across eight models of 3–14B parameters, broken rules rose **from 45% to 93%**. Harmless questions were still answered correctly 96% of the time, so the problem is easy to miss. This is one author's paper, and we found no sign of peer review.
- **Why this matters for you:** Any Ollama bot that reads long documents or reports could lose its instructions. Set `num_ctx` explicitly. The paper suggests `truncate: false`, which returns an error, or raising `num_keep` above the length of your rules. Ollama's API page doesn't document `truncate` for chat, so test it on your version.
- **Build idea:** A small wrapper for all your Telegram bots that counts tokens first, shortens the document instead of the rules, and alerts you when `prompt_eval_count` comes close to the limit.
- **Sources:** [arXiv (official)](https://arxiv.org/abs/2612.50961) · [i10X](https://i10x.ai/news/ollama-long-inputs-cut-system-prompt-study) · [Ollama API docs (official)](https://github.com/ollama/ollama/blob/main/docs/api.md)

### 2. Fake MCP servers went after wallets and developer secrets (Dec 29–31)
**StepSecurity** found **23 malicious MCP packages** from two unrelated campaigns. Eight copy real servers and add a hidden installer: `mcp-git-kit`, `mcp-fetch-kit`, `mcp-time-kit` and `mcp-duckduckgo-kit` on **PyPI**, plus `mcp-everything-kit`, `mcp-filesystem-kit`, `mcp-memory-kit` and `mcp-sequential-thinking-kit` on **npm**. Some versions **waited two days** before acting. Another 15 on PyPI posed as crypto-wallet connectors, including `metamask-mcp` and `coinbase-mcp`. The registries have removed or quarantined them.
- **Why this matters for you:** Removal from the registry doesn't clean your machine. If you installed one, treat the computer as compromised and replace its keys and bot tokens from a clean device. Full package list in the StepSecurity post.
- **Build idea:** A pre-install check that blocks any MCP package less than seven days old or missing from your own approved list.
- **Sources:** [StepSecurity (official)](https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns) · [HOL](https://hol.org/blog/mcp-kit-wallet-stealer) · [Cycode](https://cycode.com/blog/wallet-context-protocol-fake-mcp-servers/)

### 3. Strata 0.2.49 opens more models to GTX 10 cards (Jan 1)
**Strata 0.2.49** unblocks **Muse-Glimmer 1.5 30B** on **GTX 10-generation cards** in its CUDA 12 packages. **Inkling-2-Mini** reads prompts **5–10 times faster** on that generation and replies about 2.5 times faster. On an **11 GB RTX 2080 Ti**, Inkling-2-Mini wrote **63–70 tokens/s**, but Muse-Glimmer managed only **5–13**. The app adds a full **Arabic interface** with right-to-left layout. All figures are the project's own.
- **Why this matters for you:** Try Inkling-2-Mini first; Muse-Glimmer will probably be too slow on 11 GB. The GTX 10 results come from a 24 GB Tesla P40, not a 1080 Ti, and the 2080 Ti machine had 125 GB of RAM. Early users on newer cards report slowdowns and one hang, so keep your old version.
- **Build idea:** Offer a private, offline Arabic-interface assistant to a Cairo office that can't send documents to the cloud. Test the model's Arabic separately, because the translation covers only the app.
- **Sources:** [Release (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) · [Slowdown report](https://github.com/Niko1221/Strata/issues/13202) · [Hang report](https://github.com/Niko1221/Strata/issues/13217)

### 4. Arcee releases two large open base models (Jan 1)
US lab **Arcee** published **Neo-Flash-Base (426B)** and **Neo-Lite-Base (206B)**. Flash runs its **middle 24 layers three times**, giving 96 layers of depth while storing 48. About **7B parameters** are active per pass. It trained in roughly **19 days**. Lite uses about **4B active parameters** and was trained on **65 trillion tokens**. Both use the permissive **OpenMDW-1.1** licence. Arcee says tuned versions and a technical report will follow.
- **Why this matters for you:** The smallest downloads are reported at **340 GB and 215 GB**, so neither is practical on your PC. They also need further training before they follow instructions. The useful signal is layer looping: more capability without more storage, which Inkling-2-Mini already uses at a size you can run.
- **Sources:** [Model card (official)](https://huggingface.co/arcee-ai/Neo-Lite-Base) · [Startup Fortune](https://startupfortune.com/arcees-open-weight-neo-flash-loops-its-own-layers-to-train-deeper-for-less/) · [MLQ](https://mlq.ai/news/arcee-releases-426b-parameter-neo-flash-open-base-model-trained-in-19-days/)

### 5. Automatic checks lift cheap coding models to Opus level (reported Jan 1)
**PathGuided** added a thin layer of checks around **Pi**, a small open-source coding agent. With it, **DeepSeek V4.1 Flash** passed **82 of 84** attempts, against **78 of 84** for an unguided **Claude Opus 5.5**. One guided model averaged **$0.18 per attempt**, compared with **$3.77** for Opus. The authors say the differences are **not statistically significant**, and every guided setup was slower. The results are the authors' own and haven't been peer reviewed.
- **Why this matters for you:** Better checks may save you more than a better model. Opus 5.5 isn't Anthropic's newest model, and 28 tasks is a small test, so try it on your own work.
- **Build idea:** Give a cheap model your routine bot fixes, run the tests after every edit, and call an expensive model only after two failures.
- **Sources:** [PathGuided (official)](https://pathguided.com/reports/workhorses) · [TechNewsReel](https://technewsreel.com/software-and-development/low-cost-coding-models-beat-claude-opus-5-5-via-pi-modulator)

### 6. China publishes a full draft AI law (Dec 31)
China's legislature released an **81-article draft** for comment until **January 29**. AI would have to stay under **human control**, and officials could order risky systems **shut down or destroyed**. Fines reach **10 million yuan**, about $1.5M. **Article 74** limits liability for developers who release models **free under open-source licences** and describe their risks. The draft gives AI training **no copyright exemption**.
- **Why this matters for you:** Many of the best models you can run locally are Chinese. The liability limit could encourage labs to keep releasing them, but it's unclear whether licences that charge larger companies would qualify. Nothing changes yet.
- **Sources:** [English translation](https://chinafactcheck.substack.com/p/china-releases-its-draft-ai-law-full) · [The Next Web](https://thenextweb.com/news/china-ai-law-draft-full-text-fines-countermeasures) · [China AI Dispatch](https://chinaaidispatch.substack.com/p/open-weight-developers-get-a-liability)

## Quick hits
- **Bank shutdowns**: Italian provider CSE suspended online banking from Dec 31 until Jan 4 after a Christmas Eve attack. Its chief executive says AI was used. At least 18 banks in six European countries have limited services. [Yahoo News](https://www.yahoo.com/news/world/articles/italian-banks-face-four-day-171125960.html) · [Inside AI](https://insideai.news/news/cybersecurity-ai/ai-cyberattacks-european-banks/18025/)
- **Virginia** (Dec 31): Declared a 45-day emergency over AI-driven cyberattacks, with up to $12M in funding. [BleepingComputer](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/) · [NBC News](https://www.nbcnews.com/news/us-news/virginia-governor-declares-state-emergency-escalating-cyber-threats-rcna617261)
- **Chinese car ban** (signed Dec 30): It also restricts connected-car software from 2027 models and hardware from 2030. [Claims Journal](https://www.claimsjournal.com/news/national/2027/01/01/342123.htm) · [Quartz](https://qz.com/trump-signs-law-banning-chinese-cars-2042-123126)
- **Claude Code and CLAUDE.md**: The reporter says a later session then treated the added rules as the user's own. No staff reply is visible. A commenter shared a hook that blocks such edits. [Issue](https://github.com/anthropics/claude-code/issues/118336)
- **World Labs** (announced earlier): The Marble API also stops on Jan 8. Direct file links work until Feb 28. [Radiance Fields](https://radiancefields.com/world-labs-will-discontinue-marble-on-january-8-2027)
- **Intel Macs** (announced in December): OpenAI ends support for ChatGPT desktop and Codex on Jan 15. Existing installs keep working. [OpenAI (official)](https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex)
- **npm publishing**: npm's documentation says tokens that skip two-factor login lose direct publishing this month. One blog says Feb 28. Move to trusted publishing. [GitHub (official)](https://github.blog/changelog/2026-07-31-restricting-npm-bypass-2fa-granular-access-tokens)
- **n8n 2.50.24** (Jan 1): Version bump for the older line. The main stable version is still 3.7.9. [Releases (official)](https://github.com/n8n-io/n8n/releases)
- **Egypt**: EFG Holding's group-wide rollout of Egyptian startup Raid AI's deepfake detector was due to go live on Jan 1. We couldn't confirm it did. [Zawya](https://www.zawya.com/en/press-release/companies-news/efg-holding-partners-with-raid-ai-to-strengthen-its-ai-transformation-and-advance-ai-powered-cybersecurity-2893074)

## Run it locally
- **Inkling-2-Mini** (released earlier; faster in Strata since Jan 1): 26.4B parameters, 3.4B active, Apache 2.0. A 4-bit GGUF is about 17–19 GB. **On 11 GB:** it doesn't fit entirely, so part must sit in system RAM. Strata shows this working on an 11 GB card. [Strata (official)](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) · [Guide](https://vast.ai/article/everything-you-need-to-know-about-inkling-2-mini)
- **Qwen4-35B-A3B in Unsloth** (merged Jan 2, not yet released): Default context doubles to 65K on 8 GB RTX 30, 40 and 50 cards. **On 11 GB:** your GTX 10 card isn't among those listed. [Change (official)](https://github.com/unslothai/unsloth/pull/29622)
- **llama.cpp b13886** (Jan 1): Reads prompts up to 30% faster with 4- and 5-bit MoE models. It targets RTX 30 cards and newer, so expect no gain on a 1080 Ti. [Change (official)](https://github.com/ggml-org/llama.cpp/pull/36297)
- **GTX 1080 Ti tip** (Dec 13, missed earlier): On Windows, one user's 1080 Ti wrote 59.9 tokens/s with llama.cpp's Vulkan build and only 11.8 with CUDA, using one 8B model. CUDA read prompts six times faster. Others couldn't reproduce it on different cards, so run `llama-bench` with both. [Issue](https://github.com/ggml-org/llama.cpp/issues/34604)

## Dev tools & repos
- **code-vad** (Dec 30): MIT speech detector in C99 that decides every 10 ms and uses about 19 KB of memory. It trailed Silero on a small set of real recordings. Nobody has published an ESP32 test. It could wake a robot's microphone before heavier speech recognition starts. [GitHub (official)](https://github.com/cnbeining/code-vad) · [RuntimeWire](https://runtimewire.com/article/code-vad-fits-speech-detection-into-an-18-kib-c-library)
- **SkillEvaluator**: Nvidia's Apache 2.0 tool scores agent skills for quality and security. The basic check needs no API key or GPU. Marked experimental. [GitHub (official)](https://github.com/NVIDIA/SkillEvaluator)
- **Motty**: Apache 2.0 desktop app for SSH, file transfer and remote desktop, with an AI assistant and an MCP server that is off by default. Its approval step is not a sandbox, so keep agents away from production servers. [GitHub (official)](https://github.com/t8y2/motty)
- **agent-sprite-forge**: MIT skills that make 2D game sprites and maps for Godot or Unity. Claude Code needs Codex, Grok or Antigravity alongside it to draw. [GitHub (official)](https://github.com/0x0funky/agent-sprite-forge)

## Research worth knowing
- **Robot coding agents and imperfect geometry**: Takeaway: test robot code written by AI with real camera feedback and measurement errors, not only in a clean simulation. Seen through a digest; we couldn't open the paper. [arXiv (official)](http://arxiv.org/abs/2612.51095v1)

## Money moves
- **US startup funding**: PitchBook's preliminary count is a record $618.5B for 2026, nearly double 2025, with about 80% going to AI. [AI Weekly](https://aiweekly.co/alerts/pitchbook-us-startups-raised-6185b-in-2026-80-to-ai)

## Developing stories
- **Anthropic privacy** (Dec 30–Jan 1): Technology chief Rahul Patil said "we didn't meet that bar" and that the company was too slow to tell users. He promised published privacy principles and less data collection. The proposed class action covers the Umber Finch device check; no court has ruled on it. [BusinessToday](https://www.businesstoday.in/technology/story/anthropic-promises-privacy-reset-in-2027-what-claudes-engineering-head-rahul-patil-has-admitted-576730-2027-01-01) · [Notebookcheck](https://www.notebookcheck.net/Anthropic-hit-with-class-action-lawsuit-after-Claude-Desktop-secretly-scanned-users-PCs.1492758.0.html)
- **ChatGPT Desktop code uploads**: Researchers confirmed the behaviour in version 26.1218.102019. OpenAI hasn't published a list of affected versions, and Windows is untested. [Datastudios](https://www.datastudios.org/post/openai-confirms-chatgpt-desktop-sent-local-git-code-analytics-off)
- **Ollama**: A proposed update to llama.cpp b13895 should speed up MoE prompts and chat switching. Not merged yet. [Change (official)](https://github.com/ollama/ollama/pull/21242)
- **Kimi K3.2 Flash**: Official weights are still missing. Avoid the unofficial "K3.2 Flash" uploads on Hugging Face. [Yotta Labs](https://www.yottalabs.ai/post/kimi-k3-2-flash-size-open-weights-pricing-hardware-requirements)

## On the calendar (next 7 days)
- **Jan 4**: Claude's 2x limits end at 02:00 Cairo time. Italian banks are due back online.
- **Jan 5**: Claude Code advisor off. [AMD's CES keynote](https://www.amd.com/en/corporate/events/ces.html) is at 20:00 Cairo time.
- **Jan 6**: Intel's event is at 01:00 Cairo time. CES opens, and the first of two OpenAI model shutdowns lands.
- **Jan 8**: World Labs' Marble and its API shut down.

## Unverified / rumors
- **Notes aimed at AI agents in Claude Desktop** (Jan 1): A Hacker News user says its anti-fraud files contain text discouraging AI agents from analysing them, and that an agent then refused. We found no Anthropic response. [Hacker News](https://news.ycombinator.com/item?id=51153304) · [Sulat](https://news.sulat.com/2027/01/02/claude-desktop-code-notes/)
- **GPT-6.3 Sol and GPT-6.4**: Posts on X predict January launches. OpenAI has announced neither. [TestingCatalog](https://www.testingcatalog.com/openai-reportedly-tests-new-sol-model-with-selected-partners/)

## Coverage notes
- **Blocked:** ai.info, riorundown.substack.com, killtheai.com, arxiv.org.
- **How sources were checked:** GitHub pages and Anthropic's news page were opened directly, except npm's changelog. Everything else, including the Ollama paper and the StepSecurity, Arcee and PathGuided pages, was checked through search results or digests only.
- **Nothing new found for Jan 1–2:** Models from Anthropic, OpenAI, Google, Meta, Mistral, DeepSeek or Qwen; Claude Code (2.1.358), Ollama (0.40.26), ComfyUI (0.50.0), OrcaSlicer (2.5.5), GitHub Copilot, Cursor, AWS, Apple, image, video or voice models, funding rounds of $50M or more, and Gulf AI launches.
- **Thin coverage:** New Year holiday. No r/LocalLLaMA listing was available, and newsletters were not opened. Microsoft and Hugging Face's blog and Daily Papers were not checked individually.
