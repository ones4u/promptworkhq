---
title: "Workflow automation pricing in December 2026: Zapier from $19.99 for 750 tasks, Make $12 for 10,000 credits, n8n €20 for 2,500 executions, Activepieces $20, Pipedream $99 — what 5,000 runs a month really cost"
description: "Zapier counts every successful action as a task, Make counts every module as a credit, n8n counts the whole workflow as one execution, Activepieces counts a run as one credit and Pipedream counts Connect compute credits plus external users. Read on the vendors' own pricing pages on 27 December 2026: Zapier Professional from $19.99 (750 tasks, $89 for 5,000), Make Core $12 for 10,000 credits, n8n Cloud Starter €20 and Pro €50, Activepieces Plus $20 for 10,000 credits, Pipedream Startup $99 billed annually. Here are the plan tables and worked bills for 5,000 one-step and five-step runs."
slug: workflow-automation-pricing-december-2026-zapier-make-n8n-pipedream-activepieces-tasks-executions-credits
date: 2026-12-27
tags: workflow automation, Zapier, Make, n8n, Pipedream, Activepieces, pricing, December 2026
---

**Five workflow automation platforms, five different units, and a price for the same job that spans a factor of seven.** For **5,000 runs a month of a two-step workflow (one trigger, one action)**, Make costs **$12 a month billed annually**, Activepieces **$20**, n8n **€50**, Zapier **$89** and Pipedream **$99** (annual billing, 10,000 credits included). For a **five-step workflow** at the same run count, Zapier moves to its **$189** tier because each action is a task, Make needs about **25,000 credits** (about $30 on Core's $1.20 per 1,000 credit rate), while n8n stays at €50 because a run is one execution however many steps it has.

The reason is the unit. **Zapier** charges per **task** — one successful action in an app; triggers, filters, paths and formatter steps are free. **Make** charges per **credit** — one module action, and the trigger counts too, so a two-step workflow uses 2 credits per run. **n8n** charges per **execution** — one run of the whole workflow, unlimited steps. **Activepieces** charges per **credit**, where one run is one credit however many steps it has, with AI steps billed on top. **Pipedream** prices its Connect platform on **usage credits** (one credit per 30 seconds of compute for action runs, MCP calls, Connect proxy requests and deployed trigger events) plus **external users** ($2 each after 100); its free tier is a development environment and running in production needs the Startup plan.

Every price below was read from the vendor's own pricing pages, docs and plan tables on **27 December 2026** (checked 2026-12-27). Worked totals are our arithmetic; prices are list prices before tax and in each vendor's own currency (n8n lists in euros; the others in US dollars).

## The plans side by side

| Platform | Free tier | Entry paid plan | Mid tier | Top self-serve tier | Pricing unit |
| --- | --- | --- | --- | --- | --- |
| **Zapier** | 100 tasks/mo, two-step Zaps | **Professional $19.99/mo billed annually ($29.99 monthly)** — 750 tasks, 1 seat | Professional scales by task tier: 5,000 tasks $89 ($133.50), 10,000 $129 ($193.50), 50,000 $289 ($433.50) | **Team $69/mo annually ($103.50 monthly)** — 2,000 tasks, 25 users, SSO; Enterprise custom | Task = one successful action |
| **Make** | 1,000 credits/mo, 2 active scenarios, 15-min minimum interval | **Core $12/mo billed annually** — 10,000 credits, unlimited users, 1-min interval | **Pro $21/mo annually** — 10,000 credits, priority execution | **Teams $38/mo annually** — 10,000 credits, team roles; Enterprise custom | Credit = one module action (trigger included) |
| **n8n** | Community Edition free to self-host | **Cloud Starter €20/mo billed annually (€24 monthly)** — 2,500 executions, 5 concurrent | **Cloud Pro €50/mo annually (€60 monthly)** — 10,000 executions, up to 50 concurrent | **Business €667/mo annually (€800 monthly)** — 40,000 executions, self-hosted only; Enterprise custom | Execution = one full workflow run, unlimited steps |
| **Activepieces** | 1,000 credits/mo, up to 5 users, unlimited flows | **Plus $20/mo flat** — 10,000 credits, up to 5 users, $0.007 per extra credit | — | **Team $200/mo flat** — 50,000 credits, 25 users, SSO, unlimited projects; Ultimate custom | Credit = one run (AI steps extra) |
| **Pipedream** | Development only, unlimited team members, 3,000+ connectors | **Startup $99/mo billed annually ($150 monthly)** — 100 external users, 10,000 credits | — | **Business custom** (annual contract; SSO, SCIM, HIPAA, static egress IPs, SLA) | Credit = Connect usage per 30 s compute; external users $2 each after 100 |

## Zapier: task tiers from 750 to 2 million

Zapier's pricing page cards show the starting tier only; the task slider sets the price. Prices below are the monthly equivalent with annual billing, and monthly billing in brackets, as recorded by third-party reviews of the live pricing page in late November and December 2026 (Sentra, AI Strike Force, Latenode, adigitalboom) and cross-checked against Zapier's own blog (updated 1 December 2026).

| Tasks a month | Professional, annual | Professional, monthly | Team, annual | Team, monthly |
| --- | --- | --- | --- | --- |
| 750 | **$19.99** | $29.99 | — | — |
| 1,500 | $39 | $58.50 | — | — |
| 2,000 | $49 | $73.50 | **$69** | $103.50 |
| 5,000 | **$89** | $133.50 | $119 | $178.50 |
| 10,000 | $129 | $193.50 | $169 | $253.50 |
| 20,000 | $189 | $283.50 | $249 | $373.50 |
| 50,000 | $289 | $433.50 | $399 | $598.50 |
| 100,000 | $489 | $733.50 | $599 | $898.50 |
| 500,000 | $1,499 | $2,199 | $1,799 | $2,699 |
| 2,000,000 | $3,389 | $5,099 | $3,999 | $5,999 |

- **What counts as a task:** one successful action step in an app. Triggers, Filters, Paths, Formatter, Delay, Looping, Digest and Storage steps, and Zapier Tables and Forms steps, use none; failed actions use none. AI steps can use more than one task.
- **Annual billing saves 33%** (Zapier's own figure); Professional comes with a 14-day free trial; Team includes 25 users, shared Zaps and connections, SAML SSO and priority support. Enterprise is quote-only with annual task limits.
- **Pay-per-task overage:** Zapier's pricing page links a rate card for pay-per-task billing. Third-party reviews of it (Latenode, 23 December 2026; Enrich Labs, 14 December 2026) say a Professional plan can run past its included tasks at 1.25× the base rate on annual billing and 2.5× on monthly — for example, a 750-task plan topped up to 2,250 tasks a month. Zapier says it notifies you at 80% and 100% of the pay-per-task limit.

## Make: credits, annual toggle and a pricing page that moves

Make's page was read on 27 December 2026 with the annual billing toggle on and the slider at **10,000 credits a month**:

| Plan | Price billed annually | Monthly equivalent (our arithmetic, page says "Save 25%") | Rate per 1,000 credits | Highlights |
| --- | --- | --- | --- | --- |
| Free | $0 | $0 | — | 1,000 credits, 2 active scenarios, 15-minute minimum interval, 5-minute execution limit |
| **Core** | **$12/mo** | about $16.00 | $1.20 | Unlimited active scenarios, 1-minute interval, 40-minute execution, API access (60 calls/min), 5 GB data transfer |
| **Pro** | **$21/mo** | about $28.00 | $2.10 | Priority execution, custom variables, full-text execution log search, API 120 calls/min |
| **Teams** | **$38/mo** | about $50.67 | $3.80 | Team roles, API 240 calls/min |
| Enterprise | Custom | — | — | Custom functions, enterprise apps, 24/7 support, overage protection |

Make says **most module actions use 1 credit** (reading data, adding a row, fetching email), the Router and error-handler modules use none, and code execution uses 2 credits per second. Because the trigger module counts too, a trigger-plus-one-action workflow uses **2 credits per run**. Paid plans include unlimited users and 3,500+ apps; higher credit volumes are chosen on the same page's slider.

## n8n: euros, executions and a self-hosted Business plan

| Plan | Billed annually | Billed monthly | Executions/month | Hosting | Notable limits |
| --- | --- | --- | --- | --- | --- |
| Community Edition | Free | Free | No plan limit | Self-hosted | Internal business use licence |
| **Starter** | **€20/mo** | €24/mo | 2,500 | n8n Cloud | 1 shared project, 5 concurrent executions, 1,600 Assistant credits |
| **Pro** | **€50/mo** | €60/mo | 10,000 | n8n Cloud | 3 shared projects, up to 50 concurrent executions, 7 days of insights, admin roles |
| Pro (50,000 tier) | €120/mo | €144/mo | 50,000 | n8n Cloud | Same features, higher volume |
| **Business** | **€667/mo** | €800/mo | 40,000 | **Self-hosted only** | SSO/LDAP, Git, multiple environments, queue mode; 6 shared projects |
| Enterprise | Custom | Custom | Custom | Cloud or self-hosted | 200+ concurrent, SLA, external secrets, log streaming |

All n8n paid plans include unlimited users, unlimited workflows and every integration. n8n says one **execution** is "a single run of your entire workflow" regardless of the number of steps — "a 3-step workflow and a 40-step workflow both count as one execution each time they run." Annual billing saves 17%. n8n's pricing page showed euros even through a US connection when checked by a third-party tracker on 26 December 2026; the order form offers euro or dollar payment, so check the currency at checkout.

## Pipedream and Activepieces: the two flat-ish platforms

**Pipedream** splits into a free **development** environment (every feature, 3,000+ connectors, 10,000+ prebuilt tools and triggers, unlimited team members, community support) and **Startup** for production: **$99 a month billed annually, $150 billed monthly**. Startup includes **100 external users** (then $2 per user per month) and **10,000 usage credits** (then $0.012 per credit). Credits measure Connect API usage: running an action, calling a tool through MCP, sending a request through the Connect proxy and emitting an event from a deployed trigger each use 1 credit per 30 seconds of compute; listing apps and configuring components use none. **Business** is an annual contract with volume pricing, SSO, SCIM, HIPAA, dedicated static egress IPs, SLAs and dedicated Slack support.

**Activepieces** has three self-serve plans and is flat-priced per month (not per user) with a monthly/annual toggle that says "save 2 months":

| Plan | Monthly price | Credits/month | Users | Over the limit | Other |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 1,000 | Up to 5 | Runs wait for next month | Unlimited flows, Agents, Tables, MCP, API |
| **Plus** | **$20/mo flat** | 10,000 | Up to 5 | $0.007 per credit | Bring your own AI keys |
| **Team** | **$200/mo flat** | 50,000 | 25 | $0.007 per credit | Unlimited projects, SSO, standard roles, email support |
| Ultimate | Custom | Sized yearly | Unlimited | Volume rates | SCIM, custom roles, Git sync, audit logs, dedicated support |

Activepieces says "a run is one credit however many steps it has, and AI sits on top"; on Plus and up you can connect your own AI provider keys, which makes every AI step 1 credit and moves the model cost to your own bill. There is also an Embed plan from $36,000 a year and an open-source/self-hosted Community Edition; cloud data is hosted in the EU (Frankfurt).

## Worked bill: 5,000 runs a month of a trigger + 1 action

| Platform | Plan used | Monthly (annual billing) | Monthly (monthly billing) | Units consumed | Cost per 1,000 runs |
| --- | --- | --- | --- | --- | --- |
| **Make** | Core | **$12.00** | about $16.00 | 10,000 credits (2 per run) | $2.40 |
| **Activepieces** | Plus | $20.00 (monthly plan; about $16.67 if annual) | $20.00 | 5,000 credits (1 per run) | $4.00 |
| **n8n** | Pro | **€50.00** | €60.00 | 5,000 executions | €10.00 |
| **Zapier** | Professional 5,000 tasks | **$89.00** | $133.50 | 5,000 tasks (1 action per run) | $17.80 |
| **Pipedream** | Startup | **$99.00** | $150.00 | 5,000 credits of 10,000 included, 100 external users | $19.80 |

Why the spread: Zapier and Pipedream charge roughly 4–7 times what Make charges for the same simple automation, while n8n and Activepieces sit in between. The cheap end assumes your workflow has only one action; once it has several, Zapier's task count rises and the gap widens.

## Worked bill: 5,000 runs a month of a trigger + 4 actions (five steps)

| Platform | Plan used | Monthly (annual billing) | Monthly (monthly billing) | Units consumed | Why |
| --- | --- | --- | --- | --- | --- |
| **Activepieces** | Plus | $20.00 (about $16.67 if annual) | $20.00 | 5,000 credits | One run = one credit whatever the step count |
| **Make** | Core | about $30.00 (our arithmetic at $1.20 per 1,000 credits) | about $40.00 | 25,000 credits (5 per run) | Trigger + 4 actions = 5 credits per run |
| **n8n** | Pro | **€50.00** | €60.00 | 5,000 executions | One execution however many steps |
| **Zapier** | Professional 20,000 tasks | **$189.00** | $283.50 | 20,000 tasks (4 actions per run) | Trigger is free; each of the 4 actions is a task |
| **Pipedream** | Startup | $99.00 | $150.00 | Not directly comparable | Credits depend on compute time per action |

At five steps Zapier's bill more than doubles ($89 → $189 a month), while n8n, Activepieces and Pipedream stay where they were. Make's credit need rises 2.5-fold, but from the lowest base, so it stays the cheapest at about $30.

## Break-even notes

- **Zapier's task tiers get cheaper per task as you buy more.** On Professional annual billing, 750 tasks costs $19.99 (2.7 cents a task) while 50,000 tasks costs $289 (0.58 cents). But the entry tier is small: 750 tasks is only 750 one-action runs a month.
- **Zapier Team vs Professional at the same volume:** at 2,000 tasks, Team costs $20 a month more than Professional ($69 vs $49 annually) and adds 25 users and SAML SSO. For a solo builder, Professional covers the same tasks.
- **Make's price per credit rises with the plan, not the volume.** Core is $1.20 per 1,000 credits, Pro $2.10 and Teams $3.80 at 10,000 credits; you pay more per credit for priority execution and team roles. Make's Core at 10,000 credits is $12 a month whether or not you use all 10,000; larger volumes use the slider.
- **n8n's Starter is capped at 2,500 executions.** At 5,000 runs a month you are already on Pro (€50 annual). If you can self-host, the free Community Edition has no plan limit and you pay only for the server.
- **Activepieces' free tier covers 1,000 runs a month**; the jump from Free to Plus is $20 for 10× the credits, and overage is $0.007 per credit (10,000 extra credits cost $70).
- **Pipedream charges for external users, not seats.** Startup includes 100 external users, then $2 per user each month; the 10,000 credits are per workspace. If your automations serve your own business rather than external end users, that part of the pricing does not apply — but the Startup platform fee still does.
- **AI steps cost extra everywhere.** Zapier's AI-by-Zapier steps can use more than one task; Make's AI modules consume credits; Activepieces bills AI steps at the model cost converted to credits unless you bring your own keys; n8n's plans include capped Assistant credits.

## Notes and discrepancies

- **Make's pricing page is showing different lists to different visitors.** Our page on 27 December 2026 showed Core $12, Pro $21 and Teams $38 a month billed annually (with "Save 25%" and the monthly price not printed on the fetched page — the monthly figures of about $16 and $28 are our division by 0.75). Gigabit's price tracker (23 December 2026) and Refinity (20 December 2026) record a rise from $9/$16/$29 to $12/$21/$38. Enrich Labs (14 December) said Make's live page on 23 December still served $9/$16/$29 on yearly billing, while an archived copy of 17 December showed $12/$21/$38. Treat $12/$21/$38 as what we read and check the checkout amount.
- **n8n prices are in euros, not dollars.** The pricing page shows €20 (Starter), €50 (Pro) and €667 (Business) a month billed annually, with monthly billing €24, €60 and €800. The live page text we read did not print the Pro plan's 10,000-execution figure in the plan card (it sits in the plan dropdown); multiple independent trackers dated 26 December 2026 record Pro as 10,000 executions. The Business plan is self-hosted only; a hosted Business plan is on a waitlist.
- **Pipedream's Startup price appears twice on its page.** The pricing card shows $99 and $150; Pipedream's docs confirm **$150 a month billed monthly or $99 a month billed annually**. Pipedream's credits are not workflow runs: 1 credit is charged per 30 seconds of compute for action executions, MCP tool calls, Connect proxy requests and deployed trigger events; lists and configuration are free.
- **Activepieces' figures are the monthly-billed prices.** The pricing page shows a Monthly/Annual toggle with "Save 2 months" and the price table says "Price billed monthly: $0 / $20 / $200". The annual equivalent (about $16.67 and $166.67 a month, our arithmetic) is not printed on the page; plus and Team both cap users at 5 and 25 respectively.
- **Zapier's task-tier prices come from the slider.** Zapier's page shows only the starting plan cards ($19.99 Professional for 750 tasks, $69 Team for 2,000 tasks). The tier-by-tier numbers are as recorded by Zapier's own blog and several third-party reviews of the live pricing page in late November and December 2026; Zapier's pricing page also says annual billing saves 33% and that Tasks, Tables and Forms steps count while logic steps do not.
- **Currencies and tax.** Zapier, Make, Activepieces and Pipedream list in USD; n8n lists in EUR. All exclude VAT or sales tax. We compared annual-billing and monthly-billing prices separately because the difference is 17%–40% depending on the vendor.

## Sources

- Zapier, [Plans and pricing](https://zapier.com/pricing) — Free 100 tasks, Professional from $19.99/mo billed annually (750 tasks, 1 seat), Team from $69/mo billed annually (2,000 tasks, 25 users, SSO), Enterprise custom; task definition, shared task pool, annual saving 33%; checked 2026-12-27.
- Zapier, [Zapier pricing: why Zapier is a better value for automation](https://zapier.com/blog/zapier-pricing/) (1 December 2026) — plan table and $19.99/$69 annual, 750 tasks, 2,000 tasks, Team 25 users; checked 2026-12-27.
- Sentra, [Zapier Pricing (December 2026)](https://www.sentra.app/articles/zapier-pricing) (1 December 2026), AI Strike Force, [Zapier Pricing 2026](https://aistrikeforce.com/zapier-pricing) (30 November 2026), Latenode, [Zapier Pricing 2026](https://latenode.com/blog/zapier-pricing) (updated 23 December 2026) and adigitalboom, [Zapier pricing](https://adigitalboom.com/guides/zapier-pricing/) (13 December 2026) — task-tier slider prices from 750 to 2,000,000 tasks, monthly equivalents, task usage rules; checked 2026-12-27.
- Make, [Pricing and subscription packages](https://www.make.com/en/pricing) — Free (1,000 credits, 2 active scenarios, 15-minute interval), Core $12, Pro $21, Teams $38 a month billed annually at 10,000 credits with "Save 25%", $1.20/$2.10/$3.80 per 1,000 credits, feature limits; checked 2026-12-27.
- n8n, [Plans and pricing](https://n8n.io/pricing/) — Starter €20/mo billed annually, Pro €50, Business €667 (self-hosted only), Enterprise custom, unlimited users and workflows, execution definition, annual saving 17%; checked 2026-12-27.
- kant.dev, [n8n pricing 2026](https://kant.dev/en/blog/n8n-pricing/) (6 December 2026) and SaaS Pricing Tracker, [n8n pricing 2026](https://tracker.kimsalmi.com/price/n8n.io) (extracted 26 December 2026) — monthly billing €24/€60/€800, 40,000 Business executions, Pro 10,000 executions, euro pricing; checked 2026-12-27.
- Pipedream, [Pricing](https://pipedream.com/pricing) — Free (development, unlimited team members, 3,000+ connectors), Startup $99/mo annual, $150/mo monthly, 100 external users then $2 each, 10,000 credits then $0.012 each, Business custom; checked 2026-12-27.
- Pipedream, [Plans and pricing docs](https://pipedream.com/docs/pricing) — $150/month billed monthly or $99/month billed annually, credit definition (1 credit per 30 seconds of compute), external user definition; checked 2026-12-27.
- Activepieces, [Pricing](https://www.activepieces.com/pricing) — Free 1,000 credits up to 5 users, Plus $20 flat/month 10,000 credits, Team $200 flat/month 50,000 credits 25 users, $0.007 per overage credit, annual toggle save 2 months, AI credit rules, EU Frankfurt hosting; checked 2026-12-27.

## Related guides

More automation and AI tool pricing: [AI chatbot builders pricing](/blog/ai-chatbot-builders-cost-chatbase-botpress-voiceflow-2026/), [AI form and survey builders pricing](/blog/ai-form-survey-builders-pricing-typeform-jotform-tally-fillout-2026/), [AI scheduling and calendar tools pricing](/blog/ai-scheduling-calendar-tools-pricing-motion-reclaim-akiflow-2026/), [Micro-SaaS running costs, three stacks](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/) and [Cold email stack cost 2026](/blog/cold-email-stack-cost-2026-apollo-clay-instantly-smartlead/).
