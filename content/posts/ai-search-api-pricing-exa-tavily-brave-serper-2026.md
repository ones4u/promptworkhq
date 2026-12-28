---
title: "AI search APIs in December 2026: Exa, Tavily, Brave and Serper — what 100,000 searches a month costs ($79 to $1,600)"
description: "Four web-search APIs for AI agents sell the same query in four different units. On Exa's Developer plan a lite search is $4 per 1,000 requests ($400 for 100,000 a month), Tavily charges 1 credit for a basic search and 2 for advanced ($500 on Growth, $800 PAYG), Brave Search is $5 per 1,000 requests with $5 of free credit monthly ($495), and Serper sells prepaid packs from $50 per 50,000 queries with 6-month expiry ($79.17 a month at 100,000 a month). Plans, free allowances, credit costs and worked bills for 10,000 and 100,000 searches."
seo_title: "AI search API pricing 2026: Exa, Tavily, Brave, Serper"
seo_desc: "What 100,000 AI searches a month costs from $79 to $1,600 on Exa, Tavily, Brave Search and Serper — units, free credits and worked bills."
slug: ai-search-api-pricing-exa-tavily-brave-serper-2026
date: 2026-12-18
tags: AI search, API pricing, exa, tavily, brave search, serper
---

An AI agent that answers questions needs a web search API behind it, and four of the best-known ones — **Exa**, **Tavily**, **Brave Search API** and **Serper** — all sell "a search" at prices that look close until you compare what one query costs, what is bundled with it and how the credits expire.

At **100,000 basic searches a month**, the cheapest published route is **Serper at about $79 a month** if you buy its prepaid packs to cover six months; then **Exa Lite at $400**, **Brave Search at $495** (after its $5 monthly credit), **Tavily at $500** on its Growth plan ($800 pay-as-you-go), **Exa auto/fast at $700**, **Exa Deep Search at $1,200** and **Tavily advanced search at $1,600** at the pay-as-you-go rate. Order 20 results per request on Exa and another $1,000 a month lands on the bill.

All prices here are from each vendor's own pricing page and documentation, read on **18 December 2026**, in US dollars before tax. For the language-model side of the same pipeline, see our [LLM API cost per million tokens](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/); for the vector store that holds what the agent retrieves, [vector database pricing](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/).

## The four billing models at a glance

| Vendor | What it counts | Free allowance | Entry rate | 100,000 basic searches a month |
| --- | --- | --- | --- | --- |
| **Exa** | A request (up to 10 results included) | $10 of credits a month (about 2,500 Lite searches) | $4 per 1,000 requests (Lite) | **$400** (Lite) |
| **Tavily** | API credits (1 basic / 2 advanced search) | 1,000 credits a month | $0.008 per credit pay-as-you-go | **$500** on Growth (100,000 credits) / $800 PAYG |
| **Brave Search API** | A request | $5 of credits a month (1,000 Search requests) | $5 per 1,000 requests | **$495** |
| **Serper** | A credit (one Google query) | 2,500 queries once | $1.00 per 1,000 (Starter pack) | **$79.17** via 6-month credit planning ($100 at Starter rate) |

## Exa: $4 to $15 per 1,000 requests, with content billed per page

Exa has no monthly subscription on its Developer plan: you prepay credits and draw them down. New accounts get **$10 of credits** (up to 2,500 Lite searches), and the free balance resets to $10 on the **first of every month** with no card required.

| Endpoint | Price | What is included |
| --- | --- | --- |
| `/search` (Lite) | **$4 per 1,000 requests** | Up to 10 results per request |
| `/search` (instant, legacy) | $4 per 1,000 requests | Up to 10 results; AI summaries $1 per 1,000 pages |
| `/search` (auto, fast) | **$7 per 1,000 requests** | Up to 10 results; AI summaries extra |
| `/search` (Deep Search: deep-lite, deep) | **$12 per 1,000 requests** | Multi-step results |
| `/search` (deep-reasoning) | **$15 per 1,000 requests** | Harder research tasks |
| `/answer` | **$5 per 1,000 requests** | An LLM answer with citations |
| `/contents` | **$1 per 1,000 pages** | Per content type; text, highlights and summary each count as one |
| `/monitors` | $2 per 1,000 requests | Plus $1 per 1,000 results and $1 per 1,000 AI summary pages |
| Agent | $0.012–$1.00 per run at a fixed effort | Or metered: $0.10 per ACU, $0.005 per search tool call, $0.02 per email / $0.07 per phone enrichment |

Every result above the first 10 in a request adds **$1 per 1,000 results**, and an AI-generated page summary adds **$1 per 1,000 pages**. Those two add-ons are where an Exa bill departs from the headline rate:

- **100,000 Lite searches** with the standard 10 results: **$400**.
- The same 100,000 requests asking for **20 results** each: $400 + 1,000,000 extra results × $1/1,000 = **$1,400**.
- **100,000 `/contents` calls** pulling just page text: **$100**; add highlights as well and it is $200, because each content type is billed.
- **100,000 Deep Search requests** (`deep`): **$1,200**; `deep-reasoning` is **$1,500**.
- **100,000 `/answer` requests**: **$500**.

Exa's **Growth** plan adds Zero Data Retention, 50 queries per second and a DPA; it is billed annually as prepaid credits and the pricing page does not print its price — the dashboard shows it. Enterprise is custom.

## Tavily: one credit per basic search, two per advanced

Tavily sells **API credits**, and the number a request uses depends on how deep you ask it to search.

| Plan | Credits a month | Monthly price | Per credit |
| --- | --- | --- | --- |
| Researcher | 1,000 | **Free** | — |
| Project | 4,000 | $30 | $0.0075 |
| Bootstrap | 15,000 | $100 | $0.0067 |
| Startup | 38,000 | $220 | $0.0058 |
| Growth | 100,000 | **$500** | $0.005 |
| Pay as you go | per use | **$0.008 per credit** | $0.008 |
| Enterprise | custom | custom | custom |

Credits reset on the **first day of each month**.

| Request | Credits |
| --- | --- |
| Search — basic | **1** |
| Search — advanced | **2** |
| Extract — basic | 1 per 5 successful URLs |
| Extract — advanced | 2 per 5 successful URLs |
| Map | 1 per 10 pages returned (2 with instructions) |
| Crawl | map cost + extract cost |
| Research — model=pro | 15 minimum, 250 maximum per request |
| Research — model=mini | 4 minimum, 110 maximum per request |

So a month of **100,000 basic searches** is 100,000 credits: exactly the **$500 Growth** allowance, or **$800** on pay-as-you-go. Switch every call to **advanced** and it becomes 200,000 credits — $1,600 on pay-as-you-go, while one Growth allowance covers 50,000 advanced searches. A 10,000-search month is **$80** on pay-as-you-go; the $30 Project plan only covers 4,000 basic searches.

The faster the answer has to be assembled inside Tavily rather than your own model, the more the credit count matters: a single Research call can eat 15 to 250 credits.

## Brave Search API: one flat price, and LLM-ready context inside it

Brave has consolidated its API into four plans, each including **$5 of free credits every month**:

| Plan | Price | Rate limit |
| --- | --- | --- |
| **Search** — web, LLM Context, news, images, videos and more | **$5.00 per 1,000 requests** | 50 requests/second |
| **Answers** — grounded answers plus the web results behind them | **$4.00 per 1,000 queries** + $5 per 1 million input tokens + $5 per 1 million output tokens | 2 requests/second |
| Autosuggest | $5 per 10,000 requests | 100 requests/second |
| Spellcheck | $5 per 10,000 requests | 100 requests/second |

$5 of monthly credit buys **1,000 Search requests**, so:

- **10,000 Search requests** = $50 − $5 = **$45**.
- **100,000 Search requests** = $500 − $5 = **$495**.
- **100,000 Answers queries** = $400 of query fees + $5 per million input and output tokens (the first $5 of each month free). At, say, 5,000 input tokens and 500 output tokens a query, tokens alone add 100,000 × 0.0055 × $5 = $2,750 — the token bill dwarfs the $400 query fee at that length.

The **LLM Context** endpoint is part of the Search plan at the same $5 per 1,000 requests: it returns ranked, extracted passages sized for a model, which can replace a separate scraping or extraction step. Brave's blog notes that using the free monthly credit requires attributing the Brave Search API on your website or about page.

## Serper: prepaid Google results from $0.30 per 1,000, with a 6-month clock

Serper sells **prepaid credit packs**, not a subscription. One credit is one query, and every pack's credits are valid for **6 months**. New accounts get **2,500 free queries**.

| Pack | Price | Credits | Per 1,000 | Queries per second |
| --- | --- | --- | --- | --- |
| Starter | **$50** | 50,000 | **$1.00** | 50 |
| Standard | **$375** | 500,000 | **$0.75** | 100 |
| Scale | **$1,250** | 2,500,000 | **$0.50** | 200 |
| Ultimate | **$3,750** | 12,500,000 | **$0.30** | 300 |

Prices exclude sales tax, VAT or GST. The 6-month expiry is the catch: a pack bought for a peak month and left half-used is money gone. Priced honestly over a year of steady use:

- **100,000 searches a month** = 600,000 credits every six months. That is one Standard pack (500,000 credits, $375) plus two Starter packs (100,000 credits, $100) = **$475 per six months, or $79.17 a month**. Buying Starter packs month by month instead costs $100 a month.
- **10,000 searches a month** = 60,000 credits every six months = two Starter packs, **$100 per six months, or $16.67 a month**.

Serper returns Google web results; it does not have its own index, and the pricing page does not publish separate credit multipliers for its images, news, maps or shopping endpoints.

## Side by side: 10,000 and 100,000 searches a month

| Provider / mode | 10,000 a month | 100,000 a month |
| --- | --- | --- |
| Exa — Lite search | $40 | **$400** |
| Exa — auto/fast | $70 | $700 |
| Exa — Deep Search (`deep`) | $120 | $1,200 |
| Exa — Answer | $50 | $500 |
| Tavily — basic, pay-as-you-go | $80 | $800 |
| Tavily — basic, Growth plan | — | **$500** (100,000 credits) |
| Tavily — advanced, pay-as-you-go | $160 | $1,600 |
| Brave — Search | **$45** | **$495** |
| Serper — prepaid, used within 6 months | **$16.67** | **$79.17** |

Assumes one result set of up to 10 results per request, no extra Exa content types or AI summaries, and steady monthly volume for Serper so its 6-month credits are fully used. All four have free allowances that cover small prototypes: Tavily 1,000 credits a month, Exa $10 of credits a month (about 2,500 Lite searches), Brave $5 of credits a month (1,000 Search requests), Serper 2,500 queries once.

## What decides the real bill

1. **What the unit is.** Exa bills requests (10 results whole, extras by the result), Tavily bills credits that double for advanced search, Brave bills requests at one flat price, Serper bills one credit per query.
2. **What comes back with the search.** Exa's `/contents`, AI summaries, Deep Search and Agent runs are priced on top; Brave's Search plan includes LLM Context at the same $5 per 1,000.
3. **How much you ask for.** Asking Exa for 20 results instead of 10 adds $1 per 1,000 results — $1,000 on 100,000 requests.
4. **When credits expire or reset.** Tavily and Exa reset free credits on the 1st of the month (Exa's balance resets to $10), Brave credits renew monthly, and Serper's paid credits die after 6 months.
5. **Which index answers.** Exa and Brave run their own indexes; Tavily bills for its search, extract and crawl pipeline; Serper is a Google SERP API.

## Quick checklist

1. **Prototype only?** Start on the free tier: Tavily 1,000 credits a month, Exa $10 a month, Brave 1,000 Search requests from the $5 credit, or Serper's 2,500 one-time queries.
2. **100,000 basic searches a month?** Serper at about $79 a month is the cheapest, then Exa Lite $400, Brave $495 and Tavily Growth $500.
3. **Need extracted page text, not just links?** Compare Brave's LLM Context (included at $5 per 1,000) and Exa `/contents` ($1 per 1,000 pages per content type) before adding a separate scraper — see our [web scraping API cost comparison](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/).
4. **Using advanced or deep search?** Tavily advanced doubles the credits ($1,600 per 100,000 pay-as-you-go); Exa Deep Search is $12 per 1,000 requests.
5. **Buying a Serper pack?** Match the pack to what you will use inside 6 months — 100,000 a month needs about 600,000 credits per half-year.
6. **Adding tokens on top:** the search bill is only one line; model tokens are priced separately in our [LLM API guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/).

This guide compares list prices and published credit rules on 18 December 2026; it is not a recommendation and vendors change rates without notice. Check each vendor's pricing page before committing, and note that sales tax or VAT is extra.

## Sources

- Exa, [Pricing](https://exa.ai/pricing) — Developer plan prepaid credits, no subscription or minimum; Starter free $10 credits (up to 2,500 Lite searches) resetting on the first of each month; `/search` Lite and instant $4 per 1,000 requests, auto/fast $7; base includes 10 results with $1 per 1,000 extra results; AI summaries $1 per 1,000 pages; `/answer` $5 per 1,000; `/contents` $1 per 1,000 pages per content type; `/monitors` $2 per 1,000 requests; Deep Search deep-lite/deep $12 and deep-reasoning $15 per 1,000; Agent fixed efforts $0.012 to $1.00 per run, ACU $0.10, search tool calls $0.005, email $0.02, phone $0.07; Growth billed annually, price in dashboard; Enterprise custom, checked 18 December 2026.
- Tavily, [Pricing](https://www.tavily.com/pricing) and [Credits & Pricing documentation](https://docs.tavily.com/documentation/api-credits) — Researcher free 1,000 credits a month; Project $30 / 4,000; Bootstrap $100 / 15,000; Startup $220 / 38,000; Growth $500 / 100,000; pay-as-you-go $0.008 per credit; basic search 1 credit, advanced 2; extract 1 or 2 credits per 5 URLs; map 1 or 2 per 10 pages; crawl = map + extract; research 15–250 credits (pro) or 4–110 (mini); credits reset on the 1st, checked 18 December 2026.
- Brave, [Search API pricing](https://api-dashboard.search.brave.com/documentation/pricing) and [Brave's Search API launch post (12 February 2026)](https://brave.com/blog/most-powerful-search-api-for-ai/) — Search $5.00 per 1,000 requests at 50 requests/second; Answers $4.00 per 1,000 queries plus $5 per million input and output tokens at 2 requests/second; Autosuggest and Spellcheck $5 per 10,000 requests; $5 free credits every month on every plan; attribution required to use the free credit, checked 18 December 2026.
- Serper, [serper.dev pricing section](https://serper.dev/) — prepaid credit packs with 6-month validity: Starter $50 for 50,000 credits ($1.00/1,000, 50 queries/second), Standard $375 for 500,000 ($0.75/1,000, 100 q/s), Scale $1,250 for 2,500,000 ($0.50/1,000, 200 q/s), Ultimate $3,750 for 12,500,000 ($0.30/1,000, 300 q/s); 2,500 free queries; prices exclude sales tax/VAT/GST, checked 18 December 2026.
