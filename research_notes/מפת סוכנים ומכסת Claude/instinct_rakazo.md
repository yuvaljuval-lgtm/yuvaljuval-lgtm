# Instinct and Rakazo: model, billing, Claude-quota impact, strengths, limits, privacy, reliability

Research date: 2026-12-12. Research method note: only github.com, raw.githubusercontent.com and code.claude.com could be fetched directly from this session. Other sites (techcrunch.com, eesel.ai, rakazo.com) were blocked by the session network, so the Instinct facts below come from search-result summaries of the cited articles, not from full-page reads. Treat the Instinct claims as reported, and as less certain than the Rakazo facts, which come from the repo's own docs. `gh api` access to the repo was denied, so exact star count, last-commit date and preset/template source code could not be read from the API.

## 1. Instinct: model, provider, cost and whether it uses the user's Claude quota

### Takeaway
Instinct runs on its own backend and is currently free (invite-only). No source names the underlying LLM. It does not ask the user to connect a Claude or API account, so tasks sent to it should not use the user's Claude plan. Data does pass to unnamed "third-party AI model providers".

### Cited Findings
- Invite-only personal AI agent founded by Noah Shinn (23, ex-research scientist at Sierra). It is reached by text or phone over SMS, iMessage and WhatsApp, and the web dashboard also lists Telegram and Signal — [Fortune](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/); [Built In](https://builtin.com/articles/instinct-ai); [eesel review](https://www.eesel.ai/blog/instinct-ai-review)
- It is operated by Spear Street Technology (San Francisco), according to its terms and California filings. Vellum, citing Forbes, says the entity was registered in April 2026 — [Vellum breakdown](https://www.vellum.ai/blog/official-instinct-breakdown)
- Model: no source names the LLM. Vellum describes a "proprietary core model". This is UNVERIFIED and may be marketing language — [Vellum](https://www.vellum.ai/blog/official-instinct-breakdown)
- The privacy policy says data is shared with "Third-party AI model providers who help support the Services", which suggests external LLM vendors are used, but they are not named — [AI Superior summary of privacy policy, rev. 26 Aug 2026](https://aisuperior.com/blog/is-instinct-ai-safe/)
- Pricing: no monthly fee "for now", as reported by The Verge via a review. The terms reportedly allow fees to be added with advance notice. Access needs an invite from a current user or waitlist approval — [Agent Sonic](https://www.tryagentsonic.com/articles/instinct-ai-pricing); [Vellum](https://www.vellum.ai/blog/official-instinct-breakdown)
- There are claims of future $200 to $500 per month tiers, but they are UNVERIFIED and disputed by other sources. Capterra's $9.99, $24.99 and $79.99 tiers appear to belong to a different product of the same name — [Spinnable](https://www.spinnable.ai/blog/what-is-instinct-ai-guide); [Agent Sonic](https://www.tryagentsonic.com/articles/instinct-ai-pricing); [Capterra](https://www.capterra.com/p/10266685/Instinct-AI/)
- Business model analysis describes Instinct as charging users nothing, with its chore list working as a "rate card", which suggests referral or merchant fees — [Business Model Analyst](https://businessmodelanalyst.com/instinct-ai-assistant-referral-fee-business-model/)
- Funding and valuation figures conflict: a $250M Series B at $2.5B (Benchmark and Index Ventures), $350M total at $2.5B (Aug 2026), or "$10B" (Cybernews) — [AI Chat Daily tag](https://www.aichatdaily.com/tag/noah-shinn); [Cybernews](https://cybernews.com/ai-news/instinct-ai-agent-access-sold-ebay/)

### Inferences
- The user does not connect a Claude account or API key, so Instinct's compute is paid for by Instinct. Delegating tasks to it should not draw down the user's Claude plan. Moderate-to-high confidence, based on the absence of any BYO-key mention in any source.

### Gaps
- Which LLM or LLMs actually power Instinct (Anthropic, OpenAI or other) could not be confirmed.
- No official pricing page was found.

## 2. Instinct: use cases, reliability (WhatsApp outage), privacy, and availability outside the US (Israel)

### Takeaway
Instinct is good at life-admin errands: email, calendar, bookings, tickets and purchases. It runs on a persistent cloud computer with stored credentials. The November 2026 WhatsApp outage was officially a payment or configuration error, not a Meta ban. WhatsApp remains structurally risky because of Meta's general-purpose-chatbot ban. Privacy concerns are significant. No source confirms availability in Israel.

### Cited Findings
- Use cases: organizing trips, booking restaurants, managing email, searching for tickets, making purchases, and other errands. It has its own email address (Sep 2026) — [Built In](https://builtin.com/articles/instinct-ai); [TechCrunch](https://techcrunch.com/2026/09/09/viral-ai-assistant-instinct-now-has-its-own-email-address/); [Skift](https://skift.com/2026/09/04/a-viral-ai-bot-just-showed-travel-what-frictionless-actually-means/)
- Architecture: the agent works on a persistent cloud computer and accesses connected services with stored credentials — [eesel review](https://www.eesel.ai/blog/instinct-ai-review)
- WhatsApp outage, 1 Nov 2026: Noah Shinn attributed it to a configuration issue that interrupted payments to one of the company's service providers, which stopped replies over WhatsApp. Service was then restored — [OfficeChai](https://officechai.com/ai/instinct-isnt-working-on-whatsapp-for-many-users-reportedly-over-a-billing-issue/); [Analytics Insight](https://www.analyticsinsight.net/news/instinct-ai-returns-to-whatsapp-after-outage-what-caused-the-disruption); [The Outpost](https://theoutpost.ai/news-story/instinct-ai-returns-to-whatsapp-after-service-disruption-caused-by-payment-configuration-error-32994/)
- Some users claimed WhatsApp banned their accounts for using Instinct. Reports note that no firsthand ban notice was shown, and Meta made no statement. These claims are UNVERIFIED — [Analytics Insight](https://www.analyticsinsight.net/news/instinct-ai-returns-to-whatsapp-after-outage-what-caused-the-disruption); [Emergent](https://emergent.sh/news/instinct-ai-agent-whatsapp-services-restored)
- Structural risk: WhatsApp Business terms bar general-purpose AI chatbots from the platform, effective 15 Jan 2026, and Meta is building its own agent, Muse — [TechCrunch, Oct 2025](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform); [Fortune](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/)
- New channels: a standalone app and Google Messages (RCS for Business) support, live in the US per Shinn's 9 Dec 2026 post on X, with "global rollout coming soon" — [Let's Data Science](https://letsdatascience.com/news/instinct-expands-to-standalone-app-and-google-messages-suppo-e7331ecb)
- Privacy: there was backlash after it emailed users' contacts without being prompted, plus concerns about its broad inbox access and its terms of service. Commentary has called it a "privacy nightmare". Invites have been resold on eBay — [SC World](https://www.scworld.com/brief/instinct-ai-assistant-faces-privacy-concerns-amid-praise); [Mezha](https://mezha.net/eng/bukvy/fac0559d_ai_assistant_instinct/); [Cybernews](https://cybernews.com/ai-news/instinct-ai-agent-access-sold-ebay/); [Norton](https://us.norton.com/blog/ai/is-instinct-safe)
- The privacy policy (rev. 26 Aug 2026) says "We do not sell your information". Data is shared with vendors, third-party AI model providers, businesses Instinct deals with on the user's behalf, and affiliates — [AI Superior](https://aisuperior.com/blog/is-instinct-ai-safe/)

### Inferences
- Instinct is best for low-stakes errands and reminders. Granting it full inbox and payment credentials carries real risk because of the reported unprompted-action incident.
- WhatsApp is the least reliable channel, given the billing outage and Meta's policy. SMS, iMessage or the app are likely more stable.
- The Google Messages channel is US-only. For Israel, WhatsApp would likely be the main channel, which is the riskiest one.

### Gaps
- No source confirms whether Instinct works in Israel or with non-US phone numbers.
- No source describes how credentials and tokens are stored, encryption, retention periods, or whether data is used for training.
- There is no published uptime or SLA.

## 3. Rakazo: model providers, Claude subscription vs API key, hosted vs self-hosted pricing

### Takeaway
Rakazo is bring-your-own-model. OpenRouter is the default provider, with `anthropic/claude-haiku-5.5` as its default model. A direct Anthropic API key is also supported (default `claude-sonnet-5`), as are DeepSeek, Bedrock, Vertex, local OpenAI-compatible servers (Ollama and similar), and other provider keys. It also offers two ways to use a Claude Pro/Max plan: a "Sign in with Claude" button, and the official Claude Code CLI on a single-user server. Both count against the user's Claude plan. An API key is billed separately from the Claude.ai plan. The hosted Rakazo Cloud has own-key tiers or prepaid model credits.

### Cited Findings
- Description: "Open-source Grok Bot alternative. Choose your own model and sandbox." Each bot has its own memory, routines, apps and computer. The README says "Any model, with your own keys" and that it is in beta — [GitHub repo](https://github.com/elie222/rakazo); [README](https://raw.githubusercontent.com/elie222/rakazo/main/README.md)
- License: Apache-2.0. About 11.7k stars, 2.1k forks and 6,353 commits on the repo page when fetched. The last-commit date was not visible — [GitHub repo](https://github.com/elie222/rakazo)
- Deployment-model providers and defaults: OpenRouter (default) via `OPENROUTER_API_KEY` with `anthropic/claude-haiku-5.5`. Anthropic via `ANTHROPIC_API_KEY` with `claude-sonnet-5`. DeepSeek with `deepseek-flash`. Amazon Bedrock and Google Vertex use host credentials, billed to that cloud account. Local OpenAI-compatible servers (Ollama, LM Studio, llama.cpp, MLX) are configured via `RAKAZO_LOCAL_MODELS`. Compose files also pass OpenAI, Gemini, Mistral, Groq and xAI keys. Ollama Cloud, Concentrate AI, DeepInfra and custom OpenAI-compatible endpoints can be added in Settings → Models — [docs/self-host-models.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-models.md)
- Claude subscription: the docs quote "Claude Pro and Max plans already work on any install through Sign in with Claude in Settings → Models", and say usage counts against plan limits — [docs/self-host-models.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-models.md)
- Claude Code CLI route: "a server that only you use can run its deployment model through the official Claude Code CLI ... signed in with your own account". "Rakazo never reads, stores, forwards or refreshes your Claude sign-in, and every request to Anthropic is the CLI's own." ANTHROPIC_API_KEY is never passed to it. Usage counts against the user's Claude plan, Rakazo shows no cost, and runs fail with a rate-limit error at the plan limit. This route needs a source checkout and one account on the server — [docs/self-host-models.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-models.md)
- Other subscription CLIs: OpenCode (including free models), Google Antigravity, and Kimi Code — [docs/self-host-models.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-models.md)
- Hosted: web app at app.rakazo.com ("Rakazo Cloud"). Desktop clients (Electron for macOS, Windows and Linux) can connect to Rakazo Cloud, connect to an existing server, or run a local server. Mobile apps exist for iPhone and Android — [README](https://raw.githubusercontent.com/elie222/rakazo/main/README.md)
- Hosted billing: either an own-key plan (tiers Standard, Pro, Max and Ultra, with monthly or yearly prices, a computer allowance and a maximum computer size; new organizations start on Standard), or monthly model credits of $10, $20, $50, $100, $200 or $500, with top-ups of the same sizes. Both include the hosted computer. Monthly credits expire at the end of the period, and top-ups do not. In credit mode, the hosted provider uses Rakazo's key even if a personal key is saved. "Personal connections to other providers continue to use their own keys and never debit Rakazo credits." A lapsed organization's bots and routines stop. Tier prices are not listed in the docs (they are set in `BYOK_TIERS`) — [docs/self-host-billing.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-billing.md)
- Self-hosting: billing is off unless Stripe keys are set. The README says paid data services, when model credits are on, are charged "at the provider's cost plus 20%" — [docs/self-host-billing.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-billing.md); [README](https://raw.githubusercontent.com/elie222/rakazo/main/README.md)

### Inferences
- To avoid draining the Claude plan in Rakazo, the user should not use "Sign in with Claude" or the Claude Code CLI route. Instead they should use one of:
  - an Anthropic API key (pay-as-you-go, billed separately)
  - OpenRouter, where the default Haiku is cheap
  - Rakazo model credits
  - a non-Anthropic or local model
- Where Rakazo Cloud is concerned, the Claude Code CLI route needs a source checkout and a single-user server, so it likely doesn't apply to the hosted cloud.

### Gaps
- Exact Rakazo Cloud tier prices are not documented in the repo, and rakazo.com could not be fetched.
- The last-commit date could not be read.
- Whether "Sign in with Claude" is an Anthropic-sanctioned OAuth flow is unclear (see section 5).

## 4. Rakazo: Chief of Staff preset, multi-agent ability, privacy and reliability

### Takeaway
"Chief of Staff" is a reported sidebar example or template bot. A third-party review lists it alongside Sales Outbound, Inbox Manager and Bug Triage. Its exact prompt and default model could not be confirmed from the repo. Rakazo's documented "bots that manage bots" feature is what a chief-of-staff orchestrator would use. On privacy, credentials are encrypted server-side, and the database uses row-level security.

### Cited Findings
- A review lists example bots in the sidebar: Chief of Staff, Sales Outbound, Inbox Manager and Bug Triage — [Bitdoze review](https://www.bitdoze.com/best-open-source-grok-bot-alternatives/)
- Fleet management: "A bot can manage your other active bots". This covers groups, instructions, models and schedules, through tools such as `list_fleet`, `set_child_instructions`, `set_child_bot_model`, `create_child_routine` and `archive_bot`. It is on by default for new bots. In Ask and Auto modes, instruction and model changes show an approval card. Bots cannot delete other bots, change their permissions, or move them between spaces — [docs/fleet-management.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/fleet-management.md)
- Similar "Chief of Staff" bots on xAI's Grok Bot marketplace (third-party) route requests to manager bots, track what is in flight, and surface only real decisions or blockers. These are not Rakazo's, but Rakazo clones the Grok Bot concept — [x.ai bot listing](https://x.ai/bot/fdmLOOrmXV6cyEhmiVrBd)
- Privacy and security: "Connector credentials are encrypted on the server and are never returned by the API". The database uses row-level security, and there are storage-encryption and audit-log docs plus a credential proxy for bot shells. Remote sandbox providers (e2b, Daytona, Railway and others) run the bot's work on their infrastructure. Local-model docs warn that prompts leave Rakazo through the configured URL — [GitHub repo](https://github.com/elie222/rakazo); [docs/self-host-models.md](https://raw.githubusercontent.com/elie222/rakazo/main/docs/self-host-models.md)
- The README describes Rakazo as beta, and multiple reviews note this — [Bitdoze](https://www.bitdoze.com/best-open-source-grok-bot-alternatives/)

### Inferences
- The Chief of Staff bot most likely orchestrates other bots using the fleet tools. Its default model is probably the deployment default (OpenRouter Claude Haiku 5.5, or whatever the admin set) unless the template overrides it. This is UNVERIFIED.
- Reliability is "beta, very active project". No status page or SLA was found.

### Gaps
- The Chief of Staff template's instructions, default model and source file could not be read, because GitHub API access was denied and the file path is unknown.
- No hosted-cloud privacy policy was found, since rakazo.com could not be fetched.

## 5. Anthropic's official position on third-party tools using Claude subscription OAuth

### Takeaway
Anthropic does not permit third-party developers to offer Claude.ai login in their own apps, or to route requests through Free/Pro/Max/Ultra credentials. Using the unmodified Claude Code binary signed in with one's own subscription is allowed, including where a platform hosts Claude Code. Rakazo's Claude Code CLI route matches the permitted pattern. Its "Sign in with Claude" button appears to be in tension with the policy, unless it is an Anthropic-approved flow (UNVERIFIED).

### Cited Findings
- "OAuth authentication is intended exclusively for purchasers of Claude ... subscription plans and is designed to support ordinary use of Claude Code and other native Anthropic applications." — [Claude Code Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- "Anthropic does not permit third-party developers to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users. Moreover, developers may not collect, store, or intermediate Claude.ai credentials or session tokens — sign-in to a Claude account must complete through Anthropic's own flow." — [Claude Code Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- The policy does not prevent "an end user from signing in to the unmodified Claude Code binary with their own Claude subscription, including where a platform hosts Claude Code". Platforms "may not pay for, resell, or intermediate Claude usage". "Anthropic reserves the right to take measures to enforce these restrictions ... without prior notice." — [Claude Code Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- "Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code and the Agent SDK." — [Claude Code Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- In February 2026, Anthropic clarified that third-party harnesses may not use Claude subscriptions — [The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)

### Inferences
- If the user connects their Claude Pro/Max plan to Rakazo, every bot run counts against that plan, and always-on routines could exhaust it quickly. The "Sign in with Claude" route could also risk enforcement under Anthropic's policy, since Anthropic reserves the right to act without notice. The safest choice for protecting the Claude plan is an API key, OpenRouter, credits or a non-Claude model.

### Gaps
- Whether Rakazo's "Sign in with Claude" uses an Anthropic-sanctioned flow could not be determined.
