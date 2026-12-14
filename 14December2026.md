# Daily Tech & AI Briefing — 14 December 2026

**Biggest story:** Starting **today**, Meta is cutting **general-purpose AI assistants**, including the agent startup **Instinct**, off the **WhatsApp Business API** in the US and most other markets. Only **Europe, Brazil and Turkey**, where regulators stepped in, are exempt. It is the clearest sign yet that big messaging platforms will close their doors to rival AI agents unless a regulator forces them open.

*Coverage window: Dec 7–14. It was a quiet weekend, so several items are from earlier in the week but were not covered in earlier briefings. GPT-6.3 Astra, Claude Duet, Broadcom's earnings, Samsung–Modexus and Brad Smith's call for a safety law were covered in earlier briefings and are not repeated here.*

---

## 1. Meta cuts general-purpose AI assistants off WhatsApp from today; Instinct loses the US and most markets (Dec 14)

**Meta** will stop **general-purpose AI assistants** from using the **WhatsApp Business API** starting **December 14**. That removes **Instinct** (CEO **Noah Shinn**) from WhatsApp in the **US** and most other countries. A Meta spokesperson said general-purpose assistants are **not permitted** on the Business API. The rule dates from 2025 and already pushed out assistants from OpenAI, Perplexity and Microsoft in January 2026. Instinct **stays available in Europe, Brazil and Turkey**, where regulators intervened. The **European Commission** has ordered Meta to keep rival access open while its antitrust probe runs, and the **UK CMA** opened its own probe last week. Shinn says users can move to Instinct's other channels and keep their **memory, connected accounts and ongoing tasks**. Reports disagree on which countries are affected beyond the US; India is the most often named.

- **Why this matters for you (developer/entrepreneur):** If your AI product depends on one messaging platform for distribution, you are exposed to **platform risk** that can end your access on a fixed date. Regulation protects you only in the specific places where a regulator has acted.
- **Business/project idea:** Build a **"channel migration kit" for AI agents**. It would store the user's agent state (memory, linked accounts, open tasks) independently of any one channel. When a platform shuts the agent out, it would send every user a one-tap link to continue on **Telegram, iMessage/RCS, SMS or a PWA** with their state intact. A Telegram-first bot like this repo is a natural fallback channel to sell alongside it.

Sources: [Yahoo Tech](https://tech.yahoo.com/ai/meta-ai/articles/meta-block-instinct-whatsapp-us-053900675.html) · [Startup Fortune](https://startupfortune.com/meta-cuts-instinct-and-rival-ai-assistants-off-whatsapp-on-december-14/) · [Archyde](https://www.archyde.com/meta-will-bar-general-purpose-ai-assistants-from-whatsapp-business-api-dec-14/) · [Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/41887/meta-blocks-instinct-on-whatsapp-from-december-14-but)

---

## 2. ⚠️ CLAIM, NOT YET PEER-REVIEWED: OpenAI posts 12 AI-written manuscripts claiming proofs of the abc conjecture and an extended Riemann hypothesis (Dec 12)

OpenAI added **12 manuscripts** to its public **openai/math GitHub repository**, credited to an **unreleased internal model**. They include claimed proofs of the **abc conjecture** (with an explicit bound), **Schanuel's conjecture**, and an **extended Riemann hypothesis for Dedekind zeta functions**, which would include the classical Riemann hypothesis as a special case. MIT mathematician **Andrew Sutherland's** independent check reports that the **Lean formalizations** of the main abc statements **pass**, though one side result fails a strict comparison check. Important caveats: Lean shows the code proves the statements as OpenAI wrote them in Lean, **not** that those statements match what the papers claim. **No outside expert has worked through the papers**. OpenAI **withdrew three flawed papers** from an earlier batch in October. And **Levent Alpöge** announced overlapping results (statements only, without proofs) on Dec 7; OpenAI does not claim to have been first. *Correction to yesterday's briefing: yesterday I said I found no abc claim. That was wrong. It is in this new Dec 12 batch.*

- **Why this matters for you (developer/entrepreneur):** Whether or not these proofs hold up, frontier labs are now publishing research output **paired with machine-checkable proofs**. The pattern "AI generates, a formal checker verifies" is becoming the standard for trusting AI work in any field with a checker: math, code, contracts, hardware.
- **Business/project idea:** Build a **"statement fidelity" reviewer for formal proofs**. Given a prose paper and its Lean file, an LLM extracts each theorem in plain language, lines it up with the Lean statement, and flags mismatches (missing hypotheses, weaker quantifiers, changed definitions) for a human to review. This is exactly the gap critics identified. Sell it to journals, math departments and AI labs that release Lean-backed results.

Sources: [Notebookcheck](https://www.notebookcheck.net/OpenAI-claims-an-AI-proof-of-the-abc-conjecture-What-is-verified.1476883.0.html) · [MLQ.ai](https://mlq.ai/news/openai-posts-claimed-proofs-of-schanuels-and-abc-conjectures/) · [Let's Data Science](https://letsdatascience.com/news/openai-posts-unreviewed-manuscript-claiming-proof-of-abc-con-d93fa8be) · [OpenAI math repo](https://github.com/openai/math)

---

## 3. Axios: US security officials and AI labs are privately discussing "soft nationalization" of frontier AI (Dec 11)

**Axios** reports that US **national security officials** and leading **AI companies** are privately discussing a softer form of nationalization. Ideas under discussion include **classifying frontier research**, **embedding national-security staff inside labs**, and **requiring federal sign-off before the most advanced models ship**. The main obstacle Axios identified is **security clearances**: many top researchers could struggle to get them because of where they were born, foreign travel or lifestyle, and **non-US citizens** generally cannot get one at all. **No policy has been announced**, and neither side has commented on the record. One outlet also mentions a government **equity stake**, but only one source reports that, so treat it as unverified. This follows Brad Smith's Dec 8 call for a federal power to halt model releases.

- **Why this matters for you (developer/entrepreneur):** If the most capable models end up behind a **federal release gate**, the newest frontier capabilities could reach public APIs later, and **staff with clearances** would become a hiring constraint at labs. Avoid building a product that only works with the newest model; keep your app able to switch between models.
- **Business/project idea:** Build an **AI compliance and clearance-readiness platform for labs and defense-adjacent AI startups**. It would track which staff can work on which model tiers, record pre-release evaluation evidence in a format a federal reviewer could accept, and produce the documentation for a release sign-off. Start with model-evaluation logging, which is useful today whether or not the policy happens.

Sources: [Axios](https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance) · [TechCrunch](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/) · [Crypto Briefing](https://cryptobriefing.com/ai-researchers-security-clearance-soft-nationalization/)

---

## 4. OpenAI, Microsoft, Nvidia and Notion launch "Interoperable Context" so your agent context can move between platforms (Dec 7)

**OpenAI, Microsoft, NVIDIA and Notion** published a joint letter at **interoperable-context.org** that sets up a working group to make **agent context portable**: if you switch AI agents, your **skills, instructions and knowledge bases** should come with you. It does not invent a new protocol. It builds on existing standards: **MCP**, **AGENTS.md**, **Agent Skills** and **Agent Plugins**. **Conversation history, memory and personalization are explicitly excluded** and may stay private to each platform. There is **no formal spec, governance body or timeline** yet; companies can join by email. **Anthropic, whose MCP is in the core set, is not a founding member**, and neither are **Google or Amazon**. Analysts say vendors may resist in practice.

- **Why this matters for you (developer/entrepreneur):** The safest way to package agent capabilities is now clear: write them as **MCP servers, AGENTS.md files and Agent Skills**. Anything you build in those formats should work with the four founders' products and with Claude.
- **Business/project idea:** Build an **"agent context vault"**: a tool that exports a team's custom instructions, skills, MCP configs and knowledge-base links from ChatGPT, Copilot, Notion AI and Claude into one portable repository based on AGENTS.md and Skills, and can install that bundle into any other agent. Sell it to companies that want to switch vendors or compare them without rebuilding their setup.

Sources: [CIO](https://cio.com/article/4257901/openai-microsoft-nvidia-push-standards-to-let-enterprises-switch-ai-agents-more-easily.html) · [Constellation Research](https://www.constellationr.com/insights/news/interoperable-context-sounds-great-vendors-will-balk) · [ForkLog](https://forklog.com/hub/en/ai/openai-microsoft-nvidia-and-notion-back-common-formats-for-ai-agents/) · [MLQ.ai](https://mlq.ai/news/nvidia-microsoft-openai-and-notion-pledge-shared-standards-for-ai-agents/)

---

## 5. TRACE Act would make Hugging Face and GitHub ID-check anyone who uploads or downloads Chinese AI models (introduced Dec 9)

Reps. **Josh Gottheimer (D-NJ)** and **John Moolenaar (R-MI)** introduced the **TRACE Act**. It would require model-hosting platforms such as **Hugging Face and GitHub** to run **know-your-customer (KYC) identity checks** on people who **upload or download** covered AI models, agents and hacking tools from **China and other foreign adversaries**. The sponsors present it as a way to identify attackers who use open-source AI hacking tools. It has only been **referred to the House Energy and Commerce Committee**. There has been no hearing or vote, and the bill **will lapse when this Congress ends on Jan 3, 2027** unless it is passed first, which is unlikely. The list of covered models is **not defined yet**. A separate bill, the **Open-Source AI Leadership Act**, would **promote US open-weight models** instead of restricting downloads. **Nothing changes for downloads today.**

- **Why this matters for you (developer/entrepreneur):** Many startups' cost savings depend on Chinese open-weight models such as **Qwen, DeepSeek and Kimi**. This is the first concrete legislative text that could add friction to that supply chain. The idea will probably be reintroduced in 2027.
- **Business/project idea:** Build a **"model provenance and swap-readiness" audit tool**. It would scan a company's repos and inference configs for which open-weight models are in use and where they came from, flag those that would fall under bills like TRACE, and benchmark US or EU open-weight replacements (e.g., Meta, Mistral, Krummholz Atlantic) on the company's own evaluation set. Then a migration is a config change rather than a crisis.

Sources: [The New Stack](https://thenewstack.io/trace-act-chinese-open-weight/) · [Android Headlines](https://www.androidheadlines.com/2026/12/open-source-ai-models-real-name-id-checks-bill.html) · [Crypto Briefing](https://cryptobriefing.com/trace-act-open-source-ai-identity-verification/) · [SCMP (Open-Source AI Leadership Act)](https://www.scmp.com/news/us/economy-trade-business/article/3366035/congress-advances-new-bill-give-us-edge-open-source-ai-race-china)

---

## 6. ⚠️ REPORTED, NOT CONFIRMED BY GOOGLE: Google pauses work with AI data-labeling startup Mercor (Dec 11–13)

**Forbes**, citing **two people familiar with the decision**, reports that **Google has paused its work with Mercor**, one of the biggest suppliers of **expert human training data** to frontier labs. **Google has not commented**, and Mercor does not comment on customers. The pause follows a public fight: rival **Micro1** alleged that Chinese AI firms are **buying expert training data from US vendors** to catch up, and an anonymous account claiming to be a Mercor employee accused the company of enabling this. CEO **Brendan Foody** denied it and said **China is under 1% of revenue** and is being wound down. One Forbes source says the pause is **unrelated** to China, so the reason remains unclear. Meta had also paused work with Mercor in April over a data breach.

- **Why this matters for you (developer/entrepreneur):** Labs are now scrutinizing **where their training data comes from and who else their vendors sell to**. For anyone in the data-labeling, RLHF or evaluation business, a clean, auditable customer list is becoming something buyers check before signing.
- **Business/project idea:** Build a **"clean-room" expert-data marketplace** that is auditable by design. Every task, expert, client and data delivery is logged with attestations (expert identity verification, client country screening, per-client data isolation), and the platform produces a compliance report that labs can give their security teams. That attestation is the selling point against incumbents now under suspicion.

Sources: [Forbes](https://www.forbes.com/sites/rashishrivastava/2026/12/11/google-pauses-work-with-ai-data-labeler-mercor/) · [The Daily Star](https://www.thedailystar.net/news/technology/news/google-reportedly-pauses-work-ai-data-labelling-startup-mercor-4359901) · [Cryptonomist](https://en.cryptonomist.ch/2026/12/13/google-pauses-mercor-work/)

---

### Skipped / not verified
- **"OpenAI agents breached Hugging Face"**: aggregators resurfaced this as Dec 13 news, but the incident and disclosure date from **July 2026**. It is not new.
- **Google making Gemini and Search opt-in for K-12 accounts**: announced **Nov 3**; no new development was confirmed this week.
- **Runlayer $90M round** (agent security): only one source found, so it is left out until it can be confirmed.
- **Suno/Udio indie-artist lawsuits "entering discovery"**: I could not find a December ruling to confirm this.
