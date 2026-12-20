---
title: "AI test automation and QA pricing in December 2026: QA Wolf from $50 a month, Momentic $50 of usage free then $500, Autify Aximo from $99, Katalon $1,000 a seat a year — what 1,000 test runs actually cost"
description: "Four AI testing vendors publish prices, and each one counts something different: QA Wolf sells credits by the run (1 credit for a web run, 3 for mobile or desktop, $50 for 250 credits or $150 for 1,500 a month billed yearly), Momentic sells usage in dollars ($50 of free usage a month, then $500 a month with $500 included, at $0.0125 a test step and $0.025 for an AI or recovery step), Autify Aximo sells credits per step depending on the AI model ($99 a month annual for 6,000 credits, $450 for 30,000) and Katalon sells seats ($1,000 per seat a year for the first five until 31 January 2027, list $2,199). Testim, Testsigma and Meticulous are quote-only. Here are the price lists, the usage meters and worked costs for 100 and 1,000 runs."
slug: ai-test-automation-qa-tools-pricing-december-2026-qa-wolf-momentic-autify-katalon
date: 2026-12-20
tags: AI testing, QA, test automation, QA Wolf, Momentic, Autify, Katalon, Testim, Testsigma, Meticulous, pricing, December 2026
---

**AI testing tools look cheap on the pricing page until you notice what they are counting.** QA Wolf counts **credits per test run** (1 for a web run, 3 for mobile or desktop, per 5-minute block). Momentic counts **dollars of usage** — $0.0125 for an ordinary test step, $0.025 for an AI-generated or failure-recovery step, $0.005 a minute for a hosted browser, $0.10 a minute for an Android emulator, $0.1875 for an iOS simulator. Autify's Aximo counts **credits per step by model** (Sonnet 5.5 1x on web and 1.5x on mobile, Haiku 4.5 and Kimi K2.6 0.5x on web and 1x on mobile). Katalon counts **seats**: $1,000 per seat a year for the first five seats until 31 January 2027, list $2,199 — with unlimited AI sessions.

Every number below was checked on **20 December 2026** against the vendors' own pricing pages: QA Wolf's *Pricing* page and FAQs, Momentic's *Pricing* page, Autify's *Pricing* page, Katalon's *Plans & Pricing* page, Tricentis Testim's *Request pricing* page, Testsigma's *Pricing plans* page and Meticulous's site. Where a vendor publishes no price, this guide says so and does not guess.

For the coding and infrastructure around a test suite, see our guides to [AI code review](/blog/ai-code-review-coderabbit-greptile-graphite-2026/), [AI code sandboxes](/blog/ai-code-sandbox-pricing-december-2026-e2b-daytona-modal/), [AI browser agents](/blog/ai-browser-agents-cost-browser-use-browserbase-manus-2026/) and [LLM observability](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/).

## The plans side by side

| Vendor | Free | Entry paid | Higher tier | What the meter counts |
| --- | --- | --- | --- | --- |
| **QA Wolf** | No free plan listed | **Pup: $50/month** billed yearly ($600 a year; $65 monthly) — 250 credits, web only | **Pack: $150/month** billed yearly ($1,800 a year; $200 monthly) — 1,500 credits, mobile and desktop, up to 10 parallel runs; Enterprise custom | Credits per test run: 1 web, 3 mobile/desktop, per 5 minutes; extra credits $1; unlimited users; AI included |
| **Momentic** | **$0** with **$50 of usage** a month, no card | **Scale: $500/month** with **$500 of usage** included | Enterprise custom (test-based pricing, SSO, SCIM, audit log, 1-hour mobile sessions, SLA) | Dollars of usage: test steps, AI steps, hosted browser, emulators, Mo agent, classification, triage |
| **Autify Aximo** | **Free Trial $0** — 2,000 credits one time, 1 web + 1 mobile concurrency | **Core: $99/month** billed annually ($120 monthly) — 6,000 credits a month (72,000 a year), 5 web + 2 mobile concurrency | **Team: $450/month** billed annually ($550 monthly) — 30,000 credits a month (360,000 a year), 20 web + 5 mobile; Enterprise custom (desktop testing only on Enterprise) | Credits per step of AI test execution, by model and platform; add-on credits priced by contact |
| **Katalon** | **Free Studio** — local authoring, record and playback, local execution; no AI | **Professional: $1,000/seat/year** for the first 5 seats until 31 January 2027 (list $2,199), about $84/seat/month | Enterprise custom (SSO/SAML, SCIM, audit logs, private cloud/on-prem, hybrid licensing; onboarding from $20K orders) | Seats; unlimited AI sessions, AI agents, MCP server, local and CI execution |
| **Tricentis Testim** | Free trial; Community plan (one per organisation, community support) | **Quote only** — the pricing page is a *Request pricing* form | Quote only | Not published |
| **Testsigma** | No public free plan price | **Quote only** — "request a personalised price quote" | Pro and Enterprise; Enterprise adds accessibility, SSO, on-prem | Not published |
| **Meticulous** | Free for open-source/public repositories (third-party check) | **Quote only** — no public pricing page | Quote only | Not published |

## QA Wolf: credits per run, unlimited seats

QA Wolf's plans are per **organisation**, not per seat: every plan includes unlimited users and unlimited AI usage.

| Plan | Monthly billing | Yearly billing (per month) | Yearly total | Credits a month | Platforms | Parallel runs |
| --- | --- | --- | --- | --- | --- | --- |
| **Pup** | $65 | **$50** | **$600** | 250 | Web only (Chrome, Firefox, WebKit; Electron on Linux) | Not stated |
| **Pack** | $200 | **$150** | **$1,800** | 1,500 | Web + mobile (iOS real devices, Android emulators/real) + desktop (Windows/macOS) | Up to 10 |
| **Enterprise** | Custom | Custom | Custom | Volume credit pricing | All | Unlimited |

What a credit buys:

- a **web run** costs **1 credit** for each 5 minutes; a **mobile or desktop run** costs **3 credits** for each 5 minutes;
- a 7-minute web test therefore costs **2 credits** (longer tests bill in 5-minute blocks);
- **session time** outside a run (for example creating tests) uses the same credits per 5 minutes;
- each run is attempted **up to 3 times for free** to catch flakes;
- **extra credits are $1 each**; unused credits **do not roll over** — they reset at the start of each month;
- there is no daily usage cap; a billing manager can set a spending limit.

| Monthly run volume (web, 5 minutes or less) | Credits needed | How it fits |
| --- | --- | --- |
| 250 runs | 250 | **Pup** — $50/month yearly ($65 monthly) |
| 1,000 runs | 1,000 | **Pack** — $150/month yearly ($200 monthly) is cheaper than Pup plus 750 extra credits ($50 + $750 = $800) |
| 1,500 runs | 1,500 | **Pack** includes them |
| 3,000 runs | 3,000 | **Pack** $150 + 1,500 extra credits at $1 = **$1,650/month** yearly (or Enterprise volume pricing) |
| 1,000 mobile/desktop runs | 3,000 (3 credits each) | **Pack** $150 + 1,500 extra = **$1,650/month** yearly, or a quote |

## Momentic: usage in dollars, no per-seat charge

Momentic's plan fee is a monthly usage balance: you draw down test steps, hosted browsers, emulators, AI classification and triage from one dollar balance. There are no per-user seat charges. Runs **pause at $0** — nothing bills past the balance — and unused included usage does not roll over. On Scale you can top up from $50 (increments of $50 to $1,000; added funds never expire).

| Usage rate (USD) | Free | Scale |
| --- | --- | --- |
| Test step (steps run in the editor are free) | $0.0125 | $0.0125 |
| AI-generated or failure-recovery step | $0.025 | $0.025 |
| Hosted browser, per minute | $0.005 | $0.005 |
| Hosted browser, large / WebGL, per minute | $0.0067 | $0.0067 |
| Android emulator, per minute | $0.10 | $0.10 |
| iOS simulator, per minute | $0.1875 | $0.1875 |
| AI test selection, per call | $0.10 | $0.10 |
| Result classification (bug / flake / environment), per run | $0.39 | $0.39 |
| Triage / auto-healing, per run | $1.25 | $1.25 |
| Mo agent | $1 per $1 of Mo spend | $1 per $1 of Mo spend |

| Plan limit | Free | Scale |
| --- | --- | --- |
| Included usage a month | $50 | $500 |
| Concurrent browsers | 5 | 25 |
| Concurrent mobile sessions | 2 Android + 2 iOS | 5 Android + 5 iOS |
| Mobile session length | 15 minutes | 15 minutes |
| Phone numbers for SMS/OTP testing | None | 5 |
| Test run history | 14 days | 30 days |
| Analytics retention | 30 days | 12 months (Enterprise: forever) |
| Adding funds | Not included | From $50, never expire |

### What 1,000 Momentic runs cost

Take two typical web tests and price only the steps and hosted browser time (not classification or triage):

| Example test | Usage per run | 1,000 runs | Where it fits |
| --- | --- | --- | --- |
| 10 steps (8 ordinary + 2 AI steps), 2 hosted-browser minutes | 8 × $0.0125 + 2 × $0.025 + 2 × $0.005 = **$0.16** | **$160** | Free's $50 covers about 312 runs; the rest needs **Scale $500/month** (includes $500 usage, about 3,125 such runs) |
| 20 steps (16 ordinary + 4 AI steps), 4 hosted-browser minutes | 16 × $0.0125 + 4 × $0.025 + 4 × $0.005 = **$0.32** | **$320** | Still needs Scale $500/month (about 1,562 runs of this size) |
| The 10-step test **plus result classification** on every run | $0.16 + $0.39 = **$0.55** | **$550** | Exceeds Scale's included $500; add funds from $50 |
| The 10-step test **plus triage/auto-healing** on every run | $0.16 + $1.25 = **$1.41** | **$1,410** | Scale $500 + about $910 of added funds |
| 10-minute Android emulator test (10 steps, 2 AI) | $0.15 steps + $1.00 emulator = **$1.15** | **$1,150** | Emulator minutes dominate the bill |

The classification and triage meters are the ones to watch: at $0.39 and $1.25 a run they cost more than the test steps themselves. Turn them on where they save human time, not by default.

## Autify Aximo: credits per step, priced by model

Autify's Aximo is the agentic testing product: you write a scenario in plain English and the agent executes it on web or mobile. Credits are consumed **per step**, and the model you choose changes the rate:

| Model | Web credits per step | Mobile credits per step |
| --- | --- | --- |
| Sonnet 5.5 | 1x | 1.5x |
| Haiku 4.5 | 0.5x | 1x |
| Kimi K2.6 | 0.5x | 1x |

| Plan | Price | Credits | Concurrency | Notes |
| --- | --- | --- | --- | --- |
| Free Trial (Individual) | $0 | 2,000 one-time, no expiry | 1 web, 1 mobile | Cloud; all core platforms |
| **Core** | **$99/month** billed annually (**$120 monthly**) | 6,000 a month / 72,000 a year | 5 web, 2 mobile | Cloud; starter teams |
| **Team** | **$450/month** billed annually (**$550 monthly**) | 30,000 a month / 360,000 a year | 20 web, 5 mobile | Adds script generation |
| Enterprise | Custom | Custom | Custom | On-prem or dedicated infrastructure; Windows/macOS desktop testing only on Enterprise |

Add-on credits exist on paid plans, but Autify prices them by contact. Script generation works through an MCP server: any coding agent (Claude, Cursor, Copilot or your own) can generate Playwright, Selenium or Cypress scripts in your framework.

| Monthly run volume (10-step web test) | Credits needed | Plan |
| --- | --- | --- |
| 100 runs on Haiku 4.5 (5 credits each) | 500 | **Core** $99/month annual covers it (6,000 credits) |
| 1,000 runs on Haiku 4.5 / Kimi K2.6 | **5,000** | **Core** $99/month annual covers it (6,000 credits) |
| 1,000 runs on Sonnet 5.5 (10 credits each) | **10,000** | Exceeds Core's 6,000; **Team** $450/month annual (or add-on credits by quote) |
| 1,000 mobile runs on Haiku (10 credits each) | **10,000** | **Team** $450/month annual |
| 1,000 mobile runs on Sonnet 5.5 (15 credits each) | **15,000** | **Team** $450/month annual |

That is the practical difference between the models: Haiku 4.5 or Kimi K2.6 halve the web credit cost, so 1,000 ten-step web runs fit Autify's $99-a-month Core plan; choosing Sonnet 5.5 pushes the same volume to the $450 Team plan.

## Katalon: a seat licence with unlimited AI sessions

Katalon sells a desktop test-authoring studio (plus cloud execution add-ons) per seat:

| Plan | Price | What is included |
| --- | --- | --- |
| **Free** | $0 | Local authoring, record and playback, local execution; no AI |
| **Professional** | **$1,000 per seat per year** for the first 5 seats until **31 January 2027** (list $2,199; about $84/seat/month promo vs $183.25 list), billed annually | AI agents for test automation (low-code authoring, failure analysis, self-healing), MCP server, unlimited AI sessions, web/mobile/API/desktop testing, parallel execution, Jira/Azure DevOps and CI/CD integrations |
| **Enterprise** | Custom | SSO/SAML, SCIM, role-based access control, audit logs, private cloud or on-premises, hybrid licensing, premium support with SLA; onboarding for orders from $20K |

On the promo, **5 seats cost $5,000 for the first year** (against $10,995 at list). There is no per-run meter on local execution, so 1,000 runs a month costs the same as 10,000 — the cost is the people writing and running the tests. For a small team that mostly runs tests locally and in its own CI, one seat at $1,000 a year (promo; $2,199 list) compares with QA Wolf's $600 a year for Pup (250 web runs a month) or $1,800 for Pack (1,500 credits a month).

## Quote-only vendors

| Vendor | What the pricing page says | What you can confirm without a quote |
| --- | --- | --- |
| **Tricentis Testim** | "Request pricing" form: pricing is "customized to fit your mobile and web testing needs" | A free trial; a community plan (one per organisation, community support, per third-party reviews); AI locators and low-code authoring, Salesforce-specific agentic authoring |
| **Testsigma** | "Request a personalised price quote" — no number on the pricing page | Pro and Enterprise tiers; 800+ browser/OS combinations, 2,000+ real mobile devices, unlimited automated testing minutes per the feature list, AI Copilot, auto-healing |
| **Meticulous** | No public pricing page (returns 404); free for open-source and public repositories (third-party) | Records real user sessions and replays them against pull requests as visual tests — frontend web only; no API or native mobile testing |

If you need a published price to compare against your budget, Testim, Testsigma and Meticulous cannot give you one; ask for a quote with your actual monthly run count and concurrency needs.

## What to ask before signing up

1. **What is one run?** QA Wolf counts a run as one test on one platform up to 5 minutes (longer in 5-minute blocks), with retries included; Momentic counts steps and browser minutes; Autify counts steps by model; Katalon counts seats. Ask for a quote based on **1,000 of your own tests**.
2. **Do unused credits roll over?** QA Wolf's credits reset monthly; Momentic's included usage resets monthly (Scale's added funds never expire); Autify's Free Trial credits are one-time; Katalon is per seat.
3. **What happens at the limit?** QA Wolf keeps running and charges $1 per extra credit (set a spending cap); Momentic pauses runs at $0; Autify and Katalon expect you to upgrade or contact sales.
4. **Are AI features a separate meter?** QA Wolf includes AI in the credit; Momentic charges per AI step, classification ($0.39) and triage ($1.25); Autify charges credits by the model; Katalon includes unlimited AI sessions on Professional.
5. **Is there a seat limit?** QA Wolf and Momentic have no per-seat fees; Autify's page lists plans by credit volume and concurrency rather than a published per-seat price; Katalon is per seat.
6. **Mobile and desktop cost more.** QA Wolf is 3 credits per mobile/desktop run; Momentic charges $0.10/minute for Android and $0.1875 for iOS; Autify multiplies the mobile step rate by 1.5 on Sonnet; Katalon desktop testing is Enterprise-only.
7. **Get the annual price.** QA Wolf (Pup $50 vs $65; Pack $150 vs $200), Autify ($99 vs $120; $450 vs $550) and Katalon ($1,000 vs $2,199 list) all have a big yearly discount.

## Sources

- QA Wolf, [Pricing](https://www.qawolf.com/pricing) — Pup $50/month billed yearly ($600; $65 monthly) with 250 credits, web only; Pack $150/month billed yearly ($1,800; $200 monthly) with 1,500 credits, mobile and desktop, up to 10 parallel runs; Enterprise custom; 1 credit per web run and 3 per mobile/desktop run per 5 minutes; 7-minute web run = 2 credits; extra credits $1; no rollover; unlimited seats and AI; up to 3 attempts per run free; checked 20 December 2026.
- Momentic, [Pricing](https://momentic.ai/pricing) — Free $0 with $50 usage a month; Scale $500/month with $500 usage; Enterprise custom; per-step rates ($0.0125 normal, $0.025 AI/recovery), hosted browser $0.005/min, large/WebGL $0.0067/min, Android $0.10/min, iOS $0.1875/min, AI test selection $0.10, classification $0.39, triage $1.25, Mo $1 per $1; concurrency, history and top-up terms; checked 20 December 2026.
- Autify, [Pricing](https://autify.com/pricing) — Aximo Free Trial $0 with 2,000 one-time credits; Core $99/month billed annually ($120 monthly), 6,000 credits a month; Team $450/month annual ($550 monthly), 30,000 credits a month; Enterprise custom; credits per step by model (Sonnet 5.5 1x web / 1.5x mobile, Haiku 4.5 and Kimi K2.6 0.5x web / 1x mobile); desktop testing Enterprise only; MCP script generation; checked 20 December 2026.
- Katalon, [Plans & Pricing](https://katalon.com/pricing) — Free Studio; Professional $1,000/seat/year for the first 5 seats until 31 January 2027 (list $2,199); Enterprise custom; unlimited AI sessions, MCP server, AI agents, parallel execution; onboarding from $20K orders; checked 20 December 2026.
- Tricentis, [Request Tricentis Testim pricing](https://www.tricentis.com/products/test-automation-web-apps-testim/pricing) — quote-only request form; checked 20 December 2026.
- Testsigma, [Pricing plans](https://testsigma.com/pricing) — Pro and Enterprise, "request a personalised price quote"; feature list (800+ browser/OS combinations, 2,000+ real devices, unlimited automated testing minutes, Copilot, auto-healing); checked 20 December 2026.
- Meticulous, [meticulous.ai](https://www.meticulous.ai/) — session-recording visual test generation; no public pricing page; checked 20 December 2026.
- Secondary cross-checks: agentpedia.codes, [Best AI Agents for Software Testing and QA (2026)](https://agentpedia.codes/blog/best-ai-agents-for-software-testing-2026) (5 December 2026) and statwharf.com, [Best AI Test Automation Tools (2026)](https://statwharf.com/best/ai-test-automation-tools/) (19 November 2026) — quote-only status for Testim, Testsigma and Meticulous, Community plan and open-source free tier; checked 20 December 2026.
