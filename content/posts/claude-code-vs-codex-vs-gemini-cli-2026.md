---
title: "Claude Code vs OpenAI Codex vs Gemini CLI: what each AI coding agent costs in December 2026"
description: Three agentic coding tools, three very different ways of charging for them. The subscription ladders, the published usage limits, the per-token API rates, and a worked monthly bill for the same workload on each.
seo_title: "Claude Code vs Codex vs Gemini CLI: December 2026 costs"
seo_desc: "Claude Code, OpenAI Codex and Gemini CLI compared: subscription ladders, usage limits, per-token API rates and a worked monthly bill for one workload."
slug: claude-code-vs-codex-vs-gemini-cli-2026
date: 2026-12-17
tags: ai coding, developer tools, pricing
---

The three big agentic coding tools are sold in three different shapes. **Claude Code** comes inside a Claude subscription that starts at $20. **OpenAI Codex** is spread across every ChatGPT tier, from free to $500 a month. **Gemini CLI** has the most generous free tier in the market — 1,000 requests a day — and never asks for a card until you want more.

That makes "which is cheaper" a question about your usage pattern rather than a comparison of list prices. Below are the published numbers for December 2026, then the same month of work priced three ways.

## The subscription ladders

| | Claude | OpenAI Codex | Gemini CLI |
| --- | --- | --- | --- |
| Free | $0, but **no Claude Code** | Included, limited, on desktop | 1,000 requests/user/day with a Google account |
| Entry paid | Pro $20/month ($17 on annual, $200 upfront) | Go $8/month (limited) | Google AI Plus $4.99 — **not supported by Gemini CLI** |
| The $20 tier | Pro: Claude Code included, 1× five-hourly and weekly limits | Plus $20: Codex on web, CLI, IDE, iOS; Codex Cloud | Google AI Pro $19.99: 1,500 requests/day |
| Mid tier | Max $100: 5× Pro usage, $100/month API credits | Pro from $100 ($100, $200 or $500 tiers) | — |
| Top consumer tier | Ultra $200: no five-hour limit, 10× Pro weekly | Pro $500 | AI Ultra $99.99 (5× Pro) or $199.99 (20× Pro): 2,000 requests/day |
| Team | Team standard $25/seat monthly ($20 annual); premium $125 ($100 annual) | Business $25/user monthly ($20 annual, 2+ users) | Code Assist Standard or Enterprise via Workspace: 1,500 / 2,000 requests/day |
| Metered fallback | API key on the Claude Platform | API key, at API rates | Gemini API key or Vertex AI |

Three differences matter more than the headline prices.

**Claude Code is not on the free plan.** It appears on Pro and above, and on every Team and Enterprise seat. If you want to try agentic coding on Claude, the floor is $20 — or $17 a month paid yearly.

**Codex is on the free plan, but the useful part is not.** Free and Go include "limited" Codex on desktop, and Codex Cloud — the part that runs tasks in OpenAI's environment, does automatic code review and connects to Slack — is not included with Free or Go. Plus at $20 gets Codex across desktop, web, CLI, IDE and iOS.

**Gemini CLI's free tier is the real thing.** Logging in with a personal Google account gives **1,000 model requests a user a day**, spread across the Gemini model family as the CLI decides. Google AI Pro ($19.99) lifts that to 1,500 a day and Ultra to 2,000. An API key on the unpaid tier is a different, smaller allowance: 250 requests a day and Flash models only.

## What the limits actually say

Daily request counts and five-hourly usage windows are not the same unit, which is why these plans are hard to compare directly.

| | Published limit | Where it comes from |
| --- | --- | --- |
| Claude Pro | 1× usage every 5 hours and every week | Claude pricing and usage-limits pages |
| Claude Max ($100) | 5× Pro every 5 hours and every week | Claude pricing page |
| Claude Ultra ($200) | No five-hour limit, 10× Pro weekly | Claude pricing page |
| Codex Plus ($20) | Local messages per 5 hours: 17–180 depending on model | OpenAI's Codex usage table |
| Codex Pro ($100+) | Weekly limits; no five-hour limit | OpenAI rate card |
| Gemini CLI, free | 1,000 requests/day per user | Gemini CLI quota documentation |
| Gemini CLI, AI Pro | 1,500 requests/day | Gemini CLI quota documentation |
| Gemini CLI, AI Ultra | 2,000 requests/day | Gemini CLI quota documentation |

The Codex row is the most revealing. For GPT-6.2 Sol, a Plus subscriber gets an estimated **17 to 180 local messages per five hours**; for GPT-6.3 Astra, **18 to 150**; for the cheap GPT-6 Luna, **350 to 3,000**. A "message" in an agentic tool is one turn, so 100 turns in five hours is a normal working session for one person and a busy one for a team sharing a login.

## The per-token rates if you pay as you go

API rates are the honest comparison, because they remove the plan limits and turn usage into money. Standard rates, US dollars per million tokens:

| Model | Input | Output | Cached input |
| --- | --- | --- | --- |
| Claude Haiku 5.5 | $0.10 | $0.50 | $0.01 |
| Gemini 4 Hydrogen | $1.50 | $7.50 | $0.075 |
| GPT-6.1 Terra | $1.00 | $5.00 | $0.05 |
| Claude Sonnet 5.5 | $2.00 | $10.00 | $0.10 |
| GPT-6.2 Sol | $2.00 | $10.00 | $0.10 |
| Gemini 4 Neon | $3.00 | $15.00 | $0.15 |
| Claude Opus 5.5 | $4.00 | $20.00 | $0.20 |
| Gemini 4 Carbon | $4.00 | $20.00 | $0.20 |
| GPT-6.3 Astra | $8.00 | $40.00 | $0.40 |
| Claude Fable 5.2 | $8.00 | $40.00 | $0.20 |

The pattern is a clean three-tier market. The workhorse models of all three vendors — Sonnet 5.5, GPT-6.2 Sol, Gemini 4 Neon — sit at $2–$3 in and $10–$15 out. The frontier models — Opus 5.5, Gemini 4 Carbon, GPT-6.3 Astra, Fable 5.2 — cost two to four times as much on input and up to four times on output.

## The same month of work, priced three ways

Take a developer running 40 agent turns a day, 22 days a month, with 60,000 input tokens and 2,000 output tokens per turn. That is **52.8 million input tokens and 1.76 million output tokens** a month.

| Model | Uncached | 80% cached input |
| --- | --- | --- |
| GPT-6 Luna | $6.16 | — |
| GPT-6.1 Terra | $61.60 | $21.47 |
| Gemini 4 Hydrogen | $92.40 | $32.21 |
| Claude Sonnet 5.5 | $123.20 | $42.94 |
| GPT-6.2 Sol | $123.20 | $42.94 |
| Claude Opus 5.5 | $246.40 | $85.89 |
| Gemini 4 Carbon | $246.40 | $85.89 |
| GPT-6.3 Astra | $492.80 | $171.78 |

Agentic coding is the workload prompt caching was built for: the same repository, system prompt and tool definitions are re-read on every turn, so 70–90% of input is usually cache hits. At 80% cached, the mid-tier models land at **$32 to $43 a month** for this workload.

That produces the useful rule of thumb. At mid-tier, 80%-cached rates, roughly **$0.81 buys a million input tokens of traffic** (cache plus fresh input plus the output at a 30:1 ratio). So:

- **$20 a month** of subscription covers roughly **25 million tokens** of traffic;
- **$100 a month** covers roughly **120 million**;
- **$200 a month** covers roughly **250 million**.

The example workload — 54.6 million tokens a month — sits comfortably inside a $20 plan on any vendor *if the plan's limits allowed it*. They usually do not: five-hourly and weekly windows are what you are really buying, not token volume. That is the trade: subscriptions are far cheaper per token, and they throttle you; API keys never throttle you and charge full rate.

## What to choose, by situation

| Situation | Cheapest sensible route |
| --- | --- |
| Trying agentic coding for the first time | Gemini CLI free tier (1,000 requests/day) |
| One developer, a few focused sessions a week | Claude Pro $20 or ChatGPT Plus $20 |
| All-day use, long tasks, hitting limits | Claude Max $100, or Codex Pro $100 |
| Billed by an employer, needs SSO and admin | Claude Team ($25/$125 per seat), ChatGPT Business ($25), Code Assist via Workspace |
| CI, automation, headless runs | API key on any vendor, at the rates above |
| Cost-sensitive, high volume, quality-tolerant | the cheap tier of any vendor ($0.10–$1.50 input) |

Two practical notes. Claude's Max and Ultra tiers now include monthly API credits ($100 and $200), which makes a Max plan usable as both a subscription and a small API budget. And OpenAI's Codex bills extra usage in **credits** rather than dollars on subscription plans, with separate per-model credit rates — OpenAI publishes a full rate card, so a heavy month on Plus can be topped up without moving to Pro.

## What this guide is not

It does not compare code quality, which changes month to month and is not a pricing question. It does not quote every model or every regional price, and prices are before tax. Both Anthropic and OpenAI also sell discounts, credits and annual terms that change the arithmetic; the figures here are the published list prices on 17 December 2026.

## Sources

- Anthropic, [Plans and pricing](https://www.anthropic.com/pricing) — Free, Pro $20/$17 annual, Max $100, Ultra $200, Team standard $25/$20 and premium $125/$100, Claude Code availability by plan, monthly API credits, checked 17 December 2026.
- Anthropic, [Claude Platform pricing](https://platform.claude.com/docs/en/about-claude/pricing) — per-million-token input, output and cached-input rates for Sonnet 5.5, Opus 5.5, Haiku 5.5 and Fable 5.2, checked 17 December 2026.
- OpenAI, [ChatGPT plans and pricing](https://chatgpt.com/pricing/) — Free, Go $8, Plus $20, Pro from $100 with $100/$200/$500 tiers, API credits, checked 17 December 2026.
- OpenAI, [Codex pricing](https://chatgpt.com/codex/pricing/) and [Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) — what each plan includes, Codex Cloud not on Free or Go, credits, checked 17 December 2026.
- OpenAI, [ChatGPT rate card for Plus, Pro and Business](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business) and [Codex pricing documentation](https://learn.chatgpt.com/docs/pricing) — messages per five hours by model, credit rates per million tokens, checked 17 December 2026.
- OpenAI, [API pricing](https://platform.openai.com/docs/pricing) — gpt-6.3-astra, gpt-6.2-sol, gpt-6.1-terra and gpt-6-luna token rates, checked 17 December 2026.
- Gemini CLI, [Quotas and pricing](https://geminicli.com/docs/resources/quota-and-pricing/) — 1,000 requests/day on a Google account, 1,500 on Google AI Pro, 2,000 on AI Ultra, 250/day on the free API tier, Code Assist Standard 1,500 and Enterprise 2,000, checked 17 December 2026.
- Google, [Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing) — Gemini 4 Hydrogen, Neon and Carbon input, output and caching rates, checked 17 December 2026.
- Google, [Google AI plans](https://gemini.google/subscriptions/) — AI Plus $4.99, AI Pro $19.99, AI Ultra $99.99 and $199.99, checked 17 December 2026.
