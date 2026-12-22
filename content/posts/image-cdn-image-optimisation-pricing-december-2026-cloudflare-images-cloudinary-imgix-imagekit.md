---
title: "Image CDN and optimisation pricing in December 2026: ImageKit $14 and Cloudflare Images $15 for a 5,000-image site — imgix $75 and Cloudinary $99, and $65 to $249 at 10,000 images"
description: "Cloudflare Images has no base fee: 5,000 unique transformations free, then $0.50 per 1,000, $5 per 100,000 images stored and $1 per 100,000 delivered. Cloudinary sells one credit pool (1,000 transformations or 1 GB storage or 1 GB bandwidth) from $99 ($89 yearly) for 225 credits; imgix starts at $25 for 100 credits with no free tier; ImageKit is $9 for 40 GB bandwidth with unlimited transformations. Two worked sites: 5,000 images/50 GB/20,000 transformations and 10,000 images/250 GB/100,000 transformations."
slug: image-cdn-image-optimisation-pricing-december-2026-cloudflare-images-cloudinary-imgix-imagekit
date: 2026-12-22
tags: image cdn, image optimisation, SaaS pricing, Cloudflare Images, Cloudinary, imgix, ImageKit
---

Every image CDN promises smaller files and faster pages, but their pricing pages count different things. **Cloudflare Images** charges per unique transformation, per 100,000 images stored and per 100,000 delivered. **Cloudinary** puts transformations, storage and delivery into one credit pool. **imgix** sells credit bundles that are drained by renders, delivery bandwidth and cache management. **ImageKit** sells bandwidth and storage only, with transformations unmetered.

The result for the same website can differ by 7×. For a content site with **5,000 stored images, 50 GB of delivery a month (about 250,000 image deliveries at 200 KB each), 20,000 unique transformations and 2 users**, ImageKit costs **$14 a month** and Cloudflare Images **$15**, while imgix is **$75** and Cloudinary **$99**. Scale that to **10,000 images, 250 GB of delivery (1.25 million deliveries), 100,000 unique transformations and 5 users** and the range is **$65 to $249**.

All prices are US-dollar list prices, excluding tax, from each vendor's own pricing or documentation page checked on **22 December 2026**. The 200 KB average image is an assumption for the delivery count; your own average decides the delivery meter.

## What each vendor actually meters

| | Cloudflare Images | Cloudinary | imgix | ImageKit |
| --- | --- | --- | --- | --- |
| Free tier | 5,000 unique transformations/mo; 5,000 is also included on paid | 25 credits/mo (3 users) | None — 30-day trial | 20 GB bandwidth + 3 GB storage/mo, 2 users, no custom domain |
| Entry paid price | Usage-based: $0.50 per 1,000 unique transformations after 5,000; $5 per 100,000 stored/mo; $1 per 100,000 delivered/mo | **Plus $99/mo** ($89 yearly), 225 credits | **Starter $25/mo** ($250/yr), 100 credits | **Lite $9/mo**, 40 GB bandwidth, 10 GB storage |
| Transformation meter | $0.50 per 1,000 unique transformations/month (format and quality excluded from uniqueness) | 1,000 transformations = 1 credit | Standard render 1 credit per 500 renders; advanced 1 per 50; premium 1 per render | Unlimited, unmetered on all plans |
| Storage meter | $5 per 100,000 images stored/month (increments of $5) | 1 GB managed storage = 1 credit | 2 credits per GB per month (cache storage and metadata) | Free 3 GB; Lite 10 GB then $0.10/GB; Pro 225 GB then $0.09/GB |
| Delivery meter | $1 per 100,000 images delivered/month (HTTP 200, over 1 KB) | 1 GB image bandwidth = 1 credit; 2 GB video bandwidth = 1 credit | 1 credit per GB | Free 20 GB; Lite 40 GB then $0.50/GB; Pro 225 GB then $0.45/GB |
| Custom domain | Included with Images (custom domain on your zone) | Advanced ($249/mo, $224 yearly) and above (CNAME) | Included | Pro ($89/mo) and above |

## Scenario A: 5,000 images, 50 GB delivery, 20,000 transformations

Assume **5,000 stored images averaging 2 MB (10 GB), 50 GB of image delivery (250,000 deliveries at 200 KB each), 20,000 unique transformations a month, and 2 users**.

| Vendor | The maths | Monthly cost |
| --- | --- | --- |
| **ImageKit** | Lite $9 covers 40 GB; 10 GB overage × $0.50 = $5; storage 10 GB is within the 10 GB included | **$14.00** |
| **Cloudflare Images** | Transformations: (20,000 − 5,000) ÷ 1,000 × $0.50 = $7.50; storage: 1 × $5 block; delivery: 250,000 ÷ 100,000 × $1 = $2.50 | **$15.00** |
| **imgix** | Delivery 50 credits + management 10 GB × 2 = 20 credits + standard renders 20,000 ÷ 500 = 40 credits = **110 credits**. Starter's 100 credits is 10 short, so the next bundle is Basic (375 credits) | **$75.00** |
| **Cloudinary** | Transformations 20 credits + storage 10 credits + bandwidth 50 credits = **80 credits**. Free has 25; Plus has 225 | **$99.00** ($89 yearly) |

The interesting result is at the top: **ImageKit is $1 cheaper than Cloudflare Images** at this size, because Cloudflare's $5 storage block and per-transformation fee outweigh ImageKit's $5 bandwidth overage. imgix jumps to $75 not because the workload is expensive but because 110 credits cross the 100-credit Starter boundary by 10 credits. Cloudinary's Plus plan is $99 because 80 credits exceeds the 25 free credits by a wide margin.

## Scenario B: 10,000 images, 250 GB delivery, 100,000 transformations

Now assume **10,000 images averaging 2 MB (20 GB), 250 GB of delivery (1.25 million deliveries at 200 KB), 100,000 unique transformations a month, and 5 users**.

| Vendor | The maths | Monthly cost |
| --- | --- | --- |
| **Cloudflare Images** | Transformations: (100,000 − 5,000) ÷ 1,000 × $0.50 = $47.50; storage: 1 × $5 block (up to 100,000 images); delivery: 1.25 million ÷ 100,000 × $1 = $12.50 | **$65.00** |
| **ImageKit** | Pro $89 covers 225 GB; 25 GB overage × $0.45 = $11.25; storage 20 GB within 225 GB; 5 users included | **$100.25** |
| **imgix** | Delivery 250 credits + management 20 GB × 2 = 40 credits + renders 100,000 ÷ 500 = 200 credits = **490 credits**. Basic has 375, so Midrange (830 credits) | **$150.00** ($1,500/yr) |
| **Cloudinary** | Transformations 100 credits + storage 20 credits + bandwidth 250 credits = **370 credits**. Plus's 225 is short; Advanced has 600 | **$249.00** ($224 yearly) |

At 100,000 unique transformations, Cloudflare's per-transformation rate becomes the dominant line — $47.50 of the $65 — but it is still the cheapest of the four because it does not charge per gigabyte of bandwidth. Cloudinary's credit pool of 370 credits is 60% of the Advanced plan's 600; the jump from Plus ($99) to Advanced ($249) is the price of crossing 225 credits.

## Cloudflare Images: per-unit pricing with a free transformation floor

Cloudflare's [Images pricing documentation](https://developers.cloudflare.com/images/pricing/) says:

- **Free plan:** up to **5,000 unique transformations** a month. Above that, cached transformations keep serving but new transformations return error `9422`, and you are not charged.
- **Images Paid:** first 5,000 unique transformations included, then **$0.50 per 1,000 unique transformations** a month.
- **Images Stored:** **$5 per 100,000 images stored** a month, purchased in increments of $5. Only uploaded images count; defining variants does not.
- **Images Delivered:** **$1 per 100,000 images delivered** a month. Only HTTP 200 responses larger than 1,024 bytes are billed.

The unique-transformation rule is generous: repeated requests for the same source image with the same parameters in the same calendar month count once, and **format and quality settings are excluded** when deciding whether a transformation is unique. Serving one image as AVIF, WebP and JPEG is one unique transformation, not three. On the other hand, every distinct width or crop is its own unique transformation: 10,000 images in 10 sizes is 100,000 unique transformations.

Two nuances matter for the bill. First, if you optimise images stored **outside** Cloudflare Images (for example in R2 or your own origin), you pay **only** the transformation meter but not Images Stored or Images Delivered; R2 storage is billed separately (its standard rate is due to rise to $0.0185 per GB-month on 1 January 2027, according to Cloudflare's docs). Second, the docs describe Images Paid with those three meters and no base fee; some third-party calculators say a $5/month Workers Paid plan is needed once you exceed the free transformation tier, which we could not confirm on Cloudflare's own Images pricing page.

## Cloudinary: one credit pool for everything

Cloudinary's [pricing page](https://cloudinary.com/pricing) sells monthly credits where **1 credit = 1,000 transformations, 1 GB managed storage or 1 GB image bandwidth** (and 2 GB of video bandwidth). Every service draws from the same pool, so a busy site can run out of credits without any single meter looking large.

| Plan | Monthly | Yearly (per month) | Credits/mo | Users / accounts |
| --- | --- | --- | --- | --- |
| Free | $0 | — | 25 | 3 users / 1 account |
| **Plus** | **$99** | **$89** | 225 | 3 users / 2 accounts |
| **Advanced** | **$249** | **$224** | 600 | 5 users / 3 accounts |
| Enterprise | Custom | Custom | Custom | Custom |

Custom domain (CNAME) support starts on **Advanced** ($249 monthly, $224 yearly); Plus does not include it. Enterprise adds multi-CDN, SLAs and a designated success manager. Because transformations, storage and bandwidth all share the pool, a site that stores 100 GB and serves 500 GB a month uses 600 credits before any transformations — it is already at the Advanced ceiling.

## imgix: credit bundles, no free tier, and a 100-credit cliff

imgix's [pricing page](https://imgix.com/pricing) sells bundles of monthly credits with a **30-day free trial** and no free plan. Annual billing is cheaper per credit (the page says save 17% or two months free):

| Bundle | Monthly | Annual | Credits/mo | Monthly per credit | Up to media | Up to delivery |
| --- | --- | --- | --- | --- | --- | --- |
| Starter | **$25** | $250/yr | 100 | $0.25 | 50 GB | 100 GB |
| Basic | **$75** | $750/yr | 375 | $0.20 | 187.5 GB | 375 GB |
| Midrange | **$150** | $1,500/yr | 830 | $0.18 | 415 GB | 830 GB |
| Growth | **$300** | $3,000/yr | 1,875 | $0.16 | 937.5 GB | 1,875 GB |
| Growth Plus | **$500** | $5,000/yr | 3,570 | $0.14 | 1,785 GB | 3,570 GB |

Credits are consumed by three things ([credit consumption guide](https://www.imgix.com/credit-consumption), [transformation reference](https://www.imgix.com/api-model-categories/transformation)): **delivery at 1 credit per GB**, **management (image cache storage and metadata) at 2 credits per GB per month**, and transformations — **1 credit per 500 standard renders**, 1 per 50 advanced renders (Cloud Vision, animated GIF), 1 per render for premium AI renders (background removal, super resolution, generative fill). Credits refresh monthly on monthly bundles and once a year on annual contracts.

That 2-credit cache management charge is the one people forget: a 10 GB media working set costs 20 credits a month before any traffic. In Scenario A it is what pushes the workload from 90 credits to 110, over the Starter bundle.

## ImageKit: bandwidth and storage only, transformations unlimited

ImageKit's [plans page](https://imagekit.io/plans/) is the simplest meter of the four: bandwidth and DAM storage, with image transformations unlimited and unmetered on every plan.

| Plan | Monthly | Bandwidth | Storage | Users | Custom domain |
| --- | --- | --- | --- | --- | --- |
| Forever free | $0 | 20 GB/mo | 3 GB fixed | 2 | No |
| **Lite** | **$9** | 40 GB/mo, then $0.50/GB | 10 GB, then $0.10/GB | 3 | No |
| **Pro** | **$89** | 225 GB/mo, then $0.45/GB | 225 GB, then $0.09/GB | 5 ($9/user after) | 1 included ($9/domain after) |
| Enterprise | Custom | Custom | Custom | Custom | Custom |

Lite allows bandwidth and storage overage; the free plan's 20 GB and 3 GB are fixed monthly limits (Lite adds overage billing). The **Pro plan is the first with a custom domain** — a real cost if you need `images.yourdomain.com` on the $9 plan. Video processing units and extensions have their own allowances (500 and 650 on Free/Lite; 5,000 and 4,000 on Pro). Prepaying $500–$5,000 earns a 15% discount.

## The traps that change the bill

- **Unique transformations, not requests.** Cloudflare's deduplication makes repeated hits free within a month. If you generate a new crop or width for every request, the transformation meter becomes the bill; if you cache variants, it does not.
- **Bandwidth vs delivery count.** Cloudflare counts image deliveries (not GB), so heavy images are free to deliver under 1 KB-agnostic counting; ImageKit and imgix count GB delivered, so image compression directly reduces the bill. A site serving 5 MB hero images is much cheaper on Cloudflare and much more expensive on ImageKit.
- **Storage blocks.** Cloudflare's storage is sold in $5 blocks of up to 100,000 images, so a 10,000-image library still pays $5 a month; R2 storage (outside Images) is metered per GB and is usually pennies at that size.
- **Cache management.** imgix bills 2 credits per GB of cached media per month; Cloudinary bills 1 credit per GB of managed storage. Both are recalculated monthly.
- **Custom domain thresholds.** ImageKit's custom domain starts at Pro ($89), Cloudinary's at Advanced ($249), while Cloudflare and imgix include it. For a small site that needs a branded image URL, that alone can flip the ranking.

## Which one fits

| If you… | Likely best value | Why |
| --- | --- | --- |
| Have a small blog with < 20 GB bandwidth and don't need a custom domain | **ImageKit Free** | 20 GB bandwidth, 3 GB storage, unlimited transformations |
| Have a small site with 5,000 images / 50 GB and no custom domain | **ImageKit Lite $14** or **Cloudflare Images $15** | $1 apart at 50 GB; Cloudflare includes a custom domain and opens up at higher bandwidth, ImageKit's custom domain needs Pro ($89) |
| Serve heavy traffic (250 GB+) with many variations | **Cloudflare Images $65** | No per-GB delivery charge; transformation cost is predictable |
| Already hold media in an S3/R2 bucket and want usage-only billing | **Cloudflare Images (remote)** | Pay only $0.50 per 1,000 unique transformations after 5,000 |
| Need one invoice for transformations, storage, delivery and video | **Cloudinary** | Single credit pool, 225 credits from $99 ($89 yearly) |
| Want a traditional CDN with predictable credit bundles | **imgix** | Starter $25 for 100 credits; annual saves ~17% |

## What we did not verify

We did not upload or serve images through any of these services, and the 200 KB average image size is an assumption used to convert GB into image deliveries. Cloudflare's docs phrase delivery and storage per 100,000 images; our delivery figures assume linear per-image billing, while storage is counted in $5 blocks as the docs state. We could not confirm on Cloudflare's own pages whether a $5/month Workers Paid plan is required above the free Images tier (third-party calculators say it is). On imgix's pricing page the Growth Plus per-credit line prints "$0.12" before "$0.14"; the arithmetic ($500 ÷ 3,570 = $0.14 monthly; $5,000 ÷ 12 ÷ 3,570 = $0.12 annual) is what we used. Video delivery, AI add-ons and enterprise discounts are out of scope. Prices exclude tax and currency conversion.

## Sources

- Cloudflare, [Images pricing](https://developers.cloudflare.com/images/pricing/) — free 5,000 unique transformations, paid rates $0.50/1,000 transformations, $5/100,000 stored, $1/100,000 delivered, uniqueness rules, R2 note; checked 22 December 2026.
- Cloudinary, [Pricing and Plans](https://cloudinary.com/pricing) — Free 25 credits, Plus $99/$89 with 225 credits, Advanced $249/$224 with 600 credits, credit definitions, custom domain on Advanced; checked 22 December 2026.
- imgix, [Pricing](https://imgix.com/pricing) — Starter $25/$250, Basic $75/$750, Midrange $150/$1,500, Growth $300/$3,000, Growth Plus $500/$5,000, credit allowances, 30-day trial; checked 22 December 2026.
- imgix, [Credit Consumption Guide](https://www.imgix.com/credit-consumption) and [Image Transformation reference](https://www.imgix.com/api-model-categories/transformation) — delivery 1 credit/GB, management 2 credits/GB/month, 1 credit per 500 standard renders; checked 22 December 2026.
- ImageKit, [Pricing plans](https://imagekit.io/plans/) — Free 20 GB/3 GB, Lite $9 with 40 GB, Pro $89 with 225 GB and custom domain, overage rates; checked 22 December 2026.

If you are choosing where the original files live, our [VPS and cloud hosting pricing guide](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/) and [cloud storage pricing guide](/blog/cloud-storage-pricing-december-2026-google-one-icloud-onedrive-dropbox/) cover the storage and server side. For AI image editing billed per image, see [background removal API pricing](/blog/background-removal-api-cost-2026-photoroom-pixelcut-bria-leonardo-removebg/).
