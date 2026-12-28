---
title: "Customer data platform pricing in December 2026: Twilio Segment Team from $120 a month, RudderStack Growth $265 (or $225 annual), Tealium Data Cloud Activation $1,000 a month billed annually — and why the meter decides the bill"
description: "Customer data platforms are priced by the meter they measure: monthly tracked users at Twilio Segment (Free to 1,000 visitors, Team from $120 for 10,000, then $12, $11 and $10 per extra 1,000), events at RudderStack (Free to 250,000 events, Growth $265 a month for 1M or $225 annual, six tiers to 25M), inbound events at Tealium (Data Cloud Activation $1,000 a month billed annually), and active syncs or monthly active rows at the warehouse-native tools. This is what each platform publishes in December 2026, three worked scenarios from 50,000 to 1.5 million events a month, and the vendors that will not quote a price without a sales call."
slug: customer-data-platform-pricing-december-2026-twilio-segment-rudderstack-tealium-mparticle-adobe-hightouch-fivetran-activations
date: 2026-12-28
tags: customer data platform, CDP, Twilio Segment, RudderStack, Tealium, mParticle, Adobe Real-Time CDP, Hightouch, Fivetran Activations, data pricing, December 2026
---

**A customer data platform (CDP) bill is decided by one choice: the meter.** Twilio Segment counts **monthly tracked users**, including anonymous visitors. RudderStack counts **events**. Tealium quotes on **inbound event volume** and publishes one flat-priced product. The warehouse-native tools — Hightouch and Fivetran Activations (the former Census) — charge by **active syncs** or **monthly active rows**. Two sites sending the same 1.5 million events a month can be quoted prices that differ by an order of magnitude, because one counts visitors and the other counts events.

In December 2026 the prices the vendors publish are: **Twilio Segment Connections** Free at $0 (1,000 visitors a month) and Team from **$120 a month** (10,000 visitors included), with extra tracked users at **$12, $11 and $10 per 1,000** as volume rises; **RudderStack Core** Free at $0 (250,000 events a month) and Growth at **$265 a month** for 1 million events (**$225 a month billed annually**), rising through six tiers to $2,750 a month for 25 million; **Tealium Data Cloud Activation** at **$1,000 a month billed annually** (third-party reading of its December 2026 pricing page); and **Fivetran Activations** Free at up to 3,500 activation monthly active rows. **mParticle** and **Adobe Real-Time CDP** publish no price at all.

Everything below was checked on **28 December 2026** against the vendors' own pricing pages, documentation and — where the vendor publishes nothing — third-party readings dated December 2026, marked as such. Prices are USD list prices before tax and negotiated discounts. Figures marked "our arithmetic" are ours.

## The meters at a glance

| Platform | What the bill counts | Free tier | First paid tier | Enterprise |
| --- | --- | --- | --- | --- |
| **Twilio Segment** (Connections) | Monthly tracked users (MTUs): unique userIds plus anonymousIds not linked to a userId | **$0** — 1,000 visitors/mo, 2 sources, 1 warehouse, 500,000 Reverse ETL records/mo, 50 function hours, 1 sync/day, 10 seats | **Team from $120/month** — 10,000 visitors/mo, unlimited sources, 1,000,000 Reverse ETL records/mo, 2 syncs/day, 10 seats, 14-day trial | **Business** — custom: identity resolution and profiles (CDP plans), governance, HIPAA-eligible with BAA, unlimited seats, custom volume |
| **RudderStack** (Core) | Events: every event a website, app, server or cloud app sends, whether the user is known or anonymous | **$0** — 250,000 events/mo, 16 SDK sources, 200+ cloud destinations, warehouse destinations, Reverse ETL (10 connections), 10 team members, 1 tracking plan | **Growth $265/month** — 1 million events/mo; **$225/month billed annually** (save 15%); 25 reverse ETL connections, 30-minute warehouse sync, 2 workspaces | **Enterprise** — custom: 5-minute warehouse sync, unlimited transformations, Profiles & Data Apps, HIPAA, SSO |
| **Tealium** | Inbound events against an annual limit; Data Collection and CDP packages quoted | No free plan | **Data Cloud Activation $1,000/month billed annually** ($12,000/yr) per third-party readings, December 2026 | Data Collection and CDP quote-based; AWS Marketplace Data Hub contracts $50,000–$150,000/yr (third-party reading) |
| **mParticle** (Rokt) | Consumed mParticle credits, mainly per million events | No self-serve free plan | Quote only | Annual enterprise agreement in upfront credits |
| **Adobe Real-Time CDP** | Licensed per 1,000 person profiles (or business profiles on the B2B edition) | None published | Quote only | Prime and Ultimate packages across B2C, B2B and B2P editions |
| **Hightouch** | Active syncs (a sync that ran at least once in the previous calendar month) | **$0 Basic Reverse ETL** — 2 active syncs, unlimited destinations, unlimited seats | Self-serve: 10 active syncs; usage-based; **no dollar figures published** | Business: custom |
| **Fivetran Activations** (formerly Census) | Monthly active rows (MAR) activated, plus ingestion MAR | **$0** — 3,500 activation MAR/mo, 500,000 connection MAR, 5,000 model runs | Standard: usage-based per MAR | Enterprise: 1-minute syncs, Audience Hub |

## Twilio Segment: the exact MTU ladder

Segment's Connections pricing page (current as of December 2026) publishes the full overage ladder for the Team tier:

| Plan | Included monthly tracked users | Base price | Additional 1,000 MTUs | Seats | Notes |
| --- | --- | --- | --- | --- | --- |
| Free | 1,000 | **$0** | — | 10 | 2 sources, 1 warehouse destination, 1 sync a day |
| Team | 10,000 | **$120/month** | **+$12** per 1,000 (10K–25K); **+$11** per 1,000 (25K–100K); **+$10** per 1,000 (100K+) | 10 | Unlimited sources, public API, 2 syncs a day, 14-day free trial |
| Business | Custom volume | Custom quote | Custom | Unlimited | Single view of the customer, data governance, HIPAA-eligible, regional Segment (EU or US) and Protocols as optional add-ons |

Two details matter for budgeting. First, **an anonymous visitor counts as an MTU**: Segment's billing rule counts unique userIds plus unique anonymousIds not associated with a userId during the billing period. Second, **the Team tier is flat-rated for 10,000 users, and the listed overage bands are an arithmetic ladder, not a quote**: at high volumes Segment routes buyers to the Business plan (custom quote). The annual option saves "up to 20%".

## RudderStack: event tiers and overage

RudderStack's Growth plan is sold in six self-serve volume tiers, monthly or annual (15% off):

| Monthly events | Monthly price | Annual price per month | Annual price per year |
| --- | --- | --- | --- |
| 1 million | **$265** | **$225** | $2,700 |
| 3 million | **$735** | **$625** | $7,500 |
| 5 million | **$995** | **$845** | $10,140 |
| 7 million | **$1,195** | **$1,015** | $12,180 |
| 10 million | **$1,675** | **$1,420** | $17,040 |
| 25 million | **$2,750** | **$2,335** | $28,020 |

Above the tier, overage is charged at the tier's cost per million events. RudderStack's billing documentation gives the example: on the 1M tier billed monthly, 1.5 million events in a month costs $265 plus 0.5 million × $265 per million = **$397.50**. On annual billing the same 1.5 million events costs $225 + $112.50 = **$337.50 a month equivalent** (our arithmetic). Reverse ETL records count as events, and anonymous and known users cost the same per event. RudderStack's separate "Lookout" suite for marketing teams is priced on activated records and is not covered by the Core tiers.

## Tealium, mParticle and Adobe: mostly quote-only

| Platform | What is public in December 2026 | What is not public |
| --- | --- | --- |
| **Tealium** | Data Cloud Activation at **$1,000/month billed annually** ($12,000 a year) for reverse ETL, 300+ connectors, unlimited users and destinations; Data Collection and CDP packages quoted on event volume; AWS Marketplace Data Hub listings at $50,000 a year (up to 25M events a year) and $150,000 (third-party readings, December 2026) | Collection, AudienceStream CDP and enterprise Data Hub list prices |
| **mParticle** (Rokt) | Credits consumed mainly per million events across three event tiers; 30-day lookback by default | Any published price; contracts are annual enterprise agreements in upfront credits and there is no self-serve free plan |
| **Adobe Real-Time CDP** | Licensed per 1,000 person profiles, in Prime and Ultimate packages across B2C, B2B and B2P editions | Any vendor list price. A third-party review cites a Texas state contract list price of $6,400 per 1,000 business profiles for 20,000 profiles (about $128,000 a year, November 2025) — a public-sector contract, not a vendor quote |

## Hightouch and Fivetran Activations: the warehouse-native meters

| Plan | Hightouch | Fivetran Activations (formerly Census) |
| --- | --- | --- |
| Free | **$0** — 2 active syncs a month, unlimited destinations, unlimited user seats, 1 workspace, hourly syncs | **$0** — 3,500 activation MAR a month, 500,000 connection MAR, 5,000 model runs |
| Entry paid | Self-serve: 10 active syncs a month; usage-based; no dollar price published | Standard: usage-based per monthly active row; 15-minute syncs, 200+ activation destinations, dbt Core |
| Higher tier | Business: custom (Enterprise SSO, audit logs, SLAs) | Enterprise: 1-minute syncs, Audience Hub, hybrid deployment |
| Overage cap | 100,000,000 operations a month on self-serve plans | Per-MAR billing, no flat cap listed |
| Third-party price data (not vendor-published) | Starter **$350/month** and Pro **$800/month** (November 2026); older April 2026 listings showed Starter at $450/month | Worked example: Snowflake to Salesforce for 12,007 MAR ($202.25) plus Snowflake to HubSpot for 9,934 MAR ($197.96) = **$400.21 a month**; the old $800/month Growth plan was retired in 2026 |

Hightouch's own documentation (last modified 3 November 2026) defines an active sync clearly: "any sync that has run at least once in the previous calendar month. This includes syncs that are later deleted or disabled — if a sync ran successfully during that month, it is still counted as active." Free and self-serve plans are limited to hourly sync frequency.

## Three worked scenarios (our arithmetic on the published list rates)

| Scenario | Twilio Segment Connections | RudderStack Core | Tealium | Hightouch |
| --- | --- | --- | --- | --- |
| **A: 10,000 visitors, 50,000 events a month** | Team **$120/mo** (10,000 MTU included) | **Free $0** (under 250,000 events) | $1,000/mo activation (annual billing) plus quoted collection | Free $0 if within 2 active syncs |
| **B: 50,000 visitors, 300,000 events a month** | Team ladder **$575/mo** ($120 + 15 × $12 + 25 × $11) | **Growth $265/mo** ($225/mo annual) — 300,000 is over the 250,000 free cap | $1,000/mo activation plus quoted collection | By active syncs — no list price |
| **C: 500,000 visitors, 1.5 million events a month** | Team ladder **$5,125/mo** ($120 + $180 + $825 + $4,000); at this size Segment would quote Business — annual billing at 20% off would be about $4,100/mo | **$397.50/mo** on the 1M tier (1M tier price + 0.5M overage); **$337.50/mo** annual equivalent | Quote; AWS Marketplace Data Hub listing from $50,000/yr (third-party) | By active syncs |

Scenario C is deliberately the example RudderStack uses for its own event model (500,000 visitors, 450,000 of them anonymous, two page loads and one track call each = 1.5 million events). On Segment's published definition the same month counts roughly **500,000 MTUs** (50,000 userIds + 450,000 anonymousIds, one browser each) — and the arithmetic shows why the meter matters.

### The same site under the other meters

| Meter | What 500,000 visitors and 1.5 million events becomes | Who charges on it |
| --- | --- | --- |
| Monthly tracked users | About 500,000 MTUs | Twilio Segment |
| Events | 1.5 million events | RudderStack |
| Inbound events, annual | 18 million events a year if traffic is steady | Tealium (quoted on event volume) |
| Active syncs | 2 to 10 syncs a month depending on the plan | Hightouch |
| Monthly active rows | Only rows that changed and synced — a row updated ten times counts once | Fivetran Activations |

## What raises the bill on each platform

| Platform | The biggest cost driver | Ways the bill grows quietly |
| --- | --- | --- |
| Twilio Segment | Anonymous traffic and bots (each browser is a new anonymousId until linked to a userId) | Business-tier gating of identity resolution and governance; Protocols and regional Segment as add-ons; one sync a day on Free |
| RudderStack | Event volume (instrumentation density, replayed data) | Reverse ETL records count as events; overage at the tier's per-million rate; Lookout priced separately |
| Tealium | Annual inbound event volume | Overage billed on inbound events; no free tier; collection and CDP quoted separately |
| mParticle | Event volume in credits | Long lookback, real-time and audience features consume credits |
| Adobe Real-Time CDP | Person-profile volume | Data volume, federation and computed-attribute add-ons; journey and analytics products sold separately |
| Hightouch | Number of active syncs | Syncs delete or disable still count for the month they ran; hourly sync cap on self-serve |
| Fivetran Activations | Monthly active rows activated, plus ingestion MAR | Row counts grow with tables and destinations; Enterprise-only 1-minute syncs |

## Where the sources disagree or leave a gap

- **Tealium's own pricing page could not be read directly** (client-side rendering). The $1,000 a month Data Cloud Activation figure is a third-party reading of Tealium's pricing page dated December 2026; the AWS Marketplace Data Hub figures ($50,000 for up to 25 million events a year, $150,000) are third-party readings of Tealium's AWS Marketplace listing. Tealium is also reported by a third party to have been acquired by Zeta Global on 8 December 2026 — confirm the pricing page's current terms before budgeting.
- **Hightouch publishes no dollar prices.** Its pricing page and docs describe usage-based, composable plans charged by active syncs; a third-party review (30 November 2026) lists Starter at $350/month and Pro at $800/month and notes that April 2026 listings showed Starter at $450/month. Treat any Hightouch dollar figure as an unconfirmed quote until you have it in writing.
- **Fivetran Activations (Census) moved to Fivetran's consumption pricing in 2026.** The old standalone Free (5 active syncs) and Growth ($800/month) plans were retired; the current Free plan is 3,500 activation MAR plus 500,000 connection MAR. The $400.21 a month example is from third-party reviews quoting Fivetran's own worked example, not a figure we read on Fivetran's pricing page.
- **Segment's overage ladder is only valid up to the point where Business takes over.** At 500,000 MTUs Segment would route the buyer to a custom Business quote; the $5,125 figure shows the published Team ladder's arithmetic, not a real offer. The 20% annual saving is described as "up to".
- **"Anonymous counts as an MTU" comes from Twilio's own MTU documentation as quoted by RudderStack** (a competitor). The rule — unique userIds plus anonymousIds not associated with a userId — is also stated in third-party reviews of Segment pricing; check it against your Segment contract if your traffic is largely logged out.
- **mParticle and Adobe Real-Time CDP list no prices.** Third-party estimates exist (including a roughly $1 million a year AWS Marketplace listing for mParticle at 20 billion events, and a Texas state contract price for Adobe) but none is a vendor list price, so we have not put them in the comparison tables.
- **RudderStack's overage example** ($397.50 for 1.5 million events on the 1M monthly tier) is from its billing documentation; the annual equivalent ($337.50) is our arithmetic on the same 15% annual discount.
- **All figures are list prices** before tax, enterprise discounts and committed-use deals; data warehouse compute and your team's engineering time to implement any CDP are separate and not included.

## Sources (all checked 2026-12-28)

- Twilio, [Segment Connections pricing](https://www.twilio.com/en-us/products/connections/pricing) (pricing current as of December 2026) — Free (1,000 visitors/mo, 2 sources, 500,000 Reverse ETL records, 1 warehouse, 50 function hours, 1 sync/day, 10 seats); Team from $120/month (10,000 visitors, unlimited sources, 1,000,000 Reverse ETL records, 2 syncs/day, 14-day trial, 10 seats); Business custom; extra 1,000 MTUs +$12 (10K–25K), +$11 (25K–100K), +$10 (100K+); annual or monthly (save up to 20%); Protocols and regional Segment add-ons; HIPAA BAA; checked 2026-12-28.
- RudderStack, [Pricing](https://www.rudderstack.com/pricing/) — Free $0 (250K events/mo, 16 SDK sources, 200+ cloud destinations, warehouse destinations, 10 reverse ETL connections, 10 team members, 1 tracking plan); Growth $265/month for 1 million events, $225/month billed annually (save 15%), unlimited team members, 25 reverse ETL connections, 30-minute warehouse sync, 2 workspaces; Enterprise custom; checked 2026-12-28.
- RudderStack, [Manage RudderStack Plan and Billing (docs)](https://www.rudderstack.com/docs/dashboard-guides/billings-plans/) — Growth tiers 1M $265/$225, 3M $735/$625, 5M $995/$845, 7M $1,195/$1,015, 10M $1,675/$1,420, 25M $2,750/$2,335; annual totals $2,700 to $28,020; event-based overage with the 1.5M-event example at $397.50; overage applies to collected and activated events; checked 2026-12-28.
- RudderStack, [Anonymous traffic and per event CDP pricing](https://www.rudderstack.com/learn/customer-data-platform-cdp/cdp-pricing-per-event-vs-mtu/) — event definition, anonymous and known users count the same, reverse ETL records count as events, 500,000-visitor worked example, Segment MTU rule quoted from Twilio's MTU guide; checked 2026-12-28.
- AEO Lists, [Best CDP Platforms in 2026](https://www.aeolists.com/blog/best-cdp-platforms/) (updated 5 December 2026) — Tealium Data Cloud Activation $1,000/month billed annually ($12,000/yr) with collection and CDP quote-based; mParticle quote-based in credits, no free plan; Adobe per 1,000 profiles; checked 2026-12-28.
- The Marketing Ops Manager, [Customer data platform software 2026](https://themarketingopsmanager.com/blog/customer-data-platform-software/) (13 December 2026) — Tealium AWS Marketplace Data Hub contracts $50,000–$150,000 for 12 months; mParticle credits; Adobe per 1,000 profiles; checked 2026-12-28.
- CDP.com, [CDP pricing: models, ranges and hidden costs](https://cdp.com/articles/cdp-pricing/) (8 April 2026) — Tealium Data Cloud Activation $1,000/month billed annually; mParticle and Adobe quote-based; checked 2026-12-28.
- Venlect, [Customer data platform pricing compared across 10 CDPs](https://venlect.com/research/customer-data-platform-pricing) (updated 25 December 2026) — Tealium AudienceStream from $50,000/yr on AWS Marketplace up to 25 million events; Adobe Real-Time CDP Texas state contract list price ($6,400 per 1,000 business profiles for 20,000 profiles, about $128,000/yr, November 2025); checked 2026-12-28.
- PrivyCDP, [CDP pricing explained: MTU, credits, flat licences](https://privycdp.org/guides/cdp-pricing-explained) (updated 1 November 2026) — MTU versus event meters, anonymous visitors counting, Adobe quote-only; checked 2026-12-28.
- Hightouch, [Pricing](https://hightouch.com/pricing) and [Self-serve pricing (docs)](https://docs.hightouch.com/pricing/ss-pricing) (last modified 3 November 2026) — Free 2 active syncs, self-serve 10 active syncs, unlimited destinations and seats, hourly syncs, 100,000,000 operations a month cap, one workspace, active-sync definition; usage-based, no MTU limits; checked 2026-12-28.
- Serplark, [Best reverse ETL tools in 2026](https://www.serplark.com/blog/best-reverse-etl-tools/) (30 November 2026) — Hightouch Starter $350/month and Pro $800/month (April 2026 listings showed $450); Fivetran Activations (Census) Free 3,500 activation MAR, Standard usage-based, old $800/month Growth plan retired; checked 2026-12-28.
- Hack'celeration, [Best reverse ETL tools 2027](https://hackceleration.com/labs/best/reverse-etl-tools) — Hightouch publishes no dollar figures; Fivetran Activations free 3,500 activation MAR plus 500,000 connector MAR; worked example $400.21/month (Snowflake to Salesforce 12,007 MAR $202.25 plus Snowflake to HubSpot 9,934 MAR $197.96); 14-day free trial per activation; checked 2026-12-28.

## Related guides

More data and growth-stack pricing comparisons: [ETL and data pipeline pricing December 2026](/blog/etl-data-pipeline-pricing-december-2026-fivetran-airbyte-stitch-hevo-dbt/), [Data warehouse pricing December 2026](/blog/data-warehouse-pricing-december-2026-snowflake-bigquery-redshift-databricks-clickhouse-cloud-athena/), [Product analytics pricing December 2026](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [Privacy web analytics pricing December 2026](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/), [Session replay and heatmap pricing December 2026](/blog/session-replay-heatmap-pricing-december-2026-clarity-fullstory-logrocket-mouseflow-crazy-egg-contentsquare/), [A/B testing and experimentation pricing December 2026](/blog/ab-testing-experimentation-pricing-december-2026-convert-statsig-growthbook-posthog-unbounce-instapage-wingify-optimizely/), [Email marketing pricing December 2026](/blog/email-marketing-pricing-december-2026-mailchimp-kit-beehiiv-mailerlite-brevo/) and [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
