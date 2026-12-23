---
title: "Embedding and reranking API pricing in December 2026: OpenAI from $0.02, Gemini Embedding from $0.15, Cohere Embed 5 from $0.08, Voyage from $0.02 and Jina from $0.02 per million tokens — with rerank costs from $0.02"
description: "Embedding APIs are priced per million input tokens, and in December 2026 the spread runs from Cloudflare Workers AI's embeddinggemma-2 at $0.0017 to Google's gemini-embedding-2 at $0.20. OpenAI's text-embedding-3-small is $0.02 and 3-large $0.13; Gemini Embedding is $0.15 standard or $0.075 batch; Cohere Embed 5 is $0.08 Fast and $0.12 Pro; Voyage 4 is $0.02 to $0.12 with 200 million free tokens; Jina is $0.05 with 10 million free; Mistral Embed is $0.10. Reranking has just split into two billing models: Cohere Rerank 5 bills per token from $0.02 while Rerank 4 and 3.5 bill $2.00 per 1,000 searches. Here are the rates, free tiers, dimensions, limits and worked costs."
slug: embedding-rerank-api-pricing-december-2026-openai-gemini-cohere-voyage-jina-mistral
date: 2026-12-23
tags: embedding API, reranking, RAG, vector search, OpenAI embeddings, Gemini Embedding, Cohere Embed, Voyage AI, Jina AI, Mistral, pricing, December 2026
---

**Embedding APIs charge for input tokens and nothing for the vector they return, which makes a per-million-token comparison surprisingly revealing.** In December 2026 the published list price for a general-purpose text embedding ranges from **$0.0017 per million tokens** on Cloudflare Workers AI (embeddinggemma-2) and **$0.02** on OpenAI's text-embedding-3-small, Voyage's voyage-4-lite and Jina's nano models, through **$0.08–$0.12** for Cohere's Embed 5, up to **$0.20** for Google's multimodal gemini-embedding-2. Batch discounts of 33% to 50% and free-token allowances can change the bill more than the headline rate.

**Reranking is where the pricing model itself changed this autumn.** Cohere's Rerank 5 (launched at the end of September 2026) bills **per token — $0.02 per million for Fast and $0.05 for Pro** — while Cohere's older Rerank v4 and v3.5 still bill **$2.00 to $2.50 per 1,000 searches**. Voyage and Jina bill rerankers per token at $0.05 (Voyage $0.02 for Lite). At 100 documents of 500 tokens per search, Cohere Rerank 5 Fast and Voyage rerank-3-lite come out around **$1.00 per 1,000 searches**, while Rerank 5 Pro, Rerank v4 Fast and Voyage rerank-3 land around **$2.00–$2.50**.

Everything below was checked on **23 December 2026** against the providers' own pricing and model pages — OpenAI's API pricing and model pages, Google AI Studio's Gemini API pricing and model pages, Cohere's pricing page and its Embed 5 and Rerank 5 announcements, Voyage AI's pricing documentation, Jina AI's pricing dashboard and model catalogue, Mistral's inference pricing, Cloudflare Workers AI pricing, and Amazon Bedrock pricing — plus the price-comparison dataset at BroadRouter (updated 20 December 2026) where a page did not print a value.

## Text embedding prices per million input tokens

Standard pay-as-you-go list price, first tier, in US dollars.

| Provider | Model | Per 1M tokens | Batch | Free allowance | Dimensions | Max input |
| --- | --- | --- | --- | --- | --- | --- |
| OpenAI | text-embedding-3-small | **$0.02** | No batch rate listed | None stated | 1,536 | 8,192 tokens |
| OpenAI | text-embedding-3-large | **$0.13** | No batch rate listed | None stated | 3,072 | 8,192 tokens |
| OpenAI | text-embedding-ada-002 (older) | $0.10 | No batch rate listed | None stated | 1,536 | Not stated on the pricing page |
| Google Gemini API | gemini-embedding-001 (text) | **$0.15** | **$0.075** | Free tier (data used to improve products) | 128–3,072 (recommended 768 / 1,536 / 3,072) | 2,048 tokens |
| Google Gemini API | gemini-embedding-2 (text) | **$0.20** | **$0.10** | Free tier | 128–3,072 | 8,192 tokens |
| Cohere | Embed 5 Fast | **$0.08** | — | Trial key (rate-limited, non-production) | 256–2,048 | 128K tokens |
| Cohere | Embed 5 Pro | **$0.12** | — | Trial key | 256–2,048 | 128K tokens |
| Cohere | Embed 4 | $0.12 | — | Trial key | 1,536 | 128K tokens |
| Voyage AI | voyage-4-lite | **$0.02** | 33% off (Batch API) | **200M tokens** per account | 256–2,048 | 32,000 tokens |
| Voyage AI | voyage-4 | **$0.06** | 33% off | 200M tokens | 256–2,048 | 32,000 tokens |
| Voyage AI | voyage-4-large | **$0.12** | 33% off | 200M tokens | 256–2,048 | 32,000 tokens |
| Voyage AI | voyage-context-4 / voyage-code-4 | $0.12 | 33% off | 200M tokens | — | — |
| Voyage AI | voyage-finance-2 / voyage-law-2 | $0.12 | 33% off | 50M tokens | — | — |
| Jina AI | jina-embeddings-v5-text-nano / v5-omni-nano | **$0.02** | — | **10M tokens** per new key (once) | — | 8K tokens |
| Jina AI | jina-embeddings-v5-text-small / v5-omni-small | **$0.05** | — | 10M tokens | — | 32K tokens |
| Jina AI | jina-embeddings-v3 / v4 / clip-v2 | $0.05 | — | 10M tokens | v4: 2,048 (128–2,048) | v4: 32K tokens |
| Mistral | mistral-embed | **$0.10** | **$0.05** | None stated | 1,024 | 8,000 tokens |
| Mistral | codestral-embed | **$0.15** | **$0.075** | None stated | 1,536 default (up to 3,072) | 8,000 tokens |
| Cloudflare Workers AI | embeddinggemma-2 | **$0.0017** | — | 10,000 Neurons/day (shared) | 768 (selectable 128/256/512/768) | 8,192 tokens |
| Cloudflare Workers AI | bge-m3 / qwen3-embedding-0.6b | $0.012 | — | 10,000 Neurons/day | — | — |
| Cloudflare Workers AI | bge-small-en-v1.5 | $0.02 | — | 10,000 Neurons/day | 384 | 512 tokens |
| Cloudflare Workers AI | bge-base-en-v1.5 | $0.067 | — | 10,000 Neurons/day | 768 | 512 tokens |
| Amazon Bedrock | Titan Text Embeddings V2 | $0.02 | **$0.01** | None stated | 256 / 512 / 1,024 | 8,192 tokens (50,000 chars) |
| Azure OpenAI | text-embedding-3-small (East US) | $0.022 | — | None stated | — | — |

Two pricing footnotes from the providers: Voyage's **Batch API gives 33% off** current models with a 12-hour completion window, and free tokens do not apply to batch usage; Jina sells prepaid token packs where **1B tokens costs $50 ($0.050 per million)**, 11B costs $500 ($0.045 per million) and 110B costs $5,000 ($0.045 per million). Mistral's regional (EU or global) endpoints add **10%**.

## Free tiers and trial allowances

| Provider | What is free | The catch |
| --- | --- | --- |
| OpenAI | Nothing listed | — |
| Google Gemini API | Free tier for gemini-embedding-001 and gemini-embedding-2 | Free-tier content is used to improve Google's products; paid tier is not |
| Cohere | Trial API key | Trial calls are rate-limited and not permitted for production or commercial use |
| Voyage AI | First **200 million tokens** for voyage-4-large, voyage-4, voyage-4-lite, voyage-context-4 and voyage-code-4; first **50 million** for voyage-finance-2 and voyage-law-2; 200M for rerank-3 and rerank-3-lite; 200M text tokens and 150B pixels for multimodal | Per account; not available on the Batch API; older models have no free tokens |
| Jina AI | **10 million tokens** per new API key | One-time grant, shared across Embeddings, Reranker, Reader and Search |
| Mistral | Nothing listed | — |
| Cloudflare Workers AI | 10,000 Neurons a day, shared across all Workers AI models | Included in both the Free and Paid Workers plans; the $5-a-month Workers Paid plan is needed beyond that |
| Amazon Bedrock | Nothing listed | — |

## What the price does not tell you: dimensions and input limits

| Model | Output dimensions | Max input | Multimodal? |
| --- | --- | --- | --- |
| OpenAI text-embedding-3-small / 3-large | 1,536 / 3,072 | 8,192 tokens | Text only |
| Google gemini-embedding-001 | 128–3,072 (MRL; recommended 768, 1,536, 3,072) | 2,048 tokens | Text only |
| Google gemini-embedding-2 | 128–3,072 | 8,192 tokens | Text, image, video, audio, PDF |
| Cohere Embed 5 Pro / Fast | 256–2,048 (Matryoshka) | 128K tokens | Text, images, fused text + image; 100+ languages |
| Voyage voyage-4 family | 256–2,048 | 32,000 tokens | Text (separate multimodal-3.5 model) |
| Jina embeddings v5 | Model-dependent | 8K (nano) / 32K (small) | v5-omni: multimodal |
| Mistral embed / codestral-embed | 1,024 / 1,536 (up to 3,072) | 8,000 tokens | Text / code |
| Cloudflare embeddinggemma-2 | 768 (selectable 128–768) | 8,192 tokens | Text, image, video, audio per model card |
| Amazon Titan Text Embeddings V2 | 256 / 512 / 1,024 | 8,192 tokens (50,000 chars) | Text |

## Multimodal embedding prices

| Provider / model | Text | Image | Audio | Video |
| --- | --- | --- | --- | --- |
| Google gemini-embedding-2 | $0.20 / 1M tokens | $0.45 / 1M tokens ($0.00012 per image) | $6.50 / 1M tokens ($0.00016 per second) | $12.00 / 1M tokens ($0.00079 per frame) |
| Google gemini-embedding-2 — batch | $0.10 / 1M | $0.225 / 1M ($0.00006 per image) | $3.25 / 1M ($0.00008 per second) | $6.00 / 1M ($0.000395 per frame) |
| Cohere Embed 5 Pro / Fast | $0.12 / $0.08 per 1M tokens | $0.40 / 1M tokens | — | — |
| Voyage voyage-multimodal-3.5 / 3 | $0.12 / 1M tokens | $0.60 / 1B pixels (1MP image $0.0006; 4MP $0.0012; minimum $0.00003, maximum $0.0012 per image) | — | Charged per frame as an image |

Voyage's multimodal pricing works on pixels rather than tokens: images under 50,000 pixels are upscaled and billed as 50,000 pixels, and anything over 2 million pixels is downsampled and billed as 2 million. That means the largest bill for a single image is **$0.0012**, however big the file.

## Reranker prices: per token or per search

| Provider | Model | Billing unit | Price | Free allowance | Context |
| --- | --- | --- | --- | --- | --- |
| Cohere | **Rerank 5 Fast** | Per 1M input tokens | **$0.02** | Trial key | 32,768 tokens |
| Cohere | **Rerank 5 Pro** | Per 1M input tokens | **$0.05** | Trial key | 32,768 tokens |
| Cohere | Rerank v4 Fast | Per 1,000 searches | $2.00 | Trial key | — |
| Cohere | Rerank v4 Pro | Per 1,000 searches | $2.50 | Trial key | — |
| Cohere | Rerank v3.5 | Per 1,000 searches | $2.00 | Trial key | 4K tokens |
| Voyage AI | rerank-3 | Per 1M tokens | **$0.05** | 200M tokens | — |
| Voyage AI | rerank-3-lite | Per 1M tokens | **$0.02** | 200M tokens | — |
| Voyage AI | rerank-2.5 / rerank-2.5-lite | Per 1M tokens | $0.05 / $0.02 | None (older models) | — |
| Jina AI | Reranker v3.5 | Per 1M input tokens | $0.05 | 10M tokens | 128K tokens |
| Jina AI | Reranker M0 | Per 1M input tokens | $0.05 | 10M tokens | 10K tokens |
| Jina AI | Reranker v2 Base Multilingual | Per 1M input tokens | $0.05 | 10M tokens | 1K tokens |

How a "search" is counted matters. Cohere's FAQ defines one search unit as **one query with up to 100 documents**. Any document over **500 tokens** (including the query length) is split into chunks, and each chunk counts as a separate document towards the 100. So a 350-document result set counts as four searches for Rerank v3.5/v4, and 1,000 searches of 100 documents at 500 tokens each is about **50 million tokens** — which is why Cohere's new per-token Rerank 5 rates can undercut the old per-search rates at that document size.

## What 1,000 searches cost at 100 documents × 500 tokens

| Model | Basis | Cost per 1,000 searches (about 50M tokens) |
| --- | --- | --- |
| Cohere Rerank 5 Fast | 50M tokens × $0.02 | **$1.00** |
| Voyage rerank-3-lite | 50M tokens × $0.02 | **$1.00** |
| Cohere Rerank 5 Pro | 50M tokens × $0.05 | $2.50 |
| Voyage rerank-3 | 50M tokens × $0.05 | $2.50 |
| Jina Reranker v3.5 | 50M tokens × $0.05 | $2.50 |
| Cohere Rerank v4 Fast | $2.00 per 1,000 searches | $2.00 |
| Cohere Rerank v4 Pro | $2.50 per 1,000 searches | $2.50 |
| Cohere Rerank v3.5 | $2.00 per 1,000 searches | $2.00 |

Voyage's own estimate for a single rerank request of 100 documents with 500 tokens in total is **$0.0025** on rerank-3 and **$0.001** on rerank-3-lite; at 100 documents of 500 tokens each (50,000 tokens per request) the per-token arithmetic above applies instead.

## Worked cost: a 10-million-token corpus plus 1 million query tokens a month

This is the classic RAG pattern: embed a 10-million-token corpus once, then embed 1 million tokens of queries each month. First-month bill at standard rates, before free allowances:

| Provider / model | First month (11M tokens) | Each further month (1M query tokens) |
| --- | --- | --- |
| Cloudflare Workers AI embeddinggemma-2 | $0.0187 | $0.0017 |
| OpenAI text-embedding-3-small | $0.22 | $0.02 |
| Voyage voyage-4-lite | $0.22 (free: $0) | $0.02 (free) |
| Jina nano ($0.02) | $0.22 | $0.02 |
| Amazon Titan Text Embeddings V2 | $0.22 (batch $0.11) | $0.02 (batch $0.01) |
| Jina standard ($0.05) | $0.55 | $0.05 |
| Voyage voyage-4 | $0.66 | $0.06 |
| Cohere Embed 5 Fast | $0.88 | $0.08 |
| Mistral mistral-embed | $1.10 | $0.10 |
| Cohere Embed 5 Pro | $1.32 | $0.12 |
| Voyage voyage-4-large | $1.32 | $0.12 |
| OpenAI text-embedding-3-large | $1.43 | $0.13 |
| Google gemini-embedding-001 | $1.65 (batch $0.825) | $0.15 (batch $0.075) |
| Mistral codestral-embed | $1.65 (batch $0.825) | $0.15 (batch $0.075) |
| Google gemini-embedding-2 (text) | $2.20 (batch $1.10) | $0.20 (batch $0.10) |

Voyage's 200 million free tokens cover the whole example for many months; Jina's 10 million free tokens cover the corpus and leave the query tokens chargeable. A free trial is a fine way to choose a model — it is not a reason to assume the model is cheap at scale.

## Where the providers disagree or leave numbers out

- **OpenAI's batch rate for embeddings.** OpenAI's December pricing page lists no separate Batch price for embedding models, although the model page says the batch endpoint is supported. Treat batch embedding costs as unconfirmed until OpenAI prints a rate.
- **Cohere's Rerank billing split.** Cohere's generic FAQ still defines "search units" for older Rerank models; Rerank 5 is billed per million input tokens with `billed_units.input_tokens`. Do not apply the search-unit formula to Rerank 5.
- **Jina's jina-embeddings-v4.** Jina's FAQ describes v4 as free (its base model carries a non-commercial licence) while its model catalogue lists $0.05 per million tokens. The price is contradictory across Jina's own pages; this article uses $0.05 for Jina's standard rate and flags v4 for manual verification.
- **Cohere Embed 5 image tokens** are billed at $0.40 per million tokens for both Pro and Fast, so the Pro/Fast gap does not apply to images.
- **Google's free tier** is not free in the privacy sense: free-tier inputs are used to improve Google's products, while paid-tier inputs are not.
- **Voyage's free token allowance** does not apply to Batch API usage and does not carry over to older models such as voyage-3.5, which has no free tokens.

## Sources

- OpenAI, [API pricing](https://platform.openai.com/docs/pricing), [text-embedding-3-small model page](https://developers.openai.com/api/docs/models/text-embedding-3-small) and [text-embedding-3-large](https://developers.openai.com/api/docs/models/text-embedding-3-large) — text-embedding-3-small $0.02 per 1M tokens, 3-large $0.13, ada-002 $0.10; checked 23 December 2026.
- Google AI Studio, [Gemini Developer API pricing](https://aistudio.google.com/docs/pricing), [Gemini Embedding](https://aistudio.google.com/docs/models/gemini-embedding-001) and [Gemini Embedding 2](https://aistudio.google.com/docs/models/gemini-embedding-2) — gemini-embedding-001 $0.15 standard / $0.075 batch, 2,048 input limit, 128–3,072 dimensions; gemini-embedding-2 $0.20 text / $0.10 batch, $0.45 image, $6.50 audio, $12.00 video per 1M tokens, 8,192 limit; free tier; checked 23 December 2026.
- Cohere, [Pricing](https://cohere.com/pricing), [Introducing Embed 5](https://cohere.com/blog/embed-5) (30 September 2026) and [Rerank 5 pricing coverage](https://www.aipricing.guru/cohere-pricing/) — Embed 5 Pro $0.12 and Fast $0.08 per 1M text tokens, images $0.40 per 1M, 128K context, 256–2,048 dimensions; Rerank 5 Pro $0.05 and Fast $0.02 per 1M input tokens, 32K context; Rerank v4 Fast $2.00 / Pro $2.50 per 1,000 searches; Rerank v3.5 $2.00 per 1,000 searches; search-unit definition from Cohere's FAQ; checked 23 December 2026.
- Voyage AI, [Pricing](https://docs.voyageai.com/docs/pricing) — voyage-4-large $0.12, voyage-4 $0.06, voyage-4-lite $0.02, voyage-context-4 and voyage-code-4 $0.12, finance/law-2 $0.12, 200M free tokens (50M for finance/law), batch 33% discount, Files $0.05/GB/month; multimodal $0.12/1M text + $0.60/1B pixels with per-image examples; rerank-3 $0.05, rerank-3-lite $0.02, 200M free, estimated $0.0025 / $0.001 per request; older models; checked 23 December 2026.
- Jina AI, [API pricing dashboard](https://jina.ai/api-dashboard/pricing/) and [llms-full.txt model catalogue](https://jina.ai/llms-full.txt) — 10M free tokens per key, $0.05 per 1M (most models), $0.02 nano, $0.045 on 11B/110B packs, rate limits, jina-reranker-v3.5 $0.05 per 1M input tokens, 128K context; checked 23 December 2026.
- Mistral AI, [Inference pricing](https://docs.mistral.ai/inference/pricing) and model pages — mistral-embed $0.10, codestral-embed $0.15, batch 50% discount, regional +10%, 1,024 and 1,536 (up to 3,072) dimensions, 8,000-token limit; checked 23 December 2026.
- Cloudflare, [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) — $0.011 per 1,000 Neurons, 10,000 free Neurons per day, embeddinggemma-2 $0.0017 per 1M tokens, bge-m3 and qwen3-embedding-0.6b $0.012, plamo-embedding-1b $0.019, bge-small-en-v1.5 $0.02, bge-base-en-v1.5 $0.067; checked 23 December 2026.
- Amazon Web Services, [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) — Titan Text Embeddings V2 $0.02 per 1M tokens standard, $0.01 batch, 256–1,024 dimensions, 8,192-token (50,000-character) limit; checked 23 December 2026.
- BroadRouter, [Embedding API pricing comparison](https://broadrouter.com/embeddings-api-pricing/) (updated 20 December 2026) and [Cohere Rerank API pricing](https://broadrouter.com/reranker-api-pricing/cohere/) (updated 20 December 2026) — cross-check of list prices, dimensions and batch columns; checked 23 December 2026.

For the rest of the RAG stack, see our guides to [vector database costs](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [LLM API pricing per million tokens](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [open-weight LLM API pricing](/blog/open-weight-llm-api-pricing-december-2026-groq-cerebras-sambanova-together-fireworks-deepinfra/), [LLM gateway pricing](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/) and [AI search API pricing](/blog/ai-search-api-pricing-exa-tavily-brave-serper-2026/).
