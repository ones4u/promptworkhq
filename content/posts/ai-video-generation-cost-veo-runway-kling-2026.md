---
title: "Sora is gone: what a minute of AI video costs on Veo, Runway and Kling in December 2026"
description: OpenAI shut Sora's app in April 2026 and its API in September, with no replacement. Here is what the three remaining video tools charge per clip and per finished minute — Google Flow and Vertex, Runway's credit plans and Kling's tiers — and what a three-minute video really costs once you allow for retakes.
seo_title: "AI video cost 2026: Veo, Runway and Kling per minute"
seo_desc: "With Sora gone, what Veo (Google Flow and Vertex), Runway credits and Kling charge per clip and per minute — and a 3-minute video with retakes."
slug: ai-video-generation-cost-veo-runway-kling-2026
date: 2026-12-17
tags: AI tools, video generation, SaaS pricing
---

## Quick Summary (TL;DR)

- **Sora is gone, and three vendors sell AI video in three different units.** Vertex AI charges per second of Veo 3.1 video (**$0.40 a second with audio at 720p/1080p, $0.60 at 4K**; Fast $0.10–$0.12, Lite $0.05–$0.08), Google Flow spends credits inside Google AI plans (AI Pro $19.99 for 1,000 credits), Runway sells credits where a 5-second Gen-4.5 clip costs 60 (**Standard $15/$12 a month, Pro $35/$28, Max $95/$76**), and Kling's plans start at **$8.80 a month for 660 credits** (Pro $32.56 for 3,000).
- **Converted to a finished minute, the same generation of models costs from about $1.50 to $24** — a 16-fold spread. Subscription credit pools are far cheaper per second than per-second API billing: a three-minute video built from 108 five-second generations (three takes per usable shot) costs about **$32.56 on Kling Pro**, **$95 on Runway Max** or **$216 on Vertex AI Veo 3.1** — the API charged for every deleted take.
- **Retakes, plan tier and credits that expire drive the bill more than the model does.** Runway retired its Unlimited plan from 1 December 2026; Google Flow retired Veo 3.1 Fast and Quality on 5 December 2026 and leaves only Veo 3.1 Lite and Gemini Omni Flash 1.2; monthly credits generally do not roll over. All rates re-checked on the vendors' own pages on 1 January 2027. **Checked 2027-01-01.**

In December 2026 the question "what does AI video cost?" has a new answer, because one of the two obvious options no longer exists. **OpenAI discontinued the Sora app and website on 26 April 2026 and shut the Sora 2 models and Videos API on 24 September 2026.** OpenAI's own model page now says there is "no one-to-one replacement API". The last prices it printed — $0.10 a second for Sora 2 and $0.30 to $0.70 a second for Sora 2 Pro — are history, not a quote.

What is left is three vendors selling video in three unrelated units:

- **Google** sells it as per-second time on Vertex AI, and as monthly Flow credits inside Google AI subscriptions.
- **Runway** sells credits, where a five-second Gen-4.5 clip costs 60.
- **Kling** sells credits of its own, where a 720p clip costs about 20 and native 4K costs 30 per second.

Because a credit is worth a different amount on every plan, the headline subscription price tells you almost nothing. What follows converts each into a cost per clip and a cost per finished minute, using each vendor's own published rates re-checked on **1 January 2027**, then applies them to a real production: three minutes of finished video with retakes.

## First, the prices on paper

### Google: two separate products

**Vertex AI** — the developer route — bills per second of video. This is the only Google route that publishes a clean rate card.

| Model (with audio) | 720p / 1080p, per second | 4K, per second | 8-second clip at 720p |
| --- | --- | --- | --- |
| Veo 3.1 | $0.40 | $0.60 | $3.20 |
| Veo 3.1 Fast | $0.10 to $0.12 | $0.30 | $0.80 |
| Veo 3.1 Lite | $0.05 to $0.08 | Not offered | $0.40 |

Silent video is half price or less on the same models ($0.20 a second for Veo 3.1, $0.03 to $0.05 for Lite). Clips run 4, 6 or 8 seconds and can be extended. Note what happened to the consumer API: the Veo 3.1 preview in the Gemini API was **shut down on 22 October 2026**, so Veo is now a Vertex product.

**Google Flow** — the consumer route — spends credits inside a Google AI subscription, and the model menu there changed on **5 December 2026**, when Veo 3.1 Fast and Veo 3.1 Quality were retired from Flow. What Flow prices today is Veo 3.1 Lite and Gemini Omni Flash 1.2.

| Plan | Price a month | Flow credits a month | 8-second clips it covers |
| --- | --- | --- | --- |
| Free | $0 | 50 a day | 2 Omni Flash or 5 Veo Lite a day |
| Google AI Plus | $4.99 | 200 | 8 Omni Flash, or 20 Veo Lite |
| Google AI Pro | $19.99 | 1,000 | 41 Omni Flash, or 100 Veo Lite |
| Google AI Ultra | $99.99 | 10,000 | 416 Omni Flash, or 2,000 Veo Lite |
| Google AI Ultra | $199.99 | 25,000 | 1,041 Omni Flash, or 5,000 Veo Lite |

A clip costs **24 credits** on Omni Flash 1.2 at 720p (8 at 360p) and **10 credits** on Veo 3.1 Lite at 720p — 5 on an Ultra plan. Monthly credits do not roll over, so unused allowance is lost. Every generation carries a SynthID watermark.

### Runway: credits, and the end of unlimited

| Plan | Monthly | Annual (per month) | Credits a month | Gen-4.5 seconds it covers |
| --- | --- | --- | --- | --- |
| Free | $0 | — | 125 once | 10 seconds |
| Standard | $15 | $12 | 625 | 52 |
| Pro | $35 | $28 | 2,250 | 187 |
| Max | $95 | $76 | 9,500 | 791 |

Gen-4.5 uses **12 credits per second**, so a five-second clip is 60 credits. Monthly credits on Standard and Pro reset and do not roll over; Max allows one month of rollover; top-ups are sold in units of at least 1,000 credits and never expire.

One structural change matters more than any price: **Runway retired its Unlimited plan on 1 December 2026** and is moving subscribers to Max. The old unlimited-in-relaxed-mode option — generate as much as you like, slowly — is gone, replaced by 9,500 credits a month. If your workflow depended on unlimited relaxed generations, your cost per finished clip just became a credit calculation like everyone else's.

Re-checked on **1 January 2027**, the plans and credit allowances above are unchanged, and Runway's comparison table now also lists other models priced in the same credits: Seedance 2.6 at 128 credits per 4 seconds, Kling 4.5 Preview at 123 credits per 5 seconds and Aleph 2.0 at 140 credits per 5 seconds, alongside Gen-4.5 at 60 credits per 5 seconds.

### Kling: the cheapest credits, the most tiers

| Plan | Monthly | First month | Credits a month | 720p clips it covers |
| --- | --- | --- | --- | --- |
| Basic | $0 | — | Free allowance, not published | — |
| Standard | $8.80 | $6.99 | 660 | 33 |
| Pro | $32.56 | $25.99 | 3,000 | 150 |
| Premier 8K | $80.96 | $64.99 | 8,000 | 400 |
| Premier 18K | $181.99 | $144.99 | 18,000 | 900 |
| Ultra+ | $544.99 | $432.99 | 57,000 | 2,850 |

Paid yearly, Standard is $79.20 and Pro $293.04 — ten months for twelve. Subscription credits last **31 days**, separately purchased credits last two years, and a failed generation is refunded. Kling charges **30 credits per second for native 4K**, which is where its costs stop looking cheap. Commercial use and watermark removal start on Standard. The Kling membership page re-checked on **1 January 2027** lists the same plans and credit allowances, and now advertises **Kling 4.5 Preview** (up to 45 seconds per generation with Draft Mode) and **Kling 4.0** (native 30-second generation) — longer than the 3–15 second Kling 3.0 generations priced above, so check the credit cost of the model you pick.

## The same clip, priced three ways

| Tool and plan | Clip length | Cost per clip | Cost per finished minute |
| --- | --- | --- | --- |
| Kling Pro | 5 s | $0.22 | $2.60 |
| Kling Standard | 5 s | $0.27 | $3.20 |
| Google AI Pro, Veo 3.1 Lite | 8 s | $0.20 | $1.50 |
| Google AI Pro, Omni Flash 1.2 | 8 s | $0.48 | $3.60 |
| Google AI Ultra, Omni Flash 1.2 | 8 s | $0.24 | $1.80 |
| Runway Max, Gen-4.5 | 5 s | $0.60 | $7.20 |
| Runway Pro, Gen-4.5 | 5 s | $0.93 | $11.20 |
| Runway Standard, Gen-4.5 | 5 s | $1.44 | $17.28 |
| Vertex AI, Veo 3.1 Fast | 8 s | $0.80 | $6.00 |
| Vertex AI, Veo 3.1 | 8 s | $3.20 | $24.00 |

Read the table with two caveats. Runway's Standard plan cannot actually produce a full minute: 12 clips of five seconds need 720 credits against an allowance of 625, so a one-minute video pushes you to Pro. And the Google rows assume every credit is used in that month — a plan whose credits expire unused is dearer per clip in practice.

The range is roughly **$1.50 to $24 a minute**, a 16-fold spread, for output from the same generation of models. The expensive end is not better video; it is the per-second API, billed with no plan to spread it across.

## What a three-minute video actually costs

Nobody ships the first take. Assume a three-minute piece cut from five-second shots — 36 shots — at an average of three generations per usable shot. That is **108 clips, 540 seconds of generated video**, for three minutes of finished work.

| Route | Credits or seconds needed | Plan that covers it | What you pay |
| --- | --- | --- | --- |
| Kling Pro | 2,160 credits | Pro, 3,000 credits | $32.56 for the month |
| Google AI Pro, Omni Flash | 2,592 credits | Ultra, 10,000 credits | $99.99 for the month |
| Google AI Pro, Veo Lite | 1,080 credits | Pro, 1,000 credits — just short | $19.99, plus 80 credits short |
| Runway Gen-4.5 | 6,480 credits | Max, 9,500 credits | $95 for the month |
| Vertex AI, Veo 3.1 | 540 seconds | Pay as you go | $216.00 |
| Vertex AI, Veo 3.1 Fast | 540 seconds | Pay as you go | $54.00 |

Two things fall out of that table.

**Subscription credit pools are several times cheaper than the per-second API** at this scale, for the same models. The reason is straightforward: a credit pool is priced for a month of occasional use with unused allowance, while per-second billing charges the full rate for every second you generate, including the two takes you delete.

**Retakes, not model choice, dominate the bill.** Dropping from three takes to two cuts the cost of the Kling route from 2,160 credits to 1,440 — the same plan, a third of the pressure — and it cuts the Veo 3.1 API bill from $216 to $144. Any evaluation that prices a single generation per shot is underestimating by a factor of two to three.

## The costs the price list does not show

- **Duration limits.** Veo clips stop at 8 seconds on Vertex; Runway's Gen-4.5 is priced per five seconds; Kling's 3.0 runs 3 to 15 seconds. Longer shots mean stitching in an editor and, usually, a visible seam.
- **Resolution.** 4K roughly doubles a Veo 3.1 clip on Vertex ($0.60 a second against $0.40) and costs 30 credits a second on Kling.
- **Audio.** Veo's headline prices include native audio; silent output is cheaper. Runway charges credits for its music and voice tools from the same pool.
- **The plan you are on changes the price of the same second by 3×.** Runway Gen-4.5 is $1.44 a five-second clip on Standard and $0.60 on Max. Buying the bigger plan to get the lower rate is rational only if you will use the volume.
- **Licensing.** Free tiers are for testing: Kling's free Basic plan bars commercial use, Runway's free allowance comes with 125 one-time credits, and Google watermarks everything with SynthID regardless of plan.

## What this guide is not

It is not a quality comparison — these models differ far more in how well they follow a prompt than in price, and no price list measures that. It does not cover the video features bundled into general chat subscriptions, image-to-video pricing on the same platforms, or the third-party resellers that wrap these APIs, all of which change the arithmetic. Prices are list prices in US dollars before tax, and all three vendors have changed them more than once in 2026.

Before you commit to a plan, it is worth comparing the neighbouring tools in the same budget: [AI image generation costs](/blog/ai-image-generation-cost-midjourney-firefly-chatgpt-2026/), [AI avatar video pricing](/blog/ai-avatar-video-cost-heygen-synthesia-2026/), [AI caption and subtitle tools](/blog/ai-caption-subtitle-tools-pricing-submagic-captions-veed-capcut-2026/), [AI video clipping](/blog/ai-video-clipping-cost-descript-opusclip-2026/) and [AI music generation](/blog/ai-music-generation-cost-suno-elevenlabs-2026/).

## Frequently Asked Questions

### How much does AI video cost per minute in 2027?

Converted from each vendor's published rates: about **$1.50 a minute** on Google AI Pro with Veo 3.1 Lite, **$2.60** on Kling Pro, **$7.20** on Runway Max with Gen-4.5, **$6.00** on Vertex AI Veo 3.1 Fast and **$24.00** on Vertex AI Veo 3.1 — a 16-fold spread for the same generation of models.

### How much does Veo 3.1 cost on Vertex AI?

**$0.40 per second with audio at 720p or 1080p, $0.60 at 4K** ($0.20 a second without audio). Veo 3.1 Fast costs $0.10–$0.12 a second and Lite $0.05–$0.08 (not offered at 4K). Clips run 4, 6 or 8 seconds, so an 8-second Veo 3.1 clip is $3.20.

### How much does Runway cost?

Runway's plans are **Standard $15 a month ($12 annual), Pro $35 ($28 annual) and Max $95 ($76 annual)**, with 625, 2,250 and 9,500 credits a month. Gen-4.5 costs **60 credits per 5-second clip** (12 credits a second); the Free plan has 125 one-time credits. Runway retired its Unlimited plan from 1 December 2026.

### How much does Kling AI cost?

Kling's Standard plan is **$8.80 a month for 660 credits** ($6.99 the first month), Pro **$32.56 for 3,000 credits** ($25.99 first month), Premier from $80.96 for 8,000 credits and Ultra+ $544.99 for 57,000 credits; annual billing is **$79.20 (Standard) and $293.04 (Pro)**. Kling charges 30 credits per second for native 4K, and commercial use starts on Standard.

### Is Sora still available?

No. OpenAI discontinued the Sora app and website on **26 April 2026** and shut the Sora 2 models and Videos API on **24 September 2026**, saying there is "no one-to-one replacement API". The last prices it listed were $0.10 a second for Sora 2 and $0.30–$0.70 for Sora 2 Pro.

### Why did Runway stop its unlimited plan?

Runway retired its Unlimited plan in stages from **1 December 2026**, moving subscribers to Max with 9,500 credits a month (up to one month of rollover). The old option of unlimited, slower generations is gone, so every Runway clip is now a credit calculation like the other vendors.

## Sources

- OpenAI API, [Sora 2 model page](https://developers.openai.com/api/docs/models/sora-2) — "The Sora 2 models and Videos API were shut down on September 24, 2026… There is no one-to-one replacement API", last listed price $0.10 a second at 720p, Sora 2 Pro $0.30 to $0.70, checked 17 December 2026 (not re-checked on 1 January 2027).
- OpenAI API, [Deprecations](https://developers.openai.com/api/docs/deprecations) — Sora 2 models and the Videos API, notice of 24 March 2026, shutdown 24 September 2026.
- Google Cloud, [Vertex AI generative AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) — Veo 3.1 $0.40 a second with audio at 720p and 1080p, $0.60 at 4K, $0.20 without audio; Fast $0.10 to $0.30; Lite $0.05 to $0.08; 4, 6 and 8 second clips, checked 17 December 2026; Veo 3.1 $0.40/$0.60 rates confirmed in 1 January 2027 third-party price trackers.
- Google, [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) — Gemini Omni 1.2 video generation and editing, paid tier, checked 17 December 2026 (not re-checked on 1 January 2027).
- Google, [Flow credits](https://flow.google/) and Google AI plan pages — 50 credits a day free, AI Plus 200, AI Pro 1,000, AI Ultra 10,000 and 25,000; Omni Flash 1.2 at 24 credits per 720p clip, Veo 3.1 Lite at 10 credits (5 on Ultra); Veo 3.1 Fast and Quality retired from Flow on 5 December 2026; no rollover, checked 17 December 2026 (not re-checked on 1 January 2027).
- Runway, [Pricing](https://runway.com/pricing) — Free 125 one-time credits, Standard 625, Pro 2,250, Max 9,500; $15, $35 and $95 monthly against $12, $28 and $76 annual; Gen-4.5 at 60 credits per five seconds and 12 credits a second; 625 credits = 52 seconds, checked 1 January 2027.
- Runway Help Center, [How do credits work?](https://help.runwayml.com/hc/en-us/articles/15124877443219-How-do-credits-work) and [Unlimited plan is switching to Max](https://help.runwayml.com/hc/en-us/articles/52068047744019-Unlimited-plan-is-switching-to-Max) — monthly credit expiry by plan, top-ups in units of 1,000, Unlimited retired in stages from 1 December 2026, checked 17 December 2026 (not re-checked on 1 January 2027).
- Kling AI, [Membership and pricing](https://kling.ai/) — Standard $8.80 with 660 credits, Pro $32.56 with 3,000, Premier tiers to 38,000 credits, Ultra+ $544.99 with 57,000; annual Standard $79.20 and Pro $293.04; 660 credits = 33 720p videos; 30 credits per second for native 4K; subscription credits valid 31 days, failed generations refunded, checked 1 January 2027.
