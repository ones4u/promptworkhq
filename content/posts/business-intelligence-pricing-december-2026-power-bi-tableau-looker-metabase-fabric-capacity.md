---
title: "Business intelligence pricing in December 2026: Power BI Pro $14, Tableau Standard $15, Metabase $90 a month for 5 users, Looker by quote — what a 5-person and 20-person dashboard team pays"
description: "Microsoft Power BI Pro costs $14 per user a month (paid yearly) and Premium Per User $24; Tableau Cloud Standard starts at $15 a user a month and Enterprise $35, with no monthly plans; Metabase is free self-hosted, $90 a month annual for 5 users on Starter and $517.50 for 10 on Pro; Google Looker quotes every platform edition through sales and bills AI tokens from 1 February 2027. Worked 5-user and 20-user bills, the Fabric F64 capacity crossover and the licensing catches, checked 27 December 2026."
slug: business-intelligence-pricing-december-2026-power-bi-tableau-looker-metabase-fabric-capacity
date: 2026-12-27
tags: business intelligence, Power BI, Tableau, Looker, Metabase, Microsoft Fabric, pricing, December 2026
---

**Business intelligence pricing splits into three shapes.** **Microsoft Power BI** sells a per-user licence ($14 for Pro, $24 for Premium Per User, both paid yearly) and an enterprise capacity option (Microsoft Fabric). **Tableau** now sells two flat per-user plans — Standard from $15 and Enterprise from $35 a user a month, billed annually only — plus Tableau Next at $40. **Metabase** charges a platform fee with a block of users included ($90 a month annual for 5 users on Starter, $517.50 for 10 on Pro), and its open-source edition is free for unlimited users if you host it yourself. **Google Looker** publishes no platform list price at all: Standard, Enterprise and Embed all say "call sales", and from 1 February 2027 its conversational analytics adds token billing on top.

For a **5-person team**, the cheapest hosted list prices are Metabase Starter (**$90 a month**), Power BI Pro (**$70**) and Tableau Standard (**$75**); for **20 people**, Power BI Pro is $280, Tableau Standard $300, and Metabase Starter $180 (Pro $637.50).

Every price below was read from the vendor's own pricing page on **27 December 2026** (checked 2026-12-27). All amounts are USD as published unless stated; worked totals are our own arithmetic.

## The entry plans side by side

| Platform | Free option | Entry paid plan | Higher plan | Enterprise / capacity |
| --- | --- | --- | --- | --- |
| **Microsoft Power BI** | Free account (create reports; upgrade to share) | **Pro $14.00 per user/month**, paid yearly | **Premium Per User $24.00 per user/month**, paid yearly | Power BI Embedded (variable); Fabric capacity (see below) |
| **Tableau** | Tableau Desktop Free Edition (local analysis of Excel, CSV, databases; no sharing) | **Standard $15 per user/month** billed annually (€15, £12) | **Enterprise $35 per user/month** (€35, £28); **Tableau Next $40** (€40, £32) | Cloud+ and Server+ by quote; capacity-based Viewer blocks via sales |
| **Metabase** | Open Source: free, unlimited users, self-hosted | **Starter $100/month or $90/month annual** ($1,080/year), first 5 users, then $6/user/month ($65/user/year) | **Pro $575/month or $517.50/month annual** ($6,210/year), first 10 users, then $12/user/month ($130/user/year) | Enterprise from **$20,000/year** |
| **Google Looker** (Looker Google Cloud core) | — | **Standard: call sales** | **Enterprise: call sales** | **Embed: call sales** |

What each paid tier includes, from the pages:

- **Power BI Pro** — publish and share reports and apps; included in Microsoft 365 E5 and Office 365 E5; 1 GB model size limit per licence, 8 dataset refreshes a day, 10 GB native storage per licence. **Premium Per User** adds 100 GB model size, 48 refreshes a day, 100 TB storage and the other enterprise features.
- **Tableau Standard** includes Tableau Desktop, Prep Builder, Data Apps and Tableau Pulse; **Enterprise** adds advanced management and data management, 10 sites and eLearning. Tableau says **all products require an annual contract, billed annually — there are no monthly plans**.
- **Metabase Starter** adds 2FA, 3-day email/Slack support and unlimited questions and dashboards; **Pro** adds row- and column-level permissions, SSO and IP allowlists, caching, usage analytics, multi-tenant embedding, whitelabel and data apps (beta). Metabase says **everyone who signs in counts as a user, including signed-in embed viewers**; guest embeds do not count.
- **Looker** platform editions each include **one production instance, 10 Standard Users and 2 Developer Users**, and differ in API and query allowances (Standard up to 1,000 query-based API calls a month; Enterprise up to 100,000; Embed up to 500,000). User licences come in three types: Developer, Standard and Viewer. All three platform prices are "call sales" on the page we read.

## Worked bills: 5 users and 20 users

| Plan | 5 users, per month | 5 users, per year | 20 users, per month | 20 users, per year |
| --- | --- | --- | --- | --- |
| Power BI Pro ($14 × users) | **$70** | $840 | **$280** | $3,360 |
| Power BI Premium Per User ($24 × users) | **$120** | $1,440 | **$480** | $5,760 |
| Tableau Standard ($15 × users) | **$75** | $900 | **$300** | $3,600 |
| Tableau Enterprise ($35 × users) | **$175** | $2,100 | **$700** | $8,400 |
| Tableau Next ($40 × users) | **$200** | $2,400 | **$800** | $9,600 |
| Metabase Starter (annual: $90 + $6 per extra user) | **$90** (5 included) | $1,080 | **$180** ($90 + 15 × $6) | $2,160 |
| Metabase Pro (annual: $517.50 + $12 per extra user) | **$517.50** (10 included) | $6,210 | **$637.50** ($517.50 + 10 × $12) | $7,650 |
| Looker | quote | quote | quote | quote |

Notes on the arithmetic:

- **Power BI at 20 users on Pro vs Premium Per User:** Pro is $280 a month; PPU is $480 and mainly buys bigger models (100 GB vs 1 GB) and 48 refreshes a day. If a Microsoft 365 E5 user already has Pro included, stepping up to Premium Per User is sold as a **$14 per user/month** add-on (paid yearly).
- **Metabase is the cheapest hosted list price at both sizes** — $90 for 5 users and $180 for 20 — because Starter includes 5 users and charges $6 for each extra, against $12 on Pro. Paying monthly instead of annually costs 10% more: $100 and $575 a month.
- **Tableau Standard is $1 a month more than Power BI Pro** at list price ($15 vs $14), and Tableau has no monthly contract, so the commitment is the full year up front.

## Microsoft Fabric: when capacity replaces per-user licences

Power BI's enterprise route is Fabric capacity (F SKUs), bought as a reservation or pay-as-you-go. The Azure Fabric pricing page showed "$-" placeholders until a region is chosen; Microsoft's own Fabric blog gives pay-as-you-go at **$0.18 per capacity unit-hour** in a typical US region, and third-party trackers applying that rate for East US 2 (November 2026) list:

| SKU | Capacity units | Pay-as-you-go per month (730 h) | 1-year reservation per month | Viewers need a Pro licence? |
| --- | --- | --- | --- | --- |
| F2 | 2 | $262.80 | $156.33 | Yes |
| F16 | 16 | $2,102.40 | $1,250.67 | Yes |
| F32 | 32 | $4,204.80 | $2,501.33 | Yes |
| **F64** | 64 | **$8,409.60** | **$5,002.67** | **No** — F64 and above |
| F128 | 128 | $16,819.20 | $10,005.33 | No |
| F256 | 256 | $33,638.40 | $20,010.67 | No |

The crossover with per-user Power BI Pro licences (our arithmetic):

- At the **reserved** F64 price of $5,002.67 a month, you would have to buy **358 Pro licences** ($14 each) to spend the same money — about 357 viewers break even.
- At **pay-as-you-go** ($8,409.60 a month), the break-even is **601 Pro licences**.
- Microsoft notes that a 1-year reservation saves about 40.5% against pay-as-you-go, and that Pro is still required for anyone publishing content to Fabric.

**Licensing catch:** the Power BI pricing page's feature table labels non-Pro consumption "App Owns Data scenario only", while capacity guides (and Eon's December 2026 summary) treat F64 and above as removing the Pro requirement for ordinary viewers. Microsoft's footnote says the no-licence consumption "applies to Fabric SKUs F64 and above, and Power BI Premium per capacity SKUs P1 and above. Available through Power BI Embedded in the App Owns Data model only." Confirm your viewer scenario with Microsoft before budgeting.

## Looker: quote-only platform, token-billed AI

Looker's page lists no dollar figure for any platform edition — Standard, Enterprise and Embed all say "Call sales", with annual commitments in one-, two- and three-year terms. What it does publish is the conversational-analytics token allowance, which turns on **1 February 2027** after a promotional period with no allocation limits that runs through **31 January 2027**:

| User type | Included input tokens per month | Included output tokens per month |
| --- | --- | --- |
| Internal named user (Viewer, Standard, Developer) | 1,000,000 | 20,000 |
| Embed user (signed embed / Powered by Looker) | 250,000 | 5,000 |

- Production instances get a minimum pool of **60M input and 1.2M output tokens** a month; non-production instances 40M input and 800K output.
- Overage from 1 February 2027: **$3.00 per 1M input tokens** and **$20.00 per 1M output tokens**.
- Unused tokens do not roll over.

A 10-person Looker team (the platform's included 10 Standard Users) receives at least 60M input tokens a month — the instance minimum — before any overage.

## Notes and discrepancies

- **Tableau's page has moved to two flat plans.** In December 2026 the pricing page shows **Standard $15** and **Enterprise $35** a user a month (plus Tableau Next $40), while the FAQ still describes the **Creator, Explorer and Viewer** licence types and says Creator, Explorer and Viewer licences are available for additional users on capacity contracts. Older third-party comparisons quoting $15 Viewer / $42 Explorer / $75 Creator no longer match the page.
- **Regional prices.** Tableau also lists €15 / £12 (Standard), €35 / £28 (Enterprise) and €40 / £32 (Next); these are not direct currency conversions of the USD figures.
- **Power BI's own disclaimer.** Microsoft says the prices "are for marketing purposes only and may not be reflective of actual list price due to currency, country, and regional variant factors".
- **Fabric rates are region-specific.** $0.18 per CU-hour applies in East US 2 (and matches US West 2 in Microsoft's 2023 blog); West Europe is reported at about $0.22, roughly 22% more. Monthly figures assume 730 hours. The Azure pricing page we read showed no numbers without a selected region.
- **Looker changed pricing display.** The Looker pricing page now reads "Call sales" for all three platform editions, so there is no published list price to compare with Power BI or Tableau; the data-token prices ($3 / $20 per 1M) are the only dollar figures on the page.
- **Metabase's user count includes embed viewers who sign in.** Guest embeds (with the "Powered by Metabase" badge) do not count. Enterprise starts at $20,000 a year; embedding features start from $575 a month on Pro.
- **Metabase usage add-ons.** AI is $3.75 per 1M tokens if you use Metabase's service (1M included; most users bring their own key); transforms are $0.01 a run after 1,000 included (advanced transforms $0.02); storage is $2 per 1M rows after 1M free.

## Sources

- Microsoft, [Power BI pricing](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing) — Free, Pro $14.00 user/month paid yearly, Premium Per User $24.00, E5 inclusion, $14 add-on, 1 GB vs 100 GB models, Fabric capacity notes and footnotes; checked 2026-12-27.
- Microsoft Fabric Community, [Announcing Microsoft Fabric capacities are available for purchase](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/announcing-microsoft-fabric-capacities-are-available-for-purchase/5172353) — $0.18 per CU-hour, F2 $262.80 to F64 $8,409.60 monthly table; checked 2026-12-27.
- Eon, [Microsoft Fabric Pricing: Capacity Price List + Costs](https://www.eon.io/blog/microsoft-fabric-pricing) (13 November 2026) — East US 2 rates, 1-year reservation column (F64 $5,002.67), region differences, about 300 viewers at F64; checked 2026-12-27.
- Microsoft Azure, [Microsoft Fabric pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) — F-SKU capacity table (values shown as "$-" without a region); checked 2026-12-27.
- Tableau, [Pricing](https://www.tableau.com/pricing) — Standard $15 / Enterprise $35 / Tableau Next $40 (USD, EUR, GBP, AUD, JPY, SEK), annual-only contracts, Tableau Desktop Free Edition, Creator/Explorer/Viewer FAQ; checked 2026-12-27.
- Metabase, [Pricing](https://www.metabase.com/pricing) — Open Source free, Starter $100/$90 monthly/annual, Pro $575/$517.50, Enterprise from $20,000/year, user rules, AI/transforms/storage add-ons; checked 2026-12-27.
- Google Cloud, [Looker pricing](https://cloud.google.com/looker/pricing) — platform editions "Call sales", 10 Standard + 2 Developer users included, API allowances, data-token allowances and $3 / $20 per 1M overage from 1 February 2027; checked 2026-12-27.

## Related guides

More data and analytics tool pricing: [Internal tool builder pricing December 2026](/blog/internal-tool-builder-pricing-december-2026-retool-appsmith-tooljet-metabase-baserow/), [Product analytics pricing December 2026](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [ETL and data pipeline pricing December 2026](/blog/etl-data-pipeline-pricing-december-2026-fivetran-airbyte-stitch-hevo-dbt/), [Managed database pricing December 2026](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/) and [Spreadsheet and AI spreadsheet tools pricing December 2026](/blog/ai-spreadsheet-tools-pricing-december-2026-rows-equals-coefficient-numeric/).
