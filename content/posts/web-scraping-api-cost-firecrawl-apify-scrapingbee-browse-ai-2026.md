---
title: "Web scraping in December 2026: what 100,000 pages costs on Firecrawl, Apify, ScrapingBee and Browse AI — $19 to $500+"
description: "ScrapingBee's Hobby plan covers 100,000 plain pages for $19; Firecrawl's Standard plan covers 100,000 for $99 ($83 billed annually); Apify has no per-page price at all (it bills compute units and per-event Actors); Browse AI's self-serve credits do not reach 100,000 pages a month. What JavaScript rendering, JSON output and premium proxies do to the bill at 100,000 and 1 million pages."
slug: web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026
date: 2026-12-18
tags: ai tools, web scraping, firecrawl, apify, scrapingbee, browse ai, api pricing
---

Four web-scraping services show up in almost every AI data pipeline, and their pricing pages count completely different things. **ScrapingBee** sells API credits where a plain request costs 1 credit and JavaScript rendering costs 5. **Firecrawl** sells credits where a basic scrape costs 1 credit and structured JSON output adds 4 more. **Apify** sells prepaid usage, compute units and per-event Actors. **Browse AI** sells credits where one page or 50 rows costs 1 credit, whichever is more.

The same workload — **100,000 pages a month** — therefore costs **$19** at the cheap end and **$500 or more** at the other, before proxies and error retries. Here is the maths at 100,000 and 1 million pages, using each vendor's pricing page checked on **18 December 2026**. All prices are US dollar list prices, before tax. Once the pages are collected, the next bill is where they are stored and searched — our [vector database pricing guide](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/) covers that, and our [LLM API pricing guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/) covers the model reading them.

## What 100,000 pages a month costs

| Tool and mode | Plan that covers it | Monthly cost |
| --- | --- | --- |
| **ScrapingBee** — plain HTML (1 credit/page) | Hobby: 100,000 credits | **$19** |
| **ScrapingBee** — JavaScript rendering (5 credits/page) | Startup: 1,000,000 credits | **$99** |
| **ScrapingBee** — premium proxies + JavaScript (25 credits/page) | Business: 3,000,000 credits | **$249** |
| **Firecrawl** — basic scrape or crawl (1 credit/page) | Standard: 100,000 credits | **$99** ($83 billed annually) |
| **Firecrawl** — JSON, Question or Highlight output (5 credits/page) | Growth: 500,000 credits | **$399** ($333 billed annually) |
| **Apify** — compute only, 1 GB RAM at 5 seconds a page (138.9 CU) | Starter: $19 plan includes $19 usage | **$27.78** of usage |
| **Apify** — pay-per-event Actor, e.g. Instagram Scraper at $2.30 per 1,000 results | Starter + usage | **$230** |
| **Browse AI** — standard page (1 credit/page) | Not on a self-serve plan (60,000 credits a year = 5,000/month) | Professional + top-ups **$1,304 to $1,684**, or Premium from **$500** |

The catch is that two scrapers both saying "1 credit per page" can still differ by 5× once JavaScript rendering, structured output and proxies are switched on. Always convert the plan into **the kind of pages you actually need**.

## Firecrawl: $99 for 100,000 basic pages

Firecrawl's plans are monthly credit bundles:

| Plan | Monthly billing | Annual billing (per month) | Credits a month | Concurrent requests |
| --- | --- | --- | --- | --- |
| Free | $0 | — | 1,000 | 2 |
| Hobby | $19 | $16 | 5,000 | 5 |
| Standard | **$99** | **$83** | 100,000 | 25 |
| Growth | $399 | $333 | 500,000 | 50 |
| Scale | $749 | $599 | 1,000,000 | 100 |
| Enterprise | Custom | Custom | Custom | Custom |

**How credits are spent:**

- **Scrape and crawl:** 1 credit per page. Map: 1 credit per call. Search: 2 credits per 10 results.
- **JSON, Question and Highlight formats:** add **4 credits per page**, so a structured extract costs **5 credits per page**. That turns 100,000 pages into 500,000 credits — Growth at $399 a month ($333 annual) rather than Standard.
- **Interact:** 2 credits per browser minute for code-only sessions, 7 when the session uses a prompt, with a one-minute minimum.
- **Failed requests:** a scrape that returns no result is not charged; a page answered with 401, 403 or 429 is not charged; a 404 or 500 page still costs 1 credit.
- **Extra credits:** pay-as-you-go in $5 steps — Hobby 1,000 credits per $5, Standard 2,000 per $5, Growth 2,500 per $5, Scale 5,000 per $5 ($1 per 1,000 credits on Scale).
- **Rollover:** unused credits do not carry over, except on Scale, which carries one month.
- **Annual discount:** 16.7% on Hobby, Standard and Growth, 20% on Scale.

At $99 for 100,000 pages, Firecrawl's basic rate works out to **$0.00099 a page** monthly, or **$0.00083** on annual billing. With JSON output it is $399 ÷ 100,000 = **$0.00399 a page**.

## ScrapingBee: $19 for 100,000 plain pages, $99 once JavaScript is on

ScrapingBee's page lists monthly plans only (prices exclusive of VAT; credits are valid for one month and do not roll over):

| Plan | Monthly price | API credits a month | Concurrent requests | Plain pages (1 credit) | JavaScript pages (5 credits) | Premium proxy + JS (25 credits) |
| --- | --- | --- | --- | --- | --- | --- |
| Hobby | **$19** | 100,000 | 25 | 100,000 | 20,000 | 4,000 |
| Freelance | $49 | 250,000 | 50 | 250,000 | 50,000 | 10,000 |
| Startup | **$99** | 1,000,000 | 100 | 1,000,000 | 200,000 | 40,000 |
| Business | **$249** | 3,000,000 | 200 | 3,000,000 | 600,000 | 120,000 |
| Business + | $599 | 8,000,000 | 400 | 8,000,000 | 1,600,000 | 320,000 |
| Enterprise 14 | $999 | 14,000,000 | 500 | 14,000,000 | 2,800,000 | 560,000 |

The credit rules are where the price hides:

- A basic request costs **1 credit**.
- A successful request with **JavaScript rendering** costs **5 credits**.
- **Premium proxies** cost **10 credits** a request without JavaScript rendering, or **25 credits** with it.
- Credits are valid for one month and **do not roll over**; the page shows no annual option.

So 100,000 plain pages fit exactly in Hobby at **$19**. The same 100,000 pages with JavaScript rendering need 500,000 credits — more than Hobby's 100,000 and Freelance's 250,000 — so they land on **Startup at $99**. With premium proxies and rendering they need 2,500,000 credits, which is **Business at $249**.

At the Hobby rate, a plain page costs **$0.00019** — the lowest per-page price on this page. That is the reason ScrapingBee undercuts Firecrawl for plain HTML by more than five times.

## Apify: no per-page list price — compute units and per-event Actors

Apify does not sell pages. Its plans are monthly subscriptions that include prepaid usage, with pay-as-you-go above that:

| Plan | Monthly price | Prepaid usage included | Compute unit rate | Max concurrent runs |
| --- | --- | --- | --- | --- |
| Free | $0 | $5 | $0.20/CU | 5 |
| Starter | **$19** | $19 | **$0.20/CU** | 32 |
| Scale | **$199** | $199 | **$0.16/CU** | 128 |
| Business | $999 | $999 | **$0.13/CU** | 256 |
| Enterprise | Custom | Unlimited | Custom | Custom |

**1 compute unit (CU) is 1 GB of RAM running for one hour.** Every Actor in the Apify Store uses one of two pricing models:

- **Pay per event:** a fixed price per result or action defined by the Actor's developer. Apify's own examples on its pricing page: **Instagram Scraper at $2.30 per 1,000 results**, and **Google Trends Scraper at $1 per 1,000 results plus platform usage**.
- **Pay per usage:** you pay only the platform usage an Actor consumes — compute units, proxies, data transfer, storage. **Website Content Crawler** is shown as the example, priced at **$0.20 per CU** on Starter.

There is therefore no single "Apify per-page price". Two ways to put a number on 100,000 pages:

### 1. A pay-per-event Actor

At **$2.30 per 1,000 results**, 100,000 results cost **100 × $2.30 = $230**. The Starter plan includes $19 of usage, so the bill is $19 plus $211 of overage = **$230**. At **$1 per 1,000 results** (Google Trends Scraper), 100,000 results cost **$100** plus platform usage.

### 2. A pay-per-usage Actor — illustrative compute only

Compute cost depends on how long each page takes and how much RAM it uses. Assuming **1 GB of RAM**:

| Time per page | CU for 100,000 pages | Usage at Starter rate ($0.20/CU) | Usage at Scale rate ($0.16/CU) | Usage at Business rate ($0.13/CU) |
| --- | --- | --- | --- | --- |
| 2 seconds | 55.6 CU | $11.11 | $8.89 | $7.22 |
| 5 seconds | 138.9 CU | **$27.78** | $22.22 | $18.06 |
| 10 seconds | 277.8 CU | $55.56 | $44.44 | $36.11 |

These are usage charges, not the whole bill: each plan's subscription is a floor because its prepaid usage has to cover them. At 2 seconds a page the compute ($11.11 on Starter) is covered by the $19 plan's included usage, so the total is $19. At 5 seconds on Starter the total is $27.78 ($19 plan + $8.78 overage). Scale ($199 a month) and Business ($999 a month) only make sense once your usage approaches their much larger included amounts. This excludes proxies and storage — and those are not trivial: residential proxies are **$8/GB on Starter** ($7.50 on Scale, $7 on Business), datacenter proxies include 30 IPs on Starter then $1 per IP, and Google SERP proxies are **$2.50 per 1,000 SERPs** ($2 on Scale, $1.70 on Business). Unused prepaid usage **does not roll over**, and the free plan cannot pay as you go.

## Browse AI: no-code monitoring, billed annually in credits

Browse AI is the no-code option: you train a "robot" on a page, it pulls data on a schedule or watches for changes, and it connects to Google Sheets, Airtable, Zapier, Make and webhooks.

| Plan | Price | Credits | Domains | Monitoring frequency |
| --- | --- | --- | --- | --- |
| Free | $0 | 50 a month | 2 | Hourly |
| Personal | **$19/mo billed annually ($228/yr)** | 12,000 a year (up to 12,000 pages or 600,000 rows) | 10 | Every 5 minutes |
| Professional | **$69/mo billed annually ($828/yr)** | 60,000 a year (up to 60,000 pages or 3,000,000 rows) | 50 | Every 5 minutes |
| Premium | From **$500/mo billed annually** | Custom | Unlimited | Every minute |

**How credits work:**

- **1 page = 1 credit**, or **50 rows = 1 credit** — whichever is more. A list page with 300 products therefore costs 6 credits.
- Every task uses at least 1 credit; **failed tasks are free**.
- Premium sites such as Amazon or eBay cost **2 to 10 credits per run**.
- Top-up credits: Personal **$0.024** each on annual plans ($0.030 on monthly); Professional **$0.017–$0.013** on annual plans ($0.022–$0.017 monthly), minimum 1,000 credits.
- Published cost per credit: **$0.019 on Personal**, **$0.014 to $0.011 on Professional**.

**Why 100,000 pages a month does not fit the self-serve plans:** Personal's 12,000 credits a year average 1,000 pages a month; Professional's 60,000 a year average 5,000 a month (its higher annual tiers go up to 360,000 a year, or 30,000 a month). To reach 100,000 pages a month — 1.2 million credits a year — you either buy the shortfall (1.14 million credits at $0.017–$0.013 = $19,380–$14,820 a year, or **$1,235–$1,615 a month**, on top of the $69 Professional plan) or move to **Premium, from $500 a month billed annually**, which is quoted to volume and says credit pricing starts at **$0.010 a credit**.

For 1,000 pages a month — the Free plan's 50 credits will not cover it — Personal at $19 a month (billed annually) is **$0.019 a page**, and Professional's $69 a month (billed annually) for 5,000 pages a month is **$0.0138 a page**. There is also a setup and onboarding service from $399 on Professional.

## At 1 million pages a month

| Tool | Plain HTML | JavaScript-rendered | JSON output / premium proxies |
| --- | --- | --- | --- |
| **ScrapingBee** | Startup **$99** (1M credits) | Business+ **$599** (5M credits) | Enterprise 41 **$2,399** (25M credits) |
| **Firecrawl** | Scale **$749** monthly / **$599** annual (1M credits) | Same 1 credit per page | **$4,749** — Scale plus 4M extra credits at $1 per 1,000 |
| **Apify** (compute only, 1 GB, 5 s/page = 1,388.9 CU) | **$277.78** on Starter; **$222.22** on Scale (usage incl. overage); the $180.56 Business usage sits inside the $999 plan | Same | — |
| **Browse AI** | Premium from $500/mo, custom; credits from $0.010 | — | — |

The ranking flips completely at volume. For **plain HTML**, ScrapingBee's Startup plan gives 1 million credits for **$99** — a tenth of Firecrawl's Scale plan at $749. For **JavaScript-rendered pages**, ScrapingBee's 5-credit rule pushes 1 million pages to 5 million credits, and **Business+ at $599** is now cheaper than Firecrawl's Scale at $749. Once a structured JSON extract is needed on every page, Firecrawl's 5 credits a page costs $4,749 a month at the Scale overage rate — where ScrapingBee's premium-proxy, JS-rendered 1 million pages sit at $2,399 on Enterprise 41.

Apify sits outside the per-page comparison: on its published compute rates for a 1 GB crawler at 5 seconds a page, 1 million pages is **$180–$278** of compute on the Business, Scale or Starter rates — before proxies and any per-event Actor fees. The right comparison is Apify's own Actors: 1 million Instagram results at $2.30 per 1,000 is **$2,300**.

## The traps that decide the real bill

1. **A credit is not a page everywhere.** Firecrawl's basic scrape is 1 credit a page but JSON adds 4. ScrapingBee's JavaScript rendering is 5 credits and premium proxies take it to 25. Browse AI charges 1 credit per page *or* per 50 rows, whichever is greater, and premium sites 2–10 credits a run. Apify bills CU-hours plus proxies plus per-event fees.
2. **Failed requests are billed differently.** Firecrawl does not charge for a scrape with no result or for 401/403/429 responses, but a 404 or 500 page costs 1 credit. Browse AI does not charge for failed tasks. ScrapingBee's credit rules apply to successful requests.
3. **Rollover and term.** ScrapingBee credits and Apify prepaid usage expire monthly; Firecrawl credits do not roll over except on Scale (one month); Browse AI's annual plans pay you "all credits upfront". Firecrawl's annual billing cuts 16.7% (20% on Scale); Browse AI's displayed prices are annual-billed; ScrapingBee's page shows monthly prices only, exclusive of VAT.
4. **Proxies are often the second bill.** ScrapingBee folds proxies into credits (10 or 25 credits a request); Apify charges them separately — residential bandwidth $8/GB on Starter, datacenter IPs after the 30 included, SERP proxies $2.50 per 1,000. If your target site needs residential proxies, the cheapest headline plan can shrink to a fraction of its page count.
5. **Concurrency and speed limits are part of the plan.** Firecrawl allows 5 concurrent requests on Hobby, 25 on Standard, 100 on Scale; ScrapingBee 25 to 400; Apify 32 to 256 concurrent runs. Upgrading for concurrency can cost more than the credits do.

## Which tool fits which job

- **Clean Markdown or JSON to feed an LLM:** Firecrawl — scrape, crawl, map and search share one credit pool, and structured output is a published 5 credits a page.
- **A simple scraping API with JavaScript and proxies in the price:** ScrapingBee — cheapest on plain HTML at low volume, and the 5-credit JS rule is easy to budget.
- **Ready-made scrapers for popular sites or your own code in the cloud:** Apify — an Actor marketplace with pay-per-event or pay-per-usage billing, plus proxies and storage.
- **No-code monitoring of a handful of sites into spreadsheets:** Browse AI — unlimited robots on every plan and five-minute monitoring on paid plans, but the self-serve credits are sized for thousands of pages a month, not hundreds of thousands.

This guide does not benchmark success rates, speed or legality of scraping any particular site, and does not tell you which vendor to use. Terms of service, robots.txt and data-protection rules apply to scraping regardless of the tool; re-check each vendor's pricing page before committing to a volume.

## Sources

- Firecrawl, [Pricing](https://www.firecrawl.dev/pricing) — Free 1,000 credits/month; Hobby $19 monthly / $16 annual (5,000 credits); Standard $99 / $83 (100,000); Growth $399 / $333 (500,000); Scale $749 / $599 (1,000,000); Enterprise custom; 1 credit per page on Scrape and Crawl, Map 1 credit, Search 2 credits per 10 results, Interact 2–7 credits per browser minute, JSON/Question/Highlight add 4 credits per page; failed-request rules; extra credits 1,000/$5 Hobby, 2,000 Standard, 2,500 Growth, 5,000 Scale; no rollover except Scale (one month); annual discount 16.7%/20%; concurrent browsers 2/5/25/50/100; effective 4 September 2026, checked 18 December 2026.
- ScrapingBee, [Pricing](https://www.scrapingbee.com/pricing) — Hobby $19 (100,000 credits, 25 concurrent); Freelance $49 (250,000, 50); Startup $99 (1,000,000, 100); Business $249 (3,000,000, 200); Business+ $599 (8,000,000, 400); Enterprise 14 $999 (14,000,000, 500) through Enterprise 120 $5,799 (120,000,000, 900); requests start at 1 credit, JavaScript rendering 5 credits per successful request, premium proxies 10 or 25 credits; credits valid one month and do not roll over; prices exclusive of VAT; checked 18 December 2026.
- Apify, [Pricing](https://apify.com/pricing) — Free $0 with $5 usage; Starter $19 with $19 usage at $0.20/CU; Scale $199 with $199 usage at $0.16/CU; Business $999 with $999 usage at $0.13/CU; Enterprise custom; 1 CU = 1 GB RAM/hour; pay-per-event examples Instagram Scraper $2.30 per 1,000 results and Google Trends Scraper $1 per 1,000 results plus platform usage; Website Content Crawler $0.20/CU pay-per-usage example; residential proxies $8/$7.50/$7 per GB, datacenter proxies 30 included then $1/IP on Starter, SERP proxies $2.50/$2/$1.70 per 1,000; unused usage does not roll over; max concurrent runs 5/32/128/256; checked 18 December 2026.
- Browse AI, [Pricing](https://www.browse.ai/pricing) — Free 50 credits/month, 2 domains, hourly monitoring; Personal $19/month billed annually ($228/yr, 12,000 credits/yr, 10 domains); Professional $69/month billed annually ($828/yr, 60,000 credits/yr, 50 domains); Premium from $500/month billed annually, volume credit pricing from $0.010; 1 page = 1 credit or 50 rows = 1 credit whichever is more, minimum 1 credit per task, failed tasks free, premium sites 2–10 credits per run; top-ups Personal $0.024 annual ($0.030 monthly), Professional $0.017–$0.013 annual ($0.022–$0.017 monthly), minimum 1,000 credits; cost per credit Personal $0.019, Professional $0.014–$0.011; setup services from $399; 5-minute monitoring on paid plans; checked 18 December 2026.
