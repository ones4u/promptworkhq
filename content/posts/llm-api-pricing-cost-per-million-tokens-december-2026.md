---
title: "What 10 million tokens a month costs on GPT-6.3, Claude and Gemini in December 2026"
description: Every current model's list price per million tokens from OpenAI, Anthropic and Google, costed against the same workload — and the four rules in those price pages that decide whether your bill matches the table.
slug: llm-api-pricing-cost-per-million-tokens-december-2026
date: 2026-12-18
tags: AI tools, SaaS pricing, API costs
---

## Quick Summary (TL;DR)

- **On the same workload — 10 million input tokens and 2 million output tokens a month, with 70% of the input cached — the December 2026 list prices run from $1.37 a month on GPT-6 Luna or Claude Haiku 5.5 to $106.80 on GPT-6.3 Astra, a 78× spread.** The balanced tier is $26.70 on GPT-6.2 Sol and Claude Sonnet 5.5, and $20.03 on Gemini 4 Hydrogen.
- **Output tokens cost 4–5× input tokens, cached input is billed at one-twentieth of the input rate, and long prompts carry surcharges:** OpenAI doubles its rates at 272,000 input tokens and above, Anthropic's Haiku 5.5 jumps fivefold above 100,000 tokens, and Gemini 4 charges one rate at any length.
- **Two Google changes are already scheduled: Gemini 3.8 Flash doubles from $0.75/$3.75 to $1.50/$7.50 on 1 January 2027 (the workload goes from $10.28 to $20.55 a month), and from 12 January 2027 Gemini 4 cache writes cost 1.25× the base input rate.** Batch processing is 50% off at all three providers.

Every provider now publishes a table of dollars per million tokens, and the tables look comparable. They are not, quite. The same workload can cost $1.37 or $106.80 a month depending on which model answers it, and four rules buried in the price pages — cache reads, long-prompt surcharges, batch discounts and a tokenizer change — move the real bill further than the headline rate suggests.

Below are the list prices OpenAI, Anthropic and Google published on **18 December 2026**, costed against one workload: a customer-facing assistant that sends **10 million input tokens and 2 million output tokens a month**, with **70% of the input a repeated system prompt** that can be served from cache.

## The workload, priced

All figures are US dollars a month at standard (non-batch) rates, before tax. "Cached" is 7 million input tokens read at the cached-input rate; the other 3 million input tokens and all 2 million output tokens are at the full rate.

| Model | Input / output per 1M | Cached input | Cost for 10M in + 2M out, 70% cached |
| --- | --- | --- | --- |
| GPT-6.3 Astra | $8 / $40 | $0.40 | **$106.80** |
| Claude Fable 5.2 | $8 / $40 | $0.20 | **$105.40** |
| Claude Opus 5.5 | $4 / $20 | $0.20 | **$53.40** |
| Gemini 4 Carbon | $4 / $20 | $0.20 | **$53.40** |
| Gemini 4 Neon | $3 / $15 | $0.15 | **$40.05** |
| GPT-6.2 Sol | $2 / $10 | $0.10 | **$26.70** |
| Claude Sonnet 5.5 | $2 / $10 | $0.10 | **$26.70** |
| Gemini 4 Hydrogen | $1.50 / $7.50 | $0.075 | **$20.03** |
| GPT-6.1 Terra | $1 / $5 | $0.05 | **$13.35** |
| Gemini 3.8 Flash (to 31 Dec 2026) | $0.75 / $3.75 | $0.075 | **$10.28** |
| GPT-6 Luna | $0.10 / $0.50 | $0.01 | **$1.37** |
| Claude Haiku 5.5 (prompts ≤100K) | $0.10 / $0.50 | $0.01 | **$1.37** |

The spread between the most and least expensive model here is **78×**, and the three providers' "balanced" tiers land within a few dollars of each other: GPT-6.2 Sol and Claude Sonnet 5.5 are both $2 in and $10 out, and Gemini 4 Hydrogen undercuts both at $1.50 and $7.50. That convergence is not an accident — it is where the market has settled for a general-purpose model — and it is the tier most applications should be budgeting against.

## Rule one: output costs four to five times input

Every model on every list charges more for tokens it writes than tokens it reads. The ratio runs from 4× (Gemini 4 Hydrogen, Claude Sonnet 5.5) to 5× (GPT-6.3 Astra, Claude Fable 5.2).

For the workload above, output is only a sixth of the tokens but a much larger share of the bill: on GPT-6.3 Astra, 2 million output tokens cost **$80** of the $106.80, while 3 million full-rate input tokens cost $24. Anyone budgeting from "input tokens are the big number" gets it backwards. The lever that matters is **how long the answers are**, not how long the prompt is.

## Rule two: cached input is one-twentieth of the price, and it changes the ranking

Cached input is billed at 1/20 of the standard input rate on every provider (GPT-6.3 Astra $0.40 against $8; Claude Fable 5.2 $0.20 against $8; Gemini 4 Carbon $0.20 against $4). For a support assistant that resends the same 3,000-token instructions with every message, that is the difference between $24 and $2.80 on the input side.

Two qualifications come with it, both from the price pages:

- **Google's caching is implicit-only on the Gemini 4 models** — "explicit caching is not supported" — and from **12 January 2027 cache writes on all Gemini 4 models will cost 1.25× the base input rate**, with a default five-minute cache life. A budget built on today's implicit-cache discount is a budget with an expiry date.
- **Anthropic charges separately for writing a cache**: $2.50 per million tokens for a five-minute write and $4 for an hour on Sonnet 5.5, against $0.10 for a cache hit. Caching a prompt you use twice costs more than not caching it.

## Rule three: long prompts carry a surcharge, and the threshold is specific

OpenAI: at **272,000 input tokens and above**, the Long rates apply to every token in the request — GPT-6.3 Astra goes from $8/$40 to **$16/$80**, GPT-6.2 Sol from $2/$10 to **$4/$20**. Below 272,000 tokens, the short rates apply to the whole request.

Anthropic applies its own threshold inside Haiku 5.5: **$0.10/$0.50 for prompts up to 100,000 tokens, $0.50/$2.50 above it** — a fivefold jump, not a doubling, which makes a 120,000-token prompt on Haiku roughly 5× dearer per token than a 90,000-token one.

Google's Gemini 4 models charge one rate at any prompt length. The 1M-token context window is therefore an economic advantage, not just a technical one.

## Rule four: Anthropic's newer tokenizer bills 30% more tokens for the same text

This is the least visible difference between the providers and the one most likely to explain a bill that does not match a table. Anthropic's pricing documentation states that **Claude 4.7 and later models use a newer tokenizer that produces approximately 30% more tokens for the same text** than Sonnet 4.6 and earlier.

Put simply: Claude Sonnet 5.5 at $2 per million tokens and Claude Sonnet 4.6 at $3 per million are not 33% apart in cost per word — the newer model's tokens are smaller, so the same document costs about 30% more tokens, and the effective gap narrows to roughly 13% per character of text. If you switch models mid-project, re-measure your token counts rather than converting the old ones.

## What the discounts and surcharges do

| Mechanism | OpenAI | Anthropic | Google |
| --- | --- | --- | --- |
| Batch (results within 24 hours) | 50% off standard | 50% off standard | 50% off standard |
| Background / deferred processing | 30% off for a 2-hour window, 40% for 8 hours (named models) | — | — |
| Long-prompt premium | 2× above 272K input tokens | 5× above 100K on Haiku 5.5 | none on Gemini 4 |
| Data-residency premium | +10% (models released from 5 March 2026) | regional endpoints +10% on cloud platforms | not listed for these models |
| Built-in web search | $10 per 1,000 calls plus content tokens | — | 5,000 free searches a month, then $14 per 1,000 |
| Free tier | none on the API | none on the API | free tier on several models |

Two numbers in that table are worth expanding, because they are where small projects overspend:

- **OpenAI's Fast mode** (formerly priority processing) is **3× the standard rate**: GPT-6.2 Sol at $6/$30 against $2/$10. The promotional Ultrafast pricing ends **28 February 2027**, after which Ultrafast costs 6× standard for Astra and Sol models.
- **Search grounding is priced per query, not per answer.** A Gemini answer that triggers three search queries costs three times the grounding fee. At $14 per 1,000 queries, a research tool making 50,000 grounded calls a month with two queries each pays about **$1,260** in grounding alone — more than the tokens for many workloads.

## The January 2027 price change to budget for

Google's **Gemini 3.8 Flash** is at an introductory rate until the end of 2026: $0.75 in, $3.75 out, $0.075 cached. From **1 January 2027** those become **$1.50, $7.50 and $0.15** — the same proportions, twice the price. Storage for explicit caching doubles too, from $0.50 to $1.00 per million tokens per hour.

For a team that chose Flash for cost, the same workload above goes from **$10.28 to $20.55 a month**, which puts it in line with GPT-6.1 Terra and a little above Gemini 4 Hydrogen. If you are choosing a model for January, price it at the January rate.

## How to choose, given all that

- **A high-volume, narrow task** — classification, extraction, routing, short replies: GPT-6 Luna or Claude Haiku 5.5 at $0.10/$0.50, with Gemini 3.8 Flash as the cheap multimodal option if it stays in budget after January. Watch the 100K threshold on Haiku.
- **A general assistant with a long system prompt**: the balanced tier, and cache aggressively. Gemini 4 Hydrogen is the cheapest of the three at equal prompt lengths; Sol and Sonnet 5.5 are priced identically and should be compared on output quality, not on price.
- **Hard reasoning or long agent runs**: Opus 5.5, Gemini 4 Carbon or Astra, and then the batch discount matters more than the model choice — 50% off is worth more than picking the cheaper of two frontier models.
- **Anything with a bursty pattern**: check whether your provider's batch or background window fits. A 40% discount for an 8-hour completion window is a straightforward trade for anything that is not a live chat.

## What we did not verify

These are list prices read from the three providers' own pricing pages on **18 December 2026**, in US dollars, for standard pay-as-you-go text in and text out. They exclude enterprise agreements, committed-use discounts, sales-negotiated rates, taxes and regional surcharges beyond those noted. The workload is a model, not a benchmark: your own token counts depend on prompt length, answer length and how much of your prompt actually caches. Prices in this category change monthly — the Google changes on 1 January and 12 January 2027 are already scheduled — so check the page before you sign a budget.

## Frequently Asked Questions

### How much does 10 million tokens a month cost on OpenAI, Anthropic and Google in December 2026?

For 10 million input tokens and 2 million output tokens a month with 70% of the input cached: **GPT-6.3 Astra $106.80, Claude Fable 5.2 $105.40, Claude Opus 5.5 and Gemini 4 Carbon $53.40, Gemini 4 Neon $40.05, GPT-6.2 Sol and Claude Sonnet 5.5 $26.70, Gemini 4 Hydrogen $20.03, GPT-6.1 Terra $13.35, Gemini 3.8 Flash $10.28 (introductory rate to 31 December 2026), and GPT-6 Luna and Claude Haiku 5.5 $1.37.**

### Why is cached input so much cheaper, and when does caching cost more?

Cached input is billed at **one-twentieth** of the standard input rate at all three providers — GPT-6.3 Astra's cached input is $0.40 against $8, Claude Fable 5.2's $0.20 against $8, Gemini 4 Carbon's $0.20 against $4. Anthropic also charges for **writing** a cache: $2.50 per million tokens for a five-minute write and $4 for an hour on Sonnet 5.5, against $0.10 for a hit, so caching a prompt you use only twice costs more than not caching it. From 12 January 2027 Gemini 4 cache writes cost 1.25× the base input rate.

### What is the long-prompt surcharge?

OpenAI applies its Long rates — double — at **272,000 input tokens and above** for the whole request (GPT-6.3 Astra $16/$80, GPT-6.2 Sol $4/$20). Anthropic's Haiku 5.5 costs $0.10/$0.50 up to 100,000 tokens and **$0.50/$2.50 above it — a fivefold jump**. Google's Gemini 4 models charge one rate at any prompt length.

### Which model is cheapest for a general assistant?

The cheapest of the 12 models here are **GPT-6 Luna and Claude Haiku 5.5 at $0.10/$0.50** ($1.37 a month for the workload), and **Gemini 3.8 Flash at $0.75/$3.75** — but Flash doubles to $1.50/$7.50 on 1 January 2027. In the balanced tier, **Gemini 4 Hydrogen ($1.50/$7.50, $20.03)** undercuts **GPT-6.2 Sol and Claude Sonnet 5.5 (both $2/$10, $26.70)**; batch processing at 50% off applies to all three.

### What changes in January 2027?

**Gemini 3.8 Flash doubles** its input, output and cached rates on 1 January 2027 ($0.75/$3.75/$0.075 to $1.50/$7.50/$0.15), taking the workload from $10.28 to $20.55 a month; explicit-cache storage doubles from $0.50 to $1.00 per million tokens per hour. From **12 January 2027** Gemini 4 cache writes cost 1.25× base input. OpenAI's promotional Ultrafast pricing ends **28 February 2027**, after which Ultrafast costs 6× standard for Astra and Sol.

## Sources

- OpenAI, [API pricing](https://platform.openai.com/docs/pricing) — GPT-6.3 Astra $8/$40 with $0.40 cached, GPT-6.2 Sol $2/$10, GPT-6.1 Terra $1/$5, GPT-6 Luna $0.10/$0.50; Long rates above 272,000 input tokens at double; batch at 50%; background requests 30% and 40% below standard; Fast-mode rates and the 28 February 2027 change; data-residency and FedRAMP +10%; web search $10 per 1,000 calls, checked 18 December 2026.
- Anthropic, [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) — Claude Fable 5.2 $8/$40, Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 5.5 $0.10/$0.50 up to 100,000 tokens and $0.50/$2.50 above; cache write and hit rates; the note that Claude 4.7 and later tokenizers produce approximately 30% more tokens for the same text; regional endpoint +10% on cloud platforms, checked 18 December 2026.
- Google, [Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing) — Gemini 4 Carbon $4/$20, 4 Neon $3/$15, 4 Hydrogen $1.50/$7.50, implicit caching only on Gemini 4 with cache writes at 1.25× base input from 12 January 2027; Gemini 3.8 Flash at $0.75/$3.75 rising to $1.50/$7.50 on 1 January 2027; 5,000 free search groundings a month then $14 per 1,000 with a 1,500-a-day cap; batch at 50%, checked 18 December 2026.
