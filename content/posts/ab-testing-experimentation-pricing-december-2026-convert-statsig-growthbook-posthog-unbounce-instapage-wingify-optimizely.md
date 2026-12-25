---
title: "A/B testing and experimentation pricing in December 2026: Convert $299 a month annual ($3,588 a year), Statsig $150, GrowthBook $40 a seat, PostHog free to 1M flag requests, Unbounce $112 and Instapage $159 — while Wingify (VWO + AB Tasty) and Optimizely publish no price"
description: "Most of the old A/B testing price lists disappeared in 2026: VWO and AB Tasty now sell as Wingify with no published prices, and Optimizely is quote-only. The tools that still print numbers are Convert ($399 monthly or $299 a month billed annually for 100,000 tested users, $3,588 a year on Growth), Statsig (free to 2M events, Pro $150 a month for 5M events then $0.05 per 1,000), GrowthBook (free to 3 users, Pro $40 per seat a month), PostHog (first 1M feature flag requests free, experiments billed with flags), Unbounce (Experiment $112 annual / $149 monthly) and Instapage (Optimize $159 / $199). Here are the full tables, a 100,000-user cost comparison, and what the quote-only vendors cost according to buyer data. Checked 25 December 2026."
slug: ab-testing-experimentation-pricing-december-2026-convert-statsig-growthbook-posthog-unbounce-instapage-wingify-optimizely
date: 2026-12-25
tags: A/B testing, experimentation, pricing, Convert, Statsig, GrowthBook, PostHog, Unbounce, Instapage, Wingify, Optimizely, December 2026
---

**The A/B testing market split in two in 2026: tools that print a price, and tools that ask for your email first.** VWO and AB Tasty now market themselves together as **Wingify**, and Wingify's pricing page lists Growth, Pro and Enterprise plans with no amounts — only a "Schedule a Demo" button. **Optimizely** does the same. Against that, **Convert** publishes a full price slider from 100,000 to 5 million monthly tested users, and **Statsig, GrowthBook and PostHog** price on simple meters — events, seats or flag requests — that a small team can calculate before signing up.

This guide compares both camps on one scenario: a website with **100,000 monthly users in experiments**. Everything was checked on **25 December 2026** (checked 2026-12-25) on each vendor's own pricing page; buyer-reported figures are labelled separately.

## At 100,000 monthly tested users: the published prices

| Tool and plan | Billed monthly | Billed annually | What the price is based on | Free tier |
| --- | --- | --- | --- | --- |
| **Convert Growth** | $399/mo | **$299/mo** — $3,588/yr | 100,000 monthly tested users | 15-day trial, no card |
| **Convert Pro** | $599/mo | **$420/mo** — $5,040/yr | 100,000 monthly tested users | 15-day trial |
| **Statsig Pro** | **$150/mo** | $150/mo (no annual discount published) | 5M metered events included | Developer free: 2M events/month |
| **GrowthBook Pro** | **$40 per seat/mo** | $40 per seat/mo | Per seat, unlimited traffic and experiments | Starter free: 3 users, 1 project |
| **PostHog Experiments** | **$0** up to 1M flag requests | $0 | Feature flag requests; experiments billed with flags | 1M flag requests/month |
| **Unbounce Experiment** | $149/mo | **$112/mo** — $1,344/yr | 30,000 monthly visitors, 3 users | 14-day trial, no card |
| **Instapage Optimize** | $199/mo | **$159/mo** — $1,908/yr | 30,000 monthly visitors, 10 team members | 14-day trial, card required |
| **Wingify (VWO / AB Tasty)** | Quote only | Quote only | Traffic, modules and plan | 30-day trial (per third-party reports) |
| **Optimizely** | Quote only | Quote only | Traffic, products, implementation | Free Rollouts: feature flags + 1 A/B test |

The table makes the pricing-meter difference obvious. A traffic meter (Convert, Unbounce, Instapage) charges more as your visitors grow. An event meter (Statsig) depends on how many events your instrumentation sends. A seat meter (GrowthBook) ignores traffic entirely. A flag-request meter (PostHog) depends on how often your app checks flags.

## Convert: the only full price list from 100K to 5M users

Convert publishes every tier on its pricing page. The default view is annual billing with 100,000 monthly tested users.

| Plan | Monthly billing | Annual billing (per month) | Annual total | Annual saving | Projects | Active domains | Goals per project |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Growth** | $399/mo | **$299/mo** | **$3,588** | 25% | 5 | 10 | 30 |
| **Pro** | $599/mo | **$420/mo** | **$5,040** | 30% | 30 | Unlimited | 100 |
| **Enterprise** | Price on request | Price on request (annual only) | — | — | Unlimited | Unlimited | 200 |

- **Overage:** Growth charges $399 per extra 100,000 tested users; Pro and Enterprise charge $699 per extra 250,000. Overuse can be switched off.
- **Trial:** 15 days, no credit card.
- **What Growth includes:** A/B testing and split URL testing, visual and code editors, advanced targeting, heatmaps, an SRM check, an MCP server and a 15-day trial. Pro adds multivariate testing, multi-page testing, full-stack SDKs, feature flags, bandits, sequential testing and SSO.
- **Prices exclude tax** and are in USD.
- All plans plant trees with 8% of the fee, and legacy plans are honoured ("we never force upgrades").

## Statsig: free to 2M events, Pro $150 a month

| Plan | Price | Included | Overage |
| --- | --- | --- | --- |
| **Developer** | **Free** | 2M events a month, unlimited flag and config checks, 50,000 session replays a month, unlimited seats, A/B tests and agent experimentation, 1-year analytics retention | — |
| **Pro** | **$150/mo** | 5M events a month, 100,000 session replays, unlimited flag and config checks, advanced experimentation and product analytics, change reviews | **$0.05 per 1,000 events** ($50 per million) |
| **Enterprise** | Custom | Event- or experiment-based contracts, warehouse-native deployment, SSO and role-based access, HIPAA eligibility | Volume discounts |

The overage rate is the number to watch: go from 5M to 10M events in a month on Pro and the $150 becomes **$400** ($150 + 5,000 × $0.05). Statsig charges the $150 baseline at the start of each billing period and adds overages to the following month's bill.

## GrowthBook: per seat, unlimited experiments and traffic

| Plan | Price | Users | Projects | Traffic and experiments | Analytics events | Extras |
| --- | --- | --- | --- | --- | --- | --- |
| **Starter** | **Free** | Up to 3 | 1 | Unlimited | 1M a month | Bring your own warehouse |
| **Pro** | **$40 per seat/mo** | Up to 30 | 3 | Unlimited | 2M a month included, then **$30 per million** | AI visual editor, multi-arm bandits, safe rollouts, dashboards, power calculator |
| **Enterprise** | Custom | Custom | Custom | Unlimited | Custom | Approval workflows, SSO/SCIM, audit logs, 99.99% SLA |

Three seats on Pro cost **$120 a month** whatever your traffic — the lowest published bill in this comparison at 100,000 users. The trade-off is that GrowthBook is a bring-your-own-warehouse product: you store experiment data in your own data warehouse (or add GrowthBook's managed warehouse, which is what the 2M event allowance covers). Self-hosted open source is free.

## PostHog: experiments ride on feature flags

PostHog does not sell a separate A/B testing package. Its Experiments product is part of the same platform as analytics, session replay and feature flags, and **experiments are billed as feature flag requests**.

| Item | Free allowance each month | Paid rate |
| --- | --- | --- |
| Product analytics | 1M events | Pay per event |
| Session replay | 5,000 recordings | Pay per recording |
| **Feature flags (and experiments)** | **1M requests** | **From $0.0001 per request** (third-party summary of PostHog's rate) |
| Projects | 1 project, 1-year retention | 6 projects on paid usage |

PostHog has no base fee or annual contract; you add a card when you need more than the free allowance, and you can set a billing limit so the bill cannot run away. The "from $0.0001 per request" rate comes from third-party pricing summaries of PostHog's page (the per-unit table is loaded separately on the site), so check the in-app rate before budgeting.

## Landing-page testers: Unbounce and Instapage

Unbounce and Instapage are landing-page builders with built-in A/B testing. They meter **unique monthly visitors**, not tested users.

### Unbounce

| Plan | Monthly | Annual (per month) | Annual total | Pages | Visitors | Users | Testing |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Starter** | $29 | **$22** | $264 | 5 | 500 | 1 | No |
| **Build** | $99 | **$74** | $888 | Unlimited | 20,000 | 1 | No |
| **Experiment** | $149 | **$112** | $1,344 | Unlimited | 30,000 | 3 | Unlimited A/B testing |
| **Optimize** | $249 | **$187** | $2,244 | Unlimited | 50,000 | 5 | Adds AI traffic routing |
| **Concierge** | Custom | Custom | — | Unlimited | From 100,000 | 15 | Custom |
| **Agency** | From $349 (annual) | From $349 | — | Unlimited | From 50,000 | From 5 | Custom |

The page says "Save 25% with yearly billing" — $29 to $22 is 24.1% off, $99 to $74 is 25.3%, $149 to $112 is 24.8% and $249 to $187 is 24.9%. There is a 14-day free trial without a credit card.

### Instapage

| Plan | Monthly | Annual (per month) | Annual total | Monthly visitors | Team members |
| --- | --- | --- | --- | --- | --- |
| **Create** | $99 | **$79** | $948 | 15,000 | 10 |
| **Optimize (30K)** | $199 | **$159** | $1,908 | 30,000 | 10 |
| **Optimize (50K)** | $299 | **$239** | $2,868 | 50,000 | 10 |
| **Convert** | Custom | Custom | — | Custom | Custom |

"Save up to 20%" is accurate: $99 to $79 is 20.2% off, $199 to $159 is 20.1% and $299 to $239 is 20.1%. All plans include unlimited pages, conversions and contacts; server-side A/B testing starts on Optimize. The 14-day trial requires a credit card.

### Unbounce vs Instapage for a 25,000-visitor test

| Situation | Unbounce (annual) | Instapage (annual) |
| --- | --- | --- |
| 1 marketer, 3 pages, 400 visitors, no testing | Starter, $22/mo | Create, $79/mo |
| 1 marketer, 10,000 visitors, no testing | Build, $74/mo | Create, $79/mo |
| 2 people, 25,000 visitors, A/B testing | Experiment, $112/mo | Optimize, $159/mo |
| 5 people, 25,000 visitors, A/B testing | Optimize, $187/mo | Optimize, $159/mo |

Unbounce is cheaper at every tier with the same visitor limit, but Instapage includes 10 team members on its entry plan while Unbounce gives one user until the $112 Experiment plan.

## Quote-only: Wingify (VWO + AB Tasty) and Optimizely

**Wingify.** AB Tasty and VWO "have united" (the banner on wingify.com says so), and vwo.com/pricing now redirects to Wingify's pricing page. The page shows Growth, Pro and Enterprise plans for each product — Web Experimentation and Rollout, Web Personalization, Feature Experimentation, Behavior Analytics, Journey Analytics, User Feedback, Commerce and Customer Engagement — with no figures and a "Schedule a Demo" button on each. Third-party reports dating the change put the Wingify launch on 16 September 2026 and the VWO app move to app.wingify.com on 13 June 2026; the official page confirms the combined brand but not those dates.

**Optimizely.** optimizely.com/pricing redirects to /plans, which says "Get pricing tailored to your business" and ends in a quote form. The one published price is the **free Optimizely Rollouts** plan for Feature Experimentation: feature flags and one A/B test at a time, according to Optimizely's developer documentation. Web Experimentation, the client-side product comparable to Convert and VWO, has no published price or self-serve trial on the plans page.

Because neither vendor publishes a figure, the only public anchors are buyer-reported contracts — and they are second-hand, not list prices:

| Benchmark (reported by third parties, not vendor-published) | Vendor | Figure | Sample | Caveat |
| --- | --- | --- | --- | --- |
| Median annual contract | Optimizely | **$81,447/yr** | 126 purchases | Vendr called it "avg contract value" in its header and "median" in the body, with samples of 100 and 126; the Vendr page was taken down in December 2026 |
| Reported contract range | Optimizely | $26,460 to $261,075 a year | 126 purchases | Archived copy, October 2026 |
| Median annual contract | VWO | **$16,660/yr** | 103 purchases | Vendr data from November 2026, range $7,840 to $36,590 |
| In-app price reported at 100K MTU | VWO Testing Growth | about **$665/mo** annual ($7,980/yr) | Captured May 2026 | Before the Wingify rebrand; confirm inside the app |

Treat these as a sanity check on a quote, not a price list. Kameleoon and SiteSpect similarly quote by sales conversation.

## Worked costs: what the meters do at different traffic

| Scenario | Convert Growth (annual) | Statsig Pro | GrowthBook Pro | PostHog |
| --- | --- | --- | --- | --- |
| 100,000 users, 10 events each (1M events), 3 seats | **$299/mo** | $150/mo | $120/mo | $0 (1M flag requests free) |
| 100,000 users, 50 events each (5M events), 3 seats | $299/mo | $150/mo | $120/mo | $0 at 10 requests/user; $200 at 30 requests/user |
| 100,000 users, 100 events each (10M events), 3 seats | $299/mo | $400/mo ($150 + 5M extra × $0.05/1K) | $120/mo | $900/mo at 100 requests/user |
| 250,000 users, 3 seats | Higher tier — see slider | $150/mo if events stay under 5M | $120/mo (no traffic limit) | Depends on flag requests |

The assumptions matter: PostHog is free until flag requests pass 1M a month; at 10 requests per user for 100,000 users that is exactly 1M. Statsig's included 5M events fits 50 events per user, but at 100 events per user the bill is $400. Convert's $299 buys 100,000 tested users regardless of event count.

## Discrepancies and things that changed in 2026

1. **VWO and AB Tasty have merged into Wingify.** Older guides that list VWO's free Starter tier (50,000 MTU), or AB Tasty's tiers, are describing pre-merger products. Wingify's page has no free plan listed, only a trial/demo route.
2. **VWO's old in-app price** ($665 a month annual at 100,000 MTU, reported May 2026) is no longer on a public page; use it only as a benchmark.
3. **Optimizely's buyer benchmarks** come from Vendr, which labelled $81,447 as both median and average in different places, and took its Optimizely page down in December 2026. The figure survives in archived copies and third-party citations.
4. **PostHog's per-request rate** is loaded in a separate table; the $0.0001 figure here is from two third-party pricing summaries, not the vendor's main pricing text.
5. **Instapage's 50,000-visitor Optimize price** ($239 annual / $299 monthly) appears on the page's visitor selector; the headline cards show the 30,000-visitor price.
6. **Unbounce's "Save 25%"** ranges from 24.1% to 25.3% depending on the plan; **Instapage's "Save up to 20%"** is 20.1–20.2%.

## Sources

- Convert Experiences, [Pricing](https://www.convert.com/pricing/) — Growth $399 monthly / $299 monthly annual ($3,588/yr), Pro $599 / $420 ($5,040/yr), Enterprise on request, 25% and 30% annual discounts, overage $399 per 100K and $699 per 250K, 15-day trial, prices exclude tax; checked 2026-12-25.
- Statsig, [Pricing](https://www.statsig.com/pricing/) — Developer free (2M events, 50,000 session replays, unlimited seats), Pro $150/month (5M events, then $0.05 per 1K), 100,000 session replays, Enterprise custom; checked 2026-12-25.
- GrowthBook, [Pricing](https://www.growthbook.io/pricing) — Starter free up to 3 users and 1 project, 1M events/month; Pro $40 per seat/month up to 30 users, 3 projects, 2M events/month then $30/M, unlimited flags, experiments and traffic; Enterprise custom; checked 2026-12-25.
- PostHog, [Pricing](https://posthog.com/pricing) — free monthly allowance: 1M analytics events, 5,000 session replays, 1M feature flag requests; experiments billed with feature flags; 1 project and 1-year retention on free, 6 projects on paid; no base fee, billing limits; checked 2026-12-25.
- Toolradar, [A/B testing tool pricing 2026](https://toolradar.com/guides/ab-testing-pricing-compared) (4 December 2026) and Otter, [16 best A/B testing tools](https://www.otterab.com/ab-testing-tools) (11 October 2026) — 100,000-user comparison, PostHog's $0.0001 per request rate and GrowthBook's 2M managed-warehouse events; checked 2026-12-25 (secondary summaries).
- Wingify, [Pricing and plans](https://wingify.com/pricing) — "AB Tasty and VWO have united", Growth/Pro/Enterprise plans without prices, "Schedule a Demo"; checked 2026-12-25.
- Optimizely, [Plans](https://www.optimizely.com/plans/) — "Get pricing tailored to your business", quote form, no prices; checked 2026-12-25.
- Humblytics, [Optimizely pricing 2026](https://humblytics.com/blog/optimizely-pricing) (updated 24 December 2026) — Optimizely Rollouts free plan, Vendr median $81,447 and range $26,460–$261,075, Vendr page taken down 24 December 2026 and median/average labelling; checked 2026-12-25 (secondary).
- JustPricing, [VWO pricing](https://justpricing.com/vwo-pricing) (24 November 2026) and Mida, [How much does VWO cost](https://www.mida.so/blog/how-much-is-vwo) (19 May 2026) — Wingify rebrand, VWO buyer median $16,660 (103 purchases), in-app $665/mo at 100K MTU captured May 2026; checked 2026-12-25 (secondary).
- Unbounce, [Pricing](https://unbounce.com/pricing/) — Starter $22/$29, Build $74/$99, Experiment $112/$149, Optimize $187/$249, Concierge custom, Agency from $349 annual, "Save 25% with yearly billing", 14-day trial; checked 2026-12-25.
- Instapage, [Plans](https://instapage.com/plans) — Create $79 annual / $99 monthly (15,000 visitors), Optimize $159 / $199 (30,000), Optimize 50,000 visitors $239 / $299, Convert custom, 10 team members, "Save up to 20%", 14-day trial with card; checked 2026-12-25.

## Related guides

More SaaS and analytics pricing: [product analytics pricing](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [feature flag pricing](/blog/feature-flag-pricing-december-2026-launchdarkly-unleash-flagsmith-growthbook-configcat-statsig/), [privacy web analytics pricing](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/) and [session replay and heatmap pricing](/blog/session-replay-heatmap-pricing-december-2026-clarity-fullstory-logrocket-mouseflow-crazy-egg-contentsquare/).
