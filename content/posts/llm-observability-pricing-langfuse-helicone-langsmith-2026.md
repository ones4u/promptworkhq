---
title: "LLM observability in December 2026: Langfuse, Helicone and LangSmith — 1 million agent requests costs $199, $521 or $4,989"
description: "The three best-known LLM observability platforms meter the same traffic in different units. Langfuse counts traces plus every observation and score (7 million units for 1 million six-step agent traces, $521 on Core), Helicone counts requests ($79 Pro plus $119.88 of usage and storage for 1 million requests), and LangSmith counts traces ($39 per seat plus $5 per 1,000 extra traces, $4,989 for 1 million). Plans, free tiers, billable-unit rules and worked bills at 100,000 and 1 million requests."
slug: llm-observability-pricing-langfuse-helicone-langsmith-2026
date: 2026-12-18
tags: LLM observability, AI tools, SaaS pricing, langfuse, helicone, langsmith
---

Once an AI agent is in production you need to see what it did on each request: which model it called, what it retrieved, where it failed. **Langfuse**, **Helicone** and **LangSmith** all do that — and they meter the work in three different units, which turns the same **1 million agent requests a month** into wildly different bills.

Take a realistic agent: **1 million requests a month**, each recorded as one trace with about **six observations** inside it (model calls, tool calls, retrieval steps). On the pricing pages and documentation read on **18 December 2026**:

- **Langfuse Core** bills 1 million traces + 6 million observations = **7 million units**: **$521 a month** ($29 plan + $72 + $420 of usage).
- **Helicone Pro** bills **1 million requests**: **$79 + $119.88 = $198.88 a month** before storage, or about **$293** once 30 GB of request logs is added.
- **LangSmith Plus** bills **1 million traces** at $39 for one seat plus $4,950 for the 990,000 traces above the included 10,000: **$4,989 a month**.

That is a **25-fold spread** for monitoring the same traffic — and the reason is not the sticker price but what each platform counts as one billable unit. For the vector store behind the agent, see [vector database pricing](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/); for the search API it calls, [AI search API pricing](/blog/ai-search-api-pricing-exa-tavily-brave-serper-2026/). All prices in US dollars, before tax, and none of them includes the LLM API bill itself.

## The plans at a glance

| | **Langfuse** | **Helicone** | **LangSmith** |
| --- | --- | --- | --- |
| Billable unit | Trace + observation + score + facet result | Request (plus storage) | Trace (base or extended) |
| Free tier | Hobby: 50,000 units/mo, 30 days, 2 users | Hobby: 10,000 requests/mo, 1 GB, 1 seat, 7 days | Developer: $0/seat, 1 seat, 5,000 base traces/mo |
| Entry paid plan | **Core $29/mo** (100,000 units included, +$8/100k) | **Pro $79/mo** (10,000 free requests, + usage) | **Plus $39/seat/mo** (10,000 base traces included, +$5/1,000) |
| Top self-serve | Pro $199/mo; Enterprise $2,499/mo | Team $799/mo; Enterprise custom | Enterprise custom |
| 1 million requests, 6 steps each | **$521** (Core) | **$198.88** usage + storage (Pro) | **$4,989** (Plus, 1 seat) |

## Langfuse: billable units are traces plus every observation, score and facet

Langfuse's self-hosted open-source version is free under the MIT licence. On Langfuse Cloud the plans are:

| Plan | Price | Included units | What changes |
| --- | --- | --- | --- |
| **Hobby** | **Free** | 50,000 units/mo | 30 days data access, 2 users, 1,000 requests/min ingestion, 2 alerts, 1 annotation queue |
| **Core** | **$29/mo** | 100,000 units/mo | 90 days data access, unlimited users, in-app support; extra units **$8 per 100,000** |
| **Pro** | **$199/mo** | 100,000 units/mo | 3 years data access, data-retention management, unlimited annotation queues, high rate limits, SOC 2 and ISO 27001 reports, HIPAA-ready region, prioritised support |
| Teams add-on | **$300/mo** | — | Enterprise SSO (e.g. Okta), SSO enforcement, fine-grained RBAC, dedicated Slack/Teams channel |
| **Enterprise** | **$2,499/mo** | 100,000 units/mo | Everything in Pro and Teams, audit logs, SCIM API, custom rate limits, uptime and support SLAs, named lead support engineer |

**What a unit is:** Langfuse's documentation defines it as

> Units = Traces + Observations + Scores + Facet results

An **observation** is one step inside a trace — a span, a model call (Langfuse calls it a generation) or an event. A **score** is an evaluation result or user feedback. Langfuse's own worked example: 20,070 traces + 119,500 observations + 561 scores + 2,000 facet results = **142,131 billable units** (about six observations per trace). Units are counted when ingested, so deleting data or shortening retention does not lower them, and scores and observations created by Langfuse's own evaluators or annotation queues count too.

**Graduated pricing** applies to the units above the first 100,000:

| Units in the month | Price per 100,000 units |
| --- | --- |
| First 100,000 | Included in Core, Pro and Enterprise |
| 100,000–1 million | **$8** |
| 1 million–10 million | **$7** |
| 10 million–50 million | **$6.50** |
| Above 50 million | **$6** |

Worked bills on **Core** (the $29 base includes the first 100,000 units):

| Traffic | Billable units | Core total |
| --- | --- | --- |
| 100,000 traces, 1 observation each | 200,000 | $29 + $8 = **$37** |
| 100,000 traces, 6 observations each | 700,000 | $29 + $48 = **$77** |
| 1 million traces, 1 observation each | 2,000,000 | $29 + $72 + $70 = **$171** |
| **1 million traces, 6 observations each** | **7,000,000** | $29 + $72 + $420 = **$521** |

On Pro ($199) the same 7 million units would be **$691**; the extra $170 is for the longer retention, unlimited annotation queues, compliance reports and support rather than for the units. The lever with Langfuse is instrumentation: fewer spans per trace or sampling fewer traces cuts the bill directly, because every observation counts.

## Helicone: a request fee plus storage, and a tier ladder that halves at each step

Helicone's plans come with a fixed monthly fee and usage-based requests and storage on top:

| Plan | Price | Requests | Storage | Retention | Seats / organisations | Ingestion |
| --- | --- | --- | --- | --- | --- | --- |
| **Hobby** | **Free** | 10,000/mo | 1 GB | 7 days | 1 seat, 1 org | 10 logs/min |
| **Pro** | **$79/mo** | 10,000 free + usage | 1 GB free + usage | 1 month | Unlimited seats, 1 org | 1,000 logs/min |
| **Team** | **$799/mo** | 10,000 free + usage | 1 GB free + usage | 3 months | Unlimited seats, 5 orgs | 15,000 logs/min |
| **Enterprise** | Custom | Usage | Usage | Forever | Unlimited | 30,000 logs/min |

Team adds SOC 2 and HIPAA compliance and a dedicated Slack channel; Enterprise adds SAML SSO, on-prem deployment, a custom MSA and bulk cloud discounts. Helicone also lists 50% off the first year for startups under two years old with under $5M funding, free accounts for most students and educators, a $100 credit for open-source companies and non-profit discounts.

Helicone's usage-based pricing has two components, from the pricing page's own FAQ:

- **Requests:** the first 10,000 are free; after that rates decrease starting at **$0.0007 per request** and going as low as **$0.00002 per request** at high volume. The tier ladder in the page's calculator is **$700 per million** for requests 10,000–30,000, halving at each step: $350 per million for 30,000–90,000, $175 per million for 90,000–250,000, $87.50 per million for 250,000–800,000, $43.75 per million for 800,000–2.5 million, and $20 per million above 2.5 million.
- **Storage:** billed in tiers starting at **$3.25 per GB** for the first 30 GB and falling to **$0.50 per GB** above 450 GB; 1 GB is free on every plan.

Worked bills on **Pro** ($79/mo):

| Requests a month | Usage at the request tiers | Pro total (before storage) |
| --- | --- | --- |
| 10,000 | $0 | **$79** |
| 100,000 | $14 + $21 + $1.75 = **$36.75** | **$115.75** |
| **1,000,000** | $14 + $21 + $28 + $48.13 + $8.75 = **$119.88** | **$198.88** |
| 2,500,000 | **$185.50** | **$264.50** |

Storage is billed on top and long prompts make it real. The page's calculator assumes **8,000 tokens per request**: 10,000 requests at that length is about **0.30 GB** and **$0.97** of storage. Scale the same assumption to 1 million requests — 30 GB stored — and after the 1 GB free the storage charge is 29 × $3.25 = **$94.25**, taking the Pro total to about **$293 a month**. Shorter prompts or early sampling cut this line.

**One status note before you commit:** the Helicone pricing page currently carries the banner "Helicone is now part of Experiential Labs. Details to come soon", and Mintlify's announcement of 3 March 2026 said that after acquiring Helicone it would continue operating in **maintenance mode** — security updates, bug fixes and new models, with customers helped to migrate. Check the current ownership and support position before putting new production traffic on it.

## LangSmith: seats plus a per-trace rate, and a different idea of what a unit is

LangSmith's plans are per seat, and its paid plan includes a pool of traces for the whole plan:

| Plan | Seat price | Base traces included a month | Seats |
| --- | --- | --- | --- |
| **Developer** | **$0** | **5,000** base traces | 1 seat (free for new users until 12/31) |
| **Plus** | **$39 per seat/mo** | **10,000** base traces total | Unlimited at $39 each; includes 1 small serverless Agent Server |
| **Enterprise** | Custom | Custom | Self-hosted/hybrid, custom SSO, SLA |

Beyond the included traces, LangSmith bills in **LSUs (LangChain Standard Units), where 1 LSU = $1**. The pricing calculator states the rate for an additional base trace directly:

> $39 / seat / mo · includes 10K traces total · **0.005 LSU / additional trace**

That is **$0.005 per trace, or $5 per 1,000**. A trace is "a single execution of your application" — one agent run, evaluator run or playground session — and it can contain many steps (LLM calls, tool calls, retrieval), so **steps inside a trace are not billed separately**.

Retention changes the price. A **base trace** is kept for **14 days** on Cloud. An **extended trace** is kept for **180 days** (for cloud traces sent on or after 14 September 2026) and costs "an additional fee" to upgrade — the invoice shows base traces and extended-retention upgrades as two separate lines. Online evaluators and automation rules upgrade a trace's retention by default unless you turn that off, and feedback sent through the API does so when the call explicitly asks for it — so a slice of traffic scored by an online evaluator can start arriving at the higher rate.

Worked bills:

| Traffic | Developer ($0 seat) | Plus, 1 seat ($39) | Plus, 5 seats ($195) |
| --- | --- | --- | --- |
| 100,000 base traces | 95,000 × $0.005 = **$475** | $39 + 90,000 × $0.005 = **$489** | $195 + $450 = **$645** |
| **1,000,000 base traces** | 995,000 × $0.005 = **$4,975** | $39 + 990,000 × $0.005 = **$4,989** | $195 + 990,000 × $0.005 = **$5,145** |

Plus also unlocks LangSmith's Agent Server, Engine and other agent tooling metered in LSUs (an Engine run, for example, can consume roughly 7 to 45 LSUs — $7 to $45). If you only want tracing, the per-trace rate is the whole story.

## Why the same month costs $199, $521 or $4,989

The gap is the unit definition, and it maps to how much detail each platform keeps:

- **Helicone counts one request.** It is the cheapest per unit of traffic for raw gateway logging, with a fixed feature fee and a request price that falls quickly. The trade-off is depth per request: a six-step agent is still one request on the bill, and older request logs disappear after 7 days on Hobby or a month on Pro.
- **Langfuse counts every step.** A six-step agent costs seven units per request, so 1 million requests become 7 million units — $521 on Core. You pay more than Helicone, and what you buy is a full tree of observations per trace, scores, prompt management, datasets and evaluation features, with self-hosting free as a fallback.
- **LangSmith counts the trace, not the steps.** Its per-trace rate is $5 per 1,000 against Langfuse's $8 per 100,000 *units* — but one LangSmith trace with six steps costs about the same as one unit, whereas Langfuse charges seven. At 1 million traces of six steps each, LangSmith is **$4,989** against Langfuse's **$521**. LangSmith fits best when you are already in the LangChain/LangGraph stack and use Agent Server, evals and datasets as well as tracing, or when your traces are few and long.

One more lever: with Langfuse, sending one observation per trace instead of six brings 1 million requests down to **$171** on Core. With LangSmith the price does not change with the number of steps inside a trace. With Helicone the price does not change with steps at all — only with request volume and storage size.

## Quick checklist

1. **How many requests, and how many steps inside each?** 1 million requests of six steps is 7 million Langfuse units, 1 million Helicone requests and 1 million LangSmith traces.
2. **Want the cheapest monitoring at high volume?** Helicone Pro is $79 plus usage — about $199–$293 a month for 1 million requests at 8,000 tokens each — but check its current maintenance/ownership status first.
3. **Want step-level traces, scores and evals with a free self-hosted option?** Langfuse Core is $29 a month with 100,000 units, then $8 per 100,000; send fewer spans per trace to cut the bill.
4. **Already using LangChain or LangGraph?** LangSmith Plus is $39 per seat plus $0.005 per base trace above 10,000 — $4,989 for 1 million traces on one seat. Turn off automatic retention upgrades if you do not need 180-day traces.
5. **Budget for storage separately on Helicone** ($3.25 per GB after the first free GB) and for seats on LangSmith ($39 each).
6. **All three are observability only.** Add the LLM token bill from our [LLM API pricing guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/) to get the full cost per request.

This guide compares list prices and published metering rules on 18 December 2026; it is not a recommendation and vendors change rates and terms without notice. Check each vendor's current pricing page and status before committing production traffic.

## Sources

- Langfuse, [Pricing](https://langfuse.com/pricing) — Hobby free with 50,000 units/month, 30 days data access, 2 users, 1,000 requests/min ingestion; Core $29/month with 100,000 units included and $8 per 100,000 additional units; Pro $199/month; Teams add-on $300/month; Enterprise $2,499/month; graduated tiers $8 (100k–1M), $7 (1M–10M), $6.50 (10M–50M), $6 (50M+) per 100,000 units; features and retention by plan, checked 18 December 2026.
- Langfuse documentation, [Billable Units](https://langfuse.com/docs/administration/billable-units) — Units = Traces + Observations + Scores + Facet results; official example 20,070 traces + 119,500 observations + 561 scores + 2,000 facet results = 142,131 units; units counted at ingestion; self-hosted OSS free under MIT, checked 18 December 2026.
- Helicone, [Pricing](https://www.helicone.ai/pricing) — Hobby free 10,000 requests, 1 GB storage, 1 seat, 7-day retention; Pro $79/month; Team $799/month; Enterprise custom; first 10,000 requests free, then rates from $0.0007/request down to $0.00002/request; storage $3.25/GB for the first 30 GB down to $0.50/GB over 450 GB; ingestion and retention by plan; calculator example 10,000 requests at 8,000 tokens = 0.30 GB and $0.97 storage; request tier ladder in the pricing calculator ($700 per million for 10k–30k, halving to $20 per million above 2.5 million); price page banner "Helicone is now part of Experiential Labs. Details to come soon", checked 18 December 2026.
- Mintlify, [Mintlify acquires Helicone to redefine AI knowledge infrastructure](https://www.mintlify.com/blog/mintlify-acquires-helicone), 3 March 2026 — Helicone continues in maintenance mode with security updates, bug fixes and new models, with customer migration support, checked 18 December 2026.
- LangChain, [LangSmith Plans and Pricing](https://www.langchain.com/pricing) — Developer $0/seat with 1 seat and 5,000 base traces/month; Plus $39/seat/month with 10,000 base traces total, unlimited seats and 1 small serverless Agent Server; Enterprise custom; LSU $1.00; calculator line "$39 / seat / mo · includes 10K traces total · 0.005 LSU / additional trace"; base traces kept 14 days, extended traces 180 days for an additional fee; online evaluators and automation rules extend retention by default; Engine runs about 7–45 LSUs, checked 18 December 2026.
- LangChain documentation, [Usage and billing](https://docs.langchain.com/langsmith/usage-and-billing) — retention tiers on Cloud (14 days base, 180 days extended for traces sent on or after 14 September 2026); invoice shows base charge and extended retention upgrades separately; tracing and deployment billing, checked 18 December 2026.
