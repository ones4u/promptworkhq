---
title: "AI image generation APIs in December 2026: what 1,000 images cost on OpenAI GPT-Image 2.6, Google Nano Banana, fal and Replicate"
description: "AI image APIs are sold three different ways: by token (OpenAI, Google), by image (fal) and by model or GPU time (Replicate). For one square 1K image in December 2026 the cheapest rate is $0.003 on FLUX.1 schnell and the top of the standard 1K list is about $0.211 on OpenAI GPT-Image 2.6 at max quality. OpenAI GPT-Image 2.6 costs about $0.025 at low quality and $0.053 at high, Google's Nano Banana 3, Nano Banana 2.1 and Nano Banana 2 Lite all cost $0.0336, and fal's FLUX 3.1 Image costs $0.03. Here is what 1,000 and 10,000 images cost across all four providers."
seo_title: "AI image API pricing 2026: $0.003 to $0.21 per 1K image"
seo_desc: "What 1,000 images cost on OpenAI GPT-Image 2.6, Google Nano Banana, fal and Replicate: $0.003 on FLUX.1 schnell to about $0.211 on GPT-Image 2.6."
slug: ai-image-generation-api-pricing-openai-google-fal-replicate-2026
date: 2026-12-19
tags: AI tools, image generation, API pricing, OpenAI, Google, fal, Replicate
---

Image generation is now a commodity with a price list, and the price list is the hard part. In December 2026 the four providers most developers use to generate images on demand — **OpenAI**, **Google's Gemini API**, **fal** and **Replicate** — count the work in **three different units**. OpenAI and Google bill **by token** (your prompt, any reference image you send in, and the image that comes back are each priced per million tokens). fal bills **per image**, often by resolution tier. Replicate bills many models **by GPU time**, which means the same model can cost different amounts on different hardware.

The result is that a quote of "a few cents an image" can mean **$0.003** or **$0.21** for the same square 1024×1024 picture. This guide converts every published rate into the numbers that matter for a budget: **cost per 1K image, per 1,000 images and per 10,000 images**, with the batch discounts and model retirements that change the total.

All prices below are US dollar list prices before tax, read from the providers' own pricing and documentation pages on **19 December 2026**. Per-image figures are the provider's published figure where one exists; where a provider publishes only token rates, the per-image estimate is labelled as our arithmetic or as a third-party calculation from that provider's published formula.

## What one square 1K image costs in December 2026

This is the headline comparison: one 1024×1024 (1K) image at standard, non-batch pricing.

| Provider | Model | Billing unit | Cost per 1K image | 1,000 images |
| --- | --- | --- | --- | --- |
| **fal** | FLUX.1 [schnell] | Per image | **$0.003** | **$3** |
| **Replicate** | FLUX.1 schnell | Per image | **$0.003** | **$3** |
| **fal** | FLUX 2 Flash | Per image | $0.005 | $5 |
| **fal** | FLUX 3 Klein | Per image | $0.009 | $9 |
| **fal** | FLUX 2 | Per image | $0.012 | $12 |
| **OpenAI** | GPT-Image 2.6 — low quality | Per token | **$0.0247** (824 output tokens) | **$24.72** |
| **fal** | FLUX.1 [dev] | Per image | $0.025 | $25 |
| **Replicate** | FLUX.1 dev | Per image | $0.025 | $25 |
| **fal** | FLUX 3.1 Image | Per image | $0.03 | $30 |
| **Google** | Nano Banana 3 (Gemini) | Per token | **$0.0336** | **$33.60** |
| **Google** | Nano Banana 2.1 (Gemini) | Per token | **$0.0336** | **$33.60** |
| **Google** | Nano Banana 2 Lite (Gemini 3.1 Flash Lite Image) | Per token | **$0.0336** | **$33.60** |
| **Replicate** | FLUX 1.1 Pro | Per image | $0.04 | $40 |
| **Replicate** | Recraft V3 | Per image | $0.04 | $40 |
| **fal** | Nano Banana 2.1 | Per image | $0.047 | $47 |
| **fal** | FLUX 3 Image | Per image | $0.048 | $48 |
| **OpenAI** | GPT-Image 2.6 — high quality | Per token | **≈ $0.053** (1,756 tokens) | **≈ $53** |
| **Google** | Nano Banana 2 (Gemini 3.1 Flash Image) | Per token | $0.0672 | $67.20 |
| **fal** | Nano Banana 2 | Per image | $0.08 | $80 |
| **Replicate** | Ideogram v3 Quality | Per image | $0.09 | $90 |
| **Google** | Nano Banana Pro (Gemini 3 Pro Image) | Per token | $0.1344 | $134.40 |
| **fal** | GPT Image 2 (OpenAI model, served by fal) | Per image | $0.14 | $140 |
| **fal** | Nano Banana Pro | Per image | $0.15 | $150 |
| **OpenAI** | GPT-Image 2.6 — max quality | Per token | **≈ $0.211** (7,024 tokens) | **≈ $211** |

Two things stand out. First, the gap between the cheapest usable model and the premium one is **about 70-fold** ($0.003 against $0.211). Second, the **same Google model** costs $0.067 on Google's own API for Nano Banana 2 but **$0.08** through fal, while OpenAI's GPT Image 2 costs **$0.14** per image on fal — fal's own per-image rate for a model that OpenAI sells by token.

## OpenAI: GPT-Image 2.6 is priced by the token

OpenAI's API pricing page for December 2026 lists two current image models, **gpt-image-2.6-sunburst** and **gpt-image-2.6-flare**, at the same token rates:

| Modality | Standard | Batch | Cached input |
| --- | --- | --- | --- |
| Image input (per 1M tokens) | **$8.00** | $4.00 | $2.00 |
| Image output (per 1M tokens) | **$30.00** | $15.00 | — |
| Text input (per 1M tokens) | **$5.00** | $2.50 | $1.25 |

The image you get back is nearly the whole bill for text-to-image work: a 60-word prompt is roughly 80 text tokens, which costs about **$0.0004** — $0.40 across 1,000 images. Edits cost more, because every reference image you send in is billed as image input at $8 per million tokens. Requests made through the **Responses API** also add the mainline model's own token usage on top of the image cost, and cached input pricing for GPT-Image-2 and GPT-Image-2.5 applies only to the image generation tool in the Responses API — not to direct Images API calls such as `/v1/images/edits`.

### What one 1024×1024 image costs on GPT-Image 2.6

OpenAI does not publish a single price per image; it publishes a calculator in its image generation guide. At the calculator's default 1024×1024 size and **low** quality it shows **824 output tokens** and an estimated image output cost of **$0.02472** at $30 per million output tokens. OpenAI warns that equal token rates do not mean equal cost per image, because the model spends different numbers of tokens at each quality setting.

The table below uses **Wireflow's calculation** (published 26 November 2026) from OpenAI's token formula for a 1024×1024 square, alongside OpenAI's own low-quality figure:

| Quality | Output tokens (reported) | Image output cost per image | 1,000 images | Batch (half price) |
| --- | --- | --- | --- | --- |
| **low** | 824 (OpenAI calculator) / 823 | **$0.0247 – $0.025** | $24.72 | $12.36 |
| **medium** | 1,449 | $0.043 | $43 | $21.50 |
| **high** | 1,756 | $0.053 | $53 | $26.50 |
| **xhigh** | 3,122 | $0.094 | $94 | $47 |
| **max** | 7,024 | $0.211 | $211 | $105.50 |

Size moves the price as well, though not in a straight line with pixels. For GPT-Image 2.6 at high quality, the same third-party calculation puts a 1536×1024 landscape image at about **$0.041**, a 2048×2048 square at about **$0.107** and a 3840×2160 4K frame at about **$0.100**; at max quality a 4K frame is about **$0.40** and a 2048×2048 square about **$0.43**. Those figures are Wireflow's, not OpenAI's.

### Models being switched off

OpenAI's deprecations page lists a clear retirement schedule for older image models:

| Model | Deprecated | Shut down |
| --- | --- | --- |
| gpt-image-1 | 22 April 2026 | **23 October 2026** |
| gpt-image-1.5, gpt-image-1.5-2025-12-16 | 2 June 2026 | **1 December 2026** |
| gpt-image-1-mini | 2 June 2026 | **1 December 2026** |
| chatgpt-image-latest | 2 June 2026 | **30 November 2026** |
| gpt-image-2, gpt-image-2-2026-04-21 | 10 November 2026 | **26 February 2027** |

OpenAI names **gpt-image-2.6-sunburst or gpt-image-2.6-flare** as the replacement for all of them. If your code still calls gpt-image-2, it has until **26 February 2027**; anything on the 1.x models is already off.

## Google Gemini API: Nano Banana is priced per image equivalent

Google's Gemini API pricing page states the image output cost **directly per image** as well as per million tokens, which makes it easier to compare than OpenAI's. The image models on the page on 19 December 2026 were:

| Model (API name) | Image output price | 1K image | 2K image | 4K image | Status |
| --- | --- | --- | --- | --- | --- |
| **Gemini Nano Banana 3** (`gemini-nano-banana-3`) | $30 / 1M tokens | **$0.0336** | $0.0504 | $0.113 | Current; also 8K at $0.3402 |
| **Gemini Nano Banana 2.1** (`gemini-nano-banana-2.1`) | $30 / 1M tokens | **$0.0336** | $0.0504 | $0.113 | Current |
| **Gemini 3.1 Flash Lite Image** — Nano Banana 2 Lite | $30 / 1M tokens | **$0.0336** | — | — | Current; batch $0.0168 at 1K |
| **Gemini 3.1 Flash Image** — Nano Banana 2 | $60 / 1M tokens | **$0.0672** | $0.101 | $0.151 | Current; 0.5K $0.045 |
| **Gemini 3 Pro Image** — Nano Banana Pro | $120 / 1M tokens | **$0.1344** | $0.1344 | $0.24 | Current |
| **Gemini 2.5 Flash Image** — Nano Banana | $0.039 per image | **$0.039** | — | — | **Deprecated; shuts down 15 March 2027** |

The batch prices are **half** the standard rates: Nano Banana 3 at 1K is **$0.0168** in batch, Nano Banana 2 is $0.0336 at 1K in batch, Nano Banana Pro is $0.067 at 1K/2K in batch, and Nano Banana 2 Lite is $0.0168 in batch. The deprecated Nano Banana drops to $0.0195 in batch and Flex.

Reading the table carefully matters because Google's names are confusing:

- **Nano Banana 2.1 is an update to Nano Banana 2** (Gemini 3.1 Flash Image) and costs **half as much per image** as the model it updates: $0.0336 at 1K against $0.0672. It also uses the more expensive $1.50-per-million input rate.
- **Nano Banana 3** is a separate, newer model (it adds native alpha transparency, layer decomposition, object segmentation and up to 8K) at the same $0.0336 for a 1K image; an 8K image costs $0.3402.
- **Nano Banana 2 Lite** matches the $0.0336 at 1K and has the cheapest input at $0.25 per million tokens.
- **Nano Banana Pro** at $0.1344 for a 1K or 2K image is four times the price of Nano Banana 3 — and $0.24 at 4K.

For 1,000 square 1K images on standard pricing: Nano Banana 3, Nano Banana 2.1 and Nano Banana 2 Lite are each **$33.60**; Nano Banana 2 is **$67.20**; Nano Banana Pro is **$134.40**; and the outgoing Nano Banana is **$39**.

Two extras appear on the same page: **image input** on Nano Banana 3, 2.1 and 2 Lite is $1.50 per million tokens (so edits cost a little more), and **Grounding with Google Search** is free for 5,000 search requests a month across Gemini 3 and newer models, then **$14 per 1,000 requests**, capped at 1,500 requests a day. Layered SVG output is billed at the standard image output token rate rather than a separate tier.

## fal: per-image prices, resolution tiers and third-party models

fal's pricing page lists prices **per image** "at the size each model's example request asks for". Its image catalogue on 19 December 2026 ran from $0.003 to $0.15 a 1K image:

| Model on fal (endpoint) | Per-image price | 1,000 images |
| --- | --- | --- |
| FLUX.1 [schnell] (`fal-ai/flux/schnell`) | **$0.003** | **$3** |
| FLUX 2 Flash (`fal-ai/flux-2/flash`) | $0.005 | $5 |
| Z Image Turbo | $0.005 | $5 |
| FLUX 3 Klein — 1K (`blackforestlabs/flux-3/klein/text-to-image`) | **$0.009** | **$9** |
| FLUX 2 (`fal-ai/flux-2`) | $0.012 | $12 |
| FLUX.1 [dev] (`fal-ai/flux/dev`) | $0.025 | $25 |
| FLUX 3.1 Image (`fal-ai/flux-3.1-image`) | **$0.03** | **$30** |
| FLUX.1 [dev] with LoRAs (`fal-ai/flux-lora`) | $0.035 | $35 |
| Seedream V4.5 (text-to-image or edit) | $0.04 | $40 |
| Fibo 2.0 Edit | $0.04 | $40 |
| MAI-Image-2.7 Edit | $0.043 | $43 |
| Nano Banana 2.1 (`fal-ai/nano-banana-2.1`) | $0.047 | $47 |
| **FLUX 3 Image — 1K** (`blackforestlabs/flux-3/text-to-image`) | **$0.048** | **$48** |
| FLUX 2 Edit (`fal-ai/flux-2/edit`) | $0.048 | $48 |
| Nano Banana 2 (`fal-ai/nano-banana-2`) | $0.08 | $80 |
| GPT Image 2 (`openai/gpt-image-2`) | $0.14 | $140 |
| Seedream 5.0 Pro | $0.14 | $140 |
| Nano Banana Pro (`fal-ai/nano-banana-pro`) | $0.15 | $150 |

The FLUX models get more expensive with resolution, and the tiers differ by model:

| Model | 0.75K / 768px | 1K | 1.5K | 2K | 4K |
| --- | --- | --- | --- | --- | --- |
| **FLUX 3.1 Image** | — | **$0.03** | — | $0.06 | $0.28 |
| **FLUX 3 Image** | $0.041 | **$0.048** | $0.07 | $0.10 | $0.61 |
| **FLUX 3 Klein** | $0.008 | **$0.009** | $0.011 | $0.014 | $0.036 |

That 4K tier is where the budget goes: one 4K FLUX 3 Image is **$0.61** — 12.7 times the 1K price, and dearer than a 1K Nano Banana Pro. FLUX 3 Klein at 4K is $0.036, roughly one seventeenth of FLUX 3 Image's 4K price. The 3.1 Image page notes that the price depends only on the selected resolution; aspect ratio does not change it. FLUX 3 Image Edit quotes a flat $0.048 per 1K image, regardless of how many reference images are sent.

fal's pricing page also says "your account's prices and discounts may differ", and its FLUX guide notes that server errors and time spent in the queue are never billed. There is no subscription or minimum: it is pay-per-use.

## Replicate: listed per-image prices plus time on the GPU

Replicate prices differently. Its pricing page says most public models are billed **by the time they take to run**, at a per-second hardware rate, while "some models are billed by input and output". On 19 December 2026 the per-image examples it listed were:

| Model on Replicate | Price | 1,000 images |
| --- | --- | --- |
| `black-forest-labs/flux-schnell` | $3.00 per thousand output images (**$0.003**) | **$3** |
| `black-forest-labs/flux-dev` | $0.025 per output image | $25 |
| `black-forest-labs/flux-1.1-pro` | $0.04 per output image | $40 |
| `recraft-ai/recraft-v3` | $0.04 per output image | $40 |
| `ideogram-ai/ideogram-v3-quality` | $0.09 per output image | $90 |

When a model is billed by GPU time, the image cost depends on the hardware and the seconds it takes:

| Hardware | Price per second | Per hour | Cost of one 5-second image | 1,000 images at 5 seconds |
| --- | --- | --- | --- | --- |
| Nvidia T4 | $0.000225 | $0.81 | $0.001125 | $1.13 |
| Nvidia L40S | $0.000975 | $3.51 | $0.004875 | $4.88 |
| Nvidia A100 (80GB) | $0.001400 | $5.04 | $0.007 | $7.00 |
| Nvidia H100 | $0.001525 | $5.49 | $0.007625 | $7.63 |

The five-second column is our arithmetic. It shows the trap: a model priced by the second on an H100 is **6.8 times** the cost of the same run on a T4, and warm-up, failures and retries all add seconds. Replicate also warns that **private models** usually run on dedicated hardware, so you pay for setup time, idle time and active time — unlike public models, where you pay only for processing.

## What 10,000 images cost

Scaling up brings batch discounts into play. These are standard and batch prices for square 1K images, 10,000 images a month:

| Provider / model | Standard | Batch |
| --- | --- | --- |
| fal FLUX.1 schnell | **$30** | — |
| fal FLUX 3 Klein | **$90** | — |
| fal FLUX 2 | $120 | — |
| OpenAI GPT-Image 2.6 — low | $247.20 | **$123.60** |
| fal FLUX 3.1 Image | $300 | — |
| Google Nano Banana 3 / Nano Banana 2.1 / Nano Banana 2 Lite | $336 | **$168** |
| Replicate FLUX 1.1 Pro | $400 | — |
| fal FLUX 3 Image | $480 | — |
| OpenAI GPT-Image 2.6 — high | $530 | **$265** |
| Google Nano Banana 2 | $672 | $336 |
| fal Nano Banana 2 | $800 | — |
| Replicate Ideogram v3 Quality | $900 | — |
| OpenAI GPT-Image 2.6 — max | $2,110 | **$1,055** |
| Google Nano Banana Pro | $1,344 | $672 |
| fal Nano Banana Pro | $1,500 | — |

At 10,000 images, the OpenAI batch discount is worth as much as choosing a cheaper model: **high-quality GPT-Image 2.6 drops from $530 to $265** — below Google's standard Nano Banana 2 rate. Google's batch discount is also exactly half.

## What makes the real bill higher than the sticker

- **Quality and resolution settings.** On OpenAI, max quality is **8.5 times** low quality for the same 1024×1024 square. On fal's FLUX 3 Image, 4K is **12.7 times** 1K.
- **Reference images and edits.** Every image you send in for an edit is billed as input — $8 per million image tokens on OpenAI, $1.50 per million on Google's newer Nano Banana models. A workflow that composites three reference photos into every output can add more than the output itself.
- **The Responses API.** On OpenAI, requests routed through the Responses API add the mainline model's token usage to the image bill.
- **Batch is asynchronous.** OpenAI's Batch API halves every rate, but you wait for results; Google's Batch tier does the same. If you need an image in seconds, you pay standard.
- **Retries and queue time.** fal says server errors and queue time are not billed; on time-billed Replicate models, every second of processing counts.
- **Retired models.** OpenAI's gpt-image-2 is gone on **26 February 2027**, and Google's original Nano Banana on **15 March 2027**. Budget for the migration now: the replacements are not necessarily priced the same (for Google, the newer Nano Banana 3 is cheaper per image at 1K than the older Nano Banana 2).

## Which provider fits which job

| If you need… | Best-priced option on 19 December 2026 | Cost per 1K image |
| --- | --- | --- |
| High-volume drafts, thumbnails, placeholders | fal or Replicate FLUX.1 schnell | **$0.003** |
| Cheap, decent open-weight images at volume | fal FLUX 3 Klein | $0.009 |
| A cheap current-generation model | fal FLUX 3.1 Image ($0.03) or Google Nano Banana 3 / 2.1 / 2 Lite ($0.0336) | $0.03–$0.034 |
| OpenAI-specific look with the lowest bill | GPT-Image 2.6 low, ideally batch | $0.0247 ($0.0124 batch) |
| Highest-quality OpenAI images | GPT-Image 2.6 high or max | $0.053–$0.211 |
| Google's best value edit + text / up to 8K | Nano Banana 3 or Nano Banana 2.1 | $0.0336 (1K) |
| One API key for many models | fal (FLUX, Nano Banana, Seedream, GPT Image 2, edit routes) | $0.003–$0.15 |
| Per-second control, self-hosted or fine-tuned models | Replicate | hardware time from $0.81/hour |

For a content or e-commerce team turning out 1,000 product images a month, **fal FLUX 3.1 Image at $30** or **Google Nano Banana 2.1 at $33.60** is roughly a tenth of **GPT-Image 2.6 at high quality ($53)** — and for 10,000 images in batch, **Google Nano Banana 3 at $168** or **OpenAI low at $123.60** is the floor for those two providers. The model matters more than the provider for most bills: moving from max to high quality on OpenAI saves **$0.158 an image**, which is more than the entire price of a Nano Banana 3 image.

## Sources

- OpenAI, [API pricing](https://developers.openai.com/api/docs/pricing) — GPT-Image 2.6 Sunburst and Flare: image input $8.00, cached input $2.00, image output $30.00, text input $5.00 per 1M tokens; batch $4.00 / $15.00 / $2.50; API usage billed separately from ChatGPT subscriptions; checked 19 December 2026.
- OpenAI, [Image generation guide](https://developers.openai.com/api/docs/guides/image-generation) — image output $30 per million billable tokens, calculator (GPT-Image 2.6, low, 1024×1024: 824 output tokens, $0.02472), quality options low/medium/high/xhigh/max, GPT-Image 2.5 token rates and cached input rule for the Responses API, SVG output billing, checked 19 December 2026.
- OpenAI, [Deprecations](https://developers.openai.com/api/docs/deprecations) — gpt-image-1 shut down 23 October 2026; gpt-image-1.5, gpt-image-1-mini and chatgpt-image-latest shut down 30 November / 1 December 2026; gpt-image-2 deprecated 10 November 2026, shut down 26 February 2027; checked 19 December 2026.
- Wireflow, [OpenAI Image Generation API Pricing: Cost per Image for GPT Image 2.6, 2.5 and 2 (2026)](https://www.wireflow.ai/blog/openai-image-generation-api-pricing), 26 November 2026 — per-quality token counts and costs for GPT-Image 2.6 at 1024×1024 (low $0.025, medium $0.043, high $0.053, xhigh $0.094, max $0.211) and size estimates, third-party calculation from OpenAI's formula, checked 19 December 2026.
- Google, [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) — Gemini Nano Banana 3, Nano Banana 2.1, Gemini 3.1 Flash Image (Nano Banana 2), Gemini 3.1 Flash Lite Image (Nano Banana 2 Lite), Gemini 3 Pro Image (Nano Banana Pro), Gemini 2.5 Flash Image (deprecated, shutdown 15 March 2027); per-image equivalents at 1K/2K/4K/8K; batch half price; Grounding with Google Search 5,000 free requests then $14 per 1,000; checked 19 December 2026.
- fal, [Pricing](https://fal.ai/pricing) — image model per-image prices, 1K rates for FLUX 3 Image ($0.048) and FLUX 3 Klein ($0.009), Nano Banana 2.1 ($0.047), Nano Banana 2 ($0.08), Nano Banana Pro ($0.15), GPT Image 2 ($0.14), Seedream V4.5 ($0.04), checked 19 December 2026.
- fal, [FLUX 3.1 Image model page](https://fal.ai/models/fal-ai/flux-3.1-image) — $0.03 at 1K, $0.06 at 2K, $0.28 at 4K per image; price depends only on resolution; checked 19 December 2026.
- fal, [FLUX 3 Image model page](https://fal.ai/models/blackforestlabs/flux-3/text-to-image) — $0.041 at 768×768, $0.048 at 1K, $0.07 at 1.5K, $0.10 at 2K, $0.607 at 4K; checked 19 December 2026.
- fal, [FLUX 3 Klein model page](https://fal.ai/models/blackforestlabs/flux-3/klein/text-to-image) — $0.008 at 768×768, $0.009 at 1K, $0.011 at 1.5K, $0.014 at 2K, $0.036 at 4K; checked 19 December 2026.
- fal, [FLUX image generation API guide](https://fal.ai/learn/tools/flux-image-generation-api), 6 November 2026 — FLUX 3 Image edit at $0.048 per 1K image regardless of references; FLUX 3 Klein LoRA endpoints; server errors and queue time never billed; checked 19 December 2026.
- Replicate, [Pricing](https://replicate.com/pricing) — per-image examples (flux-schnell $3.00 per thousand, flux-dev $0.025, flux-1.1-pro $0.04, recraft-v3 $0.04, ideogram-v3-quality $0.09), hardware rates (T4 $0.81/hr, L40S $3.51/hr, A100 80GB $5.04/hr, H100 $5.49/hr), time-based and private-model billing, checked 19 December 2026.
