---
title: "Cloud GPU rental prices in December 2026: H100 SXM from $1.60 an hour on Vast.ai to $8.07 on CoreWeave — Lambda, RunPod, Modal, CoreWeave and Vast.ai compared for H100, H200, B200 and RTX"
description: "An H100 SXM rents for $4.59–$4.89 per GPU-hour on Lambda, $4.39 on a RunPod pod, $4.29 on Modal's per-second billing and $8.07 per GPU-hour on CoreWeave's 8-GPU H100 node — while Vast.ai's marketplace shows H100 SXM from $1.60 (median $2.36). B200 ranges from $7.49 (Modal) and $7.50 (Vast.ai, from) to $14.38 (CoreWeave); B300 from $8.49 (Vast.ai) to $18.80 (CoreWeave). Here are every published rate, node and storage costs, what two weeks of fine-tuning or a month of 8 GPUs actually costs, and what the list prices leave out."
slug: cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200
date: 2026-12-23
tags: GPU cloud, GPU pricing, H100, B200, Lambda, RunPod, CoreWeave, Modal, Vast.ai, AI infrastructure
---

**At list prices on 23 December 2026, an H100 SXM GPU rents for about $4.29–$4.89 per GPU-hour from the major clouds — and from $1.60 on Vast.ai's marketplace.** Behind that spread sit very different products. **Lambda** sells on-demand 1-, 2-, 4- and 8-GPU instances that get cheaper per GPU as the node gets bigger; **RunPod** sells per-GPU "pods" by the hour plus serverless and clusters; **Modal** bills by the second with a $30-a-month starter credit; **CoreWeave** lists whole 8-GPU nodes ($64.56 an hour for 8 × H100) with on-demand and spot rates; and **Vast.ai** is a marketplace of hosts whose live "from" and median prices change with supply and demand.

Everything below was read from each provider's own pricing page on **23 December 2026**: lambda.com/pricing, runpod.io/pricing ("Updated December 15, 2026"), modal.com/pricing, coreweave.com/pricing and vast.ai/pricing. Prices are US dollars, exclude sales tax/VAT where the provider says so, and are list prices — none were negotiated. Hourly figures for Modal are our arithmetic (its page quotes per-second rates). Where a provider does not publish a rack rate, we say so.

## The short answer: cheapest listed price per GPU-hour

| GPU | Vast.ai (live: from / median) | Modal (per second, hourly equivalent) | RunPod (pod) | Lambda (on-demand) | CoreWeave (8-GPU node, ÷ 8) |
| --- | --- | --- | --- | --- | --- |
| **H100 SXM 80 GB** | **$1.60 / $2.36** | $4.29 | $4.39 | $4.59 (8×) – $4.89 (1×) | $8.07 on-demand; $2.78 spot |
| **H100 PCIe 80 GB** | $2.00 / $2.44 | — | **$2.89** | $3.79 (1×) | — |
| **H200 141 GB** | **$3.55 / $4.21** | $4.99 | $5.29 | not listed | $8.14 on-demand; $2.96 spot |
| **B200 180 GB** | **$7.50 / $7.56** | $7.49 | $8.99 | $7.69 (8×) – $7.99 (1×) | $14.38 on-demand; $5.01 spot |
| **B300 288 GB** | **$8.49 / $10.15** | $8.99 | $9.29 | $9.50 | $18.80 on-demand; $5.40 spot |
| **A100 80 GB** | **$0.40 / $0.80** (SXM4) | $2.69 | $2.09 (PCIe) / $2.19 (SXM) | $3.19 (8×) | $4.24 on-demand; $1.38 spot |
| **RTX 4090 24 GB** | **$0.07 / $0.45** | — | $0.89 | — | — |
| **RTX 5090 32 GB** | **$0.39 / $0.64** | — | $1.39 | — | — |

- **Cheapest H100 SXM list price:** Vast.ai, from **$1.60**; at the median **$2.36**. That is a marketplace rate from independent hosts, not a single-vendor guaranteed price.
- **Cheapest fixed-price H100 SXM:** **Modal at $4.29** (from $0.001192 a second) and **RunPod at $4.39** — then **Lambda at $4.59** per GPU on an 8-GPU node, or $4.89 for a single H100 SXM.
- **Cheapest H100 PCIe:** RunPod at **$2.89**, against Lambda at **$3.79** for a single PCIe card.
- **Cheapest B200:** Modal **$7.49** and Vast.ai's from-price **$7.50** are level; Lambda is $7.69 on an 8-GPU HGX B200; RunPod $8.99; CoreWeave $14.38 per GPU (but a spot price of $5.01).
- **The biggest trap is node size.** CoreWeave's public rates are for whole 8-GPU nodes: an H100 node is **$64.56 an hour**, so it costs $64.56 an hour whether you use all eight GPUs or one.

## Lambda

Lambda's pricing page lists self-serve instances, where the price per GPU falls with the number of GPUs in the instance, plus "1-Click Clusters" for 16 to 2,000+ GPUs.

| Lambda instance | VRAM per GPU | Per GPU per hour |
| --- | --- | --- |
| NVIDIA B300 SXM6 (8×) | 288 GB | **$9.50** |
| NVIDIA HGX B200 (8×) | 180 GB | **$7.69** |
| NVIDIA HGX H100 (8×) | 80 GB | **$4.59** |
| NVIDIA HGX A100 (8×) | 80 GB | **$3.19** |
| NVIDIA HGX A100 (8×) | 40 GB | **$1.99** |
| NVIDIA Tesla V100 (8×) | 16 GB | **$0.79** |
| B200 SXM6 (4×) | 180 GB | $7.79 |
| H100 SXM (4×) | 80 GB | $4.69 |
| B200 SXM6 (2×) | 180 GB | $7.89 |
| H100 SXM (2×) | 80 GB | $4.79 |
| B200 SXM6 (1×) | 180 GB | $7.99 |
| GH200 (1×) | 96 GB | $2.59 |
| **H100 SXM (1×)** | 80 GB | **$4.89** |
| **H100 PCIe (1×)** | 80 GB | **$3.79** |
| A100 SXM (1×) | 40 GB | $1.99 |
| A100 PCIe (1×) | 40 GB | $1.99 |
| A10 (1×) | 24 GB | $1.29 |
| A6000 (1×) | 48 GB | $1.09 |
| Quadro RTX 6000 (1×) | 24 GB | $0.69 |

- **1-Click Clusters (contract, 2 weeks – 1 year):** H100 at **$6.16** per GPU-hour for 16 GPUs, **$5.85** for 64 and **$5.54** for 256; HGX B200 at **$9.86** (16 GPUs), **$9.36** (64) and **$8.87** (256+). A year or more is quoted by Lambda.
- **Notice that cluster pricing is higher than on-demand pricing.** Lambda's 1-Click Cluster rates on 23 December 2026 ($6.16–$5.54 per H100 GPU-hour) sit above its own 8× H100 on-demand rate of $4.59: you are buying guaranteed capacity, not a discount.
- **Egress:** Lambda's instances page says "transparent pricing with no egress fees".
- Lambda's pricing page does not list a separate storage rate; the instance table bundles local SSD (for example 22 TiB with an 8× B300/H200-class node).

## RunPod

RunPod quotes per-hour prices per GPU for **Pods**, per-hour serverless rates, per-GPU-hour cluster rates, and storage by the GB-month. Its page carries the note "Updated December 15, 2026".

| RunPod Pod GPU | VRAM | Price per hour |
| --- | --- | --- |
| B300 | 288 GB | $9.29 |
| B200 | 180 GB | $8.99 |
| H200 | 141 GB | $5.29 |
| H100 SXM | 80 GB | **$4.39** |
| H100 NVL | 94 GB | $3.19 |
| **H100 PCIe** | 80 GB | **$2.89** |
| A100 SXM | 80 GB | $2.19 |
| A100 PCIe | 80 GB | $2.09 |
| L40S | 48 GB | $1.09 |
| RTX A6000 | 48 GB | $0.69 |
| RTX 5090 | 32 GB | $1.39 |
| RTX 4090 | 24 GB | $0.89 |
| RTX 3090 | 24 GB | $0.50 |
| L4 | 24 GB | $0.69 |
| RTX PRO 6000 | 96 GB | $2.69 |
| A40 | 48 GB | $0.59 |
| RTX A5000 | 24 GB | $0.27 |

- **Serverless:** B300 **$13.99**, B200 **$12.19**, H200 **$6.99**, H100 **$5.89**, A100 **$2.99**, L40/L40S/6000 Ada/MIG 48GB **$1.89**, RTX 4090 **$1.34**, L4/3090/L4-class **$0.75**, small cards **$0.58**. Serverless is priced roughly a third above the equivalent Pod rate (H100 $5.89 vs $4.39, B200 $12.19 vs $8.99) for scale-to-zero and no idle billing.
- **Clusters** (up to 64 GPUs, "no commitments"): H100 SXM **$5.27**, H200 SXM **$6.35**, A100 SXM **$2.63**, B300 **$11.15**, B200 **$10.79** per GPU-hour.
- **Storage:** container disk $0.10 per GB-month; volume disk $0.10 per GB-month while running and **$0.20 per GB-month while idle**; network storage $0.09 (standard) or $0.14 (high-performance) per GB-month; "flexible and persistent storage options starting at $0.09/GB/mo".
- **The idle volume charge matters:** a 500 GB volume disk costs $50 a month while running but **$100 a month when the pod is stopped** — leaving a volume attached between runs is not free.

## Modal

Modal is serverless: it bills GPU, CPU and memory **per second**, and its pricing page quotes a rate per second. We converted those to hourly equivalents (× 3,600).

| Modal GPU task | Per second | Hourly equivalent (ours) |
| --- | --- | --- |
| Nvidia B300 | $0.002497 | **$8.99** |
| Nvidia B200 | $0.002081 | **$7.49** |
| Nvidia H200 SXM | $0.001386 | **$4.99** |
| **Nvidia H100 SXM5** | $0.001192 | **$4.29** |
| Nvidia RTX PRO 6000 | $0.000942 | $3.39 |
| Nvidia A100 80 GB | $0.000747 | $2.69 |
| Nvidia A100 40 GB | $0.000608 | $2.19 |
| Nvidia L40S | $0.000553 | $1.99 |
| Nvidia A10 | $0.000275 | $0.99 |
| Nvidia L4 | $0.000206 | $0.74 |
| Nvidia T4 | $0.000150 | $0.54 |

- **CPU and memory:** CPU $0.0000131 per core-second (about $0.047 per core-hour); memory $0.00000222 per GiB-second (about $0.008 per GiB-hour).
- **Plans:** Starter is **$0** with **$30 a month of compute credits** (up to 3 seats, 10 GPU concurrency, 250 containers, 1 TiB egress a month); Team is **$250 a month plus $100 a month of compute credits** (unlimited seats, 50 GPU concurrency, 10 TiB egress); Enterprise is custom.
- **Storage and egress:** volumes **$0.09 per GiB-month** (includes 1 TiB a month free); egress **$0.04 per GiB**, with the plan's included allowance on top.
- **Price multipliers, not just the list rate:** Modal's feature table says **region selection costs 1.15–1.75× base prices** and **non-preemptible execution is 3× base prices**. So the H100 rate of $4.29 is the base; a non-preemptible H100 would be $12.87 by that rule (our arithmetic).
- Modal also offers startup credit grants and up to $10k of credits for academics, and "committed spend" through the AWS and GCP marketplaces.

## CoreWeave

CoreWeave publishes **whole-node** prices for multi-GPU models and a "single GPU inference" column that applies to its inference platform customers only. To compare with per-GPU prices, divide the node price by the number of GPUs (our arithmetic).

| CoreWeave instance | GPUs | Instance price per hour | Per GPU per hour (ours) | Spot, per GPU per hour (ours) |
| --- | --- | --- | --- | --- |
| NVIDIA GB200 NVL72 | 4 | $55.08 | $13.77 | $5.85 ($23.40 an hour) |
| NVIDIA GB300 NVL72 | 4 | Contact sales | — | $7.69 ($30.76 an hour) |
| NVIDIA HGX B300 | 8 | $150.40 | **$18.80** | **$5.40** ($43.20) |
| NVIDIA HGX B200 | 8 | $115.04 | **$14.38** | **$5.01** ($40.08) |
| NVIDIA HGX H200 | 8 | $65.12 | **$8.14** | **$2.96** ($23.68) |
| NVIDIA HGX H100 | 8 | $64.56 | **$8.07** | **$2.78** ($22.24) |
| NVIDIA GH200 | 1 | $6.50 | $6.50 | $4.10 |
| NVIDIA RTX PRO 6000 Blackwell (High Memory) | 8 | $43.36 | $5.42 | $1.75 ($14.00) |
| NVIDIA RTX PRO 6000 Blackwell (Standard Memory) | 8 | $39.20 | $4.90 | $1.55 ($12.40) |
| NVIDIA L40S | 8 | $26.40 | $3.30 | $1.13 ($9.04) |
| NVIDIA L40 | 8 | $21.20 | $2.65 | $0.94 ($7.52) |
| NVIDIA A100 80 GB | 8 | $33.92 | $4.24 | $1.38 ($11.04) |

- **Spot is far cheaper but can be reclaimed.** CoreWeave's spot rates are $2.78 per H100 GPU-hour against $8.07 on demand, and $5.01 per B200 GPU-hour against $14.38 — but spot capacity can be taken back at short notice, so it suits work that checkpoints.
- **CoreWeave's inference single-GPU column** repeats the node-derived per-GPU figure for H100 ($8.07), H200 ($8.14), B200 ($14.38) and A100 ($4.24), and footnotes that this pricing applies to its inference platform customers only. For training, budget the whole node: an H100 node is **$64.56 an hour** whether the job uses one GPU or eight.
- CPU instances are listed too (for example a 192-vCPU AMD Turin instance at $17.16 an hour on demand, $6.43 spot).
- Storage and networking are charged on top; the pricing page's storage and network tables were not part of the GPU table we read.

## Vast.ai

Vast.ai is a marketplace: "prices set by supply and demand across 40+ data centers", with on-demand, interruptible and reserved options. The prices below are the **live "from" and median** figures its pricing page displayed on 23 December 2026; they move.

| Vast.ai GPU | VRAM | From per hour | Median per hour |
| --- | --- | --- | --- |
| B300 | 288 GB | $8.49 | $10.15 |
| H200 NVL | 141 GB | $3.27 | $3.83 |
| B200 | 192 GB | $7.50 | $7.56 |
| H200 | 141 GB | $3.55 | $4.21 |
| **H100 SXM** | 80 GB | **$1.60** | **$2.36** |
| H100 PCIe | 80 GB | $2.00 | $2.44 |
| H100 NVL | 94 GB | $2.47 | $3.20 |
| A100 SXM4 | 80 GB | $0.40 | $0.80 |
| A100 PCIe | 80 GB | $0.53 | $0.81 |
| RTX 5090 | 32 GB | $0.39 | $0.64 |
| RTX 4090 | 24 GB | $0.07 | $0.45 |
| RTX 3090 | 24 GB | $0.07 | $0.20 |
| L40S | 48 GB | $0.47 | $0.67 |
| RTX PRO 6000 S | 96 GB | $1.33 | $1.56 |

- **Use the median, not the "from", for budgeting.** The "from" price is the cheapest listing at the moment you look; the median is the middle of the live listings. For H100 SXM that is $1.60 vs **$2.36** — a 48% difference (our arithmetic).
- **Marketplace risk:** hosts vary in reliability, and interruptible capacity can be reclaimed. Vast.ai also lists reserved options; those are separate from the live on-demand figures above.
- **No storage or egress list price was shown on the pricing page we read.**

## What the workloads actually cost (our arithmetic)

List prices × hours. These exclude storage, egress, taxes and any committed-use discount.

### One H100 SXM for two weeks (336 hours)

| Provider | Per GPU per hour | 336 hours |
| --- | --- | --- |
| Vast.ai, from price | $1.60 | **$537.60** |
| Vast.ai, median | $2.36 | **$792.96** |
| **Modal** | $4.29 | **$1,441.84** |
| RunPod pod | $4.39 | $1,475.04 |
| Lambda, 8× HGX node per GPU | $4.59 | $1,542.24 |
| Lambda, 1× H100 SXM | $4.89 | $1,643.04 |
| CoreWeave, H100 node ÷ 8 (whole node $64.56/hr) | $8.07 | $2,711.52 — but the node bills **$21,692.16** |

### Eight H100 SXM for 30 days (720 hours)

| Provider | Per hour for 8 GPUs | 720 hours |
| --- | --- | --- |
| Vast.ai, median | $18.88 | **$13,593.60** |
| Modal (per-second) | $34.33 | **$24,717.31** |
| RunPod, 8 pods at $4.39 | $35.12 | $25,286.40 |
| Lambda, 8× HGX H100 at $4.59 | $36.72 | $26,438.40 |
| RunPod cluster at $5.27 | $42.16 | $30,355.20 |
| CoreWeave, HGX H100 node | $64.56 | **$46,483.20** |

### Eight B200 for 7 days (168 hours)

| Provider | Per GPU per hour | 168 hours, 8 GPUs |
| --- | --- | --- |
| Vast.ai, from | $7.50 | $10,080.00 |
| Modal | $7.49 | **$10,068.71** |
| Lambda, 8× HGX B200 | $7.69 | $10,335.36 |
| Vast.ai, median | $7.56 | $10,160.64 |
| RunPod | $8.99 | $12,082.56 |
| CoreWeave, on demand | $14.38 | $19,326.72 |
| CoreWeave, spot | $5.01 | **$6,733.44** |

### Storage and egress examples

| Item | Cost | Source |
| --- | --- | --- |
| 500 GB volume, 1 month, running | **$50.00** (RunPod, $0.10/GB-mo) | RunPod |
| 500 GB volume, 1 month, idle | **$100.00** (RunPod, $0.20/GB-mo idle) | RunPod |
| 500 GiB volume, 1 month | **$45.00** at $0.09/GiB-mo — or **$0** within the included 1 TiB on Starter | Modal |
| 100 GiB egress | **$4.00** at $0.04/GiB | Modal |
| Egress on Lambda | **no egress fees**, per its instances page | Lambda |

## Checklist before you rent

1. **Compare per GPU, and check the minimum node.** CoreWeave's headline is a per-node price; Lambda's is per GPU but the cheapest rate needs 8 GPUs; Vast.ai's is a marketplace listing.
2. **Decide whether you need a guarantee.** On-demand fixed-price (Lambda, RunPod, Modal base) costs more than spot or Vast.ai, but is not preemptible. Modal's non-preemptible option is 3× base, and CoreWeave's spot H100 at $2.78 can be reclaimed.
3. **Check billing granularity.** Modal bills per second; RunPod and Lambda quote per hour and say "pay by the minute"; an idle Pod keeps billing, and an idle RunPod volume costs $0.20/GB-month.
4. **Add storage and egress.** A month of 8 × H100 at Lambda is $26,438 in compute — and a 500 GB idle RunPod volume for that month would add $100. Egress is free on Lambda, $0.04/GiB on Modal, and not printed on the Vast.ai pricing page.
5. **Check for included credits.** Modal Starter includes $30 a month of compute against $0; Team is $250 a month plus $100 credits — worth it only if you need more seats and concurrency.
6. **Budget taxes.** Lambda footnotes "* plus applicable sales tax/VAT/GST"; other providers' pages say prices exclude tax where applicable.
7. **Do not compare a "from" price with a median.** Vast.ai's H100 SXM "from" is $1.60, but its median is $2.36 — the number a typical buyer should plan around.

## What this guide does not verify

- **Performance, availability or reliability.** No benchmark was run; nothing here measures how fast a GPU trains a model or how often a listing is actually available.
- **Reserved and committed contracts.** Lambda's 1-Click Clusters, CoreWeave's reserved capacity and RunPod's "reserved clusters" are quoted by sales; the prices above are the published public rates only.
- **Vast.ai's host-level terms.** Storage, egress and reliability vary by host and are not on the pricing page we read.
- **CoreWeave storage and networking rates.** The GPU table was read; the storage/network tables were not.
- **Price stability.** Vast.ai's rates move with supply and demand; RunPod's page is dated 15 December 2026; Lambda, Modal and CoreWeave pages changed during 2026. Always confirm on the vendor's page before ordering.
- **Taxes and local currency.** All figures are USD list prices before tax.

## Sources

- Lambda, [AI cloud pricing](https://lambda.com/pricing) and [GPU cloud instances](https://lambda.com/instances) — on-demand instance rates for B300, HGX B200, HGX H100, A100 80/40 GB, V100, GH200, H100 PCIe, A10, A6000, RTX 6000; 1-Click Cluster rates H100 $6.16/$5.85/$5.54 and B200 $9.86/$9.36/$8.87; "no egress fees"; plus applicable sales tax/VAT/GST; checked 23 December 2026.
- RunPod, [GPU Cloud Pricing](https://www.runpod.io/pricing) — "Updated December 15, 2026"; Pod prices B300 $9.29, B200 $8.99, H200 $5.29, H100 SXM $4.39, H100 PCIe $2.89, A100 $2.09/$2.19, RTX 4090 $0.89, RTX 3090 $0.50, RTX 5090 $1.39; serverless rates; cluster rates H100 $5.27, H200 $6.35, B200 $10.79, B300 $11.15; storage container disk $0.10/GB-mo, volume disk $0.10 running/$0.20 idle, network $0.09/$0.14; checked 23 December 2026.
- Modal, [Pricing](https://modal.com/pricing) — per-second GPU rates (B300 $0.002497, B200 $0.002081, H200 $0.001386, H100 SXM5 $0.001192, RTX PRO 6000 $0.000942, A100 80 GB $0.000747, A100 40 GB $0.000608, L40S $0.000553, A10 $0.000275, L4 $0.000206, T4 $0.000150); CPU $0.0000131/core/sec and memory $0.00000222/GiB/sec; Starter $0 + $30/month credits, Team $250 + $100/month credits; volumes $0.09/GiB-mo with 1 TiB free, egress $0.04/GiB; region selection 1.15–1.75× and non-preemptible 3× base prices; checked 23 December 2026.
- CoreWeave, [Cloud pricing](https://www.coreweave.com/pricing) — HGX H100 8 GPUs $64.56/hr on-demand, $22.24/hr spot; HGX H200 $65.12/$23.68; HGX B200 $115.04/$40.08; HGX B300 $150.40/$43.20; GB200 NVL72 4 GPUs $55.08/$23.40; GB300 NVL72 spot $30.76; GH200 $6.50/$4.10; L40 $21.20/$7.52; L40S $26.40/$9.04; A100 80 GB $33.92/$11.04; RTX PRO 6000 High $43.36/$14.00, Standard $39.20/$12.40; inference single-GPU column note; checked 23 December 2026.
- Vast.ai, [GPU Pricing — Live Platform Rates](https://vast.ai/pricing) — live from/median prices for H100 SXM $1.60/$2.36, H100 PCIe $2.00/$2.44, H200 $3.55/$4.21, H200 NVL $3.27/$3.83, B200 $7.50/$7.56, B300 $8.49/$10.15, A100 SXM4 $0.40/$0.80, A100 PCIe $0.53/$0.81, RTX 5090 $0.39/$0.64, RTX 4090 $0.07/$0.45, RTX 3090 $0.07/$0.20, L40S $0.47/$0.67, RTX PRO 6000 S $1.33/$1.56; "prices set by supply and demand"; on-demand, interruptible or reserved; checked 23 December 2026.

For related infrastructure pricing, see our guides to [AI code sandboxes](/blog/ai-code-sandbox-pricing-december-2026-e2b-daytona-modal/), [LLM API pricing per million tokens](/blog/llm-api-pricing-cost-per-million-tokens-december-2026/), [vector database costs](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/) and [VPS and cloud hosting](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/).
