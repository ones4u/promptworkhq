---
title: "Background removal APIs in December 2026: Bria at $0.018 and Photoroom at $0.02 an image — what 1,000, 10,000 and 100,000 cutouts cost, and where remove.bg and Clipdrop went"
description: "Bria's pay-as-you-go Background Removal API lists $0.018 per image ($0.025 with a prompt); Photoroom's Remove Background API is $0.02 per image ($20 for 1,000) with a $100 Plus plan for AI edits; Pixelcut sells $0.01 credits at 2 credits per removal (5 with shadow), so $0.02 each — but its fixed monthly tiers mean 1,000 removals lands on the $50 plan. remove.bg's pricing page now redirects to Canva and its API page to Leonardo.AI (documented cost $0.1047 a call), and Clipdrop shows no self-serve price. Full cost tables for 100 to 100,000 images, with and without shadows, and the vendor-page disagreement over Pixelcut's credit cost."
slug: background-removal-api-cost-2026-photoroom-pixelcut-bria-leonardo-removebg
date: 2026-12-19
tags: background removal API, Photoroom, Pixelcut, Bria, Leonardo, remove.bg, pricing
---

The listed price of an AI background removal in December 2026 is between **$0.018 and $0.02 an image** — and then there is **Leonardo's remove-bg model at $0.1047 a call**, the successor to remove.bg. At the cheap end, **Bria** charges **$0.018 per image** (or **$0.025 with a prompt**) on a pay-as-you-go account with no subscription; **Photoroom** sells its Remove Background API at **$0.02 per image** on a **$20 a month** Basic plan for 1,000 images; and **Pixelcut** sells **$0.01 credits** and consumes **2 credits per background removal** — also **$0.02** — or **5 credits ($0.05) with a shadow**.

The headline rate is not always what a month costs, because Pixelcut and Photoroom sell fixed plans and credits. A workload of exactly **1,000 removals** in a month fits Pixelcut's $10 plan (1,000 credits = 500 removals) only twice, so it lands on the **$50 plan** (5,000 credits = 2,500 removals). Photoroom's displayed plan at 1,000 images is **$20**. And if you need an AI shadow in the same call, the price roughly doubles: Bria's product shadow is another **$0.018**, Pixelcut's with-shadow removal is **$0.05**, and Photoroom's **Plus** Image Editing API is **$0.10 an image** ($100 per 1,000).

Meanwhile the old default, **remove.bg**, no longer has a public rate card: on 19 December 2026 **remove.bg/pricing returns a 301 redirect to canva.com/pricing** (tagged `remove_bg_sunsetting` in the URL), and **remove.bg/api redirects to docs.leonardo.ai/docs/remove-bg**. **Clipdrop's** pricing page lists features but no readable price ("-- per month") and routes enquiries to a Jasper email address.

Everything below was read from the vendors' own pricing pages and documentation on **19 December 2026**. Where a vendor's own pages disagree with each other or with a rival's blog, that is stated in the text.

## The providers at a glance

| Provider | Product | Pricing model | List price per background removal | 1,000 images at list | Free / trial |
| --- | --- | --- | --- | --- | --- |
| **Bria** | Background Removal API (RMBG) | Pay-as-you-go, per image, no subscription | **$0.018** ($0.025 with prompt) | **$18** | 100 free generations; 10 requests/min |
| **Photoroom** | Remove Background API (Basic plan) | Monthly plan sized in images | **$0.02** | **$20** (the 1,000-image plan) | 1,000 sandbox calls a month (watermarked) |
| **Pixelcut** | Background Removal API | Monthly credit plans ($0.01/credit) | **$0.02** (2 credits); $0.05 with shadow (5 credits) | **$50 plan** (5,000 credits = 2,500 removals; list rate $20) | No free allowance stated on the pricing page |
| **Leonardo (remove.bg successor)** | `remove-bg` model via Leonardo REST API | Per generation, prepaid credits | **$0.1047** per call (cost shown in the API doc example) | **$104.70** | None stated on the doc page |
| **Clipdrop** | Background Removal (now under Jasper) | No self-serve price shown | **Not published** | — | Free tier: background removal 20 per 24 h |
| **remove.bg** | Legacy consumer service | Pricing page redirects to Canva | **No longer listed** | — | — |

## Bria: $0.018 an image, no monthly minimum

Bria's pricing page has a Free tier (100 free generations, no card, all models by API/MCP/SDK, 10 requests a minute, queue-based latency) and a **Pay-as-you-go** tier that starts from **$0.018 per generation**, with no generation cap, 60 requests a minute and priority queue latency. Enterprise is custom pricing with on-prem or bring-your-own-cloud deployment.

From Bria's API price list (image editing):

| Bria API | Price |
| --- | --- |
| **Background Removal** | **$0.018 per image** ($0.025 with prompt) |
| Guided Background Removal | $0.025 per image |
| Background Generation | $0.032 per image |
| Eraser | $0.032 per image |
| Erase Foreground | $0.05 per image |
| Gen Fill | $0.032 per image |
| Image Expansion | $0.032 per image |
| Increase Resolution | $0.032 per image |
| Enhance | $0.032 per image |
| Product Cut Out | $0.025 per image |
| Product Shadow | $0.018 per image |
| Product Packshot | $0.03 per image |
| Lifestyle by Text / by Image | $0.032 per image |
| Virtual Try-On | $0.032 per image |
| Video Background Removal | $0.04 per second |
| Streaming Video Background Removal | $0.0225 per second |

Bria is the only provider here with a flat per-image rate and no monthly plan to size. Its rate is the lowest of the published per-image prices: $18 per 1,000, $180 per 10,000 and $1,800 per 100,000, all at $0.018. A product cutout with a shadow — Background Removal $0.018 + Product Shadow $0.018 — comes to **$0.036 an image**, or **$36 per 1,000**.

One note on the free tier: Bria's page says the Free trial gives 100 free API calls/generations and full access to the platform. For comparison, its Pay-as-you-go page also notes capped standard indemnification, whereas unlimited IP indemnification is an Enterprise feature.

## Photoroom: $20 a month for 1,000 removals, $100 for AI edits

Photoroom's API pricing page opens with a slider: "How many images do you process per month?" At the default **1,000 images**, it shows:

| Plan at 1,000 images/month | Price | API |
| --- | --- | --- |
| **Basic** | **$20/month** | Remove Background API: remove background, crop or resize, colour backgrounds, green screen despill, uncertainty scoring |
| **Plus** | **$100/month** | Image Editing API: everything in Basic plus AI backgrounds, AI shadows, AI expand, ghost mannequin, virtual try-on, product staging and more |
| **Enterprise** | Let's talk | Annual commitment; access to all APIs; volume-based discounts; visual QA; image to video; enterprise guarantee |

The resulting list rates are **$0.02 per image on Basic** and **$0.10 per image on Plus** at the 1,000-image tier. Photoroom's Remove Background API page repeats the $0.02 figure: "One API call removes the background in under a second, for $0.02 per image."

Rules from the page that affect the bill:

- **Sandbox is free but watermarked.** Up to **1,000 free calls a month** on the Image Editing API in sandbox mode, no card; production calls return the clean image.
- **Plans mix.** If you are on the Basic plan and make a Plus call, you are charged the Plus price of **$0.10 per image**. If you are on Plus and call Remove Background, you are charged the Basic price of **$0.02**.
- **Basic file limits:** input PNG, JPEG, WEBP or HEIC, up to 50 MB and 6,000 px on the widest side; output PNG (default, transparent), JPEG or WEBP. **Plus limits:** recommended up to 25 megapixels; max 30 MB and 5,000 px on the widest side (larger images are resized down to 5,000 px).
- **The app plans are separate.** Photoroom's Pro, Max and Ultra app subscriptions do **not** include any API allowance; you would subscribe to both separately.
- **No volume price table is shown.** The pricing page displays the 1,000-image configuration and sends larger volumes to Enterprise with "volume based discounts"; the page does not publish the rates at 10,000 or 100,000 images. Our figures at those volumes are the published $0.02 and $0.10 list rates multiplied out, not quoted plan prices.

## Pixelcut: $0.01 credits, 2 credits a removal, fixed monthly tiers

Pixelcut's API page states: **"One flat rate per month. Only $0.01 per credit."** Credits are sold in nine monthly tiers, and each operation consumes a fixed number of credits. For background removal the page lists **2 credits per operation, 5 with shadow**.

| Monthly plan | Credits | Background removals (2 credits each) | Removals with shadow (5 credits each) |
| --- | --- | --- | --- |
| $10 | 1,000 | **500** | 200 |
| $50 | 5,000 | **2,500** | 1,000 |
| $100 | 10,000 | **5,000** | 2,000 |
| $250 | 25,000 | **12,500** | 5,000 |
| $500 | 50,000 | **25,000** | 10,000 |
| $1,000 | 100,000 | **50,000** | 20,000 |
| $2,500 | 250,000 | **125,000** | 50,000 |
| $5,000 | 500,000 | **250,000** | 100,000 |
| $10,000 | 1,000,000 | **500,000** | 200,000 |

Every tier works out to the same **$0.02 per background removal** — the "flat rate" is flat. But because the tiers are fixed sizes, the plan you must buy for a given workload can cost more than the work itself:

- **100 removals** need 200 credits → the **$10** plan (1,000 credits, up to 500 removals) is the minimum: **$0.10 per image** for that small month.
- **1,000 removals** need 2,000 credits → the **$50** plan (up to 2,500 removals): **$0.05 per image** of actual work.
- **10,000 removals** need 20,000 credits → the **$250** plan (up to 12,500): **$0.025 per image**.
- **100,000 removals** need 200,000 credits → the **$2,500** plan (up to 125,000): **$0.025 per image**.

Other Pixelcut operations and their credit costs on the same page:

| Operation | Credits | Cost at $0.01/credit |
| --- | --- | --- |
| Background Removal | 2 (5 with shadow) | $0.02 ($0.05 with shadow) |
| Product Photo | 5 | $0.05 |
| Image Upscaler | 2 at 2×, 4 at 4× | $0.02 / $0.04 |
| Generate Background | 4 | $0.04 |
| Try-On | 10 | $0.10 |
| Outpaint | 5 | $0.05 |
| Inpaint | 3 (5 in generative mode) | $0.03 / $0.05 |
| Video Background Removal | 1 per 30 frames | $0.01 per 30 frames |
| Looping Video | 8/16/32 per second at 480p/768p/1080p | $0.08 / $0.16 / $0.32 per second |

### A vendor-page disagreement worth knowing

A **Bria blog post** comparing background removal API prices (updated 1 December 2026) states that Pixelcut "charges 5 credits per background removal, so a $0.01 credit is a $0.05 removal." **Pixelcut's own pricing page**, read on 19 December 2026, says **2 credits per operation, 5 with shadow**, with "up to 500 operations" on the 1,000-credit monthly plan — which is 2 credits per operation, not 5. The $0.05 applies only to the with-shadow option. Our tables use Pixelcut's own page. (The same Bria blog also quoted Photoroom Basic at $0.02, Bria RMBG 3.0 at $0.018 and Leonardo at $0.1047, which match those vendors' own pages.)

## remove.bg and Clipdrop: the old budget lines have moved

If you are still budgeting from a remove.bg or Clipdrop rate card, check where those pages point now.

**remove.bg:**

- `https://www.remove.bg/pricing` → **HTTP 301** to `https://www.canva.com/pricing/?utm_source=removebg&utm_medium=acquisitions&utm_campaign=remove_bg_sunsetting`.
- `https://www.remove.bg/api` → **HTTP 301** to `https://docs.leonardo.ai/docs/remove-bg?utm_source=removebg&utm_medium=acquisitions&utm_campaign=remove_bg_sunsetting`.

Both redirects were checked on 19 December 2026. The pricing page no longer lists remove.bg prices at all; Canva's pricing page shows Canva Pro, Business and Enterprise in the visitor's local currency.

**Leonardo's remove-bg model.** The Leonardo documentation page that remove.bg's API link now lands on describes a `remove-bg` model on Leonardo's REST API (Sync and Async endpoints), with parameters including a `type` hint (person, product, car, animal, graphic, transportation, other), `shadow_type` (none, drop, 3d, car), `shadow_opacity` 0–100, `semi transparency` (default true), crop and format. Its sample Sync API response shows a cost of **`{"amount": "0.1047", "unit": "DOLLARS"}`** for one generation. That is **$104.70 per 1,000 images**, 5.82 times Bria's $0.018 list price. No free allowance or volume tiers are stated on the documentation page; treat $0.1047 as the documented example cost, not a quoted plan price.

**Clipdrop:**

- The pricing page (`clipdrop.co/pricing`) is still live (HTTP 200) and shows a **Free** tier with **Background Removal 20/24h**, Text to Image, Uncrop, Image Upscaler x2 20/24h, Cleanup 20/24h, Relight 20/24h and Text Remover 50/24h, plus a paid tier with **1,000/24h** limits per tool (high-resolution 1,000/24h, text to image 1,000/24h, and so on).
- But the price area renders as **"-- per month"** with no figure, and the page's only contact route is an email address at **jasper.ai** (Clipdrop is part of Jasper). `clipdrop.co/api` returns **HTTP 404**. There is no self-serve rate card to quote, so we have not put a per-image price in the tables.

## Cost at volume: 100 to 100,000 images

Pure background removal, list rates. Photoroom at 10,000+ and Pixelcut at each tier are flagged where the number is an extrapolation or a plan size rather than a quoted price.

| Images per month | Bria ($0.018) | Photoroom Basic ($0.02) | Pixelcut (2 credits, $0.01/credit) | Leonardo remove-bg ($0.1047) |
| --- | --- | --- | --- | --- |
| **100** | **$1.80** | **$2.00** | $10 plan (covers 500) — $0.10/image of work | **$10.47** |
| **1,000** | **$18.00** | **$20.00** (the 1,000-image plan) | $50 plan (covers 2,500) — $0.05/image of work | **$104.70** |
| **10,000** | **$180.00** | **$200.00** at the $0.02 rate (Enterprise for the actual quote) | $250 plan (covers 12,500) — $0.025/image of work | **$1,047.00** |
| **100,000** | **$1,800.00** | **$2,000.00** at the $0.02 rate (Enterprise for the actual quote) | $2,500 plan (covers 125,000) — $0.025/image of work | **$10,470.00** |

And the same workload with an **AI shadow** per image:

| Images per month | Bria (removal $0.018 + shadow $0.018) | Pixelcut (5 credits with shadow) | Photoroom Plus (Image Editing API, $0.10) | Leonardo (shadow parameter, documented call cost $0.1047) |
| --- | --- | --- | --- | --- |
| **1,000** | **$36.00** | **$50 plan** (5,000 credits = 1,000 with shadow) | **$100.00** (1,000-image plan) | $104.70 |
| **10,000** | **$360.00** | **$500 plan** (50,000 credits = 10,000 with shadow) | **$1,000.00** at the $0.10 rate (Enterprise quote above 1,000-image plan) | $1,047.00 |

The shape of the answer: for cutouts alone, Bria's $0.018 is the lowest published list price, 10% below Photoroom's $0.02 and 82.8% below Leonardo's documented $0.1047. Photoroom at $0.02 and Pixelcut's $0.02-per-removal rate are a near tie on paper, but Pixelcut's plan granularity pushes a 1,000-removal month to $50. Once you add AI shadows or generated backgrounds, Photoroom's Plus tier at $0.10 an image is in a different bracket from its $0.02 Basic cutout, while Bria's separate shadow call ($0.018) keeps the combined price at $0.036.

## Quick checklist

1. **Start with the rate that applies to your real operation.** Bria $0.018 (removal) / $0.025 (with prompt); Photoroom Basic $0.02; Pixelcut $0.02 (2 credits) or $0.05 with shadow (5 credits); Leonardo $0.1047 documented.
2. **Match the plan tier to the month's volume.** Pixelcut's $10 plan covers 500 removals; 1,000 removals lands on the $50 plan; 10,000 on the $250 plan. Photoroom's displayed plan is $20 per 1,000 images.
3. **Add the shadow before you compare.** Bria removal + product shadow = $0.036; Pixelcut with shadow = $0.05; Photoroom Plus = $0.10.
4. **Use the free sandboxes.** Photoroom: 1,000 watermarked Image Editing API calls a month; Bria: 100 free generations (10 req/min); Pixelcut does not state a free allowance on its pricing page.
5. **Do not budget from remove.bg or Clipdrop rate cards.** remove.bg/pricing redirects to Canva, remove.bg/api to Leonardo docs; Clipdrop displays no self-serve price and points to Jasper.
6. **Check the vendor's own page when a competitor's blog quotes a credit cost.** Bria's blog says Pixelcut charges 5 credits per removal; Pixelcut's page says 2 credits (5 with shadow).
7. **Ask for an Enterprise quote above the published tier.** Photoroom sends volumes above its displayed 1,000-image plan to Enterprise; Bria is flat-rate with no published volume discount.

Prices and plan features in this guide were read from the vendors' own pages on 19 December 2026 and may change; check the vendor page at signup. This is general information, not a recommendation to buy any plan.

## Sources

- Bria, [Pricing](https://bria.ai/pricing) — Free: 100 free generations, 10 requests/minute, all models by API/MCP/SDK; Pay-as-you-go from $0.018 per generation, 60 requests/minute; Enterprise custom; API price list: Background Removal $0.018/image ($0.025 with prompt), Guided Background Removal $0.025, Background Generation $0.032, Eraser $0.032, Erase Foreground $0.05, Gen Fill $0.032, Image Expansion $0.032, Increase Resolution $0.032, Enhance $0.032, Product Cut Out $0.025, Product Shadow $0.018, Product Packshot $0.03, Lifestyle $0.032, Virtual Try-On $0.032, Video Background Removal $0.04/sec, Streaming Video Background Removal $0.0225/sec; checked 19 December 2026.
- Photoroom, [API pricing](https://www.photoroom.com/api/pricing) — at 1,000 images/month: Basic $20/month (Remove Background API), Plus $100/month (Image Editing API), Enterprise "Let's talk"; 1,000 free sandbox calls a month on the Image Editing API (watermarked); FAQ: Basic→Plus call $0.10 per image, Plus→Basic call $0.02 per image; app plans (Pro, Max, Ultra) do not include API allowance; checked 19 December 2026.
- Photoroom, [Background removal API](https://www.photoroom.com/api/remove-background) — "$0.02 per image on the Basic API plan", "You only pay for successful calls"; input PNG/JPEG/WEBP/HEIC up to 50 MB and 6,000 px; output PNG, JPEG or WEBP; checked 19 December 2026.
- Pixelcut, [API](https://www.pixelcut.ai/api) — "One flat rate per month. Only $0.01 per credit"; tiers $10/1,000 credits to $10,000/1,000,000 credits; Background Removal 2 credits per operation (5 with shadow), up to 500 operations per 1,000 credits; Product Photo 5, Upscaler 2 (2×) or 4 (4×), Generate Background 4, Try-On 10, Outpaint 5, Inpaint 3 (5 generative), Video Background Removal 1 credit per 30 frames, Looping Video 8/16/32 credits per second; checked 19 December 2026.
- Leonardo, [Remove bg API documentation](https://docs.leonardo.ai/docs/remove-bg) — remove-bg model, Sync and Async endpoints; parameters including type, shadow_type (none, drop, 3d, car), shadow_opacity, semi transparency, crop, format; sample response cost `{"amount": "0.1047", "unit": "DOLLARS"}`; reached via the remove.bg/api redirect; checked 19 December 2026.
- remove.bg — `https://www.remove.bg/pricing` returns HTTP 301 to canva.com/pricing with `utm_campaign=remove_bg_sunsetting`; `https://www.remove.bg/api` returns HTTP 301 to docs.leonardo.ai/docs/remove-bg with the same campaign; checked 19 December 2026.
- Clipdrop, [Pricing](https://clipdrop.co/pricing) — Free tier (Background Removal 20/24h, Text to Image, Uncrop, Image Upscaler x2 20/24h, Cleanup 20/24h, Relight 20/24h, Text Remover 50/24h) and paid tier with 1,000/24h limits; no price displayed ("-- per month"); contact address in the jasper.ai domain; `clipdrop.co/api` returns HTTP 404; checked 19 December 2026.
- Bria blog, [6 cheapest background removal APIs per image in 2027](https://bria.ai/blog/background-removal-api-price-per-image) (updated 1 December 2026) — competitor comparison listing Ideogram via fal $0.01, Bria RMBG 3.0 $0.018, Removal.AI $0.0183 to $0.0599, Photoroom Basic $0.02, Pixelcut $0.05, Leonardo $0.1047; its Pixelcut figure ("5 credits per background removal") conflicts with Pixelcut's own page and is noted in the text; checked 19 December 2026.
