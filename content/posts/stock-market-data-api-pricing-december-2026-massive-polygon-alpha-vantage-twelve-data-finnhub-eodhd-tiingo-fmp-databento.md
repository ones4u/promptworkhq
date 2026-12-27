---
title: "Stock market data API pricing in December 2026: Massive (Polygon) from $29, Alpha Vantage $49.99, Twelve Data $29, EODHD $19.99, Tiingo $30, FMP $29, Finnhub $3,500 all-in — and what real-time US stocks and a customer-facing app really cost"
description: "Massive (formerly Polygon.io) sells US stocks at $0, $29, $79 or $199 a month for personal use, with real-time trades and quotes only at $199 and a Business plan from $2,499. Alpha Vantage starts at $49.99 for 75 requests a minute and 15-minute delayed US data ($99.99 for real-time); Twelve Data at $29 a month for 55 credits; EODHD at $19.99; Tiingo a flat $30 ($300 a year); Financial Modeling Prep from $29 ($19 annual); Finnhub's own page now shows only a free tier and a $3,500 a month All-In-One plan; Databento charges $199 a month for live futures data. Here is every plan, what 1 million calls really means, and where the pages disagree."
slug: stock-market-data-api-pricing-december-2026-massive-polygon-alpha-vantage-twelve-data-finnhub-eodhd-tiingo-fmp-databento
date: 2026-12-28
tags: stock market data API, market data pricing, Massive, Polygon.io, Alpha Vantage, Twelve Data, Finnhub, EODHD, Tiingo, Financial Modeling Prep, Databento, SaaS pricing, December 2026
---

**Market data pricing is decided by three things before the monthly fee even matters: which asset class, how fresh the data is, and who is allowed to see it.** **Massive** (the company formerly called Polygon.io) charges **$0, $29, $79 or $199 a month** for US stocks on its individual plans — but Starter and Developer are **15-minute delayed**, real-time trades and quotes start at **Advanced $199**, and a customer-facing product needs the **Business** plan at **$2,499 a month**. **Alpha Vantage** starts at **$49.99** for 75 requests a minute and 15-minute delayed US data and **$99.99** for real-time. **Twelve Data** starts at **$29** (55 credits a minute); **EODHD** at **$19.99**; **Tiingo** is a flat **$30 a month ($300 a year)**; **Financial Modeling Prep** from **$29 ($19 a month billed yearly)**; and **Databento** charges **$199 a month** for live futures data, with usage-based historical pricing.

**Finnhub** is the odd one out: its own pricing page in December 2026 showed only a **free** plan (60 API calls a minute, real-time US quotes) and **All-In-One at $3,500 a month billed annually** — the $49.99–$199.99 middle plans quoted by many comparison articles no longer appear on its page.

Everything below was checked on **28 December 2026** against the vendors' own pages: alphavantage.co/premium, twelvedata.com/pricing and twelvedata.com/pricing-business, finnhub.io/pricing, eodhd.com/pricing, tiingo.com/about/pricing, site.financialmodelingprep.com/pricing-plans and databento.com/pricing. Massive's pricing page is rendered dynamically and its site refused automated reads; its plan prices are taken from dated third-party readings of massive.com/stocks made on 1, 9 and 14 December 2026 and are marked as such. Totals marked "our arithmetic" are ours; taxes and exchange fees are extra.

## At a glance

| Provider | Free tier | Cheapest paid plan (monthly) | Real-time US stocks from | Customer-facing / business licence | Billing quirks |
| --- | --- | --- | --- | --- | --- |
| **Massive** (ex-Polygon.io) | Basic $0: end-of-day, 2 years, 5 calls/min | **$29** Starter (15-min delayed, 5 years) | **$199** Advanced (trades and quotes, 20+ years) | **Business $2,499/mo** | Annual saves 20% (third-party); each asset class separate |
| **Alpha Vantage** | $0: 25 requests/day | **$49.99** (75 req/min, 15-min delayed) | **$99.99** (150 req/min) | Commercial by arrangement | Annual = 2 months off; real-time needs entitlement |
| **Twelve Data** | $0: 8 credits/min, 800/day | **$29** Grow (55 credits/min) | **Grow $29** (US); EU real-time from Pro $99 | **Venture from $149/mo**; Enterprise from $1,099 | Annual saves 17%; credits are weighted per endpoint |
| **Finnhub** | $0: 60 calls/min, US, 50 WebSocket symbols | None listed | Free (quotes; no OHLC candles on free, third-party) | Personal use terms; contact sales | **All-In-One $3,500/mo billed annually** |
| **EODHD** | $0: 20 calls/day, 1 year | **$19.99** Historian (EOD, 30+ years) | **$29.99** Active Trader (EOD + intraday) | Check terms / contact | Paid plans 100,000 calls/day, 1,000/min |
| **Tiingo** | $0 Starter: 1,000 req/day, 500 symbols/mo | **$30** Power ($300/yr) | Power includes real-time data | **$50** commercial internal ($499/yr) | Flat pricing; 111,045 symbols |
| **Financial Modeling Prep** | $0: 250 calls/day | **$29** Starter ($19 annual) | Starter per comparison table (300 calls/min) | Display and licensing agreement required | 30-day bandwidth caps: 500MB to 150GB |
| **Databento** | $125 credits (expire after 6 months) | Usage-based $/GB historical | **$199** Standard (live CME-group futures data; US equities quoted separately) | **Plus $1,750/mo** (annual) for external distribution | Pay-as-you-go historical; Plus and Unlimited annual |

## Massive (formerly Polygon.io): per asset class, latency decides the tier

Massive renamed itself from Polygon.io on **30 October 2025**; the old api.polygon.io address still works. Its stocks plans, as read from massive.com/stocks on 1–14 December 2026:

| Massive Stocks plan | Price a month | Data | History | Licensed for |
| --- | --- | --- | --- | --- |
| **Basic** | **$0** | End-of-day, 5 API calls a minute, no credit card | 2 years | Non-professional individuals |
| **Starter** | **$29** | **15-minute delayed**, unlimited calls within the rate limit | 5 years | Non-professional individuals |
| **Developer** | **$79** | 15-minute delayed **with trades** | 10 years | Non-professional individuals |
| **Advanced** | **$199** | **Real time with trades and quotes**, WebSockets, flat files | 20+ years | Non-professional individuals |
| **Business** | **$2,499** | Real-time fair market value, end-of-day SIP, historical quotes | 20+ years | Businesses and display |

- **Annual billing saves 20%** on the pricing page (third-party reading), which would put Starter at about $278 a year and Advanced at about $1,910 (our arithmetic).
- **Each asset class is its own subscription** — stocks, options, indices, currencies and futures are priced separately, with no bundle. Options use the same four individual price points.
- **Real-time needs exchange agreements** signed in your dashboard, a separate step from paying, and every individual plan is licensed for **personal, non-professional use only**. A product whose data anyone else can see — customers, testers, colleagues — needs a Business plan.
- **Financials & Ratios** is a $29 a month add-on on individual plans ($699 a month on Business) and is included with Stocks Advanced. Partner datasets (Benzinga, TMX, ETF Global) are $99 a month each.

## Alpha Vantage: priced by requests per minute

Alpha Vantage's free key allows **25 API requests a day**. Its premium plans remove the daily cap and scale the per-minute rate:

| Alpha Vantage plan | Requests per minute | Data included | Monthly | Annual (2 months off) |
| --- | --- | --- | --- | --- |
| Free | 25 per day | Majority of endpoints | $0 | — |
| Premium 75 | 75 | 15-minute delayed US market data, end-of-day options | **$49.99** | **$499** |
| Premium 150 | 150 | Real-time US market data, end-of-day options | **$99.99** | **$999** |
| Premium 300 | 300 | Real-time US market data, end-of-day options | **$149.99** | **$1,499** |
| Premium 600 | 600 | Real-time US market data, **real-time options** | **$199.99** | **$1,999** |
| Premium 1,200 | 1,200 | Real-time US market data, real-time options | **$249.99** | **$2,499** |

Two catches are printed on the page itself: after paying, you must complete a **data entitlement step in the Alpha X Terminal** to unlock real-time or delayed US market data, options data and historical index data for personal use; and the plans are for personal use, with commercial use arranged separately. The 600 and 1,200 tiers are the first that include real-time options data.

## Twelve Data: credits, not calls — and a separate business price list

Twelve Data charges in **API credits per minute**, and endpoints have different weights: a `/time_series` call costs 1 credit per symbol, while an `/income_statement` call costs **100 credits per symbol**. A real-time WebSocket subscription costs 1 WS credit per symbol.

| Twelve Data individual plan | API credits/min | WebSocket credits | Monthly | Annual (per month) |
| --- | --- | --- | --- | --- |
| **Basic** (free) | 8 (800 a day) | 8 trial | $0 | $0 |
| **Grow** | 55 | 8 trial | **$29** | **$24** |
| Grow | 144 | 8 trial | $49 | $41 |
| Grow | 377 | 8 trial | $79 | $66 |
| **Pro** | 610 | 500 | **$99** | **$82** |
| Pro | 987 | 1,000 | $149 | $124 |
| Pro | 1,597 | 1,500 | $229 | $191 |
| **Ultra** | 2,584 | 2,500 | **$329** | **$274** |
| Ultra | 4,181 | 5,000 | $499 | $416 |
| Ultra | 10,946 | 10,000 | $999 | $832 |

- Individual plans are for personal or **internal** use only; Basic is not licensed for commercial use. If data is shown to customers, clients, app users or the public, you need a **business plan**.
- Grow covers 26 markets with real-time US stocks; **real-time EU market data starts at Pro**; Ultra adds 85 markets and a 99.95% SLA. Annual billing saves 17%.
- Business plans: **Venture** $149 (610 credits), $299 (1,597) or $499 (2,584) a month, $124/$248/$414 annual; **Enterprise** from **$1,099** a month ($912 annual) for 10,946–100,000 credits; Enterprise+ custom. External distribution add-ons are extra (US equities external distribution from $2,400 a year, white-labelling from $9,600 a year).

## Finnhub: free real-time quotes, then a $3,500 jump

| Finnhub plan | Price | Limits | Scope |
| --- | --- | --- | --- |
| **Free** | **$0** | 60 API calls a minute | US coverage, real-time US quotes, 50 WebSocket symbols, 1 year of company news, 4 quarters of EPS surprises, personal use |
| **All-In-One** | **$3,500 a month, billed annually** | Market data 900 calls a minute; fundamentals 300 calls a minute | Global coverage, 30+ years of OHLC and tick data, unlimited WebSocket symbols, 20+ years of news and estimates, personal use terms |

Finnhub's pricing page shows no plan between the two. Third-party summaries citing **$49.99–$199.99** Basic/Premium market-data tiers from 2024–25 are describing plans that are no longer on Finnhub's page (checked 8 November 2026). Third-party readings also warn that the free plan returns **no OHLC candles and no tick data** — it gives away live quotes and charges for the history behind them; and that LSE data is 15 minutes delayed while other non-US markets are end-of-day.

## EODHD: the cheapest paid entry, with call weights

| EODHD plan | Monthly | Annual | What it includes |
| --- | --- | --- | --- |
| **Sandbox (free)** | $0 | $0 | 20 API calls/day, 1 year of history, 15-minute delayed, EOD prices |
| **Historian** (EOD Historical All-World) | **$19.99** | **$199** ($16.58/mo) | EOD prices for stocks, ETFs, forex, crypto and indices, 30+ years |
| **Active trader** (EOD + Intraday All-World Extended) | **$29.99** | **$299.90** ($24.99/mo) | Adds intraday prices, live/delayed data, 50-ticker WebSocket, technical indicators, screener |
| **Equity analyst** (Fundamentals Data Feed) | **$59.99** | **$599.90** ($49.99/mo) | Fundamentals, calendars, macro data (EOD prices are not included on this tier) |
| **Best Offer** (ALL-IN-ONE) | **$99.99** | **$999.90** ($83.33/mo) | Everything in the four plans above |

Paid plans include **100,000 API calls a day** and **1,000 requests a minute**. Calls are weighted: 1 for EOD or live data, 5 for intraday and news, 10 for fundamentals, 100+ for bulk requests. Annual billing saves about two months. Marketplace add-ons include US tick data ($9.99 a month at the sale price), US options data ($29.99) and a corporate events calendar ($19.99).

## Tiingo: one flat price for individuals, one for internal commercial use

| Tiingo | Starter (free) | Power ($30/mo or $300/yr) | Commercial internal ($50/mo or $499/yr) |
| --- | --- | --- | --- |
| API symbols a month | 500 | **111,045** | 111,045 |
| Requests per hour | 50 | **10,000** | 10,000 |
| Requests per day | 1,000 | **100,000** | 100,000 |
| Bandwidth a month | 1 GB | **40 GB** | 40 GB |
| Price history | Historical (limited) | **30+ years** | 30+ years |
| Fundamentals | 5 years | 15+ years (add-on via third party) | 15+ years |
| Saved screens / custom metrics | 5 / 2 | Unlimited / 15 | Unlimited / 15 |
| Licence | Internal use only | Individual | Internal commercial use |

Redistribution is priced separately on Tiingo's product pages; bespoke enterprise terms are by contact. Unlike the others, Tiingo does not tier by latency or asset class on its pricing page — it is one price for the whole dataset.

## Financial Modeling Prep: monthly tiers with bandwidth caps

| FMP plan | Monthly | Billed yearly (per month) | Calls per minute | History | Coverage | 30-day bandwidth cap |
| --- | --- | --- | --- | --- | --- | --- |
| **Basic** | $0 | — | 250 calls a day | 5 years | US | 500 MB |
| **Starter** | **$29** | **$19** | 300 | 5 years | US | 20 GB |
| **Premium** | **$69** | **$49** | 750 | 30+ years | US, UK, Canada | 50 GB |
| **Ultimate** | **$139** | **$99** | 3,000 | 30+ years | Global | 150 GB |

FMP's comparison table lists real-time data as included from Starter upwards; the Starter description itself lists US coverage, annual ratios, historical prices, news, crypto and forex. Displaying or redistributing FMP data requires a separate Data Display and Licensing Agreement. Annual billing saves up to 34%.

## Databento: pay by the gigabyte, or subscribe

| Databento plan | Price | What you get |
| --- | --- | --- |
| **Usage-based** | Pay as you go, $/GB or $/MB | Historical data only; 16+ years; CME, CBOT, NYMEX, COMEX futures and options; 650,000+ symbols |
| **Standard** | **$199 a month** (monthly) | Live data, no license fees, 16+ years L0, 1 year L1, 1 month L2/L3; personal use up to 2 devices |
| **Plus** | **$1,750 a month** (annual contract) | Enhanced live data, **external distribution**, 16+ years L1, dedicated account manager |
| **Unlimited** | **$4,500 a month** (annual contract) | 16+ years in all schemas, dedicated connectivity |

New accounts get **$125 in free credits**, which expire after **six months**. Usage-based billing meters the **uncompressed size** of the data in binary format; batch downloads can be re-downloaded for 30 days at no extra cost, while streaming the same data again is billed again. Databento covers 45+ exchanges across asset classes; the subscription tiers and prices on its pricing page are shown for CME, CBOT, NYMEX and COMEX futures and options, so US equities and OPRA options are quoted separately.

## What a solo developer pays at each level

Our arithmetic on list prices. "Real-time" means real-time US stock data for personal use; a customer-facing product needs the business licence column.

| Level | Cheapest options | Next step | Most expensive published |
| --- | --- | --- | --- |
| **End-of-day / delayed research** | EODHD Historian **$19.99** ($199/yr); FMP Starter **$29** ($19 annual); Massive Starter **$29** (15-min delayed); Twelve Data Grow **$29** ($24 annual); Tiingo Power **$30** ($300/yr) | Alpha Vantage Premium 75 **$49.99** ($499/yr) | Databento usage-based $/GB |
| **Real-time US stocks, personal** | FMP Starter **$29** (real-time per table); Twelve Data Grow **$29** ($24 annual); EODHD Active Trader **$29.99** ($24.99 annual); Finnhub **free** (quotes only) | Alpha Vantage 150 **$99.99** ($999/yr) | Massive Advanced **$199** (Databento Standard $199 is CME futures, quoted separately for equities) |
| **Customer-facing app / display** | Twelve Data Venture **from $149** ($124 annual) | Databento Plus **$1,750** (annual); Massive Business **$2,499** | Enterprise quotes |

**Annual totals** (our arithmetic): EODHD Historian $199; FMP Starter at $19 a month = **$228**; Twelve Data Grow at $24 a month = **$288**; Tiingo Power **$300**; Massive Starter at 20% off $29 a month = about **$278**; Alpha Vantage 75/min **$499**; Databento Standard $199 × 12 = **$2,388**; Finnhub All-In-One $3,500 × 12 = **$42,000**.

## What actually moves the bill

1. **Latency.** Massive, Alpha Vantage and EODHD all charge more for real-time than for delayed data; Massive's own FAQ says Starter and Developer are 15-minute delayed and only Advanced is real-time. If you are building a backtest or a daily dashboard, 15 minutes barely matters.
2. **Asset class.** Massive sells stocks, options, futures, FX and indices separately. Options data doubles the cost of many plans; Alpha Vantage includes real-time options only from $199.99.
3. **History depth.** Starter tiers typically give 5 years; 20–30+ years appears at the $79–$199 level (Massive Developer/Advanced, FMP Premium, EODHD Historian).
4. **Credits vs calls.** Twelve Data's 55 credits a minute can be gone in one income-statement call for one symbol (100 credits), so read the endpoint weights before picking a tier.
5. **Licence, not features.** The same Twelve Data feed costs $29 individually or from $149 for a business with external display; Massive jumps from $199 to $2,499 when anyone else can see the data. Exchange fees, agreements and taxes come on top.

## Where the pages differ or leave gaps

- **Massive's prices are read from a dynamic page.** Its pricing page would not load in an automated read, and the site returned an empty response on 28 December 2026. The $29/$79/$199/$2,499 figures come from third-party readings of massive.com/stocks dated 1, 9 and 14 December 2026; the 20% annual discount is from the same readings. Confirm on the page before subscribing.
- **Massive Developer is not real-time.** Many older articles say $79 gives real-time data; Massive's own FAQ says Starter and Developer get 15-minute delayed data and only Advanced is real-time. Developer adds trades and 10 years of history.
- **Massive is per asset class and personal-only.** There is no bundle across stocks, options, futures, FX and indices, and the individual tiers are non-professional; a customer-facing product needs the $2,499 Business plan, with real-time requiring exchange agreements signed in the dashboard.
- **Alpha Vantage needs a second step for real-time.** Real-time and delayed US data, options data and historical index data are unlocked by an entitlement process in the Alpha X Terminal after payment. The free key allows only 25 requests a day, and the plans are for personal use; commercial use is arranged separately. Annual billing is exactly two months off.
- **Twelve Data's "$29" is the 55-credit Grow tier.** Prices rise with credits ($49 and $79 within Grow; $99–$229 Pro; $329–$999 Ultra). Basic is free but not licensed for commercial use and has an 800-credit daily cap; real-time EU data starts at Pro; external display needs a business plan (Venture from $149, Enterprise from $1,099).
- **Finnhub's page no longer shows mid-tier plans.** The official pricing page lists Free and All-In-One at $3,500 a month billed annually only; third-party comparisons still quote $49.99–$199.99 plans that are no longer shown. The free plan lacks OHLC candles and tick data (third-party), and even All-In-One is labelled personal use.
- **EODHD's Fundamentals tier excludes EOD prices.** The $59.99 Equity Analyst tier is fundamentals only; EOD prices come with Historian, Active Trader or All-in-One. API calls are weighted (1 EOD, 5 intraday/news, 10 fundamentals, 100+ bulk), and annual billing saves about two months rather than a fixed percentage.
- **Tiingo's $50 commercial price is internal use.** Commercial internal use is $50 a month ($499 a year); redistribution is priced separately. The free Starter plan is capped at 500 unique symbols a month.
- **FMP's real-time inclusion is in the fine print.** Its comparison table marks real-time data as included from Starter, while the bandwidth caps are 500MB, 20GB, 50GB and 150GB on a trailing 30 days, and display or redistribution needs a separate licence agreement.
- **Databento's usage-based tier is historical only.** Live data starts at Standard $199 a month; external distribution needs Plus at $1,750 a month on an annual contract; $125 of free credits expire after six months; usage is metered on uncompressed binary size.
- **Prices exclude exchange fees and taxes.** Real-time feeds from exchanges carry their own fees and agreements at several vendors (Massive, Twelve Data add-ons, Databento licensing); list prices are in USD before tax.

## How to choose

1. **Match the tier to the use, not to the logo.** A personal dashboard that updates daily can run on EODHD Historian at $19.99 or FMP Starter at $19–$29; a backtest with 10 years of trades fits Massive Developer at $79 (delayed) or EODHD Active Trader at $29.99.
2. **If you need real-time US quotes for yourself, start with the free Finnhub key or Twelve Data Grow at $29.** Finnhub gives real-time quotes and 50 WebSocket symbols at $0; Twelve Data Grow adds real-time US equities and 55 credits a minute for $29 ($24 annual).
3. **Budget for the entitlement step at Alpha Vantage.** Its $49.99/$99.99 prices are competitive, but real-time access requires the Alpha X Terminal entitlement, and the plans are personal use.
4. **Read endpoint weights before buying credits at Twelve Data.** One income statement per symbol costs 100 credits — more than the free plan's entire per-minute allowance.
5. **For a customer-facing product, price the licence first.** Twelve Data Venture from $149 a month is the cheapest published external-display route in this comparison; Massive Business at $2,499 and Databento Plus at $1,750 are another order of magnitude.
6. **Check annual discounts against the monthly rate.** Alpha Vantage annual is two months off (about 17%), Twelve Data 17%, EODHD about two months, FMP up to 34% on annual billing, Massive 20% (third-party); Tiingo's annual $300 is ten monthly payments.

## Sources

- Massive, [Stocks](https://massive.com/stocks) and [Pricing](https://massive.com/pricing) — free tier 5 requests/min, no credit card; real-time only on Advanced; 20+ years on Advanced; Business plan for commercial use; Financials & Ratios $29/$699; partner datasets $99/month; checked 2026-12-28 (pricing page dynamic; plan prices from third-party readings below).
- Aries, [Massive API Pricing: Which Plan Does Your Use Need?](https://www.aries.com/docs/guides/massive-api-pricing) (prices read 1–14 December 2026) — Basic $0, Starter $29, Developer $79, Advanced $199, Business $2,499; annual billing saves 20%; exchange agreements; checked 2026-12-28.
- APIs for People, [Massive API](https://apisforpeople.com/entries/massive-api/) (checked 9 December 2026) and Finance Orbit, [Best Stock Market Data API for 2026](https://thefinanceorbit.com/best-stock-market-data-api/) (8 November 2026) — Basic $0 (2 years, 5 calls/min), Starter $29 (5 years, 15-minute delayed), Developer $79 (10 years, trades, delayed), Advanced $199 (real-time, 20+ years), Business $2,499; renamed from Polygon.io on 30 October 2025; third-party, checked 2026-12-28.
- Alpha Vantage, [Premium API key](https://www.alphavantage.co/premium/) — free 25 requests/day; $49.99/$99.99/$149.99/$199.99/$249.99 monthly for 75/150/300/600/1,200 requests per minute; annual $499/$999/$1,499/$1,999/$2,499 (2 months off); real-time and delayed US data entitlement via Alpha X Terminal; checked 2026-12-28.
- Twelve Data, [Individual pricing](https://twelvedata.com/pricing) and [Business pricing](https://twelvedata.com/pricing-business) — Basic free 8 credits/min and 800/day; Grow 55/144/377 at $29/$49/$79 ($24/$41/$66 annual); Pro 610/987/1,597 at $99/$149/$229 ($82/$124/$191); Ultra 2,584/4,181/10,946 at $329/$499/$999 ($274/$416/$832); annual saves 17%; credit weights (time_series 1, income statement 100); Venture $149/$299/$499 ($124/$248/$414), Enterprise from $1,099 ($912), Enterprise+ custom; external distribution add-ons; checked 2026-12-28.
- Finnhub, [Pricing](https://finnhub.io/pricing) — Free $0 (60 API calls/min, US, 50 WebSocket symbols, 1 year news, 4 quarters EPS surprises, personal use); All-In-One $3,500/month billed annually (900 market data calls/min, 300 fundamental calls/min, 30+ years, unlimited WebSocket, personal use); no middle tier listed; checked 2026-12-28.
- EODHD, [Pricing plans](https://eodhd.com/pricing) — Sandbox free 20 calls/day; Historian $19.99/$199; Active trader $29.99/$299.90; Equity analyst $59.99/$599.90; All-In-One $99.99/$999.90; 100,000 calls/day and 1,000/min; call weights (1 EOD/live, 5 intraday/news, 10 fundamentals, 100+ bulk); marketplace add-ons; checked 2026-12-28.
- Tiingo, [Pricing](https://www.tiingo.com/about/pricing) — Starter free (500 symbols/month, 50 req/hour, 1,000 req/day, 1 GB, 5 years fundamentals), Power $30/month or $300/year (111,045 symbols, 10,000 req/hour, 100,000 req/day, 40 GB, 30+ years price history, 15+ years fundamentals), commercial internal $50/month or $499/year; checked 2026-12-28.
- Financial Modeling Prep, [Pricing plans](https://site.financialmodelingprep.com/pricing-plans) — Basic $0 (250 calls/day), Starter $29 ($19 yearly, 300 calls/min, 5 years, US), Premium $69 ($49, 750 calls/min, 30+ years, UK/Canada), Ultimate $139 ($99, 3,000 calls/min, global), bandwidth caps 500MB/20GB/50GB/150GB, real-time included from Starter per comparison table, display licence required; checked 2026-12-28.
- Databento, [Pricing](https://databento.com/pricing) — usage-based $/GB historical only; Standard $199/month (live data, no license fees, 16+ years L0, 1 year L1, 1 month L2/L3, personal up to 2 devices); Plus $1,750/month (annual, external distribution, 16+ years L1); Unlimited $4,500/month (annual, all schemas); $125 free credits expire after 6 months; 45+ exchanges, 650,000+ symbols; checked 2026-12-28.
- Market Parquet, [Market Data API Pricing Compared: 14 Providers](https://marketparquet.com/guides/market-data-api-pricing) (3 November 2026) and You.com, [9 Best Financial Data APIs for 2027](https://you.com/resources/best-financial-data-apis) (17 December 2026) — free-tier limits, Finnhub free plan lacking OHLC candles and mid-tier plans no longer shown, Massive annual tone and Business pricing; third-party, checked 2026-12-28.

## Related guides

More API and developer-tool pricing: [LLM API pricing per million tokens December 2026](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [Embedding and reranking API pricing December 2026](/blog/embedding-rerank-api-pricing-december-2026-openai-gemini-cohere-voyage-jina-mistral/), [Web scraping API cost 2026](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/), [Maps and geocoding API pricing December 2026](/blog/maps-geocoding-api-pricing-december-2026-google-maps-platform-mapbox-maptiler-opencage-geoapify-locationiq/), [Weather API pricing December 2026](/blog/weather-api-pricing-december-2026-openweather-weatherapi-visual-crossing-open-meteo-tomorrow-io/), [Cloud GPU rental pricing December 2026](/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200/) and [API client and testing tool pricing December 2026](/blog/api-client-testing-tools-pricing-december-2026-postman-insomnia-apidog-hoppscotch-bruno-thunder-client-testfully/).
