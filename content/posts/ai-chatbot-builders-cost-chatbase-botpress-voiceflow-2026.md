---
title: "AI chatbot builders in December 2026: Chatbase, Botpress and Voiceflow — what 1,000 conversations a month costs"
description: "Chatbase sells message credits (1 to 5 per reply), Botpress sells conversations ($0.50 to $0.65 each beyond the plan), and Voiceflow passes through its own rate card at $0.005 a message plus model tokens. The same 1,000 conversations of 10 replies each cost $390 on Chatbase, about $745 on Botpress and about $94 of usage on Voiceflow — before a plan fee it does not publish."
slug: ai-chatbot-builders-cost-chatbase-botpress-voiceflow-2026
date: 2026-12-18
tags: AI tools, SaaS pricing, chatbots, chatbase, botpress, voiceflow
---

Three of the best-known tools for building a custom AI chatbot bill the same customer conversation in three different units. **Chatbase** charges **message credits per AI reply** (1 to 5 credits depending on the model). **Botpress** charges **conversations**, where a conversation is any exchange with at least two user messages. **Voiceflow** charges **per message sent to the agent, plus the model's tokens** at published pass-through rates — and does not print a plan price on its pricing page at all.

The unit decides the bill more than the sticker price does. This guide prices the same month of support on all three: **1,000 conversations, an average of 10 replies each — 10,000 replies a month** — using the pricing pages and documentation each company published on **18 December 2026**. All prices in US dollars, before tax. For the helpdesk layer these bots plug into, see our [AI support agents comparison](/blog/ai-support-agents-intercom-zendesk-tidio-2026/); for the cost of the voice minutes Botpress and Voiceflow also meter, our [AI phone agents guide](/blog/ai-phone-agents-cost-vapi-retell-bland-2026/).

## The workload

| Assumption | Value |
| --- | --- |
| Conversations a month | **1,000** |
| Average AI replies per conversation | **10** |
| Total AI replies a month | **10,000** |
| Model tier for the base case | the cheapest 1-credit / low-cost tier each vendor offers |
| Extra behaviours (actions, tools, voice) | none in the base case; priced separately below |

## Chatbase: $40 to $500 a month, metered in message credits

Chatbase's self-serve plans (monthly price, with the yearly-billed price in brackets):

| Plan | Monthly billing | Yearly billing | Message credits a month | Seats |
| --- | --- | --- | --- | --- |
| Hobby | **$40** | $32 | 700 | 2 members |
| Basic | **$150** | $120 | 4,000 | Unlimited, no seat fees |
| Business | **$500** | $400 | 15,000 | Unlimited, no seat fees |
| Enterprise | Custom | Custom | Custom | Unlimited |

There is no free plan: every self-serve plan starts with a **7-day free trial**, capped at 500 credits on Hobby, 1,500 on Basic and 2,500 on Business. Running out does not stop the agent if you turn on **auto-recharge**, which adds credits at **$40 per 1,000** — those credits do not expire. Plan credits reset at 00:00 UTC on the 1st of each calendar month whatever your billing date, and unused plan credits do not roll over — yearly plans reset monthly too.

### What a reply costs in credits

The credit cost is set by the model you choose:

| Credits per reply | Models listed by Chatbase |
| --- | --- |
| 1 | Auto (default), GPT-6 Luna, Claude 5.5 Haiku and other lightweight models |
| 2 | GPT-6.1 Sol, GPT-6.1 Terra, Claude 5.5 Sonnet, Gemini 3.8 Flash |
| 4 | GPT-5.5 |
| 5 | Claude 5.5 Opus |

Two multipliers matter:

- A reply that triggers an **Action** (booking, lookup, escalation) uses the model twice — **2× the model's credits**.
- Starting a **Procedure** adds the model's credits once more.
- **Voice calls** cost **6 credits a minute** plus the model's credits for each reply, with a full minute billed at the start.

### 10,000 replies a month on Chatbase

| Configuration | Credits needed | Monthly cost | Notes |
| --- | --- | --- | --- |
| Hobby, 1-credit model | 700 | $40 | only 70 conversations of 10 replies |
| **Basic + auto-recharge, 1-credit** | 4,000 + 6,000 | **$390** ($150 + $240) | cheaper than Business at this volume |
| **Business, 1-credit** | 15,000 | **$500** | covers 1,500 conversations |
| Basic + auto-recharge, yearly billing | 4,000 + 6,000 | $360 (annual) | $120 + $240 |
| Business, yearly billing | 15,000 | $400 (annual) | |
| Basic + auto-recharge, every reply triggers an Action (2×) | 4,000 + 16,000 | $790 ($150 + $640) | |
| Business + auto-recharge, every reply triggers an Action | 15,000 + 5,000 | $700 ($500 + $200) | |

The interesting number is the crossover. On monthly billing, Basic plus auto-recharge costs **$150 + $0.04 per credit above 4,000**, while Business costs a flat $500 for 15,000 credits. They meet at:

> $150 + $0.04 × (credits − 4,000) = $500 → **12,750 credits**

Below 12,750 credits (about 1,275 conversations of 10 replies on a 1-credit model), **Basic plus top-ups is cheaper than Business**. Above it, Business wins. On yearly billing the crossover falls to **11,000 credits** ($120 + $0.04 × 7,000 = $400).

And if you use a 2-credit model for all 10,000 replies (20,000 credits), Business at $500 plus 5,000 top-up credits at $40 per 1,000 is **$700 a month**. On the 5-credit Opus tier the same month is 50,000 credits — 15,000 on Business plus 35,000 top-ups — **$1,900 a month**. Model choice is the largest single lever on this bill.

## Botpress: conversations, with AI spend billed at cost

Botpress prices **conversations**, not replies, and prints annual-billed prices on its pricing page (the toggle says annual saves 20%):

| Plan | Price | Conversations included | Extra conversations | AI usage included |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 a month | none (no top-ups) | — |
| Plus | **$150/mo billed annually** | 250 a month | 100 for **$65** ($0.65 each) | $25 |
| Team | **$750/mo billed annually** | 1,500 a month | 100 for **$50** ($0.50 each) | $150 |
| Enterprise | Custom | Custom | Custom | Custom |

What Botpress counts as a conversation is generous compared with a per-reply meter: **any exchange with at least two messages from the end user in the billing month**. AI-only and human-assisted conversations count the same, a conversation that spans two months counts in both, each anonymous session counts separately, and **for voice calls 3 minutes counts as 1 conversation**. So a 10-message chat is one conversation here, where it was 10 replies on Chatbase.

Two mechanisms to know:

- **Overage is automatic.** At 95% of quota a pack of 100 conversations is added; packs persist month to month, but unused conversations in a pack expire at month end. Auto-recharge on packs cannot be turned off on paid plans.
- **AI usage is at cost.** Every included conversation carries **$0.10 of AI usage** (that is what the $25 on Plus and $150 on Team buy: 250 and 1,500 conversations). Beyond that, Botpress auto-buys $10 credit grants at cost when you reach 95% of your AI spend limit; those credits carry over for up to 12 months. Storage add-ons are $40 a month.

### 1,000 conversations a month on Botpress

| Configuration | Cost | Arithmetic |
| --- | --- | --- |
| Plus + extra packs | **$670** before extra AI spend | $150 + 8 packs × $65 (750 needed → 8 packs of 100) |
| Plus + extra AI usage | **≈$745** | $670 + ($100 − $25 included) at cost |
| Team | **$750** | 1,500 conversations and $150 AI usage included |

At 1,000 conversations the Plus route and Team land within about $5 of each other: Plus at $150 + $520 in packs + roughly $75 of AI spend, against Team at $750 flat with 1,500 conversations included. Team also brings unlimited seats (Plus has 3), so for a team this volume is where Team starts to make sense. Botpress's own page notes Team also adds teams, routing and role-based access.

## Voiceflow: no plan price on the page, a public rate card underneath

Voiceflow's pricing page on **18 December 2026** prints **no plan prices at all**. It offers two doors: "Agencies & Partners" (free trial, no credit card, usage-based billing) and "Businesses" (book a demo, request pricing). Its billing documentation says the amounts for each plan are shown in **Plans and Billing** inside the account; the plans named are Free, Pro, Business and Enterprise, with add-ons for extra editor seats, phone numbers and concurrent calls.

Third-party trackers (G2 and others) report **Pro around $60 a month and Business around $150 a month**, but those are not numbers Voiceflow publishes today, and what usage allowance those fees include is not public either. Treat them as reported, not quoted.

What Voiceflow **does** publish is its **credits pricing table**, last updated 8 December 2026. On self-serve plans it shows dollar rates:

| Item | Self-serve rate |
| --- | --- |
| Chat usage — every message a user sends, or a request to the Agent runtime (launch events excluded) | **$0.005** |
| Phone usage | **$0.05 a minute** |
| LLM tokens | per 1,000 input / output tokens, by vendor (examples: claude-haiku-4-5 at $0.00125 / $0.00625; voiceflow-core-4.2 at $0.0028 / $0.0088; voiceflow-flash-4.3 at $0.0015 / $0.005) |
| Speech-to-text and text-to-speech | charged per minute or per 1,000 characters on top |

### 10,000 replies a month on Voiceflow

Because Voiceflow passes through model tokens, the estimate needs two assumptions. Using the **claude-haiku-4-5 entry in Voiceflow's rate card at $0.00125 per 1K input and $0.00625 per 1K output**, and assuming **2,000 input + 300 output tokens per reply**:

| Line | Monthly |
| --- | --- |
| 10,000 messages × $0.005 | **$50.00** |
| 20 million input tokens × $0.00125 per 1K | $25.00 |
| 3 million output tokens × $0.00625 per 1K | $18.75 |
| **Usage total** | **≈$93.75** |
| Plan fee | not published — reported Pro from ~$60 a month; included allowance unknown |

So the usage meter on Voiceflow is the cheapest of the three at this volume — about **9.4 cents per conversation** of 10 replies — but the total depends on a plan fee and included allowance that Voiceflow only shows inside the account. With a heavier model the token line rises: the same traffic on voiceflow-core-4.2 ($0.0028 / $0.0088 per 1K) is $56 + $26.40 = $82.40 of model spend, for **$132.40** of usage before the plan fee. (For what those token rates look like when you buy them directly, see our [LLM API pricing guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/).)

## The same month on all three

| | Chatbase (Basic + auto-recharge) | Chatbase (Business) | Botpress (Plus + packs + AI) | Botpress (Team) | Voiceflow |
| --- | --- | --- | --- | --- | --- |
| Billable unit | message credit per reply | message credit per reply | conversation (≥2 user messages) | conversation (≥2 user messages) | message + model tokens |
| Included in plan | 4,000 credits | 15,000 credits | 250 conversations + $25 AI | 1,500 conversations + $150 AI | unknown |
| 1,000 conversations, 10 replies each | **$390** | **$500** | **≈$745** | **$750** | **≈$94 usage + plan fee** |
| Per conversation | $0.39 | $0.50 | $0.75 | $0.75 | ≈$0.09 + fee |
| If conversations get 2× longer (20 replies) | $790 (needs 20,000 credits) | $700 (Business + top-up) | unchanged at $750 on Team | unchanged on Team | about $188 usage |
| If a reply triggers an Action | 2× credits | 2× credits | no extra conversation charge; AI usage at cost | same | messages + tokens only |
| Cheapest tier for small volume | Hobby $40 | — | Plus $150 | — | not published |

The pattern: **Chatbase bills talkativeness** — every reply costs, so a longer chat costs more. **Botpress bills the conversation** — a 10-message and a 40-message chat both count as one, provided the user sent at least two messages. **Voiceflow bills the raw materials** — every message and every token, at near-cost, with the plan fee kept off the page.

## Which one fits which team

- **A single operator with a support bot and low volume:** Chatbase Hobby at $40 or Basic at $150. The auto-recharge top-up at $40 per 1,000 credits makes Basic flexible enough to stay on instead of jumping to Business until about 12,750 credits.
- **Chatty bots with long back-and-forth conversations:** Botpress. Its conversation unit does not grow with the number of replies; a 30-minute voice call is 3 conversations. If your average conversation is 10 replies, Chatbase Basic at $390 is still half the price — it is only when conversations get long, or when you need unlimited seats, that Botpress's unit works in your favour. (If the bot answers from your own documents, the storage side is priced separately — see our [vector database cost guide](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/).)
- **Teams that want control of the model and care about token cost:** Voiceflow. It is the only one of the three that publishes pass-through token rates and lets you pick the model per workflow; the total is transparent only once you can see the in-account plan fee.
- **Anyone on a 5-credit frontier model:** watch Chatbase — 10,000 replies on Opus at 5 credits is 50,000 credits, or $1,900 a month with top-ups. The same month on a 1-credit model is $390.

## What we did not verify

These are the prices and rules published on **18 December 2026**, in US dollars, before tax. We have not run this workload on any of the three. The Voiceflow total is incomplete by design: it does not print its plan fees, so the $93.75 figure is usage only at one assumed token profile, not a bill. Botpress's monthly-billed prices are not printed separately on the page we read (it shows annual-billed prices and states annual saves 20%), and the AI-spend figure on Botpress is an estimate at $0.10 per conversation, the rate Botpress itself uses for included usage.

## Sources

- Chatbase, [Pricing](https://www.chatbase.com/pricing) — Hobby $40 monthly / $32 yearly (700 credits, 2 members), Basic $150 / $120 (4,000 credits, unlimited members), Business $500 / $400 (15,000 credits), Enterprise custom; yearly 20% off; auto-recharge credits $40 per 1,000 that do not expire; credits reset at the start of each calendar month; Actions multiply credit use; 40 MB per agent with extra storage add-on, checked 18 December 2026.
- Chatbase, [Which AI model should your agent use? Models and credits compared](https://www.chatbase.com/docs/user-guides/chatbot/models-comparison) — 1 credit per reply for Auto, GPT-6 Luna and Claude 5.5 Haiku; 2 credits for GPT-6.1 Sol, GPT-6.1 Terra, Claude 5.5 Sonnet and Gemini 3.8 Flash; 5 credits for Claude 5.5 Opus; an Action reply uses the model twice; 1,000 replies cost 1,000 to 10,000 credits depending on model and actions, checked 18 December 2026.
- Chatbase, [Track message credit usage across your workspace](https://www.chatbase.com/docs/user-guides/workspace/usage) — what uses credits (replies, attachments, helpdesk drafts, Slack, voice at 6 credits a minute, Missions at 2 credits a step, tests), credits reset at 00:00 UTC on the 1st, plan credits do not roll over, annual plans reset monthly, auto-recharge credits do not expire and are used after plan credits, 7-day trial credit caps (500 / 1,500 / 2,500), checked 18 December 2026.
- Chatbase (company blog), [Chatbase Pricing in 2027: Plans and Message Credits](https://www.chatbase.com/blog/chatbase-pricing), published 10 December 2026, updated 17 December 2026 — no free plan, 7-day trial, add-ons (remove branding $99/mo, extra agents $25/agent/mo, extra storage $25 per 10 MB/mo), full model credit tiers including GPT-5.5 at 4 credits, voice calls at 6 credits a minute plus model credits, checked 18 December 2026.
- Botpress, [Pricing](https://botpress.com/pricing) — Free (100 conversations, 3 seats, 3 AI agents), Plus $150/mo billed annually (250 conversations, packs of 100 for $65, $25 AI usage included, 3 seats, unlimited agents), Team $750/mo billed annually (1,500 conversations, packs of 100 for $50, $150 AI usage included, unlimited seats), Enterprise custom; annual saves 20%; $0.10 AI usage per conversation; auto packs at 95% of quota; unused pack conversations expire at month end; what counts as a conversation (≥2 user messages, cross-month counts in both, anonymous sessions separate, 3 voice minutes = 1 conversation); $10 AI credit grants at 95% at cost, carry over up to 12 months; storage add-on $40/mo, checked 18 December 2026.
- Voiceflow, [Pricing](https://www.voiceflow.com/pricing) — page offers Agencies & Partners and Businesses tracks and prints no plan prices, checked 18 December 2026.
- Voiceflow Docs, [Credits pricing table](https://www.voiceflow.com/docs/documentation/account-management/billing/credits-pricing-table), last updated 8 December 2026 — self-serve rates: chat usage $0.005 per message or runtime request (launch events excluded), phone usage $0.05 per minute, LLM tokens per 1K input/output (claude-haiku-4-5 $0.00125/$0.00625, voiceflow-core-4.2 $0.0028/$0.0088, voiceflow-flash-4.3 $0.0015/$0.005), STT/TTS rates, Enterprise credit units (1 per chat message, 10 per phone minute), checked 18 December 2026.
- Voiceflow Docs, [Billing overview](https://www.voiceflow.com/docs/documentation/account-management/billing), last updated 10 December 2026 — plans (Free, Pro, Business, Enterprise), amounts shown in Plans and Billing, add-ons for editor seats, phone numbers and concurrent calls, credits balance, auto top-ups, one-time credit purchase, checked 18 December 2026.
- G2, [Voiceflow Pricing](https://www.g2.com/products/voiceflow/pricing) — listed Pro from $60/month and Business from $150/month (third-party reported, not Voiceflow's published price), checked 18 December 2026.
