---
title: "Feature flag pricing in December 2026: LaunchDarkly $10 per service connection and $8.33 per 1,000 MAU, Unleash $75 a seat, Flagsmith $40–$300, GrowthBook $40 a seat, ConfigCat $95–$110 and Statsig $150 — what a five-person team with 10 connections and 10,000 MAU pays"
description: "Feature flag vendors bill on four different meters. LaunchDarkly Foundation is usage-based: 5 service connections and 1,000 client-side MAU free, then $10 per connection ($12 monthly) and $8.33 per 1,000 MAU ($10 monthly), so 10 connections and 10,000 MAU cost $124.97 a month billed yearly ($150 monthly). Unleash Enterprise Pay-As-You-Go is $75 per seat a month with unlimited MAU and 53M API requests ($375 a month for five seats); its open source is free self-hosted. Flagsmith bills API requests: Free 50,000, Start-Up $40/$45 for 1M requests and 3 members, Scale-Up $250/$300 for 5M requests and 5 members. GrowthBook Pro is $40 a seat ($200 for five) with 2M CDN requests then $10/M; ConfigCat Pro is $95 annual/$110 monthly with 25M config JSON downloads and unlimited seats; Statsig Pro is $150 a month with 5M events then $0.05 per 1,000 and unlimited flag checks. A five-person team at 10 connections, 10,000 MAU and 5M monthly evaluations pays between $95 and $375 a month."
slug: feature-flag-pricing-december-2026-launchdarkly-unleash-flagsmith-growthbook-configcat-statsig
date: 2026-12-22
tags: feature flags, SaaS pricing, LaunchDarkly, Unleash, Flagsmith, GrowthBook, ConfigCat, Statsig, developer tools, 2026
---

Feature flags started as a per-seat product and now come in **four different billing models**. In December 2026 **LaunchDarkly** dropped per-seat pricing entirely and charges by **service connection, client-side MAU and observability meters**. **Unleash** and **GrowthBook** bill **per seat**. **Flagsmith** bills **API requests**. **ConfigCat** bills **config JSON downloads**. **Statsig** bills **events**.

That means the same team can get quotes that differ by a factor of four. Take a five-person team running **10 server-side service connections** (five services across two environments), serving **10,000 client-side monthly active users**, and racking up **5 million monthly flag evaluations**. In December 2026 the monthly list price for that team ranged from **$95 (ConfigCat Pro, billed yearly)** and **$124.97 (LaunchDarkly Foundation, billed yearly)** to **$250 (Flagsmith Scale-Up)** and **$375 (Unleash, five seats)**. Change the shape of the team — more seats, fewer users, or far more traffic — and the ranking changes again.

This guide sets out each vendor's December 2026 list prices, what each meter actually counts, the free tiers, and the worked arithmetic for a small team, a growing team and a high-traffic app. Every figure was checked on **22 December 2026** against each vendor's official pricing page, linked at the end. Prices are in US dollars, before tax.

## The six vendors at a glance

| Vendor | Pricing model | Free tier | First paid tier | What is unlimited |
| --- | --- | --- | --- | --- |
| **LaunchDarkly** | Usage (connections, client MAU, observability, AI runs) | **Developer: $0 forever** — 5 service connections, 1K client-side MAU, 5K AI runs, 5K replays, 5K errors, 10M spans, 10M log lines, unlimited seats and flags | **Foundation: pay as you go** — 5 connections and 1K MAU free, then $10/connection ($12 monthly) and $8.33/1K MAU ($10 monthly); 14-day trial of everything | Seats, flags, flag evaluations, experiments, projects/environments (Foundation unlimited) |
| **Unleash** | Per seat | **Open Source: free self-hosted** — unlimited seats, 1 project, 2 environments, 5,000 flags per instance | **Enterprise Pay-As-You-Go: $75 per seat/month**, 14-day trial, 53M Cloud API requests/month included ($5/M after), 5-seat minimum self-hosted | Client-side MAU, service connections, flags, experiments |
| **Flagsmith** | API requests | **Free: $0** — 50,000 requests/month, 100,000 users in experiments, 1 team member, unlimited flags and environments | **Start-Up: $40/mo yearly ($45 monthly)** — 1M requests/month, 500K experiment users, 3 team members | Flags, environments, identities, segments |
| **GrowthBook** | Per seat + CDN/event meters | **Starter: $0** — up to 3 users, 1 project, unlimited flags and experiments, 1M CDN requests/month (managed warehouse 1M events) | **Pro: $40 per seat/month** — up to 30 users, 3 projects, 2M CDN requests/month then $10/M, 2M managed-warehouse events then $30/M | Feature flags, experiments, traffic |
| **ConfigCat** | Config JSON downloads | **Forever Free: $0** — 10 flags, 2 environments, 2 products, 5M config JSON downloads/month, 20 GB traffic, unlimited seats | **Pro: $110/mo monthly ($95 yearly)** — 100 flags, 3 environments, 3 products, 25M downloads, 100 GB traffic | Seats, service connections, MAUs, flag evaluations |
| **Statsig** | Events | **Developer: $0** — 2M events/month, unlimited flag and config checks, 50,000 session replays/month, unlimited seats | **Pro: $150/mo** — 5M events included, then $0.05 per 1,000 events, 100,000 replays/month, unlimited flag and config checks | Seats, flag and config checks |

## What each meter actually counts

### LaunchDarkly — service connections and client-side MAU

- **Service connection:** one server-side SDK connected to one environment, **counted by time and averaged over the month**. Every replica, worker and dev or staging environment counts. The official example: **10 connections and 2,000 client-side MAU = $58.33/month billed yearly ($70 monthly)** — five extra connections at $10 each plus 1,000 extra MAU at $8.33.
- Using LaunchDarkly's **CLI dev server** locally means laptops and CI pipelines pointed at it do **not** add service connections; without it, every development or CI environment that connects counts.
- **Client-side MAU:** each unique user or device that a client-side or mobile SDK evaluates flags for in a month. 1,000 free on Developer and Foundation; then **$8.33 per 1,000 a month billed yearly, or $10 monthly**.
- **AI runs:** 5,000 free, then **$5 per 1,000** (one LLM call tracked through an Agent config, or one judge score).
- **Observability meters (Foundation):** session replays $2.92/1K yearly ($3.50 monthly), errors $0.25/1K ($0.30), trace spans and log lines $1.25/M ($1.50). Each has 5K (errors, replays) or 10M (spans, logs) free.
- **Seats and flags are unlimited on every plan; flag evaluations and experiments are not billed.** Annual billing saves **17%** on usage rates. Foundation includes approval requests and unlimited projects/environments; Enterprise (custom) adds SCIM, custom roles, unlimited audit history and required approvals. Release Autopilot is listed as **free until 1 February 2027** on Foundation.

### Unleash — per seat

- **$75 per seat per month**, billed monthly by credit card, no contract; a **seat is a user of Unleash, not a user of your application**. Client-side MAU and flag evaluations are **never billed**.
- Pay-As-You-Go on Unleash Cloud includes **53 million API requests a month**; extra requests cost **$5 per million**. Requests come from SDKs syncing with Unleash, not end users: Unleash's example is 200 backend instances polling at the default 15 seconds generating about **34.6 million requests a month**, inside the allowance.
- **Self-hosted PAYG has a 5-seat minimum.** The annual Enterprise contract adds 99.99% uptime (PAYG is 99.9%), severity-tiered response times, customer success, and optional add-ons such as private instances and access logs.
- **Unleash Open Source** is free and has no seat limit, but is limited to **1 project, 2 environments and 5,000 feature flags per instance**, and does not include SSO, SCIM, granular role-based access control, change request approvals or a support SLA.

### Flagsmith — API requests

- The meter is **API requests per calendar month across all projects** — only the `/flags`, `/identities`, `/traits` and server-side `/environment-document` endpoints count. Each time a client SDK is instantiated and fetches flags for a user or app is one request; a single-page app usually makes one request per user session, while server-side rendered pages make one per page view.
- Free: **50,000 requests**, 1 team member, 100,000 users in experiments. Start-Up: **1M requests**, 3 team members, 500,000 experiment users, unlimited projects, scheduled flags, 2FA, A/B testing. Scale-Up: **5M+ requests**, 5 team members included (up to 20 at **$50/member/month** billed yearly or **$60 monthly**), SAML SSO, roles, change requests, audit logs.
- **Billing toggle:** Start-Up **$40/month billed yearly or $45 monthly**; Scale-Up **$250 monthly billed yearly or $300 monthly** (yearly saves more than 10%).
- Overage: the plan table says additional API calls are **$50 per million per month**, while the FAQ says Start-Up overage is billed at **$7 per 100,000 requests** (equivalent to $70 per million) — the two pages disagree, so confirm before relying on either rate. First-time overage on a paid plan, up to 200% of the limit, gets a 30-day grace period; Free plan users get 7 days to upgrade.

### GrowthBook — per seat plus CDN requests and events

- **Starter is free** for up to 3 users and 1 project, with unlimited flags, experiments and traffic; **Pro is $40 per seat per month** (up to 30 users, 3 projects); Enterprise is custom. Self-hosted open source is free (1 project, unlimited flags), with Enterprise self-hosted as the paid step.
- Cloud meters above the seat fee: **CDN requests** 2M/month on Pro, then **$10 per million** (1M on Starter); **managed warehouse events** 2M/month on Pro, then **$30 per million** (then $30/M); **CDN bandwidth** 20 GB on Pro then **$1/GB**.
- SSO on Starter and Pro is **Google only**; custom OIDC, SCIM, advanced permissioning, approval workflows and ramp schedules are Enterprise.

### ConfigCat — config JSON downloads

- ConfigCat counts only **config JSON downloads from its CDN** — not flag reads or evaluations (the SDK caches the config locally and evaluates in memory). Its pricing page says "ConfigCat is not counting the reads or the evaluations of feature flags."
- **Unlimited seats, service connections, MAUs and flag reads on every plan**, including the free one.
- **Forever Free:** 10 flags, 2 environments, 2 products, **5M downloads/month**, 20 GB traffic, 1 permission group, 7-day audit log. **Pro:** 100 flags, 3 environments, 3 products, **25M downloads/month**, 100 GB traffic, 2 permission groups, 35-day audit log, 2FA — **$110/month or $95/month billed yearly**. **Smart:** unlimited flags/environments, 10 products, 250M downloads, 1 TB — **$325 monthly or $270 yearly**. **Enterprise:** 1B downloads, 4 TB — **$900 monthly or $760 yearly**. **Dedicated:** $4,500/month.
- ConfigCat bills per product: limits are "per product basis", so three products each get their own flag and environment allowance on Pro.

### Statsig — events

- **Developer is free:** 2M events/month, unlimited flag and config checks, 50,000 session replays a month, 1-year analytics retention, unlimited seats.
- **Pro is $150/month:** 5M events included, then **$0.05 per 1,000 events**; unlimited flag and config checks; 100,000 session replays/month; unlimited analytics retention; change reviews and approvals; API controls.
- Enterprise is custom (event- or experiment-based contracts, warehouse-native deployment, SSO, RBAC, HIPAA eligibility).

## Cost for a five-person team: 10 connections, 10,000 client-side MAU, 5M monthly evaluations

"Evaluations" here means 5 million flag values delivered in the month; where a vendor does not meter evaluations, the nearest metered equivalent is shown.

| Vendor and plan | Monthly (billed as stated) | Annual equivalent | How it is worked out |
| --- | --- | --- | --- |
| **LaunchDarkly Foundation**, billed yearly | **$124.97** | $1,499.64 | 5 connections over the free 5 × $10 = $50; 9,000 MAU over 1,000 × $8.33 = $74.97. Evaluations free. |
| **LaunchDarkly Foundation**, billed monthly | **$150.00** | $1,800.00 | 5 × $12 = $60; 9 × $10 = $90. |
| **Unleash Enterprise PAYG** | **$375.00** | $4,500.00 | 5 seats × $75. Unlimited MAU and connections; 53M API requests included. |
| **Flagsmith Scale-Up**, billed yearly | **$250.00** | $3,000.00 | Includes 5 team members, 5M requests/month and 2M experiment users. |
| **Flagsmith Scale-Up**, billed monthly | **$300.00** | $3,600.00 | Same limits; at 10M requests add $50/M = $300 yearly-billed or $350 monthly. |
| **GrowthBook Pro** | **$230.00** | $2,760.00 | 5 seats × $40 = $200, plus 3M CDN requests over 2M × $10/M = $30 (if the 5M are delivered as remote CDN requests). |
| **ConfigCat Pro**, billed yearly | **$95.00** | $1,140.00 | 25M config JSON downloads included; 100 flags, 3 environments, 3 products; unlimited seats. |
| **ConfigCat Pro**, billed monthly | **$110.00** | $1,320.00 | Same limits. |
| **Statsig Pro** | **$150.00** | $1,800.00 | 5M events included; unlimited flag checks; unlimited seats. |

### What changes the bill as the team grows

| Scenario | LaunchDarkly Foundation (yearly / monthly) | Unleash PAYG (5 seats) | Flagsmith Scale-Up (yearly / monthly) | GrowthBook Pro (5 seats) | ConfigCat Pro (yearly / monthly) | Statsig Pro |
| --- | --- | --- | --- | --- | --- | --- |
| 5 people, 10 connections, 10K MAU, 5M evaluations | **$124.97 / $150** | $375 | $250 / $300 | $230 | **$95 / $110** | $150 |
| 10 people, 20 connections, 100K MAU, same 5M evaluations | $974.67 / $1,170 | $750 (10 seats) | $250 / $300 (5 seats) or $500 / $600 (10 seats) | $400 (10 seats) + CDN meter | $95 / $110 (seats unlimited) | $150 (depends on events) |
| 5 people, 10 connections, 10K MAU, 50M evaluations | $124.97 / $150 | $375 | $250 + extra API requests | $680 (5 seats + 48M CDN requests) | $270 / $325 (Smart, 250M downloads) | $150 + $2,250 event overage = $2,400 (if 50M events) |

**Reading the table:**

- **LaunchDarkly's connection meter is the one to watch.** Every replica, worker, dev or staging environment counts as a service connection, averaged over the month. Ten connections and 10,000 MAU cost $124.97 a month yearly-billed; at 20 connections and 100,000 MAU the same plan reaches **$974.67 a month yearly-billed ($1,170 monthly)** — 15 extra connections ($150) plus 99,000 extra MAU ($824.67).
- **Unleash is the most expensive at five seats and the cheapest per head as the team doubles**, because it charges nothing for traffic or MAU. Ten seats cost $750 a month with unlimited client-side MAU.
- **Flagsmith sits in the middle** if you have a small team and moderate traffic; **$250 a month yearly-billed covers five people and 5 million requests**, and at 10 million requests it becomes $300 (yearly) before any seat increase.
- **GrowthBook is cheap per seat ($200 for five)** but its CDN request meter ($10 per million over 2M) is the one that grows with traffic — 5M requests add $30, and the Pro plan also includes 2M managed-warehouse events then $30/M.
- **ConfigCat is the cheapest at this scale** — $95 a month yearly-billed covers unlimited seats, connections, MAUs and 25M config JSON downloads — as long as 100 flags, 3 environments and 3 products are enough. Exceed the flag count and you jump to Smart at $270 yearly-billed ($325 monthly).
- **Statsig at $150 a month** bundles 5M events with unlimited flag checks and unlimited seats; if your "evaluations" are counted as events, 50 million events would cost $150 + 45,000 × $0.05 = **$2,400**.

## Pricing quirks to check before you commit

1. **Does the vendor count evaluations at all?** LaunchDarkly and Unleash do not bill evaluations; Statsig counts events; GrowthBook counts CDN requests; ConfigCat counts config downloads; Flagsmith counts API requests. "5 million evaluations" is free on three of them and metered (or potentially metered) on the others.
2. **Seats vs usage.** LaunchDarkly, ConfigCat and Statsig have unlimited seats; Unleash and GrowthBook charge per seat; Flagsmith includes 3 members on Start-Up and 5 on Scale-Up.
3. **Annual discounts.** LaunchDarkly Foundation saves 17% on usage rates billed yearly; ConfigCat shows up to 10% off (Pro $110 → $95); Flagsmith says yearly saves more than 10% (Start-Up $45 → $40, Scale-Up $300 → $250).
4. **Free tiers are real products.** LaunchDarkly Developer, Flagsmith Free, GrowthBook Starter (3 users), ConfigCat Forever Free, Statsig Developer and Unleash Open Source (self-hosted) are all ongoing free plans — but each has a deciding limit (connections and MAU at LaunchDarkly, seats at GrowthBook and Flagsmith, flags and environments at ConfigCat and Unleash OSS).
5. **What enterprise-only features you need.** SSO/SAML, SCIM, audit logs, approval workflows and change requests are the usual reason to move up: LaunchDarkly Enterprise (SCIM, custom roles, required approvals), Unleash Enterprise (SSO, RBAC, 2-year audit logs — PAYG already includes them), Flagsmith Scale-Up (SAML SSO, roles, change requests), GrowthBook Enterprise (custom OIDC, SCIM, approval workflows).
6. **Observability creep at LaunchDarkly.** Session replays, errors, traces and logs are separate meters above the free amounts ($2.92–$3.50 per 1,000 replays, $0.25–$0.30 per 1,000 errors, $1.25–$1.50 per million spans/logs) — turn off what you do not use.
7. **One discrepancy to confirm.** Flagsmith's plan table lists overage at $50 per million requests, while its FAQ gives $7 per 100,000 for Start-Up ($70 per million).

## Which plan fits which team

- **Solo developer or side project:** LaunchDarkly Developer (free, 5 connections, 1K MAU, unlimited flags); GrowthBook Starter (free, 3 users); ConfigCat Forever Free (10 flags, 5M downloads, unlimited seats); Flagsmith Free (50,000 requests); Unleash Open Source self-hosted; Statsig Developer.
- **Five-person startup, low traffic:** ConfigCat Pro ($95–$110) is the cheapest full-featured option; LaunchDarkly Foundation ($124.97–$150) if you need its SDK ecosystem and observability; Statsig Pro ($150) if you also want experiments and analytics.
- **Team that expects to grow seats fast:** Unleash ($75 per seat, no traffic charges) and ConfigCat (unlimited seats) keep the bill predictable.
- **High client-side traffic:** avoid meters that scale with MAU or requests — Unleash, ConfigCat and LaunchDarkly's Developer/Enterprise tiers are the ones to model first.

## Sources

- LaunchDarkly, [Pricing](https://launchdarkly.com/pricing/) — Developer free ($0 forever; 5 service connections, 1K client-side MAU, 5K AI runs, 5K session replays, 5K errors, 10M trace spans, 10M log lines, unlimited seats and flags); Foundation pay-as-you-go: 5 connections then $10 each yearly / $12 monthly, 1K MAU then $8.33/1K yearly / $10/1K monthly, AI runs 5K then $5/1K, session replays 5K then $2.92/1K yearly ($3.50 monthly), errors 5K then $0.25/1K yearly ($0.30 monthly), trace spans 10M then $1.25/M yearly ($1.50 monthly), log lines 10M then $1.25/M yearly ($1.50 monthly), 17% annual discount, 14-day trial, Release Autopilot free until 1 February 2027, official example 10 connections + 2K MAU = $58.33/mo yearly ($70 monthly); Enterprise custom; checked 22 December 2026.
- Unleash, [Pricing](https://www.getunleash.io/pricing) — Enterprise Pay-As-You-Go $75/seat/month billed monthly by card, 14-day trial, 5-seat minimum self-hosted, 53M API requests/month on Cloud then $5 per million, 200 backend instances at 15-second polling ≈ 34.6M requests/month, unlimited client-side MAU and service connections, 99.9% PAYG uptime / 99.99% Enterprise, Open Source free with 1 project, 2 environments and 5,000 flags per instance, no SSO/SCIM/RBAC/approvals/SLA in OSS; checked 22 December 2026.
- Flagsmith, [Pricing](https://flagsmith.com/pricing/) — Free 50,000 requests/month, 100,000 experiment users, 1 team member; Start-Up $40/mo yearly ($45 monthly) 1M requests, 500,000 experiment users, 3 team members, scheduled flags, 2FA, A/B testing; Scale-Up $250/mo yearly ($300 monthly) 5,000,000+ requests, 2,000,000+ experiment users, 5 team members included, up to 20 at $50/member/month yearly ($60 monthly), SAML SSO, roles, change requests, audit logs; overage $50 per million in plan list versus FAQ $7/100,000 Start-Up — discrepancy noted; 30-day first overage grace within 200%, Free 7 days to upgrade; checked 22 December 2026.
- GrowthBook, [Pricing](https://www.growthbook.io/pricing) — Starter free (3 users, 1 project, unlimited flags, experiments and traffic, 1M CDN requests, 5 GB bandwidth, managed warehouse 1M events); Pro $40/seat/month (up to 30 users, 3 projects, 2M CDN requests then $10/M, 2M managed warehouse events then $30/M, 20 GB CDN bandwidth then $1/GB, Google SSO only); Enterprise custom (custom OIDC, SCIM, approval workflows, ramp schedules, 99.99% SLA); self-hosted open source free (1 project) with Enterprise self-hosted; checked 22 December 2026.
- ConfigCat, [Pricing](https://configcat.com/pricing/) — Forever Free ($0; 10 flags, 2 environments, 2 products, 5M config JSON downloads, 20 GB traffic, unlimited seats, connections and MAUs, 7-day audit log); Pro $110/mo monthly ($95 yearly; 100 flags, 3 environments, 3 products, 25M downloads, 100 GB traffic, 35-day audit log, 2FA); Smart $325 monthly ($270 yearly; unlimited flags/environments, 10 products, 250M downloads, 1 TB); Enterprise $900 monthly ($760 yearly; 1B downloads, 4 TB); Dedicated $4,500/mo; "ConfigCat is not counting the reads or the evaluations of feature flags", counts config JSON downloads only; plan limits per product; checked 22 December 2026.
- Statsig, [Pricing](https://statsig.com/pricing) — Developer free (2M events/month, unlimited flag and config checks, 50,000 session replays/month, 1-year analytics retention, unlimited seats); Pro $150/month (5M events included then $0.05 per 1,000 events, 100,000 session replays/month, unlimited flag and config checks, unlimited analytics retention, change reviews and approvals, API controls); Enterprise custom (event- or experiment-based contracts, warehouse-native, SSO, RBAC, HIPAA eligibility); checked 22 December 2026.
- Our own guides: [LLM gateway pricing in December 2026](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/), [LLM observability in December 2026](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/), [Error tracking and logging pricing in December 2026](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/), [Uptime, SSL and cron monitoring in December 2026](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/), [Privacy-friendly web analytics pricing in December 2026](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/).
