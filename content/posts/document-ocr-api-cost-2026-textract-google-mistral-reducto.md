---
title: "Document OCR in December 2026: what 10,000 pages costs on Amazon Textract, Google Document AI, Mistral OCR and Reducto — $10 to $700"
description: Plain text extraction for 10,000 pages runs from $10 on Reducto's mini parser to $100 on its full parser, with Textract and Google Document AI at about $1.50 per 1,000 pages and Mistral OCR 4.1 at $4. Pulling tables, forms and queries out of the same pages pushes the bill to $100–$700. All published rates, volume tiers, free allowances and crossover maths for December 2026.
slug: document-ocr-api-cost-2026-textract-google-mistral-reducto
date: 2026-12-18
tags: ai tools, ocr, document ai, api pricing, textract, reducto, mistral
---

Turning scanned PDFs, invoices and forms into text or structured JSON is one of the most price-transparent jobs in AI: every major cloud and API vendor publishes a rate per 1,000 pages. What they do not publish is a like-for-like comparison, because "OCR" can mean raw text, bounding boxes, tables, forms, queries or a schema-shaped JSON extract — and those modes differ by **up to 70×** on the same provider's price list.

Here is what **10,000 pages a month** actually costs on Amazon Textract, Google Document AI, Mistral OCR 4.1 and Reducto in December 2026, using each provider's own published rates, checked on **18 December 2026**. All prices are US dollar list prices in the standard US region, excluding tax and other cloud charges.

## The short answer

| What you need from 10,000 pages | Cheapest published option | Most expensive option on this page |
| --- | --- | --- |
| **Plain text only** | **$10** — Reducto r-1 mini Parse | **$100** — Reducto r-1 Parse |
| **Text + layout / tables / forms** | **$100** — Google Layout Parser | **$700** — Textract Tables + Forms + Queries |

In between, for plain text: Google Document AI's Enterprise Document OCR is **$13.50**, Amazon Textract's Detect Document Text is **$15**, and Mistral OCR 4.1 is **$40** for the same 10,000 pages.

## Unit rates per 1,000 pages

### Plain text and OCR

| Service and mode | Price per 1,000 pages | Per page | Notes |
| --- | --- | --- | --- |
| Reducto r-1 mini Parse | **$1.00** | $0.001 | Cheapest rate on this page |
| Amazon Textract — Detect Document Text | **$1.50** | $0.0015 | First 1M pages a month; $0.60 per 1,000 after |
| Google Document AI — Enterprise Document OCR | **$1.50** | $0.0015 | 1,000–5,000,000 pages; first 1,000 pages free each month; $0.60 above 5M |
| Mistral OCR 4.1 | **$4.00** | $0.004 | Per 1,000 pages; annotated pages $5.00 per 1,000 |
| Reducto r-1 Parse | **$10.00** | $0.010 | Batch processing takes 20% off |

### Tables, forms, queries and structured extraction

| Service and mode | Price per 1,000 pages | Per page |
| --- | --- | --- |
| Reducto — Classify | $7.50 | $0.0075 |
| Google Document AI — Layout Parser | $10.00 | $0.010 |
| Amazon Textract — Tables | $15.00 | $0.015 |
| Amazon Textract — Queries | $15.00 | $0.015 |
| Amazon Textract — Tables + Queries | $20.00 | $0.020 |
| Reducto — Extract | $20.00 | $0.020 |
| Reducto — Split | $20.00 | $0.020 |
| Amazon Textract — Custom Queries | $25.00 | $0.025 |
| Amazon Textract — Analyze ID | $25.00 | $0.025 |
| Google Document AI — Form Parser | $30.00 | $0.030 |
| Google Document AI — Custom extractor | $30.00 | $0.030 |
| Reducto — Deep Extract | $40.00 | $0.040 |
| Reducto — Deep Split | $40.00 | $0.040 |
| Amazon Textract — Forms | $50.00 | $0.050 |
| Amazon Textract — Tables + Forms | $65.00 | $0.065 |
| Amazon Textract — Tables + Forms + Queries | $70.00 | $0.070 |
| Amazon Textract — Analyze Lending | $70.00 | $0.070 |
| Reducto — Edit | $60.00 ($15 for pre-filled pages) | $0.060 |

A few rules sit on top of these rates:

- **Amazon Textract:** prices are for the US West (Oregon) region. Pages after the first million in a month cost less — Detect Document Text falls to **$0.0006** a page, Tables to **$0.01**, Forms to **$0.04**, Tables + Forms + Queries to **$0.055**. Layout is free when used with the Tables feature.
- **Google Document AI:** the OCR price has only two volume steps — $1.50 per 1,000 pages from 1,000 to 5,000,000 pages, then **$0.60** above that. Form Parser drops from $30 to **$20** per 1,000 above 1,000,000 pages, and a 1-year savings plan cuts OCR to $1.35 and Form Parser to $27 (3-year: $1.20 and $24). There is also an OCR add-on priced at $6.00 per 1,000.
- **Mistral OCR 4.1:** the documentation prices "pages" at $4 per 1,000 and "annotated pages" at $5 per 1,000 ($50 for 10,000 pages) — layout-annotated OCR output rather than a schema or forms extractor. Its features include paragraph-level bounding boxes, structural block labels and block-level confidence scores.
- **Reducto:** batch processing takes **20% off** Parse and Extract (so r-1 mini falls to $0.80 and r-1 to $8 per 1,000). Its standard pay-as-you-go plan comes with **$150 in free usage**.

## What 10,000 pages costs in practice

### Plain text: $10 to $100

| Provider and mode | 10,000 pages |
| --- | --- |
| Reducto r-1 mini Parse | **$10.00** |
| Google Document AI — Enterprise Document OCR (first 1,000 free) | **$13.50** |
| Amazon Textract — Detect Document Text | **$15.00** |
| Mistral OCR 4.1 | **$40.00** |
| Reducto r-1 Parse | **$100.00** |

The arithmetic for Google's $13.50: 9,000 chargeable pages (10,000 less the 1,000 free each month) ÷ 1,000 × $1.50. Textract's $15 is 10 × $1.50, with no monthly free allowance after the 3-month free tier.

### Tables, forms and queries: $100 to $700

| Provider and mode | 10,000 pages |
| --- | --- |
| Google Document AI — Layout Parser | **$100** |
| Amazon Textract — Tables | **$150** |
| Reducto — Extract | **$200** |
| Google Document AI — Form Parser | **$300** |
| Reducto — Deep Extract | **$400** |
| Amazon Textract — Tables + Forms | **$650** |
| Amazon Textract — Tables + Forms + Queries | **$700** |

This is where the "OCR price" becomes misleading. Textracting the text of an invoice costs **$15** per 10,000 pages; pulling its line-item tables costs **$150**; pulling tables and key-value forms together costs **$650**; adding ten specific queries to each page takes it to **$700** — 47× the text-only rate on the same service.

## Scale: 10,000, 100,000 and 5 million pages

For plain text extraction, volume changes the ranking because the volume tiers differ:

| Provider and mode | 10,000 pages | 100,000 pages | 5,000,000 pages |
| --- | --- | --- | --- |
| Reducto r-1 mini Parse | $10 | $100 | $5,000 |
| Google Document AI OCR | $13.50 | $148.50 | **$7,498.50** |
| Amazon Textract Detect Document Text | $15 | $150 | **$3,900** |
| Mistral OCR 4.1 | $40 | $400 | $20,000 |
| Reducto r-1 Parse | $100 | $1,000 | $50,000 |

At 10,000 pages Reducto's mini parser is the cheapest at $10, a little under Google's $13.50 and Textract's $15. At 5 million pages a month the order flips: Textract's post-million price of $0.0006 a page brings 5 million pages to **$3,900** — $1,500 for the first million plus $2,400 for the next four — against $5,000 on Reducto mini and $7,498.50 on Google's OCR (1,000 free pages, then 4,999 × $1.50).

Google's own volumes confirm the arithmetic. It prices the step from 1,000 to 5,000,000 pages at $1.50 per 1,000 and only drops to $0.60 per 1,000 above 5 million. Textract's discount begins a million pages earlier, which is why it overtakes Google at very high volume.

## Free tiers and discounts

| Provider | What you get before paying |
| --- | --- |
| Amazon Textract | 3-month free tier for new AWS customers: 1,000 Detect Document Text pages a month; 1,000 pages a month for signatures only; 100 pages a month for forms, tables or layout; 100 pages a month each for the query modes; 100 Analyze Expense and 100 Analyze ID pages; 2,000 Analyze Lending pages |
| Google Document AI | First **1,000 pages a month free** on the Enterprise Document OCR processor; failed requests (4xx/5xx) are not billed |
| Reducto | **$150 in free usage** on the pay-as-you-go Standard plan — 15,000 pages at r-1's $10 per 1,000, or 150,000 pages at r-1 mini's $1 per 1,000 |
| Mistral OCR 4.1 | No free OCR allowance is listed on its pricing or model documentation |

Reducto's calculator also shows a **20% batch discount** on Parse and Extract, and Google's savings plans cut OCR and Form Parser prices by 10% (1-year) to 20% (3-year) in exchange for a commitment.

## How the four compare on what you actually get

- **Reducto** is the specialist document-parsing API. Its two parse models sit at opposite ends — $1 per 1,000 pages for mini and $10 for r-1 — and it layers Extract ($20), Deep Extract ($40), Split, Classify and an Edit endpoint on top. Its pricing is unusually granular: every endpoint has its own per-1,000-page rate. For plain text at low-to-medium volume it is the cheapest on this page; for schema extraction it is mid-priced.
- **Amazon Textract** is priced per feature, and the features stack. Text alone is $1.50 per 1,000 pages; each of tables, forms and queries adds its own charge, and the combined mode tops out at $70 per 1,000. Its strength in this comparison is volume: the $0.0006-a-page tier above a million pages is the lowest large-volume text rate here.
- **Google Document AI** has the simplest OCR rate — $1.50 per 1,000 pages, with 1,000 free every month and a $0.60 tier above 5 million — and separate processors for forms ($30), layout ($10) and custom extraction ($30). Its step discounts on volume arrive later than Textract's, so at 5 million pages it costs almost twice as much for plain OCR.
- **Mistral OCR 4.1** is the most expensive of the four for plain OCR at $4 per 1,000 pages — 2.7× Google's or Textract's rate — and $5 per 1,000 annotated pages. What it sells is a single model with layout-aware output: paragraph-level bounding boxes, structural block labels and block-level confidence scores, without stitching together a separate OCR and layout processor.

## Where the numbers can mislead

- **"OCR" is not one product.** On Textract, the same 10,000 pages cost $15 as text and $700 with tables, forms and queries. Decide which output you need before comparing prices.
- **Per-page counts vary by feature.** Check what the vendor counts as a billable page: Reducto's Classify is charged on the first five pages only, and Google's Form Parser example bills every page sent.
- **Region and cloud extras.** Textract prices here are US West (Oregon); other regions can differ. Storing files in S3 or Cloud Storage, data transfer and compute are billed separately.
- **List prices are not negotiated prices.** All four offer volume or enterprise terms; the published rates are the ceiling for small users, not the floor for large ones.
- **Accuracy is not in the price.** A cheap parser that mangles tables costs more in cleanup than a $4-per-1,000 model that gets them right. Test on your own documents before committing.

This guide does not benchmark accuracy, latency or compliance, and does not tell you which vendor to use — that depends on your document types, languages and data rules. Prices in this category change; re-check the provider's own pricing page before you commit to a volume.

## Sources

- Amazon Web Services, [Amazon Textract pricing](https://aws.amazon.com/textract/pricing/) — Textract Core pay-per-page pricing, 3-month free tier allowances, US West (Oregon) examples: Detect Document Text $0.0015/page for the first million and $0.0006 after; Tables $0.015/page and $0.01 after a million; Forms $0.05/page and $0.04 after; Tables + Forms $0.065/page; Queries $0.015/page; Tables + Queries $0.020/page; Tables + Forms + Queries $0.070/page and $0.055 after a million; Custom Queries $0.025/page; Signatures $0.0035/page; Analyze Expense $0.01/page; Analyze ID $0.025/page for the first 100,000 then $0.01; Analyze Lending $0.07/page; Layout free with Tables, checked 18 December 2026.
- Google Cloud, [Document AI pricing](https://cloud.google.com/document-ai/pricing) — Enterprise Document OCR $0 for the first 1,000 pages, $1.50 per 1,000 from 1,000 to 5,000,000, $0.60 per 1,000 above; 1-year savings plan $1.35/$0.54 and 3-year $1.20/$0.48; OCR add-ons $6.00 per 1,000; Form Parser and Custom extractor $30 per 1,000 up to 1,000,000 and $20 above; Layout Parser $10 per 1,000; Custom splitter and classifier $5 per 1,000 and $3 above; Summarizer $0.025; failed requests not billed; 100-page Form Parser example costing $3, checked 18 December 2026.
- Mistral AI, [OCR 4.1 model documentation](https://docs.mistral.ai/models/ocr-4-1) — Mistral OCR 4.1 pricing $4 per 1,000 pages and $5 per 1,000 annotated pages; paragraph-level bounding boxes, structural block labels and block-level confidence scores; OCR priced per 1,000 pages while most models are priced per million tokens, per the [pricing FAQ](https://mistral.ai/pricing), checked 18 December 2026.
- Reducto, [Pricing](https://reducto.ai/pricing) — Standard pay-as-you-go plan with $150 free usage; per 1,000 pages: r-1 Parse $10, r-1 mini Parse $1, Extract $20, Deep Extract $40, Split $20, Deep Split $40, Classify $7.50, Edit $60 or $15 for pre-filled pages; batch processing −20% on Parse and Extract; Reducto Office SDK $0.10 per session; Growth and Enterprise custom with volume discounts, checked 18 December 2026.
