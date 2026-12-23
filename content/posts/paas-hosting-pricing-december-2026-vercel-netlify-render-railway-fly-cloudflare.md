---
title: "PaaS hosting in December 2026: Vercel Pro $25 a month (was $20), Netlify Personal $9 / Pro $20, Render $25 plus compute, Railway from $5, Fly.io from $2.19 and Cloudflare Workers $5 — what a small app really costs"
description: "Vercel's Pro plan now lists at $25 a month with $20 of usage credit and one seat (additional seats $20), with a Holiday Bundle at $10 for the first month until 3 January 2027; its own documentation still says $20. Netlify charges $9 for Personal and $20 for Pro with 3,000 credits. Render is $25 a month for Pro plus compute from $7. Railway has a $5 Hobby minimum and bills memory at about $10 per GB-month and CPU at $20 per vCPU-month. Fly.io has no platform fee and its smallest always-on Machine is $2.19 a month. Cloudflare Workers is $5 a month including 10 million requests and 30 million CPU milliseconds. Here is every plan side by side and a small web app priced out on each."
slug: paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare
date: 2026-12-23
tags: PaaS hosting, Vercel, Netlify, Render, Railway, Fly.io, Cloudflare Workers, serverless, hosting pricing, December 2026
---

**Platform-as-a-service pricing has split into three shapes: a monthly seat or workspace fee with a credit pool (Vercel, Netlify), a workspace fee plus per-instance compute (Render, Railway), and pure pay-for-what-you-use with no platform fee (Fly.io, Cloudflare Workers).** That is why a "free" plan on one platform and "$25" on another can end up costing the same for a small app. Vercel's Pro plan now lists at **$25 a month** with **$20 of usage credit**, Netlify's Pro is **$20 a month** with **3,000 credits**, Render's Pro is **$25 a month before compute**, Railway's Hobby plan has a **$5 monthly minimum**, Fly.io's smallest always-on Machine is **$2.19 a month**, and Cloudflare Workers' paid plan is **$5 a month** including 10 million requests and 30 million CPU milliseconds.

Everything below was checked on **23 December 2026** on each provider's own pricing page and documentation. Prices are in US dollars, exclude tax unless marked, and are monthly unless stated.

## The plans at a glance

| Provider | Free tier | Paid entry plan | How you are billed | What the paid plan includes |
| --- | --- | --- | --- | --- |
| **Vercel** | Hobby: $0 | **Pro: $25/mo** (regular price; Holiday Bundle $10 first month) | Platform fee per deploying seat + usage on demand | 1 deploying seat, **$20 usage credit**, $5 Token Pass, flat-rate CDN tier (1M CDN requests, 1 TB transfer); extra seats **$20/mo**; Enterprise custom |
| **Netlify** | Free: $0, 300 credit limit | **Personal: $9/mo**; **Pro: $20/mo** | Monthly plan with a pool of usage credits; add-on credits | Personal: 1,000 credits/mo, add-on credits $5 per 500. Pro: unlimited members, 3,000 credits/mo, tiers to 20,000 credits at $126/mo; Enterprise custom |
| **Render** | Hobby: $0 + compute | **Pro: $25/mo** + compute | Workspace fee + per-service compute billed by the second | Hobby: 25 services, 5 GB bandwidth. Pro: unlimited users and services, 25 GB bandwidth, autoscaling. Compute from $7/mo (0.5 CPU, 512 MB) to $1,500/mo (12 CPU, 96 GB); Scale $499/mo |
| **Railway** | Free: $0 with $5 of monthly usage credits, services sleep | **Hobby: $5 minimum usage**; **Pro: $20 minimum usage** | Usage-based, billed by the second; plan fee is a minimum spend with credit included | Hobby: includes $5 credit; 48 vCPU/48 GB per service; 5 GB storage. Pro: includes $20 credit; 1,000 vCPU/1 TB per service; 1 TB storage; unlimited seats |
| **Fly.io** | Free (personal org): first **$5 of usage** covered | **Developer: $0 fee**, pay for resources; **Team: $250/mo** incl. $150 usage | Per-second billing for Machines and volumes; no platform fee | Machines from $2.19/mo (256 MB) to $1,500/mo; volumes $0.15/GB-mo; outbound $0.02/GB in North America and Europe; Managed Postgres from $4/mo |
| **Cloudflare Workers** | Free: 100,000 requests/day, 10 ms CPU per invocation | **Paid: $5/mo minimum** per account | Subscription + requests and CPU time above included allowances | 10M requests/mo included then $0.30/M; 30M CPU-ms/mo included then $0.02/M; static assets free and unlimited; no egress charge |

## Vercel: Pro is $25 now, but the docs still say $20

Vercel's pricing page on **23 December 2026** shows three plans:

- **Hobby ($0):** personal projects, 1M CDN requests and 100 GB fast data transfer a month included, 4 hours of Fluid Active CPU, 360 GB-hours of provisioned memory, 1M function invocations.
- **Pro:** the page shows **$25 as the regular price**, with a **Holiday Bundle at $10 for the first month** for teams new to Pro and Token Pass. The bundle runs from 18 December 2026 to **3 January 2027** and **renews at $25/month** unless cancelled. Pro includes **one deploying seat**, **$20 of monthly usage credit**, a **$5 Token Pass** (up to $100 in AI usage), the entry flat-rate CDN tier (1M CDN requests and 1 TB transfer) and free viewer seats. Additional deploying seats are **$20 a month each**.
- **Enterprise:** custom, with 99.99% SLA, multi-region compute and advanced support.

There is a documentation discrepancy to know about: Vercel's **Pro plan documentation, dated 14 December 2026**, still states a **$20/month Pro platform fee** with $20 in monthly credit and $20 per additional seat. The pricing page and the Holiday Bundle changelog put the regular price at **$25**. Treat $25 as the current list price and $20 as the pre-change figure still shown in the docs.

What the Pro plan's $20 credit covers: infrastructure usage across managed resources from the first unit, with on-demand billing after it runs out. The credit expires at the end of each month. Included resources start at 1M CDN requests, 1M function invocations, 1M service requests, 4 hours of active CPU, 360 GB-hours of memory, 1 GB blob storage and 10 GB fast origin transfer.

## Netlify: $9 Personal, $20 Pro, credits as the meter

Netlify replaced separate bandwidth and build meters with a **single credit pool** covering production deploys, compute, form submissions, bandwidth and web requests.

| Plan | Price | Included credits | Add-on credits | Notes |
| --- | --- | --- | --- | --- |
| Free | $0 | 300 credit limit | — | Unlimited deploy previews, custom domain, built-in database, storage and AI, global CDN |
| Personal | **$9/mo** | 1,000 credits/mo | $5 per 500 credits | 1 concurrent build, password/secret protection, 1-day observability |
| Pro | **$20/mo** | 3,000 credits/mo | $10 per 1,500 credits | Unlimited members, 3 concurrent builds, 7-day logs, shared environment variables; credit tiers: 5,000 credits $33/mo, 10,000 $63/mo, 15,000 $95/mo, 20,000 $126/mo |
| Enterprise | Custom | Custom | Custom | 99.99% uptime SLA, SSO, audit controls |

Unused credits on paid tiers roll over for one month. Extra concurrent builds cost $40 each; extra preview servers $15 each. Because the credit consumption per deploy or request is not a single published rate for every feature, comparing Netlify with a request-priced platform needs the dashboard's cost calculator for your own traffic.

## Render: $25 workspace plus compute from $7

Render charges a **workspace fee** plus **compute per service**, billed by the second:

| Plan | Workspace fee | Included bandwidth | Services and users |
| --- | --- | --- | --- |
| Hobby | $0 | 5 GB | Up to 25 services, single-service previews |
| Pro | **$25/mo** | 25 GB | Unlimited users and services, horizontal autoscaling, isolated environments |
| Scale | $499/mo | 1 TB | Multiple workspaces, HIPAA, SAML SSO and SCIM |
| Enterprise | Custom | Custom | Contractual uptime SLAs, dedicated support |

Compute prices for services and workers:

| CPU | RAM | Monthly price |
| --- | --- | --- |
| Free (limitations apply) | 512 MB | $0 |
| Less than 1 CPU | 512 MB | **$7** |
| 1 CPU | 2 GB | **$25** |
| 2 CPU | 4 GB | $85 |
| 2 CPU | 8 GB | $135 |
| 4 CPU | 8 GB | $175 |
| 4 CPU | 16 GB | $225 |
| 8 CPU | 16 GB | $300 |
| 12 CPU | 48 GB | $800 |

Managed Postgres: free tier with 256 MB RAM, then **$6/mo** (0.1 CPU, 256 MB RAM), **$19/mo** (0.5 CPU, 1 GB), **$40/mo** (1 CPU, 2 GB), rising to $11,000 for 128 CPU / 1 TB RAM. Storage expands at $0.30/GB. Persistent disks cost **$0.25/GB a month**. Key Value (Redis-compatible) starts at $10/mo; static sites are always free to deploy with CDN, custom domains and TLS.

## Railway: $5 Hobby minimum, then memory and CPU by the second

Railway has three self-serve plans plus Enterprise:

| Plan | Monthly minimum | Included credit | Limits |
| --- | --- | --- | --- |
| Free | $0 | $5 of monthly usage credits | Up to 1 vCPU and 0.5 GB RAM per service; 0.5 GB volume; 1 project, 3 services; services sleep and wake on request |
| Hobby | **$5 minimum usage** | $5/mo | Up to 48 vCPU / 48 GB per service; 5 GB storage; single developer workspace |
| Pro | **$20 minimum usage** | $20/mo | Up to 1,000 vCPU / 1 TB RAM per service; 1 TB storage; unlimited workspace seats; 30-day logs |
| Enterprise | Custom | — | SSO, SCIM, HIPAA BAAs, dedicated VMs, up to 2,400 vCPU |

Railway's usage rates are per second. Converted to a 30-day month of continuous use:

| Resource | Listed rate | 30-day equivalent |
| --- | --- | --- |
| Memory | $0.00000386 per GB per second | **About $10 per GB-month** |
| CPU | $0.00000772 per vCPU per second | **About $20 per vCPU-month** |
| Volumes | $0.00000006 per GB per second | **About $0.16 per GB-month** |
| Egress (services) | $0.05 per GB | $0.05 per GB |
| Object storage | $0.015 per GB-month | Free egress |

Railway's object storage (buckets) has free Class A and Class B operations and free bucket egress; max storage is 10 GB on Free, 1 TB on Hobby and unlimited on Pro.

## Fly.io: no platform fee, Machines from $2.19 a month

Fly.io has **no monthly platform fee** on its Developer plan; you pay for the resources. Its smallest always-on Machine is **$2.19 a month** (`shared-cpu-1x`, 256 MB RAM, lowest-priced US regions).

| Machine | RAM | Monthly price (30 days) |
| --- | --- | --- |
| shared-cpu-1x | 256 MB | **$2.19** |
| shared-cpu-1x | 512 MB | **$3.69** |
| shared-cpu-1x | 1 GB | **$6.70** |
| shared-cpu-2x | 2 GB | $13.39 |
| performance-1x | 2 GB | $33.00 |
| performance-2x | 4 GB | $66.00 |

Other charges: additional RAM $6/GB-month; volume storage **$0.15/GB-month**; volume snapshots $0.08/GB-month (first 10 GB free); a stopped or suspended Machine $0.15/GB-month of root file system; dedicated IPv4 $2/month (shared IPv4 and IPv6 free); SSL certificates free for the first 10 single hostnames, then $0.10/month; outbound data **$0.02/GB in North America and Europe**, $0.04/GB in Asia Pacific, Oceania and South America, $0.12/GB in Africa and India; inbound data free; private cross-region data from $0.006/GB.

Plans: **Free** (personal organisation, first $5 of usage covered, up to 3 Machines, 5 GB volumes, 1 member); **Developer** ($0 fee, pay for resources); **Team** ($250/mo, includes $150 of usage, Standard support, 2,500 Machines). Managed Postgres runs from **$4/mo** (Developer) to $1,922/mo (Performance); optional support $29/mo Standard or $199/mo Premium.

Fly.io's own example — a small web app with one 512 MB shared Machine, a 10 GB volume, Managed Postgres Developer, 10 GB outbound — comes to **$9.39 a month**:

| Item | Monthly cost |
| --- | --- |
| 1 shared-cpu-1x 512 MB Machine, always on | $3.69 |
| 10 GB volume | $1.50 |
| Managed Postgres Developer plan | $4.00 |
| 10 GB outbound to the internet from North America | $0.20 |
| **Total** | **$9.39** |

## Cloudflare Workers: $5 a month, 10 million requests, no egress fee

Cloudflare's Workers Paid plan is a **$5 minimum per account each month** and includes:

| | Free | Paid (Standard) |
| --- | --- | --- |
| Requests | 100,000 per day | **10 million per month** included, then **$0.30 per additional million** |
| CPU time | 10 ms per invocation | **30 million CPU milliseconds per month** included, then $0.02 per additional million; 5-minute max per invocation (default 30 seconds) |
| Data transfer and bandwidth | No charge | No charge |
| Static assets | Free and unlimited | Free and unlimited |
| KV, Hyperdrive, Durable Objects | Limited free | Included in the paid plan with their own allowances |

Cloudflare's published examples show how cheap it gets once requests are the meter:

| Workload | Subscription | Requests | CPU | Total |
| --- | --- | --- | --- | --- |
| 15M requests/mo, 7 ms average CPU | $5.00 | $1.50 | $1.50 | **$8.00** |
| 15M requests, 80% static assets (12M static) | $5.00 | $0 | $0 | **$5.00** |
| 100M requests/mo, 7 ms average CPU | $5.00 | $27.00 | $13.40 | **$45.40** |
| 100M requests, caching enabled, 80% cache hit rate | $5.00 | $27.00 | $2.20 | **$34.20** |

There is no egress charge. Pages Functions are billed as Workers. Workers Logs follow Cloudflare Observability pricing from 1 December 2026. Cloudflare Workers does not include a managed Postgres database; D1, Durable Objects and Hyperdrive are separate products on the same account.

## The same small web app, priced five ways

Workload: **one web service with 0.5 vCPU and 512 MB RAM running all month, 10 GB disk, 10 GB outbound data a month, a small managed Postgres database, 15 million requests and average 7 ms CPU per request.**

| Provider | Monthly estimate | How it is built up |
| --- | --- | --- |
| **Fly.io** | **$9.39** | Fly.io's own example: $3.69 Machine + $1.50 volume + $4.00 Postgres Developer + $0.20 egress |
| **Render (Hobby)** | **About $15.50** | $7.00 compute (0.5 CPU, 512 MB) + $6.00 Postgres (0.1 CPU, 256 MB) + $2.50 disk (10 GB at $0.25/GB); bandwidth within the 5 GB Hobby allowance is tight, so Pro may be needed |
| **Render (Pro)** | **About $40.50** | $25.00 workspace + $7.00 compute + $6.00 Postgres + $2.50 disk; 25 GB bandwidth included |
| **Railway (Hobby)** | **About $22** before the database | $10 memory (0.5 GB × ~$10/GB-mo) + $10 CPU (0.5 vCPU × ~$20/vCPU-mo) = ~$20 compute for the app; 10 GB volume ~$1.56; 10 GB egress $0.50; the database is a second service billed at the same rates. Hobby's $5 minimum includes $5 of credit |
| **Vercel (Pro)** | **$25 plus overage** | $25 platform fee includes $20 credit and one seat; includes 1M CDN requests and 1 TB transfer at the entry flat-rate CDN tier; function compute beyond the included 4 CPU hours is metered on-demand |
| **Netlify (Pro)** | **$20 plus credit overage** | $20 plan includes 3,000 credits covering deploys, compute, bandwidth and requests; Pro tiers up to 20,000 credits for $126; usage beyond the pool needs add-on credits |
| **Cloudflare Workers (Paid)** | **$6.99 for a cron worker; $8.00 for 15M requests at 7 ms** | $5 subscription + $1.50 requests + $1.50 CPU for 15M/7 ms; database (D1) billed separately |

The Render and Railway rows use our arithmetic on the vendors' published per-unit rates; the Fly.io and Cloudflare rows are the vendors' own worked examples. Managed databases are the hardest part to compare: Fly.io includes a small Postgres for $4, Render charges $6 for a 256 MB Postgres after the free tier, Railway bills the database as another service using memory and CPU, and Cloudflare and Vercel expect you to bring a database.

## Free tiers compared

| Provider | What the free tier gives | The catch |
| --- | --- | --- |
| **Vercel Hobby** | $0; 1M CDN requests, 100 GB fast data transfer, 4 hours active CPU, 360 GB-hours memory | Personal projects; spending caps, not overage |
| **Netlify Free** | $0; 300 credit limit, unlimited deploy previews, custom domain | 300 credits is small for production traffic |
| **Render Hobby** | $0 workspace fee + free 512 MB service and free 256 MB Postgres | Free instances have limits; bandwidth 5 GB |
| **Railway Free** | $5 of monthly usage credits, 1 vCPU/0.5 GB per service | Services sleep when idle; 1 project, 3 services, 0.5 GB volume |
| **Fly.io Free** | First $5 of usage each month covered (personal org) | Up to 3 Machines, 5 GB volumes, 1 member; card required |
| **Cloudflare Workers Free** | 100,000 requests a day, 10 ms CPU per invocation | 10 ms CPU is tight for real work; paid plan is $5 |

## Practical notes before choosing

1. **Check what a "seat" or "developer" means.** Vercel Pro includes one deploying seat and charges $20 for each extra; Netlify Pro includes unlimited members; Render Pro includes unlimited users; Railway Pro includes unlimited seats. A five-person team on Vercel Pro is $25 + $80 = $105 a month in seats before usage.
2. **Watch the difference between included credit and plan fee.** Vercel's $20 credit, Railway's $5/$20 credits and Fly.io's $5 free usage are credits against usage, not extra charges — but they expire monthly.
3. **Bandwidth is the hidden line.** Fly.io charges $0.02/GB outbound in North America and Europe; Render Hobby includes only 5 GB; Cloudflare Workers has no egress charge.
4. **Databases decide the bill.** A 512 MB app on Render is $7, but a 1 GB Postgres is $19 and a 2 GB one $40; on Railway a database is billed like any other service; Fly.io's $4 Developer Postgres is small (up to 5 GB storage, 20 connections) and pauses with no clients.
5. **Serverless CPU time is not wall-clock time.** Cloudflare Workers bills CPU milliseconds, not the time a request waits on I/O, and static assets are free.
6. **Promotions expire.** Vercel's $10 first month runs to 3 January 2027 and renews at $25. Vercel's own docs (14 December 2026) still quote the old $20 platform fee, so the pricing page and the changelog are the current sources.

## Sources

- Vercel, [Pricing](https://vercel.com/pricing) and [Holiday bundle: $10 for Pro and Token Pass](https://vercel.com/changelog/holiday-bundle-10-for-pro-and-token-pass) (18 December 2026) — Hobby $0; Pro $25 regular price, Holiday Bundle $10 first month (18 December 2026 to 3 January 2027, renews at $25/month), $20 usage credit, $5 Token Pass, 1M CDN requests and 1 TB transfer, included allowances; Enterprise custom; checked 23 December 2026.
- Vercel, [Pro Plan documentation](https://vercel.com/docs/plans/pro-plan) (dated 14 December 2026) — $20/month platform fee, $20 monthly credit, 1 deploying seat included, additional seats $20/month, free viewer seats; checked 23 December 2026 (discrepancy with the pricing page's $25 noted above).
- Netlify, [Pricing and plans](https://www.netlify.com/pricing/) — Free 300 credit limit; Personal $9/mo with 1,000 credits, add-on credits $5/500; Pro $20/mo with 3,000 credits, tiers 5,000 credits $33, 10,000 $63, 15,000 $95, 20,000 $126, add-on $10/1,500, unlimited members, 3 concurrent builds, 7-day logs; Enterprise custom; credits cover deploys, compute, form submissions, bandwidth and web requests; checked 23 December 2026.
- Render, [Pricing](https://render.com/pricing) — Hobby $0 + compute (25 services, 5 GB bandwidth); Pro $25/mo + compute (unlimited users and services, 25 GB bandwidth, autoscaling); Scale $499/mo (1 TB bandwidth); service prices $7/$25/$85/$135/$175/$225/$300/$800 and up, free 512 MB tier; Postgres free 256 MB, $6, $19, $40 and higher, storage $0.30/GB; disk $0.25/GB-month; Key Value from $10; static sites free; checked 23 December 2026.
- Railway, [Pricing](https://railway.com/pricing) — Free $0 with $5 monthly credits (1 vCPU/0.5 GB per service, 0.5 GB volume, services wake on request); Hobby $5 minimum usage includes $5 credit (48 vCPU/48 GB per service, 5 GB storage); Pro $20 minimum includes $20 credit (1,000 vCPU/1 TB per service, 1 TB storage, unlimited seats); usage rates memory $0.00000386/GB/sec, CPU $0.00000772/vCPU/sec, volumes $0.00000006/GB/sec, egress $0.05/GB, object storage $0.015/GB-month with free egress; Enterprise custom; checked 23 December 2026.
- Fly.io, [Resource pricing](https://fly.io/docs/about/pricing/) — no platform fee; Machines $2.19 (256 MB), $3.69 (512 MB), $6.70 (1 GB), $13.39 (2 GB shared-2x), $33 (performance-1x 2 GB), $66 (performance-2x 4 GB); additional RAM $6/GB-month; volume $0.15/GB-month; snapshots $0.08/GB-month (first 10 GB free); stopped Machine $0.15/GB-month; dedicated IPv4 $2/mo; outbound $0.02/GB North America and Europe, $0.04/GB Asia Pacific/Oceania/South America, $0.12/GB Africa and India; Managed Postgres $4 to $1,922; Free plan $5 usage, Developer $0 fee, Team $250/mo with $150 usage; small web app example $9.39; checked 23 December 2026.
- Cloudflare, [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) — Free 100,000 requests/day and 10 ms CPU per invocation; Paid $5/month minimum, 10M requests included then $0.30/million, 30M CPU-ms included then $0.02/million, max 5 minutes CPU per invocation (default 30 seconds), no egress or bandwidth charge, static assets free and unlimited; worked examples $8.00 (15M requests at 7 ms), $5.00 (80% static assets), $45.40 (100M requests), $34.20 (caching 80% hit rate); Workers Logs priced from 1 December 2026; checked 23 December 2026.

For what sits around the hosting bill, see our guides to [VPS and cloud hosting pricing](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [domain registrar and DNS pricing](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/), [cloud backup and storage](/blog/cloud-backup-storage-pricing-december-2026-backblaze-idrive-pcloud-arq-proton-drive/), [CI/CD runners](/blog/ci-cd-pricing-december-2026-github-actions-circleci-buildkite-gitlab-runners/) and [AI app builders](/blog/ai-app-builders-lovable-bolt-v0-replit-2026/).
