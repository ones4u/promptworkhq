---
title: "Screenshot API pricing in December 2026: ApiFlash $7 for 1,000, ScreenshotAPI.net $15 for 2,000, ScreenshotOne $17 for 2,000, Microlink $19, Urlbox $19 (thumbnails only), Browserless $35 monthly — what 1,000, 10,000, 50,000 and 100,000 screenshots cost"
description: "Screenshot APIs bill in screenshots, credits, renders, requests or 30-second browser units, and that decides which one is cheapest at your volume. On 27 December 2026 the official pages showed ApiFlash $7 for 1,000 screenshots (20 requests a second on every plan), ScreenshotAPI.net $15 for 2,000 credits (one credit per standard screenshot), ScreenshotOne $17 for 2,000 (only successful, uncached renders count), Urlbox $19 for 2,000 renders on Lo-Fi but thumbnails of third-party sites only and $49 for 5,000 on Hi-Fi, Microlink $19 for 2,000 requests, and Browserless $35 monthly ($25 annual) for 20,000 units of up to 30 seconds of browser time. Worked monthly costs at four volumes, what one unit really buys, and the discrepancies — checked 27 December 2026."
slug: screenshot-api-pricing-december-2026-screenshotone-urlbox-apiflash-screenshotapi-microlink-browserless
date: 2026-12-27
tags: screenshot API, ScreenshotOne, Urlbox, ApiFlash, ScreenshotAPI.net, Microlink, Browserless, API pricing, SaaS, December 2026
---

**Two screenshot APIs priced at $35 a month can mean 10,000 screenshots or 20,000 units — and a third at $17 can be cheaper per screenshot than a $7 plan once you read what a "screenshot" is.** On **27 December 2026** the cheapest published entry points were **ApiFlash at $7 a month for 1,000 screenshots** and **ScreenshotAPI.net at $15 for 2,000 credits**, followed by **ScreenshotOne at $17 for 2,000** and **Urlbox and Microlink at $19** (Urlbox's Lo-Fi plan is for thumbnails of sites you own). **Browserless** is a headless-browser API rather than a screenshot-only one: **$0 for 1,000 units a month, $35 a month ($25 billed annually) for 20,000 units**, where one unit is up to **30 seconds of browser time**.

At **10,000 screenshots a month**, ApiFlash (Medium, $35) and Browserless (20,000 units, $35 monthly or $25 annual) are the cheapest, followed by ScreenshotAPI.net ($39), Microlink Plus ($59), ScreenshotOne Growth ($79) and Urlbox Ultra ($99). At **100,000 a month**, ApiFlash is **$180**, ScreenshotAPI.net **$199**, Microlink **$399**, ScreenshotOne **$459** (Scale plus 50,000 extra screenshots at $0.004), Urlbox about **$792** on Business, and Browserless **$200 monthly or $140 annual** if one screenshot is one unit — or up to **$500 monthly** if each capture needs a 15-second browser session.

Everything below was read from the providers' own pricing pages on **27 December 2026** (checked 2026-12-27). Prices are USD list prices before tax, monthly billing unless stated. Costs per 1,000 and the worked monthly totals are our arithmetic; where a tier price came from a dated third-party read rather than the vendor's page text, that is flagged.

## The six providers at a glance

| Provider | Free tier | Entry paid plan | Included at entry | Billing unit |
| --- | --- | --- | --- | --- |
| **ApiFlash** | 100 screenshots/month | **$7/month** (Lite) | 1,000 screenshots | Screenshot |
| **ScreenshotAPI.net** | 100 credits/month | **$15/month** (Essential) | 2,000 credits | Credit (1 per standard screenshot) |
| **ScreenshotOne** | 100 free screenshots (trial wording; FAQ says per month) | **$17/month** (Basic) | 2,000 screenshots | Screenshot (successful, uncached) |
| **Urlbox** | 7-day trial, no free plan | **$19/month** (Lo-Fi) | 2,000 renders (thumbnails only) | Render |
| **Microlink** | 5 requests/day | **$19/month** (Hobby) | 2,000 requests | Request (any endpoint) |
| **Browserless** | 1,000 units/month (~8 browser hours) | **$35/month** (Prototyping) or $25 annual | 20,000 units (up to 30 seconds each) | Unit = up to 30s of browser time |

## ApiFlash: the cheapest per screenshot, one rate limit for everyone

| Plan | Price a month | Screenshots a month | Cost per 1,000 |
| --- | --- | --- | --- |
| Free | $0 | 100 | — |
| Lite | **$7** | 1,000 | $7.00 |
| Medium | **$35** | 10,000 | $3.50 |
| Large | **$180** | 100,000 | $1.80 |
| Enterprise | Custom | Millions | Custom |

Features on every plan include PNG/JPEG/WebP, full-page and mobile screenshots, ad blocking, cookie-banner hiding, S3 export and HTTPS endpoints. The unusual term is the rate limit: **20 requests a second (1,200 a minute) on every plan, free plan included**, with up to 400 requests queued instead of rejected and no concurrency limit. For batch jobs, that throughput is often worth more than a small per-render price difference.

## ScreenshotAPI.net: credits with multipliers

| Plan | Price a month | Credits a month | Requests per minute | Cost per 1,000 credits | Overage |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 100 | 10 | — | None allowed |
| Essential | **$15** | 2,000 | 30 | $7.50 | None allowed |
| Startup | **$39** | 10,000 | 60 | $3.90 | $5 per 650 credits, up to 5,000 (max 15,000/month) |
| Growth | **$69** | 40,000 | 100 | $1.73 | $5 per 1,450 credits, up to 20,000 (max 60,000/month) |
| Business | **$199** | 125,000 | 150 | $1.59 | $5 per 1,600 credits, up to 62,500 (max 187,500/month) |

Annual billing is charged as **10 months** (two months free). One credit pays for one standard screenshot, but **premium proxies cost +4 credits, the CAPTCHA solver +3 and GPU rendering +2**. Failed captures do not use credits. Every plan includes unlimited team members, full-page and element capture, PDF, stealth mode, MCP server and integrations (Zapier, Make, n8n, Slack, Google Sheets).

## ScreenshotOne: only successful, uncached renders count

| Plan | Price a month | Screenshots a month | Requests per minute | Extra screenshot | Cost per 1,000 |
| --- | --- | --- | --- | --- | --- |
| Basic | **$17** | 2,000 | 40 | $0.009 | $8.50 |
| Growth | **$79** | 10,000 | 80 | $0.006 | $7.90 |
| Scale | **$259** | 50,000 | 150 | $0.004 | $5.18 |

ScreenshotOne states that **only screenshots that are successfully rendered and not served from cache count** — failed renders (HTTP, browser or network errors) and cache hits do not. Extra usage is charged only if you enable it, and a monthly hard limit caps it. Growth adds IP-location choice, scrolling screenshots and video generation; Scale adds GPU rendering, priority support and wire transfer. The price list does not show annual billing; third-party reviews report two months free on annual plans.

## Urlbox: read the plan names before comparing

| Plan | Price a month | Renders a month | Cost per 1,000 | Third-party sites | Requests per minute | Timeout / file limit |
| --- | --- | --- | --- | --- | --- | --- |
| Lo-Fi | **$19** | 2,000 | $9.50 | **Thumbnails only** (low quality; sites you own) | 30 | 30 s / 2.5 MB |
| Hi-Fi | **$49** | 5,000 | $9.80 | Most | 60 | 90 s / 10 MB |
| Ultra | **$99** | 15,000 | $6.60 | All (stealth) | 250 | 300 s / no limit |
| Business | **$498** ($495 base, then $3 per 1,000 renders) | 1,000 included, then per 1,000 | — | All | 1,000 | 300 s / no limit |
| Enterprise | From $3,000 | Custom | — | All | No limit | No limit |

Urlbox has **no free plan** — a 7-day free trial with no card. Its FAQ says the annual Lo-Fi plan works out at "just over $4/month". Over-quota usage automatically moves you to the next tier. A **render** is not always one screenshot: one render is used for each 30-second period a request takes, for each 5 MB of file size; GPU acceleration uses twice the renders; a CAPTCHA solved on Urlbox's keys costs 3 renders; a managed proxy costs 2× to 50× depending on the proxy. Render Links are cached for 30 days and cached requests do not count. There is a "$100 10K guarantee": if you are not happy with your first 10,000 screenshots, Urlbox refunds up to $100. Prices exclude VAT.

## Microlink: one request is one request, any endpoint

| Plan | Price a month | Requests a month | Concurrent requests | Cost per 1,000 |
| --- | --- | --- | --- | --- |
| Free | $0 | 5 a day | 2 | — |
| Hobby | **$19** | 2,000 | 5 | $9.50 |
| Plus | **$59** | 10,000 | 10 | $5.90 |
| Pro | **$99** | 25,000 | 25 | $3.96 |
| Growth | **$399** | 300,000 | 50 | $1.33 |
| Scale | **$749** | 750,000 | 100 | $1.00 |

Microlink bills **any API call** — screenshot, PDF, metadata, markdown, insights — as one request, and cache hits do not count. There are no overage fees: at 100% of the quota requests pause until the next billing cycle. Paid plans carry a 99.9% uptime SLA. Annual billing with a 10% discount exists only on Business and Enterprise contracts; the self-serve tiers are card-only monthly. On its own page we read the Free (5/day) and Hobby ($19 for 2,000) tiers; the Plus, Pro, Growth and Scale amounts come from URLBooth's read of the same pricing page on 24 December 2026, and Microlink's documentation (updated 24 December 2026) confirms the tier quotas (2,000 / 10,000 / 25,000 / 300,000 / 750,000).

## Browserless: browser time by the 30-second unit

| Plan | Monthly billing | Annual, per month | Units a month | Browser hours | Concurrent (monthly / annual) | Overage per unit |
| --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | ~8 | 2 / 2 | Requests pause |
| Prototyping | **$35** | **$25** | 20,000 | ~165 | 5 / 10 | $0.0020 |
| Starter | **$200** | **$140** | 180,000 | ~1,500 | 30 / 40 | $0.0017 |
| Scale | **$500** | **$350** | 500,000 | ~4,150 | 80 / 100 | $0.0015 |
| Enterprise | Custom | Custom | Custom | Custom | Custom | Custom |

One unit is **up to 30 seconds of browser time**; a 2-minute session uses 4 units. A CAPTCHA solve costs 10 units, residential proxy bandwidth 6 units/MB and datacenter proxy 2 units/MB (your own proxy uses none). CAPTCHA solving is included even on the free plan. Annual billing saves up to 30% and adds concurrency. Browserless's own worked example: with session reuse a page takes about 15 seconds, so 1 million page loads is about 4,170 browser hours or 500,000 units — the Scale plan at **$350 a month billed annually ($500 monthly)**.

## What a month costs at four volumes

Assumptions: one screenshot = one billed unit (one screenshot, credit, render or request; for Browserless, one unit per capture), single monthly billing, USD before tax, cheapest self-serve plan that covers the volume including listed overage. Real pages that take longer than 30 seconds, need proxies or CAPTCHA, or use GPU will cost more at Urlbox and Browserless.

| Volume a month | ApiFlash | ScreenshotAPI.net | ScreenshotOne | Urlbox | Microlink | Browserless |
| --- | --- | --- | --- | --- | --- | --- |
| **1,000** | **$7** (Lite) | $15 (Essential, 2,000) | $17 (Basic, 2,000) | $19 (Lo-Fi, 2,000; thumbnails only) | $19 (Hobby, 2,000) | $0 (Free, 1,000 units) |
| **10,000** | **$35** (Medium) | $39 (Startup) | $79 (Growth) | $99 (Ultra, 15,000) | $59 (Plus) | **$35 monthly / $25 annual** (Prototyping, 20,000 units) |
| **50,000** | $180 (Large, 100,000) | $104 (Growth $69 + 10,000 overage credits at $5 per 1,450) — or $199 Business (125,000) | $259 (Scale) | $200 per URLBooth's 24 Dec 2026 read (Business/overage route) | $399 (Growth, 300,000) | $200 monthly / $140 annual (Starter, 180,000 units) |
| **100,000** | **$180** (Large) | $199 (Business, 125,000) | $459 (Scale $259 + 50,000 extra at $0.004) | ~$792 (Business: $495 base + 99 × $3 per 1,000 renders) | $399 (Growth) | $200 monthly / $140 annual if 1 unit per capture; up to $500 monthly / $350 annual at 4 units per capture |

Notes on the table:

- **Browserless's number depends entirely on how long each capture takes.** At one unit per capture 100,000 screenshots is 100,000 units, which fits Starter (180,000 units, $200 monthly / $140 annual). At the 15-seconds-per-page session figure Browserless uses in its own example, 100,000 pages is 400,000 units, which needs Scale ($500 monthly / $350 annual).
- **Urlbox at 50,000 is a third-party figure.** URLBooth's comparison (24 December 2026) puts Urlbox at $200 for 50,000; our own arithmetic on Business ($495 base + $3 per 1,000 renders) gives about $642 for 50,000 and $792 for 100,000. Urlbox's pricing page does not list an Ultra overage rate.
- **ScreenshotAPI.net at 50,000 uses overage.** Growth includes 40,000 credits; the next 10,000 come in $5 packs of 1,450 credits (7 packs = $35). Above 13,900 credits a month Growth costs less than Startup, and above 60,000 the page says move to Business.
- **ScreenshotOne at 100,000 needs extra usage enabled.** Scale includes 50,000 at $0.004 each thereafter, capped by your monthly hard limit.

## What one unit really buys

| Provider | One screenshot costs | When it costs more | What is free |
| --- | --- | --- | --- |
| ScreenshotOne | 1 screenshot | Failed renders and cache hits do not count; screenshots of error pages taken with `ignore_host_errors` count | Cached screenshots |
| Urlbox | 1 render | +1 render per 30 s of render time, +1 per 5 MB of output, GPU 2×, managed proxies 2×–50×, CAPTCHA on Urlbox keys 3 renders | Cached Render Links (30 days), failed requests |
| ApiFlash | 1 screenshot | No multipliers documented; repeating failing calls is rate-limited | Cached results (TTL up to 30 days) |
| ScreenshotAPI.net | 1 credit | Premium proxies +4, CAPTCHA solver +3, GPU +2 | Failed captures |
| Microlink | 1 request | One request is any endpoint call (screenshot, PDF, metadata, markdown); a detached request counts twice | Cache hits |
| Browserless | 1 unit (up to 30 s) | Reconnect = new unit; residential proxy 6 units/MB, datacenter 2 units/MB; CAPTCHA 10 units | Your own proxy uses no units |

## Discrepancies and points to watch

- **ScreenshotAPI.net prices moved.** Older third-party comparison tables (for example RenderScreenshot, updated 15 October 2026) list $9 Essential, $29 Startup and $175 Business, and one page notes struck-through higher prices ($20, $35, $200). The official page on 27 December 2026 says "paid plans from $15" and lists Essential $15 / Startup $39 / Growth $69 / Business $199, with annual billing at 10 months. Two December 2026 reviews (7 and 9 December) agree with the official figures.
- **Microlink's plan structure changed.** A price guide checked on 30 September 2026 still lists a free plan of 25 requests a day and "Pro $49/mo for 46,000 requests". The official page on 27 December 2026 shows 5 requests a day and a Hobby plan at $19 for 2,000, with a slider from 2K to 750K. Treat older figures as out of date.
- **ScreenshotOne's free offer is worded two ways on its own page.** The pricing header says "Try all the features with 100 free screenshots", while the FAQ says "you can take up to 100 screenshots of any URL for free per month". A third-party review calls it a one-time 100-render trial. Annual billing (two months free) is reported by third parties but was not on the page text we read.
- **Urlbox's Lo-Fi is not a general-purpose screenshot plan.** It costs $19 for 2,000 renders, but the page restricts it to "screenshots of sites you own" and low-quality thumbnails of third-party sites; third-party screenshots broadly start at Hi-Fi ($49 for 5,000) and "capture any webpage" at Ultra ($99 for 15,000). The Business card shows both "$498/month" and "$495 base, then $3 per 1,000 renders" — the $3 difference matches the 1,000 renders the feature table lists as included.
- **Browserless's page defaults to annual prices.** The pricing page shows $25 / $140 / $350 a month (billed annually); the monthly prices are **$35 / $200 / $500**, from Browserless's own pricing file and FAQ. Annual billing adds concurrency (+5, +10, +20). Its unit is browser time, not screenshots, so a single page that takes 40 seconds costs two units.
- **Vendor-run benchmarks are not neutral.** Several "best screenshot API" comparisons are published by vendors in the category (Microlink, RenderScreenshot, URLBooth, Shotkiln); their pricing tables are useful as dated cross-checks, but check the vendor's own page before buying.
- **Everything excludes VAT.** Urlbox states prices exclude VAT; the others show list prices that may attract tax or currency conversion at checkout.
- **Rate limits differ sharply.** ApiFlash allows 20 requests a second (1,200 a minute) on every plan including Free; ScreenshotAPI.net ranges from 10 a minute (Free) to 150 (Business); ScreenshotOne from 40 (Basic) to 150 (Scale); Urlbox from 30 (Lo-Fi) to 1,000 (Business); Microlink throttles by concurrent requests (5 to 100) rather than per-minute rate; Browserless limits concurrent browsers (2 to 100).

## Sources

- ScreenshotOne, [Pricing](https://screenshotone.com/pricing/) — Basic $17 (2,000 screenshots, 40 req/min, $0.009 extra), Growth $79 (10,000, 80 req/min, $0.006), Scale $259 (50,000, 150 req/min, $0.004, GPU, priority support), 100 free screenshots, only successful non-cached renders count, extra usage capped by hard limit, FAQ free-tier wording; checked 2026-12-27.
- Urlbox, [Screenshot API pricing](https://urlbox.com/pricing) — Lo-Fi $19 (2,000 renders, $9.50/1,000, thumbnails), Hi-Fi $49 (5,000, $9.80/1,000, 60 req/min), Ultra $99 (15,000, $6.60/1,000, 250 req/min), Business $498 ($495 base + $3 per 1,000 renders, 1,000 req/min), Enterprise from $3,000, 7-day trial, render multipliers, cache 30 days, $100 10K guarantee, prices exclude VAT, annual Lo-Fi "just over $4/month"; checked 2026-12-27.
- ApiFlash, [Pricing](https://apiflash.com/pricing) — Free 100/month, Lite $7 (1,000), Medium $35 (10,000), Large $180 (100,000), Enterprise custom, 20 req/s (1,200/min) on every plan, queue up to 400, no concurrency limit; checked 2026-12-27.
- ScreenshotAPI.net, [Pricing](https://www.screenshotapi.net/pricing) — Free 100 credits (10 req/min), Essential $15 (2,000, 30 req/min, $7.50/1,000), Startup $39 (10,000, 60 req/min, $3.90/1,000, overage $5 per 650), Growth $69 (40,000, 100 req/min, $1.73/1,000, overage $5 per 1,450), Business $199 (125,000, 150 req/min, $1.59/1,000, overage $5 per 1,600), annual = 10 months, credit multipliers (premium proxies +4, CAPTCHA +3, GPU +2), failed captures free; checked 2026-12-27.
- Microlink, [Pricing](https://microlink.io/pricing) — Free 5 requests/day, 2 concurrent; Hobby $19/month for 2,000 requests, 5 concurrent; monthly quota range 2K–750K; Hobby/Plus/Pro/Growth/Scale self-serve by card; cache hits free; no overage fees; 99.9% SLA on paid plans; checked 2026-12-27.
- Microlink, [Rate limit (docs)](https://microlink.io/docs/api/basics/rate-limit) (last updated 24 December 2026) — plan quotas Hobby 2,000, Plus 10,000, Pro 25,000, Growth 300,000, Scale 750,000 and concurrency 5/10/25/50/100; request timeout 30/30/60/90/90 s; detached request counts twice; checked 2026-12-27.
- URLBooth, [Screenshot API pricing compared: 13 APIs at 50,000 a month](https://urlbooth.com/compare) (last updated 24 December 2026) — Microlink plan prices (Starter $4/1,000; Hobby $19/2,000; Plus $59/10,000; Pro $99/25,000; Growth $399/300,000; Scale $749/750,000) and Urlbox at $200 for 50,000; checked 2026-12-27.
- Browserless, [Pricing](https://www.browserless.io/pricing) and [Pricing (machine-readable)](https://www.browserless.io/pricing.md) — Free 1,000 units/month (~8 hours), Prototyping $35 monthly/$25 annual (20,000 units, 165 hours), Starter $200/$140 (180,000 units, 1,500 hours), Scale $500/$350 (500,000 units, 4,150 hours), annual saves up to 30% and adds concurrency, unit = up to 30 seconds, CAPTCHA 10 units, residential proxy 6 units/MB, datacenter 2 units/MB, overage $0.0020/$0.0017/$0.0015 per unit, 1 million page loads example; checked 2026-12-27.
- RenderScreenshot, [Screenshot API pricing comparison: 10 vendors](https://renderscreenshot.com/blog/screenshot-api-pricing-comparison) (updated 15 October 2026) — older ScreenshotAPI.net prices ($9/$29/$175), Urlbox at $795 for 100,000 and $200 for 50,000, billing-unit notes; used only to flag discrepancies; checked 2026-12-27.
- Planene, [Best screenshot APIs 2026: 5 compared](https://planene.com/guides/devops/best-screenshot-apis/) (7 December 2026) and AI Tool Lab, [Screenshot API pricing 2026](https://www.aitoolbox.hk/articles/best-screenshot-api-pricing-2026-screenshotone-vs-urlbox-vs-apiflash-vs-screenshotapi-net/) (9 December 2026) — third-party cross-checks of the December 2026 tiers; checked 2026-12-27.
- iTechGuides, [Microlink pricing in 2026](https://www.itechguides.com/products/microlink/pricing/) (checked 30 September 2026) — older Microlink free 25/day and Pro $49/46,000 figures, used only to flag the discrepancy; checked 2026-12-27.

## Related guides

More API and infrastructure pricing: [Web scraping API cost: Firecrawl, Apify, ScrapingBee, Browse AI](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/), [AI browser agents cost: Browser Use, Browserbase, Manus](/blog/ai-browser-agents-cost-browser-use-browserbase-manus-2026/), [Image CDN and image optimisation pricing, December 2026](/blog/image-cdn-image-optimisation-pricing-december-2026-cloudflare-images-cloudinary-imgix-imagekit/), [PDF generation API pricing, December 2026](/blog/pdf-generation-api-pricing-december-2026-docraptor-pdfshift-apitemplate-pdfmonkey/), [Document OCR API cost: Textract, Google, Mistral, Reducto](/blog/document-ocr-api-cost-2026-textract-google-mistral-reducto/), [CDN pricing, December 2026](/blog/cdn-pricing-december-2026-cloudflare-cloudfront-bunny-fastly-google-cloud-per-gb-flat-plans-1tb-10tb/) and [Vector database cost for RAG](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/).
