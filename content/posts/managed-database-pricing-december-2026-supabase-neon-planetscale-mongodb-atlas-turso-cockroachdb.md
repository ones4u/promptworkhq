---
title: "Managed database pricing in December 2026: Supabase from $25, Neon from $0.106 a CU-hour, PlanetScale Postgres from $5, MongoDB Atlas $8–$30, Turso $4.99 and CockroachDB $203 — what a small production database costs"
description: "Supabase Pro starts at $25 a month with $10 of compute credit, Neon's Launch plan charges $0.106 per CU-hour and $0.35 per GB-month (its own example bill is $16 to $26), PlanetScale Postgres starts at $5 single-node or $15 high-availability, MongoDB Atlas Flex runs from $8 to $30, Turso Developer is $4.99 a month billed yearly, and CockroachDB Continuum Standard is priced at $0.092 per vCPU-hour — about $203 for 2 vCPU and 100 GB. Here are every plan and free tier, six worked monthly bills, and the metered extras that change the total."
slug: managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb
date: 2026-12-24
tags: database, Supabase, Neon, PlanetScale, MongoDB Atlas, Turso, CockroachDB, Postgres, pricing, December 2026
---

**A small, always-on production database now costs somewhere between $5 and $25 a month — unless you need scale or compliance features that push the same workload to $200 or more.** That is the shape of the managed database market in December 2026: flat starting prices from PlanetScale ($5 a month for single-node Postgres) and Turso ($4.99), usage metering at Neon ($0.106 per CU-hour) and CockroachDB ($0.092 per vCPU-hour), and a fixed-plus-usage model at Supabase ($25 a month plus compute) and MongoDB Atlas (Flex $8–$30).

But the headline price is only the first line of the bill. Compute, storage, egress, branches, backups and point-in-time recovery are priced separately by most of these vendors. This guide puts every published price side by side and then prices the same workload across all six, using US dollars from each vendor's own page, checked on **24 December 2026**.

## Quick comparison

| Provider | Engine | Free tier | Cheapest paid plan | Small always-on production DB |
| --- | --- | --- | --- | --- |
| **Supabase** | Postgres | Yes — 2 projects, 500 MB, pauses after 1 week idle | **$25/mo** Pro (includes $10 compute credit) | **$25/mo** with Micro compute |
| **Neon** | Postgres (Lakebase Postgres) | Yes — 100 projects, 100 CU-hrs/project, 1 GB/project | Pay per use: **$0.106/CU-hr** + $0.35/GB-month | **$16–$26/mo** (vendor examples) |
| **PlanetScale** | Postgres, Vitess MySQL, Neki sharded Postgres | None listed | **$5/mo** Postgres single node ($15 HA) | **$5–$15/mo** |
| **MongoDB Atlas** | MongoDB (document) | Yes — M0, 512 MB | **$8–$30/mo** Flex | **$8–$30/mo** Flex; dedicated M10 from $56.94 |
| **Turso** | SQLite-compatible | Yes — 100 DBs, 5 GB | **$4.99/mo** Developer (yearly billing) | **$4.99/mo** |
| **CockroachDB Continuum** | CockroachDB (SQL) | 30-day $400 credit trial | **$0.092/vCPU-hr** Standard | **≈$203/mo** (2 vCPU, 100 GB example) |

## Supabase: $25 a month for the project, compute rides on top

Supabase is a Postgres backend platform that bundles auth, file storage, realtime and edge functions around each dedicated Postgres database. Its pricing has four plans:

| Plan | Price | What is included |
| --- | --- | --- |
| Free | **$0** | 2 active projects, 500 MB database, 50,000 monthly active users, 5 GB egress, 1 GB file storage; projects pause after **1 week of inactivity** |
| Pro | **From $25/mo** per organisation | 100,000 monthly active users, **8 GB disk per project**, 250 GB egress, 100 GB file storage, daily backups kept 7 days, email support; includes **$10/mo in compute credits** (enough for one Micro instance) |
| Team | **From $599/mo** | Adds SOC 2 and ISO 27001, SSO, 14-day daily backups, 28-day log retention, project-scoped roles, HIPAA add-on |
| Enterprise | Custom | SLAs, 24/7 premium support, PrivateLink, technical account management |

Every project has its own Postgres instance, billed hourly by compute size. Pro and Team get $10 a month of compute credit; the first Micro instance is effectively covered by it:

| Compute size | Price per month | Compute | Memory |
| --- | --- | --- | --- |
| Micro | $10 | Shared | 1 GB |
| Small | $15 | Shared | 2 GB |
| Medium | $60 | Shared | 4 GB |
| Large | $110 | Dedicated · 2 vCPU | 8 GB |
| XL | $210 | Dedicated · 4 vCPU | 16 GB |
| 2XL | $410 | Dedicated · 8 vCPU | 32 GB |
| 4XL | $960 | Dedicated · 16 vCPU | 64 GB |
| 8XL | $1,870 | Dedicated · 32 vCPU | 128 GB |
| 12XL | $2,800 | Dedicated · 48 vCPU | 192 GB |
| 16XL | $3,730 | Dedicated · 64 vCPU | 256 GB |

The metered extras on Pro: disk beyond 8 GB at **$0.125/GB**, egress beyond 250 GB at **$0.09/GB**, cached egress beyond 250 GB at $0.03/GB, file storage beyond 100 GB at $0.0213/GB, extra monthly active users beyond 100,000 at $0.00325 each, log drains at $60 per drain per project, a custom domain at $10/month, and **Point in Time Recovery from $100/month**. Pro has a spend cap enabled by default.

So a small production app — one project, Micro compute, under 8 GB of data — is **$25 a month**, because the $10 charge for Micro is cancelled by the $10 compute credit. The same project on Small compute is $30, and moving to an 8 vCPU Large instance takes it to $125.

## Neon: pay per CU-hour, and scale-to-zero is the selling point

Neon sells Postgres as a serverless product (its pricing page now calls it **Lakebase Postgres**) with three plans and no monthly minimum or per-project fee:

| Plan | Price | Allowances |
| --- | --- | --- |
| Free | **$0** | 100 projects, **100 CU-hours per project per month**, 1 GB storage per project, 5 GB egress per project, sizes up to 2 CU (8 GB RAM) |
| Launch | **$0.106 per CU-hour**, $0.35 per GB-month | 500 GB egress per project, sizes up to 16 CU (64 GB RAM), 3-day metrics and logs; page's estimated cost: **$16/mo** for a side project or MVP |
| Scale | **$0.222 per CU-hour**, $0.35 per GB-month | 1,000+ projects, sizes up to 56 CU (224 GB RAM), SLAs, HIPAA, private networking; page's estimated cost: **$932/mo** for production SaaS at scale |

Neon publishes five worked examples including auth, object storage, functions and egress. Its own monthly totals:

| Scenario | Launch | Scale |
| --- | --- | --- |
| Side project or MVP | **$16/mo** | — |
| SaaS with paying users | **$26/mo** | — |
| AI agent app, a backend per user (100 projects) | **$94/mo** | $180/mo |
| Production SaaS at scale | $577/mo | **$932/mo** |
| High-traffic platform | — | **$2,024/mo** |

The second row is the one to study for a small always-on database: a 5 GB Postgres database running 24/7 at mostly 0.25 CU (about 1 GB RAM) with bursts to 0.5 CU uses **190 CU-hours a month**. Compute and storage come to **$21.89**; the full Launch bill with auth, storage, functions and egress is **$26**.

The attraction is what happens when the database is idle: Neon's compute **scales to zero after inactivity** and resumes on the next query, and a side project used a few hours a day comes in at 140 CU-hours — about $15.19 of compute and storage. The flip side: an always-on database pays for 730 hours a month whether anyone is querying or not.

## PlanetScale: flat node prices, from $5

PlanetScale's pricing page (prices based on AWS us-east-1) now separates three products:

| Product | Starting price | Notes |
| --- | --- | --- |
| **PlanetScale Postgres — single node** | **$5/mo** | For development and low-traffic production workloads |
| **PlanetScale Postgres — high availability** | **$15/mo** | 1 primary + 2 replicas across 3 availability zones |
| **PlanetScale Postgres — Metal** | **$50/mo** | Local NVMe storage for high-performance needs |
| **Vitess (MySQL-compatible, sharded)** | **$39/mo** | Cluster size, VTGates and storage priced on top |
| **Neki (sharded Postgres)** | Shard compute from **$30/mo** (arm64) or **$39/mo** (x86-64) for a PS-10 shard | Every shard is a highly available 3-node cluster: PS-20 $50/$59, PS-40 $83/$99, PS-80 $148/$179; routers, storage, backups and network billed separately |

The pricing page lists **no free tier** (it simply lists Base and Enterprise). The main pricing factors are compute (instances, Neki routers, Vitess VTGates), topology (shards and replicas), storage, backup storage and network egress, plus add-ons such as extra development branch hours, SSO and support. Additional replicas on Neki cost $10–$13 a month at the PS-10 size and $28–$33 at PS-40.

For a small app that wants a traditional always-on Postgres node with a fixed bill, **$5 single-node or $15 for three-node high availability** is the simplest number on the market. The trade-off is that there is no free hobby tier and no scale-to-zero.

## MongoDB Atlas: free M0, Flex $8–$30, dedicated from $56.94

MongoDB's hosted Atlas pricing is built from cluster tiers:

| Tier | Price | What you get |
| --- | --- | --- |
| **Free (M0)** | **$0** | 512 MB storage, shared RAM and vCPU; no backups |
| **Flex** | **$8 to $30/mo** based on usage ($0.01/hour on the pricing page) | 5 GB storage, shared resources, unlimited data transfer; capped at $30/month |
| **Dedicated (M10+)** | **$0.08/hour**, "starts at $56.94/month" on the pricing page | 10 GB to 4 TB storage, 2 GB to 768 GB RAM, 2 to 96 vCPUs |
| **Atlas Infinite** (public preview) | **$0.09/hour** | Decoupled compute and storage for AI-scale workloads, up to 128 TB per HA shard, on M10+ clusters |

Flex is metered by operations per second, in steps:

| Operations per second | Total monthly cost | Total hourly cost |
| --- | --- | --- |
| 0–100 (base) | **$8.00** | $0.0110 |
| 100–200 | $15.00 | $0.0205 |
| 200–300 | $21.00 | $0.0288 |
| 300–400 | $26.00 | $0.0356 |
| 400–500 | **$30.00** (cap) | $0.0411 |

So a small prototype that stays under 100 operations a second pays **$8 a month**, and even a busy Flex cluster cannot exceed **$30**. Flex includes 5 GB of storage and unlimited data transfer, but not backups; above 500 operations a second it enforces a hard limit rather than charging more. Dedicated clusters bill around the clock and start at $0.08 an hour — about $58–$60 a month depending on the page, with region, storage, transfer and backup costs added.

## Turso: $4.99 a month for SQLite at the edge

Turso hosts SQLite-compatible databases with sync, embedded replicas and vector search, priced per plan with row-based overages:

| Plan | Yearly billing | Storage | Rows read / month | Rows written / month | Syncs | Point-in-time restore |
| --- | --- | --- | --- | --- | --- | --- |
| Free | **$0** | 5 GB | 500 million | 10 million | 3 GB | 1 day |
| Developer | **$4.99/mo** (saves $1/mo vs monthly) | 9 GB + $0.75/GB | 2.5 billion + $1/billion | 25 million + $1/million | 10 GB + $0.35/GB | 10 days |
| Scaler | **$24.92/mo** (saves $4.08/mo) | 24 GB + $0.50/GB | 100 billion + $0.80/billion | 100 million + $0.80/million | 24 GB + $0.25/GB | 30 days |
| Pro | **$416.58/mo** (saves $82.42/mo) | 50 GB + $0.45/GB | 250 billion + $0.75/billion | 250 million + $0.75/million | 100 GB + $0.15/GB | 90 days |
| Enterprise | Custom | 50 GB | 250 billion | 250 million | 100 GB | 90 days |

Turso's free plan includes 100 databases — the model is many small databases rather than one big cluster. Idle databases cost only storage, and point-in-time restore and branching add no usage cost. The rows-read meter is the one to watch: an unindexed query burns through the allowance quickly, and overages are charged automatically once enabled.

## CockroachDB Continuum: usage-based SQL for the larger bill

Cockroach Labs repriced its cloud as **Cockroach Continuum** for new organisations from **15 September 2026**:

| Edition | Rate (AWS us-east-1) | Vendor example |
| --- | --- | --- |
| Standard (shared infrastructure, 99.99% SLA) | **$0.092 per vCPU-hour** | **≈$203/mo** based on 2 vCPU and 100 GB |
| Mission Critical (dedicated infrastructure, 99.999% multi-region SLA) | **$0.162 per vCPU-hour** | **≈$1,528/mo** based on 12 vCPU and 100 GB |

New cloud organisations get a **30-day free trial with $400 in credit**. Billing is metered by the minute on provisioned vCPUs plus storage, backups, data transfer and add-ons. Add-ons include change data capture at $0.023 per vCPU-hour (Mission Critical) or $0.006 (Standard), physical cluster replication at $0.023, and cluster virtualisation at $0.023. Crucially, **an idle cluster is still billed** because you pay for what you provision and store, not what you query.

## Six bills for the same small workload

Take a small always-on production database: roughly 5–10 GB of data, low traffic, one region, no compliance add-ons. Using each vendor's published rates and examples:

| Provider and configuration | Monthly cost | Basis |
| --- | --- | --- |
| PlanetScale Postgres PS-5 single node | **$5** | Flat node price; HA $15 |
| Turso Developer | **$4.99** | Billed yearly; 9 GB storage included |
| MongoDB Atlas Flex, ≤100 ops/sec | **$8** | $8–$30 tier; 5 GB storage included |
| Neon Launch, 5 GB always-on (~190 CU-hours) | **$21.89** database; **$26** with the full backend | Vendor's "SaaS with paying users" example |
| Supabase Pro with Micro compute | **$25** | $25 plan, $10 credit covers Micro; 8 GB disk |
| MongoDB Atlas Dedicated M10 | **$56.94–$60** | $0.08/hr, always on |
| CockroachDB Continuum Standard, 2 vCPU + 100 GB | **≈$203** | Vendor's illustrated configuration |

Read the table by shape rather than price alone: PlanetScale and Turso sell a fixed plan; MongoDB Flex is cheap until the workload pushes to the $30 cap; Neon and Supabase meter compute on top of a plan; CockroachDB is priced for teams that need distributed SQL and a high-availability SLA.

## The extras that change the total

- **Compute, not storage, is the bill.** Supabase's Large instance is $110 a month against $10 for Micro. Neon's always-on 0.25 CU costs about 6× its scale-to-zero 140 CU-hour example. MongoDB's dedicated M10 is always on, while Flex is not.
- **Egress.** Supabase includes 250 GB on Pro then $0.09/GB; Neon includes 500 GB egress per project on Launch and Scale; MongoDB Flex includes unlimited data transfer; PlanetScale bills network egress separately.
- **Backups and recovery.** Supabase Pro keeps daily backups for 7 days and charges **from $100/month** for point-in-time recovery; Neon includes instant restore within its history window; Planetscale includes automatic backups and point-in-time recovery; Turso's restore window grows from 10 days (Developer) to 90 days (Pro); MongoDB's free tier has no backup.
- **Idle behaviour.** Supabase Free pauses projects after 1 week of inactivity; Neon scales to zero; Turso charges storage only for idle databases; CockroachDB bills provisioned capacity even when idle.
- **Branches and databases.** Turso's free plan allows 100 databases; Neon allows 10 branches per project with extra branches at $0.002 per branch-hour; PlanetScale charges $5 a month for each development branch beyond the allowance on its Base plan.

## Where the vendors' own pages disagree

- **Neon's Launch estimate.** The current pricing page says "Estimated cost: $16 /mo" for a side project or MVP. Several December comparison sites still quote "$15 typical spend"; the page's own figure is $16. Its "SaaS with paying users" total is $26.
- **MongoDB Flex.** The pricing page shows "$0.01/hour" for Flex. The billing documentation gives the exact range — $8 to $30 a month, base hourly $0.0110 — so use $8 as the floor for a full month, not $0.01 × 730.
- **MongoDB Dedicated.** The pricing page says Dedicated "starts at $56.94/month"; MongoDB's Flex comparison table says Dedicated clusters "start at $60 per month". Both are the same M10 class at $0.08/hour, rounded differently.
- **CockroachDB's Standard rate.** The headline is $0.092 per vCPU-hour for AWS us-east-1, but the plan comparison table lists Standard "from $0.057 / vCPU-hr". The page does not state the conditions for the lower figure, so treat $0.092 as the pay-as-you-go rate and $203 a month as the vendor's own example.
- **PlanetScale's region.** All PlanetScale prices on its pricing page are based on AWS us-east-1 (N. Virginia) and vary by cloud and region.

## Which one to pick

- **A tiny app, a prototype or an agent backend per user:** Neon's scale-to-zero or Turso's $4.99 plan; Supabase Free and MongoDB M0 are fine for testing but pause or cap resources.
- **A small always-on Postgres with a fixed bill:** PlanetScale Postgres at $5 single-node or $15 for high availability; Supabase Pro at $25 if you also want auth and storage bundled.
- **Document data:** MongoDB Atlas Flex at $8–$30, moving to Dedicated from about $57 if you need backups, consistent throughput or more than 5 GB.
- **Many small SQLite databases at the edge:** Turso Developer at $4.99.
- **Distributed SQL, multi-region or compliance SLAs:** CockroachDB Continuum Standard (from about $203) or Mission Critical, where the vendor itself quotes about $1,528.

For the rest of the stack, see our guides to [PaaS hosting pricing](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [VPS and cloud hosting pricing](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [vector database pricing](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [authentication pricing](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/) and [cloud storage pricing](/blog/cloud-storage-pricing-december-2026-google-one-icloud-onedrive-dropbox/).

## Sources

- Supabase, [Pricing & Fees](https://supabase.com/pricing) — Free, Pro from $25, Team from $599, Enterprise; free project pause after 1 week; Pro inclusions, $10 compute credit, compute size table (Micro $10 to 16XL $3,730), disk $0.125/GB, egress $0.09/GB, PITR from $100/month, custom domain $10/month, log drains $60; checked 24 December 2026.
- Neon, [Pricing](https://neon.com/pricing) — Free (100 projects, 100 CU-hours per project, 1 GB storage, 5 GB egress), Launch $0.106/CU-hour and $0.35/GB-month, estimated $16/mo; Scale $0.222/CU-hour, estimated $932/mo; worked examples $16, $26, $94/$180, $577/$932, $2,024; checked 24 December 2026.
- PlanetScale, [Pricing](https://planetscale.com/pricing) and [pricing.md](https://planetscale.com/pricing.md) — Postgres single node from $5, HA from $15, Metal from $50, Vitess from $39, Neki PS-10 from $30 (arm64) / $39 (x86-64) with PS-20, PS-40, PS-80 rates and replica prices; prices based on AWS us-east-1; no free tier listed; checked 24 December 2026.
- MongoDB, [Pricing](https://www.mongodb.com/pricing) — Atlas Free (512 MB), Flex $0.01/hour up to $30/month with 5 GB storage, Dedicated $0.08/hour starts at $56.94/month, Atlas Infinite $0.09/hour public preview; checked 24 December 2026.
- MongoDB Docs, [Estimate Atlas Flex Cluster Costs and Usage](https://www.mongodb.com/docs/atlas/billing/atlas-flex-costs/) — Flex $8 to $30 per month, tier table (0–100 ops/sec $8; 500 ops/sec cap $30), 5 GB storage, unlimited data transfer, dedicated starts at $60/month; checked 24 December 2026.
- Turso, [Pricing](https://turso.tech/pricing) — Free, Developer $4.99/month billed yearly, Scaler $24.92, Pro $416.58, Enterprise; storage, rows read/written, syncs and point-in-time restore limits; checked 24 December 2026.
- Cockroach Labs, [Pricing](https://www.cockroachlabs.com/pricing/) — Cockroach Continuum for new organisations from 15 September 2026; Standard $0.092/vCPU-hour ≈ $203/mo (2 vCPU, 100 GB), Mission Critical $0.162/vCPU-hour ≈ $1,528/mo (12 vCPU, 100 GB); $400 30-day trial; add-on rates; idle clusters billed; checked 24 December 2026.
