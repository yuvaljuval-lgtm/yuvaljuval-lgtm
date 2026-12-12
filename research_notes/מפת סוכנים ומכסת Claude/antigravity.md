# Google Antigravity: free-plan fact sheet (as of 2026-12-12)

**How this was researched.** This session's network blocks antigravity.google and most third-party sites, including costgoat.com, planyield.dev, fourweekmba.com and mixed-news.com, so no page could be fetched directly. Every finding below comes from WebSearch result summaries ("via search excerpt"). Some excerpts come from several cached versions of the official pages, and those versions disagree with each other. Conflicts are stated where they occur. To confirm, open antigravity.google/docs/plans and antigravity.google/docs/models in a normal browser.

## 1. Plans, models on the free plan, rate limits, and whether it depends on a Claude subscription

### Takeaway
As of December 2026 the free (Individual, $0) plan appears to include **only Gemini 4 Hydrogen**. Claude Sonnet/Opus 4.6, GPT-OSS-120b, Gemini 3.8 Flash and Gemini 4 Argon were removed from Free in November 2026. The free quota resets **weekly**, and Google publishes no fixed number. Claude 5.5 models are on paid tiers only. Antigravity runs on a Google account and Google quota, separate from any Anthropic subscription.

### Cited Findings
- The official Plans docs (via search excerpt) say Free and Google AI Plus users get a weekly-refreshed quota, a weekly rate limit, and Gemini 4 Hydrogen. Paid Ultra tiers refresh every 5 hours. — [Antigravity Plans docs](https://antigravity.google/docs/plans/)
- The rate limit "correlates with the amount of work done by the agent", so you get more prompts when tasks are straightforward. — [Antigravity Plans docs](https://antigravity.google/docs/plans/) (via search excerpt)
- Models in the same group share one weekly limit and one 5-hour limit. — [Plans docs](https://antigravity.google/docs/plans/) / [CLI /usage docs](https://antigravity.google/docs/cli/commands/usage/) (via search excerpt)
- "Gemini 4 Neon isn't available on Free and Plus plans." — [Choose a model](https://antigravity.google/docs/models/) (via search excerpt)
- The official models page said: "Gemini 4 Argon, Gemini 3.8 Flash, GPT-OSS-120b, and Claude 4.6 models are leaving on November 30." A cached copy of the pricing page still listed Claude Sonnet 4.6 (thinking) and GPT-OSS-120b for Free, which is probably a stale cache. — [Choose a model](https://antigravity.google/docs/models/); [Pricing](https://antigravity.google/pricing) (via search excerpt)
- **The removal date is disputed.** Sources give Nov 2 (earlier docs), Nov 18 (a third-party write-up) and Nov 30 (the official models page). — [mixed-news](https://mixed-news.com/en/antigravity-claude-4-6-removed-november-2-pro-trial-split/); [rohitai](https://rohitai.com/blog/antigravity-model-removals-claude-plan-access); [Choose a model](https://antigravity.google/docs/models/) (all via search excerpt)
- One headline reads "Free tier drops from 5 models to 1". — [FourWeekMBA](https://fourweekmba.com/ai-google-antigravitys-free-tier-drops-from-5-models-to-1/) (title via search)
- Third-party pricing summaries say: Free $0 includes the app, CLI, IDE extensions and Python SDK, with a baseline agent quota refreshed weekly and no published number, unlimited Tab completions, and Gemini 4 Hydrogen as the only model. Google AI Plus costs $4.99/mo with the same Hydrogen model. AI Pro costs $19.99/mo. Ultra costs $99.99 or $199.99/mo. — [nxcode](https://www.nxcode.io/resources/news/antigravity-pricing); [betterclaw](https://www.betterclaw.io/blog/is-gemini-cli-still-free); [sessionwatcher](https://sessionwatcher.com/guides/antigravity-pricing) (via search excerpt)
- One conflicting third-party source says Free keeps Gemini 3.8 Flash rather than Hydrogen. This conflicts with the official "leaving Nov 30" note, so it is probably outdated (UNVERIFIED). — [search summary of leanopstech / others](https://leanopstech.com/blog/antigravity-free-tier-limits/)
- Claude Sonnet 5.5 and Opus 5.5 are available on non-trial Google AI Pro and on Ultra, not on Free. A Google forum notice reads "Claude Opus 4.6 is no longer available. Please switch to Claude Opus 5.5". — [letsdatascience](https://letsdatascience.com/news/google-antigravity-adds-claude-55-to-paid-tiers-6a3e78f1); [Google AI Dev Forum](https://discuss.ai.google.dev/t/claude-opus-4-6-is-no-longer-available-please-switch-to-claude-opus-5-5/190580) (via search excerpt)
- Google has reportedly tightened free limits several times since launch. — [CloudZero](https://www.cloudzero.com/blog/google-antigravity-pricing/) / search summary of pricing blogs
- On personal Gemini API keys: "third-party models (e.g., Claude) still draw from subscription quotas". Here "subscription" means the Google plan. — [besthub.dev](https://www.besthub.dev/articles/antigravity-2-38-0-use-google-ai-pro-s-10-monthly-credit-via-custom-gemini-api-key-c28550c18538) (via search excerpt)

### Inferences
- Antigravity is **fully independent of an Anthropic Claude subscription**. Login is a Google account, quota is Google's, and Claude models inside Antigravity (paid tiers only now) are billed and limited by Google plans. An Anthropic Pro/Max plan does not unlock or increase anything there. No source states this verbatim, but every source describes quota only in Google-plan terms.
- For a free user, moving work to Antigravity in Dec 2026 means using Gemini 4 Hydrogen only, not Claude.
- The weekly cadence on Free means heavy use early in the week can lock you out for days. Paid tiers get 5-hour refreshes.

### Gaps
- No official numeric free quota (requests or tokens per week) was found. Google does not publish one.
- The exact removal date (Nov 2, 18 or 30) and the live Free model list could not be confirmed, because the official pages were not reachable directly.
- Gemini 4 Hydrogen's relative capability (vs Claude 5.5 or Gemini 4 Neon) was not researched.

## 2. Strengths: coding agent, browser agent, artifacts, Agent Manager, macOS with 16GB RAM, non-developer use

### Takeaway
Antigravity is an agent-first platform: a desktop App (2.0), an IDE, a CLI and a Python SDK. It has a browser subagent, reviewable artifacts (task lists, plans, diffs, screenshots), and multi-agent orchestration. Since about November 2026 a **Knowledge Work layout** targets non-coders. On a 16GB Mac it runs, but many forum reports describe memory and CPU bloat from the language server, especially with large codebases.

### Cited Findings
- It is available free on macOS, Windows and Linux as a Desktop App, IDE, CLI and Python SDK. — [antigravity.google](https://antigravity.google/) (via search excerpt)
- Antigravity 2.0 is a standalone app, independent of an IDE, that orchestrates agents synchronously and asynchronously. — [Antigravity 2.0 overview](https://www.antigravity.google/docs/overview); [The Next Web](https://thenextweb.com/news/google-antigravity-2-desktop-cli-sdk-io-2026) (via search excerpt)
- Agents produce artifacts (task lists, implementation plans, code diffs). Users review them in Agent Manager, comment, or approve. Google plans to remove Agent Manager from the IDE in a later release. — [Google Developers Blog](https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/); [9to5Google](https://9to5google.com/2026/11/09/google-antigravity-knowledge-work/) (via search excerpt)
- **Knowledge Work layout (about Nov 9, 2026).** It supports "broader knowledge work" and is switchable with the Software Engineering layout. It uses the same agent, plugins, skills, rules, custom agents and MCP servers. It hides git worktrees, terminal, inline diffs, the Review panel and subagent cards by default. It is included at no extra fee. — [9to5Google](https://9to5google.com/2026/11/09/google-antigravity-knowledge-work/); [Antigravity blog](https://antigravity.google/blog/antigravity-for-knowledge-work/); [AlphaSignal](https://alphasignal.ai/news/google-s-antigravity-drops-a-knowledge-work-view-for-non-coders) (via search excerpt)
- **Browser subagent.** It can navigate, click, type, upload approved files, take screenshots and DOM snapshots, and inspect console and network. Through Chrome DevTools MCP it can also run Lighthouse and performance traces. One mode needs Chrome 144+ with remote debugging and shares your Chrome cookies and logins. On personal accounts (App v2.30.0+), a built-in side-panel browser needs no Chrome setup, supports parallel browser subagents, and offers a sign-in handoff. Site allow/deny rules and a JS execution policy apply. — [Browser use docs](https://antigravity.google/docs/browser/); [Browser overview](https://antigravity.google/docs/ide/browser/) (via search excerpt)
- **macOS minimum.** Sources conflict between macOS 12 (Monterey) and macOS 13 (Ventura). Both Apple Silicon and Intel are supported. — [Get started](https://antigravity.google/docs/getting-started/); [Download](https://antigravity.google/download/) (via search excerpt)
- **Memory reports (user forum posts, not official).**
  - Memory grows to 11–12GB on macOS even at the welcome screen.
  - A 16GB user reports more than 75% RAM use within minutes, with restarts needed about every 20 minutes.
  - The macOS ARM language server spikes to about 400% CPU.
  - Indexing node_modules or .next folders drives memory use.
  - One later thread is titled "Antigravity's memory usage is now lower".
  - Sources: [forum 129730](https://discuss.ai.google.dev/t/antigravity-memory-grows-to-11-12-gb-on-macos-repeated-lsp-unleash-mcp-errors-appear-to-drive-memory-growth/129730); [forum 170965](https://discuss.ai.google.dev/t/antigravity-ide-taking-up-too-much-memoery/170965); [forum 120629](https://discuss.ai.google.dev/t/bug-report-high-cpu-usage-400-by-language-server-macos-arm-on-latest-macos/120629); [forum 146892](https://discuss.ai.google.dev/t/antigravitys-memory-usage-is-now-lower/146892) (via search excerpt)

### Inferences
- **Best fits for a free user:** agentic coding on small and medium projects, web and frontend work where the browser subagent can test the UI, browser automation and research tasks, and (with the Knowledge Work layout) document and research tasks that produce artifacts.
- **On a 16GB Mac:** the App's Knowledge Work layout, with no large repo indexed, is likely fine. Heavy IDE use on big JS monorepos may hit memory bloat. Workarounds: reload the window, exclude dependency folders. UNVERIFIED for current versions.
- **Non-developers:** feasible since Nov 2026, but it is still a developer-first product. The free plan's single model and weekly quota limit how much real work can be done.

### Gaps
- No official RAM requirement was found.
- No independent hands-on review of Knowledge Work quality for non-coding tasks was found.

## 3. Data use and privacy on the free tier

### Takeaway
The sources **conflict**. The Antigravity Additional Terms say consumer interactions (prompts, metadata, feedback) are logged, used to improve Google and ML, and may be reviewed by humans unless you opt out in Settings. A docs page reportedly claims a zero-training guarantee covering the free tier. Treat the free tier as "may be used for training and human review unless opted out", and don't submit confidential data.

### Cited Findings
- The Terms say Google records interactions, uses them to evaluate and improve products and ML, and that employees and contractors may access them. A setting can change this. They warn against submitting confidential info. — [Antigravity Additional Terms](https://antigravity.google/terms/) (via search excerpt; the page may be about a year old)
- FAQ: you can opt out of data collection at any time from the Settings panel. — [FAQ](https://antigravity.google/docs/faq/) (via search excerpt)
- The Free, AI Pro and Ultra tiers are governed by the Google Privacy Policy. The Business tier is governed by the Google Cloud Privacy Notice. — [Privacy page](https://antigravity.google/privacy/) (via search excerpt)
- **Contradiction.** "Choose your Antigravity" reportedly lists the free tier with a guarantee that prompts, code and transcripts are never used to train models. This conflicts with the Terms (UNVERIFIED; it may be a summarization error in the excerpt). — [Choose your Antigravity](https://antigravity.google/docs/overview?app=antigravity) (via search excerpt)
- Business and Enterprise get zero training on business data. — [Antigravity Enterprise](https://antigravity.google/use-cases/enterprise/) (via search excerpt)
- With a personal Gemini API key on the API's free tier, "Google may use your content". — [enjoy.dev](https://enjoy.dev/blog/antigravity-gemini-api-key/) (via search excerpt)

### Inferences
- The safest assumption for the free tier: data may train models and may be seen by human reviewers unless you toggle the opt-out in Settings. Check the toggle after install.

### Gaps
- The contradiction could not be resolved without direct access to the live Terms and docs.

## 4. Custom API keys / local models (BYOK, Ollama)

### Takeaway
The older "no BYOK" reports are **now partly outdated**. As of **App 2.39.0 (about Dec 8, 2026)**, personal accounts can add a **personal Gemini API key**, under Models > API Keys. This covers Gemini models only and local conversations only. Claude and other third-party models still use Google-plan quota. The IDE and CLI do not use Ollama or local models as the main agent model. The **Antigravity SDK** does support local OpenAI-compatible servers such as Ollama, LM Studio and vLLM.

### Cited Findings
- Changelog for 2.39: "personal Gemini API key support". You enable it under Models > API Keys on personal Google accounts, and after a relaunch local conversations and commit-message generation route through the Gemini Developer API. API errors are now shown directly. — [Antigravity changelog](https://antigravity.google/docs/changelog/); [comss.ru 2.39.0](https://www.comss.ru/page.php?id=23309) (via search excerpt)
- A third-party source dates the feature to 2.38.0 (UNVERIFIED). It says the key is billed at Gemini API pricing, works only for Gemini models, and doesn't apply to remote tasks. — [besthub.dev](https://www.besthub.dev/articles/antigravity-2-38-0-use-google-ai-pro-s-10-monthly-credit-via-custom-gemini-api-key-c28550c18538) (via search excerpt)
- Gemini 4 Hydrogen is reportedly free on the Gemini API free tier, where Google may use your content. — [enjoy.dev](https://enjoy.dev/blog/antigravity-gemini-api-key/) (via search excerpt)
- Earlier reports said the Plans docs stated there was no BYOK or bring-your-own-endpoint support. Forum users repeatedly requested it. — [forum 137068](https://discuss.ai.google.dev/t/antigravity-add-your-own-api-keys-models/137068); [forum 147289](https://discuss.ai.google.dev/t/agy-cli-allow-to-bring-own-api-key/147289) (via search excerpt)
- The SDK supports local models through any OpenAI-compatible server (Ollama, LM Studio, vLLM) via LocalOpenAIAgentConfig, with no API key or internet needed. — [Google Developers Blog](https://developers.googleblog.com/en/introducing-support-for-local-ai-models-in-the-antigravity-sdk/); [SDK local models docs](https://antigravity.google/docs/sdk/local-models/); [InfoQ, Oct 2026](https://infoq.com/news/2026/10/antigravity-sdk-local-models) (via search excerpt)
- In the IDE, Ollama can only be attached as an MCP tool, not as the main reasoning model. — [Composio guide](https://composio.dev/toolkits/ollama/framework/antigravity.md) (via search excerpt)

### Inferences
- A free user who hits the weekly quota could add a Gemini API key, possibly with free API-tier usage, to keep working with Gemini. The cost is data use under the API free-tier terms.

### Gaps
- Whether the 2.39 key feature is fully rolled out, and whether it bypasses the weekly quota entirely, was not confirmed.

## 5. Availability in Israel

### Takeaway
**Israel is on the official supported-countries list.** Eligibility depends on the country associated with your Google account's Terms of Service, not your IP address. You need a personal @gmail.com account, and reportedly age verification (18+).

### Cited Findings
- The official FAQ country list includes Israel (and Jordan, Japan, Palestine). — [Antigravity FAQ](https://antigravity.google/docs/faq/) (via search excerpt)
- A Google staff forum reply says eligibility is based on the account's ToS country association, not the Play country, billing or IP address. You can check it by viewing the Google ToS while signed in. A country-association change form exists. — [forum 174532](https://discuss.ai.google.dev/t/antigravity-regional-restrictions/174532); [FAQ](https://antigravity.google/docs/faq/) (via search excerpt)
- Personal accounts must be @gmail.com. Age verification (18+) is reportedly required. Workspace accounts must be provisioned by an admin. — [FAQ](https://antigravity.google/docs/faq/); [forum 196824](https://discuss.ai.google.dev/t/antigravity-account-ineligible-due-to-location-even-after-age-verification-http-403-errors/196824) (via search excerpt)

### Inferences
- An Israeli user with a personal Gmail account whose ToS country is Israel should be eligible.

### Gaps
- None significant. The list could change.

## 6. An official way to see remaining quota

### Takeaway
Yes. There are three places: **Settings > Models & Usage** (App and IDE) shows remaining-quota percentages and reset timers, the CLI has **`/usage`** (alias `/quota`) and **`agy usage`**, and there is an optional quota indicator. Values are shown as percentages, not absolute numbers. Users report display bugs.

### Cited Findings
- Settings (Cmd+,) > Models & Usage (under Global in the App, or the Models tab in the IDE) shows remaining quota percentages and reset timers. — [Settings docs](https://antigravity.google/docs/settings/) (via search excerpt)
- The CLI `/usage` or `/quota` command opens a Models & Quota panel per model group. `agy usage` (v1.5.22+) prints it non-interactively. The `usageIndicators` setting shows quota in the status line. — [CLI /usage docs](https://antigravity.google/docs/cli/commands/usage/) (via search excerpt)
- In the App, a "Context and quota indicator" sits under Settings > Appearance > Advanced (personal accounts only). — [Settings docs](https://antigravity.google/docs/settings/) (via search excerpt)
- Forum: an older report said weekly limits showed only in the App, not the IDE. There are feature requests for real-time token visibility. — [forum 169013](https://discuss.ai.google.dev/t/where-can-i-find-the-weekly-limit/169013); [forum 205059](https://discuss.ai.google.dev/t/feature-request-real-time-token-consumption-quota-visibility-in-antigravity/205059) (via search excerpt)

### Inferences
- Before starting a big task, check Models & Usage, because Free resets only weekly.

### Gaps
- No absolute token or request numbers are exposed, only percentages.
