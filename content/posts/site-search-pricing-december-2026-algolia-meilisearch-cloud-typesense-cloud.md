---
title: "Site search pricing in December 2026: Algolia charges $0.50 per 1,000 requests (or $1.75 with AI), Meilisearch Cloud is a flat $20 a month and Typesense Cloud bills by the cluster hour — what 10,000, 100,000 and 1 million searches cost"
description: "Algolia's Free plan includes 10,000 search requests and 50,000 records; Grow adds $0.50 per 1,000 requests and $0.40 per 1,000 records over 100,000, while Grow Plus charges $1.75 per 1,000 requests for AI synonyms, ranking and personalization. At 100,000 searches and 250,000 records that is $105 a month on Grow or $217.50 on Grow Plus; at 1 million searches and 1 million records it is $855 or $2,092.50. Meilisearch Cloud starts at $20 a month (XS 0.5 vCPU/1 GB plus 32 GiB disk) with unlimited searches, unlimited seats and instances up to XL $259.36; Typesense Cloud bills a dedicated cluster by the hour with no record or operation limits, a one-time 720-hour free allowance and 9–12 cents per GB of bandwidth. Self-hosting Meilisearch (MIT) or Typesense is free."
slug: site-search-pricing-december-2026-algolia-meilisearch-cloud-typesense-cloud
date: 2026-12-22
tags: site search, search API, Algolia, Meilisearch, Typesense, SaaS pricing, developer tools, 2026
---

Hosted site search is sold three ways in December 2026. **Algolia** bills **per search request and per record**. **Meilisearch Cloud** bills a **flat monthly instance price** no matter how many searches you run. **Typesense Cloud** bills a **dedicated cluster by the hour**, with no limit on records or operations. The two open-source engines behind Meilisearch and Typesense can also be **self-hosted for free**.

The result is that the cheapest option depends entirely on the shape of your catalogue and your search box. A small store with 10,000 searches a month and 50,000 records pays **$0 on Algolia Free**. At **100,000 searches and 250,000 records** Algolia Grow costs **$105** a month ($217.50 with AI features on Grow Plus), while a Meilisearch Cloud instance starts at **$20.16** and a small Typesense cluster from about **$21.60**. At **1 million searches and 1 million records**, Algolia Grow is **$855** and Grow Plus **$2,092.50**, while Meilisearch and Typesense stay in the **$60–$130** range — but Typesense bills even when nobody is searching, and Algolia's request meter makes search-as-you-type expensive.

This guide sets out the December 2026 list prices, what each vendor counts as a request or a record, the worked arithmetic for three sizes of site, and the quirks that decide the bill. Every figure was checked on **22 December 2026** against the vendors' official pricing pages and billing documentation, linked at the end. Prices are in US dollars, before tax. Where a Typesense figure comes from a third-party reading of its interactive calculator rather than a static official price, it is labelled as such.

## The three vendors at a glance

| Vendor | Pricing model | Free tier | Entry paid tier | Seats | Self-hosting |
| --- | --- | --- | --- | --- | --- |
| **Algolia** | Per search request + per record | **Free:** 10K search requests/month, 50K records, 5K recommendation requests, 5K crawls/month | **Grow:** 10K requests included, then **$0.50 per 1,000**; 100K records included, then **$0.40 per 1,000** | Not per seat | No |
| **Algolia Grow Plus** | Same meters, higher request rate | — | 10K requests included, then **$1.75 per 1,000**; records **$0.40 per 1,000** over 100K | Not per seat | No |
| **Meilisearch Cloud** | Flat monthly instance + disk + bandwidth | 14-day free trial (no card); self-hosted is free | **From $20/month** — XS instance $14.88 + 32 GiB disk $5.28 | **Unlimited team members** | **Yes — MIT licence, free** |
| **Typesense Cloud** | Hourly dedicated cluster + bandwidth | **First 720 cluster hours and 10 GB bandwidth free, once per account** (select configurations) | Hourly rate set by the RAM/vCPU you pick | Not per seat | **Yes — open source** |

## Algolia in December 2026: requests and records

| Plan | Search requests included | Extra requests | Records included | Extra records | Notable features |
| --- | --- | --- | --- | --- | --- |
| **Free** | 10,000/month | — | 50,000 | — | No credit card; 7-day analytics; 10 rules per index |
| **Grow** | 10,000/month | **$0.50 per 1,000** | 100,000 | **$0.40 per 1,000** | Keyword search + browse, query suggestions, manual synonyms, data transformation, 30-day analytics, US/UK/EU hosting, 10 rules per index |
| **Grow Plus** | 10,000/month | **$1.75 per 1,000** | 100,000 | **$0.40 per 1,000** | Everything in Grow plus AI Synonyms, AI Ranking, advanced personalization, query categorization, collections, 10,000 rules per index, 90-day analytics |
| **Elevate** | Custom | Volume-based | Custom | Volume-based | Annual contract; NeuralSearch, AI Collections, Smart Groups, real-time personalization, 99.99% availability, SSO and enhanced SLA |

Algolia says Grow and Grow Plus are **billed monthly with no contract**, while Elevate requires an **annual contract**. The pricing page describes both Grow ($0/month starting) and Grow Plus as pay-as-you-scale: you only pay for usage above the included allowances.

### What counts as an Algolia search request

- A **search request** is "a group of one or more search operations sent in a single exchange". **One request can bundle up to 50 individual queries** and still count as one.
- In **autocomplete and search-as-you-type**, a new search request is performed on **every keystroke**. A five-letter word with results appearing as you type can use five requests. Debouncing keystrokes is the single biggest lever on the bill.
- Searching three indices with three separate calls is billed as three requests; bundling them into one **multi-query call** is billed as one.
- Indexing operations are **not charged** on Grow, but a protective limit of **10,000 indexing operations per 1,000 search requests and records used per month** applies.
- **Recommendation requests** are separate: 5,000 a month on Free; Grow Plus includes 10,000 then $0.60 per additional 1,000.

### What counts as an Algolia record

- The total number of records is the sum of records across all indices. If each variant (size or colour) is its own record, count variants, not products.
- **Standard replicas add records** (a 10,000-record index with two standard replicas counts as 30,000); **virtual replicas do not**. Pre-sorted copies of an index therefore multiply your record count.
- Records are billed on the **maximum reached in the month**, but Algolia **ignores the three days with the highest record counts** each month to give headroom for reindexing and bulk updates.
- Billing is calculated monthly; unused allowance does not roll over.

### Algolia worked arithmetic

| Searches per month | Extra requests over 10K | **Grow** request cost | **Grow Plus** request cost |
| --- | --- | --- | --- |
| 10,000 | 0 | $0 | $0 |
| 50,000 | 40,000 | **$20.00** | **$70.00** |
| 100,000 | 90,000 | **$45.00** | **$157.50** |
| 1,000,000 | 990,000 | **$495.00** | **$1,732.50** |

| Records stored | Extra records over 100K | Record cost (Grow and Grow Plus) |
| --- | --- | --- |
| 100,000 | 0 | $0 |
| 250,000 | 150,000 | **$60.00** |
| 500,000 | 400,000 | **$160.00** |
| 1,000,000 | 900,000 | **$360.00** |

So a 2,000-product shop that searches only when the shopper presses Enter (10,000 requests) costs **$0** on Grow — within 10,000 requests and 50,000 records. The same shop with **search-as-you-type at an average of five keystrokes per search** (50,000 requests) pays **$20 on Grow or $70 on Grow Plus**, assuming its 2,000 products plus three extra sort copies (8,000 records) stay under 100,000.

## Meilisearch Cloud in December 2026: a fixed monthly instance

Meilisearch Cloud starts at **$20 a month** with a **14-day free trial** (no credit card). You pay a **fixed monthly price for the instance**, no matter how many searches you run, plus disk and outbound bandwidth. Instances run from **XS to XL** (up to 4 vCPU and 16 GB RAM). The prices below are **US East (N. Virginia)**, from the pricing page's estimator; Meilisearch says prices **vary by region** across its 9 hosting regions (US, EU, Asia Pacific and South America).

| Instance | vCPU | RAM | Instance price | + 32 GiB minimum disk ($5.28) | Total from |
| --- | --- | --- | --- | --- | --- |
| **XS** | 0.5 | 1 GB | $14.88/mo | $5.28 | **$20.16/mo (from $20)** |
| **S** | 1 | 2 GB | $29.28/mo | $5.28 | **$34.56/mo** |
| **M** | 2 | 4 GB | $58.08/mo | $5.28 | **$63.36/mo** |
| **L** | 2 | 8 GB | $115.68/mo | $5.28 | **$120.96/mo** |
| **XL** | 4 | 16 GB | $259.36/mo | $5.28 | **$264.64/mo** |

- **Disk:** **$0.165 per GiB**, 32 GiB minimum, growing automatically with your data.
- **Outbound bandwidth:** **$0.15 per GB**, billed on usage.
- **Team members:** free on every plan — **no per-seat fees**.
- Instances are **metered by the hour**, so a partial month costs less; resize at any time.
- **Full-text, vector and hybrid search** are included on every instance; **unlimited searches** means a busy month costs the same as a quiet one.
- **Self-hosted Meilisearch** is open source under the **MIT licence** and free with no usage limits.
- **Enterprise** adds 2XL+ instances, up to 99.999% SLA, SSO SAML, SOC 2 Type II, dedicated Slack support and sharding/replication.

## Typesense Cloud in December 2026: a cluster by the hour

Typesense Cloud gives you a **dedicated cluster** sized by RAM and vCPU, with **no limits on records or operations**. The official pricing page is an interactive configurator, and the **hourly fee depends on the region and the RAM, vCPU and options you pick**. The official help centre sets out the model:

- **First 720 hours and 10 GB of bandwidth free, once for the lifetime of the account**, on select configurations shown on the pricing page. It is a one-time allowance, not a monthly free tier; after it is used up, running clusters start billing.
- **Bandwidth out** is usually **about 9 to 12 cents per GB** depending on region, and is not the largest cost component compared with the cluster runtime fee. The free allowance includes 10 GB.
- **Billed weekly by default**; after two months of successful payments you can switch to **monthly billing** (a monthly cycle is 28 days). Charges over **$500** in a cycle are invoiced early.
- **High Availability** runs 3 to 7 nodes in separate data centres and **multiplies the hourly fee by the node count** — Typesense recommends it for production. Spiky traffic can use **burst vCPUs** to save cost; over 20 requests per second it recommends at least 4 vCPUs.
- **RAM sizing:** Typesense recommends **2–3× the size of your dataset on disk** as memory. Clusters range from 0.5 GB to 1,024 GB of RAM.
- **Self-hosted Typesense** (open source) is free, just as Meilisearch is.

The hourly price itself is only shown by the configurator. A third-party check of the Typesense Cloud calculator on **9 December 2026** quoted the smallest **0.5 GB single-node cluster at $0.03 an hour (about $21.60 a month)** in N. Virginia, a **3-node High Availability cluster of the same size at $0.09 an hour ($64.80 a month)**, 1 GB at $28.80, 2 GB at $43.20, 4 GB from $72.00 and 8 GB from $129.60 a month. Treat those as indicative: the official price is whatever the calculator shows for your region and configuration.

## What the same workload costs on each vendor

Assumptions: a catalogue of about **1 KB per record**, records stored as-is, and searches run as single requests (not search-as-you-type). Meilisearch and Typesense figures assume the smallest instance that fits the data; the Typesense figures are the third-party calculator readings above, single node in N. Virginia.

| Workload | **Algolia Grow** | **Algolia Grow Plus** | **Meilisearch Cloud** | **Typesense Cloud** (indicative) |
| --- | --- | --- | --- | --- |
| **10,000 searches, 50,000 records** | **$0** (Free) | **$0** (Free) | **$20.16** (XS) | **~$21.60** (0.5 GB) |
| **100,000 searches, 250,000 records** | $45 + $60 = **$105** | $157.50 + $60 = **$217.50** | from **$20.16**, estimator picks the size | from **~$21.60**; 1 GB ~$28.80 if 0.5 GB is too small |
| **1,000,000 searches, 1,000,000 records** | $495 + $360 = **$855** | $1,732.50 + $360 = **$2,092.50** | M–L instances, **$63.36–$120.96** | 4–8 GB, **~$72–$129.60** |
| **Search-as-you-type, 5 keystrokes per search, 100,000 searches** | 500,000 requests: $245 + records | $857.50 + records | same instance price | same cluster price |

**The crossover points:**

- **Algolia Grow's request charge equals the smallest Meilisearch instance ($20) at 50,000 search requests a month** ($20 for 40,000 extra requests). Above 50,000 requests a month, Meilisearch XS is cheaper on request volume alone — and it never adds a per-record charge.
- **Algolia Grow Plus reaches $70 at 50,000 requests** — 3.5× the Meilisearch XS instance fee — which is the price of the AI synonyms, AI ranking and personalization features.
- **Typesense's hourly cluster bills while it runs**, so it is cheapest at high and steady volume, not for low-traffic sites: a mostly idle month still costs the cluster fee. Its free 720 hours equal 30 days of one small node once, not every month.

## Pricing quirks to check before you commit

1. **Search-as-you-type multiplies Algolia requests.** Every keystroke is a request; debounce, or bundle multiple queries into one multi-query call (up to 50 queries per request). On Grow Plus the same request costs $1.75 per 1,000 instead of $0.50.
2. **Algolia replicas count as records.** Three extra sort orders stored as standard replicas quadruple the record count (virtual replicas do not), and the three highest-record days each month are ignored before billing.
3. **Meilisearch's bill is size, not traffic.** A quiet site and a busy site pay the same instance fee; the extras are disk ($0.165/GiB, 32 GiB minimum) and outbound bandwidth ($0.15/GB). Prices vary by region.
4. **Typesense's free tier is a one-time trial.** 720 cluster hours and 10 GB bandwidth once per account on select configurations; after that the cluster bills hourly, and High Availability multiplies the fee by the node count.
5. **Bandwidth.** Meilisearch charges $0.15/GB out; Typesense about $0.09–$0.12/GB, with 10 GB free. Algolia's request pricing includes the response delivery.
6. **Seats.** Meilisearch has unlimited team members; Algolia and Typesense pricing pages do not sell per-seat plans on these tiers.
7. **Self-hosting.** Both Meilisearch (MIT) and Typesense are open source and free on your own infrastructure — the paid products are managed hosting; Algolia has no self-hosted option.
8. **Enterprise and volume discounts.** Algolia Elevate (annual), Meilisearch Enterprise (2XL+ and SSO/SOC 2) and Typesense's HA, Search Delivery Network and support plans are quoted separately.

## Which option fits which site

- **Tiny catalogue, few searches:** Algolia Free (10K requests, 50K records) costs nothing; the smallest Meilisearch XS (~$20) or Typesense 0.5 GB (~$21.60) buys predictable unlimited searches.
- **Content site or small shop with steady traffic:** Meilisearch Cloud XS/S ($20–$35) is the simplest flat bill; Typesense 1–2 GB (~$29–$43) is comparable.
- **Large catalogue, 1 million+ records or searches:** Algolia's per-record and per-request meters reach $855–$2,092 a month; Meilisearch M/L ($63–$121) and Typesense 4–8 GB (~$72–$130) are a fraction of that — at the cost of running and tuning the search yourself (or paying for a bigger instance).
- **E-commerce that needs AI synonyms, ranking, personalization and merchandising:** Algolia Grow Plus or Elevate; budget $1.75 per 1,000 requests above 10,000.

## Sources

- Algolia, [Pricing](https://www.algolia.com/pricing) — Free (10K search requests, 50K records, 5K recommendation requests, 5K crawls per month); Grow (10K requests then $0.50 per additional 1K; 100K records then $0.40 per additional 1K; keyword search, query suggestions, 10 rules per index, manual synonyms, data transformation, 30-day analytics, US/UK/EU hosting); Grow Plus (10K requests then $1.75 per additional 1K; records $0.40 per 1K over 100K; 10,000 rules per index, AI Synonyms, AI Ranking, advanced personalization, query categorization, collections, 90-day analytics); Elevate custom annual; recommendation requests 5K free and 10K then $0.60/1K on Grow Plus; checked 22 December 2026.
- Algolia, [Free Plan](https://www.algolia.com/pricing/free-plan) and [Grow Plan](https://www.algolia.com/pricing/grow-plan) — included allowances, monthly billing with no contract for Grow and Grow Plus, Elevate annual contract, volume discounts; checked 22 December 2026.
- Algolia Support, [How am I billed on the Grow plan?](https://support.algolia.com/hc/en-us/articles/15745996583441-How-am-I-billed-on-the-Grow-plan) — updated 10 September 2026; search request definition (up to 50 queries per request), request rates Grow $0.50 / Grow Plus $1.75 per 1,000 over the first 10,000, records $0.40 per 1,000 over 100,000, standard replicas add records and virtual replicas do not, three highest-record days ignored, indexing free but protective limit of 10,000 indexing operations per 1,000 search requests and records used per month, monthly cycle with no rollover, debounce and multi-query advice; checked 22 December 2026.
- Meilisearch, [Pricing](https://www.meilisearch.com/pricing) — starts at $20/month with a 14-day free trial; XS $14.88, S $29.28, M $58.08, L $115.68, XL $259.36 in US East (N. Virginia); disk $0.165 per GiB with 32 GiB minimum (about $5.28); outbound bandwidth $0.15 per GB; 9 regions; unlimited team members; full-text, vector and hybrid search; hourly metering and resize at any time; MIT-licensed self-hosting free; Enterprise up to 99.999% SLA, SSO SAML, SOC 2 Type II, dedicated Slack support, sharding and replication; checked 22 December 2026.
- Typesense, [Cloud pricing](https://cloud.typesense.org/pricing) — dedicated cluster with no limits on records or operations, priced by RAM, vCPU, High Availability and region; burst vCPUs; recommendations on vCPU (4+ vCPUs above 20 requests per second), HA for production, Search Delivery Network for distributed users; checked 22 December 2026.
- Typesense Cloud Help Center, [Billing Process](https://cloud-help.typesense.org/article/billing-process) — updated 2 November 2026; pay-as-you-go hourly cluster fee, bandwidth usually 9–12 cents per GB by region, weekly billing default, monthly billing (28-day cycle) after two months, early invoice at $500, optional backup and disk charges; checked 22 December 2026.
- Typesense Cloud Help Center, [Free Tier](https://cloud-help.typesense.org/article/how-does-the-free-tier-work) — updated 17 July 2026; first 720 hours and 10 GB bandwidth free once for the lifetime of the account on select configurations, one-time allowance; checked 22 December 2026.
- Typesense Cloud Help Center, [Choosing RAM](https://cloud-help.typesense.org/article/choosing-how-much-memory-you-need) — updated 17 July 2026; 2–3× the dataset size on disk as memory; checked 22 December 2026.
- DevAmigo, [Is Typesense Cloud worth it? Typesense Cloud review 2026](https://devamigo.com/review/typesense-cloud) — third-party reading of the Typesense Cloud pricing page on 9 December 2026: 0.5 GB single node $0.03/hr ($21.60/month), 3-node HA $0.09/hr ($64.80/month), 1 GB $28.80, 2 GB $43.20, 4 GB from $72.00, 8 GB from $129.60, bandwidth $0.09/GB; treated as indicative, not an official quote; checked 22 December 2026.
- Our own guides: [Vector database pricing in December 2026](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [Web scraping in December 2026](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/), [Domain registrar and DNS pricing in December 2026](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/), [VPS and cloud hosting in December 2026](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/).
