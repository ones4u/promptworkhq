---
title: "AI app builders in December 2026: Lovable $25, Bolt $25, v0 $30, Replit $20 — and what each meter is actually counting"
description: Four tools that turn a prompt into a deployed web app, priced for one person and for a team of five. Lovable charges credits per message, Bolt charges tokens, v0 charges dollars of model usage and Replit charges for effort — which is why the seat price tells you almost nothing.
seo_title: "AI app builders 2027: Lovable, Bolt, v0 and Replit prices"
seo_desc: "Lovable $25, Bolt $25, v0 $30 and Replit $20 a month: what each AI app builder meters and what one person or five pay for a year."
slug: ai-app-builders-lovable-bolt-v0-replit-2026
date: 2026-12-18
tags: ai tools, saas pricing, lovable, bolt, v0, replit
---

Four products will now build and host a working web app from a description, and their entry prices have converged into a $20–$30 band. That is where the similarity ends. Each one measures the work differently — per message, per token, per dollar of model usage — so the plan that is cheapest at the till can be the one that runs out first.

Every price below is from the vendor's own pricing page, checked on **18 December 2026** and re-checked on **2 January 2027** (no entry-plan price had changed), in US dollars before tax. **Checked 2027-01-02.**

## Quick Summary (TL;DR)

- **All four entry plans still sit in the $20–$30 band: Lovable Pro $25 a month (100 credits), Bolt Pro $25 (10M tokens a month), v0 Plus $30 per user a month ($30 of model credits plus $2 free daily credits) and Replit Core $20 a month ($18 billed annually).** What they meter differs — credits per message, tokens, dollars of model usage, and effort — so the seat price tells you almost nothing about the bill.
- **Lovable is the only vendor that publishes per-request costs**, and its own examples run from 0.50 credits ("make the button gray") to 1.70 credits (a landing page with generated images) — so 100 credits is roughly 59 to 200 messages. Bolt's Pro gives 10M tokens with rollover up to two months; v0 gives $30 of credits plus $2 a day on login; Replit charges by effort, with pay-as-you-go above the plan.
- **For a team of five, list prices spread six to one: Lovable $300 a year (one workspace, unlimited users, shared 100 credits), Replit $1,200 for five Core accounts, Bolt and v0 $1,800.** At that point the shared credit pool, not the seat price, decides the real cost. **Checked 2027-01-02.**

## The entry plans

| Tool | Free plan | First paid plan | What that plan includes | What it meters |
| --- | --- | --- | --- | --- |
| Lovable | $0, 5 build credits a day up to 30 a month, plus 20 Cloud credits a month | **Pro $25/month** | 100 credits, unlimited users | credits per message |
| Bolt | $0, 1M tokens a month, 300K a day | **Pro $25/month** | 10M tokens a month with rollover, custom domains | tokens |
| v0 | $0, 7 messages a day | **Plus $30/user/month** | $30 of credits a month plus $2 of free daily credits | dollars of model usage |
| Replit | No free tier on the pricing page | **Core $20/month** ($18 billed annually) | $20 towards stronger models, 30 hours of chat a month on Free Mode | effort and model usage |

## Lovable: 100 credits is between 59 and 200 messages

Lovable bills in credits, and it is the only one of the four that publishes what a typical request costs. From its own pricing page:

| Prompt | Work done | Credits |
| --- | --- | --- |
| "Make the button gray" | Updates button styles | 0.50 |
| "Remove the footer" | Removes the footer component | 0.90 |
| "Add authentication with sign up and login" | Adds auth pages and logic, updates routes | 1.20 |
| "Build me a landing page, use images" | Landing page with 3 generated images, theme, 5 sections | 1.70 |

That table is the whole economics of the $25 plan. 100 credits buys:

- **200** of the cheapest requests,
- **111** footer removals,
- **83** authentication builds,
- **59** image-heavy landing pages.

A real project mixes all four, so treat the plan as somewhere between 60 and 120 substantial prompts a month. Prompts in the "Plan Mode" cost a flat 1 credit per message.

Three details that change the value:

- **Credits are per workspace, not per seat.** Lovable charges no per-seat fee — unlimited users on every plan — so a five-person team pays the same $25. What changes is how fast the shared pool empties, and admins can set per-member limits.
- **Unused credits expire.** Monthly-plan credits expire two months after issue, annual-plan credits one month after the annual period ends, and top-up credits last twelve months. The daily build grant expires at the end of each day.
- **The annual discount is two months free**, which makes Pro **$250 a year** instead of $300.

## Bolt: 10 million tokens, and no price per prompt

Bolt meters tokens: what it reads, what it plans, what it writes. The free plan gets **1M tokens a month with a 300K daily cap**, which the page itself translates as roughly **3 prompts a day** — and since 300K a day exhausts the 1M monthly allowance in about three days of full use, the free tier is really a demonstration.

Pro at **$25 a month** raises that to **10M tokens a month with rollover**, removes the daily cap, opens custom domains and lifts hosting from 333K web requests a month to 1M.

The Teams plan is **$30 per paid seat a month** and includes **10M tokens per paid seat**, so a five-person team is 50M tokens for $150 a month. Bolt does not publish a token cost per prompt, which is the one number you need to compare it with Lovable; the honest way to compare is to run the same build on both free tiers and read the usage page.

## v0: $30 of credits, plus $2 a day that most people forget

v0 bills in dollars of model usage against a credit balance, which makes it the most transparent of the four if you know your token mix.

| Plan | Price | Included |
| --- | --- | --- |
| Free | $0 | 7 messages a day |
| Plus | **$30/user/month** | $30 of monthly credits per user, plus **$2 of free daily credits** on login |
| Business | **$100/user/month** | The same $30 of monthly credits and $2 daily, with training opt-out by default |

That daily grant is worth **$60 a month** if you log in and use it every day — twice the monthly allowance. It is the largest single reason the Plus plan is cheaper than it looks.

The underlying rates, per million tokens:

| Model | Input | Output |
| --- | --- | --- |
| v0 Mini | $0.10 | $0.50 |
| v0 Pro | $2 | $10 |
| v0 Max | $4 | $20 |
| v0 Max Fast | $8 | $40 |

At the Pro rate, $30 buys **3 million output tokens** — or 15 million input tokens — before the daily credits are counted. What the Business plan buys for 3.3× the price is not more credits: the credit allowance is identical. It buys training opt-out, centralised billing and team collaboration.

## Replit: $20, and an agent that charges for effort

Replit's pricing page lists no free plan. **Core is $20 a month** ($18 billed annually) and includes $20 towards stronger models, unlimited workspaces, AI integrations, up to 60 projects and 30 hours of chat a month on Free Mode. **Pro is $100 a month** ($90 billed annually) with $100 towards the most powerful models, up to 15 collaborators and database rollback to 28 days.

Replit is the only one of the four whose documentation talks about **effort-based pricing** — pay-as-you-go above the plan — which is the right model for an agent that decides for itself how many steps a task needs, and the wrong one for anyone who wants a fixed monthly bill. Set a spend limit before you hand it a large project.

## One person, twelve months

| Tool | Plan | Monthly billing | Annual billing |
| --- | --- | --- | --- |
| Lovable | Pro | $300 | **$250** (2 months free) |
| Bolt | Pro | $300 | not published |
| v0 | Plus | $360 | not published |
| Replit | Core | $240 | **$216** |

## Five people, twelve months

| Tool | How the vendor charges a team | Annual cost |
| --- | --- | --- |
| Lovable | $25 per workspace, unlimited users, shared credits | **$300** |
| v0 | $30 per user | $1,800 |
| Bolt | $30 per paid seat, 10M tokens each | $1,800 |
| Replit | Per account; Pro includes up to 15 collaborators | $1,200 for 5 Core accounts |

The spread is six to one. That is not because Lovable is six times better value — it is because a shared credit pool of 100 credits a month does not go far between five people, and each of them building will burn it in days. The correct reading is: **Lovable prices the seat at zero and the work at a premium; Bolt and v0 price the seat and cap the work generously; Replit prices the account and meters the effort.**

## What the cheap plans leave out

- **Custom domains.** Bolt's free plan excludes them; Lovable's free plan allows only lovable.app domains, and removing the Lovable badge needs Pro.
- **Hosting volume.** Bolt's free plan allows 333K web requests a month against 1M on Pro. Lovable covers light hosting inside the plan's Cloud grant and starts drawing on credits when an app gets real traffic.
- **Collaboration.** Bolt's free plan caps collaborators at 3. v0 has no collaborator concept below Plus.
- **A privacy line.** Only v0 states a training opt-out, and only on Business.

## Where the app builders fit in the rest of the stack

Building the app is one line: hosting, authentication, a database and the AI coding assistant you use alongside all recur. See our guides to [AI coding assistants: Cursor vs GitHub Copilot vs Windsurf](/blog/cursor-vs-github-copilot-vs-windsurf-2026/) and [Claude Code vs Codex vs Gemini CLI](/blog/claude-code-vs-codex-vs-gemini-cli-2026/), [website builders such as Framer and Squarespace](/blog/ai-website-builders-pricing-framer-squarespace-durable-2026/), [PaaS hosting on Vercel, Netlify, Render and Railway](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [authentication providers](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [managed databases](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/) and [what a micro-SaaS stack costs for a year](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).

## What this comparison cannot tell you

It cannot tell you which tool builds the better app — that depends on your stack, your data and how well you write a brief, and none of it is visible on a pricing page. It also cannot give a reliable cost per finished project, because only Lovable publishes per-prompt costs and no vendor publishes how many prompts a real application takes. The number that matters is the one on your own usage page after the first week.

## Frequently Asked Questions

### How much do AI app builders cost in 2027?

The entry paid plans are **Lovable Pro $25 a month, Bolt Pro $25 a month, v0 Plus $30 per user a month and Replit Core $20 a month ($18 billed annually)** — all unchanged when re-checked on 2 January 2027. Each plan includes a different allowance — 100 credits at Lovable, 10M tokens at Bolt, $30 of model credits plus $2 a day at v0, $20 of model usage at Replit — so the allowance, not the seat price, sets the real cost.

### What is a credit at Lovable worth?

Lovable bills in credits and publishes four example prompts: "make the button gray" 0.50 credits, "remove the footer" 0.90, "add authentication with sign up and login" 1.20, and a landing page with generated images 1.70. On the **100 credits** included in Pro, that is roughly **59 to 200 messages** a month. Credits roll over for one month on monthly plans and top-ups last 12 months; unused monthly credits expire two months after issue.

### How many tokens does Bolt Pro include?

**10M tokens a month** (up from 1M on Free, with a 300K daily limit on Free), rollover for up to two months while the subscription is active, and a 1M web-request allowance. **Teams costs $30 per paid seat** with 10M tokens per seat; tokens are not shared between members.

### What is different about v0 and Replit?

**v0** is Vercel's builder and charges for **dollars of model usage**: Plus is $30 per user a month with $30 of credits and $2 of free daily credits on login; Business is $100 per user a month and opts out of training by default. **Replit** Core is $20 a month and "charges for effort" — the agent decides how many steps a task needs, so pay-as-you-go above the plan can add to the bill; set a spend limit.

### What do the cheap plans leave out?

**Custom domains** (Bolt Free; Lovable Free only gives lovable.app and keeps the Lovable badge), **hosting volume** (Bolt Free 333K web requests against 1M on Pro), **collaboration** (Bolt Free caps at 3; v0 has no collaborator concept below Plus) and **a privacy line** (only v0 states a training opt-out, and only on Business).

### Which is cheapest for five people?

At list, **Lovable is $300 a year for one workspace with unlimited users and a shared 100 credits**; Replit is $1,200 for five Core accounts (or Pro at $100 a month including up to 15 collaborators); Bolt Teams and v0 Plus are $1,800 for five paid seats. Lovable is cheapest on paper, but five people building from one 100-credit pool will run out first — each seat elsewhere carries its own allowance.

## Sources

- Lovable, [Pricing](https://lovable.dev/pricing) — Free / Pro $25 / Business $50 / Enterprise platform fee, two months free on annual billing, 100 credits on Pro (100 Business credits on Business), credit rollover (one month on monthly plans; until one month after the annual plan ends) and expiry (two months after issue for monthly plans; top-ups 12 months), the four example prompts with their credit costs, unlimited users and no per-seat pricing; re-checked 2 January 2027.
- Bolt, [Plans & pricing](https://bolt.new/pricing) — Free (1M tokens a month, 300K daily, 3 collaborators, 333K web requests, no custom domains), Pro $25 (10M tokens with rollover up to two months, 1M web requests), Teams $30 per paid seat with tokens not shared between members, annual billing saves up to 28%, token definitions; re-checked 2 January 2027.
- v0 by Vercel, [Plans and Pricing](https://v0.app/pricing) — Free (7 messages a day), Plus $30 per user a month with $30 credits and $2 daily credits, Business $100 per user a month, model token rate table (v0 Mini $0.10/$0.50, Pro $2/$10, Max $4/$20, Max Fast $8/$40 per million input/output tokens); re-checked 2 January 2027.
- Replit, [Pricing and Plans](https://replit.com/pricing) — Core $20 a month or $18 billed annually, Pro $100 or $90 billed annually, $100 credits, up to 15 collaborators and database rollback to 28 days on Pro, effort-based pricing FAQ; re-checked 2 January 2027.
