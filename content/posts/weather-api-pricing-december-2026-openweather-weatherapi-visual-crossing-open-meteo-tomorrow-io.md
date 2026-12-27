---
title: "Weather API pricing in December 2026: OpenWeather One Call 1,000 calls a day free then $0.0015, WeatherAPI.com from $7 a month for 3 million calls, Visual Crossing $35 for 10 million records, Open-Meteo €29 for 1 million commercial calls — what 100,000, 1M, 10M and 100M calls cost"
description: "Five weather data providers price the same forecast in three different units: API calls (OpenWeather, WeatherAPI.com), records (Visual Crossing) and monthly call budgets (Open-Meteo). On 27 December 2026 OpenWeather's One Call v4.0 gives 1,000 free calls a day and charges $0.0015 each after that, while its fixed plans start at $40 a month for 10 million calls; WeatherAPI.com is free to 100,000 calls and $7 for 3 million, $25 for 5 million and $65 for 10 million; Visual Crossing is $35 for 10 million records or $0.0001 a record; Open-Meteo charges €29 for 1 million calls with a commercial licence; and Tomorrow.io no longer publishes a price. Worked monthly bills at four volumes, what counts as a call, and the discrepancies, checked 27 December 2026."
slug: weather-api-pricing-december-2026-openweather-weatherapi-visual-crossing-open-meteo-tomorrow-io
date: 2026-12-27
tags: weather API, OpenWeather, WeatherAPI.com, Visual Crossing, Open-Meteo, Tomorrow.io, API pricing, SaaS, December 2026
---

**Weather data is one of the few API categories where the bill for the same 10 million calls a month can be $35, $40, $65, €99 — or over $1,000.** The reason is that the five best-known providers count usage in three different units: **calls** (OpenWeather, WeatherAPI.com), **records** (Visual Crossing, where one 15-day forecast is one record but one hourly history row is also one record) and a **flat monthly call budget** (Open-Meteo).

On **27 December 2026**, the entry prices look like this. **OpenWeather** sells its One Call v4.0 as pay-as-you-go: **1,000 calls free every day**, then **$0.0015 a call**, and offers fixed monthly plans from **$40 for 10 million calls**. **WeatherAPI.com** is free for **100,000 calls a month**, then **$7 for 3 million**, **$25 for 5 million** and **$65 for 10 million**. **Visual Crossing** is **$35 a month for 10 million records** or **$0.0001 a record** on its metered plan, with **1,000 records a day free**. **Open-Meteo** is free for non-commercial use at **300,000 calls a month** and, according to dated secondary reads of its checkout, **€29 a month for 1 million calls** with a commercial licence and **€99 for 5 million**. **Tomorrow.io** has a free API plan (500 calls a day, 25 an hour) and no published paid price.

All figures below were read from the providers' own pricing and documentation pages on **27 December 2026** (checked 2026-12-27). Worked monthly costs are our arithmetic on the stated assumptions: USD unless marked EUR, list prices before VAT, a 30-day month, one call per request.

## The five providers at a glance

| Provider | Free tier | First paid step | Unit billed | Prices published? |
| --- | --- | --- | --- | --- |
| **OpenWeather** | 1,000 calls/day on One Call v4.0; separate free plan at 1,000,000 calls/month, 60/min | $0.0015 per extra call; fixed plans from $40/month (10M calls) | API call | Yes |
| **WeatherAPI.com** | 100,000 calls/month | $7/month for 3 million calls | API call | Yes |
| **Visual Crossing** | 30,000 records/month (1,000/day) | $0.0001 per record metered; $35/month for 10M records | Record | Yes (amounts shown on its blog/docs, not in the pricing table text) |
| **Open-Meteo** | 300,000 calls/month (10,000/day) for non-commercial use only | €29/month for 1M calls, commercial licence (secondary reads) | Monthly call budget | Amounts only in checkout embed |
| **Tomorrow.io** | 500 calls/day, 25/hour, non-commercial | Quote only | API call | No paid price published |

## OpenWeather: two ways to pay, and two free allowances

OpenWeather's pricing page offers two separate things.

**One Call v4.0 — pay as you go.** 1,000 API calls free every day; **$0.0015 per additional API call**; no fixed monthly fee. One subscription covers the whole One Call family: Current Weather, Hourly Weather Timeline (history since 1979, forecasts up to 48 hours), 1-Minute Forecast, Daily Weather Timeline (history since 1979, forecasts up to 18 months), 15-Minute Forecast (next 48 hours) and Weather Alerts. One Call 3.0 is still included "for compatibility with existing integrations" and is marked "soon to be deprecated".

**Fixed monthly plans.** Fixed price, no per-call charges, no overage fees, 10 million to 3 billion calls a month:

| Plan | Monthly price | Calls per minute | Calls per month | Effective cost per call |
| --- | --- | --- | --- | --- |
| Startup | **$40** | 600 | 10,000,000 | $0.000004 |
| Developer | **$180** | 3,000 | 100,000,000 | $0.0000018 |
| Professional | **$470** | 30,000 | 1,000,000,000 | $0.00000047 |
| Expert | **$1,200** | 100,000 | 3,000,000,000 | $0.0000004 |

**The free plan** is a third thing: 60 calls a minute and **1,000,000 calls a month** covering the Current Weather API, 3-hour Forecast (5 days), Air Pollution API, Weather Maps (15 layers) and Geocoding API — but not the hourly and 15-minute timelines that One Call includes. A student version adds Weather History, Statistical Weather, Accumulated Parameters, Hourly Forecast (4 days) and Daily Forecast (16 days).

**Add-ons and one-off datasets.** Weather Maps 3.0 Basic is **$250 a month** and Advanced **$565 a month**; Global Precipitation Maps and Weather Maps 2.0 are **$545 a month** each. History Bulk is **$10 per location** (hourly data since January 1979), History Forecast Bulk **$45 per location** and Solar Irradiance History Bulk **$32 per location**. Enterprise is a contract with 99.9% SLA and 200,000 calls a minute.

## WeatherAPI.com: the cheapest published monthly plans

WeatherAPI.com publishes every tier, and its free tier is 100,000 calls a month — ten times smaller than OpenWeather's free plan, but the first paid plan is $7.

| Plan | Monthly price | Calls a month | Requests per second | Forecast / history included |
| --- | --- | --- | --- | --- |
| Free | **$0** | 100,000 | 10 | 3-day forecast, past day of history; realtime, search, astronomy, IP lookup, MCP server, air quality, limited alerts and sports, maps |
| Starter | **$7** | 3,000,000 | 20 | 7-day forecast, 7 days of history, minutely rain, solar irradiance, realtime pollen, 3 team members |
| Pro+ | **$25** | 5,000,000 | 50 | 300 days ahead, a year of history, radar/satellite/lightning maps, weather along a route, marine with tides, bulk requests, 5 webhooks |
| Business | **$65** | 10,000,000 | 100 | Hourly history back to 2010, solar PV, agriculture and ET₀, climate averages and degree days, forecast models and ensembles, 99.9% uptime, IP blocking |
| Enterprise | Custom | Custom | Custom | 15-minute data, 365 days ahead, bulk history export (CSV, S3), 100% uptime SLA |

**High Volume plans** (everything in Business, more calls):

| Calls a month | Price a month | Calls a month | Price a month |
| --- | --- | --- | --- |
| 20 million | $95 | 150 million | $400 |
| 30 million | $115 | 200 million | $525 |
| 40 million | $145 | 250 million | $650 |
| 50 million | $175 | 300 million | $775 |
| 70 million | $200 | 350 million | $900 |
| 100 million | $275 | 400 million | $1,025 |
| — | — | 450 million | $1,150 |
| — | — | 500 million | $1,275 |

Other terms: yearly billing saves **10%**; every new account gets a **7-day free trial of Business**; when the monthly quota runs out the API pauses until the 1st of the next month (UTC) unless you buy a top-up (manual or automatic on paid plans) — no overage charges. UK customers pay UK VAT; businesses elsewhere with a valid VAT number are reverse-charged.

## Visual Crossing: priced by the record

Visual Crossing sells **records**, not calls. A record is one row of historical data or one complete forecast for one location: a full 15-day hourly forecast for one location counts as **one record**, while a day of hourly history for one location is **24 records**. That makes it very cheap for forecast lookups and expensive for bulk historical pulls.

| Plan | Monthly price | Records a month | Records per query | Locations per query | Notes |
| --- | --- | --- | --- | --- | --- |
| Free | **$0** | 30,000 (1,000/day) | 1,000 | 5 | 10,000 map requests/month, 1 direct user, attribution required, commercial use allowed |
| Professional | **$35** | 10,000,000 | 10,000 | 100 | 10,000 map requests/month, single concurrency, dataset scheduling, attribution required, 99.9% uptime |
| Metered | **$0.0001 per record** | Unlimited | 25,000 | 5 | 1,000 records/day free, unlimited concurrency, attribution required |
| Corporate | **$150** | Unlimited (fair use) | 25,000 | 1,000 | 1,000,000 map requests/month, 10 concurrent, 10 direct users, no attribution required, energy/agriculture/maritime elements, degree days, climate statistics, premium support |
| Enterprise | Custom | Unlimited | Custom | Custom | Priority support, unlimited users, SLA |

The plan structure is from the pricing page read on 27 December 2026. The dollar amounts above come from Visual Crossing's own documentation and blog posts ("monthly plans start at $35", "Pro ($35/mo)", "Corporate ($150/mo)", "Metered … $0.0001 per record") and a dated price tracker that read the page on 4 October 2026 — the amounts are not rendered in the comparison table text itself, so confirm at checkout.

## Open-Meteo: free for non-commercial use, €29 for a commercial licence

Open-Meteo aggregates open data from 30+ weather models (ECMWF, DWD, NOAA, Météo-France, JMA, KMA, UK Met Office and others) and is free for evaluation and non-commercial use at 600 calls a minute, 5,000 an hour, 10,000 a day and 300,000 a month, with CC BY 4.0 attribution and no uptime guarantee. Commercial use needs a subscription, which also gives a dedicated endpoint (`customer-api.open-meteo.com`), an API key and reserved servers with a 99.9% uptime target.

| Plan | Price (secondary reads) | Calls a month | Includes |
| --- | --- | --- | --- |
| Free / open-access | €0 | 300,000 (10,000/day) | Non-commercial only, no uptime guarantee |
| API Standard | **€29/month** (€319/year) | 1,000,000 | Commercial licence, forecast/AQ/elevation/flood/marine/geocoding, no daily limits |
| API Professional | **€99/month** (€1,099/year) | 5,000,000 | Adds historical weather, historical forecasts, climate, ensemble, seasonal, previous model runs, satellite radiation |
| API Enterprise | Custom | 50,000,000+ | Custom solutions, multiple keys, SLA, priority support |

**The amounts are the one caveat.** The pricing page we read compares the four plans and limits, but the euro amounts sit inside an embedded checkout and did not appear in the page text. Two independent dated reads — QuartzSpire's guide updated 7 December 2026 and a product catalogue page — both give €29 and €99 a month, and a third guide (10 December 2026) reports the same while flagging that the checkout embed could not be read directly. Treat €29 and €99 as verified secondary figures and confirm before budgeting.

Call counting has a wrinkle: a request is one call only up to **10 weather variables** and **2 weeks of data** for one location; beyond that it counts fractionally as more calls (2 weeks with 15 variables = 1.5 calls; 4 weeks = 3.0 calls).

## Tomorrow.io: free plan, no published paid price

Tomorrow.io's free API plan is limited to core endpoints, a small number of monitored locations and low request limits — per WeatherAPI.com's comparison checked 4 November 2026, **500 calls a day and 25 an hour, non-commercial use only**, with a 5-day forecast and 24 hours of history. The platform (dashboards, alerts) is not included in the free API plan.

Paid pricing is **not published**. Tomorrow.io's support article "Tomorrow.io Pricing Overview" (updated 30 November 2026) describes an API plan priced by call volume in tiers and a platform plan priced by team size, number of locations and features, and tells readers to contact sales. Tomorrow.io's older developer documentation (not updated for over five years) still shows Developer free at 1K calls a day / 30K a month, Team "starting at $23/mo" for 225K calls a month and Business "starting at $120/mo" for 90M calls a month — do not rely on those figures for a 2026 budget.

## What a month costs at four volumes

Assumptions: 30-day month, one call = one request, USD before VAT. "Cheapest self-serve option that covers the volume" — annual billing excluded except where noted; Open-Meteo is in EUR because it prices in euro.

| Monthly volume | OpenWeather | WeatherAPI.com | Visual Crossing | Open-Meteo |
| --- | --- | --- | --- | --- |
| **100,000 calls** | One Call PAYG: 70,000 × $0.0015 = **$105** (or free plan within 1M/month for current + 3-hour forecast) | **$0** (Free: 100,000) | Free 30,000 records, then 70,000 × $0.0001 = **$7** metered, or $35 Professional | **€29** commercial (Standard); free if non-commercial |
| **1,000,000 calls** | One Call PAYG: 970,000 × $0.0015 = **$1,455**; fixed Startup plan **$40** (10M) | **$7** (Starter: 3M) | Professional **$35** (10M records) or metered $100 | **€29** (Standard: 1M) |
| **10,000,000 calls** | Startup **$40** (10M) or Developer $180 (100M) | Business **$65** (10M) | Professional **$35** (10M records) or metered $1,000 | No self-serve tier: Professional covers 5M, next is Enterprise (50M+) |
| **100,000,000 calls** | Developer **$180** (100M) | High Volume 100M **$275** | Corporate **$150** (unlimited fair use) or metered $10,000 | Enterprise, quote only |

Read that table carefully: it compares different things at the edges. A Visual Crossing "record" is not a call — 100,000 forecast lookups are 100,000 records, but 100,000 hourly history calls that each return a day of data are 2.4 million records. OpenWeather's $40 Startup plan is a different API bundle from the per-call One Call v4.0, so the $1,455 and $40 figures at 1 million calls are not the same product. And OpenWeather's separate free plan (1,000,000 calls a month, 60 a minute, current weather and 3-hour forecast only) means a small app can sit at **$0** without touching One Call.

## Cost per million calls on the fixed plans

| Provider and plan | Price a month | Calls included | Cost per 1 million calls |
| --- | --- | --- | --- |
| OpenWeather Startup | $40 | 10,000,000 | **$4.00** |
| OpenWeather Developer | $180 | 100,000,000 | **$1.80** |
| OpenWeather Professional | $470 | 1,000,000,000 | **$0.47** |
| OpenWeather Expert | $1,200 | 3,000,000,000 | **$0.40** |
| OpenWeather One Call v4.0 pay-as-you-go (after 1,000 free a day) | $0.0015 per call | — | **$1,500** |
| WeatherAPI.com Starter | $7 | 3,000,000 | **$2.33** |
| WeatherAPI.com Pro+ | $25 | 5,000,000 | **$5.00** |
| WeatherAPI.com Business | $65 | 10,000,000 | **$6.50** |
| WeatherAPI.com High Volume 100M | $275 | 100,000,000 | **$2.75** |
| WeatherAPI.com High Volume 500M | $1,275 | 500,000,000 | **$2.55** |
| Visual Crossing Professional | $35 | 10,000,000 records | **$3.50** |
| Visual Crossing Corporate | $150 | unlimited (fair use) | — |
| Open-Meteo Standard | €29 | 1,000,000 | **€29.00** |
| Open-Meteo Professional | €99 | 5,000,000 | **€19.80** |

Two break-evens are worth keeping in mind. **OpenWeather's One Call pay-as-you-go against its own Startup plan**: $40 ÷ $0.0015 = 26,667 calls, plus the 30,000 free calls a month from the 1,000-a-day allowance, so One Call pay-as-you-go stays cheaper than $40 until roughly **57,000 calls a month** — after that a fixed plan or a competitor's per-call plan is cheaper. **WeatherAPI.com's Starter against Pro+**: $7 for 3 million is $2.33 per million, while $25 for 5 million is $5.00 per million; if 3 million is enough, Starter beats every larger tier on unit price.

## What counts as a call (or a record)

| Provider | Unit | What counts | What does not count |
| --- | --- | --- | --- |
| OpenWeather | API call | Each request across the One Call family; fixed plans have no per-call charge | First 1,000 calls a day on One Call v4.0 |
| WeatherAPI.com | API call | Each HTTP request to the API server | Calls beyond the quota are refused until the month resets unless you top up |
| Visual Crossing | Record | Each row of history data (24 per day per location for hourly) or one complete forecast for a location (a full 15-day forecast is one record) | — |
| Open-Meteo | API call | One request up to 10 variables and 2 weeks for one location; beyond that, fractional multiples | — |
| Tomorrow.io | API call | Each request to an API endpoint (free plan 500/day, 25/hour) | — |

## Discrepancies and points to watch

- **OpenWeather shows two free allowances on the same page.** One Call v4.0 says "1,000 free API calls every day" then $0.0015 per call; the "Free Weather API access" block says 60 calls a minute, 1,000,000 calls a month for Current Weather, 3-hour Forecast (5 days), Air Pollution, Weather Maps (15 layers) and Geocoding. They are different bundles: the monthly million does not include the One Call timelines.
- **One Call 3.0 is still listed but "soon to be deprecated".** OpenWeather says One Call v4.0 includes 3.0 for compatibility with existing integrations. New builds should use v4.0.
- **OpenWeather prices exclude VAT** ("VAT is not included", per the detailed price page) and the effective cost per call figures are calculated on the full monthly allowance.
- **Visual Crossing's dollar amounts are not in the pricing table text.** The plan and feature table we read on 27 December 2026 carries no dollar figures; the $35, $150 and $0.0001 figures come from Visual Crossing's own blog and documentation and from a price tracker that read the page on 4 October 2026.
- **Visual Crossing's free tier is 30,000 records a month, not 30,000 calls.** A single 15-day forecast is one record, so 30,000 records is 30,000 locations a day; but hourly history eats the allowance at 24 records per location per day.
- **Open-Meteo's euro amounts are secondary.** The pricing page lists the four plans and limits, but the amounts sit in an embedded checkout; €29 (Standard, 1M calls) and €99 (Professional, 5M calls) come from two dated secondary reads (7 December 2026) and a third guide that flagged the same unreadable embed on 10 December 2026.
- **Open-Meteo's free tier is not for commercial use.** Commercial use needs the paid licence, even at small volume; the free endpoint is also capped at 10,000 calls a day and carries no uptime guarantee.
- **Tomorrow.io's paid price is not public.** The current support article (updated 30 November 2026) directs buyers to sales; the older developer page listing $23 and $120 a month plans is more than five years old, and tomorrow.io/pricing returned a 404 when checked on 27 December 2026.
- **WeatherAPI.com free plan allows commercial use** (per its feature table), but the 3-day forecast and one day of history may be too thin for production; the Starter plan adds a 7-day forecast and 7 days of history for $7.
- **Currency and tax.** WeatherAPI.com adds UK VAT for UK customers and applies the reverse charge for businesses elsewhere with a valid VAT number; OpenWeather prices are in USD; Visual Crossing quotes USD; Open-Meteo prices in euro.

## Sources

- OpenWeather, [Weather API pricing](https://openweathermap.org/price) and [Fixed-price monthly plans: detailed comparison](https://openweathermap.org/full-price) — One Call v4.0 1,000 calls/day free then $0.0015; Startup $40 (10M, 600/min), Developer $180 (100M, 3,000/min), Professional $470 (1B, 30,000/min), Expert $1,200 (3B, 100,000/min); free plan 60/min, 1,000,000/month; weather maps $250 and $565; History Bulk $10, History Forecast Bulk $45, Solar Irradiance History Bulk $32 per location; VAT not included; checked 2026-12-27.
- WeatherAPI.com, [Weather API pricing](https://www.weatherapi.com/pricing) — Free 100,000/month; Starter $7 (3M); Pro+ $25 (5M); Business $65 (10M); high volume 20M $95 to 500M $1,275; yearly save 10%; 7-day Business trial; quota pause and top-ups; requests per second; UK VAT and reverse charge; checked 2026-12-27.
- Visual Crossing, [Weather data and weather API pricing and plans](https://www.visualcrossing.com/weather-data-pricing/) — Free 30,000 records/month (1,000/day), Professional 10M records, Metered unlimited, Corporate unlimited fair use, plan limits, map request limits, locations per query, attribution, uptime; checked 2026-12-27.
- Visual Crossing, [What will my weather data cost?](https://www.visualcrossing.com/resources/blog/what-will-my-weather-data-cost/) and [Understanding and optimising the Visual Crossing Weather metered plan](https://www.visualcrossing.com/resources/documentation/weather-data/understanding-and-optimizing-the-visual-crossing-weather-pay-as-you-go-plan/) (23 April 2026) — $0.0001 per record, first 1,000 records a day free, $35 Professional and $150 Corporate, a 15-day forecast counts as one record, hourly history rows count individually; checked 2026-12-27.
- PriceTrack, [Visual Crossing Weather pricing](https://pricetrack.dev/products/visual-crossing-weather) — dated read of 4 October 2026: Professional $35/mo ($420/yr), Metered $0.0001/record, Corporate $150/mo ($1,800/yr); checked 2026-12-27.
- Open-Meteo, [Pricing](https://open-meteo.com/en/pricing) — free/open-access limits (600/min, 5,000/hour, 10,000/day, 300,000/month, non-commercial), API Standard 1M, API Professional 5M, API Enterprise 50M+; 99.9% uptime target; call counting (10 variables, 2 weeks, fractional counts); attribution CC BY 4.0; checked 2026-12-27.
- QuartzSpire, [Weather APIs by free allowance and first paid plan](https://quartzspire.com/guides/software/weather-apis-by-free-allowance-and-first-paid-plan/) (7 December 2026) — Open-Meteo API Standard €29 and API Professional €99 a month; Visual Crossing $35, $0.0001, $150; Tomorrow.io paid pricing by contact; checked 2026-12-27.
- ProductsFor.me, [Open-Meteo](https://productsfor.me/product/discovered-9062de724650ef9cb797bd73) — API Standard €29/month (€319/year), API Professional €99/month (€1,099/year); checked 2026-12-27.
- Tomorrow.io, [Pricing overview](https://support.tomorrow.io/hc/en-us/articles/23554984091156-Tomorrow-io-Pricing-Overview) (updated 30 November 2026) — API plan priced by call volume, platform plan by team size and locations, payment by contact to sales; free plan is API only; checked 2026-12-27.
- WeatherAPI.com, [WeatherAPI.com vs Tomorrow.io](https://www.weatherapi.com/compare/tomorrow-io/) (checked 4 November 2026) — Tomorrow.io free plan 500 calls/day, 25/hour, non-commercial; paid plans quoted by sales; checked 2026-12-27.
- Tomorrow.io, [Plan and API keys](https://docs.developer.tomorrow.io/docs/your-account) (developer docs, not updated for over five years) — historical Developer/Team/Business figures ($23/mo, $120/mo), used only to flag outdated third-party copies; checked 2026-12-27.

## Related guides

More API and developer-tool pricing: [AI search API pricing: Exa, Tavily, Brave, Serper](/blog/ai-search-api-pricing-exa-tavily-brave-serper-2026/), [Web scraping API cost: Firecrawl, Apify, ScrapingBee, Browse AI](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/), [LLM API pricing per million tokens, December 2026](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [Embedding and rerank API pricing, December 2026](/blog/embedding-rerank-api-pricing-december-2026-openai-gemini-cohere-voyage-jina-mistral/), [Document OCR API cost: Textract, Google, Mistral, Reducto](/blog/document-ocr-api-cost-2026-textract-google-mistral-reducto/), [AI transcription cost: AssemblyAI, Deepgram, Google, OpenAI](/blog/ai-transcription-cost-2026-assemblyai-deepgram-google-openai/) and [Micro-SaaS running costs: three stacks](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
