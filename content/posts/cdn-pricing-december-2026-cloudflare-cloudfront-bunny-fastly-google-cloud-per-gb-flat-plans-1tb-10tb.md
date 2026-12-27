---
title: "CDN pricing in December 2026: Cloudflare from $0, CloudFront $15 flat or $0.085/GB, Bunny $0.01/GB, Fastly $0.12/GB, Google $0.08/GiB — what 100 GB, 1 TB, 10 TB and 100 TB a month cost"
description: "Content delivery networks bill in two completely different ways: flat plans (Cloudflare Pro $20 a month billed annually, CloudFront flat-rate plans from $0 to $1,000 per distribution) and per-gigabyte rates (Bunny $0.01/GB in Europe and North America, CloudFront pay-as-you-go $0.085/GB after 1 TB free, Fastly $0.12/GB after 100 GB free, Google Cloud CDN $0.08/GiB). Here are the official rates read on 27 December 2026 and the worked monthly bill at 100 GB, 1 TB, 10 TB and 100 TB with 1–100 million HTTPS requests."
slug: cdn-pricing-december-2026-cloudflare-cloudfront-bunny-fastly-google-cloud-per-gb-flat-plans-1tb-10tb
date: 2026-12-27
tags: CDN, Cloudflare, Amazon CloudFront, Bunny.net, Fastly, Google Cloud CDN, pricing, December 2026
---

**A CDN is one of the few line items on a small SaaS's bill where the same traffic can cost $0, $15 or $1,200 a month depending on which pricing model you pick.** Two models compete: **flat plans** (Cloudflare's Pro and Business plans, CloudFront's flat-rate plans) charge a fixed monthly price and list no per-GB fee; **per-gigabyte delivery** (Bunny.net, CloudFront pay-as-you-go, Fastly, Google Cloud CDN) charges per GB plus, in most cases, a small fee per 10,000 requests.

For a site doing **1 TB a month and 5 million HTTPS requests** in Europe or North America, CloudFront's pay-as-you-go tier and Cloudflare's Free plan both come to **$0** (CloudFront's always-free tier is 1 TB and 10 million requests), Cloudflare Pro is **$20 a month billed annually**, Bunny is **$10**, Google Cloud CDN is about **$79** and Fastly is **$112**. At **10 TB and 50 million requests**, Bunny is **$100**, CloudFront's flat-rate Business plan is **$200** (no overage), Google is about **$792**, CloudFront pay-as-you-go about **$805** and Fastly about **$1,237**.

Every rate below was read from the provider's own pricing page on **27 December 2026** (checked 2026-12-27). Prices are USD list prices before tax. Worked bills are our arithmetic on stated assumptions: traffic delivered to the **United States/Canada and Europe**, **HTTPS** requests, no WAF, logs, image optimisation, edge compute or origin egress, **1 TB = 1,000 GB**, and a **10% cache-fill allowance** added to Google Cloud CDN (which bills cache fill separately; the others do not charge for origin fetch from their own storage or include it differently).

## The plans side by side

| Provider and plan | Monthly price | Traffic included | Request allowance | Over the allowance |
| --- | --- | --- | --- | --- |
| **Cloudflare Free** | $0 | No bandwidth or request allowance listed | None listed | No per-GB rate on the plans page |
| **Cloudflare Pro** | **$20** billed annually, **$25** billed monthly | None listed | None listed | No per-GB rate on the plans page |
| **Cloudflare Business** | **$200** billed annually, **$250** billed monthly | None listed | None listed | Contract plan priced by quote |
| **CloudFront flat-rate Free** (per distribution) | **$0** | 100 GB | 1 million | No overage charges (plan caps you) |
| **CloudFront flat-rate Pro** (per distribution) | **$15** | **50 TB** | **10 million** | No overage charges |
| **CloudFront flat-rate Business** (per distribution) | **$200** | 50 TB | 125 million | No overage charges |
| **CloudFront flat-rate Premium** (per distribution) | **$1,000** | 50 TB (configurable up to 600 TB for a new price) | 500 million (configurable up to 6 billion) | No overage charges |
| **CloudFront pay-as-you-go** | $0 base | **1 TB free every month** | **10 million free** | $0.085/GB for the next 9 TB; $0.0100 per 10,000 HTTPS requests (US/Canada) |
| **Bunny.net Standard** (119 PoPs) | $1 monthly minimum | None (pay per GB) | Not metered | **$0.01/GB** Europe and North America; $0.03 Asia and Oceania; $0.045 South America; $0.06 Middle East and Africa |
| **Bunny.net Volume** (10 PoPs) | $1 monthly minimum | None | Not metered | **$0.005/GB** for the first 500 TB; $0.004 to 1 PB; $0.002 to 2 PB |
| **Fastly Full Site Delivery** | $0 base (usage-based) | **100 GB free** | **1 million free** | **$0.12/GB** Europe and North America (100 GB–10 TB); $0.01 per 10,000 requests |
| **Google Cloud CDN** | $0 base | None free | None free | **$0.08/GiB** Europe and North America (0–10 TiB); $0.0075 per 10,000 lookups; cache fill $0.01/GiB |

What each plan includes, from the same pages:

- **Cloudflare** lists its CDN, DNS, unmetered DDoS protection, universal SSL, a free managed ruleset and (on paid plans) the Web Application Firewall; Business adds a 100% uptime SLA. The plans page shows **no bandwidth or request allowance** for Free, Pro or Business, and no per-GB overage rate. Very large or non-standard traffic is handled through the Contract plan, which is priced annually by quote.
- **CloudFront flat-rate plans** bundle the CDN with AWS WAF (5, 25, 50 or 75 rules), DDoS protection, Route 53 DNS, CloudWatch Logs ingestion, a TLS certificate, serverless edge compute and S3 storage credits (5 GB on Free, 50 GB on Pro, 1 TB on Business, 5 TB on Premium). They are sold **per distribution** and the page says they may not be combined with other offers, promotions or discounts. Business and above add bot management, advanced DDoS protection, custom caching rules and an uptime SLA.
- **Bunny.net** charges no request fees, includes all features in the per-GB rate, and offers overcharge protection; its Standard network claims 119 points of presence and its Volume network 10.
- **Fastly** includes TLS for 5 domains free (then $20 per domain; Managed TLS Commercial CA $275 per domain) and charges $0.01 per 10,000 requests for 1–100 million requests (then $0.0095). The page shows rates per region; we use Europe/North America below.
- **Google Cloud CDN** bills cache lookups for HTTP/HTTPS requests at $0.0075 per 10,000, cache data transfer out by destination and volume, and cache fill separately. Its rates are in **gibibytes (GiB)**, not decimal GB.

## Per-GB rates in detail

### Amazon CloudFront pay-as-you-go

Always-free tier: **1 TB data transfer out to the internet**, **10 million HTTP/HTTPS requests**, 2 million CloudFront Function invocations and 2 million KeyValueStore reads a month, plus free SSL certificates. Data transfer out to the internet for the United States, Mexico and Canada, and for Europe (which AWS lists with Israel and Türkiye):

| Monthly data transfer out | US, Mexico, Canada | Europe, Israel, Türkiye |
| --- | --- | --- |
| First 1 TB | Free | Free |
| Next 9 TB | **$0.085/GB** | **$0.085/GB** |
| Next 40 TB | $0.080/GB | $0.080/GB |
| Next 100 TB | $0.060/GB | $0.060/GB |
| Next 350 TB | $0.040/GB | $0.040/GB |
| Next 524 TB | $0.030/GB | $0.030/GB |
| Next 4 PB | $0.025/GB | $0.025/GB |
| Over 5 PB | $0.020/GB | $0.020/GB |

Other regions cost more (for example, the Middle East is $0.110/GB for the next 9 TB, and Asia is $0.120/GB in the Hong Kong–Vietnam band). Requests: the first 10 million HTTP(S) requests are free each month; after that, **HTTP $0.0075** and **HTTPS $0.0100** per 10,000 in the US/Mexico/Canada, and **HTTP $0.0090** and **HTTPS $0.0120** per 10,000 in Europe. Data transfer from CloudFront to the origin is $0.020/GB in the US and Europe, and origin fetches from AWS origins such as S3, EC2 or an ALB are free.

### Bunny.net

| Region | Standard network (119 PoPs) | Volume network (10 PoPs) |
| --- | --- | --- |
| Europe and North America | **$0.01/GB** | $0.005/GB (first 500 TB) |
| Asia and Oceania | $0.03/GB | $0.005/GB (first 500 TB) |
| South America | $0.045/GB | $0.005/GB (first 500 TB) |
| Middle East and Africa | $0.06/GB | $0.005/GB (first 500 TB) |

The Volume network drops to $0.004/GB from 500 TB to 1 PB and $0.002/GB from 1 PB to 2 PB; beyond 2 PB it is by quote. There is a **$1 monthly minimum** and no request fee.

### Fastly

| Full Site Delivery region | 0–100 GB | 100 GB–10 TB | Next 10 TB |
| --- | --- | --- | --- |
| Europe | Free | **$0.12/GB** | $0.08/GB |
| North America | Free | **$0.12/GB** | $0.08/GB |
| Asia | Free | $0.19/GB | $0.14/GB |
| Australia | Free | $0.19/GB | $0.14/GB |
| South America | Free | $0.19/GB | $0.14/GB |
| Mexico | Free | $0.16/GB | $0.12/GB |
| Africa, India, South Korea | Free | $0.28/GB | $0.24/GB |
| Saudi Arabia | Free | $0.19/GB | $0.14/GB |

Requests: first 1 million free, then **$0.01 per 10,000** from 1 million to 100 million, then $0.0095 per 10,000. The page does not publish a rate above the next 10 TB (20 TB in total); above that it is by quote.

### Google Cloud CDN

| Monthly cache data transfer out | Europe | North America | Asia Pacific | Oceania | South America |
| --- | --- | --- | --- | --- | --- |
| 0–10 TiB | **$0.08/GiB** | **$0.08/GiB** | $0.09/GiB | $0.11/GiB | $0.09/GiB |
| 10–150 TiB | $0.055/GiB | $0.055/GiB | $0.06/GiB | $0.09/GiB | $0.06/GiB |
| 150–1,000 TiB | $0.03/GiB | $0.03/GiB | $0.05/GiB | $0.08/GiB | $0.05/GiB |
| 1,000 TiB and above | $0.02/GiB | $0.02/GiB | $0.04/GiB | $0.065/GiB | $0.04/GiB |

Cache fill: $0.01/GiB within North America or Europe, $0.02/GiB within each of Asia Pacific, South America, Middle East, Africa and Oceania, and $0.04/GiB inter-region. Cache lookups: $0.0075 per 10,000 HTTP/HTTPS requests. Image optimisation is $3.50 per 10,000. China is $0.20/GiB in the first tier.

## Worked bill: 100 GB a month and 1 million requests

| Option | Monthly | What applies |
| --- | --- | --- |
| Cloudflare Free | **$0** | No allowance listed |
| Cloudflare Pro | **$20** ($25 monthly billing) | Flat plan |
| CloudFront pay-as-you-go | **$0** | Inside the 1 TB and 10 million request always-free tier |
| CloudFront flat-rate Free | **$0** | 100 GB and 1 million requests included |
| Bunny.net Standard | **$1.00** | 100 GB × $0.01; $1 minimum |
| Fastly | **$0** | 100 GB and 1 million requests free |
| Google Cloud CDN | **$8.29** | 93.13 GiB × $0.08 = $7.45 + 100 × $0.0075 = $0.75 + 9.31 GiB cache fill × $0.01 = $0.09 |

At this size everything is free or close to it; only Google's per-GiB rate with no free allowance produces a real bill.

## Worked bill: 1 TB a month and 5 million requests

| Option | Monthly | Annual | How it is calculated |
| --- | --- | --- | --- |
| Cloudflare Free | **$0** | $0 | No allowance listed |
| Cloudflare Pro | **$20** | $240 | $20 a month billed annually ($25 monthly) |
| CloudFront pay-as-you-go | **$0** | $0 | 1,000 GB and 5 million requests fall inside the always-free tier |
| CloudFront flat-rate Pro | **$15** | $180 | 50 TB and 10 million requests included |
| Bunny.net Standard | **$10.00** | $120.00 | 1,000 GB × $0.01; no request fee |
| Fastly | **$112.00** | $1,344.00 | (1,000 − 100) GB × $0.12 = $108.00 + 400 × $0.01 = $4.00 |
| Google Cloud CDN | **$79.19** | $950.28 | 931.32 GiB × $0.08 = $74.51 + 500 × $0.0075 = $3.75 + 93.13 GiB cache fill × $0.01 = $0.93 |

Here the flat and per-GB models cross over: **Bunny at $10 beats Cloudflare Pro's $20**, while CloudFront's always-free tier and its $15 Pro flat plan both undercut anyone who is paying per GB. Fastly is the most expensive of the per-GB options at this volume because of its $0.12/GB rate.

## Worked bill: 10 TB a month and 50 million requests

| Option | Monthly | Annual | How it is calculated |
| --- | --- | --- | --- |
| Cloudflare Free | **$0** | $0 | No allowance listed; high traffic may need a Contract plan |
| Cloudflare Pro | **$20** | $240 | Flat plan, no per-GB rate listed |
| CloudFront pay-as-you-go | **$805.00** | $9,660.00 | 9,000 GB × $0.085 = $765.00 + 4,000 × $0.0100 = $40.00 (US/Canada HTTPS rate; Europe requests would add $8: $813.00) |
| CloudFront flat-rate Business | **$200** | $2,400 | 50 TB and 125 million requests included; the $15 Pro plan stops at 10 million requests |
| Bunny.net Standard | **$100.00** | $1,200.00 | 10,000 GB × $0.01; 50 million requests not metered |
| Bunny.net Volume | **$50.00** | $600.00 | 10,000 GB × $0.005 on the 10-PoP network |
| Fastly | **$1,237.00** | $14,844.00 | 9,900 GB × $0.12 = $1,188.00 + 4,900 × $0.01 = $49.00 |
| Google Cloud CDN | **$791.87** | $9,502.44 | 9,313.23 GiB × $0.08 = $745.06 + 5,000 × $0.0075 = $37.50 + 931.32 GiB cache fill × $0.01 = $9.31 |

At 10 TB the ranking flips again: **CloudFront's flat-rate Business plan at $200** (driven by the 50 million requests, which exceed the Pro plan's 10 million) and **Bunny at $100** are far cheaper than the pure metered bills, while Google ($791.87) and CloudFront pay-as-you-go ($805.00) are almost identical.

## Worked bill: 100 TB a month and 100 million requests

| Option | Monthly | How it is calculated |
| --- | --- | --- |
| Cloudflare Pro | $20 | No allowance listed; a Contract plan would be quoted |
| CloudFront pay-as-you-go | **$7,055.00** | $765 (9 TB) + $3,200 (40 TB at $0.080) + $3,000 (50 TB at $0.060) = $6,965 + 9,000 × $0.0100 = $90 |
| CloudFront flat-rate | Not listed | Premium includes 50 TB; 100 TB needs custom configuration at a price AWS does not publish |
| Bunny.net Standard | **$1,000.00** | 100,000 GB × $0.01 |
| Bunny.net Volume | **$500.00** | 100,000 GB × $0.005 |
| Fastly | By quote | The page publishes rates only up to 20 TB a month |
| Google Cloud CDN | **$5,565.28** | 10,995.12 GiB × $0.08 = $879.61 + 82,137.14 GiB × $0.055 = $4,517.54 + 10,000 × $0.0075 = $75.00 + 9,313.23 GiB cache fill × $0.01 = $93.13 |

At 100 TB Bunny's Volume network is the cheapest listed option at $500; Google's second tier ($0.055/GiB from 10 TiB) brings it below CloudFront's pay-as-you-go rate.

## Break-even notes

- **Bunny vs Cloudflare Pro:** at $0.01/GB, Bunny costs $20 at 2,000 GB a month — the same as Cloudflare Pro billed annually ($25 monthly at 2,500 GB). Below that Bunny is cheaper on bandwidth alone; above it, Cloudflare's flat price includes WAF, DDoS protection and other features and does not publish an overage fee.
- **CloudFront flat Pro ($15) is the outlier.** It includes 50 TB and 10 million requests per distribution with no overage charges. A site at 10 TB and 10 million requests would pay $765 on CloudFront pay-as-you-go but $15 on the flat Pro plan. The catch is the 10 million request cap: at 50 million requests you jump to Business at $200.
- **CloudFront's flat Free plan is much smaller than its pay-as-you-go free tier.** Flat Free includes 100 GB and 1 million requests, while pay-as-you-go gives 1 TB and 10 million requests free every month. Choosing the "Free" flat plan on small traffic could cost you money you did not need to spend.
- **Fastly's 100 GB free tier is small.** After that its $0.12/GB Europe/North America rate is the highest of the per-GB providers here; its request fee ($0.01 per 10,000) is similar to CloudFront's $0.0100 and slightly above Google's $0.0075.
- **Google Cloud CDN is in GiB.** $0.08/GiB is about $0.0745/GB, but the 10 TiB tier boundary (10,995 GiB) comes sooner in decimal terms than 10 TB. Cache fill at $0.01/GiB added $0.93 at 1 TB and $9.31 at 10 TB on a 10% assumption.
- **Requests matter at high traffic.** At 50 million requests a month, request fees are $40 on CloudFront pay-as-you-go (US/Canada HTTPS), $49 on Fastly and $37.50 on Google; Bunny charges none and CloudFront's flat plans bundle them.
- **Origin egress is excluded.** CloudFront charges $0.020/GB for data transfer from CloudFront to a non-AWS origin in the US or Europe and nothing for origin fetches from AWS origins; if you run storage outside the CDN provider, add that to the bill.

## Notes and discrepancies

- **Cloudflare does not publish a traffic allowance.** Its plans page lists the CDN as a feature of Free, Pro ($20 annual/$25 monthly), Business ($200/$250) and Contract plans, with no GB or request limit and no overage rate. It would be wrong to call those plans "unlimited bandwidth" — the page simply does not state an allowance, and large traffic may need the Contract plan.
- **CloudFront has two price lists that do not match.** Pay-as-you-go's always-free tier is 1 TB and 10 million requests a month; the flat-rate **Free** plan is 100 GB and 1 million requests. Flat-rate plans are per distribution, include WAF, Route 53, TLS, logging, edge compute and S3 credits, and cannot be combined with other offers or discounts. The flat-rate Premium plan's 600 TB and 6 billion request ceilings are set at a price AWS does not publish.
- **CloudFront's "Europe" band includes Israel and Türkiye**, and its request rates differ by region: HTTPS requests are $0.0100 per 10,000 in the US/Mexico/Canada but $0.0120 per 10,000 in Europe. Our worked bills use the US/Canada request rate and Europe's $0.085/GB transfer rate, since both regions share the same transfer tier; a purely European bill at 10 TB would be $8 higher.
- **Fastly's published table stops at 20 TB.** The page shows 100 GB free, $0.12/GB to 10 TB and $0.08/GB for the next 10 TB in Europe and North America, then goes to custom pricing; it also links a separate "legacy pricing" page for older accounts. Treat any rate above 20 TB as a quote, not a list price.
- **Google's tiers are in TiB and GiB.** We converted 1 TB = 1,000 GB to 931.32 GiB and treated the 10 TiB boundary as 10,995.12 GiB. Google's cache fill is ours at 10% of delivered volume (the page says cache fill is often less than 10% for typical workloads); without cache fill the 10 TB example would be $782.56.
- **Bunny's own comparison box uses 2022 competitor prices.** The "price for 5 terabytes" box on Bunny's page is sourced "as of July 2022" and shows CloudFront $425+ and Fastly $600+. We did not use those figures; the 5 TB comparison from today's rates is about $340 on CloudFront pay-as-you-go and $592 on Fastly at 5 million requests.
- **Currencies and tax.** All prices are USD list prices, excluding tax. The providers bill in USD; Cloudflare, Fastly and Google may also quote in other currencies on checkout. This is a list-price comparison, not a recommendation — performance, features and geography change the decision.

## Sources

- Cloudflare, [Plans and pricing](https://www.cloudflare.com/plans/) — Free $0, Pro $20/mo billed annually or $25 monthly, Business $200 annually or $250 monthly, Contract custom; CDN, DNS, DDoS, WAF, SSL and SLA features; no bandwidth or request allowance shown; checked 2026-12-27.
- AWS, [Amazon CloudFront CDN pricing](https://aws.amazon.com/cloudfront/pricing/) — flat-rate plans per distribution: Free $0 (100 GB, 1M requests, 5 GB S3), Pro $15 (50 TB, 10M requests, 50 GB S3), Business $200 (50 TB, 125M requests, 1 TB S3), Premium $1,000 (50 TB and 500M requests, configurable to 600 TB and 6B), WAF rules, included services, no-overage terms, no-combination clause; checked 2026-12-27.
- AWS, [Amazon CloudFront pay-as-you-go pricing](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/) — 1 TB and 10M request always-free tier, data transfer tiers (next 9 TB $0.085, next 40 TB $0.080, next 100 TB $0.060, next 350 TB $0.040, next 524 TB $0.030, next 4 PB $0.025, over 5 PB $0.020), request rates HTTP $0.0075/$0.0090 and HTTPS $0.0100/$0.0120 per 10,000, transfer to origin $0.020/GB, free AWS origin fetches; checked 2026-12-27.
- Bunny.net, [CDN pricing](https://bunny.net/pricing/cdn/) — Standard network 119 PoPs: Europe and North America $0.01/GB, South America $0.045, Asia and Oceania $0.03, Middle East and Africa $0.06; Volume network 10 PoPs: $0.005/GB first 500 TB, $0.004 to 1 PB, $0.002 to 2 PB; $1 monthly minimum, no request fees; checked 2026-12-27.
- Fastly, [Pricing](https://www.fastly.com/pricing) — Full Site Delivery bandwidth 100 GB free, 100 GB–10 TB by region ($0.12 Europe and North America, $0.19 Asia/Australia/South America/Saudi Arabia, $0.16 Mexico, $0.28 Africa/India/South Korea), next 10 TB $0.08/$0.14/$0.12/$0.24; requests 1M free then $0.01 per 10,000 (1M–100M), $0.0095 next 100M; TLS 5 domains free then $20/domain, Managed TLS Commercial CA $275; checked 2026-12-27.
- Google Cloud, [Cloud CDN pricing](https://cloud.google.com/cdn/pricing) — cache data transfer out by destination and monthly usage (Europe and North America $0.08/GiB 0–10 TiB, $0.055 10–150 TiB, $0.03 150–1,000 TiB, $0.02 above), Asia Pacific, Oceania, South America and China rates, cache fill $0.01/$0.02/$0.04 per GiB, HTTP/HTTPS cache lookups $0.0075 per 10,000, image optimisation $3.50 per 10,000, GiB billing; checked 2026-12-27.

## Related guides

More hosting and infrastructure pricing: [Object storage pricing December 2026](/blog/object-storage-pricing-december-2026-cloudflare-r2-backblaze-b2-wasabi-aws-s3-digitalocean-spaces-storj/), [Image CDN and image optimisation pricing December 2026](/blog/image-cdn-image-optimisation-pricing-december-2026-cloudflare-images-cloudinary-imgix-imagekit/), [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [VPS and cloud hosting pricing December 2026](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [Video hosting and streaming pricing December 2026](/blog/video-hosting-streaming-pricing-december-2026-vimeo-wistia-mux-cloudflare-stream-bunny/) and [Micro-SaaS running costs, three stacks](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
