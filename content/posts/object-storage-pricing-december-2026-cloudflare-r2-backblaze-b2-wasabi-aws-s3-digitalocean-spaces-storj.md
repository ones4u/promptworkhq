---
title: "Object storage pricing in December 2026: Cloudflare R2 rises to $0.0185/GB on 1 January 2027, Backblaze B2 $6.95/TB, Wasabi $7.99/TB, AWS S3 $0.023/GB — what 1 TB stored and 1 TB of downloads really cost"
description: "Cloudflare R2 is raising Standard storage from $0.015 to $0.0185 per GB-month: new subscriptions from 1 January 2027 and existing ones from 15 March 2027, with egress still free. Backblaze B2 is $6.95 per TB-month (10 GB free, egress free to 3× stored then $0.01/GB), Wasabi $7.99 per TB-month with a 1 TB monthly minimum and a 90-day minimum duration, AWS S3 Standard $0.023 per GB-month in us-east-1 plus $0.09/GB egress after 100 GB, DigitalOcean Spaces $5 a month for 250 GiB and 1 TiB out, and Storj $7/TB with $7/TB egress and a $5 minimum. Here is what storing 1 TB and serving 1 TB or 10 TB costs on each — checked 25 December 2026."
slug: object-storage-pricing-december-2026-cloudflare-r2-backblaze-b2-wasabi-aws-s3-digitalocean-spaces-storj
date: 2026-12-25
tags: object storage, Cloudflare R2, Backblaze B2, Wasabi, AWS S3, DigitalOcean Spaces, Storj, pricing, December 2026, micro-SaaS
---

**Object storage is the cheapest part of most micro-SaaS stacks — until someone downloads the files.** Every provider's storage rate looks tiny; the bill is decided by three other numbers: **egress**, **operations** and **minimums**. Cloudflare R2 charges nothing for egress but is raising Standard storage from **$0.015 to $0.0185 per GB-month** on 1 January 2027 for new subscriptions (15 March 2027 for existing pay-as-you-go accounts). Backblaze B2 charges **$6.95 per TB-month** with 10 GB free and egress free up to three times what you store. Wasabi charges **$7.99 per TB-month** with a **1 TB monthly minimum** and a **90-day minimum duration**. AWS S3 Standard is **$0.023 per GB-month** in us-east-1 and **$0.09 per GB** for downloads after the first 100 GB.

This guide lines up the six providers a small SaaS, app or side project is most likely to choose — Cloudflare R2, Backblaze B2, Wasabi, Amazon S3, DigitalOcean Spaces and Storj — on their own December 2026 pricing pages, then prices the same four workloads on each.

All figures were checked on **25 December 2026** (checked 2026-12-25) on each provider's official pricing page and documentation. Prices are list prices in US dollars, exclude tax, and are pay-as-you-go unless stated. Vendors do not all define a "GB" the same way — AWS and DigitalOcean bill in binary gigabytes (GiB, 1,024 MiB), Wasabi's FAQ divides its $7.99 TB price by 1,024 GB, Backblaze and Storj quote per decimal TB — so the worked examples below treat 1 TB as 1,000 GB and are close approximations, not exact invoices.

## The rate card at a glance

| Provider | Storage | Operations | Internet egress | Minimum / catch | Free tier |
| --- | --- | --- | --- | --- | --- |
| **Cloudflare R2** (Standard, to 31 Dec 2026) | **$0.015/GB-mo** | Class A $4.50/M; Class B $0.36/M | **$0** | None | 10 GB-mo, 1M Class A, 10M Class B |
| **Cloudflare R2** (Standard, from 1 Jan 2027) | **$0.0185/GB-mo** | same | **$0** | None | same |
| **Backblaze B2** | **$6.95/TB-mo** ($0.00695/GB) | Class A/B/C free; Class D $0.004 per 10,000 (first 2,500/day free) | Free up to **3× stored**, then $0.01/GB | No minimum duration or file size | 10 GB storage |
| **Wasabi** (Pay as You Go) | **$7.99/TB-mo** ($0.0078/GB per its FAQ) | Free | Free while monthly egress ≤ active storage | **1 TB monthly minimum**; **90-day minimum duration**; 4 KB minimum object | 100 GB for 30 days (company email) or 10 GB for 14 days (freemail) |
| **AWS S3** (Standard, us-east-1) | **$0.023/GB-mo** first 50 TB; $0.022 next 450 TB; $0.021 over 500 TB | PUT $0.005/1,000; GET $0.0004/1,000 | **100 GB/month free** (shared across AWS), then **$0.09/GB** first 10 TB | None for Standard | 100 GB egress; 5 GB storage for 12 months (new accounts) |
| **DigitalOcean Spaces** | **$5/mo for 250 GiB**; extra $0.02/GiB | Included | **1 TiB/mo included**; extra $0.01/GiB | Flat $5 subscription; 100 buckets included | None (starts at $5) |
| **Storj** | **$7/TB-mo** (Standard), $10/TB (Advanced) | Included | **$7/TB** | **$5 minimum monthly fee**; 30-day minimum duration; 50 kB minimum object | 25 GB for 30 days on a trial |

## Cloudflare R2: the price goes up on 1 January 2027, and the free tier stays

R2 is the provider that made zero egress the default for small SaaS. On 8 December 2026 Cloudflare announced the first change to its Standard storage rate: **$0.0185 per GB-month** instead of $0.015.

| R2 charge | Standard (to 31 Dec 2026) | Standard (new rate) | Infrequent Access |
| --- | --- | --- | --- |
| Storage | **$0.015/GB-month** | **$0.0185/GB-month** | $0.01/GB-month |
| Class A operations (writes, lists, copies) | $4.50/million | $4.50/million | $9.00/million |
| Class B operations (reads, heads) | $0.36/million | $0.36/million | $0.90/million |
| Data retrieval | None | None | $0.01/GB |
| Egress | **$0** | **$0** | **$0** |
| Minimum storage duration | None | None | **30 days** |
| Free tier per month | 10 GB-mo, 1M Class A, 10M Class B | same (Standard only) | none |

- **Who pays the new rate when:** subscriptions started or resubscribed **on or after 1 January 2027** pay $0.0185 from day one. Existing pay-as-you-go subscriptions keep $0.015 until **15 March 2027**, then move to $0.0185. Contract customers stay at their contract rate until renewal.
- **Egress stays free** on both storage classes, and the free tier does not change.
- **Billable unit rounding:** Cloudflare rounds usage up to the next billing unit — 1,000,001 operations is billed as 2 million, 1.1 GB-month as 2 GB-month.
- **What counts:** Class A includes `PutObject`, `ListObjects`, `CopyObject`, multipart uploads and lifecycle transitions. Class B includes `HeadObject`, `GetObject` and bucket metadata reads. Deletes (`DeleteObject`, `DeleteBucket`, `AbortMultipartUpload`) are free.
- **Free tier only applies to Standard storage** — not Infrequent Access.
- **Buckets:** first 100,000 included, then $0.10 per bucket per month. Default bandwidth cap is 100 Gbps up and down per account.

Cloudflare's own examples at the new rate: 1,000 GB stored for a month costs **$18.32** (990 billable GB after the free 10 GB), and 100,000 objects of 100 KB read 10 million times a day costs **$104.40** — the storage is within the free 10 GB, the 100,000 writes are within the free 1 million, and the bill is 290 million billable Class B reads at $0.36/million.

## Backblaze B2: $6.95/TB, 10 GB free, and egress free to three times what you store

| B2 feature | Detail |
| --- | --- |
| Price | **$6.95 per TB per 30 days** ($0.00695/GB), billed by byte-hour |
| Free storage | **First 10 GB** always free |
| Egress | **Free up to 3× average monthly storage**, then **$0.01/GB**; free through partner CDNs (Cloudflare, Fastly, bunny.net and others) |
| API calls | Class A, B and C calls **free** for pay-as-you-go; Class D $0.004 per 10,000, first 2,500 per day free |
| Minimums | **No minimum file size, no minimum storage duration** |
| Commitments | Monthly pay-as-you-go, or annual 1–5 years at a contracted rate |
| B2 Overdrive | From **$15/TB-month**, unlimited free egress, multi-petabyte commitment |
| Price history | $6.95/TB since 1 May 2026 (up from $6); the $6.95 rate was on B2's own pricing page when checked |

B2 is the cheapest headline storage of the six for hot data, and the 3× egress allowance covers most read-light apps (backups, documents, user uploads that are downloaded once or twice). The catch shows up when downloads exceed three times the stored volume: every GB beyond that costs $0.01, which is still far below AWS's $0.09 but is no longer zero.

## Wasabi: $7.99/TB, but the minimums decide who can use it

Wasabi's pitch is a single flat rate with no egress or API charges. Its policy terms shape the bill more than the rate:

| Wasabi term | Detail |
| --- | --- |
| Pay-as-you-go price | **$7.99 per TB per month** in all regions (raised from $6.99 on 1 July 2026) |
| Minimum monthly charge | **1 TB of active storage per account** — 100 GB stored is billed as 1 TB ($7.99) |
| Minimum storage duration | **90 days**; objects deleted earlier incur "Timed Deleted Storage" for the remaining days |
| Minimum object size | **4 KB** |
| Egress | Free **as long as monthly egress is no more than active storage**; heavier use falls outside the fair-use policy |
| API requests and ingress | Free |
| Reserved Capacity Storage | 25 TB to unlimited, 1/3/5-year terms, 30-day minimum duration; discounted from $7.99 but the discount rate is not published |
| Free trial | 100 GB for 30 days with a company email domain, or 10 GB for 14 days with a freemail address |

For a micro-SaaS storing 50 GB, Wasabi costs **$7.99 a month** — the minimum — while R2 costs about $0.60 and B2 about $0.28. Wasabi becomes competitive at and above 1 TB that is downloaded heavily, where the egress-free rule covers up to one download of the whole store each month.

## Amazon S3: $0.023/GB plus the egress that surprises everyone

| S3 charge (us-east-1) | Rate |
| --- | --- |
| Standard storage | **$0.023/GB-month** first 50 TB; $0.022 next 450 TB; $0.021 over 500 TB |
| Standard-Infrequent Access | $0.0125/GB-month |
| Glacier Instant Retrieval | $0.004/GB-month |
| Glacier Flexible Retrieval | $0.0036/GB-month |
| Glacier Deep Archive | $0.00099/GB-month |
| PUT / COPY / POST / LIST | $0.005 per 1,000 requests |
| GET and other reads | $0.0004 per 1,000 requests |
| Data transfer out to the internet | **First 100 GB/month free** (aggregated across all AWS services and regions), then **$0.09/GB** for the first 10 TB |
| Data transfer in | Free |
| Minimums | None for S3 Standard |

S3 storage itself is only about 1.5× R2's pre-2027 price. Egress is the difference: 1 TB of downloads a month costs **$81** on S3 after the 100 GB allowance, against $0 on R2, $0 on B2 (within 3× stored), and $0 on Wasabi (within fair use). AWS's price list also bills in binary gigabytes, so a "1 TB" bucket is 1,024 GiB at $0.023.

## DigitalOcean Spaces: a flat $5 for 250 GiB and 1 TiB of transfer

| Spaces charge | Detail |
| --- | --- |
| Base subscription | **$5.00/month**, one bucket and up to 100 buckets |
| Included | **250 GiB storage**, **1,024 GiB (1 TiB) outbound transfer**, CDN included |
| Extra storage | **$0.02/GiB-month** |
| Extra outbound transfer | **$0.01/GiB** |
| Cold storage | $0.007/GiB-month; retrieval $0.01/GiB (first retrieval up to average daily cold usage free); 30-day minimum; first 250 GiB-days of early deletion free per month |
| Inbound traffic | Free |
| Proration | Hourly if you delete all buckets and cancel |

Spaces is the simplest bill of the six: for a small app storing under 250 GiB and serving under 1 TiB a month, the answer is $5. Above that, the extra storage rate ($0.02/GiB) is higher than S3's and the extra transfer ($0.01/GiB) is much lower.

## Storj: $7/TB to store, $7/TB to download, $5 monthly floor

| Storj charge | Standard | Advanced |
| --- | --- | --- |
| Storage | **$7/TB-month** | $10/TB-month |
| Egress | **$7/TB** | $7/TB |
| Minimum duration | 30 days | 30 days |
| Minimum object | 50 kB | 50 kB |
| Minimum monthly fee | **$5** (a floor, not a credit) | $5 |
| Trial | 25 GB free for 30 days | — |

Storj's simplified pricing took effect on 1 July 2026 (Standard replaced the old Global Collaboration tier, Advanced replaced Regional Workflows). Unlike the others, egress is a real charge: 1 TB stored and 1 TB downloaded is $14 a month. It is the most predictable model of the six, and at 10 TB stored and downloaded ($140) it sits between Wasabi ($78) and R2 ($150–$185).

## The same four workloads, priced on every provider

Each cell is the monthly bill in US dollars, using the providers' published rates and free allowances. R2 is shown at the current $0.015 and at the 1 January 2027 rate ($0.0185). Numbers treat 1 TB as 1,000 GB; "1 TB downloaded" means 1,000 GB of internet egress in the month. Writes and reads assume 1 million writes and 10 million reads (which are inside R2's free tier) except where stated.

| Workload | R2 (to Dec 2026) | R2 (2027 rate) | Backblaze B2 | Wasabi | AWS S3 | DO Spaces | Storj |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **100 GB stored, 100 GB egress** | **$1.35** | **$1.66** | **$0.63** | $7.99 (1 TB minimum) | $3.20 | $5.00 | $5.00 (minimum) |
| **1 TB stored, 1 TB egress** | **$14.85** | **$18.31** | **$6.88** | **$7.99** | $113.00 | $20.00 | $14.00 |
| **1 TB stored, 10 TB egress** | **$14.85** | **$18.31** | **$76.88** | Not within fair use (10× stored) | $923.00 | $109.76 | $77.00 |
| **10 TB stored, 10 TB egress** | **$149.85** | **$184.81** | **$69.43** | **$78.03** | $1,130.00 | $289.76 | $140.00 |

How the figures are built:

- **R2**: billable storage = GB − 10 free, at $0.015 (or $0.0185); 1 million writes and 10 million reads are inside the free tier, egress is $0. For 10 TB stored, (10,000 − 10) × $0.015 = $149.85.
- **B2**: storage = (GB − 10) × $0.00695; egress beyond 3× stored at $0.01/GB. For 1 TB stored and 10 TB egress: $6.88 + (10,000 − 3,000) × $0.01 = $76.88.
- **Wasabi**: the greater of actual storage at $7.99/TB and the 1 TB minimum; egress is free only if monthly egress ≤ active storage. 10 TB stored = $78.03 after dividing $7.99 per 1,024 GB.
- **S3**: GB × $0.023; $0.005 per 1,000 writes; $0.0004 per 1,000 reads; egress (GB − 100) × $0.09.
- **Spaces**: $5 + (GB − 250) × $0.02 if above 250 GiB, plus (egress − 1,024) × $0.01 if above 1 TiB.
- **Storj**: GB × $7/1,000 + egress GB × $7/1,000, with a $5 floor.

### A read-heavy asset workload: 100,000 images of 100 KB, read 10 million times a day

| Provider | Monthly bill | Why |
| --- | --- | --- |
| **Backblaze B2** | **$0.00** | 10 GB stored is inside the free 10 GB; API calls are free |
| **Wasabi** | $7.99 | 10 GB is billed at the 1 TB minimum |
| **DigitalOcean Spaces** | $5.00 | Under the 250 GiB and 1 TiB allowance |
| **Storj** | $5.00 | $5 minimum |
| **Cloudflare R2** | **$104.40** | 300 million reads a month, 10 million free, 290 million at $0.36/million (storage free) |
| **AWS S3** | **$120.73** | 300 million GETs at $0.0004/1,000 = $120, plus $0.23 storage and $0.50 writes |

This is the workload where the "storage price" table misleads most: the cheapest storage (B2, $0.00695/GB) and the most expensive (S3, $0.023/GB) are both irrelevant, because reads decide the bill.

## What actually decides a micro-SaaS storage bill

1. **Egress ratio.** If downloads are less than three times storage (B2), less than storage (Wasabi) or zero (R2), the egress line is $0. Above those thresholds, S3 and Storj charge per GB.
2. **The minimum.** Wasabi's 1 TB minimum turns a 20 GB project from $0.16 into $7.99; Storj's $5 floor does the same to a $1.40 bill; Spaces sells everything in $5 blocks.
3. **Minimum duration and early deletion.** Wasabi (90 days) and R2 Infrequent Access (30 days) bill deleted objects for the rest of the period. Wasabi's minimum object size is 4 KB, Storj's 50 kB — many small files cost more than their size.
4. **Operations.** R2 bills reads at $0.36/million and writes at $4.50/million after the free tier; S3 at $0.0004 and $0.005 per 1,000. A chatty app that lists objects or calls `HeadObject` on every request can spend more on Class B operations than on storage.
5. **The 2027 change.** R2's Standard storage rises 23% ($0.015 to $0.0185) for new subscriptions from 1 January 2027. On 1 TB stored that is $14.85 → $18.31 a month.
6. **Migration cost.** Migration into R2 (Super Slurper, Sippy) is free to use but you pay for the Class A operations it makes and for whatever your source bucket charges for reads; moving off S3 also incurs S3 egress if you copy the data out over the internet.

## Related guides

Our other micro-SaaS cost guides: [VPS and cloud hosting pricing in December 2026](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [managed database pricing in December 2026](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/), [image CDN and optimisation pricing in December 2026](/blog/image-cdn-image-optimisation-pricing-december-2026-cloudflare-images-cloudinary-imgix-imagekit/), [cloud backup and storage in December 2026](/blog/cloud-backup-storage-pricing-december-2026-backblaze-idrive-pcloud-arq-proton-drive/), [transactional email pricing in December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [domain registrar and DNS pricing in December 2026](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/), [authentication pricing in December 2026](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/) and [PaaS hosting in December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/).

## Sources

- Cloudflare, [R2 pricing](https://developers.cloudflare.com/r2/pricing/) — Standard $0.015 rising to $0.0185/GB-month (new subscriptions 1 January 2027, existing 15 March 2027), Infrequent Access $0.01, Class A $4.50/million, Class B $0.36/million, free tier 10 GB/1M/10M, rounding, billing examples, 100,000 buckets; checked 2026-12-25.
- Cloudflare, [R2 pricing changelog, 8 December 2026](https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/) — announcement of the Standard storage price change; checked 2026-12-25.
- Backblaze, [B2 Cloud Storage pricing](https://www.backblaze.com/cloud-storage/pricing) — $6.95/TB/month billed by byte-hour, first 10 GB free, egress free to 3× then $0.01/GB, Class A/B/C free, Class D $0.004/10,000 after 2,500/day, no minimum file size or duration, B2 Overdrive from $15/TB; checked 2026-12-25.
- Backblaze, [Transaction pricing](https://www.backblaze.com/cloud-storage/transaction-pricing) — Class D rate; checked 2026-12-25.
- Wasabi, [Hot Cloud Storage pricing](https://wasabi.com/pricing) and [pricing FAQ](https://wasabi.com/pricing/faq) — $7.99/TB/month, 1 TB minimum monthly charge, 90-day minimum duration, 4 KB minimum object, free egress within fair use, RCS 25 TB+, trial limits, $7.99 ÷ 1,024 GB basis; checked 2026-12-25.
- Wasabi, [May 2026 pricing change notice](https://docs.wasabi.com/docs/may-2026-wasabi-pricing) — $6.99 to $7.99 from 1 July 2026; checked 2026-12-25.
- Wasabi, [Product terms](https://wasabi.com/product-terms) — Pay as You Go and Commit terms, 90-day minimum storage duration, egress fair-use condition; checked 2026-12-25.
- Amazon Web Services, [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) and the [S3 price list API (us-east-1, publication 14 December 2026)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.csv) — Standard $0.023/$0.022/$0.021 per GB-month, $0.005 per 1,000 PUT, $0.0004 per 1,000 GET, 100 GB free egress then $0.09/GB; checked 2026-12-25.
- CostGoat, [S3 storage pricing (December 2026)](https://costgoat.com/pricing/amazon-s3) — storage-class table: Standard-IA $0.0125, Glacier Instant Retrieval $0.004, Glacier Flexible Retrieval $0.0036, Deep Archive $0.00099; checked 2026-12-25.
- DigitalOcean, [Spaces object storage pricing](https://www.digitalocean.com/pricing/spaces-object-storage) and [Spaces pricing documentation](https://docs.digitalocean.com/products/spaces/details/pricing/) (last verified 17 November 2026) — $5/month, 250 GiB, 1 TiB transfer, $0.02/GiB extra storage, $0.01/GiB extra transfer, cold storage $0.007/GiB, retrieval $0.01/GiB, CDN included; checked 2026-12-25.
- Storj, [Pricing](https://www.storj.io/pricing/) and [Object storage pricing from 1 July 2026](https://storj.dev/dcs/pricing/simplified) — Standard $7/TB storage, Advanced $10/TB, egress $7/TB, 30-day minimum, 50 kB minimum object, $5 monthly minimum, 25 GB 30-day trial; checked 2026-12-25.
