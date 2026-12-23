---
title: "ELT and data pipeline pricing in December 2026: Fivetran's first million MAR costs $495, Airbyte charges $20 + $5 a credit, Stitch starts at $100 for 5 million rows and Hevo at $299 — what 10 million rows a month really costs"
description: "Fivetran bills each connection on its own Monthly Active Rows curve: the first million MAR cost $495 plus a $5 base, falling to $58 a million at 4M–16M and $19.70 at 16M–64M, so a single 10M-MAR connection is $1,358 a month on Standard. Airbyte Cloud Standard is $20 a month with 5 credits and $5 for each extra credit (6 credits per million API rows, 4 per GB of database data), so 10M API rows is $295 — or $289 on Plus. Stitch's slider puts 10M rows at $180 and 100M at $750. Hevo Starter is $299 for 5M events and Professional $849 for 20M. Here are the rate tables, the 2026 rule changes (deletes and history mode now count), and the 1M, 5M, 10M and 100M comparisons."
slug: etl-data-pipeline-pricing-december-2026-fivetran-airbyte-stitch-hevo-dbt
date: 2026-12-24
tags: ELT, ETL, data pipelines, Fivetran, Airbyte, Stitch, Hevo, dbt, pricing, December 2026
---

**Data pipelines are billed by the row, the gigabyte or the credit — and the three meters are not comparable without doing the arithmetic.** On each vendor's own December 2026 price list:

- **Fivetran** charges a **$5 base plus $495 per million monthly active rows (MAR)** for the first million on a Standard connection, $170 a million from 1M to 4M, $58 from 4M to 16M, $19.70 from 16M to 64M, $6.72 from 64M to 250M and $2.29 above that. One connection moving **10M MAR costs $1,358 a month** on list prices.
- **Airbyte Cloud** Standard is **$20 a month with 5 credits**, then **$5 per extra credit**. Credits are charged at **6 per million API rows** and **4 per GB** of database or file data, so **10M API rows is $295** on Standard or **$289** on the 40-credit Plus package — and 10 GB from a database is **$195** on Standard or **$189** on Plus.
- **Stitch** Standard is a row-tier subscription: the pricing page starts at **$100 a month for 5 million rows** and the slider runs to 300 million rows; the brackets read in December 2026 put **10M at $180** and **100M at $750**. Advanced is **$1,500 a month billed annually** for 100M rows and Premium **$3,000 a month billed annually** for 1 billion.
- **Hevo** Starter is **$299 a month for 5 million events** ($265 a month billed annually) and Professional **$849 a month for 20 million events** ($750 annually).
- **dbt Cloud** is not an ingestion tool but the transformation layer most of these feed: Developer is free (one seat, 3,000 models a month) and Starter **$100 per user a month** (five seats, 15,000 models a month).

Everything below was checked on **24 December 2026** against Fivetran's pricing page, its Service Consumption Table V.11 (effective 1 November 2026), its usage-based pricing documentation and its 2026 pricing-update notice; Airbyte's pricing page, credit documentation and cloud release notes (21 September 2026 pricing change); Stitch's pricing page; Hevo's pipeline pricing, consumption pricing and documentation pages; and dbt Labs' pricing page.

## The headline problem: every vendor counts something different

| Vendor | Billing unit | What counts | Free allowance | Entry price |
| --- | --- | --- | --- | --- |
| **Fivetran** | Monthly Active Rows (MAR) per connection | Inserts, updates **and deletes** (deletes and history-mode repeated updates count from 1 January 2026); each connection counted separately | Free plan: 500,000 MAR connections, 3,500 activation MAR, 5,000 model runs | $5 base + $495/M for the first million MAR |
| **Airbyte Cloud** | Credits | 6 credits per million API/custom rows; 4 credits per GB for databases and files | 14-day trial with 400 credits (about 100 GB); self-hosted Airbyte Core free | $20/month with 5 credits, $5 per extra credit |
| **Stitch** | Rows per month | Rows replicated; source types counted once each | 14-day trial with unlimited rows | $100/month for 5M rows |
| **Hevo** | Events | Each record inserted, updated or deleted at the destination | Free plan: 1M events/month with limited connectors | $299/month for 5M events |
| **dbt Cloud** | Seats and successful models | Models built per month (3,000 / 15,000 / 100,000 by plan) | Developer plan free: 1 seat, 3,000 models, 1 project | $100 per user/month |

## Fivetran: the $495 first million, and the 2026 changes that raise bills

Fivetran's **Service Consumption Table (V.11, effective 1 November 2026)** sets a separate cost curve for every connection. The Standard plan list prices for connections:

| MAR band on one connection | Base spend per month at band start | Incremental price per million MAR | Monthly cost at the top of the band |
| --- | --- | --- | --- |
| 0 to 1M | $5.00 | **$495.00** | **$500.00** at 1M |
| 1M to 4M | $500.00 | **$170.00** | $1,010.00 at 4M |
| 4M to 16M | $1,010.00 | **$58.00** | $1,706.00 at 16M |
| 16M to 64M | $1,706.00 | **$19.70** | $2,651.60 at 64M |
| 64M to 250M | $2,651.60 | **$6.72** | $3,901.52 at 250M |
| 250M to 1,000M | $3,901.52 | **$2.29** | $5,619.02 at 1,000M |
| Above 1,000M | $5,619.02 | **$1.18** | — |

The formula Fivetran prints is: **base spend + (actual MAR − threshold) × incremental price per million**.

### Worked Fivetran Standard connection costs

| MAR per month (one connection) | Calculation | Monthly list cost |
| --- | --- | --- |
| 1M | $5 + 1M × $495/M | **$500.00** |
| 5M | $500 + 4M × $170/M | **$1,180.00** |
| 10M | $1,010 + 6M × $58/M | **$1,358.00** |
| 20M | $1,706 + 4M × $19.70/M | **$1,784.80** |
| 50M | $1,706 + 34M × $19.70/M | **$2,375.80** |
| 100M | $2,651.60 + 36M × $6.72/M | **$2,893.52** |
| 500M | $3,901.52 + 250M × $2.29/M | **$4,474.02** |
| 1,000M | $3,901.52 + 750M × $2.29/M | **$5,619.02** |

Fivetran's own pricing page gives median monthly list prices for a company with 1–200 employees on Standard, which show what small connections really cost:

| Example connection | Median MAR | Median monthly list price |
| --- | --- | --- |
| Google Analytics 4 | 21,993 | **$15.88** |
| Facebook Ads | 34,479 | **$22.06** |
| Google Ads | 88,240 | **$48.67** |
| Marketo | 847,574 | **$424.54** |

Those four together show as **$511.15** a month. Four small SaaS connections at under 1M MAR each are billed separately — there is no combining MAR across connections to reach a lower rate.

### The 2026 rules that matter

- **Per-connection curves:** since March 2025 MAR has been priced per connection, not on one account-wide curve.
- **Minimum charge:** from **1 January 2026**, every Standard connection generating 1 MAR to 1M MAR carries a **$5 base charge** (Free plan excluded; no charge for zero-MAR connections).
- **Deletes count:** from **1 January 2026**, inserts, updates **and deletes** count toward paid MAR.
- **History mode counts repeated updates:** a row updated three times in one month in history mode counts three times; with soft-delete or live sync mode, repeated updates do not count.
- **Free MAR:** initial syncs, re-syncs, connection trials, preview connectors and Free-plan usage do not count. Every new connection has a **14-day free trial**.
- **Contracts:** annual contracts save "up to 22%" and cover connections, transformations and activations in one contract; Enterprise License Agreements are a fixed annual price with no consumption limit.
- **List rates depend on the plan:** Enterprise and Business Critical have their own (higher) tables — for example the first million MAR is $661.67 on Enterprise and $1,061.67 on Business Critical instead of $495.

### Transformations and activations on Fivetran

| Add-on | Pricing |
| --- | --- |
| Transformations (monthly model runs) | 0–5,000 free; 5,001–30,000 **$0.01** each; 30,001–100,000 **$0.007**; above 100,000 **$0.002** |
| Example: 120,000 model runs | 25,000 × $0.01 + 70,000 × $0.007 + 20,000 × $0.002 = **$780** |
| Activations (reverse ETL, Standard) | 0.01M–0.1M MAR: $199.25 base + $1,497.11/M; 0.1M–1M: $333.99 + $255.36/M; 1M–16M: $563.81 + $166.62/M |
| Official activation example: 1.5M MAR | $563.81 + 0.5M × $166.62 = **$647.12** |
| Activations pricing page examples | Snowflake → Salesforce at 12,007 MAR: **$202.25**; Snowflake → HubSpot at 9,934 MAR: **$197.96** (total $400.21) |

## Airbyte: $20 + $5 a credit since September 2026

Airbyte changed its self-serve pricing on **21 September 2026** (announced 15 September):

- **Standard:** base price rose from $10 to **$20 a month**, included credits from 4 to **5**, and extra credits from $2.50 to **$5.00**. Hourly syncs, single sign-on no longer included on Standard.
- **Plus:** credit packages with 15-minute syncs, SSO, two workspaces, field renaming and a 24-hour support SLA:

| Plus package | Price per month | Effective per credit | Overage per credit |
| --- | --- | --- | --- |
| 40 credits | **$189** | $4.75 | $5.00 |
| 100 credits | **$449** | $4.50 | $5.00 |
| 250 credits | **$999** | $4.00 | $4.50 |
| 500 credits | **$1,799** | $3.60 | $4.15 |
| 1,000 credits | **$3,199** | $3.20 | $3.75 |
| 2,000 credits | **$4,999** | $2.50 | $2.50 |

Unused credits roll over for **3 months**. **Pro** and **Enterprise Flex** are capacity-based on "Data Workers" and quoted by sales (5-minute syncs, RBAC, hybrid deployment). **Airbyte Core** is free to self-host under the Elastic License 2.0.

### How Airbyte counts credits

| Source type | Billed on | Credits |
| --- | --- | --- |
| APIs | Rows | **6 credits per million rows** |
| Custom sources | Rows | **6 credits per million rows** |
| Databases | GB | **4 credits per GB** |
| Files | GB | **4 credits per GB** |

For APIs, most syncs are incremental, so the row count is typically rows added, edited or deleted; a full-refresh sync charges every row. For databases, Airbyte measures the serialized volume in transit, which can be larger than the compressed size on disk. If you run out of credits, syncs continue and you are billed in arrears; at **$10,000** of credit usage in a billing period Airbyte charges your card automatically.

### Worked Airbyte costs

| Monthly usage | Credits | Standard ($20 + $5/extra) | Plus |
| --- | --- | --- | --- |
| 1M API rows | 6 | **$25** | — |
| 10M API rows | 60 | **$295** | 40-credit $189 + 20 × $5 = **$289**; 100-credit $449 covers |
| 100M API rows | 600 | **$2,995** | 500-credit $1,799 + 100 × $4.15 = **$2,214**; 1,000-credit $3,199 covers |
| 1 GB database | 4 | **$20** (inside the 5 included) | — |
| 10 GB database | 40 | **$195** | **$189** (40-credit package) |
| 100 GB database | 400 | **$1,995** | 250-credit $999 + 150 × $4.50 = **$1,674** |

Where the two cross: Airbyte's own FAQ says that at **40 credits a month** Plus is typically cheaper than Standard. On the 2026 rates, 40 credits on Standard costs $20 + 35 × $5 = **$195**, against $189 for the Plus 40-credit package.

## Stitch: fixed row brackets

Stitch (part of Qlik, with a Talend copyright on the pricing page) keeps a tiered monthly subscription rather than a per-credit meter. The pricing page asks you to choose rows per month from **5 to 300 million** on a slider:

| Monthly rows | Standard price | Notes |
| --- | --- | --- |
| 5M | **$100** | 1 destination, 10 Standard sources, 5 users, 7-day historical sync and log retention |
| 10M | **$180** | Same limits |
| 25M | **$350** | Same limits |
| 50M | **$500** | Same limits |
| 100M | **$750** | Same limits |
| 200M | **$1,000** | Same limits |
| 300M | **$1,250** | Same limits |
| Advanced | **$1,500/month** billed annually | 100M rows, 3 destinations, unlimited Enterprise sources and users, 60-day log retention |
| Premium | **$3,000/month** billed annually | 1 billion rows, 5 destinations, unlimited sources and users |

The bracket prices above are the slider values as read on **22 December 2026** by Windsor.ai's comparison (Stitch's own page renders the slider prices in JavaScript; the page text itself shows only "Starts at $100" and the row options). Stitch is **US pricing only**; international customers are told to contact Stitch. Billing is monthly or annual on Standard (annual shown as two months free); Advanced and Premium are billed annually only. There is a 14-day free trial with unlimited rows, and each new integration gets a **7-day grace period** where its historical load does not count toward the row limit. A source type is counted once — five Google Analytics connections count as one source.

## Hevo: $299 for 5M events, $849 for 20M — with two price lists

Hevo's pipeline pricing page lists:

| Plan | Price (monthly) | Price (annual) | Included events | Notes |
| --- | --- | --- | --- | --- |
| Free | $0 | — | **1M events/month** | Limited connectors, up to 5 users, 50 free sources, 1-hour scheduling |
| Starter | **$299** | **$265/month** (12% off) | **5M events** (slider up to 50M) | Up to 10 users, 400+ connectors, dbt integration, 1-hour scheduling |
| Professional | **$849** | **$750/month** | **20M events** (slider up to 100M) | Unlimited users, Hevo APIs, reverse SSH |
| Business Critical | custom | custom | custom | RBAC, SSO, multiple workspaces, VPC peering |
| Enterprise | custom | fixed annual price per pipeline | unlimited volume per pipeline | Streaming pipelines, RBAC, SSO |

**A discrepancy on Hevo's own site:** the pipeline page prices Professional at **$849 a month for 20M events**, while Hevo's consumption-based pricing page shows Professional at **$1.50 per credit, "starts at $549/month"** and Starter at $1 a credit. The pipeline page is the one that matches Hevo's November 2026 pricing announcement (Starter from $265/$299, Professional from $750/$849). Ask for a written quote before committing.

Hevo counts **events**: each record inserted, updated or deleted at the destination is one event. Going over the quota is billed as on-demand usage; pipelines keep running during a grace period and then park events in a replay queue rather than stopping outright.

## dbt Cloud: the transformation layer

| Plan | Price | Seats | Models per month | Projects |
| --- | --- | --- | --- | --- |
| Developer | **Free** | 1 | 3,000 | 1 |
| Starter | **$100 per user/month** | 5 developer seats | 15,000 | 1 |
| Enterprise | Custom | Custom | 100,000 | 30 |
| Enterprise+ | Custom | Custom | 100,000 | Unlimited |

Add-ons are pay-as-you-go: **dbt State** is **$0.094 per daily active target table (DATT)** (30-day free trial), and **dbt Wizard** uses per-token model pricing with a $100 credit for a 30-day trial. dbt Cloud does not move data — it builds and tests the SQL models that run inside your warehouse, so its bill sits on top of one of the ingestion tools above.

## What 10 million rows a month costs across the five

| Vendor and plan | Meter at 10M | Monthly list cost |
| --- | --- | --- |
| **Fivetran Standard** (one connection) | 10M MAR | **$1,358.00** |
| **Airbyte Standard** (API source) | 60 credits | **$295.00** |
| **Airbyte Plus** (40-credit package + 20 overage credits) | 60 credits | **$289.00** |
| **Airbyte Standard** (database: 10 GB) | 40 credits | **$195.00** |
| **Stitch Standard** | 10M-row bracket | **$180.00** |
| **Hevo Starter / Professional** | 5M events $299; 20M events $849 | 10M is between the published brackets — ask for the slider quote |
| **dbt Cloud Starter** | Transformations only | **$100 per user/month** ($500 for five seats) |

## What 100 million rows a month costs

| Vendor and plan | Meter at 100M | Monthly list cost |
| --- | --- | --- |
| **Fivetran Standard** (one connection) | 100M MAR | **$2,893.52** |
| **Airbyte Standard** (API source) | 600 credits | **$2,995.00** |
| **Airbyte Plus** (500 credits + 100 overage at $4.15) | 600 credits | **$2,214.00** |
| **Stitch Standard** | 100M-row bracket | **$750.00** |
| **Hevo Professional** | Slider up to 100M from $849 (20M) | not published at 100M — quote needed |
| **dbt Cloud Enterprise** | Custom | Custom |

## How the models behave at different volumes

- **Under 1M MAR (Fivetran) / a few million rows:** Fivetran's first-million price of $495 makes small connections expensive relative to the others; Hevo's Free plan covers 1M events and Airbyte's 5 included credits cover about 833,000 API rows a month (5 ÷ 6 million). Stitch has no tier below 5M rows at $100.
- **1M to 10M:** Stitch's flat brackets ($100 at 5M, $180 at 10M) are the lowest published figures in this comparison; Airbyte's credit pricing is next ($195–$295 at 10M). Fivetran reaches $1,358 at 10M on one connection.
- **10M to 100M:** Fivetran's curve drops sharply (from $495/M at the first million to $58/M at 4M and $19.70/M at 16M), so its price gap narrows as volume grows: $2,893.52 at 100M against Stitch $750 and Airbyte Plus $2,214 for 100M API rows.
- **Above 100M:** Fivetran's 64M+ rate of $6.72/M and 250M+ rate of $2.29/M pull its price down to $4,474 at 500M and $5,619 at 1 billion. Airbyte's Plus packages drop to $2.50 per credit at 2,000 credits ($4,999). Both offer enterprise contracts; Hevo's fixed price per pipeline and Fivetran's Enterprise License Agreements remove volume risk.
- **Number of connections matters more than total rows on Fivetran:** each connection has its own curve and its own $5 base, so ten small connectors each at 100,000 MAR cost 10 × ($5 + 0.1 × $495) = **$545**, not $500-ish on one combined curve.
- **Deletes and history mode:** a high-churn table that deletes and re-inserts rows costs more on Fivetran from January 2026. Soft-delete or live sync mode avoids charging repeated updates.

## Practical checklist before you choose

1. **Write down your unit:** rows per month from APIs, GB per month from databases, or events at the destination. Fivetran MAR is per-connection and counts deletes; Stitch and Hevo count rows or events; Airbyte separates rows (APIs) from GB (databases).
2. **Check sync frequency.** Standard plans on Fivetran and Airbyte are 15-minute and 60-minute respectively; Airbyte Plus adds 15-minute syncs, Airbyte Pro 5 minutes, Fivetran Enterprise 1 minute.
3. **Ask about the free allowance.** Fivetran Free (500,000 MAR connections, 3,500 activation MAR, 5,000 model runs), Hevo Free (1M events, limited connectors), Airbyte's 14-day/400-credit trial and self-hosted Airbyte Core, Stitch's 14-day unlimited trial, dbt Developer free.
4. **Get the annual discount in writing.** Fivetran says up to 22%; Hevo 12% on Starter/Professional; Stitch Standard annual is shown as two months free.
5. **Watch for add-ons.** Transformations on Fivetran cost extra after 5,000 model runs; reverse ETL activations have their own, much higher curve; dbt State and dbt Wizard are metered add-ons.
6. **Check the warehouse bill too.** These prices cover the pipeline only — the destination warehouse is billed separately. For the rest of the stack see our guides to [cloud storage pricing](/blog/cloud-storage-pricing-december-2026-google-one-icloud-onedrive-dropbox/), [VPS and cloud hosting pricing](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [PaaS hosting pricing](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [vector database cost](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [web scraping API cost](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/), [LLM API pricing](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/) and [transactional email pricing](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/).

## Sources

- Fivetran, [Pricing](https://www.fivetran.com/pricing) — Free plan (500,000 MAR connections, 3,500 activation MAR, 5,000 model runs), Standard/Enterprise/Business Critical features, $5 base charge for standard connections between 1 MAR and 1M MAR, median monthly list price examples (GA4 $15.88, Facebook Ads $22.06, Google Ads $48.67, Marketo $424.54; total $511.15), activation examples ($202.25 and $197.96), annual contract "save up to 22%", transformation rates; checked 24 December 2026.
- Fivetran, [Service Consumption Table V.11](https://www.fivetran.com/legal/service-consumption-table) (effective 1 November 2026) — connection MAR rate tables for Standard, Enterprise and Business Critical, formula base spend + (actual MAR − threshold) × incremental spend, activation rates and official $647.12 example, transformation rate table and $780 example; checked 24 December 2026.
- Fivetran, [Usage-Based Pricing](https://fivetran.com/docs/usage-based-pricing) — MAR definition, $5 base charge, free MAR (initial syncs, re-syncs, preview connectors), connection trial 14 days; checked 24 December 2026.
- Fivetran, [2026 Pricing Updates](https://fivetran.com/docs/core-concepts/usage-based-pricing/pricing-updates/2026-pricing-updates) — 1 January 2026 minimum charge, deletes count toward paid MAR, history mode repeated updates billed, activation launch February 2026; checked 24 December 2026.
- Airbyte, [Pricing](https://airbyte.com/pricing) — Standard from $20/month with 5 credits, extra credits $5, Plus from $189/month, Pro and Enterprise Flex capacity-based, Airbyte Core free self-hosted (Elastic License 2.0), 14-day trial 400 credits (~100 GB), sync frequency by plan, 40-credit break-even FAQ; checked 24 December 2026.
- Airbyte Docs, [Manage billing and credits](https://docs.airbyte.com/platform/cloud/managing-airbyte-cloud/manage-credits) — credit metering (APIs 6 credits/million rows, databases 4 credits/GB, files 4 credits/GB, custom sources 6 credits/million rows), out-of-credit arrears, $10,000 auto-charge threshold; checked 24 December 2026.
- Airbyte Docs, [Airbyte Cloud release notes](https://docs.airbyte.com/release_notes/cloud) (15 and 21–25 September 2026) — Standard base $10 → $20, included credits 4 → 5, extra credits $2.50 → $5.00, Plus tiers 40 credits $189 to 2,000 credits $4,999 with overage rates, credit rollover 3 months; checked 24 December 2026.
- Stitch, [Pricing](https://www.stitchdata.com/pricing/) — Standard starts at $100, rows/month slider 5–300 million, 1 destination, 10 Standard sources, 5 users, 7-day historical sync, Advanced $1,500 and Premium $3,000 monthly billed annually with 100M/1B rows, US pricing only, 14-day trial, 7-day grace period per new integration; checked 24 December 2026.
- Windsor.ai, [Stitch Alternatives (2026)](https://windsor.ai/stitch-alternatives/) (last updated 22 December 2026) — Standard slider brackets $100 (5M), $180 (10M), $350 (25M), $500 (50M), $750 (100M), $1,000 (200M), $1,250 (300M), annual two months free, source types counted once; checked 24 December 2026.
- Hevo, [Pipeline pricing](https://hevodata.com/pricing/pipeline/) — Starter $299 monthly / $265 annual for 5M events, Professional $849 monthly / $750 annual for 20M events, Enterprise fixed price; checked 24 December 2026.
- Hevo, [Consumption pricing](https://hevodata.com/pricing/consumption/) — Free plan 1M events, Starter $1/credit from $299/month, Professional $1.50/credit "starts at $549/month", Business Critical $2/credit, capacity commitments; checked 24 December 2026.
- Hevo Docs, [Pricing Plans](https://docs.hevodata.com/account-management/billing/pricing-plans/) (updated 4 December 2026) — Free 1M events, Starter up to 50M, Professional up to 100M, event definition, on-demand excess, 14-day trial; checked 24 December 2026.
- Hevo, [Introducing Hevo's New Pricing](https://hevodata.com/learn/hevo-introducing-fixed-pricing/) (26 November 2026) — Starter from $265/month billed annually ($299 monthly), Professional from $750/month ($849 monthly), Enterprise fixed price per pipeline; checked 24 December 2026.
- dbt Labs, [dbt pricing](https://www.getdbt.com/pricing) — Developer free (1 seat, 3,000 models, 1 project), Starter $100 per user/month (5 seats, 15,000 models, 5,000 queried metrics), Enterprise and Enterprise+, dbt State $0.094/DATT, dbt Wizard $100 credit for 30-day trial; checked 24 December 2026.
