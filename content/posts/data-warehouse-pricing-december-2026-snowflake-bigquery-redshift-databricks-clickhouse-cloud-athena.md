---
title: "Data warehouse pricing in December 2026: Snowflake credits from $2.00, BigQuery $6.25 per TiB, Redshift Serverless $0.375 per RPU-hour, Databricks SQL $0.22–$0.70 per DBU, ClickHouse Cloud $0.2181 per unit-hour and Athena $5 per TB"
description: "Six cloud data warehouses, six different meters: Snowflake credits ($2.00 Standard to $4.00 Business Critical in AWS US East; Enterprise $3.00), BigQuery bytes scanned ($6.25 per TiB, first 1 TiB free) or slots ($0.04–$0.10 per slot-hour), Redshift Serverless ($0.375 per RPU-hour, $1.50 an hour floor) or provisioned from $0.543 an hour, Databricks SQL ($0.22 classic, $0.55 Pro, $0.70 serverless per DBU), ClickHouse Cloud ($0.2181–$0.3903 per compute unit-hour, $25.30 per TB) and Athena ($5 per TB scanned). Our worked example — 1 TB stored, 240 active hours a month, 30 TiB scanned — comes to $204.80 on BigQuery on-demand, $168.58 on ClickHouse Scale, $744.58 on Redshift Serverless, $3,911 on Snowflake Enterprise Gen2, $4,032 on Databricks SQL Serverless and $150 on Athena, before S3 or VM bills."
slug: data-warehouse-pricing-december-2026-snowflake-bigquery-redshift-databricks-clickhouse-cloud-athena
date: 2026-12-28
tags: data warehouse, Snowflake, BigQuery, Amazon Redshift, Databricks, ClickHouse Cloud, Amazon Athena, cloud pricing, analytics, December 2026
---

**A data warehouse bill is not one number: it is a compute meter, a storage meter and a list of minimum charges.** In December 2026, the list prices in the main US regions are: **Snowflake** credits at **$2.00 (Standard), $3.00 (Enterprise) or $4.00 (Business Critical)** on AWS US East, plus **$23.00 per TB-month** of storage; **BigQuery** at **$6.25 per TiB scanned** (first 1 TiB a month free) or **$0.04 / $0.06 / $0.10 per slot-hour** for Standard, Enterprise and Enterprise Plus; **Redshift Serverless** at **$0.375 per RPU-hour** (a **$1.50 an hour** floor at 4 RPUs) and provisioned from **$0.543 an hour**; **Databricks SQL** at **$0.22 (Classic), $0.55 (Pro) or $0.70 (Serverless) per DBU**; **ClickHouse Cloud** at **$0.2181 (Basic), $0.2985 (Scale) or $0.3903 (Enterprise) per compute unit-hour**; and **Athena** at **$5 per TB scanned**.

The meters are not interchangeable. A Snowflake credit buys one hour of an X-Small Gen1 warehouse; a Databricks DBU is a normalised unit whose hourly consumption depends on warehouse size; ClickHouse's compute unit is 8 GiB of RAM and 2 vCPUs; Redshift Serverless bills RPUs by the second; BigQuery and Athena bill the data your queries read. Everything below was checked on **28 December 2026** against the official pricing pages and rate cards of Amazon Web Services, Google Cloud, Snowflake, ClickHouse Cloud and Databricks (with the Databricks caveat noted below). Prices are USD list prices before tax and discounts, in US regions unless stated. Figures marked "our arithmetic" are ours.

## Billing unit and headline list price

| Platform | Compute meter | Headline list price (US, December 2026) | Storage listed separately | Free tier / trial |
| --- | --- | --- | --- | --- |
| **Snowflake** | Credit, per second after a 60-second minimum | **$3.00 per credit** (Enterprise, AWS US East); Standard $2.00; Business Critical $4.00 | **$23.00 per TB-month** (AWS US East on demand) | 30-day trial |
| **Google BigQuery** | Bytes scanned (on-demand) or slot-hours (editions) | **$6.25 per TiB scanned**; slots $0.04 / $0.06 / $0.10 per slot-hour (Standard / Enterprise / Enterprise Plus) | Active logical **$0.000031507 per GiB-hour** (Google's example: $23.552 per TiB-month) | **First 1 TiB of queries and 10 GiB of storage free each month** |
| **Amazon Redshift** | RPU-hours (Serverless) or node-hours (Provisioned) | Serverless **$0.375 per RPU-hour**, from **$1.50 an hour**; provisioned **from $0.543 an hour** | Managed storage **$0.024 per GB-month** (US East) | **$300 credit, 90 days** for new Serverless users |
| **Databricks SQL** | DBU | **$0.70 per DBU** SQL Serverless; **$0.55** SQL Pro; **$0.22** SQL Classic (AWS US East) | Your own cloud storage (S3 etc.), billed by the cloud | Free trial; Free Edition |
| **ClickHouse Cloud** | Compute unit-hour (8 GiB RAM + 2 vCPU) plus storage | **$0.2985 per unit-hour** (Scale, N. Virginia); Basic $0.2181; Enterprise $0.3903 | **$25.30 per TB-month** (N. Virginia) | **$300 in credits for 30 days** |
| **Amazon Athena** | Data scanned (engine v3), DPU-hours (Capacity Reservations), DPU-hours (DuckDB preview) | **$5 per TB scanned**; Capacity Reservations $0.30 per DPU-hour; DuckDB $0.35 per DPU-hour | S3 storage and requests billed by S3 | No charge for DDL or failed queries |

## Snowflake: credit price by edition and region

The Snowflake Service Consumption Table (effective **18 December 2026**) sets the on-demand platform credit price by cloud, region and edition:

| Cloud and region | Standard | Enterprise | Business Critical | VPS |
| --- | --- | --- | --- | --- |
| AWS US East (N. Virginia) | **$2.00** | **$3.00** | **$4.00** | $6.00 |
| AWS US East 2 (Ohio) | $2.00 | $3.00 | $4.00 | $6.00 |
| AWS US West (Oregon) | $2.00 | $3.00 | $4.00 | $6.00 |
| AWS Europe (Frankfurt) | $2.60 | $3.90 | $5.20 | $7.80 |
| AWS Europe (Ireland) | $2.60 | $3.90 | $5.20 | $7.80 |
| AWS Europe (London) | $2.70 | $4.00 | $5.40 | $8.10 |
| AWS Europe (Stockholm) | $2.40 | $3.60 | $4.80 | $7.20 |
| AWS Asia Pacific (Singapore) | $2.50 | $3.70 | $5.00 | $7.50 |
| AWS Asia Pacific (Tokyo) | $2.85 | $4.30 | $5.70 | $8.55 |
| AWS Asia Pacific (Sydney) | $2.75 | $4.05 | $5.50 | $8.25 |
| AWS Asia Pacific (Seoul) | $2.75 | $4.05 | $5.50 | $8.25 |
| GCP US Central 1 (Iowa) | $2.00 | $3.00 | $4.00 | $6.00 |
| GCP Europe West 4 (Netherlands) | $2.60 | $3.90 | $5.20 | $7.80 |
| Azure East US 2 (Virginia) | $2.00 | $3.00 | $4.00 | $6.00 |
| Azure West Europe (Netherlands) | $2.60 | $3.90 | $5.20 | $7.80 |

Capacity pricing applies your order-form discount to the on-demand rate. Storage (Table 3a) in AWS US East is **$23.00 per TB-month** on demand, falling through capacity tiers of $21.47, $19.94, $18.40, $16.86 and $15.34 to **$13.80** at $40m+ annual contract value; Frankfurt is **$24.50**, London **$24.00**, Singapore, Sydney, Tokyo and Seoul $25.00, and GCP Iowa $20.00. Snowflake bills compressed storage.

### Snowflake warehouse credit consumption per hour

| Warehouse size | Gen1 credits per hour (Table 1a) | Gen2 credits per hour, AWS and GCP (Table 1b) | Gen2 credits per hour, Azure | Gen2 Enterprise cost per hour at $3.00 (AWS US East, our arithmetic) |
| --- | --- | --- | --- | --- |
| X-Small | 1 | **1.35** | 1.25 | **$4.05** |
| Small | 2 | **2.70** | 2.50 | **$8.10** |
| Medium | 4 | **5.40** | 5.00 | **$16.20** |
| Large | 8 | **10.80** | 10.00 | **$32.40** |
| X-Large | 16 | **21.60** | 20.00 | **$64.80** |
| 2X-Large | 32 | **43.20** | 40.00 | **$129.60** |
| 3X-Large | 64 | **86.40** | 80.00 | **$259.20** |
| 4X-Large | 128 | **172.80** | 160.00 | **$518.40** |
| 5X-Large | 256 | Not available | Not available | — |
| 6X-Large | 512 | Not available | Not available | — |

Two rules change the arithmetic. Since Snowflake now defaults a new standard warehouse to **Gen2** where the region supports it, a freshly created warehouse burns **1.35× the Gen1 credits** on AWS and GCP (1.25× on Azure). And a warehouse is billed **per second after a minimum of 60 seconds** each time it resumes; an Interactive warehouse has a **60-minute minimum** each time it starts.

## BigQuery: bytes scanned or slots, plus storage

| BigQuery charge | Price (Iowa, us-central1) | Notes |
| --- | --- | --- |
| On-demand queries | **$6.25 per TiB scanned** | First **1 TiB per month free**; minimum 10 MB per table referenced and per query; rounded up to the nearest MB |
| Standard edition slots | **$0.04 per slot-hour** | 1-year CUD $0.036; 3-year CUD $0.032 |
| Enterprise edition slots | **$0.06 per slot-hour** | 1-year CUD $0.054; 3-year $0.048; resource CUDs $0.048 (1 yr) / $0.036 (3 yr) |
| Enterprise Plus slots | **$0.10 per slot-hour** | 1-year CUD $0.09; 3-year $0.08; resource CUDs $0.08 (1 yr) / $0.06 (3 yr) |
| Active logical storage | **$0.000031507 per GiB-hour** | First 10 GiB per month free; Google's example: **$23.552 per TiB-month** |
| Long-term logical storage | **$0.000021918 per GiB-hour** | Applies to tables or partitions not modified for **90 consecutive days** |
| Active physical storage | **$0.000054795 per GiB-hour** | First 10 GiB per month free |
| Long-term physical storage | **$0.000027397 per GiB-hour** | Same 90-day rule |

Slot billing is per second with a **one-minute minimum**; slot commitments are sold in 50-slot minimums and 50-slot increments, for one or three years, in Enterprise and Enterprise Plus only. On-demand pricing has no commitment discounts. Clustering and partitioning are the cost controls: BigQuery charges for the columns your query reads, not the columns in the table, and `LIMIT` does not reduce the bytes billed.

## Redshift: Serverless RPU-hours or Provisioned node-hours

| Redshift charge | Price (US East, N. Virginia) | Notes |
| --- | --- | --- |
| Redshift Serverless | **$0.375 per RPU-hour** | Billed per second with a 60-second minimum; no charge while idle; **from $1.50 an hour** at the minimum 4 RPU base |
| Serverless reservations | Up to **24% off (1-year)**, up to **45% off (3-year)** | Shareable across AWS accounts in the payer account |
| Base capacity | 4 to 1,024 RPUs | Each RPU provides **16 GB** of memory |
| Provisioned | **From $0.543 per hour** | On-demand; reserved instances offer further savings; pause and resume stops compute billing |
| Redshift Managed Storage | **$0.024 per GB-month** | Same rate whether data sits on SSD or is offloaded to S3 |
| Redshift Spectrum | **$5 per TB scanned** | 10 MB minimum per query; not needed for RG instances, which include a data lake query engine |
| Free trial | **$300 credit, 90 days** | For first-time Serverless users |

RG is now AWS's recommended node family for new provisioned clusters, with RA3 as the current generation; managed storage scales separately from compute on both. Serverless includes Concurrency Scaling and Spectrum, so those are not billed separately.

## Databricks SQL: DBU rates and warehouse sizes

Databricks prices each compute product at its own rate per DBU. On the AWS US East (N. Virginia) price list, Premium and Enterprise tiers, as read in 2026:

| Databricks compute | Premium | Enterprise | Cloud VMs included? |
| --- | --- | --- | --- |
| SQL Serverless warehouse | **$0.70 per DBU** | **$0.70** | Yes — compute is in the DBU rate |
| SQL Pro warehouse | **$0.55 per DBU** | **$0.55** | No — plus cloud VM cost |
| SQL Classic warehouse | **$0.22 per DBU** | **$0.22** | No — plus cloud VM cost |
| Jobs, classic | $0.15 | $0.20 | No |
| Jobs, serverless | $0.35 | $0.45 | Yes |
| All-Purpose, classic | $0.55 | $0.65 | No |
| Interactive, serverless | $0.75 | $0.95 | Yes |

Every SQL warehouse type uses the same DBUs per hour for a given size (as compiled from Databricks' price list by 2026 price trackers):

| SQL warehouse size | DBUs per hour | Serverless per hour at $0.70 (our arithmetic) | Pro per hour at $0.55, plus VMs (our arithmetic) |
| --- | --- | --- | --- |
| 2X-Small | 4 | **$2.80** | $2.20 |
| X-Small | 6 | **$4.20** | $3.30 |
| Small | 12 | **$8.40** | $6.60 |
| Medium | 24 | **$16.80** | $13.20 |
| Large | 40 | **$28.00** | $22.00 |
| X-Large | 80 | **$56.00** | $44.00 |
| 2X-Large | 144 | **$100.80** | $79.20 |
| 3X-Large | 272 | **$190.40** | $149.60 |
| 4X-Large | 528 | **$369.60** | $290.40 |

Billing is per second while the warehouse is running, not only while it is querying. A serverless warehouse stops after 10 minutes idle by default (minimum 5 in the UI, 1 through the API); Pro and Classic default to 45 minutes (minimum 10). Running several clusters of the same size multiplies the DBU rate. Serverless SQL is **$0.70 per DBU** in US East and US West (Oregon) but rises by region — about **$0.91** in Frankfurt and Ireland, **$1.00** in Tokyo and **$1.09** in São Paulo on the AWS price list.

## ClickHouse Cloud: compute units and compressed storage

| Plan (N. Virginia, us-east-1) | Compute per unit-hour | Storage per TB-month | Included |
| --- | --- | --- | --- |
| Basic | **$0.2181** | **$25.30** | Up to 1 TB storage; 8–12 GiB total memory; 1 replica; daily backups kept 1 day |
| Scale | **$0.2985** | **$25.30** | Unlimited storage; 1+ replicas; compute-compute separation; autoscaling; private connectivity; 1-hour support |
| Enterprise | **$0.3903** | **$25.30** | SSO/SAML, SCIM, customer-managed keys, HIPAA/PCI, 30-minute support |

One compute unit is **8 GiB of RAM and 2 vCPUs**, metered per minute and billed per compute-unit-hour. Compute scales to zero when idle, so you pay for storage only between queries. Storage is billed on the **compressed** size of the data plus backups; ClickHouse says analytical data typically compresses around **10×**, so 1 TB of raw data is often billed as about 100 GB. Backups use the same per-TB rate; public egress starts at **$0.1152 per GB** and inter-region egress at **$0.0312 per GB**. Every new organisation gets **$300 in credits for 30 days**.

## Amazon Athena: $5 per TB scanned, or capacity

| Athena charge | Price | Notes |
| --- | --- | --- |
| SQL queries, Athena engine v3 (per TB scanned) | **$5 per TB scanned** | Rounded up to the nearest MB with a **10 MB minimum per query**; DDL and failed queries free; cancelled queries billed for data scanned |
| Capacity Reservations (engine v3) | **$0.30 per DPU-hour** (AWS example) | Billed from request with a 1-minute minimum; start at 4 DPU, add in 4-DPU steps; 1 DPU ≈ 4 vCPU and 16 GB; no data-scan charge |
| DuckDB engine (preview) | **$0.35 per DPU-hour** | Billed per millisecond with a 100 ms minimum |
| Spark in notebooks | Hourly rate | Not covered here |
| S3 storage and requests | Standard S3 rates | No separate Athena storage charge; query results stored in S3 billed by S3 |

Compression, partitioning and columnar formats (Parquet, ORC) cut what Athena scans: AWS's own example scans 3 TB of uncompressed text for $15, 1 TB compressed with GZIP for $5, and 0.25 TB of a Parquet file for a single-column query for $1.25.

## The worked example: 1 TB stored, 240 active hours, 30 TiB scanned a month

Assume: **1 TB stored**, **8 active hours a day for 30 days = 240 hours a month**, a medium-size warehouse where the platform has sizes, and **1 TiB scanned per day (30 TiB a month)** where the platform charges by data scanned. All totals are our arithmetic on the list prices above.

| Platform and configuration | Compute | Storage | Monthly total |
| --- | --- | --- | --- |
| **Snowflake**, Enterprise, Gen2 Medium, AWS US East | 5.4 credits/h × $3.00 × 240 h = **$3,888** | 1 TB × $23 = $23 | **$3,911** |
| **Snowflake**, Enterprise, Gen1 Medium (if chosen) | 4 credits/h × $3.00 × 240 h = **$2,880** | $23 | **$2,903** |
| **BigQuery**, on-demand | (30 − 1 free) TiB × $6.25 = **$181.25** | 1 TiB active logical = $23.55 | **$204.80** |
| **BigQuery**, Enterprise capacity, 50 slots × 240 h | 12,000 slot-h × $0.06 = **$720** | $23.55 | **$743.55** |
| **Redshift Serverless**, 8 RPU × 240 h | 1,920 RPU-h × $0.375 = **$720** | 1,024 GB × $0.024 = $24.58 | **$744.58** |
| **Redshift Serverless**, minimum 4 RPU | 960 RPU-h × $0.375 = **$360** | $24.58 | **$384.58** |
| **Databricks SQL Serverless**, Medium (24 DBU/h) × 240 h | 5,760 DBU × $0.70 = **$4,032** | Your S3 bucket, billed by AWS | **$4,032 + S3** |
| **Databricks SQL Pro**, Medium, plus cloud VMs | 5,760 DBU × $0.55 = **$3,168** | Plus AWS EC2 and S3 | **$3,168 + VMs + S3** |
| **Databricks SQL Classic**, Medium, plus cloud VMs | 5,760 DBU × $0.22 = **$1,267.20** | Plus AWS EC2 and S3 | **$1,267.20 + VMs + S3** |
| **ClickHouse Cloud Scale**, 2 compute units (16 GiB RAM) | 480 unit-h × $0.2985 = **$143.28** | 1 TB compressed = $25.30 (100 GB if 10× compressed = $2.53) | **$168.58** (or **$145.81** at 100 GB) |
| **Athena**, engine v3, 30 TiB scanned | 30 TiB × $5 = **$150** | S3 separately | **$150 + S3** |

The spread is wide because the workloads being priced are different shapes. BigQuery on-demand and Athena charge for what a query reads, so a light-scanning workload is cheap and a heavy-scanning one is not. Snowflake and Databricks charge for warehouse uptime, so a medium warehouse idle for 16 hours a day still costs as if it ran 24 hours unless auto-suspend is short enough. ClickHouse's small compute unit and scale-to-zero make intermittent workloads cheap. And Redshift Serverless sits between the two models: pay per second of RPU capacity, zero when idle, with a four-RPU floor.

## How the total changes with active hours (same 1 TB, 30 TiB scanned)

| Configuration | 80 h a month | 240 h a month | 730 h a month (always on) |
| --- | --- | --- | --- |
| Snowflake Enterprise Gen2 Medium (incl. $23 storage) | **$1,319** | **$3,911** | **$11,849** |
| Snowflake Enterprise Gen1 Medium (incl. $23) | $983 | $2,903 | $8,783 |
| BigQuery on-demand (incl. storage; scan volume unchanged) | **$204.80** | **$204.80** | **$204.80** |
| BigQuery Enterprise 50 slots (incl. storage) | $263.55 | $743.55 | $2,213.55 |
| Redshift Serverless 8 RPU (incl. storage) | $264.58 | $744.58 | $2,214.58 |
| Databricks SQL Serverless Medium (excl. S3) | $1,344 | $4,032 | $12,264 |
| ClickHouse Cloud Scale 2 units + 1 TB compressed | $73.06 | $168.58 | $461.11 |
| Athena 30 TiB scanned (excl. S3) | $150 | $150 | $150 |

For the uptime-billed platforms, the 80-hour month is about one third of the 240-hour month and the always-on month is about three times it. For the scan-billed platforms the number of hours barely matters — only the bytes read do.

## What $1 buys (our arithmetic)

| Platform | What $1 buys at list price |
| --- | --- |
| Snowflake Enterprise, AWS US East | 0.333 credit: **222 seconds** of Gen2 Medium, 300 seconds of Gen1 Medium, or 889 seconds (about 15 minutes) of Gen2 X-Small |
| BigQuery on-demand | 0.16 TiB (about **164 GiB**) of data scanned |
| BigQuery slots | **25 slot-hours** Standard, 16.7 slot-hours Enterprise, 10 slot-hours Enterprise Plus |
| Redshift Serverless | **2.67 RPU-hours** — 40 minutes at the 4-RPU minimum, or 20 minutes at 8 RPU |
| Redshift managed storage | **41.7 GB-months** |
| Databricks SQL Serverless | 1.43 DBU: **3.6 minutes** of Medium, 14.3 minutes of X-Small |
| ClickHouse Cloud Scale | **3.35 unit-hours** (about 3 h 21 min of one 8 GiB unit); Basic 4.58 unit-hours; Enterprise 2.56 unit-hours |
| Athena | **0.2 TB (200 GB)** scanned |

## The billing rules that turn a cheap list price into a big bill

| Platform | Rule to watch |
| --- | --- |
| Snowflake | Minimum **60 seconds** every time a warehouse resumes; Interactive warehouses have a **60-minute minimum**; a warehouse waiting for its auto-suspend timer is still running and burning credits; new warehouses default to **Gen2** (1.35× credits on AWS and GCP) |
| BigQuery | On-demand has a **10 MB minimum per table and per query** and `LIMIT` does not cut bytes; on-demand has no commitment discount; slot billing has a **1-minute minimum**; storage is "active" until a table or partition goes 90 days without modification |
| Redshift | Serverless has a **60-second minimum** and a 4-RPU floor ($1.50/hour); provisioned clusters bill while running unless paused; Spectrum charges $5/TB scanned |
| Databricks | Billed while the warehouse runs, not while it queries; default auto-stop is **10 minutes** (serverless) or **45 minutes** (Pro/Classic); Classic and Pro DBU prices exclude the cloud VMs; each extra cluster multiplies DBUs |
| ClickHouse Cloud | Compute is metered per minute but storage is billed continuously (including backups); egress is extra; Basic caps storage at 1 TB and allows one replica; storage is billed on compressed size |
| Athena | **10 MB minimum per query**; cancelled queries are billed for data scanned; capacity reservations bill whether or not you query, with a 1-minute minimum |

## Where the sources disagree or leave a gap

- **Databricks price table**: Databricks' pricing pages render the rate tables with client-side script, so the numbers could not be read from the page text. The DBU rates above are the AWS US East (N. Virginia) Premium and Enterprise list rates corroborated by three independent 2026 compilations of Databricks' price list (Flexera, updated 26 October 2026; OWOX, 5 October 2026; OLAP Economics, 11 December 2026). The DBUs-per-hour for each warehouse size and the regional multipliers ($0.91 Frankfurt/Ireland, $1.00 Tokyo, $1.09 São Paulo) come from OLAP Economics' compilation. Confirm the live figure on `databricks.com/product/pricing` before budgeting.
- **Snowflake Gen1 vs Gen2**: both appear in the Service Consumption Table (Tables 1a and 1b, effective 18 December 2026); Snowflake documentation says a warehouse created without a generation clause defaults to Gen2 unless Gen2 is unavailable in the region. Our worked example shows both.
- **Redshift "from $0.543 an hour"**: this is the provisioned on-demand starting rate; Serverless is separately quoted "from $1.50 an hour", which is the 4-RPU minimum at $0.375 per RPU-hour, not a promotional rate.
- **BigQuery storage units**: Google quotes storage per GiB-hour and gives $23.552 per TiB-month as its own example; the figure depends on 730 hours a month and binary GiB/TiB. Physical storage is about 1.74× logical storage in the US.
- **Snowflake storage by cloud**: AWS US East $23.00 and GCP Iowa $20.00 are different list prices for the same nominal service — check the cloud your account runs on.
- **ClickHouse Cloud region**: the compute and storage rates above are for N. Virginia (us-east-1); ClickHouse says prices vary by cloud provider and region.
- **Athena engines**: the $5 per TB rate is for Athena engine v3; the DuckDB engine (in preview) is priced per DPU-hour ($0.35), and the Spark notebook rate is separate and not covered here.
- **All prices are list**: enterprise discounts, committed-use contracts and reserved capacity can change each figure substantially; taxes are excluded.

## Sources (all checked 2026-12-28)

- Snowflake, [Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf) (effective 18 December 2026) — Table 2(a) on-demand platform credit prices by cloud/region/edition (AWS US East $2.00/$3.00/$4.00/$6.00, Frankfurt $2.60/$3.90/$5.20/$7.80, London $2.70/$4.00/$5.40/$8.10, Singapore, Tokyo, Sydney, Seoul; Azure and GCP rows), Table 3(a) standard storage pricing ($23.00 US East, $24.50 Frankfurt, $24.00 London, $25.00 APAC, $20.00 GCP Iowa, capacity tiers to $13.80), Table 1(a) Gen1 warehouse credits per hour (1 to 512), Table 1(b) Gen2 (AWS/GCP 1.35 to 172.8; Azure 1.25 to 160), 60-second minimum on resume and 60-minute minimum for Interactive warehouses; checked 2026-12-28.
- Snowflake Documentation, [Snowflake generation 2 standard warehouses](https://docs.snowflake.com/en/user-guide/warehouses-gen2) — default GENERATION = 2 unless Gen2 is unavailable; Gen2 not available for 5X-Large and 6X-Large; checked 2026-12-28.
- Google Cloud, [BigQuery pricing](https://cloud.google.com/bigquery/pricing) — on-demand $6.25 per TiB (first 1 TiB/month free, 10 MB minimum per table/query), Standard $0.04 / Enterprise $0.06 / Enterprise Plus $0.10 per slot-hour with CUD rates, 1-minute minimum slot billing, 50-slot commitment minimum, active logical storage $0.000031507 per GiB-hour (Google example $23.552 per TiB-month), long-term logical $0.000021918, active physical $0.000054795, long-term physical $0.000027397, first 10 GiB free, 90-day long-term rule; checked 2026-12-28.
- Amazon Web Services, [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/) — provisioned from $0.543 per hour, Serverless from $1.50 per hour, $0.375 per RPU-hour, per-second billing with 60-second minimum, base 4–1,024 RPUs (16 GB memory per RPU), Serverless Reservations up to 24% (1-year) / 45% (3-year), $300 credit for 90 days, managed storage $0.024 per GB-month, Spectrum $5 per TB scanned (10 MB minimum), RG node family; checked 2026-12-28.
- Databricks, [Databricks pricing](https://www.databricks.com/pricing) and [Databricks Lakehouse pricing](https://www.databricks.com/product/pricing/databricks-lakehouse) — DBU definition, per-second metering, pay-as-you-go, serverless includes compute, Lakehouse RT promotion to 31 January 2027, billing line names; checked 2026-12-28. Rate figures from Flexera, [Databricks Pricing 2026](https://www.flexera.com/blog/finops/databricks-pricing-guide/) (updated 26 October 2026), OWOX, [Databricks Pricing Explained](https://www.owox.com/blog/articles/databricks-pricing) (5 October 2026) and OLAP Economics, [Databricks Pricing Explained](https://olapeconomics.com/guides/databricks-pricing) (updated 11 December 2026) — SQL Classic $0.22, SQL Pro $0.55, SQL Serverless $0.70 per DBU, Jobs and All-Purpose rates, DBUs per hour by warehouse size, auto-stop defaults, regional rates; checked 2026-12-28.
- ClickHouse, [Pricing](https://clickhouse.com/pricing) (N. Virginia) — Basic $0.2181 / Scale $0.2985 / Enterprise $0.3903 per unit-hour, $25.30 per TB-month storage, compute unit = 8 GiB RAM and 2 vCPU, Basic 1 TB storage and 1 replica, $300 credits for 30 days, scale to zero, backups at storage rate, egress $0.1152 per GB public / $0.0312 per GB inter-region, ~10× typical compression; checked 2026-12-28.
- Amazon Web Services, [Amazon Athena pricing](https://aws.amazon.com/athena/pricing/) — $5 per TB scanned (engine v3, 10 MB minimum per query, MB rounding), Capacity Reservations $0.30 per DPU-hour with 1-minute minimum and 4-DPU increments (1 DPU ≈ 4 vCPU + 16 GB), DuckDB engine preview $0.35 per DPU-hour with 100 ms minimum, S3 billed separately, compression/partition/columnar examples; checked 2026-12-28.

## Related guides

More cloud and data pricing comparisons: [ETL and data pipeline pricing December 2026](/blog/etl-data-pipeline-pricing-december-2026-fivetran-airbyte-stitch-hevo-dbt/), [Business intelligence pricing December 2026](/blog/business-intelligence-pricing-december-2026-power-bi-tableau-looker-metabase-fabric-capacity/), [Managed database pricing December 2026](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/), [Vector database cost 2026](/blog/vector-database-cost-rag-pinecone-weaviate-qdrant-2026/), [Object storage pricing December 2026](/blog/object-storage-pricing-december-2026-cloudflare-r2-backblaze-b2-wasabi-aws-s3-digitalocean-spaces-storj/), [Cloud GPU rental pricing December 2026](/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200/), [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/) and [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
