---
title: "Vector database pricing in December 2026: Pinecone vs Weaviate vs Qdrant — what a 1-million-chunk RAG index costs a month"
description: A retrieval-augmented app is billed on four meters — embedding tokens, vector storage, reads and writes — and each vendor measures them differently. The same 1 million chunks (1,536 dimensions, 1 KB of text each, 100,000 queries a month) priced out on Pinecone, Weaviate and Qdrant, with the reranking line that can cost four times the database.
slug: vector-database-cost-rag-pinecone-weaviate-qdrant-2026
date: 2026-12-18
tags: vector database, rag, pinecone, weaviate, qdrant, ai pricing
---

Every "chat with your documents" product sits on the same three bills: **embedding** the text into vectors, **storing and searching** those vectors, and optionally **reranking** the results. The first is priced per token by an API, the third per request — and the middle one is where the vector database vendors have invented three completely different meters.

Pinecone charges for **storage, reads and writes** in GB and in "read units" and "write units". Weaviate charges for **vector dimensions** plus storage in GiB. Qdrant charges for the **CPU, memory and disk** of a cluster and does not publish per-vector rates at all. That means the headline plan price ("$20", "$45") tells you little until you put a real index through the meter.

Below is one worked example priced out on all three, using rates from each vendor's own pricing page and OpenAI's embedding pricing, checked on **18 December 2026**. Prices are US dollars before tax.

## The reference workload

| Assumption | Value |
| --- | --- |
| Chunks stored | **1,000,000** |
| Embedding dimensions | 1,536 (the default of `text-embedding-3-small`) |
| Vector size at 32-bit floats | 1,536 × 4 bytes = **6.14 KB** per chunk |
| Text + metadata per chunk | 1 KB |
| Total per record | about **7.14 KB** → **7.14 GB** for the index |
| Queries per month | 100,000 |
| Chunks re-embedded or updated per month | 50,000 (5%) |
| Average chunk length for embedding | 400 tokens → 400 million tokens for a full embed |

## Meter 1: embedding the corpus

OpenAI's API lists `text-embedding-3-small` at **$0.02 per 1 million tokens** and `text-embedding-3-large` at **$0.13 per 1 million tokens**. Embedding 400 million tokens — the whole 1-million-chunk corpus once — costs:

| Embedding model | Rate per 1M tokens | Full corpus (400M tokens) | Monthly refresh (20M tokens) |
| --- | --- | --- | --- |
| OpenAI text-embedding-3-small | $0.02 | **$8.00** | $0.40 |
| OpenAI text-embedding-3-large | $0.13 | $52.00 | $2.60 |
| Pinecone integrated, text-embedding-3-small (Standard) | $0.02–$0.022 | $8.00–$8.80 | $0.40–$0.44 |
| Weaviate Embeddings, Arctic Embed M v2.0 | $0.040 | $16.00 | $0.80 |
| Weaviate Embeddings, Arctic Embed M v1.5 | $0.025 | $10.00 | $0.50 |

The insight that surprises people: embedding a million chunks is a **single-digit dollar** job with the small OpenAI model. The monthly bill comes from storage and queries, not from the initial vectorisation. On Pinecone's Standard plan you can also let Pinecone embed for you at the same rates ($0.02–$0.022 for 3-small, $0.13–$0.143 for 3-large, $0.20 for `gemini-embedding-2`, $0.16 for `llama-text-embed-v2`, $0.08 for `multilingual-e5-large` or the sparse model); the free Starter and $20 Builder plans include 5M and 10M embedding tokens a month, doubled through 31 December 2026.

## Meter 2: storage

| Vendor | How storage is charged | Cost for 7.14 GB |
| --- | --- | --- |
| Pinecone Standard / Enterprise | **$0.33 per GB per month** | **$2.36** |
| Weaviate Flex | **from $0.12 per GiB** (7.14 GB = 6.65 GiB) | **$0.80** |
| Weaviate Dedicated (Premium) | from $0.33 per GiB | $2.20 |
| Qdrant Cloud | cluster disk included in the cluster's CPU/memory/disk price | not separately published |

Weaviate also bills **vector dimensions**: $0.00465 per million dimensions a month on Flex, $0.002718 on Dedicated. One million chunks at 1,536 dimensions is 1,536 million dimensions:

- Flex: 1,536 × $0.00465 = **$7.14** a month — plus $0.80 storage = **$7.94** of usage, before the plan minimum.
- Dedicated: 1,536 × $0.002718 = $4.17, plus $2.20 storage = **$6.37** (prepaid contract, contact sales).

Pinecone's storage line counts every field in the schema — vector, text, metadata and the record ID — which is why the 1 KB of text matters: it is not free. If the text field is set not to be stored (`store_text: false`), only the generated vector counts.

## Meter 3: reads and writes

This is where Pinecone differs from the others: queries and upserts are metered.

| Pinecone meter | Definition | Rate on Standard | Rate on Enterprise |
| --- | --- | --- | --- |
| Read unit | 1 per GB of the namespace searched, minimum 0.25 per query | **$16–$18 per million** | $24–$27 per million |
| Write unit | 1 per KB of the request, minimum 5 per request | **$4–$4.50 per million** | $6–$6.75 per million |
| Egress | GB returned by queries and fetches; 100 GB a month included on Standard | $0.10 per GB | $0.10 per GB |

Rates vary by cloud and region. Now run our reference index through it:

**Reads.** A query searches the whole namespace, so it uses about **7.14 read units** — the number of results does not change the cost. 100,000 queries a month = 714,000 read units × $16 = **$11.43** a month (up to $12.86 at $18). Splitting data into namespaces — one per customer, say — keeps each search smaller: ten namespaces of 0.71 GB would be about 0.71 read units per query.

**Writes.** A record is about 7.14 KB of request — 6.14 KB of vector plus 1 KB of text — so roughly **7 write units**. Loading the whole corpus once is about 7.14 million write units: **$28.58** at $4 per million ($32.15 at $4.50). Replacing an existing record also counts the record's full size; batching records into fewer requests avoids the 5-unit minimum on every request. The monthly 50,000-chunk refresh is 357,000 write units, about **$1.43**.

## What the three plans actually charge

Pinecone's plan ladder for 2026 (pricing page updated November 2026):

| Plan | Price | Storage | Reads / writes included | Embedding tokens / rerank requests included |
| --- | --- | --- | --- | --- |
| Starter | **Free** | up to 2 GB | 1M read units, 2M write units a month | 5M tokens (doubled to 10M to 31 Dec 2026); 500 rerank requests |
| Builder | **$20/mo flat** | up to 10 GB | 2M read units, 5M write units a month | 10M tokens (doubled to 20M); 1,000 rerank requests |
| Standard | **$50/mo minimum**, pay as you go above | unlimited at $0.33/GB | unlimited at the rates above | pay as you go |
| Enterprise | **$500/mo minimum** | unlimited | unlimited at the higher rates above | pay as you go; 99.95% SLA, BYOC, CMEK |

Over the 2 GB allowance is blocked rather than billed on Starter and Builder until the month resets or you upgrade. For our 7.14 GB index:

- **Starter (free):** does not fit. 2 GB holds about **280,000 chunks** of this shape — enough for a prototype, not a million.
- **Builder ($20):** storage (7.14 GB ≤ 10 GB) and reads (714k ≤ 2M) fit comfortably, and the steady-state 357k writes a month fit inside 5M. But the one-off initial load is 7.14 million write units — above the 5M monthly allowance, so it would be blocked. Load about **700,000 chunks in month one and 300,000 in month two** (5.0M then 2.1M write units), or pay for one month of Standard for the migration.
- **Standard ($50 minimum):** month one usage works out at about **$43.79** (storage $2.36, initial writes $28.58, refresh $1.43, reads $11.43), below the minimum, so you pay **$50**. Steady months are 2.36 + 1.43 + 11.43 = **$15.22** of usage — still billed $50 because of the minimum. A 3-week trial includes $300 of credits.

Weaviate's ladder against the same index:

- **Free:** 100,000 objects, 1 GB memory, 10 GB disk, 1 collection, up to 3 tenants — a million-object index is **10× over the object limit**.
- **Flex ($45/month minimum, pay as you go):** the usage above comes to about $7.94 a month — vectors $7.14, storage $0.80 — so the minimum is what you pay: **$45**. Backups are from $0.03036 per GiB; the Flex tier has a 99.5% uptime SLA and a 30,000-request monthly cap on its Query Agent.
- **Premium Dedicated (prepaid, contact sales):** usage about $6.37; the dedicated tier adds ~40 regions, 99.95% uptime, SSO and HIPAA on AWS. Weaviate's compression options lower the vector-dimension rate because they reduce memory use.

Qdrant's ladder:

- **Free tier:** a single node with 0.5 vCPU, 1 GB RAM and 4 GB disk — a 7.14 GB float32 index does not fit on paper, though vector compression can shrink it.
- **Standard:** usage-based on the cluster's CPU, memory and disk, estimated with Qdrant's pricing calculator; 99.5% uptime SLA, backups and disaster recovery. Qdrant does not publish per-GB rates on its pricing page, so it cannot be put in the same table without a quote.
- **Premium:** committed spend; 99.9% single-AZ / 99.95% multi-AZ, SSO, private VPC links, 24/7 support.
- Two differences worth noting: Qdrant-hosted inference models carry **no token charges** (external providers are billed through your own API key), and free clusters are suspended after a week without use and deleted three weeks after the suspension notice.

## The line that can dwarf the database: reranking

If you rerank the top results for every query on Pinecone's Standard plan, integrated reranking is **$2 per 1,000 requests**. At 100,000 queries a month that is **$200 a month** — four times the database's $50 minimum, and more than every other line combined. The Starter and Builder plans include only 500 and 1,000 rerank requests a month.

The same arithmetic applies to any per-request reranker: rerank only where it changes the answer (for example, when the top results are close, or for high-value queries), or rerank a shortlist fewer times. If you use Pinecone's managed Assistant instead, its meters are storage at $3 per GB a month, input tokens at $8 per million, output tokens at $15 per million, context processed at $5 per million, and ingestion at $0.0005 per unit (400 tokens, about 300 words). Weaviate's Query Agent has a free tier of 1,000 requests a month, then a $30 per organisation monthly plan that includes 4,000 requests.

## The monthly bill for the reference index

| Stack | Month 1 | Steady month | Notes |
| --- | --- | --- | --- |
| Pinecone Builder | $20 + embeddings | **$20** | Split the initial load across two months to stay under 5M write units |
| Pinecone Standard | **$50** | **$50** | About $43.79 usage in month 1, $15.22 steady — the $50 minimum applies |
| Weaviate Flex | **$45** | **$45** | $7.94 of usage, then the minimum |
| Weaviate Dedicated | quote | quote | ~$6.37 of usage, prepaid contract |
| Qdrant Standard | calculator | calculator | CPU / RAM / disk; free tier is 4 GB disk |
| Embeddings (3-small, one-off) | $8.00 | $0.40 refresh | On top of any stack |
| Rerank every query (100k) | $200 | $200 | The single biggest optional line |

## How to choose

- **Small prototype, one developer:** Pinecone Starter (free, about 280,000 chunks) or Qdrant's free node if you prefer to size a machine yourself.
- **Up to a few million chunks, predictable traffic:** Pinecone Builder at $20 flat is hard to beat — provided the index fits in 10 GB and you can stay under 2M reads and 5M writes a month. Weaviate Flex's $45 minimum buys unlimited objects and no read/write metering, which can be cheaper once query volume is high.
- **Heavy query traffic with few writes:** Weaviate's lack of per-query charges and Qdrant's cluster pricing both beat a per-read meter; check the read-unit maths on your own traffic.
- **Enterprise compliance:** Pinecone Enterprise ($500 minimum, 99.95% SLA, BYOC, customer-managed keys, HIPAA included) and Weaviate Premium Dedicated are the like-for-like options; Qdrant Premium is the committed-spend tier.
- **Self-hosting:** Pinecone's `pg_pinecone` extension is open source under Apache 2.0 and can run search inside your own Postgres; if Pinecone generates the embeddings for it, those are still billed per token.

Finally, the free allowances matter: Pinecone's doubled embedding-token promotion runs only through **31 December 2026**, and Weaviate's free data transfer is a promotional period. Rates marked "from" vary by cloud, region and compression — the worked numbers here use the lowest published rates, so treat them as the floor rather than the invoice.

## Sources

- Pinecone, [Pricing 2026: plans, usage rates and billing](https://www.pinecone.io/pricing/), updated November 2026 — Starter free (2 GB storage, 2M write units, 1M read units, 1 GB egress a month; 5M embedding tokens doubled to 10M through 31 December 2026; 500 rerank requests; up to 2 users; AWS us-east-1), Builder $20/month flat (10 GB storage, 5M write units, 2M read units, 10 GB egress; 10M tokens doubled to 20M; 1,000 rerank requests; up to 5 users), Standard $50/month minimum, Enterprise $500/month minimum; Standard rates $0.33/GB storage, write units $4–$4.50 per million, read units $16–$18 per million, egress $0.10/GB with 100 GB included, import $0.25/GB, backup $0.10/GB/month, restore $0.15/GB, HIPAA $190/month; Enterprise rates $6–$6.75 writes, $24–$27 reads; integrated embedding $0.02–$0.022 (3-small), $0.13–$0.143 (3-large), $0.20 (gemini-embedding-2), $0.16 (llama-text-embed-v2), $0.08 (multilingual-e5-large), $0.08 (sparse); reranking $2 per 1,000 requests; Assistant storage $3/GB/month, input $8/M, output $15/M, context processed $5/M, ingestion $0.0005 per unit of 400 tokens; read unit = 1 per GB of namespace searched with a minimum of 0.25; write unit = 1 per KB of request with a minimum of 5; usage past allowance blocked on Starter and Builder; 3-week Standard trial with $300 credits; pg_pinecone free and open source under Apache 2.0, checked 18 December 2026.
- Weaviate, [Pricing](https://weaviate.io/pricing) — Free forever (100,000 objects, 1 GB memory, 10 GB disk, 1 collection, up to 3 tenants, 2,000 embedding requests a day, Query Agent 1,000 requests a month); Flex from $45/month (vector dimensions from $0.00465 per 1M, storage from $0.12/GiB, backup from $0.03036/GiB, 99.5% uptime, Query Agent rate limit 30,000 requests a month); Premium Shared/Dedicated by prepaid contract (Dedicated vector dimensions from $0.002718 per 1M, storage from $0.33/GiB, 99.95% uptime, ~40 regions, HIPAA on AWS); Weaviate Embeddings $0.025 (Snowflake Arctic Embed M v1.5), $0.040 (v2.0), $0.065 (ModernVBERT) per 1M tokens; Query Agent $30 per organisation monthly plan with 4,000 requests; billed on total vector dimensions and storage, checked 18 December 2026.
- Qdrant, [Qdrant Cloud pricing](https://qdrant.tech/pricing/) — Free tier: single node 0.5 vCPU / 1 GB RAM / 4 GB disk, free cloud inference on selected models; Standard usage-based; Premium minimum spend with SSO, VPC links and 99.9% / 99.95% multi-AZ SLA, checked 18 December 2026.
- Qdrant, [Qdrant Cloud billing and payments](https://qdrant.tech/documentation/cloud-pricing-payments/) — clusters priced on CPU, memory and disk, estimate with the pricing calculator; backups and multi-AZ treatment; Qdrant-hosted inference models carry no token charges; free cluster suspended after one week without use and deleted three weeks after the suspension notice, checked 18 December 2026.
- OpenAI, [text-embedding-3-small](https://developers.openai.com/api/docs/models/text-embedding-3-small) and [text-embedding-3-large](https://developers.openai.com/api/docs/models/text-embedding-3-large) — $0.02 and $0.13 per 1M tokens respectively, checked 18 December 2026.
