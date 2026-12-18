---
title: "AI browser agents in December 2026: Browser Use, Browserbase and Manus — what 1,000 web tasks actually costs"
description: "Browser Use charges $0.06 per browser-hour and $5 per GB of home-IP proxy traffic, puts a typical task at $0.03–$0.05 all-in and says 1,000 browser-hours plus 10 GB costs $110 a month. Browserbase starts at $20 for 100 browser-hours and 15 agent runs (then $0.12 an hour and model tokens) and $99 for 500 hours. Manus sells credits at $5 per 1,000; its own 200-, 360- and 900-credit task examples come to $1.00, $1.80 and $4.50 a task. What 1,000 tasks costs on each meter, and what the pricing pages leave out."
slug: ai-browser-agents-cost-browser-use-browserbase-manus-2026
date: 2026-12-18
tags: AI browser agents, computer use, Browser Use, Browserbase, Manus, pricing
---

An AI browser agent opens pages, clicks, types and reads the screen the way a person would — and the three best-known ways to run one bill on three different meters. **Browser Use** is pure pay-as-you-go: a browser costs **$0.06 an hour**, home-IP proxy traffic **$5 a GB**, and the agent's model tokens go on top; it says a typical task costs **$0.03 to $0.05 all-in**. **Browserbase** is a monthly plan: **$20 a month** includes 100 browser-hours and 15 agent runs, **$99** includes 500 hours and 50 runs, with a per-hour overage and model tokens through its Model Gateway after that. **Manus** is a general-purpose agent that sells credits: **$20 for 4,000 credits**, $40 for 8,000 and $200 for 40,000 — and its own published examples show tasks using **200, 360 and 900 credits**, which at that rate is **$1.00, $1.80 and $4.50 a task**.

That makes "1,000 tasks" come out at roughly **$30–$50** on Browser Use at its typical-task figure, **from $20 plus model tokens** on Browserbase's Developer plan (the 100 included browser-hours cover 1,000 tasks of up to 6 minutes each), and **$1,000–$4,500** on Manus at its three published examples — though those examples are 15- to 80-minute jobs, not the two-minute page tasks the browser platforms price.

Every figure here was read from each vendor's own pricing page or help centre on **18 December 2026**, in US dollars before tax. For the other meters in the same stack, see our guides to [AI search API pricing](/blog/ai-search-api-pricing-exa-tavily-brave-serper-2026/), [web scraping API costs](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/) and [AI phone agents](/blog/ai-phone-agents-cost-vapi-retell-bland-2026/).

## The three billing models at a glance

| | **Browser Use** | **Browserbase** | **Manus** |
| --- | --- | --- | --- |
| Model | Pay as you go, no subscription | Monthly plan + overage | Monthly credits |
| Entry price | $0 (top up from $5; $1 free on a Google/GitHub/Microsoft/Apple sign-up) | Free $0; **Developer $20/mo**; Startup $99/mo | Free (300 daily credits, capped at 1,500 a month); **Pro $20/mo** |
| What is metered | $0.06 per browser-hour; $5/GB home-IP proxy; model tokens | Browser-hours; agent runs; proxy GB; search and fetch calls; model tokens | Credits: LLM tokens, cloud virtual machines, third-party APIs |
| Published per-task figure | **$0.03–$0.05** typical (GPT-6 Luna, home-IP proxy); $0.006 median on BU Ultrafast | None per task; "a typical web scrape runs in under 2 minutes; 100 hours is roughly 3,000 page-level tasks" | 200 / 360 / 900 credits for three example tasks (15 / 25 / 80 minutes) |
| 1,000 short tasks | about **$30–$50** all-in | 33–50 browser-hours — inside Developer's 100; agent-run tokens after the 15th extra | **$1,000–$4,500** at the three examples ($5 per 1,000 credits) |

## Browser Use: $0.06 a browser-hour — and traffic is the bill

Browser Use has no subscription. You top up credits (from **$5**; **1 credit = $1**), they never expire, and every product is charged at the same published rate. New sign-ups get **$1 free** with a Google, GitHub, Microsoft or Apple account; email sign-ups start at $0.

| Browser Use product | Price |
| --- | --- |
| Browser | **$0.06 per hour**, billed by the minute, 1-minute minimum |
| Stealth + CAPTCHA | Included in the browser rate |
| Home-IP proxy traffic | **$5 per GB** (proxy off: $0.20 per GB) |
| Agents — BU Ultrafast | **$0.006 median task** |
| Agents — typical task on GPT-6 Luna | **$0.03 to $0.05** |
| Default agent model — BU 4.0 (US) | $1.80 in / $9.00 out per 1M tokens |
| GPT-6 Luna | $0.12 in / $0.60 out per 1M tokens |
| Claude Opus 5.5 | $4.80 in / $24.00 out per 1M tokens |
| GPT-6.1 Sol | $2.40 in / $12.00 out per 1M tokens |
| Bring your own key | Provider cost + 20% (not for BU 4.0 models) |

Browser time itself is small: **50 browsers for an hour is $3**, plus traffic. The company says so plainly: "Browsers are cheap. Traffic is the bill." Its own worked monthly workload — 25 browsers at once, 40 hours each a month (1,000 browser-hours) and 10 GB of home-IP proxy — comes to **$110**: $60 of browser time plus $50 of traffic.

For agents, Browser Use publishes a table of "what a task typically costs" — all-in, including model, search, browser time and proxy traffic, based on real runs on 17 November 2026:

| Typical task (GPT-6 Luna, home-IP proxy) | Cost per run |
| --- | --- |
| Pull data from a website (product list, prices, speakers) | **~$0.03** |
| Research across sites (search, open results, compare) | **~$0.05** |
| Fill in and submit a form | **~$0.03** |
| Log in to an account | **~$0.05** |
| Add to cart and check out | **~$0.04** |

**1,000 tasks on Browser Use:** 1,000 × $0.03–$0.05 = **$30–$50 all-in** at the vendor's typical figures. At the BU Ultrafast median of $0.006 a task it would be about **$6**, and the real number depends on which model you pick (Claude Opus 5.5 costs 40 times more per token than GPT-6 Luna). Concurrency is unlocked by cumulative spend rather than a monthly fee: 10 browsers at once free, 50 at $100 paid, 250 at $1,000, 500 at $5,000 and 1,000 at $25,000; Enterprise adds on-premise and custom terms.

## Browserbase: $20 for 100 browser-hours and 15 agent runs

Browserbase bundles its infrastructure into monthly plans and bills the usage beyond the bundle at your plan's rate.

| Plan | Price | Concurrent browsers | Browser-hours | Agent runs | Proxy | Other limits |
| --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | 3 | 1 hour | 3 | — | 1,000 search + 1,000 fetch calls, $5 model tokens, 15-min sessions |
| **Developer** | **$20/mo** | 25 | **100**, then **$0.12/hr** | **15**, then pay per token via Model Gateway | 1 GB, then **$12/GB** | 1,000 search calls, 1,000 fetch calls |
| **Startup** | **$99/mo** | 100 | **500**, then **$0.10/hr** | **50**, then pay per token via Model Gateway | 5 GB, then **$10/GB** | 1,000 search calls, 10,000 fetch calls |
| Scale | Custom | 250+ | 500+ | Custom | 5+ GB | Usage-based |
| Enterprise | Custom | — | — | — | — | HIPAA (BAA), SSO |

A few details that change the bill:

- **Bigger browsers cost more.** Regular browsers are included; Large browsers are **$0.24 an hour** on Developer and $0.20 on Startup, X-Large **$0.48** and $0.40.
- **Search and fetch calls have their own allowances.** Beyond 1,000 included search calls, Browserbase's default search price is $5 per 1,000 (Parallel Fast $1/1k, Exa Fast $7/1k, Exa Deep $12/1k). Fetch calls beyond the allowance cost $1 per 1,000 on Developer (including proxies or extract rises to $4, or $7 with both) and $0.50 per 1,000 on Startup.
- **CAPTCHA solving** is included from Developer up; the Free plan has none.
- **Model tokens after the included agent runs** are billed at "market price" through Browserbase's Model Gateway. Browserbase does not publish a typical token cost per task.

**1,000 tasks on Browserbase:** the vendor's own yardstick is "a typical web scrape runs in under 2 minutes; 100 hours is roughly 3,000 page-level tasks." At that 2-minute average, 1,000 tasks take about **33 browser-hours** (about 50 hours at 3 minutes, 100 hours at 6 minutes) — **inside the 100 hours included in the $20 Developer plan**. So the browser time for 1,000 short tasks is **$20 a month**; what lands on top is the model cost for the 985 tasks beyond the 15 included agent runs, and any proxy traffic beyond 1 GB. **If the model tokens cost $0.03–$0.05 a task** — the same order as Browser Use's typical figure on GPT-6 Luna — that adds about **$30–$50**, making a realistic all-in total **roughly $50–$70 on Developer**. At Startup ($99, 500 hours) the browser time itself is far more than 1,000 tasks need; Browser Use's own comparison prices 1,000 browser-hours plus 10 GB of traffic at **$199 a month** on Browserbase Startup ($99 + 500 extra hours × $0.10 + 5 extra GB × $10).

## Manus: $5 per 1,000 credits, and 200–900 credits a task

Manus is a general agent — it researches, builds websites and slides, and browses — and sells monthly credit allowances:

| Plan | Price | Credits | Limits |
| --- | --- | --- | --- |
| Free | $0 | 300 daily refresh credits, capped at 1,500 a month | 1 concurrent task, 2 scheduled automations; daily credits usable only with Manus 2.0 Lite |
| **Pro** | **$20/mo** | **4,000** a month | 20 concurrent tasks, 20 scheduled automations |
| Pro | $40/mo | 8,000 a month | Same features |
| Pro | $200/mo | 40,000 a month | Same features |
| Team | from $20 per seat/mo | Shared credit pool | SSO, admin, usage analytics |

Annual billing takes **17% off**. Every Pro tier costs the same per credit: **$5 per 1,000 credits**, or **$0.005 a credit**.

What uses credits: **LLM tokens** (planning, decision-making and output), **virtual machines** (for file operations, browser automation and code execution) and **third-party APIs**. Manus says the number "is determined by the complexity and duration" of the task, that credits are consumed only while a task is actively processing, and that it refunds credits for tasks that fail because of a technical issue on its side. Monthly credits do not roll over.

Manus's help centre publishes exactly three worked examples of what a task consumes:

| Manus example task | Duration | Credits | Cost at $5 per 1,000 credits |
| --- | --- | --- | --- |
| Data analysis and visualisation chart (standard) | 15 minutes | **200** | **$1.00** |
| Wedding invitation web page: design, code, deployment (standard) | 25 minutes | **360** | **$1.80** |
| Location-based sky-events web app (complex) | 80 minutes | **900** | **$4.50** |

**1,000 tasks on Manus:** Manus does not publish a per-task price for a short browser task, so the bill depends entirely on how credits per task compare with those examples.

- At **200 credits** a task: 200,000 credits for 1,000 tasks = **$1,000** at $5 per 1,000 credits (five months of the $200 plan, or 50 months of the $20 plan).
- At **360 credits**: 360,000 credits = **$1,800**.
- At **900 credits**: 900,000 credits = **$4,500**.
- For comparison, if a task used **100 credits**, 1,000 tasks would be $500; at **20 credits**, $100. The $20 Pro plan's 4,000 credits is 20 tasks at the 200-credit rate, 11 at 360 and 4 at 900; the $200 plan's 40,000 credits is 200, 111 or 44.

The fair reading is that Manus's published examples are **long, multi-step agent jobs** (15–80 minutes) — much bigger than the two-minute page tasks Browserbase counts, so the per-task numbers are not directly comparable units.

## What 1,000 tasks costs, side by side

| Route | Basis | Cost for 1,000 tasks |
| --- | --- | --- |
| Browser Use, typical task (GPT-6 Luna) | $0.03–$0.05 all-in per task | **$30–$50** |
| Browser Use, BU Ultrafast median | $0.006 a task | **$6** |
| Browserbase Developer | $20 includes 100 browser-hours (33–50 hours used); model tokens after 15 agent runs | **$20 + model tokens** (about $50–$70 if tokens are $0.03–$0.05 a task) |
| Browserbase Startup | $99 includes 500 browser-hours, 50 agent runs | **$99 + model tokens** (the extra hours are not needed for 1,000 short tasks) |
| Manus at 200 credits a task | $5 per 1,000 credits | **$1,000** |
| Manus at 360 credits a task | $5 per 1,000 credits | **$1,800** |
| Manus at 900 credits a task | $5 per 1,000 credits | **$4,500** |

## What the pricing pages leave out

- **"Browser time" is not the bill — tokens and traffic are.** Browser Use's own page warns that traffic is the bill; its $110 monthly example is $60 of browser time and $50 of proxy. On Browserbase, the $20 plan's 15 included agent runs mean almost every task beyond that brings model tokens at market price.
- **The home-IP proxy is the expensive per-GB item.** $5/GB on Browser Use is cheaper than Browserbase's $12/GB on Developer ($10/GB on Startup); turning the proxy off on Browser Use drops traffic to $0.20/GB, but sites with bot protection will notice.
- **Model choice multiplies the token line.** On Browser Use, GPT-6 Luna is $0.12/$0.60 per million tokens against $1.80/$9.00 for its default BU 4.0 and $4.80/$24 for Claude Opus 5.5.
- **Included "agent runs" are few on the cheap plans.** Browserbase gives 15 runs on Developer and 50 on Startup; the rest are "pay per token through Model Gateway". Manus's monthly credits reset and do not carry over; daily free credits are capped at 1,500 a month and only work with its Lite model.
- **Concurrency gates some workloads more than price.** Browser Use unlocks 50 browsers at once only after $100 of cumulative payments, 250 at $1,000; Browserbase's Developer plan allows 25 at once and Startup 100.

## Quick checklist

1. **Estimate the average browser-minutes per task.** Under 6 minutes, Browserbase's $20 Developer plan's 100 hours covers 1,000 tasks; at 2 minutes a typical scrape uses about 33 hours.
2. **Add the model.** Browser Use's $0.03–$0.05 typical all-in figure already includes tokens and traffic; Browserbase's does not include tokens after 15 runs.
3. **Count your proxy gigabytes.** Home-IP traffic at $5/GB (Browser Use) or $12/GB (Browserbase Developer) can dwarf the browser cost.
4. **If you need a general agent for multi-step 15–80 minute jobs**, Manus's credits are the meter to budget: 200–900 credits a task, $5 per 1,000 credits.
5. **Check concurrency.** 10 at once on Browser Use is free, but 50 needs $100 of cumulative spend; Browserbase gives 25 at once on $20 and 100 on $99.

This guide compares published prices and vendor examples; it is not a recommendation for any particular workload. Prices and included allowances change — check the vendor's pricing page before committing.

## Sources

- Browser Use, [Pricing](https://browser-use.com/pricing) — pay as you go, no subscription; $1 free sign-up credit; top-ups from $5, credits never expire; browsers $0.06/hour billed per minute (1-minute minimum) with stealth and CAPTCHA included; home-IP proxy $5/GB (proxy off $0.20/GB); agents $0.006 median task (BU Ultrafast), typical task on GPT-6 Luna ~$0.03–$0.05; typical per-run table (Nov 17, 2026); model rates; deliver-by-total-paid concurrency (10 free, 50 at $100, 250 at $1,000, 500 at $5,000, 1,000 at $25,000); 1,000 browser-hours + 10 GB = $110; comparison table; read 18 December 2026.
- Browserbase, [Pricing](https://www.browserbase.com/pricing) — Free (3 concurrent, 1 browser-hour, 3 agent runs, $5 tokens); Developer $20/mo (25 concurrent, 100 browser-hours then $0.12/hr, 15 agent runs then pay per token via Model Gateway, 1 GB proxy then $12/GB, 1,000 search and 1,000 fetch calls); Startup $99/mo (100 concurrent, 500 hours then $0.10/hr, 50 agent runs, 5 GB proxy then $10/GB, 10,000 fetch calls); Large/X-Large browser prices; search and fetch rates; "a typical web scrape runs in under 2 minutes; 100 hours is roughly 3,000 page-level tasks"; read 18 December 2026.
- Manus Help Center, [What is the current membership pricing for Manus?](https://help.manus.im/en/articles/11711111-what-is-the-current-membership-pricing-for-manus), updated 17 December 2026 — Free 300 daily credits (1,500 monthly cap), 1 concurrent, 2 scheduled; Pro from $20/mo (4,000 credits), $40/mo (8,000 credits), 20 concurrent and 20 scheduled; Team from $20/seat; annual billing 17% off; checked 18 December 2026.
- Manus, [Plans & Pricing](https://manus.im/pricing) — Pro tiers at $20/4,000, $40/8,000 and $200/40,000 credits, all at $5 per 1,000 credits; monthly and annual pricing; read 18 December 2026.
- Manus Help Center, [What are the rules for credits consumption?](https://help.manus.im/en/articles/11711097-what-are-the-rules-for-credits-consumption-and-how-can-i-obtain-them), updated 17 December 2026 — credits consumed for LLM tokens, virtual machines and third-party APIs; monthly credits reset with no rollover; free daily credits capped at 1,500 a month and limited to Manus 2.0 Lite; refunds for technical failures; checked 18 December 2026.
- Manus, [What are credits](https://manus.im/help/credits) — usage examples: 200 credits (15 minutes, data analysis chart), 360 credits (25 minutes, wedding invitation web page), 900 credits (80 minutes, location-based web app); credits consumed only during active processing; checked 18 December 2026.
