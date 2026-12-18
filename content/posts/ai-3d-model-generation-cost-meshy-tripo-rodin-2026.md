---
title: "AI 3D model generation in December 2026: Meshy, Tripo and Rodin — what 100 textured models actually costs"
description: "Meshy sells 1,000 credits for $20 and charges 20 credits for a Meshy 6 image-to-3D, plus 10 for a texture; Tripo's Pro is $20 for 3,000 credits with HD models at 15–30 credits; Hyper3D's Rodin is $30 a month for about 60 models. Our arithmetic from each vendor's December 2026 pricing: 100 textured models is $40 on Meshy's Premium plan, $20 on Tripo's Pro plan (15-credit HD models), $60 over two months on Rodin's Creator plan or $75 in direct credits. Plus why the printed 'from $0.02 a model' and 'up to 100 assets' labels mislead."
slug: ai-3d-model-generation-cost-meshy-tripo-rodin-2026
date: 2026-12-18
tags: AI 3D, 3D model generation, Meshy, Tripo, Rodin, pricing
---

Three of the best-known image-to-3D tools — **Meshy**, **Tripo** and **Rodin (Hyper3D)** — all charge a monthly subscription that hands you a pot of credits, and all three publish credit costs that look small next to the plan price. The real price of a usable 3D asset is the plan divided by the credits one **textured** model actually consumes, and that lands very differently depending on the tool: on the vendors' own December 2026 numbers, 100 textured models costs roughly **$40 on Meshy**, **$20 on Tripo** and **$60 over two months on Rodin** (or $75 in pay-as-you-go credits).

The headline numbers on the pricing pages do not tell you that. Tripo's page opens with "**from $0.02/model**" next to a Christmas sale banner that includes bonus credits. Meshy's Pro card says "**up to 100 assets**" — true only at 10 credits each, the cost of its lightest, untextured **Meshy 6 Lite** model; a textured model costs **30–35 credits**. Rodin does not print a credit balance at all, only an "estimated output" of about 60 models on its $30 plan.

Every price, credit cost and threshold below was read from the vendor's own pricing page and help documentation on **18 December 2026**. Dollar figures are US list prices before tax; promotional offers active on that day (Meshy's Christmas sale, Tripo's "up to 60% off + 50,000 bonus credits" sale ending 26 December) are noted separately and not treated as the regular rate. For the language-model side of a 3D pipeline, see our [LLM API cost guide](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/).

## The three plans side by side

| | **Meshy** | **Tripo** | **Rodin (Hyper3D)** |
| --- | --- | --- | --- |
| Free credits | 100 credits a month (up to 10 assets) | 200 credits a month (about 13 models) | Free previews on some models; no monthly credits printed |
| Entry paid plan | **Pro $20/mo**, 1,000 credits | **Pro $20/mo**, 3,000 credits | **Creator $30/mo** (or $24/mo billed yearly), about 60 models |
| Next tiers | Premium $40 (3,000), Ultra $100 (8,000), Studio $70 (5,500 shared, seats $10/mo each) | Max $90 (25,000), Team $110/seat monthly ($49.50/seat annual, 3 seats), 90,000 shared | Business $120 (or $96/mo yearly), about 416 models; Enterprise custom |
| How a generation is charged | Credits per action (image-to-3D 10–25, texture +10, etc.) | Credits per operation (HD model 15–30, Smart Mesh 100, etc.) | Pay by result: 0.5 credit (Gen-2.5 High) or 1 credit (Extreme High); preview free at Medium and below |
| Paid-plan licence | Private, commercial, you own the output | Private, full commercial use, you own the output | Broader export and use rights; Business adds ChatAvatar commercial licence |
| API | Included on paid plans (Pro and up) | Billed separately from Studio credits | Business plan only |

## Meshy: $20 for 1,000 credits, and 10 to 35 credits a model

Meshy's **Pro** plan costs **$20 a month** for **1,000 credits**; **Premium** is **$40 for 3,000**; **Ultra** is **$100 for 8,000**; **Studio** is **$70 for 5,500 shared credits** plus **$10 a month per seat**; and Enterprise is custom. New users currently see a 50% first-month offer, and the pricing page on 18 December was showing an annual Christmas sale: Pro $12 a month for the first year ($144), Premium $20 ($240), Ultra $80 ($960) and Studio $56 ($672 for the first year, then $840 a year). Meshy's own FAQ says annual plans are normally 20% off.

The credit cost of a model depends on which model and options you pick:

| Meshy action | Credits | Notes |
| --- | --- | --- |
| Image to 3D — Meshy 6 Lite | **10** | The cheapest path; the Free plan can download only 10 of these a month |
| Image to 3D — Meshy 6, 7.1, 7.5 | **20** | Per generation |
| Image to 3D — Ultra 2K or Ultra 4K | **25** | On paid plans other than Enterprise, Meshy 7.5 and 7.1 start at Ultra 2K, so the default cost is 25 |
| Texture or Split option at generation | **+10 each** | Added to the generation cost |
| AI Texturing on an existing model | **10** (15 at 8K) | Per model |
| Add Low-Poly option at generation | **+10** | With Meshy 7.5; refunded if no low-poly is made |
| Smart Topology (T2.5 / T2) | 15 | Per generation |
| Model Edit | 20 | Per edit |
| Remesh, Rigging, Animate | 0 | Rigging and animation clips are free on paid plans (text to motion costs credits) |

So the real cost of one model is:

- **Untextured Meshy 6 Lite (10 credits):** 1,000 credits on Pro make **100** models — this is exactly where the "up to 100 assets" line on the Pro card comes from. $20 ÷ 100 = **$0.20 a model**.
- **Untextured Meshy 6 (20 credits):** 1,000 credits make **50** models on Pro; $20 ÷ 50 = **$0.40 a model**. On Premium you get 150 models for $40 = **$0.27 a model**.
- **Textured Meshy 6 (20 + 10 = 30 credits):** Pro makes **33** models; $20 ÷ 33 = **$0.60 a model**. Premium makes **100** models for $40 = **$0.40 a model**.
- **Ultra 2K + texture (25 + 10 = 35 credits):** Pro makes **28** models ($0.70 each); Premium makes **85** ($0.47 each); Ultra makes **228** ($0.44 each).

**What 100 textured models costs on Meshy:** at the 30-credit Meshy 6 rate, 100 models need **3,000 credits** — exactly the **Premium** plan at **$40 a month**. At the 35-credit Ultra 2K rate you need **3,500 credits**: Premium covers 3,000 and the remaining 500 would have to come from an extra credit pack (Meshy's pricing page advertises 40% off extra packs on yearly plans but does not print the pack price), or you spread it over months.

## Tripo: $20 for 3,000 credits, 15–30 credits a model

Tripo's price list is:

| Plan | Price | Monthly credits | Vendor's "≈ models" |
| --- | --- | --- | --- |
| Free | $0 | 200 | ≈ 13 models |
| **Pro** | **$20/mo** ($240 a year) | **3,000** | ≈ 200 models |
| Max | $90/mo ($1,080 a year) | 25,000 | ≈ 1,660 models |
| Team | $110 per seat a month ($49.50 per seat a month billed annually — $1,782 a year for three seats) | 90,000 shared | ≈ 6,000 models |

Extra credits are sold in packs: **$10 for 1,000**; **$100 for 10,000 + 2,000 bonus**; **$500 for 50,000 + 12,000**; **$1,000 for 100,000 + 30,000**. Tripo's help page notes that API usage is billed separately from Studio credits.

| Tripo operation | Credits |
| --- | --- |
| HD Model — H3.1, H3.0, H2.5 | **15** per generation |
| HD Model — H3.5 Preview | **30** per generation |
| Smart Mesh P1.0 | 35 per generation |
| Smart Mesh P2.0 | 100 per generation |
| Smart UV | 20 per unwrap |
| Rigging | 20 per model |
| Text-to-animation | 20 per model |
| Segmentation | 40 per model |
| Retopology (normal) | 10 (quads) / 5 (triangle) per model |
| 4K upscale | 10 per image |
| AI Texturing, image generation | Varies by tier |

**What 100 models costs on Tripo:**

- At the **15-credit** HD model rate (H3.1, H3.0 or H2.5), 100 models need **1,500 credits** — half of Pro's 3,000. Pro is **$20 a month and covers 200 models**, so the effective price is **$0.10 a model**. Max ($90, 25,000 credits) brings that to about **$0.054 a model**.
- At the **30-credit** H3.5 Preview rate, 100 models need **3,000 credits** — the whole Pro allowance — so **$20 for 100 models, $0.20 a model**. On Max the same 100 models are about **$0.11 a model**.
- At the **100-credit** Smart Mesh P2.0 rate, 100 models need 10,000 credits, which takes the **Max** plan: $90 for 250 models = **$0.36 a model**.

One number on Tripo's pricing page does not add up: the Pro card prints "$0.16 per model" beside 3,000 credits ≈ 200 models. The arithmetic from the same card is 3,000 ÷ 200 = 15 credits a model and $20 ÷ 200 = **$0.10 a model**. The page's opening banner, "from $0.02/model", sits next to a limited Christmas sale (up to 60% off plus 50,000 bonus credits) and is not the regular Pro rate.

## Rodin (Hyper3D): $30 for about 60 models, pay by result

Hyper3D's **Rodin** uses three paid routes:

| Plan | Price | What it says you get |
| --- | --- | --- |
| Free | $0 | Free previews on some models; direct credits cost **$1.50 per credit** |
| **Creator** | **$30/mo**, or **$24/mo** billed yearly ($288 a year) | "Estimated output: about **60 models**" |
| **Business** | **$120/mo**, or **$96/mo** billed yearly ($1,152 a year) | "Estimated output: about **416 models**"; adds full API access, high-resolution textures, High-Poly Quads, ChatAvatar commercial benefits |
| Enterprise | Custom | On-premise, custom LoRA, volume pricing |

Both Creator and Business have larger volume tiers: Creator can be scaled from $30 up to $240 a month, Business from $120 up to $1,200 a month. One quirk on 18 December: the pricing widget itself showed "Prices can't be shown right now", while the plan cards underneath printed the dollar amounts above.

Rodin charges **by result**. For Rodin Gen-1.5 and Gen-2.5, **Medium quality and below can be generated and previewed for free**, and credits are taken only when you confirm a result. On Gen-2.5:

- **High: 0.5 credits** per generation.
- **Extreme High: 1 credit** per generation.
- **Redo is free.**
- Optional extras such as BANG (part separation), 12K textures and Smart UV cost extra.
- API examples in the help centre: base generation 0.5 credits, `Gen-2.5-Extreme-High` +0.5 credits, and `texture_mode=extreme-high` +2.0 credits.

**What 100 models costs on Rodin:**

- **Creator:** $30 ÷ about 60 models = **$0.50 a model**. One month does not cover 100 models; two months ($60) gives about 120 models, so 100 models costs about **$60**.
- **Business:** $120 ÷ about 416 models = about **$0.29 a model**. It covers 100 models comfortably inside the month — but you pay $120, so it only makes sense if you need several hundred models (or the API).
- **Direct credits, no subscription:** a High-quality model at 0.5 credits × $1.50 = **$0.75 a model**, or **$75 for 100**. Extreme High doubles that to **$1.50 a model**, or **$150 for 100**. Add the API's 2-credit extreme-high texture option and each model carries another $3.00 in credits.

## What 100 models costs, route by route

Every line is our arithmetic from the vendor's published credit table and plan price on 18 December 2026; "credits for 100" is credits per model × 100.

| Route | Credits per model | Credits for 100 | Cheapest way to cover 100 in one month | Cost for 100 | Per model on that plan |
| --- | --- | --- | --- | --- | --- |
| Meshy — Meshy 6 Lite, no texture | 10 | 1,000 | Pro, $20 | **$20** | $0.20 |
| Meshy — Meshy 6, no texture | 20 | 2,000 | Premium, $40 (3,000 credits) | **$40** | $0.27 |
| Meshy — Meshy 6 + texture | 30 | 3,000 | Premium, $40 | **$40** | $0.40 |
| Meshy — Ultra 2K + texture | 35 | 3,500 | Premium, $40 + 500 extra credits | **$40 + top-up** | $0.47 at 85 models |
| Tripo — HD model H3.1/H3.0/H2.5 | 15 | 1,500 | Pro, $20 (3,000 credits) | **$20** (covers 200) | $0.10 |
| Tripo — H3.5 Preview | 30 | 3,000 | Pro, $20 | **$20** | $0.20 |
| Tripo — Smart Mesh P2.0 | 100 | 10,000 | Max, $90 (25,000 credits) | **$90** (covers 250) | $0.36 |
| Rodin — Gen-2.5 High, subscription | about 60 models per 30 credits' worth on Creator | — | Creator, $30 × 2 months (~120 models) | **$60** | $0.50 |
| Rodin — Gen-2.5 High, direct credits | 0.5 credit ($0.75) | 50 credits | No subscription | **$75** | $0.75 |
| Rodin — Gen-2.5 Extreme High, direct credits | 1 credit ($1.50) | 100 credits | No subscription | **$150** | $1.50 |

## What the pricing pages leave out

- **Texture, UV and rigging are separate line items almost everywhere.** Tripo's "about 200 models" on Pro assumes 15 credits a model; Smart UV (20), rigging (20), segmentation (40) and retopology (5–10) are on top, and AI Texturing is "varies by tier". Meshy's texture option adds 10 credits, and adding at 8K makes the AI Texturing cost 15.
- **Meshy's "assets" count is a 10-credit count.** The "up to 100 / 300 / 800 / 550" figures track exactly 10 credits per asset — the Meshy 6 Lite untextured path. A textured Meshy 7.5 model at Ultra 2K (35 credits) uses 3.5 times that allowance.
- **The Free plans are for testing, not for production.** Meshy's Free plan allows only 10 downloads a month of untextured Meshy 6 Lite models, with a CC BY 4.0 licence requiring attribution. Tripo's Free outputs are public, non-commercial, and the IP belongs to Tripo; paid plans give private models and commercial rights. Rodin's Free plan is preview-led, with direct credits at $1.50 each.
- **API access is a plan upgrade in two of the three.** Meshy includes API and MCP from Pro. Tripo bills API separately from its Studio credits. Rodin restricts full API access to Business.
- **Annual discounts are real but smaller than launch sales.** Meshy's FAQ says annual billing is 20% off, while the December page shows first-year Christmas discounts of 40–50% (Pro $12/mo, Premium $20/mo in the first year). Tripo's pricing page shows monthly and annual rates that match on the plan cards ($20 a month or $240 a year for Pro, $90 or $1,080 for Max). Rodin's yearly billing is $288 for Creator and $1,152 for Business — about 20% off the monthly rate.

## Quick checklist

1. **Decide whether you need texture.** Untextured Meshy 6 Lite models at 10 credits are five times cheaper than a textured Meshy 7.5 Ultra 2K model at 35 credits.
2. **Count credits per model before comparing plans.** Divide the plan price by (plan credits ÷ credits per model) — that is the only number that compares like with like.
3. **For 100 textured models:** Meshy's Premium ($40) at 30 credits each, Tripo's Pro ($20) at 15–30 credits each, or Rodin's Creator over two months ($60) are the three cheapest one-month/steady routes in this comparison.
4. **At 100 models a month or less**, the entry paid plans ($20–$30) are enough on all three; the bigger tiers only beat them if you actually use the whole allowance.
5. **If you need an API, check the plan.** Meshy Pro and up includes API access; Rodin needs Business ($120/mo); Tripo's API is billed separately.
6. **Watch the sale expiries.** Tripo's Christmas sale ends 26 December 2026, and Meshy's first-year discounts are displayed with countdown timers.

This guide compares list prices and published credit costs; it does not recommend a particular tool for your workload. Vendors change credit costs and plans regularly — check the pricing page before you subscribe.

## Sources

- Meshy, [Pricing & Plans](https://www.meshy.ai/pricing) — Free 100 credits/10 assets; Pro $20/1,000 credits; Premium $40/3,000; Ultra $100/8,000; Studio $70/5,500 shared with seats $10/mo; plans, licences, annual 20% and December sale figures; read 18 December 2026.
- Meshy, [Pricing and credits](https://docs.meshy.ai/en/webapp/pricing) — credit costs: Image to 3D 20 (Meshy 7.5/7.1/6), 25 (Ultra 2K/4K), 10 (Meshy 6 Lite); texture or split +10 each; AI Texturing 10 (15 at 8K); Smart Topology 15; Add Low-Poly 10; Model Edit 20; Remesh, Rigging and Animate 0; Free-plan CC BY 4.0; paid private licence; checked 18 December 2026.
- Meshy, [What is included on the Free plan](https://help.meshy.ai/en/articles/15696428-what-is-included-on-the-free-plan) — 100 credits a month; 10 downloads a month of untextured Meshy 6 Lite; textured and newer models not downloadable on Free; checked 18 December 2026.
- Tripo, [Pricing](https://www.tripo3d.ai/pricing) — Free 200 credits/≈13 models; Pro $20/mo (billed annually $240), 3,000 credits/≈200 models; Max $90 (billed annually $1,080), 25,000 credits/≈1,660 models; Team $110/seat monthly ($49.50/seat billed annually, $1,782 a year); extra credit packs $10/1,000 to $1,000/100,000+30,000; Christmas sale banner "from $0.02/model"; checked 18 December 2026.
- Tripo, [Pricing & Credits](https://www.tripo3d.ai/product-doc/studio/getting-started/pricing-credits) — HD Model H3.5 Preview 30, H3.1/H3.0/H2.5 15, Smart Mesh P2.0 100, P1.0 35, Smart UV 20, Rigging 20, text-to-animation 20, segmentation 40, retopology 10/5, 4K upscale 10; AI texturing varies; licence terms; checked 18 December 2026.
- Tripo, [Tripo Plan Pricing and Billing Comparison](https://www.tripo3d.ai/help/billing/tripo-plan-pricing-and-billing-comparison) and [How do credits work](https://www.tripo3d.ai/help/credit/how-do-credits-work) — API usage billed separately; Team annual billed for three seats or more; credits do not charge for failed generations; checked 18 December 2026.
- Hyper3D Rodin, [Pricing](https://hyper3d.ai/pricing) — Free $0 with direct credits at $1.50 per credit; Creator $30/mo or $24/mo billed yearly ($288 a year), estimated output about 60 models; Business $120/mo or $96/mo yearly ($1,152 a year), about 416 models, API access; Enterprise custom; checked 18 December 2026.
- Hyper3D Rodin, [How Much Do Hyper3D Plans Cost](https://hyper3d.ai/help/articles/how-much-do-hyper3d-plans-cost) — plan inclusions and estimated outputs; checked 18 December 2026.
- Hyper3D Rodin, [How Many Credits Does Each Hyper3D Generation Cost](https://hyper3d.ai/help/articles/how-many-credits-does-each-hyper3d-generation-cost) — Medium and below preview free and charged on confirm; Gen-2.5 High 0.5 credits, Extreme High 1 credit; redo free; optional BANG, 12K textures and Smart UV extra; API examples 0.5 base, +0.5 Extreme-High, +2.0 texture_mode=extreme-high; checked 18 December 2026.
