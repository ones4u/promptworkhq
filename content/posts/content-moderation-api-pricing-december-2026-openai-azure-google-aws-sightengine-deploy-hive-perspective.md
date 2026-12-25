---
title: "Content moderation API pricing in December 2026: OpenAI's moderation endpoint is free, Azure $0.38 per 1,000 text records, Google Safe Search $1.50 per 1,000 images, AWS $0.10 a video minute, Sightengine $29 a month — and Perspective API shuts down on 31 December 2026"
description: "OpenAI's moderation endpoint (omni-moderation-latest, text and images) is free. Azure AI Content Safety gives 5,000 free text records and 5,000 free images a month, then $0.38 per 1,000 text records (up to 1,000 characters each) and $0.75 per 1,000 images — though Azure's own FAQ example uses $0.375 per 1,000 text records. Google Cloud Vision Safe Search is $1.50 per 1,000 images after the first 1,000 free units; AWS Rekognition DetectModerationLabels starts at $0.0010 an image and $0.10 per stored video minute; Sightengine is $29 for 10,000 operations and $99 for 40,000, with $0.002 overage; Deploy (formerly Hive) lists $3.00 per 1,000 visual and $0.50 per 1,000 text requests capped at 100 a day; and Jigsaw's free Perspective API stops on 31 December 2026. Checked 25 December 2026."
slug: content-moderation-api-pricing-december-2026-openai-azure-google-aws-sightengine-deploy-hive-perspective
date: 2026-12-25
tags: content moderation, API pricing, OpenAI, Azure AI Content Safety, Google Cloud Vision, AWS Rekognition, Sightengine, Hive, Deploy, Perspective API, December 2026
---

**Content moderation is one of the few AI categories where the market leader's price is zero.** OpenAI's moderation endpoint is free to use for both text and images, and Azure gives away 5,000 text records and 5,000 images a month. Once you are past the free tiers the meters diverge sharply: **per text record of up to 1,000 characters** (Azure), **per image feature** (Google Cloud Vision), **per image or video minute** (AWS Rekognition), **per operation** (Sightengine) or **per request with a small daily cap** (Deploy, formerly Hive).

Two changes matter before you build on any of these. First, **Jigsaw's Perspective API is shutting down: the service stops on 31 December 2026**, with no migration support and no new quota requests since February 2026. Second, **Hive rebranded as Deploy**; the old thehive.ai pricing page now redirects to deploy.com/pricing, and its self-serve moderation prices come with a 100-requests-a-day limit.

All prices below were checked on **25 December 2026** (checked 2026-12-25) on the providers' own pricing pages and documentation. Prices are US dollars, exclude tax and are monthly unless stated.

## The rate card at a glance

| Provider and API | What one unit is | Free tier | Paid rate | Notes |
| --- | --- | --- | --- | --- |
| **OpenAI** `omni-moderation-latest` | One moderation request | **$0 — the endpoint is free** | None | Text and images; images up to 20 MB; does not classify audio; can also return moderation scores inline with Responses and Chat Completions |
| **Azure AI Content Safety** (Foundry Control Plane) | Text record of up to 1,000 characters; image | **5,000 text records + 5,000 images a month** (usage stops at the limit) | **$0.38 per 1,000 text records**; **$0.75 per 1,000 images** | FAQ example uses $0.375 per 1,000 text records — a discrepancy noted below |
| **Google Cloud Vision — Safe Search Detection** | One image per feature | First **1,000 units a month** free | **$1.50 per 1,000 images** (1,001 to 5,000,000); **$0.60 per 1,000** above 5,000,000 | Each feature on an image is billed separately; 1-year plan $1.35/$0.54; 3-year plan $1.20/$0.48 |
| **AWS Rekognition — DetectModerationLabels** (Image Group 2) | One image per API call | **1,000 images a month** for the first 12 months of a new account | **$0.0010 per image** (first 1M); $0.0008 (next 4M); $0.0006 (next 30M); $0.00025 beyond | Video content moderation **$0.10 per stored minute**; free tier 60 video minutes a month for 12 months |
| **AWS Rekognition Custom Moderation** | One image with your trained adapter | None | **$0.0012 per image** (first 1M); $0.00096 (next 4M); $0.00072 (next 5M); $0.0003 over 30M | Adapter training **$5 an hour**; train with as few as 20 annotated images |
| **Sightengine** | One operation (one model call on one item) | **2,000 operations a month** (max 500 a day), no time limit | **Starter $29** for 10,000 operations; **Pro $99** for 40,000; **$0.002 per extra operation** | Image, video and text moderation; Pro adds live-stream, audio, custom lists, liveness; errors are not counted |
| **Deploy (formerly Hive)** | One request per model | No free tier published | **Visual $3.00 per 1,000 requests**; **Text $0.50 per 1,000 requests** | Each capped at **100 requests a day** on self-serve; higher limits, audio, video, CSAM detection and GARM variants by quote |
| **Perspective API** (Jigsaw) | One text request | Free, with quotas | Free | **Shutting down: active only until 31 December 2026**; no new quota requests since February 2026 |

## OpenAI: free text and image moderation

OpenAI's moderation guide says plainly: "The moderation endpoint is free to use, and image files can be up to 20 MB." The `omni-moderation-latest` model accepts text and images and does not classify audio. It returns flags and scores across harm categories, which you then use to filter, route for human review or act on an account.

There is a caveat: moderation is a classifier, not a decision. OpenAI's own guidance says to "use the results to enforce your application's policy" — the threshold and the consequence are yours. For suspected child sexual abuse material, OpenAI warns never to submit known CSAM to `omni-moderation-latest` and points approved organisations to a separate CSAM image classifier.

## Azure AI Content Safety: 5,000 free, then $0.38 per 1,000 text records

Azure's Content Safety (now listed under Foundry Control Plane) exposes Text and Image APIs with severity scores. The free (F0) tier includes **5,000 text records and 5,000 images a month**; when the limit is reached, usage stops and no overage accrues.

The paid (Standard) rates are **$0.38 per 1,000 text records** and **$0.75 per 1,000 images**. A text record is up to **1,000 characters** measured in Unicode code points: a 7,500-character input counts as **8 text records**, a 500-character input as 1.

**A discrepancy to know about:** the pricing page's FAQ worked example bills 1,500,000 text records at "$0.375/1,000" = **$562.50**, while the pricing table's $0.38 per 1,000 gives **$570.00**. That is a 1.3% difference. Budget at the table rate ($0.38) and treat the FAQ figure as a rounded legacy rate.

Azure also sells **disconnected-container commitment tiers** for regulated environments where the API cannot leave your network: Text $207,765 a year for up to 720 million text records (60 million a month), Image $103,883 a year for up to 180 million images (15 million a month). Those are annual commitments, not small-team prices.

## Google Cloud Vision Safe Search: $1.50 per 1,000 images

Safe Search (explicit content) detection is one of Cloud Vision's features. The first **1,000 units each month are free**; units 1,001 to 5,000,000 cost **$1.50 per 1,000** and above 5,000,000 the rate drops to **$0.60 per 1,000**. Every feature applied to an image is a billable unit, so running Safe Search and Label Detection on the same picture bills two units. Google's example shows exactly that: 5,300 landmark requests in a month cost $6.45 after the free 1,000.

Google also lists savings-plan rates: $1.35/$0.54 per 1,000 on a one-year Gemini Enterprise Flexible Savings Plan and $1.20/$0.48 on a three-year plan.

## AWS Rekognition: $0.0010 an image, $0.10 a video minute

`DetectModerationLabels` sits in Rekognition's **Group 2** image APIs (with DetectFaces, DetectLabels, DetectText and others), billed per image in tiers that reset monthly:

| Images a month | Price per image | AWS example month |
| --- | --- | --- |
| First 1,000,000 | **$0.0010** | 1 million images = $1,000 |
| Next 4,000,000 | $0.0008 | 2.5 million images = $1,000 + $1,200 = $2,200 |
| Next 30,000,000 | $0.0006 | 35 million images = $1,000 + $3,200 + $18,000 = $22,200 |
| Above 35,000,000 | $0.00025 | 80 million images = $1,000 + $3,200 + $18,000 + $11,250 = $33,450 |

Running more than one API against the same image counts as multiple images — moderation plus label detection on one photo is two billed images. New accounts get **1,000 Group 2 images a month free for 12 months**, and **60 free video minutes a month** for 12 months; since 15 July 2025 new AWS customers also receive up to $200 in AWS Free Tier credits usable on eligible services.

**Video:** stored video content moderation is **$0.10 per minute** in the us-east-1 examples (the same rate as label detection); shot detection is $0.05 a minute. Streaming video events are billed per minute of video processed (the pricing example uses $0.00817 per minute for label detection), and Kinesis Video Streams is charged separately.

**Custom Moderation** lets you train an adapter on your own labelled images (as few as 20). Training is **$5 an hour**, and inference on the adapter costs **$0.0012 per image** for the first million, then $0.00096, $0.00072 and $0.0003 above 30 million. AWS's own example: 10 million images with a 30-minute-trained adapter costs $2.50 one-off plus $8,640 a month.

## Sightengine: subscription plus $0.002 an operation

Sightengine's plans are flat monthly fees with a fixed number of **operations**, each extra operation costing **$0.002**:

| Plan | Price a month | Operations included | Extra per operation | What it adds |
| --- | --- | --- | --- | --- |
| **Free** | $0 | **2,000** (max 500 a day) | — | Basic content moderation, AI image detection; 1 request a second; no time limit |
| **Starter** | **$29** | **10,000** | **$0.002** | Visual, text moderation, AI image and video detection, deepfake detection; video up to 50 MB; 1 request a second |
| **Pro** | **$99** | **40,000** | **$0.002** | Everything in Starter plus live-stream moderation, audio moderation, custom lists, liveness, recapture and age estimation; 10 requests a second |
| **Enterprise** | Custom | Tailored | — | Custom models, geo-fencing, SLAs, dedicated engineer |

An **operation** is a model call: nudity detection on one image is 1 operation; running three different models on the same image is 3 operations. Failed or invalid requests are not counted. The pricing slider on the page also offers 50k/200k and 200k/500k volume bands that change the quote; the figures above are the listed entry points.

## Deploy (formerly Hive): $3 a thousand images, 100 a day

Hive's moderation products are now sold under **Deploy**. The published self-serve prices are:

| Model | Price | Limit on that price |
| --- | --- | --- |
| **Visual Moderation** | **$3.00 per 1,000 requests** | 100 requests a day |
| **Text Moderation** | **$0.50 per 1,000 requests** | 100 requests a day |
| Visual Moderation (higher limits), Visual + GARM, audio moderation, CSAM detection, OCR moderation | Contact sales | — |
| Video | Contact sales; frames extracted at your chosen sampling rate and billed at special video rates | — |

At 100 requests a day, the list price covers about **3,000 images a month** (and $0.30 a day at most) — a testing allowance, not a production volume. Deploy's two account types are **Developers** (pay as you go) and **Enterprise** (custom pricing, highest rate limits). Hive's documentation, as quoted by three secondary sources, says visual and text moderation require an annual contract for production; treat the 100-a-day figures as developer testing rates.

## Perspective API: free, but gone after 31 December 2026

Jigsaw's Perspective API was the free, no-cost toxicity scorer that many forums and comment sections used. Its own site now carries a sunset notice: "The API will no longer be in service after 2026", the service "will remain active until **December 31, 2026**", quota requests were accepted only until February 2026, and no migration support is offered. If you still call Perspective, you have days, not months, to move to one of the paid text options above or to OpenAI's free moderation endpoint.

## What 100,000 texts and 50,000 images a month cost

Scenario A: 100,000 text records of up to 1,000 characters each, plus 50,000 images, in one month, after any free tier.

| Provider | Text | Images | Monthly total |
| --- | --- | --- | --- |
| **OpenAI** `omni-moderation-latest` | $0 | $0 | **$0** |
| **Azure AI Content Safety** | 100 × $0.38 = $38.00 | 50 × $0.75 = $37.50 | **$75.50** |
| **Google Cloud Vision Safe Search** | — | (50,000 − 1,000) × $0.0015 = $73.50 | **$73.50** (images only) |
| **AWS Rekognition** | — | 50,000 × $0.0010 = $50.00 | **$50.00** (images only) |
| **Sightengine Pro** | counted in operations | 150,000 operations: $99 + 110,000 × $0.002 = $220 | **$319.00** |
| **Deploy** | 100 × $0.50 = $50.00 | 50 × $3.00 = $150.00 | **$200.00 at list, but above the 100-a-day cap — needs a quote** |
| **Perspective API** | $0 | not supported | $0 until 31 December 2026 |

Scenario B: 1,000,000 text records and 500,000 images a month.

| Provider | Text | Images | Monthly total |
| --- | --- | --- | --- |
| **OpenAI** | $0 | $0 | **$0** |
| **Azure AI Content Safety** | 1,000 × $0.38 = $380.00 | 500 × $0.75 = $375.00 | **$755.00** |
| **Google Cloud Vision Safe Search** | — | (500,000 − 1,000) × $0.0015 = $748.50 | **$748.50** |
| **AWS Rekognition** | — | 500,000 × $0.0010 = $500.00 | **$500.00** |
| **Sightengine Pro** | counted in operations | 1,500,000 operations: $99 + 1,460,000 × $0.002 = $2,920 | **$3,019.00** (Enterprise would be quoted at this volume) |
| **Deploy** | 1,000 × $0.50 = $500 | 500 × $3.00 = $1,500 | **$2,000 at list — enterprise quote** |

Add video separately: **10,000 stored minutes a month on AWS Rekognition costs $1,000** at $0.10 per minute. Azure Content Safety, Google Safe Search and OpenAI's moderation endpoint are text and image APIs; video moderation on Deploy and Sightengine is sold by quote or by operation.

## How the free options compare in practice

- **OpenAI's $0 is real, but it is one classifier.** You get one model's text and image scores; you do not get custom categories, a review queue, live-stream video or human review.
- **Azure's free tier is the most generous finite one** (5,000 text records plus 5,000 images a month, usage stops at the cap) and its paid text rate is the lowest per 1,000 records among the metered providers here — $0.38, or $0.00038 per 1,000-character record.
- **AWS is cheapest for pure image volume at scale**: $0.0010 per image up to a million, and $0.00025 above 35 million.
- **Sightengine is the subscription option** with a true free plan (2,000 operations a month forever), but its operation meter multiplies with each model you run.
- **Deploy is for enterprise contracts**, not self-serve production: $3 per 1,000 images and 100 requests a day is a testing price.
- **Perspective is out.** Do not add it.

## Related guides

Our other AI API pricing guides: [document OCR API cost 2026](/blog/document-ocr-api-cost-2026-textract-google-mistral-reducto/), [AI image generation API pricing](/blog/ai-image-generation-api-pricing-openai-google-fal-replicate-2026/), [LLM API pricing per million tokens in December 2026](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [background removal API cost 2026](/blog/background-removal-api-cost-2026-photoroom-pixelcut-bria-leonardo-removebg/), [AI transcription cost 2026](/blog/ai-transcription-cost-2026-assemblyai-deepgram-google-openai/), [AI voice TTS cost 2026](/blog/ai-voice-tts-cost-2026-elevenlabs-openai-google-amazon/), [embedding and rerank API pricing](/blog/embedding-rerank-api-pricing-december-2026-openai-gemini-cohere-voyage-jina-mistral/) and [web scraping API cost 2026](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/).

## Sources

- OpenAI, [Moderation guide](https://platform.openai.com/docs/guides/moderation) — "The moderation endpoint is free to use, and image files can be up to 20 MB"; `omni-moderation-latest` accepts text and images and does not classify audio; CSAM warning; checked 2026-12-25.
- Microsoft Azure, [Content Safety in Foundry Control Plane pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/content-safety/) — Free 5,000 text records and 5,000 images a month, usage stops at the limit; Standard $0.38 per 1,000 text records and $0.75 per 1,000 images; 1,000-character text record rule; FAQ example at $0.375 per 1,000 = $562.50 for 1.5M text records; disconnected container tiers $207,765 and $103,883 a year; checked 2026-12-25.
- Google Cloud, [Cloud Vision pricing](https://cloud.google.com/vision/pricing) — Safe Search first 1,000 units free, $1.50 per 1,000 (1,001–5,000,000), $0.60 above 5,000,000; one billable unit per feature per image; savings-plan rates; 5,300-request example $6.45; checked 2026-12-25.
- Amazon Web Services, [Amazon Rekognition pricing](https://aws.amazon.com/rekognition/pricing/) — image Group 2 list including DetectModerationLabels; tier prices ($0.0010, $0.0008, $0.0006, $0.00025) from the pricing examples; free tier 1,000 images/month per group for 12 months, 60 video minutes/month; stored video content moderation $0.10/min; Custom Moderation $0.0012/$0.00096/$0.00072/$0.0003 and $5/hour training, 20 annotated images; streaming $0.00817/min example; checked 2026-12-25.
- Sightengine, [Pricing](https://sightengine.com/pricing) — Free 2,000 operations/month (max 500/day); Starter $29/mo 10,000 operations; Pro $99/mo 40,000 operations; $0.002 per additional operation; operation definition; errors not counted; feature limits; checked 2026-12-25.
- Deploy, [Pricing](https://deploy.com/pricing) — Developers pay as you go, Enterprise custom; Visual Moderation $3.00 per 1,000 requests and Text Moderation $0.50 per 1,000 requests, each limited to 100 requests a day; higher limits, video, CSAM, audio and GARM by quote; checked 2026-12-25.
- Moderators.net, [Hive Moderation pricing per 1,000 requests](https://moderators.net/blog/hive-moderation-pricing) (13 December 2026) and Stork.AI, [Hive Moderation review](https://www.stork.ai/en/hive-moderation) — the rebrand to Deploy on 26 October 2026, thehive.ai/pricing redirecting to deploy.com/pricing, and the claim that Hive's documentation requires an annual contract for production visual and text moderation (secondary sources); checked 2026-12-25.
- Perspective API, [home page sunset notice](https://perspectiveapi.com/) — service active until 31 December 2026, quota requests addressed until February 2026, no migration support; checked 2026-12-25.
