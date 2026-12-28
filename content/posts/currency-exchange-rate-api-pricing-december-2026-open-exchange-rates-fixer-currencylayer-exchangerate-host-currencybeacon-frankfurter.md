---
title: "Currency exchange rate API pricing in December 2026: Open Exchange Rates $12, Fixer, currencylayer and exchangerate.host from $14.99, CurrencyBeacon $10 — and the free Frankfurter API"
description: "A live exchange rate API costs $0 at small volumes and between $10 and $99 a month at most practical volumes. Open Exchange Rates starts at $12 for 10,000 requests (1,000 a month free), Fixer, currencylayer and exchangerate.host at $14.99 for 10,000, CurrencyBeacon at $10 for 50,000 (5,000 free), and Open Exchange Rates' Unlimited plan is $97. At 1,000,000 requests a month Open Exchange Rates stays at $97, CurrencyBeacon's Professional plan is $599, and the three APILayer-rate APIs come to $499.95 each once overage is added. Frankfurter is free, open source and built on central bank reference rates. Here is the full rate card, the cost of 1,000 to 1,000,000 requests, refresh frequencies and where the pages disagree."
slug: currency-exchange-rate-api-pricing-december-2026-open-exchange-rates-fixer-currencylayer-exchangerate-host-currencybeacon-frankfurter
date: 2026-12-28
tags: exchange rate API, currency API, forex, Open Exchange Rates, Fixer, currencylayer, exchangerate.host, CurrencyBeacon, Frankfurter, SaaS pricing, December 2026
---

**Exchange rate APIs look like one-trick products at almost identical prices — until you check what a "request" buys and how fresh the rate is.** **Open Exchange Rates** charges **$12 a month for 10,000 requests** and **$97 for unlimited** requests (1,000 a month free, hourly updates); **Fixer**, **currencylayer** and **exchangerate.host** each start at **$14.99 for 10,000** after a 100-request free tier; **CurrencyBeacon** starts at **$10 for 50,000** requests after a free tier of **5,000**; and **Frankfurter** is free, open source and carries no API key at all.

At volume the pictures split. For **1,000,000 requests a month**, our arithmetic on list prices gives **$97 on Open Exchange Rates Unlimited** (5-minute updates, no request limit), **$499.95 on Fixer, currencylayer and exchangerate.host** once their $0.00079992 overage is added, and **$599 on CurrencyBeacon Professional** (2,000,000 requests, real-time updates). At **100,000 requests a month**, Open Exchange Rates Enterprise is **$47**, Fixer, currencylayer and exchangerate.host are **$59.99** each, and CurrencyBeacon is **$99** — while CurrencyBeacon Basic gives 50,000 requests for **$10**.

Everything below was checked on **28 December 2026** against the providers' own pricing pages — openexchangerates.org/signup and its support guide, fixer.io/pricing, currencylayer.com/pricing, exchangerate.host/pricing, currencybeacon.com/pricing and frankfurter.dev — plus each vendor's FAQ or documentation where the pricing page left a question open. Prices are in USD, exclude taxes, and monthly totals marked "our arithmetic" are ours.

## At a glance

| Provider | Free tier | Cheapest paid plan | Refresh rate | What counts as a request | Annual billing |
| --- | --- | --- | --- | --- | --- |
| **Open Exchange Rates** | **1,000 requests/mo**, hourly, USD base only | **$12/mo — Developer**, 10,000 requests | Hourly; Enterprise 30-min; Unlimited 5-min; VIP up to 1 second | Every HTTP request to latest, historical or convert counts 1; currencies and usage are free; time-series counts 1 per day | **2 months free** ($120, $470, $970 a year) |
| **Fixer** | **100 calls/mo**, hourly, non-commercial | **$14.99/mo — Basic**, 10,000 calls | Free plan hourly; paid refresh not printed on the page | Not specified on the pricing page | $13.99/mo billed yearly (~$167.88/yr) |
| **currencylayer** | **100 calls/mo**, daily, non-commercial | **$14.99/mo — Basic**, 10,000 requests | Free daily; Basic hourly; Professional 10-minute; Business Plus 60-second | Any endpoint counts 1 request, even with multiple currencies in one call | $161.99 (10% off), $629.99 (12.5%), $1,019.99 (15%) |
| **exchangerate.host** | **100 requests/mo**, daily, non-commercial | **$14.99/mo — Basic**, 10,000 requests | Free daily; paid refresh not printed | Not specified on the pricing page | $161.99 (10%), $629.99 (12.5%), $1,019.99 (15%) |
| **CurrencyBeacon** | **5,000 requests/mo**, hourly | **$10/mo — Basic**, 50,000 requests | Free hourly; Basic 15-min; Startup 1-min; Professional real-time | REST and MCP calls share the quota | Basic $100/yr, Startup $900/yr, Professional $6,500/yr |
| **Frankfurter** | Free, no API key | None — open source, self-hostable | Reference rates published once or a few times a day by each central bank | No quota on the public API | n/a |

## Open Exchange Rates: $12, $47, $97 — and the free 1,000

Open Exchange Rates publishes a simple four-tier card (plus a VIP service level for live updates):

| Plan | Price a month | Price a year | Requests a month | Updates | Includes |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | $0 | **1,000** | Hourly | USD as the only base currency; rates for 200+ currencies; historical data; no conversion or time-series |
| **Developer** | **$12** | **$120** (2 months free) | **10,000** | Hourly | All base currencies, conversion, historical; basic email support |
| **Enterprise** | **$47** | **$470** | **100,000** | 30-minute | Time-series requests; in-depth email support |
| **Unlimited** | **$97** | **$970** | **Unlimited** | 5-minute | Currency conversion requests, unlimited volume |
| VIP (custom) | Quote | Quote | Unlimited | Up to every 1 second | Bid-ask and midpoint prices, OHLC-average, intra-day history, dedicated phone support, uptime SLA |

The support guide adds three details the pricing card does not: each HTTP request to the latest, historical or convert endpoints counts as **one request regardless of how many currencies are returned**; requests to the currencies and usage endpoints are free; and a time-series request counts as **one request per day of data** (a month of daily rates is 28–31 requests). Simulations confirm the $12, $47 and $97 prices match the sign-up page, and the guide offers a **20% non-profit and education discount** on top of the two-months-free annual payment.

## Fixer: $14.99 to $99.99, 174 currencies

Fixer, an APILayer product, has a free tier of 100 calls a month (hourly, non-commercial, no support) and three self-serve plans plus Enterprise:

| Fixer plan | Monthly | Billed yearly | Calls a month | Overage per extra call | Features |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 100 | — | Hourly updates, SSL, non-commercial |
| **Basic** | **$14.99** | **$13.99/mo** | 10,000 | **$0.005996** | Commercial use, all base currencies, conversion endpoint, standard support |
| **Professional** | **$59.99** | **$52.99/mo** | 100,000 | **$0.0023996** | Adds time-series endpoint, bid/ask spread data |
| **Professional Plus** | **$99.99** | **$84.99/mo** | 500,000 | **$0.00079992** | Adds bid/ask spread data; commercial use |
| **Enterprise** | Custom | Custom | Volume | — | Custom pricing, billed annually |

Fixer's page states 174 currencies, 16 data sources, 19 years of historical data and a 48ms average response time. The page headline says "save up to 15%" on annual billing; that applies only to the Professional Plus plan (84.99 against 99.99 is 15%) — Basic saves 6.7% (14.99 to 13.99) and Professional 11.7% (59.99 to 52.99).

## currencylayer: the same APILayer ladder, named differently

currencylayer runs the same price ladder as Fixer and exchangerate.host, but its pricing page uses different internal labels and publishes a refresh rate for every tier:

| currencylayer plan (as labelled on the page) | Monthly | Billed yearly | Calls a month | Overage per extra call | Refresh |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 100 | — | Daily |
| **Basic** | **$14.99** | **$161.99/yr** (save 10%) | 10,000 | $0.005996 | Hourly |
| **"Enterprise"** (described as Professional level) | **$59.99** | **$629.99/yr** (save 12.5%) | 100,000 | $0.0023996 | 10-minute |
| **"Enterprise+"** (described as Business Plus level) | **$99.99** | **$1,019.99/yr** (save 15%) | 500,000 | $0.00079992 | 60-second |
| **Custom** | Quote | Quote | Unlimited | — | 60-second |

The FAQs explain that any endpoint counts as one request — including time-frame queries, currency-change queries and asking for multiple currencies at once — and that the data covers **174 currencies and precious metals including gold (XAU) and silver (XAG)**, with historical rates back to 1999. The FAQ also says spot rates are collected within a 60-second market window and that quotes refresh every 60 minutes on Free and Basic, every 10 minutes on Professional and every 60 seconds on Business Plus — which contradicts the plan cards' "Free: daily updates".

## exchangerate.host: 100 requests free, then the same ladder

exchangerate.host (also APILayer) shows a **Free** tier with daily updates and commercial use blocked, then:

| exchangerate.host plan | Monthly | Billed yearly | Requests a month | Overage per extra request |
| --- | --- | --- | --- | --- |
| **Free** | $0 | — | 100 (page also says "100 Monthly Request") | — |
| **Basic** | **$14.99** | **$161.99/yr** (save 10%) | 10,000 | $0.005996 |
| **Professional Plus** | **$59.99** | **$629.99/yr** (save 12.5%) | 100,000 | $0.0023996 |
| **Business** | **$99.99** | **$1,019.99/yr** (save 15%) | 500,000 | $0.00079992 |
| **Enterprise** | Custom | Custom | Unlimited | — |

The homepage pitches "from 10,000 requests a month, from $14.99/monthly" and lists about 174 forex currencies, 19 years of historical data and 99.99% average uptime. Its data is sourced from financial data providers and banks, **including the European Central Bank**, and it delivers end-of-day historical rates from 00:05 GMT for the previous day.

## CurrencyBeacon: 5,000 free and a $10 tier

CurrencyBeacon's pricing differs from the others at the low end: the free sandbox gives **5,000 requests a month**, and the first paid tier is **$10**:

| CurrencyBeacon plan | Monthly | Yearly | Requests a month | Refresh | Extras |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | **5,000** | Hourly | Latest, historical and conversion rates; community support |
| **Basic** | **$10** | **$100/yr** (save $20) | **50,000** | 15-minute | Email support |
| **Startup** | **$99** | **$900/yr** (save $288) | **500,000** | 1-minute | Time-series API, base currency switching, email support |
| **Professional** | **$599** | **$6,500/yr** (save $688) | **2,000,000** | Real-time | Time-series API, base currency switching, dedicated support, uptime SLA |
| Enterprise | Custom | Custom | Custom | — | Invoice billing, technical account support |

Every plan includes the REST API and an MCP server, and **successful MCP tool calls count as normal API requests** against the same quota. Prices are shown in USD and cancellable at any time; the yearly toggle advertises "save up to $688", which is the Professional plan's annual discount.

## Frankfurter: free, no key, no quota

Frankfurter is an open-source exchange-rate API that needs **no API key**. Its 2026 site lists **219 currencies and 39 other assets from 133 central banks and other official sources**, with rates updated throughout the day and daily history back to **1948** (its documentation shows a 1999 example query). The public API lives at api.frankfurter.dev; the project can be self-hosted.

| Frankfurter detail | What the site says |
| --- | --- |
| Price | **Free**; open source; self-hostable |
| API key | **Not needed** |
| Coverage | 219 currencies and 39 other assets; 133 official providers |
| Freshness | **Reference rates** published once or a few times a day by each source — not live market quotes |
| History | Daily history back to 1948 |
| Endpoints | Latest rates, historical date, time series (with weekly or monthly grouping), provider filtering |
| Important caveat | Blended rates can mix different providers and dates — add `expand=providers` to see which source contributed |

Frankfurter is the right choice for invoicing, accounting or a currency converter where a daily central-bank reference rate is good enough. It is not a substitute for a live spot feed.

## What 1,000 to 1,000,000 requests a month cost

Our arithmetic on each vendor's published monthly list prices, each line using the cheapest plan that covers the volume (and overage where the vendor publishes one):

| Requests a month | Open Exchange Rates | Fixer | currencylayer | exchangerate.host | CurrencyBeacon | Frankfurter |
| --- | --- | --- | --- | --- | --- | --- |
| **1,000** | **$0** (Free covers 1,000) | $14.99 (Basic) | $14.99 (Basic) | $14.99 (Basic) | **$0** (Free covers 5,000) | $0 |
| **10,000** | **$12** (Developer) | $14.99 (Basic) | $14.99 (Basic) | $14.99 (Basic) | **$10** (Basic) | $0 |
| **50,000** | $47 (Enterprise) | $59.99 (Professional) | $59.99 (Professional) | $59.99 (Professional Plus) | **$10** (Basic covers 50,000) | $0 |
| **100,000** | **$47** (Enterprise) | $59.99 | $59.99 | $59.99 | $99 (Startup) | $0 |
| **500,000** | **$97** (Unlimited) | $99.99 (Professional Plus) | $99.99 (Enterprise+) | $99.99 (Business) | $99 (Startup) | $0 |
| **1,000,000** | **$97** (Unlimited) | $499.95 ($99.99 + 500,000 × $0.00079992) | $499.95 | $499.95 | $599 (Professional) | $0 |

The shape of the cost curve differs by vendor:

- **Open Exchange Rates** is flat from $97 at any volume and the cheapest paid option from 100,000 requests upward.
- **CurrencyBeacon Basic at $10 for 50,000 requests** is the cheapest paid rate in the 10,000–50,000 range, and CurrencyBeacon Startup at $99 for 500,000 matches the APILayer plans' $99.99.
- **The three APILayer-rate APIs** (Fixer, currencylayer, exchangerate.host) have steep overage: above the 500,000 included calls, an extra 1,000 calls costs **$0.80** ($0.00079992 each), so 1,000,000 requests costs $499.95 rather than a bigger plan — unless you negotiate Enterprise.
- **Overage punishes small bursts.** If you are on Basic (10,000 calls) and go 1,000 calls over, the extra 1,000 costs $5.996 — 40% of the plan fee. Fixer, currencylayer and exchangerate.host publish overage rates against their paid plans only; the free plan gives 100 calls.
- **Free tiers vary by a factor of 50**: 100 requests at Fixer, currencylayer and exchangerate.host; 1,000 at Open Exchange Rates; 5,000 at CurrencyBeacon; unlimited at Frankfurter.

## Refresh frequency: what you actually get for the money

| Provider plan | Refresh | Base currencies |
| --- | --- | --- |
| Open Exchange Rates Free | Hourly | USD only |
| Open Exchange Rates Developer $12 | Hourly | All |
| Open Exchange Rates Enterprise $47 | 30-minute | All |
| Open Exchange Rates Unlimited $97 | 5-minute | All |
| Fixer Free | Hourly | — |
| Fixer Basic $14.99 | Not printed on the pricing page | All base currencies |
| currencylayer Free | Daily (plan card) | Basic |
| currencylayer Basic $14.99 | Hourly | Source currency switch included |
| currencylayer Professional $59.99 | 10-minute | Yes |
| currencylayer Business Plus $99.99 | 60-second | Yes |
| exchangerate.host Free | Daily | — |
| exchangerate.host Basic $14.99 | Not printed on the pricing page | Source currency switch and conversion included |
| CurrencyBeacon Free | Hourly | — |
| CurrencyBeacon Basic $10 | 15-minute | — |
| CurrencyBeacon Startup $99 | 1-minute | Base currency switching |
| CurrencyBeacon Professional $599 | Real-time | Base currency switching |
| Frankfurter | Reference rates, once or a few times a day | Any |

If the product shows a live rate to shoppers or quotes a transfer, the refresh rate is the feature you are paying for: Open Exchange Rates charges $97 for 5-minute updates, currencylayer $99.99 for 60-second updates, and CurrencyBeacon $99 for 1-minute updates. For daily reconciliations, free tiers are enough.

## Annual billing: the discounts are inconsistent

| Provider | Plan | Monthly | Yearly equivalent | Saving |
| --- | --- | --- | --- | --- |
| Open Exchange Rates | Developer | $12/mo ($144/yr) | **$120/yr** | 16.7% (2 months free) |
| Open Exchange Rates | Enterprise | $47/mo ($564/yr) | **$470/yr** | 16.7% |
| Open Exchange Rates | Unlimited | $97/mo ($1,164/yr) | **$970/yr** | 16.7% |
| Fixer | Basic | $14.99/mo | $13.99/mo → $167.88/yr | 6.7% |
| Fixer | Professional | $59.99/mo | $52.99/mo → $635.88/yr | 11.7% |
| Fixer | Professional Plus | $99.99/mo | $84.99/mo → $1,019.88/yr | 15.0% |
| currencylayer | Basic | $14.99/mo | $161.99/yr | 9.9% (page says 10%) |
| currencylayer | Professional | $59.99/mo | $629.99/yr | 12.5% |
| currencylayer | Business Plus | $99.99/mo | $1,019.99/yr | 15.0% |
| exchangerate.host | Basic | $14.99/mo | $161.99/yr | 9.9% (page says 10%) |
| exchangerate.host | Professional Plus | $59.99/mo | $629.99/yr | 12.5% |
| exchangerate.host | Business | $99.99/mo | $1,019.99/yr | 15.0% |
| CurrencyBeacon | Basic | $10/mo ($120/yr) | $100/yr | 16.7% |
| CurrencyBeacon | Startup | $99/mo ($1,188/yr) | $900/yr | 24.2% |
| CurrencyBeacon | Professional | $599/mo ($7,188/yr) | $6,500/yr | 9.6% |

Note that **Fixer and currencylayer charge different annual prices for the same monthly price**: Fixer's Basic works out at $167.88 a year while currencylayer's is $161.99, and Fixer's Professional is $635.88 against currencylayer's $629.99.

## Where the pages differ or leave gaps

- **currencylayer's plan names do not match its own descriptions.** The four paid cards are headed "Enterprise" ($59.99) and "Enterprise+" ($99.99), while the text under each says "Professional level" and "Business Plus level". The same tier is called Professional on the FAQ and the overage documentation.
- **currencylayer's free plan is "daily" on the card and "60 minutes" in the FAQ.** The plan card says "Daily Updates"; the FAQ says quotes refresh every 60 minutes on "Free & Basic Plan".
- **"Save up to 15%" is a ceiling, not a promise.** Fixer's and currencylayer's headers say up to 15%, reached only on the top plan; the entry plan saves 6.7% at Fixer and about 10% at currencylayer.
- **Fixer and exchangerate.host do not print a refresh rate for paid tiers** on the pricing page they showed on 28 December 2026. currencylayer and CurrencyBeacon both do.
- **Open Exchange Rates' own support article is from 2017.** It still quotes $12/$47/$97 and 195 currencies, while the 2026 sign-up page says "over 200 currencies" and the same prices. The prices agree; the currency count does not.
- **"1,000 requests free" at Open Exchange Rates is USD-base only.** Multiple base currencies, conversion and time-series requests require a paid plan — and a time-series request counts one request per day returned.
- **Exchange rate API free tiers are non-commercial on three vendors.** Fixer, currencylayer and exchangerate.host all mark the free plan "non-commercial". Open Exchange Rates says its free plan is for "personal, small-scale and open source use" and asks commercial apps to pay; CurrencyBeacon marks the free plan as a developer sandbox without restriction shown.
- **Frankfurter is a reference-rate service.** Rates are published once or a few times a day by central banks, not live spot prices; blended rates may combine providers and dates.
- **CurrencyBeacon's yearly discounts are much deeper in the middle.** Startup saves 24.2% ($288) yearly, while Professional saves only 9.6% ($688) — the dollar saving is largest on Professional but the percentage is not.

## How to choose

- **Static site, a calculator, an internal tool that updates daily:** Frankfurter (free, no key) or the Open Exchange Rates free plan (1,000 a month, USD base).
- **App with a few thousand calls a month:** CurrencyBeacon free (5,000) or, if you need commercial use and more calls, its $10 Basic plan for 50,000 — the cheapest paid plan in this group.
- **10,000 to 100,000 calls a month:** Open Exchange Rates Developer $12 / Enterprise $47 is the cheapest; CurrencyBeacon Basic $10 covers 50,000 at 15-minute refresh.
- **One million calls a month:** Open Exchange Rates Unlimited at $97 (5-minute updates, no limit) undercuts CurrencyBeacon Professional ($599, real-time) and the APILayer plans ($499.95 after overage).
- **Real-time or sub-minute rates:** currencylayer Business Plus ($99.99, 60-second), CurrencyBeacon Startup ($99, 1-minute) or Open Exchange Rates VIP (1-second, quote only).

## Sources

- Open Exchange Rates, [Pricing and App ID signup](https://openexchangerates.org/signup) — Free 1,000 requests a month, Developer $12, Enterprise $47, Unlimited $97, two months free on annual payment, VIP service levels; checked 2026-12-28.
- Open Exchange Rates, [Plans & pricing guide](https://support.openexchangerates.org/article/69-plans-pricing-guide) (last updated 1 June 2017) — $12/$47/$97 monthly and $120/$470/$970 yearly, request counting rules (time-series one per day), free endpoints, non-profit 20% discount, free plan base currency USD only, 195 currencies; checked 2026-12-28.
- Open Exchange Rates, [FAQ](https://openexchangerates.org/faq) — soft limit, free for personal and open source use, commercial users asked to pay; checked 2026-12-28.
- Fixer, [Pricing](https://fixer.io/pricing) — Free 100 calls a month hourly non-commercial, Basic $14.99 ($13.99 billed yearly), Professional $59.99 ($52.99), Professional Plus $99.99 ($84.99), overage $0.005996 / $0.0023996 / $0.00079992, 174 currencies, 16 data sources, 19 years of history, 48ms average response; checked 2026-12-28.
- currencylayer, [Pricing](https://currencylayer.com/pricing) and [product page](https://currencylayer.com/product) — Free 100 calls daily, Basic $14.99 or $161.99 a year, Enterprise $59.99 or $629.99 a year, Enterprise+ $99.99 or $1,019.99 a year, overage rates, 174 currencies and precious metals, request counting FAQ, 60-second refresh windows; checked 2026-12-28.
- exchangerate.host, [Pricing](https://exchangerate.host/pricing) and [home page](https://exchangerate.host/) — Free 100 monthly requests daily non-commercial, Basic $14.99 ($161.99 a year), Professional Plus $59.99 ($629.99), Business $99.99 ($1,019.99), overage rates, ~174 currencies, 19 years history, 99.99% uptime, ECB among data sources; checked 2026-12-28.
- CurrencyBeacon, [Plans and pricing](https://currencybeacon.com/pricing) — Free 5,000 requests hourly, Basic $10 a month or $100 a year (50,000 requests, 15-minute updates), Startup $99 a month or $900 a year (500,000 requests, 1-minute), Professional $599 a month or $6,500 a year (2,000,000 requests, real-time, SLA), REST and MCP share the quota; checked 2026-12-28.
- Frankfurter, [frankfurter.dev](https://frankfurter.dev/) — free API, no API key, 219 currencies and 39 other assets from 133 central banks and official sources, reference rates updated through the day, daily history back to 1948, endpoint documentation and provider filtering; checked 2026-12-28.

## Related guides

More API pricing comparisons: [Stock market data API pricing December 2026](/blog/stock-market-data-api-pricing-december-2026-massive-polygon-alpha-vantage-twelve-data-finnhub-eodhd-tiingo-fmp-databento/), [Weather API pricing December 2026](/blog/weather-api-pricing-december-2026-openweather-weatherapi-visual-crossing-open-meteo-tomorrow-io/), [Maps and geocoding API pricing December 2026](/blog/maps-geocoding-api-pricing-december-2026-google-maps-platform-mapbox-maptiler-opencage-geoapify-locationiq/), [SMS API pricing December 2026](/blog/sms-api-pricing-december-2026-twilio-vonage-sinch-telnyx-aws-sns/), [Identity verification (KYC) API pricing December 2026](/blog/identity-verification-kyc-api-pricing-december-2026-didit-veriff-sumsub-stripe-identity-persona-entrust-onfido-plaid/), [LLM API pricing December 2026](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/) and [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
