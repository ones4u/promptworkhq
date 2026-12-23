---
title: "Open-weight LLM API prices in December 2026: Groq, Cerebras, SambaNova, Together, Fireworks and DeepInfra compared — gpt-oss-120b from $0.15 to $0.35 per million input tokens and what 3,000 tokens a second costs"
description: "On 23 December 2026 the same open-weight model sells at very different prices: gpt-oss-120b is $0.15/$0.60 per million tokens on Fireworks, $0.22/$0.59 on SambaNova, $0.33/$0.71 on Groq and $0.35/$0.75 on Cerebras, which publishes about 3,000 tokens a second against Groq's 500. DeepSeek V4.1 Flash runs $0.15/$0.60 on Fireworks, $0.24/$0.96 on Together and from $0.098/$0.294 on a 51%-off DeepInfra listing; GLM-5.3 is $1.26/$3.96 on Together, $1.40/$4.40 on Fireworks, $0.90/$4.00 before a 38% discount on DeepInfra and $2.80/$8.80 on SambaNova. Here is every published rate for the shared models, the providers' own speed claims, the spot, flex, priority and fast-endpoint tiers, and the cost of a 10-million-token workload."
slug: open-weight-llm-api-pricing-december-2026-groq-cerebras-sambanova-together-fireworks-deepinfra
date: 2026-12-23
tags: LLM API pricing, open-weight models, Groq, Cerebras, SambaNova, Together AI, Fireworks AI, DeepInfra, gpt-oss-120b, inference
---

**The same open-weight model can cost less than half as much per token depending on which API you call.** On **23 December 2026**, gpt-oss-120b is listed at **$0.15 per million input tokens and $0.60 per million output tokens on Fireworks** (Standard), **$0.22 / $0.59 on SambaNova**, **$0.33 / $0.71 on Groq** and **$0.35 / $0.75 on Cerebras** — and Cerebras is the one that publishes a speed figure of about **3,000 tokens a second** for it, against **500 tokens a second** on Groq. For DeepSeek V4.1 Flash, Fireworks ($0.15/$0.60) and Together ($0.24/$0.96 for the 1214 build) undercut DeepInfra's list price, but DeepInfra's page on the day showed a **51% discount** taking it to **$0.098/$0.294**.

Everything below was read from each provider's own pricing or model documentation on **23 December 2026**: Groq's Supported Models documentation (console.groq.com/docs/models), Cerebras's pricing page, SambaNova Cloud's plans and pricing page, together.ai/pricing and together.ai/serverless-inference, fireworks.ai/pricing and deepinfra.com/pricing. Prices are US dollars per million tokens, list prices before sales tax or VAT, and exclude enterprise contracts. Where a provider shows a discount or a limited-time listing, both the discounted and the list price are given.

## The short answer: gpt-oss-120b at four providers

| Provider | Input / 1M | Output / 1M | Cached input | Published speed | Notes |
| --- | --- | --- | --- | --- | --- |
| **Fireworks (Standard)** | **$0.15** | **$0.60** | $0.015 | Not per model on the pricing page; Fast tier is "100+ tokens/s", Ultra-fast "3–6x" Standard | Priority $0.18 / $0.72 |
| **SambaNova** | $0.22 | $0.59 | Not listed (N/A) | Not published on the pricing page | Cached pricing shown as N/A |
| **Groq** | $0.33 | $0.71 | Not listed | **500 t/s** | 131,072 context; 65,536 max completion; Developer plan 250K TPM / 1K RPM |
| **Cerebras (Developer)** | $0.35 | $0.75 | Not listed | **~3,000 t/s** | Developer tier is for development, evaluation and experimentation |
| Together | Not on the serverless list checked | — | — | — | Fine-tuning is listed at $2.50 per 1M (SFT) for gpt-oss-120B |
| DeepInfra | Not listed on the pricing page checked | — | — | — | Its price table starts with DeepSeek and Kimi |

Three things stand out. **Fireworks is the cheapest fixed-price gpt-oss-120b by a wide margin**, at less than half Cerebras's input rate. **Cerebras is the speed outlier**: its page lists about 3,000 tokens a second for GPT OSS 120B, roughly six times Groq's 500 t/s. And **Groq's price is not what it was a month ago**: third-party price trackers recorded Groq raising GPT OSS list prices on **1 December 2026**, with 120B input rising from $0.15 to $0.33 and output from $0.60 to $0.71, and 20B from $0.075 to $0.17 input and $0.30 to $0.36 output.

## The other shared models: side-by-side prices

Cells show input / output per million tokens. "—" means the model was not listed on that provider's pricing page checked on 23 December 2026. Discounts shown are the prices displayed on the provider's page, with the pre-discount list price in brackets.

| Model | Groq | Cerebras | SambaNova | Together | Fireworks (Standard) | DeepInfra |
| --- | --- | --- | --- | --- | --- | --- |
| **gpt-oss-120b** | $0.33 / $0.71 | $0.35 / $0.75 | **$0.22 / $0.59** | — | **$0.15 / $0.60** | — |
| **gpt-oss-20b** | $0.17 / $0.36 | — | — | — | — | — |
| **Qwen3.8 27B** | **$0.80 / $4.00** | $0.99 / $1.49 | — | — | — | $0.15 / $1.875 (25% off; list $0.20 / $2.50) |
| **DeepSeek V4.1 Flash 1214** | — | — | — | $0.24 / $0.96 | **$0.15 / $0.60** | **$0.098 / $0.294** (51% off; list $0.20 / $0.60) |
| **DeepSeek V4.1 Flash 1017** | — | — | — | $0.30 / $1.20 | $0.30 / $1.20 | $0.098 / $0.294 (51% off; list $0.20 / $0.60) |
| **GLM-5.3** | — | — | $2.80 / $8.80 | $1.26 / $3.96 | $1.40 / $4.40 | **$0.5625 / $2.50** (38% off; list $0.90 / $4.00) |
| **GLM-5.3 Flash** | — | — | — | $0.15 / $0.50 | $0.15 / $0.50 | $0.15 / $0.50 |
| **Kimi K3.1 Pro** | — | — | — | $2.00 / $10.00 | $2.00 / $10.00 | **$1.90 / $9.50** (5% off; list $2.00 / $10.00) |
| **Kimi K3** | — | — | — | $3.00 / $15.00 | $3.00 / $15.00 | **$2.85 / $14.25** |
| **Inkling 2 Small** | — | **$0.19 / $1.50** | — | $0.30 / $1.00 | — (Inkling 2 Mini $0.15 / $0.50) | — |
| **MiniMax M3.1 Flash** | — | — | $0.30 / $1.20 | $0.15 / $0.60 | — (MiniMax M3 $0.30 / $1.20) | — |
| **Nemotron 3 Ultra** | — | — | — | — | $0.60 / $2.40 | $0.50 / $2.20 |
| **DeepSeek V4 Pro** | — | — | — | — | — | $1.30 / $2.60 |
| **Llama 3.3 70B** | Contact Sales (Enterprise) | — | — | — | — | **$0.10 / $0.32** |
| **Llama 3.1 8B** | Contact Sales (Enterprise) | — | — | — | — | $0.02 / $0.04 |

A few notes on the gaps. **Groq's public price list is now very short**: its Supported Models page shows only gpt-oss-120b, gpt-oss-20b, Qwen3.8-27B (preview) and Whisper models with public prices, while Llama 3.1 8B and 3.3 70B carry "Contact Sales" under Enterprise. **Cerebras's self-serve Developer tier has three models** — GPT OSS 120B, Qwen 3.8 27B and Inkling 2 Small — and footnote it as available for evaluation "until January 13, 2027". **SambaNova lists four models**: GLM-5.3, MiniMax-M3.1-Flash, gemma-4-31B-it and gpt-oss-120b. **DeepInfra carries the widest catalogue** (DeepSeek, Kimi, GLM, Qwen, Llama, Gemma, Nemotron, and also Gemini, Claude and Mistral models), with several models on conspicuous percentage discounts.

## Speeds: who publishes tokens per second, and what they claim

Speed is where the providers differ most in what they are willing to put on the record.

| Provider | What its pricing page says about speed | Model-level figures published |
| --- | --- | --- |
| **Cerebras** | Lists speed beside each model | GPT OSS 120B ~3,000 t/s; Qwen 3.8 27B ~1,850 t/s; Inkling 2 Small ~2,000 t/s |
| **Groq** | Speed column for each model | GPT OSS 120B 500 t/s; GPT OSS 20B 1,000 t/s; Qwen3.8 27B 450 t/s; Llama 3.3 70B 280 t/s (Enterprise); Llama 3.1 8B 560 t/s (Enterprise) |
| **Together** | P50 output tokens per second measured on recent live traffic | Kimi K3.1 Pro 65; Kimi K3 100; GLM-5.3 185; GLM-5.3 Flash 275; DeepSeek V4.1 Flash 275; DeepSeek V4.1 Flash 1214 270; Inkling 2 Small 295; Tencent Hy4 155; DeepSeek V4.1 Flash 1214 Fast 650 |
| **Fireworks** | Tier-level claims only | Fast 100+ tokens/s; Ultra-fast "3-6x the output token speed of Standard, up to 8x on coding" (but Ultra-fast pricing is listed for only three models) |
| **DeepInfra** | No speed figures on the pricing page | — |
| **SambaNova** | No speed figures on the pricing page | — |

Together also publishes a comparison chart claiming its serverless endpoints are 1.8x faster than "the competitor average" on GLM-5.3 (101 vs 57 tok/s), 1.3x on GLM-5.3-Flash (109 vs 87), and 1.8x on DeepSeek V4.1 Flash (242 vs 132), based on a coding-agent workload measured 2 November to 2 December 2026 — its own measurement of two competitors' standard endpoints.

## What billing tiers sit on top of the list price

The headline rate is rarely the whole price list. Each provider sells the same model in several modes:

| Provider | Tiers and mechanics |
| --- | --- |
| **Fireworks** | **Standard**; **Priority** (roughly 1.25x to 1.5x Standard: gpt-oss-120b $0.18/$0.72, GLM 5.3 $1.75/$5.50, Kimi K3.1 Pro $3.00/$15.00); **Fast** (100+ t/s); **Ultra-fast** (Kimi K3.1 Pro preview $5.00/$25.00, DeepSeek V4.1 Flash 1017 $1.20/$4.80, DeepSeek V4.1 Flash 1214 preview $0.375/$1.50); **Spot** (50% off Standard, listed for a selected set of models, requests can fail with 429s); **Flex** (50% off Standard, slower, not preempted — on DeepSeek V4.1 Flash 1214 Flex halves input to $0.075 and makes cached input free, output stays $0.60); **Flex Spot** (half of Flex, Tier 3+ and Enterprise only). Cached input is billed at half price or less with no write fee. Payments are prepaid credits. |
| **DeepInfra** | **Standard** at the base price; **Priority** at 1.5x the base price; **Flex** at 0.8x the base price (for batch and async jobs that can wait; requests can queue or fail when a model is busy). The page also shows percentage discounts with the list price beside them, for example DeepSeek-V4.1-Flash-1214 at 51% off ($0.20 to $0.098 input; $0.60 to $0.294 output) and GLM-5.3 at 38% off ($0.90 to $0.5625 input; $4.00 to $2.50 output). |
| **Together** | Serverless per token with **no rate-limit tiers**; a **fast endpoint** for DeepSeek V4.1 Flash 1214 at 2x the standard price ($0.48/$1.92, P50 650 tok/s); **US-only** processing at us-api.together.ai at 1.25x the standard rate; batch inference (results within 24 hours, separate rate limits); zero data retention; dedicated GPU instances ($5.49/hr H100 to $15.79/hr GB300 NVL72). |
| **Cerebras** | **Developer** tier: self-serve pay-as-you-go with a one-time $5 promotional credit after adding a payment method (expires in 30 days), described as for development, evaluation and experimentation, not production. **Enterprise**: quote only, with production capacity, custom weights and fine-tuning services. |
| **Groq** | Single developer pay-as-you-go list with published TPM/RPM rate limits (gpt-oss-120b: 250K tokens per minute, 1,000 requests per minute); Llama models and some preview models are Enterprise or Contact Sales. |
| **SambaNova** | A single public table of input, cached input and output prices per million tokens; no tiers or speed columns shown on the pricing page. |

## What a workload costs: 10 million input plus 2 million output tokens

A simple five-to-one input-to-output mix, priced at each provider's base list rate (and, where a page displayed a discount, at the displayed discounted price):

| Model and provider | 10M input | 2M output | Total |
| --- | --- | --- | --- |
| DeepSeek V4.1 Flash 1214 — DeepInfra (51% off) | $0.98 | $0.59 | **$1.57** |
| gpt-oss-120b — Fireworks (Standard) | $1.50 | $1.20 | **$2.70** |
| DeepSeek V4.1 Flash 1214 — Fireworks (Standard) | $1.50 | $1.20 | **$2.70** |
| DeepSeek V4.1 Flash 1214 — DeepInfra (list) | $2.00 | $1.20 | **$3.20** |
| gpt-oss-120b — SambaNova | $2.20 | $1.18 | **$3.38** |
| DeepSeek V4.1 Flash 1214 — Together | $2.40 | $1.92 | **$4.32** |
| gpt-oss-120b — Groq | $3.30 | $1.42 | **$4.72** |
| gpt-oss-120b — Cerebras | $3.50 | $1.50 | **$5.00** |
| Qwen3.8 27B — DeepInfra (25% off) | $1.50 | $3.75 | **$5.25** |
| Qwen3.8 27B — DeepInfra (list) | $2.00 | $5.00 | **$7.00** |
| GLM-5.3 — DeepInfra (38% off) | $5.63 | $5.00 | **$10.63** |
| Qwen3.8 27B — Cerebras | $9.90 | $2.98 | **$12.88** |
| Qwen3.8 27B — Groq | $8.00 | $8.00 | **$16.00** |
| GLM-5.3 — DeepInfra (list) | $9.00 | $8.00 | **$17.00** |
| GLM-5.3 — Together | $12.60 | $7.92 | **$20.52** |
| GLM-5.3 — Fireworks (Standard) | $14.00 | $8.80 | **$22.80** |
| Kimi K3.1 Pro — DeepInfra (5% off) | $19.00 | $19.00 | **$38.00** |
| Kimi K3.1 Pro — Together or Fireworks | $20.00 | $20.00 | **$40.00** |
| GLM-5.3 — SambaNova | $28.00 | $17.60 | **$45.60** |

The spread is the point: the same 12 million tokens of gpt-oss-120b costs **$2.70 on Fireworks and $5.00 on Cerebras**, and the same 12 million tokens of GLM-5.3 ranges from **$17.00 on DeepInfra's list price to $45.60 on SambaNova**. If you are running a coding agent that leans on output tokens, the gap widens further because output is where the rates diverge most (Qwen3.8 27B: $1.49 on Cerebras versus $4.00 on Groq).

## Discrepancies and caveats to check before you commit

- **Groq's price history is moving.** Groq's own documentation on 23 December 2026 lists gpt-oss-120b at $0.33/$0.71 and gpt-oss-20b at $0.17/$0.36. Third-party trackers (PricingSaaS Pulse, TestedActually) recorded a price rise on 1 December 2026 from $0.15/$0.60 and $0.075/$0.30; one tracker's 22 December snapshot still showed gpt-oss-20b at $0.08 input, which does not match Groq's own page. Use the provider's page as the source of truth.
- **"Contact Sales" is not a price.** Groq's Llama 3.1 8B and 3.3 70B entries now read Contact Sales on the public models page, even though old list prices still circulate.
- **Cerebras's Developer tier is labelled non-production and its cheapest model is temporary.** Inkling 2 Small is footnoted as available for evaluation until **13 January 2027**; the $5 credit lasts 30 days.
- **DeepInfra's percentage discounts have no end date on the page.** The discounted figures are what the page displayed on 23 December 2026; the list price is the durable number.
- **Fireworks' Spot and Flex tiers trade availability or speed for 50%.** Spot requests can return 429 under load; Flex is explicitly built for background jobs and evals. Priority rates vary by model (1.25x for most listed models, 1.5x for Kimi K3.1 Pro and Kimi K3).
- **Together's speed numbers are P50 medians on its own traffic**, not guarantees, and its fast endpoint costs twice the standard rate for DeepSeek V4.1 Flash 1214.
- **VAT and sales tax are excluded** from every price above; SambaNova's cached input is only quoted for three of its four models (N/A for gpt-oss-120b).

## Sources

- Groq, [Supported Models](https://console.groq.com/docs/models?page=1&pageSize=100) — production and preview model tables: GPT OSS 120B 500 t/s $0.33 input / $0.71 output, 131,072 context, 65,536 max completion, 250K TPM / 1K RPM; GPT OSS 20B 1,000 t/s $0.17 / $0.36; Qwen3.8-27B 450 t/s $0.80 / $4.00 (preview); Whisper large-v3 $0.111 per hour and Whisper Large V3 Turbo $0.04 per hour; Llama 3.1 8B 560 t/s and Llama 3.3 70B 280 t/s marked Enterprise, Contact Sales; Orpheus TTS $22.00 and $40.00 per 1M characters; checked 23 December 2026.
- Cerebras, [Cerebras Inference Pricing](https://www.cerebras.ai/pricing) — Developer tier: GPT OSS 120B ~3,000 tokens/s, $0.35/M input, $0.75/M output; Qwen 3.8 27B ~1,850 tokens/s, $0.99 / $1.49; Inkling 2 Small ~2,000 tokens/s, $0.19 / $1.50; one-time $5 promotional credit expiring after 30 days; Developer tier described as for development, evaluation and experimentation, not production; Inkling 2 Small available for evaluation until 13 January 2027; checked 23 December 2026.
- SambaNova Cloud, [Pricing](https://cloud.sambanova.ai/plans/pricing) — GLM-5.3 $2.80 input / $0.14 cached / $8.80 output; MiniMax-M3.1-Flash $0.30 / $0.03 / $1.20; gemma-4-31B-it $0.38 / $1.15 (cached N/A); gpt-oss-120b $0.22 / $0.59 (cached N/A); checked 23 December 2026.
- Together AI, [Pricing](https://www.together.ai/pricing) — serverless rates GLM-5.3 $1.26 / $0.234 cached / $3.96, Kimi K3.1 Pro $2.00 / $0.20 / $10.00, Kimi K3 $3.00 / $0.30 / $15.00, Inkling 2 Small $0.30 / $0.03 / $1.00, DeepSeek V4.1 Flash 1214 $0.24 / $0.0048 / $0.96, DeepSeek V4.1 Flash 1017 and V4.1 Flash $0.30 / $0.006 / $1.20, MiniMax M3.1 Flash $0.15 / $0.015 / $0.60, GLM-5.3-Flash $0.15 / $0.03 / $0.50, Qwen3.5 9B $0.17 / $0.25, Nemotron 3.5 Super VL $0.15 / $0.02 / $0.50; dedicated GPU $5.49/hr (H100) to $15.79/hr (GB300 NVL72); fine-tuning gpt-oss-120B $2.50 SFT / $6.25 DPO per 1M tokens, minimum $6.00; checked 23 December 2026.
- Together AI, [Serverless Inference](https://www.together.ai/serverless-inference) — P50 tok/s figures (Kimi K3.1 Pro 65, Kimi K3 100, GLM-5.3 185, GLM-5.3-Flash 275, DeepSeek V4.1 Flash 275, DeepSeek V4.1 Flash 1214 270, Inkling 2 Small 295, Tencent Hy4 155, DeepSeek V4.1 Flash 1214 Fast 650); fast endpoint $0.48/$1.92 at 2x standard price; US-only processing at 1.25x; batch within 24 hours; zero data retention; competitor-average comparison Nov 2–Dec 2 2026; checked 23 December 2026.
- Fireworks, [Pricing](https://fireworks.ai/pricing) — serverless "from $0.05 / 1M input tokens"; Standard and Priority rates (OpenAI GPT OSS 120B Standard $0.15 / $0.015 cached / $0.60, Priority $0.18 / $0.018 / $0.72; Kimi K3.1 Pro $2.00 / $0.20 / $10.00, Priority $3.00 / $0.30 / $15.00; GLM 5.3 $1.40 / $0.26 / $4.40; DeepSeek V4.1 Flash 1214 $0.15 / $0.003 / $0.60; GLM 5.3 Flash $0.15 / $0.03 / $0.50; Nemotron 3.5 Lightning 30B A3B $0.05 / $0.01 / $0.20); Ultra-fast, Spot, Flex and Flex Spot tables; "cached input billed at half price or less, with no write fee"; prepaid credits; embeddings from $0.008 per 1M input tokens; checked 23 December 2026.
- DeepInfra, [Simple Pricing](https://deepinfra.com/pricing) — DeepSeek-V4.1-Flash-1017 and -1214 51% off ($0.20 / $0.006 cached to $0.098 / $0.0029 cached; output $0.60 to $0.294); GLM-5.3 38% off ($0.90 / $0.20 to $0.5625 / $0.125; output $4.00 to $2.50); Kimi-K3.1-Pro 5% off ($2.00 / $0.20 to $1.90 / $0.19; $10.00 to $9.50); Qwen3.8-27B 25% off ($0.20 / $0.05 to $0.15 / $0.0375; $2.50 to $1.875); DeepSeek-V4-Pro $1.30 / $0.10 / $2.60; Llama-3.3-70B-Instruct-Turbo $0.10 / $0.32; Llama-3.1-8B-Instruct-Turbo $0.02 / $0.04; gemma-4-31B-it $0.20 / $0.40; Nemotron 3 Ultra $0.50 / $0.10 / $2.20; service tiers Standard 1x, Priority 1.5x, Flex 0.8x; custom GPU A100 $1.49/GPU-hour to B300 $5.89/GPU-hour; checked 23 December 2026.
- PricingSaaS Pulse, [Groq more than doubles GPT OSS input prices, 120B now $0.33 per 1M tokens](https://pricingsaas.com/companies/groq/diffs/2026D335) (1 December 2026) and TestedActually, [Groq raises GPT-OSS token prices](https://testedactually.com/news/groq-gpt-oss-price-rise/) (1 December 2026) — third-party records of the 1 December 2026 increase; checked 23 December 2026.

For related pricing, see our guides to [LLM API pricing per million tokens](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [LLM gateway pricing](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/), [cloud GPU rental](/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200/), [AI code sandboxes](/blog/ai-code-sandbox-pricing-december-2026-e2b-daytona-modal/) and [vector database costs](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/).
