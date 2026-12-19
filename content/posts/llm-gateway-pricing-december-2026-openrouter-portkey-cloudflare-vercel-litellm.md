---
title: "LLM gateways and routers in December 2026: OpenRouter's 5.5%, Cloudflare's 5% and Vercel's zero markup — what routing $10,000 of model spend a month really costs"
description: "Every major LLM gateway in December 2026 passes provider token prices through at list price — the difference is where the platform charges. OpenRouter takes 5.5% on card credit purchases ($0.80 minimum), 5% in crypto and 8% on its Business plan, and charges 5% on BYOK usage above $25,000 a month. Cloudflare AI Gateway is free at the core but takes 5% on Unified Billing credits and bills logs separately. Vercel AI Gateway charges no platform fee at all, with $5 a month of free credits on the free tier. Portkey's docs still list Dev free (10,000 requests) and Pro $49 (100,000 requests), but Palo Alto Networks closed its acquisition on 29 May 2026 and licenses Prisma AIRS AI Gateway in Software NGFW credits. LiteLLM is free to self-host."
slug: llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm
date: 2026-12-19
tags: LLM gateway, OpenRouter, Portkey, Cloudflare AI Gateway, Vercel AI Gateway, LiteLLM, pricing, December 2026
---

An **LLM gateway** (or router) sits between your application and the model providers: one API key, one bill, fallbacks, caching, rate limits and spend caps across 100+ models. The useful surprise in December 2026 is that **none of the major gateways marks up the tokens**: OpenRouter, Cloudflare, Vercel and LiteLLM all pass the provider's list price through. What differs is **where the gateway makes its money** — on the credits you buy, on requests, on log storage, or on the enterprise licence.

That makes the headline comparison misleading. "OpenRouter is 5.5%" and "Cloudflare is 5%" and "Vercel is 0%" are each true, and they describe three different meters. On **$10,000 a month of model spend**, OpenRouter Standard costs **$10,550** by card, Cloudflare Unified Billing **$10,500**, and Vercel's platform fee **$0**. With **bring your own keys (BYOK)**, OpenRouter charges nothing up to **$25,000 a month** of list-price inference and **5% above it**; Vercel charges nothing by default but **$0.20 per 1,000 requests** if you switch off fallback to Vercel's keys. And a low-volume team on a cheap model can find the fixed request price (Portkey Pro, $49 for 100,000 requests) larger than the token bill itself.

Every number below was read from the vendors' own pricing pages, docs and licence pages on **19 December 2026**: OpenRouter's pricing page and FAQ, Portkey's feature-comparison docs and Palo Alto Networks' Prisma AIRS AI Gateway licensing page, Cloudflare's AI Gateway pricing, limits, Workers Logs, Observability pricing and Workers pricing pages, Vercel's AI Gateway pricing and BYOK docs, and LiteLLM's pricing page. All prices are in US dollars, before tax, unless stated.

## The gateways at a glance

| Gateway | Plans | Where the fee lands | Token markup | Free tier |
| --- | --- | --- | --- | --- |
| **OpenRouter** | Free, Standard (pay-as-you-go), Business, Enterprise | **Credit purchases**: Standard 5.5% by card ($0.80 min) or 5% crypto; Business 8%; Enterprise by contract. **BYOK**: 5% of list price above $25,000/mo | **None** — provider list price on every plan | 25+ free models, 4 free providers, 50 requests/day |
| **Portkey → Prisma AIRS AI Gateway** | Open Source (self-host), Dev (free), Pro ($49/mo), Enterprise | **Requests**: Dev 10K/month, Pro 100K/month then $9 per extra 100K up to 3M. Enterprise (Palo Alto) in Software NGFW credits | None on tokens — provider bills you | Dev: 10,000 requests/month, no overage allowed |
| **Cloudflare AI Gateway** | Workers Free / Workers Paid ($5/mo min); Enterprise | **Credits** (Unified Billing): 5% on credit purchases. **Logs**: separate allowance or Observability pricing | **None** — "no markup" on inference | Core features (analytics, caching, rate limiting, DLP) free on all plans |
| **Vercel AI Gateway** | Free tier ($5/mo credit), Paid (credits), Enterprise | **None** on tokens or platform fee; a few optional restrictions add per-request surcharges | **None** — list price, including BYOK | $5/month of credits, free-tier models, lower rate limits |
| **LiteLLM** | Open Source (self-hosted), Enterprise (annual quote) | **Licence**: Enterprise priced to request capacity; OSS $0 | None — you pay providers directly | Open-source gateway free forever |

## OpenRouter: 5.5% on the credit, 5% on BYOK above $25,000

OpenRouter has no subscription. You prepay credits and each request deducts the provider's list price from your balance. Its fee is charged **when you buy credits, not on individual requests**.

| Gate | Fee | Worked example |
| --- | --- | --- |
| Standard, card | **5.5%, $0.80 minimum** | $5 of credits costs **$5.80**; $10 costs **$10.80**; $100 costs **$105.50**; $10,000 costs **$10,550** |
| Standard, crypto (USDC) | **5%, no minimum** | $5 minimum purchase; $10 of credits costs **$10.50** |
| Business | **8%** on credit purchases | $100 of credits costs **$108**; $10,000 costs **$10,800** |
| Enterprise | Fee discounts available, by contract | — |
| BYOK | **$0 up to $25,000/month** of list-price inference; **5%** of list price above it, taken from your OpenRouter credits | $40,000 of list-price BYOK in a month → 5% of $15,000 = **$750** |

The **$0.80 minimum** matters more than it looks. Below about **$14.55** a card purchase pays the flat $0.80 rather than 5.5% — so a $5 top-up carries a 16% fee, a $10 top-up 8%, and only from $14.55 upward does the 5.5% percentage take over. If you split $10,000 of spend into 2,000 × $5 card top-ups, the fee is **$1,600** instead of $550.

The Business plan is the same token pricing as Standard — the only billing difference is the 8% credit fee, according to OpenRouter's FAQ — plus features such as EU and US in-region routing and up to 1,000 workspaces. "Free" gets 25+ free models across 4 free providers, 50 requests a day and no BYOK.

Two billing details from the pricing FAQ: an attempt that errors is **not charged** for its model tokens, so with fallback you pay only for the run that answers (and the "Zero Completion Insurance" extends this to empty responses with no finish reason, though auxiliary services that already ran — web search, file parsing — may still be billed). Routing through `openrouter/auto` adds no fee; you pay whichever model serves the request.

## Portkey: the $49 request plan, and the Palo Alto licence behind it

Portkey's own feature-comparison docs (last modified 1 October 2026) still list its self-serve plans, metered by **requests per month**:

| Plan | Price | Requests per month | Overage | Log retention |
| --- | --- | --- | --- | --- |
| Open Source | Free (self-hosted) | No limit | — | Your own |
| Dev | **$0** (free forever) | 10,000 | **None allowed** | 3 days |
| Pro | **$49/month** | 100,000 | **$9/month for every 100,000** up to **3M requests** | 30 days |
| Enterprise | Custom | Custom | Custom | Custom |

At those rates the Pro plan costs **$49 at 100,000 requests**, **$130 at 1 million** (100K included + nine blocks of $9) and **$310 at 3 million** (100K included + 29 blocks of $9). Above 3 million requests it is an Enterprise quote.

The ownership has changed, and that changes how enterprise pricing works. **Palo Alto Networks closed its acquisition of Portkey on 29 May 2026** and now sells the product as **Prisma AIRS AI Gateway**; `portkey.ai/pricing` redirects to Palo Alto's Prisma AIRS AI Gateway page. Palo Alto's "License for AI Gateway" documentation (updated 10 December 2026) says the gateway "meters AI traffic in tokens and uses Software NGFW credits", with the price per billion tokens dropping at higher volumes, and gives a conversion reference: **one billion tokens typically maps to 10 Software NGFW credits**. LLM prompts and responses are counted from the token count the LLM returns; MCP tool calls and agent-to-agent (A2A) requests count **one token per four plaintext characters**. No dollar rate is published — your Palo Alto account team calculates the credits — and the page states AI Gateway is currently available in the **US and EU regions only**.

In practice: the published Dev and Pro plan prices come from Portkey's own docs, while new enterprise buying runs through Palo Alto's credit-based licence. If you are an existing Portkey customer, ask which one your account is on.

## Cloudflare AI Gateway: free core, 5% on credits, and logs that moved in 2026

Cloudflare's core gateway features — dashboard analytics, caching and rate limiting — are **free on all plans**, and DLP scanning is free on all plans too. The metered parts sit around them:

| Item | What it costs |
| --- | --- |
| Provider tokens via **Unified Billing** | Provider list price, **no markup**, plus a **5% fee on credits purchased** ($100 credits → **$105** charge) |
| Bring your own key | Free at the gateway; your provider bills you |
| **Logs — new accounts** (first gateway on or after 24 September 2026) | Stored in Workers Logs under **Cloudflare Observability pricing** (effective 1 December 2026): **Free** 0.5 GB/day ingestion, 7-day retention; **Paid** 50 GB per billing cycle + 10 GB-month storage included, then **$0.25/GB** extra ingestion and **$0.10/GB-month** extra storage |
| **Logs — legacy accounts** (first gateway before 24 September 2026) | **Workers Free: 100,000 logs** total across all gateways; **Workers Paid: 10,000,000 logs** per gateway |
| Guardrails | Billed as **Workers AI token inference** (uses `@cf/meta/llama-guard-3-8b`) |
| Logpush exports | Billed at Logpush pricing |
| Enterprise | Invoiced billing with no service fee, volume discounts, higher rate limits |

The Workers Paid plan behind the paid tier has a **minimum charge of $5 a month** per account. Two limits shape real workloads: the **Unified Billing request rate is 200 requests per 60 seconds per account** (HTTP 429 above that, and BYOK is not subject to it), and a free account can hold **10 gateways** (20 on paid). Cached responses are answered by the gateway without inference, which is the one way to cut the token line rather than just the fee.

## Vercel AI Gateway: zero markup, $5 free credit a month

Vercel's AI Gateway charges **no markup and no platform fee on tokens** — you pay the provider's list price on both tiers, including when you bring your own key.

| | Free tier | Paid tier |
| --- | --- | --- |
| Monthly credit | **$5/month included** | Pay as you go with purchased credits |
| Model access | Free-tier-eligible models | All available models |
| Token pricing | Provider list rates, zero markup | Provider list rates, zero markup |
| Rate limits | Lower per-model limits | Higher; custom limits available |
| BYOK | Not available | Available |

Two rules from the docs matter at signup: your **$5 free credits start when you make your first AI Gateway request**, and **once you buy credits the monthly free credit no longer applies**. BYOK needs a paid tier and a positive credit balance.

The fee that catches people is **BYOK without fallback**. By default, if your own provider key fails, Vercel retries with Vercel's keys and charges that usage to your credits. If you switch on **"No Fallback to Vercel Keys"**, Vercel charges **$0.20 per 1,000 BYOK requests** ($200 per million). Some optional restrictions (regional hosting, region pinning, ZDR or audited ZDR, team-wide provider and model restrictions) also add per-request surcharges, deducted from credits — and they apply to BYOK requests too. Budgets can cap spend per team, project, API key or team member, though BYOK token spend is excluded from budgets. Enterprise teams can pay by invoice with no payment processing fees, and volume discounts on token spend are available.

## LiteLLM: free to self-host, Enterprise by quote

**LiteLLM's open-source gateway is free to self-host forever** — 100+ providers behind one OpenAI-compatible API, with virtual keys, users and teams, spend tracking, budgets, rate limits, fallbacks, request logging and Prometheus metrics. There is no per-token fee; you pay your providers directly and your own infrastructure.

**LiteLLM Enterprise** is an annual licence sized to your **annual gateway request capacity, deployment architecture and support needs — never per token**. No numeric rate is published; it is quote-only through sales, AWS Marketplace or Azure Marketplace. Enterprise adds SSO and SCIM, audit logs, secret managers and key rotation, org and team admins, multi-region control plane, 24/7 support with SLAs and air-gapped deployment. SSO is free for up to 5 users; beyond that an Enterprise licence is needed. A 30-day Enterprise trial key is available.

## $10,000 a month of model spend, priced at each gateway

Same traffic, same provider list prices. The only difference is the gateway's own line:

| How you pay | Gateway fee on $10,000 of model spend | Total for the month |
| --- | --- | --- |
| OpenRouter Standard, one card purchase | 5.5% = **$550** | **$10,550** |
| OpenRouter Standard, 2,000 × $5 card top-ups | $0.80 minimum × 2,000 = **$1,600** | **$11,600** |
| OpenRouter Standard, crypto | 5% = **$500** | **$10,500** |
| OpenRouter Business, card | 8% = **$800** | **$10,800** |
| OpenRouter Standard, BYOK ($10,000 list price, under the $25,000 allowance) | **$0** to OpenRouter | $10,000 to your provider |
| Cloudflare AI Gateway, Unified Billing | 5% = **$500** | **$10,500** (+ log costs above the allowance) |
| Vercel AI Gateway | **$0** platform fee | **$10,000** (+ any payment processing fees and enabled add-on surcharges) |
| LiteLLM Open Source | **$0** licence | $10,000 to providers + your server |
| LiteLLM Enterprise | quote | quote |
| Portkey Pro (any spend) | $49 up to 100K requests; **$130 at 1M**; **$310 at 3M**; Enterprise above | tokens + that fee |
| Prisma AIRS AI Gateway | Software NGFW credits (quote) | tokens + credits |

Where the request-priced gateways bite is cheap traffic. At an average of **$0.001 per request**, 100,000 requests cost **$100** in tokens; Portkey Pro's **$49** adds 49%. At $0.01 per request (1M requests, $10,000 of tokens) the $130 fee is **1.3%**. That is the opposite shape to OpenRouter and Cloudflare, whose percentage fee rises with spend.

BYOK above the OpenRouter allowance: at **$40,000** of list-price inference in a month, $15,000 is over the $25,000 free allowance, so the fee is **$750**, deducted from your OpenRouter credits. To hold those credits you would top up by card — $750 plus 5.5% ($41.25) = **$791.25**.

## What the gateway fee does not cover

- **The tokens themselves.** Every gateway bills the provider's list price (or lets the provider bill you with BYOK). The 5.5%, 5%, 8% or $49 is on top.
- **Auxiliary services.** OpenRouter notes that web search and file parsing that already ran may still be billed when a response is empty.
- **Log storage and export.** Cloudflare now splits logs between two regimes depending on when the account created its first gateway (24 September 2026), and new accounts follow Observability pricing from 1 December 2026. Portkey's plan includes 3 or 30 days of logs; longer retention is Enterprise. LiteLLM's storage is your own database.
- **Retries and fallbacks.** OpenRouter does not charge failed attempts' model tokens. Vercel's default BYOK fallback charges Vercel-key usage to your credits.
- **Guardrails and DLP.** Cloudflare's DLP scanning is free; Guardrails is billed as Workers AI tokens.
- **Payment processing.** Vercel says you are responsible for payment processing fees that may apply; enterprise invoicing avoids them.

## Quick checklist

1. **Start with the meter, not the percentage.** Credits (OpenRouter, Cloudflare) cost a percentage of spend. Requests (Portkey) cost the same at any spend. Vercel and LiteLLM OSS charge nothing on the gateway itself.
2. **Small top-ups on OpenRouter pay the 5.5% or $0.80 minimum, whichever is bigger** — buy at least $14.55 at a time to avoid the flat fee, or use crypto at 5% with no minimum.
3. **BYOK is not automatically free everywhere.** OpenRouter: free to $25,000/month list price, then 5%. Vercel: free by default, $0.20 per 1,000 requests if "No Fallback" is on. Cloudflare: free at the gateway.
4. **Count logs.** On Cloudflare, accounts created from 24 September 2026 use Workers Logs and Observability pricing (free 0.5 GB/day, 7 days; paid 50 GB/cycle, $0.25/GB and $0.10/GB-month beyond). Legacy accounts have 100,000 logs free or 10 million on Workers Paid.
5. **Check which Portkey you are buying.** Dev/Pro plan prices are in Portkey's docs; the enterprise product is now Palo Alto's Prisma AIRS AI Gateway, licensed in Software NGFW credits (about 10 credits per billion tokens) and available in the US and EU.
6. **Use Vercel's $5/month free credit before buying credits** — the free credit stops once you purchase any.
7. **Compare with the raw API bill** in our [LLM API pricing guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), and if you also need tracing, [LLM observability pricing](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/) is a separate line.

Prices and plan features in this guide were read from the vendors' own pages on 19 December 2026 and may change; check the vendor page at signup. This is general information, not a recommendation to buy any plan.

## Sources

- OpenRouter, [Pricing](https://openrouter.ai/pricing) — plans Free/Standard/Business/Enterprise; platform fees 5.5% Standard, 8% Business, fee discounts available Enterprise; 25+ free models and 4 free providers on Free (50 requests/day); 700+ models/100+ providers on Standard and Business; BYOK: $25,000 of list-price inference a month with no fee, 5% fee after; "inference is billed at the provider's list price on every plan … fee is charged when you buy credits, never on individual requests"; failed attempts not charged; Zero Completion Insurance; openrouter/auto adds no fee; checked 19 December 2026.
- OpenRouter, [FAQ](https://openrouter.ai/docs/faq) — 5.5% ($0.80 minimum) fee on card credit purchases and 5% on crypto (no minimum); fee added on top of credit: $5 credits costs $5.80 by card or $5.25 by crypto; $5 minimum crypto purchase via Coinbase; BYOK allowance measured by list-price inference cost; checked 19 December 2026.
- Portkey, [Feature Comparison docs](https://portkey.ai/docs/product/product-feature-comparison) — Open Source no request limit; Dev (free forever) 10K requests/month, no overage; Pro $49/month 100K requests, $9/month for every 100K up to 3M requests; Enterprise custom; retention 3 days / 30 days; last modified 1 October 2026, checked 19 December 2026.
- Palo Alto Networks, [Palo Alto Networks Completes Acquisition of Portkey](https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-portkey-to-secure-ai-agents), 29 May 2026 — acquisition closed, Portkey becomes the core AI Gateway for Prisma AIRS; checked 19 December 2026.
- Palo Alto Networks, [License for AI Gateway](https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/license-ai-gateway), updated 10 December 2026 — meters AI traffic in tokens, Software NGFW credits, cost per billion tokens, one billion tokens typically map to 10 Software NGFW credits, LLM tokens counted from response objects, MCP and A2A one token per four plaintext characters, US and EU regions only; checked 19 December 2026.
- Cloudflare, [AI Gateway pricing](https://developers.cloudflare.com/ai-gateway/reference/pricing/) — core features free on all plans; DLP free; logs in Workers Logs for accounts created on or after 24 September 2026, Legacy Logs before (Workers Free 100,000 logs across all gateways, Workers Paid 10,000,000 per gateway); Unified Billing 5% fee on credits ($100 → $105), no markup on inference; Guardrails billed as Workers AI inference; Logpush billed at Logpush pricing; checked 19 December 2026.
- Cloudflare, [AI Gateway limits](https://developers.cloudflare.com/ai-gateway/reference/limits/) — 10 gateways free / 20 paid; Unified Billing 200 requests per 60 seconds per account (HTTP 429); BYOK not subject to it; checked 19 December 2026.
- Cloudflare, [Observability pricing](https://developers.cloudflare.com/observability/pricing/) — effective 1 December 2026; Free 0.5 GB/day ingestion and 7-day retention; Paid 50 GB per billing cycle and 10 GB-month storage included, $0.25 per GB extra ingestion, $0.10 per GB-month extra storage; AI Gateway logs in the shared allowance; checked 19 December 2026.
- Cloudflare, [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) — Workers Paid minimum charge $5 USD per month per account; checked 19 December 2026.
- Vercel, [AI Gateway Pricing](https://vercel.com/docs/ai-gateway/pricing) — no markup, no platform fee on tokens; free tier $5/month credit, subset of models, lower rate limits, BYOK not available; paid tier pay-as-you-go credits; free credits start on first request and monthly free credit no longer applies once credits are purchased; BYOK without fallback $0.20 per 1,000 requests ($200 per million); add-on surcharges for optional restrictions; last updated 16 December 2026, checked 19 December 2026.
- Vercel, [Bring Your Own Key (BYOK)](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) — BYOK paid tier only, positive credit balance required; fallback to Vercel keys on by default; No Fallback to Vercel Keys $0.20 per 1,000 requests; budgets exclude BYOK spend; last updated 17 December 2026, checked 19 December 2026.
- LiteLLM, [Pricing](https://www.litellm.ai/pricing) — open source $0 self-hosted; Enterprise annual, sized to annual gateway request capacity, deployment architecture and support needs, never per token, talk to sales; 30-day trial key; AWS/Azure Marketplace; checked 19 December 2026.
- LiteLLM, [Enterprise docs](https://docs.litellm.ai/docs/enterprise) — Enterprise licence key on the same gateway; SSO and SCIM, audit logs, org and team admins, secret managers, multi-region, SLAs; SSO free for up to 5 users; SOC 2 Type II; checked 19 December 2026.
