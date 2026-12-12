# Claude subscription usage quota across Anthropic products (as of 2026-12-12)

Method note: Pages were fetched on 2026-12-12 with WebFetch, which returns a summary and quotes from the page. Quotes below come from those fetches. Many support.claude.com pages show only "Updated this week/yesterday" and no calendar date. Items marked "via search excerpt" come from search-result summaries, not a page fetch. UNVERIFIED = not confirmed on an official Anthropic page. Two URLs returned 404: support.claude.com/en/articles/11014257 (old "About Max plan usage") and /8324991 (old "About Pro plan usage"). Those articles appear to have been retired or renamed.

## 1. Which products share one usage pool?

### Takeaway
Yes. Officially, claude.ai web/app, Claude Desktop, Claude Code, Claude in Chrome, Cowork (now merged with chat) and Claude Duet all draw on the same plan limits. Duet has one quirk: its background work counts only against the weekly limit. No official page lists all six in one sentence. The confirmation comes from separate per-product articles.

### Cited Findings
- Core article: "all different Claude product surfaces (claude.ai, Claude Code, Claude Desktop)" draw from "the same usage limit." Another excerpt of the same article reads: "(claude.ai, Claude Code, Claude Desktop) counts towards the same usage limit." — [Understanding usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Claude in Chrome: "Usage limits apply across different interfaces, so using Claude in Chrome will count against the same plan limits." The article adds that browser tasks use more of the allocation than regular chats. Chrome is "available on paid plans (Pro, Max, Ultra, Team, and Enterprise)", in the Chrome side panel, Claude Cowork and Claude Code. — [Claude in Chrome troubleshooting](https://support.claude.com/en/articles/12902405-claude-in-chrome-troubleshooting)
- Cowork and chat are now one product: "Everything you do with Claude counts toward your plan's usage limits." "Longer agentic tasks that search the web, run code, or create files generally use more than a quick question." "While the new experience rolls out, usage may be measured slightly differently for accounts that have it and accounts that don't." The merge is rolling out in stages to Pro, Max and Ultra, and there is no switching back. On Team and Enterprise it works where "Chat and Cowork unified" is turned on. — [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); blog: [Cowork is now Claude](https://claude.com/blog/cowork-is-now-claude)
- Claude Duet: "Claude Duet uses the same usage limits as the rest of your plan, including any five-hour session limit." Also: "Proactive background work, like the morning brief and check-ins, counts toward your weekly limit." Background work does not count toward the five-hour limit. When a limit is hit, the morning brief and check-ins pause until it resets. — [Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet). Blog: "Claude Duet shares your plan's usage limits with the rest of Claude, and it uses them differently than a typical conversation does." — [Introducing Claude Duet](https://claude.com/blog/claude-duet)
- Team/Enterprise (for context): "each member's Claude Code usage draws from a per-seat allowance that resets on a rolling five-hour window and a weekly window. The allowance is shared with Claude chat and Cowork." — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- Pro and Max plan pages describe Claude Code as included "with one unified subscription". — [What is the Max plan?](https://support.claude.com/en/articles/11049741) (dated Oct 30, 2026); [What is the Pro plan?](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan) (dated Oct 30, 2026)
- Older Max article wording: "Usage limits apply across both Claude and Claude Code" (via search excerpt; that page now returns 404) — [support.claude.com/en/articles/11014257](https://support.claude.com/en/articles/11014257-about-claude-s-max-plan-usage)

### Inferences
- In practice there is a single bucket. Heavy Claude Code or Duet use in the morning reduces what is left for chat later that day or week. Duet background work is the exception: it reduces only the weekly budget.
- Claude Code's local `/usage` breakdown counts only sessions on that machine. The shared bars come from the server, so claude.ai Settings > Usage is the source of truth for the whole pool.

### Gaps
- No single official sentence lists all surfaces (web, Desktop, Code CLI/desktop, Chrome, Cowork, Duet) together.
- Mobile apps are not named explicitly in the shared-limit sentence. They are presumably part of "claude.ai" (UNVERIFIED).

## 2. Session (5-hour) and weekly limits by tier; per-model limits

### Takeaway
Current lineup as of Dec 2026: Free, Pro ($20/mo), Max ($100/mo, 5x Pro per 5 hours and per week), and Ultra ($200/mo, 10x Pro per week, no 5-hour limit for verified accounts). Max 20x has been renamed Ultra. "Max 5x" is now simply "Max". Anthropic publishes no absolute message or token numbers, only multiples of Pro. A separate weekly limit applies to the new "Fable" model family on Max and Ultra. Opus/Sonnet-specific limit messages still exist in Claude Code.

### Cited Findings
- 5-hour session: paid plans have "a session limit that resets every five hours." "The period starts when you send your first message." — [Usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Weekly: "Weekly limits apply across all models"; "some plans also have a separate weekly limit for Fable." "Weekly limits reset at a fixed time each week that is assigned to your account." — [same](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Pro: "$20 per month (US), with pricing in your local currency where supported." "Pro plans have a five-hour limit and a weekly usage limit that applies across all models." Additional limits by model or feature may apply at Anthropic's discretion. — [What is the Pro plan?](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan)
- Max: "$100 per month"; "five times the Pro plan's usage every five hours and every week"; "a weekly usage limit that applies across all models" plus "a separate weekly limit for Fable." — [What is the Max plan?](https://support.claude.com/en/articles/11049741) (Oct 30, 2026)
- Ultra: "The Max 20x plan is now called the Ultra plan." Existing Max 20x subscribers moved over automatically at no price change. "$200 per month." "Get 10 times the Pro plan's usage every week." "Verified Ultra accounts don't have a five-hour limit." Unverified accounts get a temporary limit until verification, which is based on account and payment history. Phone verification at checkout does not remove the limit. Check under Settings > Usage: "If you don't see a Current session bar, your account is verified." Ultra also has "a separate weekly limit for Fable." — [What is the Ultra plan?](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- Pricing page: Pro costs $17/mo billed annually or $20 monthly. Max is "5x Pro usage" every 5 hours and every week. Ultra is "10x Pro usage" every week, with "No 5-hour limit" for verified accounts. Fable on Pro is "paid with usage credits". On Max: "Fable included, up to half your weekly limit". On Ultra: "50% of weekly limits". Free has "Limited usage". — [claude.com/pricing](https://claude.com/pricing)
- Conflict on Fable: the help pages call it a "separate weekly limit". The pricing page describes it as "up to half your weekly limit". The two descriptions may be equivalent (a sub-cap) but are worded differently.
- Older info: earlier Max pages described Max 5x ($100) and Max 20x ($200), plus two weekly limits: all-models and Sonnet-only (via search excerpt of older page versions; superseded).
- Opus/Sonnet: Claude Code shows model-specific messages "You've hit your Opus limit" / "You've hit your Sonnet limit". After those, "switching to a model outside that family with `/model` does keep the developer working." Session and weekly limits are "shared across all models", so switching models does not help with those. — [Claude Code docs: Manage costs](https://code.claude.com/docs/en/costs)
- Opus "uses meaningfully more of your quota" and costs several times more per turn than Sonnet, which costs more than Haiku. — [Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)
- Anthropic "may adjust usage limits at our discretion to manage capacity" and says "We don't guarantee uninterrupted service." — [Usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Context window (a length limit, not usage): "the newest models support up to a 1M token context window, while others support 500K or 200K tokens." — [same](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)

### Inferences
- For planning, "Pro = 1 unit": Max = 5 units per 5 hours and per week, Ultra = 10 units per week with no 5-hour throttle. Ultra's weekly multiple (10x) is only twice Max's (5x). Its main benefit is no session cap, not a 20x pool.

### Gaps
- No official absolute numbers (messages or tokens per 5 hours or per week) for any tier.
- No official numeric Opus-only cap. When the Opus- or Sonnet-specific messages trigger is not documented numerically.
- What Fable is (model positioning) was not researched beyond its appearance in limits and pricing.

## 3. What consumes quota fastest, and official tips

### Takeaway
The biggest drivers are long conversations and long context (the full history is resent each turn), higher effort and thinking, tools and connectors, agentic work (web search, code, files, browser), Opus or Fable, and in Claude Code subagents, agent teams (~7x), loops and scheduled tasks, and idle check-ins. Official tips: start fresh chats, lower effort, disconnect unused connectors, use projects/caching, use Sonnet or Haiku for routine work, and `/clear` between tasks.

### Cited Findings
- Usage depends on "the length and complexity of your conversations," "the effort level you've selected" ("Higher effort uses more tokens"), and "Tools and connectors are token-intensive." "Longer conversations that trigger automatic context management consume more of your usage limit." — [Usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Tips: "Try starting a new conversation if you're approaching your usage limit in a longer chat"; "Choose a lower effort level for routine tasks"; "Turn off apps you've connected when a conversation doesn't need them"; ask Claude not to search the web when not needed; turn thinking off where there is a toggle. — [same](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)
- Best practices (via search excerpt): combine related questions into one message, give background up front, batch tasks, use Projects (cached project content counts less, but the cache expires after inactivity), keep chats short, trim tools. — [Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Browser (Chrome) tasks use more of the allocation than regular chats. — [Chrome troubleshooting](https://support.claude.com/en/articles/12902405-claude-in-chrome-troubleshooting)
- Claude Code: "each Claude Code turn carries file contents, tool calls, and multi-step reasoning, so one debugging session can consume more than a day of chat." — [Claude Code: Manage costs](https://code.claude.com/docs/en/costs)
- Claude Code, why usage climbs in a long session: long context ("a one-line question in a session that has been open all day still draws usage for the whole conversation"), cache misses after breaks, scheduled tasks and loops firing while idle, background command check-ins, cross-session messages, goal check-ins, "every subagent, and every agent a dynamic workflow spawns, sends its own requests", agent teammates, and compaction (`/compact` is itself a large request, while `/clear` costs nothing). — [same](https://code.claude.com/docs/en/costs)
- "Agent teams use approximately 7x more tokens than standard sessions when teammates run in plan mode." — [same](https://code.claude.com/docs/en/costs)
- Thinking tokens are billed as output. You "can't turn off thinking on Opus 5.5, Sonnet 5.5, Haiku 5.5, or the Fable models." Use `/effort` instead. — [same](https://code.claude.com/docs/en/costs)
- Claude Code tips: `/clear` between tasks; use Sonnet for lighter tasks and `model: haiku` for simple subagents; disable unused MCP servers; prefer CLI tools; move CLAUDE.md content into skills and keep CLAUDE.md under 200 lines; write specific prompts; use plan mode; course-correct early with Esc or `/rewind`. — [same](https://code.claude.com/docs/en/costs); [Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) (also: reference file paths instead of pasting content; plan with Opus, execute with Sonnet)
- Duet: larger tasks such as financial models or decks take more background work (via search excerpt of the Duet blog/product page) — [Introducing Claude Duet](https://claude.com/blog/claude-duet)

### Inferences
- Short Q&A, writing, and analysis in fresh chats are cheap for a non-developer. Long-running agentic jobs (browser automation, Duet monitoring, multi-agent Claude Code) are the expensive tasks. Offloading those to other agents frees the most Claude quota.

### Gaps
- No official per-feature quota cost figures for attachments, images, or file uploads beyond "length of conversation". I found no attachment-specific statement.

## 4. Monitoring usage; usage credits; auto-continue

### Takeaway
Monitor usage in claude.ai Settings > Usage (Current session bar plus weekly bars) and `/usage` in Claude Code, which includes an attribution breakdown and recommendations. When you run out, you can wait for the reset (Claude Code auto-continues by default), enable usage credits (pay-as-you-go at API rates with a monthly spend cap and optional auto-reload), switch model if the limit is model-specific, or upgrade.

### Cited Findings
- Settings > Usage shows "Current session" and weekly progress. — [Usage and length limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits); [Ultra plan](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- Claude Code `/usage`: subscribers "see plan usage bars, activity stats, and a usage breakdown." The breakdown attributes usage to skills, subagents, plugins and MCP servers, and gives recommendations with a share of at least 10%. Press `f` to apply the fixable ones (v2.1.305+). Toggle `d`/`w` for 24h or 7d. The breakdown is computed locally, so "usage from other devices or claude.ai is not included." — [Claude Code: Manage costs](https://code.claude.com/docs/en/costs)
- Usage credits: available to "paid Claude plans (Pro, Max, and Ultra)". Once an included limit is used up, "Your requests switch to pay-as-you-go pricing on usage credits and keep working". "Usage credits are billed at standard API rates". Monthly spend cap ("Adjust limit" or "Set to unlimited") and usage alerts are available. Auto-reload is web-only. Credits can be bought in mobile apps "where in-app purchases are available", but auto-reload isn't available there. Credits are separate from the monthly API credits included with Max, Ultra and Team. Page dated Nov 10, 2026. — [Manage usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)
- Ultra article: if the plan was bought through a mobile app, usage credits are only available if enabled and purchased on the Claude web app (via search excerpt). — [Ultra plan](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- In Claude Code, `/usage-credits` opens claude.ai Settings > Usage for Pro, Max and Ultra. — [Claude Code: Manage costs](https://code.claude.com/docs/en/costs)
- Auto-continue: "When a claude.ai usage limit stops Claude mid-task, Claude Code waits in the open session and continues the task on its own after the limit resets. Automatic continue is on by default in interactive sessions signed in with a claude.ai subscription. Requires Claude Code v2.1.234 or later." The session must stay open. It stops after three automatic continuations. `/rate-limit-options` offers choices, Esc cancels, and the managed setting is `autoContinueAtUsageLimit`. — [Claude Code: Interactive mode](https://code.claude.com/docs/en/interactive-mode)
- Duet: when a limit is hit, the morning brief and check-ins pause until reset. — [Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)

### Inferences
- A non-developer's safety valve is to enable usage credits with a low monthly cap. That avoids hard stops without open-ended spend.

### Gaps
- No published per-unit usage-credit price beyond "standard API rates".

## 5. Claude Duet: what it is, quota, availability, Israel

### Takeaway
Duet is Anthropic's proactive "agent app". It runs in a cloud VM with its own browser, sends a morning brief, checks connected accounts, and asks for approval on sensitive actions. It launched Oct 21, 2026 as a waitlisted research preview (initially US). As of the Dec 10, 2026 update it is on Pro, Max, Ultra and Team "in supported countries, with no waitlist", excluding plans billed in the EEA, UK and Switzerland. The official country list includes Israel, so it should be available to an Israel-billed plan. It uses the shared plan quota.

### Cited Findings
- Published October 21, 2026, with a December 10, 2026 update: "Claude Duet is now available on Pro, Max, Ultra, and Team plans in supported countries, with no waitlist" and "except in the EEA, the UK, and Switzerland." Runs on "Claude Opus 5.5". "available as a standalone app on iOS and Android, and on claude.ai." — [Introducing Claude Duet](https://claude.com/blog/claude-duet)
- Help article: "Claude Duet is available on Pro, Max, Ultra, and Team plans in supported countries." It lists 153 countries, including Israel. Eligibility is based on the plan's billing country. Plans billed in "the UK, Switzerland, or the EEA" don't yet have access. Enterprise can request private beta. — [Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)
- What it does (via search excerpt of the official blog/product page): it works in a cloud virtual machine with its own browser, so devices needn't stay on. It sends a morning brief and checks connected accounts every few hours. It asks for approval before sending messages, making payments, signing documents, or deleting. Some actions (trading securities, moving money between accounts) are off-limits even with approval. Known caveats: it may misread a thread or miscalibrate urgency, and it can't yet show you its browser. — [Introducing Claude Duet](https://claude.com/blog/claude-duet); [Duet product page](https://claude.com/product/claude-duet)
- Older info (Oct–Nov 2026): a waitlisted research preview for US Pro and Max (later Ultra). A help-article snippet listed the US, India, Indonesia, Brazil and Japan. Preview users got one limit reset, available until Nov 30, 2026 (via search excerpts; superseded by the Dec 10 update).
- Pricing page lists Duet under Pro as "depends on billing country". — [claude.com/pricing](https://claude.com/pricing)
- Quota: see section 1. It uses the same limits, and its background work counts only toward the weekly limit.

### Inferences
- Israel availability is confirmed by the presence of "Israel" in the help article's country list, combined with the no-waitlist Dec 10 update. Actual rollout to a specific account should still be checked in-app.
- Duet's background checks consume weekly quota continuously. A user who also needs heavy Claude Code or chat should account for this.

### Gaps
- One blog fetch summary noted a related article claiming "more than 150 countries", consistent with the 153-country list. No conflict remains, except that older secondary sources still say "US-only".
- No numeric cost per Duet check-in is published.

## 6. Is Israel supported for Claude / Claude Code?

### Takeaway
Yes. Israel is on Anthropic's supported countries list (policy effective Nov 12, 2026), and Claude Code comes with the Pro, Max and Ultra plans.

### Cited Findings
- "Israel" appears under "Countries and regions where we currently offer access to our products and services". Effective Nov 12, 2026. Use is unsupported for people physically located in unlisted regions, or for entities incorporated or majority-owned there, even if the individual is in a listed country. — [Supported countries](https://www.anthropic.com/supported-countries)
- Pro pricing is "$20 per month (US), with pricing in your local currency where supported." — [What is the Pro plan?](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan)

### Inferences
- The supported-countries page covers Anthropic's "products and services" generally, which implies Claude Code as well. Claude Code has no separate country list that I found.

### Gaps
- Whether ILS local-currency pricing is offered was not confirmed.
- Whether any Israel-specific feature exclusions exist (e.g., Claude in Chrome, Science) was not found. None of the pages I fetched mention country restrictions for Chrome.
