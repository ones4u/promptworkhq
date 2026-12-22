---
title: "PDF generation API pricing in December 2026: DocRaptor from $15, PDFShift from $9, APITemplate.io from $19 and PDFMonkey from €5 — what 500, 3,000 and 25,000 documents a month cost"
description: "DocRaptor charges by document on a PrinceXML engine: $15 for 125, $149 for 5,000 and $1,000 for 40,000, with free test documents. PDFShift counts one credit per 5 MB of output — 50 free a month, then $9 for 500 through $999 for 1,000,000. APITemplate.io's PDF-only plans are $24 monthly ($19 annual) for 3,000 documents, $89 for 12,000 and $179 for 25,000, with a visual template editor. PDFMonkey is priced in euros: €5 for 300, €15 for 3,000, €60 for 5,000 and €300 for 60,000, plus €5 boost packs. Here is the full comparison, per-document cost and the traps in each free tier."
slug: pdf-generation-api-pricing-december-2026-docraptor-pdfshift-apitemplate-pdfmonkey
date: 2026-12-23
tags: PDF generation, HTML to PDF, API pricing, DocRaptor, PDFShift, APITemplate.io, PDFMonkey, developer tools, SaaS pricing
---

A PDF API looks like the simplest kind of SaaS — send HTML, get a PDF — but the four services developers shortlist bill differently: **per document** (DocRaptor, APITemplate.io, PDFMonkey), **per 5 MB of output** (PDFShift), on different engines (PrinceXML at DocRaptor, headless Chrome at the other three), and in different currencies (PDFMonkey prices in euros, excluding VAT).

This guide sets out the published prices and allowances from each vendor's own pricing pages on **23 December 2026**, then prices the same five monthly volumes: **500, 3,000, 10,000, 25,000 and 50,000 documents**. All prices are list prices before tax.

## The short answer

- **DocRaptor** (PrinceXML): Free 5 documents a month plus unlimited free watermarked test documents; **Basic $15 for 125**, Professional $29 for 325, Premium $75 for 1,250, **Max $149 for 5,000**, **Bronze $399 for 15,000**, Silver $1,000 for 40,000, Enterprise by quote. Large or complex documents cost the same as small ones, and paid plans allow overage.
- **PDFShift** (headless Chrome): Free **50 credits** a month (15 MB file cap, 30-second timeout), then **Starter $9 for 500 credits**, Boost $24 for 2,500, **Growth $39 for 5,000**, **Business $99 for 25,000**, Shift 50k $149, 100k $249, 250k $499, 500k $799, 1M $999. **One credit is one PDF of up to 5 MB**: a 14 MB document consumes 3 credits. Yearly billing gives two months free.
- **APITemplate.io** (headless Chrome + template editor): Free 50 PDFs or images a month and 3 templates; **PDF Basic $24 monthly ($19 annual) for 3,000 PDFs**, **PDF Standard $89 ($69) for 12,000**, **PDF Enterprise $179 ($139) for 25,000**. Combined image + PDF plans start at $35 monthly ($29 annual) for 1,500.
- **PDFMonkey** (headless Chrome, euros): Free 20 documents a month with external assets blocked; **Starter €5 (€4.50 annual) for 300**, **Pro €15 (€13.50) for 3,000**, **Pro+ €60 (€54) for 5,000**, **Premium €300 (€270) for 60,000**; extra documents from €0.008 down to €0.005, or €5 for a 1,000-document boost pack.
- **Cheapest at each volume (monthly list, one document = up to 5 MB):** 500 → PDFShift **$9**; 3,000 → PDFMonkey **€15** or APITemplate.io **$24**; 10,000 → PDFShift **$99** or PDFMonkey about **€85**; 25,000 → PDFShift **$99**; 50,000 → PDFShift **$149** or PDFMonkey **€300**.

## What each service is, and what it charges

| | DocRaptor | PDFShift | APITemplate.io | PDFMonkey |
| --- | --- | --- | --- | --- |
| Rendering engine | PrinceXML (plus JavaScript preprocessing) | Headless Chrome | Headless Chrome | Headless Chrome |
| Pricing currency | USD | USD | USD | EUR (excl. VAT) |
| Free tier | 5 docs/mo, unlimited watermarked test docs | 50 credits/mo, 15 MB cap, 30 s timeout | 50 docs or images/mo, 3 templates | 20 docs/mo, no external images, fonts, CSS or JS; 1-day retention |
| Entry paid plan | $15 (125 docs) | $9 (500 credits) | $24 monthly / $19 annual (3,000 PDFs) | €5 (300 docs) |
| Billing unit | One document, any size | One credit per 5 MB of generated output | One PDF (or image) | One document |
| Annual discount | Not stated on the plans page | Two months free (pay 10 months) | Up to 20% off | 10% off |
| Templates included | Any (PDF built from HTML/CSS) | Any (HTML/CSS) | 20 (PDF Basic), 180 (Standard), unlimited (Enterprise) | Unlimited |
| Overages | Paid plans allow overage at a per-document rate "based on your plan" | Extra credits from $0.04 down to $0.001 | Pay-as-you-go on Enterprise plans only | Pay-as-you-go €0.008–€0.005 per doc, or €5 boost packs |

## The plan ladders compared

**DocRaptor.**

| Plan | Documents a month | Price a month | List price per document |
| --- | --- | --- | --- |
| Free | 5 | $0 | — |
| Basic | 125 | **$15** | $0.120 |
| Professional | 325 | **$29** | $0.089 |
| Premium | 1,250 | **$75** | $0.060 |
| Max | 5,000 | **$149** | $0.030 |
| Bronze | 15,000 | **$399** | $0.027 |
| Silver | 40,000 | **$1,000** | $0.025 |
| Enterprise | Unlimited | Contact | — |

DocRaptor's plans page stresses two things: **no extra charge for large or complex documents** (a 300-page report counts as one document) and **unlimited free test documents** (watermarked), so template work does not eat production quota. The Free plan allows no overage and no document hosting; paid plans allow overage at a per-document rate that the page says is based on your plan but does not print.

**PDFShift.**

| Plan | Credits a month | Monthly | Yearly (two months free) | Extra credit |
| --- | --- | --- | --- | --- |
| Free | 50 | $0 | $0 | not available |
| Starter | 500 | **$9** | $90 | $0.04 |
| Boost | 2,500 | **$24** | $240 | $0.03 |
| Growth | 5,000 | **$39** | $390 | $0.025 |
| Business | 25,000 | **$99** | $990 | $0.02 |
| Shift 50k | 50,000 | **$149** | $1,490 | $0.015 |
| Shift 100k | 100,000 | **$249** | $2,490 | $0.01 |
| Shift 250k | 250,000 | **$499** | $4,990 | $0.005 |
| Shift 500k | 500,000 | **$799** | $7,990 | $0.003 |
| Shift 1M | 1,000,000 | **$999** | $9,990 | $0.001 |

The defining rule is the **5 MB credit**: one credit per 5 MB of generated document, so a 14 MB PDF uses 3 credits. Every paid plan includes the same features — CSS and JavaScript injection, advanced header and footer, encryption and watermark, no file size limit, AWS S3 delivery, parallel and asynchronous responses. Security reviews for SOC 2 and ISO 27001 are handled on request.

**APITemplate.io.** The service has two ladders: PDF-only and combined image + PDF. The PDF-only plans are the ones that compare with the other three:

| PDF-only plan | PDFs a month | Monthly | Annual (per month) | Templates |
| --- | --- | --- | --- | --- |
| Free | 50 | $0 | $0 | 3 |
| PDF Basic | 3,000 | **$24** | **$19** | 20 |
| PDF Standard | 12,000 | **$89** | **$69** | 180, plus teams |
| PDF Enterprise | 25,000 | **$179** | **$139** | Unlimited, bring your own S3 storage |

Every paid PDF plan adds CDN storage, custom CSS, asynchronous webhooks, a data processing agreement and email support over the Free tier. The **image + PDF** plans are for teams that also generate social images and banners from the same data: Starter $35 monthly ($29 annual) for 1,500 images/PDFs, Standard $89 ($69) for 9,000, Enterprise $179 ($139) for 20,000, and Enterprise 40K $280 ($224) for 40,000. Pay-as-you-go overage is offered **on Enterprise plans only**; the vendor's own comparison pages say quota on Basic and Standard should be treated as a hard stop.

**PDFMonkey.**

| Plan | Documents a month | Monthly | Annual (per month) | Retention | Team members | Max generation time | Extra document |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free | 20 | €0 | €0 | 1 day | 1 | 30 s | — |
| Starter | 300 | **€5** | €4.50 | 1 day | 1 | 30 s | €0.008 |
| Pro | 3,000 | **€15** | €13.50 | 7 days | 2 | 2 min | €0.007 |
| Pro+ | 5,000 | **€60** | €54 | Unlimited | Unlimited | 3 min | €0.006 |
| Premium | 60,000 | **€300** | €270 | Unlimited | Unlimited | 5 min | €0.005 |

Prices exclude VAT and the page was last updated in September 2026. Free and Starter block external images, fonts, CSS and JavaScript; Pro and above load them. Every tier includes fillable PDF forms and AES-256 password protection. A **boost pack is €5 for 1,000 documents** — which is how a Pro+ customer reaches 10,000 documents for about €85 a month — and pay-as-you-go is available on all paid plans. There is a 30-day trial with 300 documents and no card.

## What the same volume costs on each

Cheapest published plan covering each monthly volume at monthly billing, one PDF of up to 5 MB each (for PDFShift, 1 credit each):

| Documents a month | DocRaptor | PDFShift | APITemplate.io | PDFMonkey |
| --- | --- | --- | --- | --- |
| **500** | $75 (Premium, 1,250) | **$9** (Starter, 500 credits) | $24 (PDF Basic) | €15 (Pro, 3,000) |
| **1,000** | $75 (Premium) | $24 (Boost, 2,500) | $24 (PDF Basic) | €15 (Pro) |
| **3,000** | $149 (Max, 5,000) | $39 (Growth, 5,000) | $24 (PDF Basic) | **€15** (Pro) |
| **10,000** | $399 (Bronze, 15,000) | $99 (Business, 25,000) | $89 (PDF Standard) | about **€85** (Pro+ plus 5 boost packs) |
| **25,000** | $1,000 (Silver, 40,000) | **$99** (Business, 25,000) | $179 (PDF Enterprise) | €300 (Premium, 60,000) |
| **50,000** | Enterprise quote (Silver holds 40,000) | **$149** (Shift 50k) | Not a PDF-only tier; contact (Image + PDF Enterprise holds 20,000, Enterprise 40K 40,000) | €300 (Premium, 60,000) |

Per document at those same plans:

| Documents a month | DocRaptor | PDFShift | APITemplate.io (monthly / annual) | PDFMonkey |
| --- | --- | --- | --- | --- |
| 3,000 | $0.0298 (Max 5,000) | $0.0078 (Growth 5,000) | $0.0080 / $0.0063 | **€0.0050** (Pro) |
| 10,000 | $0.0266 (Bronze 15,000) | **$0.0040** (Business 25,000) | $0.0074 / $0.0058 | €0.0085 (Pro+ plus packs) |
| 25,000 | $0.0250 (Silver 40,000) | **$0.0040** (Business 25,000) | $0.0072 / $0.0056 | €0.0050 (Premium 60,000) |

**What the table says:**

- **PDFShift is cheapest from 500 to 25,000 documents** and at 50,000 ($149) if each document stays under 5 MB. Its step-up is the 5 MB rule: 50,000 documents at 6 MB each becomes 100,000 credits, which is the $249 Shift 100k plan rather than the $149 one.
- **PDFMonkey owns the 3,000-document volume** at €15 a month, and Premium at €300 for 60,000 documents is the best rate at the very top of the public price lists (€0.005 a document).
- **APITemplate.io is not the cheapest per document at any volume**, but the same plan also generates images and includes a visual template editor, which is the reason to pick it if you need invoices and OG images from one data source.
- **DocRaptor is the premium engine choice.** You pay $0.025–$0.030 a document at volume for PrinceXML's paged-media CSS (running headers, footnotes, page counters, cross-references) rather than Chrome's rendering. If your documents are 300-page legal or financial reports where the same document costs the same as a receipt, the per-document price is not the right comparison.

## Annual billing changes the ranking at the low end

| Documents a month | PDFShift annual (per month) | APITemplate.io annual | PDFMonkey annual | DocRaptor |
| --- | --- | --- | --- | --- |
| 3,000 | $32.50 (Growth $390/yr) | **$19** (PDF Basic) | **€13.50** (Pro) | $149 monthly (no annual price stated) |
| 10,000 | **$82.50** (Business $990/yr) | $69 (PDF Standard) | about €79 (Pro+ €54 + 5 boost packs at €5) | $399 |
| 25,000 | **$82.50** (Business $990/yr) | $139 (PDF Enterprise) | €270 (Premium) | $1,000 |

PDFShift's annual plan is exactly 10 months' price; APITemplate.io's annual prices are about 20% below monthly ($19 against $24, $69 against $89, $139 against $179); PDFMonkey's are 10% below (€4.50, €13.50, €54, €270). With annual billing, APITemplate.io's PDF Basic at $19 a month for 3,000 documents lands in the same price bracket as PDFMonkey's €13.50 while adding a template editor.

## Features that decide more than the price

| Question | DocRaptor | PDFShift | APITemplate.io | PDFMonkey |
| --- | --- | --- | --- | --- |
| Print-grade CSS (paged media, running headers, footnotes) | Yes — PrinceXML | Chrome's CSS support | Chrome's CSS plus WYSIWYG/Markdown templates | Chrome's CSS plus template editor |
| Templates UI | No (HTML/CSS) | No (HTML/CSS) | Yes (visual and HTML) | Yes (import HTML/CSS/JS) |
| Images/banners in the same plan | No | No | Yes on image + PDF plans | No (PDFs only) |
| Generation time limit | None stated; no size limits | 30 s timeout on Free only | Not stated as a per-document limit | 30 s Starter, 2 min Pro, 3 min Pro+, 5 min Premium |
| Document retention | Not stated on plans | Not stated as a limit | CDN storage on paid plans | 1 day Free/Starter, 7 days Pro, unlimited Pro+/Premium |
| Data protection paperwork | — | SOC 2 / ISO 27001 on request | DPA on paid plans | — (EU servers) |
| Free tier usable in production? | No — 5 docs, no overage | 50 credits with 15 MB cap | 50 docs, 3 templates | 20 docs, no external assets |

## Worked example: 10,000 invoices a month, 1 MB each

| Service | Plan that covers 10,000 | Monthly cost | Notes |
| --- | --- | --- | --- |
| PDFShift | Business, 25,000 credits | **$99** ($82.50 annual) | 10,000 credits used; the rest roll into the plan month |
| PDFMonkey | Pro+ €60 + five €5 boost packs | **about €85** (about €79 annual) | Or Pro+ with pay-as-you-go: 5,000 extra at €0.006 = €30, total €90 |
| APITemplate.io | PDF Standard | **$89** ($69 annual) | 12,000 included; 180 templates; teams |
| DocRaptor | Bronze, 15,000 | **$399** | No size limit; 15,000 included; overage priced per plan |

If each invoice carried a 6 MB scanned attachment, PDFShift's 10,000 documents would consume 20,000 credits — still inside Business's 25,000 — while 15,000 scans at 6 MB would push it to the $149 Shift 50k tier.

## Practical checklist

1. **Count the unit you actually buy.** For PDFShift that is 5 MB of output per credit; for the others it is one document regardless of size. Measure your average PDF size before comparing.
2. **Check whether the free tier blocks what you need.** PDFMonkey's Free and Starter block external images, fonts, CSS and JavaScript, and PDFShift's Free caps files at 15 MB with a 30-second timeout.
3. **Look at overage rules.** PDFMonkey and PDFShift allow pay-as-you-go; APITemplate.io limits it to Enterprise plans; DocRaptor's paid overage rate is not printed.
4. **Add retention and seats.** PDFMonkey's Pro allows 7-day retention and two team members only; Pro+ (€60) is the first tier with unlimited retention and collaborators.
5. **Decide whether you need PrinceXML.** If you rely on CSS paged media features Chrome does not support, DocRaptor is the tested route; if you are printing a standard invoice, headless Chrome is usually enough.
6. **Ask for annual prices.** Two months free (PDFShift) or 20% (APITemplate.io) changes the ranking at 3,000 documents a month.

## What we did not verify

- **DocRaptor's overage rate.** Its plans page says overage is "a simple per-document price (based on your plan)" but does not print the rate; the table above prices the smallest plan that covers each volume instead.
- **Enterprise and custom quotes.** DocRaptor above 40,000, APITemplate.io above 25,000 PDF-only, PDFShift above 1,000,000 credits and all four for custom needs are by quote.
- **Real rendering fidelity.** We compared published plans, not how each engine renders a specific complex document; Chrome-based engines will differ from PrinceXML on paged-media features.
- **Tax and currency.** PDFMonkey prices exclude VAT and are in euros; the dollar totals above should be converted at the rate on your invoice date.
- **Plan changes after checking.** Prices were read on 23 December 2026; vendors change quotas and prices without notice, so confirm on the pricing page before you buy.
- **Other PDF APIs.** PDF Generator API, Carbone, SitePDF and open-source headless Chrome deployments were not compared here.

## Sources

- DocRaptor, [Signup and plans](https://docraptor.com/plans) — Free 5 docs/month, Basic $15/125, Professional $29/325, Premium $75/1,250, Max $149/5,000, Bronze $399/15,000, Silver $1,000/40,000, Enterprise by contact; no extra charge for large documents; unlimited free test documents; checked 23 December 2026.
- DocRaptor, [Prince and DocRaptor](https://docraptor.com/prince) — PrinceXML engine, $2,500/year standalone commercial licence comparison; checked 23 December 2026.
- PDFShift, [Pricing](https://pdfshift.io/pricing/) — Free 50 credits, 15 MB cap, 30 s timeout; Starter $9/500, Boost $24/2,500, Growth $39/5,000, Business $99/25,000, Shift 50k $149, 100k $249, 250k $499, 500k $799, 1M $999; one credit per 5 MB of generated output; yearly two months free; features per plan; checked 23 December 2026.
- APITemplate.io, [Pricing](https://apitemplate.io/pricing/) — Free 50, PDF Basic $24 monthly/$19 annual (3,000, 20 templates), PDF Standard $89/$69 (12,000, 180 templates), PDF Enterprise $179/$139 (25,000, unlimited templates, BYO S3); image + PDF plans $35/$29 to $280/$224; pay-as-you-go on enterprise plans; checked 23 December 2026.
- PDFMonkey, [Pricing](https://pdfmonkey.io/pricing/) — euro prices excluding VAT, last updated September 2026; Free 20 docs; Starter €5/€4.50 (300), Pro €15/€13.50 (3,000), Pro+ €60/€54 (5,000), Premium €300/€270 (60,000); overage €0.008–€0.005; boost pack €5 per 1,000; retention, seats and generation time limits; checked 23 December 2026.
- PDFMonkey, [Best PDF generation APIs in 2026](https://pdfmonkey.io/compare/best-pdf-generation-apis/) and [PDFMonkey vs APITemplate.io](https://pdfmonkey.io/compare/apitemplate/) — vendor comparison pages used only for the cross-check of volume totals; checked 23 December 2026.

For the broader API bill, see our guides to [AI image generation API pricing](/blog/ai-image-generation-api-pricing-openai-google-fal-replicate-2026/), [document OCR API costs](/blog/document-ocr-api-cost-2026-textract-google-mistral-reducto/) and [transactional email pricing](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/).
