---
title: "AI fine-tuning in 2027: OpenAI's self-serve platform closed on 15 December and its fine-tuned GPT-4.1 models retire on 14 January — what Gemini tuning and Together AI cost instead"
description: "OpenAI shut its self-serve fine-tuning API and dashboard on 15 December 2026, ahead of its own 6 January 2027 deadline, and fine-tuned versions of GPT-4.1, GPT-4.1 mini, GPT-4o and GPT-4o mini shut down with their base models on 14 January 2027. That leaves Google's Gemini tuning and open-weight fine-tuning on Together AI as the main self-serve options. This guide sets out OpenAI's last published fine-tuning rates, every Gemini tuning price per million tokens, Together's per-model LoRA and full fine-tuning table with its minimum charges, worked budgets, and the serving bill that usually costs more than the training run."
seo_title: "AI fine-tuning 2027: OpenAI closed; Gemini vs Together cost"
seo_desc: "OpenAI shut self-serve fine-tuning on 15 Dec 2026 and its GPT-4.1 models retire 14 Jan 2027. Gemini tuning runs $1.50–$25 and Together $0.34–$40 per 1M."
slug: ai-fine-tuning-2027-openai-shutdown-gemini-together-pricing-training-cost-per-million-tokens
date: 2027-01-01
tags: AI fine-tuning, OpenAI, Google Gemini, Together AI, LLM pricing, API, 2027
---

## Quick Summary (TL;DR)

- **OpenAI's self-serve fine-tuning is over.** The fine-tuning API and the Fine-tuning tab in the dashboard shut down on **15 December 2026**, earlier than the 6 January 2027 date it had announced. Existing fine-tuned models keep working only until their base model shuts down: **gpt-4.1, gpt-4.1-mini, gpt-4o and gpt-4o-mini on 14 January 2027** (gpt-6-luna is the named replacement), with gpt-4.1-nano already gone on 23 October 2026. OpenAI's last published fine-tuning rates were **$3 to $25 per million training tokens** and **$0.30 to $3.75 in / $1.20 to $15 out** per million for inference.
- **The two self-serve routes left in January 2027 are Google Gemini tuning and Together AI's open-weight fine-tuning.** Google lists supervised Gemini tuning at **$1.50 to $25 per million training tokens** (Gemini 2.5 Flash Lite $1.50, Gemini 3.5 Flash Lite and 3.1 Flash Lite $3, Gemini 2.5 Flash $5, Gemini 3.5 Flash and 3.8 Flash $10, Gemini 2.5 Pro $25), billed as $0.0015 to $0.025 per 1,000 tokens. Together AI lists **$0.34 to $40 per million** for LoRA supervised fine-tuning (Qwen 3.5 9B and Llama 3.1 8B $0.34; Qwen 3.8 27B $1.05; Llama 3.3 70B $2.03; gpt-oss-120B $2.50; Kimi K2.6 $15; GLM-5.3 $40), with a minimum charge of **$4 to $60 per job**.
- **Training is usually the small bill; serving is the big one.** A 10-million-token dataset trained for three epochs (30 million training tokens) costs **$10.20 on Qwen 3.5 9B via Together, $31.50 on Qwen 3.8 27B, $90 on Gemini 3.5 Flash Lite and $300 on Gemini 3.5 Flash**. But a tuned Together model runs on a dedicated endpoint billed by the GPU-hour (H100 from $5.49 an hour), while a Gemini 3.1 Flash Lite, 3.5 Flash or 3.5 Flash Lite tuned endpoint costs 1.5× the base model price in a non-global region. Checked 2027-01-01.

Fine-tuning — training an existing model on your own examples so it learns a format, a tone or a narrow task — was for years the default answer to "the model is not quite right". In January 2027 the honest answer has changed: the biggest provider has closed the self-serve door, the remaining managed options bill in different units, and a well-built prompt with retrieval is often cheaper than any fine-tune.

This guide collects what each provider's own pricing page says on <time datetime="2027-01-01">1 January 2027</time>, with OpenAI's final published rates included for the companies still running a tuned GPT model. All prices are in US dollars, per million tokens unless stated, before tax. **Checked 2027-01-01.**

## OpenAI: the platform closed, the models are on a clock

OpenAI's deprecations page sets out how self-serve fine-tuning ended:

| Date | What happened |
| --- | --- |
| 7 May 2026 | Organisations that had never run a fine-tuning job could no longer create one |
| 2 July 2026 | Organisations that had not run inference on a fine-tuned model in the past 60 days could no longer create training jobs |
| **15 December 2026** | **Self-serve fine-tuning API and the dashboard Fine-tuning tab shut down** (brought forward from 6 January 2027) |
| 23 October 2026 | gpt-4.1-nano and its fine-tuned versions shut down |
| **14 January 2027** | **gpt-4o, gpt-4o mini, gpt-4.1 and gpt-4.1 mini shut down, with their fine-tuned versions following the same schedule** |

After 15 December 2026 the `/v1/fine_tuning` endpoints return HTTP 410: no new jobs, no job history, no checkpoint listing. Existing tuned models can still be called through the Responses and Chat Completions APIs until their base model shuts down. OpenAI names gpt-6-luna as the replacement for the GPT-4.1 and GPT-4o families, and none of the GPT-5 or GPT-6 models has ever been offered for self-serve fine-tuning.

OpenAI's pricing page still listed the fine-tuning rates for the deprecated models. These are last published rates, useful only for budgets on existing tuned models:

| Base model | Training / 1M tokens | Input / 1M | Cached input / 1M | Output / 1M | Shutdown |
| --- | --- | --- | --- | --- | --- |
| gpt-4.1-2025-04-14 | **$25.00** | $3.00 | $0.75 | $12.00 | 14 January 2027 |
| gpt-4.1-mini-2025-04-14 | **$5.00** | $0.80 | $0.20 | $3.20 | 14 January 2027 |
| gpt-4o-2024-08-06 | **$25.00** | $3.75 | $1.875 | $15.00 | 14 January 2027 |
| gpt-4o-mini-2024-07-18 | **$3.00** | $0.30 | $0.15 | $1.20 | 14 January 2027 |

## Google Gemini tuning: the managed option

Google Cloud sells supervised (and, for some models, reinforcement or preference) tuning on its Gemini platform. Using the price list as read on 1 January 2027:

| Gemini model | Method | Published price per 1,000 training tokens | Per 1 million training tokens |
| --- | --- | --- | --- |
| Gemini 3.8 Flash | Supervised fine-tuning | $0.01 | **$10.00** |
| Gemini 3.5 Flash | Supervised and reinforcement-learning fine-tuning | $0.01 | **$10.00** |
| Gemini 3.5 Flash Lite | Supervised fine-tuning | $0.003 | **$3.00** |
| Gemini 3.1 Flash Lite | Supervised and reinforcement-learning fine-tuning | $0.003 | **$3.00** |
| Gemini 2.5 Pro | Supervised fine-tuning | $0.025 | **$25.00** |
| Gemini 2.5 Flash | Supervised or preference tuning | $0.005 | **$5.00** |
| Gemini 2.5 Flash Lite | Supervised or preference tuning | $0.0015 | **$1.50** |
| Gemma 3 1B IT | Supervised fine-tuning | — | **$0.47** |

Three things to know before budgeting a Gemini tune:

- **Training tokens are your dataset multiplied by the epochs.** Google charges for every token the training reads, so a 10-million-token dataset trained for three epochs bills as 30 million tokens.
- **Serving a tuned model has its own rule.** For Gemini 3.1 Flash Lite, 3.5 Flash and 3.5 Flash Lite, the tuned-model prediction price is **1.5 times the base model price in a non-global region**, and the same as the base model on the global endpoint. Other Gemini tuned models cost the same as their base model to run. For example, Gemini 3.5 Flash-Lite base input is listed at $0.30 per million tokens globally, $0.33 in a non-global region.
- **The 2.5 models are near the end of their life.** Google's model-version page gives 20 October 2026 as the retirement date for Gemini 2.5 Pro, 2.5 Flash and 2.5 Flash Lite, yet the supervised-tuning page still listed all three as supported on 30 December 2026. Treat the 2.5 rows as legacy prices and start new work on a 3.x Flash model.

The models Google lists as supporting supervised fine-tuning as of 25 December 2026 are Gemini 3.8 Flash, Gemini 3.5 Flash, Gemini 3.5 Flash Lite, Gemini 3.1 Flash Lite, Gemini 2.5 Pro, Gemini 2.5 Flash and Gemini 2.5 Flash Lite.

## Together AI: open-weight fine-tuning with 30-plus models

Together AI bills fine-tuning by the tokens processed across training and validation: **(epochs × training dataset tokens) + (evaluations × validation dataset tokens)**. Every job has a minimum charge that depends on the model, from **$4.00** on small models to **$60.00** on the largest. It sells both LoRA adapters (the cheaper column) and full fine-tuning.

LoRA supervised fine-tuning (and DPO, which is about 2.5 times the supervised rate), per million tokens:

| Model | Supervised (LoRA) | DPO | Minimum charge per job |
| --- | --- | --- | --- |
| Qwen 3.5 9B / Qwen 3.5 4B | **$0.34** | $0.84 | $4.00 |
| Llama 3.1 8B | **$0.34** | $0.84 | $4.00 |
| gpt-oss-20B | $0.40 | $1.00 | $4.00 |
| Qwen 3.5 27B / Qwen 3.5 35B A3B | $1.05 | $2.62 | $4.00 |
| Qwen 3.6 27B / Qwen 3.6 35B A3B | $1.05 | $2.62 | $4.00 |
| Qwen 3.8 27B | **$1.05** | $2.62 | $4.00 |
| Gemma 4 26B A4B / Gemma 4 31B | $1.05 | $2.62 | $4.00 |
| Nemotron 3.5 Lightning 30B A3B | $1.05 | $2.62 | $4.00 |
| Mixtral 8x7B Instruct v0.1 | $1.05 | $2.62 | $4.00 |
| Llama 4 Scout | $2.10 | $5.25 | $6.00 |
| Llama 3.3 70B | **$2.03** | $5.08 | $4.00 |
| gpt-oss-120B | **$2.50** | $6.25 | $6.00 |
| Nemotron 3.5 Super VL 120B A12B | $4.00 | $10.00 | $10.00 |
| Qwen 3.5 122B A10B | $4.20 | $10.50 | $10.00 |
| Qwen 3.5 397B A17B | $5.60 | $14.00 | $22.00 |
| Llama 4 Maverick | $5.60 | $14.00 | $16.00 |
| DeepSeek V4 Flash | $6.00 | $15.00 | $12.00 |
| DeepSeek-V3.1 | $7.00 | $17.50 | $20.00 |
| Kimi K2.6 / Kimi K2.7 Code | $15.00 | $37.50 | $60.00 |
| GLM-5.1 / GLM-5.2 / GLM-5.3 | $40.00 | $100.00 | $60.00 |

Full fine-tuning on Together is priced separately and in the same range for small models: Llama 3.1 8B **$0.38**, Qwen 3.5 9B **$0.38**, Qwen 3.8 27B **$1.16**, Gemma 4 31B $1.16, Llama 3.3 70B **$2.24**, with DPO roughly 2.5 times those figures.

Serving the tuned model is a separate bill. Together's fine-tuning documentation says a fine-tuned model is hosted on a dedicated endpoint billed by the minute; its pricing page lists dedicated inference at **$5.49 a GPU-hour for an NVIDIA HGX H100**, $5.99 for an H200, $9.29 for a B200, $11.49 for a B300 and $15.79 for a GB300. At $5.49 an hour, one H100 running continuously costs about **$4,008 a month** — more than most training jobs in this article.

## What a fine-tune actually costs: worked budgets

Take a **10-million-token training dataset, trained for three epochs = 30 million training tokens**, with no evaluation passes:

| Provider and model | Arithmetic | Training cost |
| --- | --- | --- |
| Together AI, Qwen 3.5 9B (LoRA) | 30 × $0.34 | **$10.20** |
| Together AI, Qwen 3.8 27B (LoRA) | 30 × $1.05 | **$31.50** |
| Together AI, Qwen 3.5 397B A17B (LoRA) | 30 × $5.60 | **$168.00** |
| Together AI, DeepSeek V3.1 (LoRA) | 30 × $7.00 | **$210.00** |
| Together AI, Kimi K2.7 Code (LoRA) | 30 × $15.00 | **$450.00** |
| Together AI, GLM-5.3 (LoRA) | 30 × $40.00 | **$1,200.00** |
| Google, Gemini 3.5 Flash Lite | 30 × $3.00 | **$90.00** |
| Google, Gemini 2.5 Flash | 30 × $5.00 | **$150.00** |
| Google, Gemini 3.5 Flash / 3.8 Flash | 30 × $10.00 | **$300.00** |
| Google, Gemini 2.5 Pro | 30 × $25.00 | **$750.00** |
| OpenAI legacy, gpt-4.1-mini (no new jobs) | 30 × $5.00 | $150.00 |
| OpenAI legacy, gpt-4.1 (no new jobs) | 30 × $25.00 | $750.00 |

For a small job — **3 million training tokens** — Together's minimum charge bites: Qwen 3.8 27B at $1.05 would be $3.15, but the minimum is **$4.00**, and Kimi K2.7 Code at $15 would be $45, below its **$60.00** minimum.

The serving side can be illustrated with OpenAI's final published rates. For a tuned model handling **50 million input and 10 million output tokens a month**:

| Tuned model (legacy OpenAI rates) | Monthly inference cost |
| --- | --- |
| gpt-4o-mini | $15.00 + $12.00 = **$27.00** |
| gpt-4.1-mini | $40.00 + $32.00 = **$72.00** |
| gpt-4.1 | $150.00 + $120.00 = **$270.00** |
| gpt-4o | $187.50 + $150.00 = **$337.50** |

That is why "fine-tune a cheap model" is often the worst of both worlds: training a gpt-4.1-mini costs $5 per million tokens, but running it costs 2.7 times what the base mini model did — and both are switched off on 14 January 2027.

## What about Fireworks, and the other routes?

- **Fireworks** reported in December 2026 that it had stopped accepting managed SFT and DPO jobs in November 2026, after it stopped storing customer datasets. Its Serverless Training API (which bills prefill, sample and train meters separately; for example Qwen 3.8 27B at $4.10 per million training tokens) and dedicated training by the GPU-hour (from $8.00 for H100 and H200) were still listed. Check Fireworks' own pricing page before planning on it — this detail comes from a third-party price compilation, not from Fireworks' page.
- **Prompting and retrieval first.** If the problem is knowledge (your own documents, prices, policies), retrieval-augmented generation is usually the cheaper fix: an embedding and rerank bill of a few dollars a month plus a vector store, against a training run and a dedicated endpoint. Our guides to LLM API pricing, embedding and rerank pricing, and vector-database costs break those numbers down.
- **Open-weight models without fine-tuning.** Many open-weight API providers sell the base model per token with no training step at all; if a strong prompt on a 70B-or-larger open model does the job, there is nothing to train or host.

## A short decision list

1. **Do you need new knowledge?** Use retrieval or a longer prompt, not fine-tuning.
2. **Do you need a fixed output format, a consistent tone, or a cheaper small model for one narrow task?** Fine-tuning can pay — but on a model you can keep serving.
3. **Which provider?** Google Gemini tuning if you are already on Google Cloud and want a managed service (Gemini 3.5 Flash Lite at $3 per million training tokens is the value row). Together AI if an open-weight model fits and you want the lowest training rate or a specific model such as GLM-5.3 or a Qwen.
4. **Have you priced the serving bill?** A dedicated GPU at $5.49 an hour is about $4,008 a month; a tuned Gemini endpoint is 1.5× base in a non-global region. Training is the one-off; serving is the bill that repeats.

## What this guide is not

It compares published list prices and billing rules as read on 1 January 2027; it does not tell you whether fine-tuning will improve your model's output, and it does not cover enterprise or volume discounts. Prices and model availability change often — OpenAI's own deadlines moved twice — so confirm on the provider's pricing page before committing. Where a figure came from a third-party compilation rather than the provider's own page, it is marked as such in the sources.

## Frequently Asked Questions

### Can I still fine-tune a model on OpenAI in 2027?

**No — not through the self-serve platform.** OpenAI shut the fine-tuning API and the dashboard's Fine-tuning tab on **15 December 2026**. Organizations that had never run a fine-tuning job lost access earlier (7 May 2026), and existing tuned models only keep working until their base model shuts down: **14 January 2027 for gpt-4.1, gpt-4.1-mini, gpt-4o and gpt-4o mini**. The `/v1/fine_tuning` endpoints now return HTTP 410.

### What are the alternatives to OpenAI fine-tuning?

The two main self-serve options are **Google's Gemini tuning** on Google Cloud (supervised tuning $1.50 to $25 per million training tokens) and **Together AI** for open-weight models ($0.34 to $40 per million for LoRA supervised fine-tuning, with $4 to $60 minimum charges per job). Fireworks reported that it stopped accepting managed SFT and DPO jobs in November 2026. For knowledge-based problems, retrieval-augmented generation is usually cheaper than either.

### How much does Gemini fine-tuning cost?

Per million training tokens: **Gemini 2.5 Flash Lite $1.50, Gemini 3.5 Flash Lite $3, Gemini 3.1 Flash Lite $3, Gemini 2.5 Flash $5, Gemini 3.5 Flash $10, Gemini 3.8 Flash $10, Gemini 2.5 Pro $25** (published as $0.0015 to $0.025 per 1,000 tokens). A 10-million-token dataset trained for 3 epochs (30 million tokens) costs **$90 on Gemini 3.5 Flash Lite** and **$300 on Gemini 3.5 Flash**.

### How much does Together AI cost to fine-tune?

Together charges per million tokens processed: LoRA supervised fine-tuning is **$0.34 on Llama 3.1 8B and Qwen 3.5 9B, $1.05 on Qwen 3.8 27B, $2.03 on Llama 3.3 70B, $2.50 on gpt-oss-120B, $15 on Kimi K2.6 and K2.7 Code, and $40 on GLM-5.3**, with minimum charges of $4 to $60 per job; full fine-tuning is $0.38 to $2.24 on small models. DPO is about 2.5 times the supervised rate, and validation tokens are billed too.

### Is fine-tuning cheaper than just prompting?

Usually not once serving is counted. Training can be as little as **$10.20** for a 30-million-token LoRA run on Qwen 3.5 9B, but a fine-tuned Together model runs on a dedicated endpoint — from **$5.49 per GPU-hour**, about $4,008 a month if held continuously — and a Gemini tuned endpoint costs 1.5× the base model price in a non-global region. Use fine-tuning for format, tone or a narrow task; use retrieval for knowledge.

### What happened to my existing fine-tuned OpenAI model?

It can still be called through the Responses and Chat Completions APIs until its base model shuts down. **gpt-4.1-nano shut down on 23 October 2026**, and **gpt-4.1, gpt-4.1-mini, gpt-4o and gpt-4o mini shut down on 14 January 2027**; OpenAI names gpt-6-luna as the replacement. Job history and checkpoint listings are no longer available through the API, though saved file IDs can still be used to download training, validation and result files.

## Related guides

More on API and AI cost planning: [LLM API pricing per million tokens](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [embedding and rerank API pricing](/blog/embedding-rerank-api-pricing-december-2026-openai-gemini-cohere-voyage-jina-mistral/), [vector database and RAG costs](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [open-weight LLM API pricing](/blog/open-weight-llm-api-pricing-december-2026-groq-cerebras-sambanova-together-fireworks-deepinfra/), [cloud GPU rental pricing](/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200/), [LLM observability pricing](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/), [LLM gateway pricing](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/) and [the AI API and SaaS cost optimisation playbook](/blog/ai-api-saas-cost-optimization-playbook-2027-ebook-announcement/).

## Sources (all checked 2027-01-01)

- OpenAI, [Deprecations](https://developers.openai.com/api/docs/deprecations) — self-serve fine-tuning API and dashboard shut down 15 December 2026 (originally 6 January 2027); new organizations blocked 7 May 2026, organizations without recent inference blocked 2 July 2026; `/v1/fine_tuning` endpoints return HTTP 410; job history no longer available; gpt-4o, gpt-4o mini, gpt-4.1 and gpt-4.1 mini shut down 14 January 2027 with fine-tuned versions following the base model, replacement gpt-6-luna; gpt-4.1-nano shut down 23 October 2026; checked 2027-01-01.
- OpenAI, [Supervised fine-tuning](https://developers.openai.com/api/docs/guides/supervised-fine-tuning) — self-serve API and dashboard shut down 15 December 2026; existing fine-tuned models usable until the base model shuts down; gpt-4.1-2025-04-14 and gpt-4.1-mini-2025-04-14 fine-tunes shut down 14 January 2027; checked 2027-01-01.
- OpenAI, [API pricing](https://developers.openai.com/api/docs/pricing) — fine-tuning section, last published rates for deprecated models: gpt-4.1 $25.00 training / $3.00 input / $0.75 cached / $12.00 output; gpt-4.1-mini $5.00 / $0.80 / $0.20 / $3.20; gpt-4o $25.00 / $3.75 / $1.875 / $15.00; gpt-4o-mini $3.00 / $0.30 / $0.15 / $1.20. The pricing page could not be retrieved directly in this check; the rates are those recorded from the page by two independent readings (biegao.ai, 24 November 2026; LLM Cost Lab, 21 December 2026), checked 2027-01-01.
- Google Cloud, [Gemini platform pricing](https://cloud.google.com/model-garden/pricing) — model tuning: Gemini 3.8 Flash $0.01 per 1,000 tokens, Gemini 3.5 Flash $0.01, Gemini 3.5 Flash Lite $0.003, Gemini 3.1 Flash Lite $0.003, Gemini 2.5 Pro $0.025, Gemini 2.5 Flash $0.005, Gemini 2.5 Flash Lite $0.0015, Gemma 3 1B IT $0.47 per 1 million; tuned endpoint prediction price 1.5× base in non-global regions for Gemini 3.1 Flash Lite, 3.5 Flash and 3.5 Flash Lite, same as base in global region; checked 2027-01-01.
- Google Cloud, [About supervised fine-tuning for Gemini models](https://docs.cloud.google.com/gemini/platform/models/capabilities/tuning/supervised-tuning) — supported models (Gemini 3.8 Flash, 3.5 Flash, 3.5 Flash Lite, 3.1 Flash Lite, 2.5 Pro, 2.5 Flash, 2.5 Flash Lite), training tokens = dataset tokens × epochs; last updated 25 December 2026; checked 2027-01-01.
- Together AI, [Pricing](https://www.together.ai/pricing) — fine-tuning table: LoRA supervised and DPO rates plus minimum charges (Qwen 3.5 9B $0.34/$0.84/$4; Llama 3.1 8B $0.34/$0.84/$4; Qwen 3.8 27B $1.05/$2.62/$4; Llama 3.3 70B $2.03/$5.08/$4; gpt-oss-120B $2.50/$6.25/$6; Kimi K2.6 and K2.7 Code $15/$37.50/$60; GLM-5.3 $40/$100/$60); full fine-tuning (Llama 3.1 8B $0.38, Qwen 3.5 9B $0.38, Qwen 3.8 27B $1.16, Llama 3.3 70B $2.24); dedicated inference $5.49/hour H100, $5.99 H200, $9.29 B200, $11.49 B300, $15.79 GB300; checked 2027-01-01.
- Together AI, [Fine-tuning pricing documentation](https://docs.together.ai/docs/fine-tuning/pricing) — billed on training tokens × epochs plus validation tokens × evaluations; minimum charge from $4.00; hosting on a dedicated endpoint billed separately by the minute; checked 2027-01-01.
- Metarix, [Fine-Tuning API Pricing: Costs Compared](https://metarix.io/fine-tuning-api-pricing) — third-party compilation, updated 24 December 2026: reports that Fireworks stopped accepting managed SFT and DPO jobs in November 2026; Fireworks Serverless Training train meter $4.10 per million for Qwen 3.8 27B and dedicated training from $8.00 per hour for H100/H200; Google Cloud Llama prices; checked 2027-01-01 (used only for the Fireworks paragraph and cross-checks).
- LLM Cost Lab, [OpenAI is winding down self-serve fine-tuning](https://llmcostlab.com/news/openai-fine-tuning-wind-down/) — third-party, updated 21 December 2026: self-serve fine-tuning API shut 15 December 2026; worked monthly inference examples at 50M input and 10M output tokens ($270 gpt-4.1, $72 gpt-4.1 mini, $337.50 gpt-4o, $27 gpt-4o mini); checked 2027-01-01.
