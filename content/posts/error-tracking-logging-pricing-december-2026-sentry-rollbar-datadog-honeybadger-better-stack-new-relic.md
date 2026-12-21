---
title: "Error tracking and logging pricing in December 2026: Sentry $26, Datadog $25, Rollbar $9 and Honeybadger $26 for 50,000 errors — what 500,000 errors and 100 GB of logs actually cost"
description: "At 50,000 errors a month, Sentry Team costs $29 ($26 billed annually), Rollbar Essentials $29, Datadog Error Tracking $30 month-to-month ($25 annual), Honeybadger Team $26 and Better Stack is free to 100,000 exceptions. At 500,000 errors the monthly bills are Sentry $134.65, Rollbar $119, Datadog $145, Honeybadger $161 and Better Stack $20 (EU); at 5 million, Sentry $978.40, Rollbar $799, Datadog $1,045, Honeybadger $1,511 and Better Stack $245. For logs, 100 GB a month is free on New Relic (100 GB included), about $76.50 on Sentry (5 GB included, then $0.50/GB), $180+ on Datadog (ingest $0.10/GB plus $1.70 per million indexed events) and about $15 on Better Stack in Europe."
slug: error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic
date: 2026-12-22
tags: error monitoring, logging, observability, Sentry, Rollbar, Datadog, Honeybadger, Better Stack, New Relic, SaaS pricing, 2026
---

Error monitoring and logging look like one product to most teams, but they are billed on two different meters — **error events** and **log volume** — and the vendors in December 2026 price each meter in their own way. **Sentry** and **Rollbar** sell step ladders of monthly errors. **Datadog** prices errors by tier and logs by GB ingested plus per million events indexed. **Honeybadger** bundles errors, logging and uptime into three flat plans with a low per-error overage. **Better Stack** gives away 100,000 exceptions and 3 GB of logs, then charges per exception and per GB by data region. **New Relic** ignores errors as a separate meter and gives away **100 GB of data ingest a month**.

The result at 50,000 errors a month is a handful of plans within a few dollars of each other — **$25 to $30**. By 5 million errors a month the gap runs from **$245 (Better Stack, EU)** and **$799 (Rollbar Essentials)** to **$1,511 (Honeybadger Team)** and **$1,749 (Rollbar Advanced)**. This guide sets out the December 2026 list prices, what counts as an error, what the free tiers really include, and the worked arithmetic for 50,000, 500,000 and 5 million errors and for 100 GB of logs. Every figure was checked on **22 December 2026** against each vendor's official pricing page or pricing documentation, linked at the end. Prices are US dollars, before tax.

## The six vendors at a glance

| Vendor | Free tier | Entry paid plan (monthly billing) | Error volume included | Overage model |
| --- | --- | --- | --- | --- |
| **Sentry** | Developer: 5,000 errors, 5 GB logs, 5M spans, 50 replays, 1 uptime + 1 cron monitor, 1 GB attachments | **Team $29/mo** ($26 billed annually); Business $89 ($80 annual) | 50,000 errors, 5 GB logs, 5M spans, 50 replays, $5 Seer credit | Pay-as-you-go ($0.0003625 per error in the first tier) or prepaid reserved volume |
| **Datadog** | None (14-day trial) | **Error Tracking: $30/mo** month-to-month ($25 annual, $36 on-demand) for the first 50,000 errors | 50,000 errors on the flat rate | Tiered per 1,000 errors; **free if errors come from APM traces or RUM** |
| **Rollbar** | Free: 5,000 occurrences + 1,000 session replays, 30-day retention, unlimited users | **Essentials $9/mo** for 10,000 occurrences; **$29/mo** for 50,000 | 10k–50M occurrences by step | Default stops processing at the plan limit; optional on-demand events at the same flat per-event rate, or a dollar-capped budget |
| **Honeybadger** | Developer: 5,000 errors, 50 MB/day Insights, 15-day retention, 1 user | **Team $26/mo** ($286/yr); Business $80/mo ($880/yr) | 50,000 errors, 100 MB/day Insights, 5 uptime monitors, 1 status page | **$0.0003** per extra notification (Team) or **$0.0006** (Business); processing stops at 125% unless overage billing is enabled |
| **Better Stack** | Free: **100,000 exceptions**, 5,000 replays, 3 GB logs (3-day retention), 10 monitors, 1 status page | Usage-based: **$0.000050 per exception** (EU) after 100,000; telemetry bundles from $30/mo | 100,000 exceptions free | Per exception by region: EU $0.00005, US $0.000075, Singapore $0.000175 (90-day retention) |
| **New Relic** | **100 GB ingest/mo**, 1 full platform user, unlimited basic users, 500 synthetic checks | **Standard $10** first full user + $99 each additional (max 5); usage $0.40/GB beyond 100 GB | Errors are part of data ingest — no separate error meter | $0.40/GB original data, $0.60/GB Data Plus, +$0.05/GB in the EU data centre |

## What counts as an "error" (and why the labels differ)

- **Sentry — errors.** Every time an SDK catches a bug. Sentry's pricing page states the Team pay-as-you-go ladder per error: **$0.0003625** from 50K–100K, **$0.0002188** from 100K–500K, **$0.0001875** from 500K–10M, **$0.0001625** from 10M–20M and **$0.00015** above 20M. Prepaid reserved volume is cheaper: **$0.00029**, **$0.000175**, **$0.00015**, **$0.00013** and **$0.00012** in the same tiers.
- **Datadog — Error Tracking.** Datadog groups uncaught exceptions from frontend errors, logs, APM traces and RUM sessions into issues. **Error Tracking is included at no extra cost for errors collected as part of APM traces and RUM events**; standalone frontend errors, standalone backend errors and errors from logs are billed. First **50,000 errors a month** is a flat **$25 annual-billed / $30 month-to-month / $36 on-demand**, then per 1,000 errors: **$0.25 / $0.30 / $0.38** (50k–100k), **$0.21 / $0.25 / $0.32** (100k–500k), **$0.17 / $0.20 / $0.26** (500k–10M), **$0.12 / $0.14 / $0.22** (10M–20M) and **$0.10 / $0.12 / $0.18** (20M+), in annual-billed / monthly / on-demand order.
- **Rollbar — occurrences.** An occurrence is a single exception, error, message, warning or crash report. Rollbar never charges per seat: every plan, including Free, has unlimited users and projects.
- **Honeybadger — errors / notifications.** 50,000 errors a month on Team and Business. If you turn on overage billing, every notification above the quota costs **$0.0003** (Team) or **$0.0006** (Business). Without overage billing, processing stops at **125%** of the quota.
- **Better Stack — exceptions.** The free plan includes **100,000 exceptions a month** (90-day retention). Above that you pay per exception, depending on data region: **EU $0.000050**, **US $0.000075**, **Singapore $0.000175**.
- **New Relic — data ingest.** New Relic does not bill per error. Errors, logs, traces, metrics and events all draw on the same **100 GB/month free**, then **$0.40/GB** (original data) or **$0.60/GB** (Data Plus) — plus $0.05/GB if stored in the EU data centre. Core users are $49 each; basic users are free.

## Cost of 50,000, 500,000 and 5 million errors a month

All figures are per month in USD. "Monthly" means month-to-month billing; "annual" means the effective monthly rate when billed annually. Where a vendor has no per-error meter, the cell says so.

| Errors / month | Sentry Team (monthly / annual) | Datadog Error Tracking (monthly / annual) | Rollbar Essentials (monthly / annual) | Rollbar Advanced (monthly / annual) | Honeybadger Team (monthly / annual) | Better Stack (EU / US) | New Relic |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **50,000** | **$29 / $26** | **$30 / $25** | **$29 / $24.17** | $79 / $65.83 | **$26 / $23.83** | **$0 / $0** (100k free) | Included in ingest |
| **500,000** | **$134.65 / $110.50** | **$145 / $121.50** | **$119 / $99.17** | $339 / $282.50 | **$161 / $158.83** | **$20 / $30** | Included in ingest |
| **5,000,000** | **$978.40 / $785.50** | **$1,045 / $886.50** | **$799 / $665.83** | $1,749 / $1,457.50 | **$1,511 / $1,508.83** | **$245 / $367.50** | Included in ingest |

### How each column is worked out

- **Sentry Team, 500,000 errors (monthly):** $29 base + 50,000 × $0.0003625 (**$18.13** for 50k–100k) + 400,000 × $0.0002188 (**$87.52** for 100k–500k) = **$134.65**. At 5 million: add 4.5 million × $0.0001875 = **$843.75** → **$978.40**.
- **Sentry Team, annual billed:** $26 base + 50,000 × $0.00029 ($14.50) + 400,000 × $0.000175 ($70) = **$110.50** at 500,000; at 5 million add 4.5 million × $0.00015 ($675) → **$785.50**. Reserved volume is the cheaper route at high volume.
- **Sentry Business:** $89 monthly / $80 annual base, with higher per-error rates in every tier (e.g. $0.0011125 PAYG in the 50k–100k tier) — Business is bought for features (SAML/SCIM, advanced quota management, unlimited dashboards), not for cheaper volume.
- **Datadog, 500,000 errors (month-to-month):** $30 for the first 50,000 + 50 × $0.30 ($15) + 400 × $0.25 ($100) = **$145**. At 5 million: add 4,500 × $0.20 = $900 → **$1,045**. Annual-billed: $25 + $12.50 + $84 + $765 = **$886.50** at 5 million. Remember: if those errors arrive through APM or RUM, Error Tracking is **$0** extra.
- **Rollbar Essentials:** $29 at 50,000; $119 at 500,000; $799 at 5 million (monthly). Annual billing is effectively 2 months free: $24.17, $99.17 and $665.83. **Advanced** adds 180-day retention, SCIM, adaptive alerts and Rollbar Analyze included: $79, $339 and $1,749 monthly.
- **Honeybadger Team:** $26 base includes 50,000 errors. 500,000: $26 + 450,000 × $0.0003 = **$161**. 5 million: $26 + 4,950,000 × $0.0003 = **$1,511**. Annually: base $286 a year ($23.83/month) gives $158.83 and $1,508.83. **Business** is $80/month and $0.0006 per extra notification: $350 at 500,000 and **$3,050** at 5 million.
- **Better Stack:** the free plan includes 100,000 exceptions. 500,000 = 400,000 × $0.00005 = **$20** (EU) or 400,000 × $0.000075 = **$30** (US). 5 million = 4.9 million × $0.00005 = **$245** (EU) or 4.9 million × $0.000075 = **$367.50** (US). Singapore's rate is $0.000175, so 5 million there would be $857.50.
- **New Relic:** no error meter. A team sending 500,000 errors that weigh, say, 2 GB in total is still inside the free 100 GB. The cost only appears when total ingest passes 100 GB — see the logs section.

## What 100 GB of logs a month costs

Logs are where the pricing models diverge most: one vendor includes 100 GB free, another charges per GB ingested plus per million events indexed, and another charges by region.

| Vendor (plan) | Logs included | Cost for **100 GB a month** | Notes |
| --- | --- | --- | --- |
| **New Relic** (Free) | **100 GB ingest** | **$0** | 1 full platform user free; at 200 GB: 100 GB × $0.40 = $40 (original data) or $60 (Data Plus) |
| **Better Stack** (Free + usage, EU) | 3 GB, 3-day retention | **≈ $15** (100 GB × $0.10 ingest + $0.05 retention) | US ≈ $23 (0.15 + 0.08); Singapore ≈ $53 (0.35 + 0.18). The Micro bundle (160 GB each of logs, traces, metrics, 30-day retention) is $120/mo monthly or $100/mo billed yearly in the EU |
| **Sentry** (Team) | 5 GB | **$76.50** (monthly Team $29 + 95 GB × $0.50) | Annual-billed Team: $26 + $47.50 = $73.50. Additional logs are PAYG only; 5 GB of application metrics included too |
| **Datadog** (Log Management) | None | **From $10 ingest** + indexing | Ingest $0.10/GB → $10. Indexing (15-day retention) $1.70 per million events annual-billed ($2.04 monthly). If 100 GB is 100 million events of about 1 KB each: $10 + $170 = **$180** annual-billed, $214 month-to-month, $260 on-demand; 30-day retention indexing is $2.50/$3.00/$3.75 per million → $260/$310/$385. Flex Logs storage is $0.05–$0.075 per million events stored |
| **Honeybadger** (Team) | 100 MB/day Insights (≈ 3 GB/month) | Not published per GB | Higher Insights volumes are configured through the pricing calculator rather than a list per-GB rate |
| **Rollbar** | — | Not a log-volume product | Rollbar prices error occurrences, session replays and AI credits; no per-GB log price on its pricing page |

- **Datadog counts log events, not just gigabytes.** That is why the same 100 GB can cost $180 or $310 depending on how many events it contains and how long you index them. Datadog's own example notes that logs come in all shapes and sizes; use a count query over 24 hours × 30 days to estimate monthly events.
- **Sentry logs are cheap only at small volumes.** 5 GB is included, but at $0.50/GB a 100 GB month adds $47.50 on top of the $29 plan — more than the plan itself.
- **Better Stack's 3 GB free tier has 3-day retention**, so use the usage rates (ingest + retention per GB-month) for a real comparison. The paid bundles include **30-day log retention**.
- **New Relic's 100 GB free is the standout for log-heavy small teams** — but the free tier stops ingesting when the 100 GB is exceeded until you upgrade or the month resets, and it includes only **one full platform user**. A second developer on Standard is $99 a month after the $10 first user.

## Other meters: retention, users, replays and AI

| Vendor | Retention | Users | Session replays | AI features | Other charges |
| --- | --- | --- | --- | --- | --- |
| **Sentry** | Longer look-back on paid plans (Team up to 90 days per pricing trackers) | **Unlimited** on Team and Business (Developer is 1 user) | 50 included; extra from **$0.00375** each (PAYG) | Seer AI debugging: **$5 credit** included on Team/Business, then per cent per action | Spans $0.0000020 each PAYG; attachments $0.3125/GB; uptime $1.00/monitor; cron $0.78/monitor; app metrics $0.50/GB |
| **Datadog** | 3, 7, 15 or 30 days for indexed logs; Flex Logs up to 15 months | Not the error-tracking unit | RUM is a separate product | Watchdog Insights included | Indexing per million events; $0.25/GB outbound log forwarding |
| **Rollbar** | 30 days free, 90 days Essentials, 180 days Advanced | **Unlimited** on every plan | Free includes 1,000 replays; paid add-on from 2,000 replays ($6.40/$8.96) | 4,000 AI credits (Essentials) / 8,000 (Advanced) a month included | Replays 5,000 = $14/$19.60; 50,000 = $125/$175 |
| **Honeybadger** | 15 days free, 90 days Team, 180 days Business | 1 free; **unlimited** on Team/Business | Not a replay product | — | 5 uptime monitors, 1 status page on paid; more via calculator |
| **Better Stack** | 3 days free; **30 days** in bundles; **90 days** for exceptions/replays | Team members free; **Responder licence $34/mo** ($29 annual) for on-call | 5,000 free; extra $0.00225/$0.00150/$0.00525 by region | — | Query boost $0.001/GB scanned; metrics retention $0.75/$0.50/$1.75 per GB-month |
| **New Relic** | At least **8 days** on free; up to **90 days** with Data Plus | 1 full user free; basic users free; core users $49; Standard $10 first + $99 each (max 5); Pro $349 annual / $418.80 monthly | Separate product | AIOps included | Synthetic checks: 500 free, then $0.005 each; EU data centre +$0.05/GB |

## Which one fits

- **Hobby project, side project or early startup (under 100,000 errors, one developer):** **Better Stack Free** includes 100,000 exceptions and 3 GB of logs at $0 — the most generous free error tier here. **Sentry Developer** (5,000 errors), **Rollbar Free** (5,000 occurrences plus 1,000 replays) and **Honeybadger Developer** (5,000 errors, 15 days) are solid for smaller apps.
- **Small SaaS team at 50,000 errors a month:** **Datadog $25 annual / $30 monthly**, **Sentry Team $26 annual / $29 monthly**, **Honeybadger Team $26**, **Rollbar Essentials $29** — all within $4. If you already run APM or RUM with Datadog, Error Tracking is free. If you want unlimited users and 50,000 errors with a simple plan, Sentry Team or Honeybadger Team.
- **High error volume (500,000+):** **Rollbar Essentials** is the cheapest of the per-error ladders ($119 at 500k, $799 at 5M monthly), followed by **Better Stack** ($20–$30 at 500k; $245–$367.50 at 5M) — but Better Stack's error products have 90-day retention and its telemetry is billed separately. **Sentry Team** with annual prepaid volume is $110.50 at 500k and $785.50 at 5M.
- **Log-heavy apps (100 GB+ a month):** **New Relic** gives 100 GB free; beyond that it is $0.40/GB. **Better Stack in Europe** is around $15 for 100 GB (ingest plus one month's retention). **Datadog** is the most expensive way to store 100 GB unless you use Flex Logs, but it has the deepest log analytics and 15-month Flex retention.
- **All-in-one with uptime and status pages:** **Honeybadger Team** ($26) and **Better Stack** (free 10 monitors and 1 status page) bundle errors, uptime and status pages; Sentry includes 1 uptime and 1 cron monitor.
- **On-call paging for a team:** that is a separate Better Stack Responder licence ($34 monthly, $29 annual).

## Pricing quirks to check before you commit

1. **Monthly vs annual billing.** Sentry Team is $29 monthly or $26 annual; Datadog has annual, monthly and on-demand rates that differ by 20–40%; Rollbar's annual billing is roughly two months free.
2. **Data dropped vs billed overage.** Sentry drops data once your reserved volume and PAYG budget are used up. Rollbar stops processing by default. Honeybadger continues to 125%, then stops unless you enable overage billing. Datadog bills on-demand unless you set a budget. Set a budget.
3. **Region matters at Better Stack.** EU rates are roughly a third of US rates and a fifth of Singapore's.
4. **What is "free" with APM/RUM.** Datadog's Error Tracking is free inside APM and RUM — so a standalone error-tracking bill only appears if you send errors outside those products.
5. **Retention is the quiet upsell.** 3-day versus 30-day versus 90-day retention is often the real decision behind a cheaper plan.
6. **Watch the free-tier cut-offs.** New Relic stops ingesting at 100 GB until you upgrade; Better Stack's free logs last 3 days; Sentry's Developer plan allows no extra volume.
7. **Seats.** Sentry, Rollbar and Honeybadger paid plans are unlimited-user plans. Rollbar has unlimited users even on Free; Sentry's free Developer plan is 1 user, and Honeybadger's Free plan is 1 user. New Relic charges per full-platform user after the first. Better Stack charges for responders, not team members.

## Sources

- Sentry, [Pricing](https://sentry.io/pricing/) — Developer free (5,000 errors, 5 GB logs, 5M spans, 50 replays, 1 GB attachments, 1 uptime and 1 cron monitor), Team $29/mo ($26 annual), Business $89/mo ($80 annual), included volumes and per-unit PAYG rates, error tiers, logs $0.50/GB, Seer $5 credit; checked 22 December 2026.
- Sentry, [Pricing & Billing docs](https://docs.sentry.io/pricing/) — last updated 18 December 2026; errors pricing table with Team and Business reserved and PAYG rates by tier; logs, metrics, tracing, replays, attachments, monitoring, Seer credit, billing cycles and PAYG budget behaviour; checked 22 December 2026.
- Datadog, [Pricing](https://www.datadoghq.com/pricing/) and [Datadog Pricing list](https://www.datadoghq.com/pricing/list/) — Error Tracking first 50,000 errors $25 annual / $30 monthly / $36 on-demand, tier rates, free with APM traces and RUM; Log Management ingest $0.10/GB, indexed log events by retention ($1.06/$1.27/$1.70/$2.50 annual; $1.27/$1.52/$2.04/$3.00 monthly; $1.59/$1.91/$2.55/$3.75 on-demand), Flex Logs storage $0.05/$0.06/$0.075 per million events stored, Flex Logs Starter $0.60/$0.72/$0.90, forwarding $0.25/GB; checked 22 December 2026.
- Rollbar, [Pricing](https://rollbar.com/pricing) and [Rollbar Pricing for AI Agents](https://rollbar.com/pricing-for-agents) — Free 5,000 occurrences + 1,000 replays, 30-day retention, unlimited users; Essentials $9–$6,499 at 10k–50M; Advanced $13–$12,049; annual 2 months free; AI credits 4,000/8,000; replay and AI credit add-on prices; overage behaviour; generated from the billing plan catalogue 8 July 2026; checked 22 December 2026.
- Honeybadger, [Plans & Pricing](https://www.honeybadger.io/plans/) — Developer free (5,000 errors, 50 MB/day Insights, 15-day retention, 1 user), Team $26/mo or $286/yr, Business $80/mo or $880/yr, 50,000 errors, 100 MB/day, 5 uptime monitors, 1 status page, 90/180-day retention, overage $0.0003/$0.0006, 125% hard stop; checked 22 December 2026.
- Better Stack, [Pricing](https://betterstack.com/pricing) — Free observability (10 monitors, 100,000 exceptions, 5,000 replays, 3 GB logs/traces/web events 3-day retention, 30 GB metrics); telemetry usage by region (logs/traces ingest US $0.15 / EU $0.10 / SG $0.35 per GB; retention $0.08/$0.05/$0.18 per GB-month; additional exceptions $0.000075/$0.000050/$0.000175; replays $0.00225/$0.00150/$0.00525; query boost $0.001/GB); bundles Nano/Micro/Mega/Tera ($30/$120/$250/$500 monthly EU; $25/$100/$210/$420 yearly; US $45/$180/$375/$750 monthly; $38/$150/$315/$630 yearly); Responder licence $34 monthly; checked 22 December 2026.
- New Relic, [New Relic pricing](https://newrelic.com/info/pricing) — last updated 21 December 2026; Free 100 GB ingest, one full platform user, unlimited basic users, at least 8 days retention, 500 synthetic checks; Standard $10 first full user + $99 additional (max 5); Pro $349 annual commitment or $418.80 monthly; core users $49; basic users $0; original data $0.40/GB, Data Plus $0.60/GB, EU +$0.05/GB; synthetic checks $0.005; ingest stops beyond 100 GB on Free; checked 22 December 2026.
- Our own guides: [Transactional email pricing in December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [Uptime, SSL and cron monitoring in December 2026](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/), [Privacy-friendly web analytics pricing in December 2026](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/), [LLM observability pricing](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/).
