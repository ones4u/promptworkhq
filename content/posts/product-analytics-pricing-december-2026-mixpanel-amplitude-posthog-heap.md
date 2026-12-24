---
title: "Product analytics in December 2026: Mixpanel and Amplitude both give you 2 million events free, PostHog charges $84.30 for 3 million and Heap no longer prints a price — what 3M, 10M, 20M and 50M events a month cost"
description: "Mixpanel's Growth plan now includes 2 million events a month free (up from 1 million in a December 2026 change) and costs $94 monthly or $75 yearly at 3 million, $576 at 10 million and $1,260 at 20 million. Amplitude's Free plan is 2 million events forever and Plus follows the same ladder, with Growth quote-only. PostHog's banded per-event rates make 3 million anonymous events $84.30 and 10 million $324.40. Heap's free tier is 10,000 sessions a month and its Growth price is an estimate after you install the snippet (third-party records say $3,600 a year). Here is what 3, 10, 20, 50 and 100 million events cost, the billing traps and the price readers that disagree — checked on 25 December 2026."
slug: product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap
date: 2026-12-25
tags: product analytics, Mixpanel, Amplitude, PostHog, Heap, SaaS pricing, 2026
---

**The four big self-serve product analytics tools now agree on one thing — a generous free tier — and disagree completely on how they count what you pay for.** Mixpanel and Amplitude both give you **2 million events a month** before you pay anything (Mixpanel's Growth plan, changed in December 2026; Amplitude's Free plan and the start of Plus). PostHog gives you **1 million events a month** and then charges per event in shrinking bands — $84.30 for 3 million anonymous events, $324.40 for 10 million. Heap gives you **10,000 sessions** a month, then quotes: its Growth plan has no published price.

At **3 million events a month** Mixpanel and Amplitude cost the same on their published ladders — **$94 monthly or $75 a month billed yearly** — and PostHog is $10 cheaper at $84.30. By **20 million events** Mixpanel and Amplitude are at **$1,575 monthly or $1,260 yearly**, while PostHog's banded rate comes to **$643.40**. Heap is not comparable on events at all: it meters **sessions**, not events.

Everything below was checked on **25 December 2026** against the vendors' own pricing pages (mixpanel.com/pricing, amplitude.com/pricing, posthog.com/pricing and posthog.com/docs/billing/what-you-pay-for-per-event, heap.io/pricing), Mixpanel's and Amplitude's pricing documentation, and third-party trackers (PricingSaaS, gtmfolio, devshot, calcquickly, hackceleration, Vendr) where the vendor hides the number.

## The four plans side by side

| | Mixpanel | Amplitude | PostHog | Heap by Contentsquare |
| --- | --- | --- | --- | --- |
| Free tier | **1M events**/month; 10K session replays; 1K MEU experiments; 10 flags; unlimited seats | **2M events**/month forever; 10K session replays; unlimited seats; no card | **1M events**/month; 5K recordings; 1M flag requests; 100K exceptions; 1 project, 1-year retention | **10,000 sessions**/month; 6-month history; core charts; SSO |
| First paid step | Growth: **first 2M events free**, up to 70M | Plus: **first 2M events free**, up to 70M; card required | Pay-as-you-go: same free tier, then per-event bands | Growth: price estimated after you install the snippet |
| Unit billed | Events (across all projects) | Events (with an MTU allowance) | Events (anonymous vs identified) | **Sessions** (web: 30 min inactivity; mobile: 5 min) |
| Seats | Unlimited on all plans | Unlimited on all plans | Unlimited | Unlimited users on Growth (per pricing page) |
| Top self-serve tier | Growth up to 70M events | Plus up to 70M events | No ceiling; bands down to $0.000009/event | Growth; Pro and Premier are custom |
| Above that | Enterprise, quote | Growth / Enterprise, custom | Continues by usage | Pro / Premier, custom session pricing |

## The Mixpanel ladder

Mixpanel's pricing page shows the **Growth** plan starts at $0 with **2 million events a month included**, up to 70 million. The slider on 25 December 2026 shows **$75 a month billed yearly, $94 billed monthly** at 3 million events a month (36 million a year), and a total of $902 a year. Third-party trackers that read the same slider (gtmfolio, devshot) give the rest of the ladder.

| Events a month | Billed monthly | Billed yearly (per month) | Yearly total | Per 1,000 events above the 2M free (yearly) |
| --- | --- | --- | --- | --- |
| Up to 1M (Free plan) | $0 | $0 | $0 | — |
| Up to 2M (Growth) | $0 | $0 | $0 | — |
| 2.5M (monthly billing only) | $50 | Not offered | — | — |
| 3M | $94 | $75 | $902 | $0.075 |
| 5M | $281 | $225 | $2,700 | $0.075 |
| 10M | $720 | $576 | $6,912 | $0.072 |
| 20M | $1,575 | $1,260 | $15,120 | $0.070 |
| 50M | $3,892 | $3,114 | $37,368 | $0.065 |
| 70M | $4,620 | $3,696 | $44,352 | $0.054 |

- **Unlimited seats, no per-user fee.** The bill moves with events, counted across every project in the organisation.
- **What Growth adds over Free:** 25K session replays a month (up to 500K), 50K experiment users a month (up to 100K), 50 active feature flags, unlimited saved cohorts and metrics, custom properties, data volume monitoring, SAML SSO and 5 alerts per project.
- **Startup programme:** first year free if the company was founded less than 5 years ago, has up to $8M funding and has not redeemed another offer.
- **December 2026 change:** PricingSaaS recorded Mixpanel raising the Growth free allowance from 1M to 2M events and cutting the 3M-event price from $378 to $94 a month (monthly billing). Older comparison pages that quote the old ladder are out of date.

## The Amplitude ladder

Amplitude's pricing page prints only "Free: 2M events/month forever" and "Plus: starts at $0, first 2M events/month free, scale up to 70M events" — the actual prices sit behind a JavaScript slider and are not in the page text. Three independent readers (Startup Yeti, UserInsight and AI Builder Marketplace, checked 17 October 2026 and reproduced by calcquickly and hackceleration) agree on the full ladder, with yearly billing exactly 20% below monthly at every step.

| Events a month | Plus, billed monthly | Plus, billed yearly (per month) | Yearly total |
| --- | --- | --- | --- |
| Up to 2M | $0 | $0 | $0 |
| 3M | $94 | $75 | $900 |
| 5M | $281 | $225 | $2,700 |
| 7.5M | $495 | $396 | $4,752 |
| 10M | $720 | $576 | $6,912 |
| 15M | $1,170 | $936 | $11,232 |
| 20M | $1,575 | $1,260 | $15,120 |
| 30M | $2,450 | $1,960 | $23,520 |
| 50M | $4,140 | $3,312 | $39,744 |
| 70M | $5,865 | $4,692 | $56,304 |

- **Free vs Plus:** Free covers 2M events, 10K session replays, 10 saved charts, 1 space and 1 active experiment, with no credit card. Plus requires a card, adds custom events and formulas, 20 behavioural cohorts, alerts, heatmaps, 3 spaces and 2-year data retention.
- **Annual billing is 20% off** at every tier; monthly billing is pay-as-you-go.
- **Growth and Enterprise are quote-only** (Advanced behavioural exploration, SSO and project permissions, 20K replays on Growth).
- **Startup programme:** companies with under $10M in funding and fewer than 20 employees get one free year on Growth.
- **MTUs still exist on Plus:** the plan carries an allowance of 1,000 events per monthly tracked user, and excess events convert into extra MTUs (Amplitude's billing documentation).

## PostHog: the per-event bands

PostHog does not sell tiers of events. Every product has its own monthly free allowance and its own decreasing rates; product analytics bills **per event captured** (pageviews, clicks, custom events and autocapture). The published bands:

| Monthly volume | Price per event | Per million |
| --- | --- | --- |
| First 1,000,000 | Free | $0 |
| 1,000,001 to 2,000,000 | $0.00005 | $50.00 |
| 2,000,001 to 15,000,000 | $0.0000343 | $34.30 |
| 15,000,001 to 50,000,000 | $0.0000295 | $29.50 |
| 50,000,001 to 100,000,000 | $0.0000218 | $21.80 |
| 100,000,001 to 250,000,000 | $0.000015 | $15.00 |
| Above 250,000,000 | $0.000009 | $9.00 |

Rates apply band by band (our arithmetic for the totals below):

| Events a month (anonymous) | PostHog monthly bill |
| --- | --- |
| 1M | $0 |
| 3M | **$84.30** |
| 5M | $152.90 |
| 10M | **$324.40** |
| 20M | $643.40 |
| 50M | $1,528.40 |
| 100M | $2,618.40 |

- **Anonymous vs identified.** By default events are anonymous. Identifying events (attaching a person profile) adds a person-processing charge: PostHog's page says identified events "start at $0.000248/event", with the first million free — roughly five times the anonymous rate.
- **What else is free every month:** 5,000 web session recordings (2,500 mobile), 1 million feature-flag requests, 100,000 error-tracking exceptions, 1,500 survey responses, 10 GB of logs.
- **Free vs pay-as-you-go:** the same monthly free allowance applies on both; on the Free plan extra events are dropped and flags go into a limited response, on pay-as-you-go they are billed up to a billing limit you set. Pay-as-you-go adds 6 projects and 2-year retention (Free: 1 project, 1 year).
- **Unlimited team members** on every plan.

## Heap: sessions and a hidden price

Heap's pricing page lists four plans, but only one printed number:

| Plan | Published price | Limit | Notes |
| --- | --- | --- | --- |
| Free | **$0** | **10,000 sessions/month** | Core charts, funnels, journeys, retention; 6 months of history; SSO |
| Growth | Not published — "sign up and install the free snippet to get an estimate" | Third-party: up to 40,000 sessions/month | Adds unlimited users and reports, CSV exports, Sense AI assistant, 12 months of history |
| Pro | Custom session pricing (quote) | Custom | Account analytics, engagement matrix, report alerts; session replay as an add-on |
| Premier | Custom session pricing (quote) | Custom | Data warehouse integration, behavioural targeting, unlimited projects, dedicated CSM |

- **Third-party price data:** G2 and TrustRadius list Growth "from $3,600 a year" and Vendr's February 2026 records put the median Heap contract at **$41,220 a year**, with a range of $13,000 to $154,798. These are not published prices — treat them as a negotiation anchor, not a rate card.
- **Heap meters sessions:** a web session ends after 30 minutes of pageview inactivity, a mobile session after 5 minutes. A visitor who comes back after lunch counts twice.
- **Over the limit:** Heap says it will not drop or throttle data, but you must upgrade before you can view it again.
- **Inside Contentsquare:** Contentsquare acquired Heap in December 2023 and sells an overlapping Contentsquare Product Analytics with its own free tier (10,000 sessions, 7 months of access) — ask which product and contract you are signing.

## What 3, 10, 20 and 50 million events a month actually cost

Own events, anonymous where the vendor gives the choice, one product, monthly price in US dollars:

| Events a month | Mixpanel Growth | Amplitude Plus | PostHog | Heap |
| --- | --- | --- | --- | --- |
| 3M | $94 monthly / $75 yearly | $94 monthly / $75 yearly | $84.30 | Quote |
| 5M | $281 / $225 | $281 / $225 | $152.90 | Quote |
| 10M | $720 / $576 | $720 / $576 | $324.40 | Quote |
| 20M | $1,575 / $1,260 | $1,575 / $1,260 | $643.40 | Quote |
| 50M | $3,892 / $3,114 | $4,140 / $3,312 | $1,528.40 | Quote |
| 70M | $4,620 / $3,696 | $5,865 / $4,692 | $1,964.40 | Quote |

**The shape of the bill matters more than the entry price.** Mixpanel and Amplitude price in commitment tiers (you pick a volume for the year to get the yearly rate), while PostHog bills usage month by month with no annual contract. At 3M events the three are within $19 of each other; by 20M PostHog is a little over half the price of the other two; above 70M Mixpanel and Amplitude push you to sales while PostHog keeps going.

## June: no longer a self-serve option

June, once a popular product analytics tool for B2B SaaS, says on its pricing page that it is joining Amplitude (announced 8 August 2025) and states that it is a fit for companies with **at least $1 million of ARR**, with no startup plan. Its pricing page prints no price at all. Treat it as a quote-based, sales-led product rather than a fourth self-serve ladder.

## Where the numbers come from — and where they disagree

- **Mixpanel's ladder beyond 3M events.** Mixpanel's own page shows the slider and the 3M figure ($75 yearly / $94 monthly); the 5M, 10M, 20M and 70M steps come from trackers that read the same slider (gtmfolio, devshot, PricingSaaS) and from Mixpanel's pricing documentation for the billing rules. Per-1K rates are our division.
- **Amplitude's ladder.** Amplitude does not print prices in page text; the figures come from three independent readers who agree tier by tier and show an exact 20% yearly discount at every step. As of 25 December 2026 the official page text still says only "Starts at $0".
- **Heap's Growth price.** Not published by Heap. The $3,600 starting price is third-party (G2, TrustRadius) and the $41,220 median is Vendr's buyer data, not Heap's list price.
- **PostHog's identified-event rate.** PostHog's own page says pricing starts at $0.000248 per identified event; the full band table for person profiles is on its pricing page, not in the page text we read. The totals in this article assume anonymous events.
- **Mixpanel's December 2026 change.** PricingSaaS recorded the free Growth allowance doubling to 2M and the 3M monthly price falling to $94 in the week of 14 December 2026; older articles still quote 1M free and $378 at 3M.
- **What counts as an event.** Mixpanel excludes some events (identify, alias, merge, opt-in and session-recording checkpoints, per a third-party reading of its documentation); PostHog bills anonymous events by default and adds a person-profile charge for identified ones; Amplitude also has an MTU allowance. Two vendors quoting "10 million events" may bill different things.

## Related guides

Our other December 2026 pricing guides: [privacy and web analytics pricing](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/), [session replay and heatmap pricing](/blog/session-replay-heatmap-pricing-december-2026-clarity-fullstory-logrocket-mouseflow-crazy-egg-contentsquare/), [feature flag pricing](/blog/feature-flag-pricing-december-2026-launchdarkly-unleash-flagsmith-growthbook-configcat-statsig/), [LLM observability pricing](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/), [AI data analysis pricing](/blog/ai-data-analysis-tools-pricing-julius-quadratic-powerdrill-2026/), [error tracking and logging pricing](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/), [AI form and survey builders](/blog/ai-form-survey-builders-pricing-typeform-jotform-tally-fillout-2026/) and [user research and usability testing tools](/blog/user-research-usability-testing-pricing-december-2026-lyssna-maze-useberry-lookback-optimal-workshop-dovetail-usertesting/).

## Sources

- Mixpanel, [Pricing](https://mixpanel.com/pricing/) — Free 1M events, 10K replays, 1K MEU, 10 flags, unlimited seats; Growth first 2M events free up to 70M, 25K replays, 50K MEU, 50 flags; slider shows $75/mo yearly and $94/mo monthly at 3M events a month (36M a year), $902 total annual cost; startup programme (under 5 years, up to $8M funding); checked 25 December 2026.
- PricingSaaS, [Mixpanel pricing](https://pricingsaas.com/companies/mixpanel) — change log: week of 14 December 2026, Growth free events doubled to 2M and 3M-event monthly price cut from $378 to $94; checked 25 December 2026.
- gtmfolio, [Mixpanel pricing 2026](https://gtmfolio.com/software/mixpanel) (23 December 2026) and devshot, [Mixpanel pricing](https://devshot.co/blog/mixpanel-pricing) (updated 22 December 2026) — Growth ladder 3M to 70M, per-1K arithmetic, billing rules and excluded events; checked 25 December 2026.
- Amplitude, [Pricing](https://amplitude.com/pricing) — Free 2M events/month forever, Plus starts at $0 with first 2M events free and scales to 70M, Growth/Enterprise custom, startup programme; checked 25 December 2026.
- Amplitude, [Plans and billing](https://amplitude.com/docs/admin/billing-use/plans-and-billing) — Plus pay-as-you-go, annual or monthly renewal, events-per-MTU allowance; checked 25 December 2026.
- calcquickly, [Amplitude pricing calculator](https://calcquickly.com/amplitude-pricing-calculator/) and hackceleration, [Amplitude review 2026](https://hackceleration.com/labs/review/amplitude) — Plus ladder 3M to 70M, 20% annual discount, third-party readings from 17 October 2026; checked 25 December 2026.
- PostHog, [Product analytics pricing](https://posthog.com/product-analytics/pricing) and [What you actually get when you pay for an event](https://posthog.com/docs/billing/what-you-pay-for-per-event) — 1M free events, per-event bands, anonymous vs identified, person-profile charge from $0.000248/event; checked 25 December 2026.
- PostHog, [Pricing](https://posthog.com/pricing) — free monthly allowances, Free vs pay-as-you-go, 1 vs 6 projects, 1 vs 2-year retention, unlimited team members; checked 25 December 2026.
- Heap, [Pricing](https://www.heap.io/pricing) — Free up to 10k monthly sessions, Growth estimate after installing the snippet, Pro/Premier custom session pricing, session definitions, over-limit policy; checked 25 December 2026.
- G2, [Heap by Contentsquare pricing](https://www.g2.com/products/heap-by-contentsquare/pricing), TrustRadius, [Heap pricing 2026](https://www.trustradius.com/products/heap/pricing) and arktis, [Heap pricing 2026](https://arktis.so/learning-hub/heap-pricing) (5 October 2026) — Growth from $3,600 a year, up to 40,000 sessions, Vendr median $41,220 a year (range $13,000–$154,798), Contentsquare ownership; checked 25 December 2026.
- June, [Pricing](https://www.june.so/pricing) — joining Amplitude, fit for companies with at least $1M ARR, no startup plan, no published price; checked 25 December 2026.
