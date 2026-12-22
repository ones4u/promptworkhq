---
title: "Localisation platform pricing in December 2026: Crowdin from $75, POEditor from $17, Lokalise from $149 and Phrase Team at $1,245 a month — what a 5,000-word app in 8 languages costs"
description: "Crowdin lists Free (40K hosted words), Pro from $75 a month billed annually and Team from $450 a month annual-only (500K hosted words, 5 managers). Lokalise lists Explorer $149, Growth $379 and Advanced $1,049, with no free plan. Phrase Team is $1,245 a month billed annually (1.2M managed words, 2.5M processed words a year) with a $27 Freelancer and a $525 Software UI/UX plan listed via third-party trackers. POEditor charges by strings: Free 1,000, Start $20, Plus $60, Premium $160, Enterprise $260 monthly, with 10% off for six months and 15% off for a year. The same 40,000-word project priced four ways, and the units that make the bills incomparable."
slug: localisation-platform-pricing-december-2026-crowdin-lokalise-phrase-poeditor
date: 2026-12-22
tags: localisation, translation management, SaaS pricing, Crowdin, Lokalise, Phrase, POEditor, i18n
---

Localisation platforms all promise the same thing — one place to send app and website text to translators, plus AI pre-translation — but they meter completely different things. Crowdin and Lokalise count **words**; Phrase counts **managed words, processed words, machine-translation units and AI units**; POEditor counts **strings** (terms plus translations). Comparing headline prices without converting the units leads to the wrong choice.

This guide sets out each platform's published prices from its own pricing page as read on **22 December 2026**, explains the meters, and prices the same small project four ways. Where a figure comes from a third-party tracker rather than the vendor's page, it is labelled as such.

## The short answer

- **Crowdin**: Free (40K hosted words, one private project), **Pro from $75 a month** billed annually ($900 a year, 80K hosted words), **Team from $450 a month** annual billing only ($5,400 a year, 500K hosted words, 5 managers), Business by quote.
- **POEditor**: Free (1,000 strings, 5 contributors), Start **$20**, Plus **$60**, Premium **$160**, Enterprise **$260** a month monthly — 10% off with six-month prepay and 15% off annually (Start $17, Plus $51, Premium $136, Enterprise $221 a month).
- **Lokalise**: no free plan, 14-day trial; **Explorer $149**, **Growth $379**, **Advanced $1,049** a month (the page has a monthly/yearly toggle; third-party trackers record these as annual-billing prices).
- **Phrase**: **Team $1,245 a month** billed annually, Business and Enterprise by quote; third-party trackers record a $27 Freelancer plan and a $525 Software UI/UX plan on the same page.
- **The units:** Crowdin counts hosted words = words × target languages; POEditor counts strings = terms + translations per language; Phrase's Team plan includes 1.2 million managed Strings words and 2.5 million TMS processed words a year, plus 12 million machine-translation units and 25,000 AI units.
- **For a 1,000-key app totalling 5,000 words into 8 languages** (40,000 hosted words; about 9,000 POEditor strings), annual-billed costs run from **$0 on Crowdin Free** (one private project, translations donated) or **$612 a year on POEditor Plus** through **$900 on Crowdin Pro** and **$1,788 on Lokalise Explorer** to **$6,300–$14,940 on Phrase**.

## Crowdin: hosted words, three public plans

| Plan | Price | Hosted words | Notes |
| --- | --- | --- | --- |
| Free | **$0** | Up to 40,000 | Public projects unlimited, **1 private project**; users on the Free plan donate translations to Crowdin's translation memory |
| Pro | **From $75/mo billed annually ($900/year)** | Starting at 80,000 | Unlimited private projects and collaborators; optional translation donation; advanced reports; no managers included |
| Team | **From $450/mo, annual billing only ($5,400/year)** | Starting at 500,000 | 5 managers included; in-context visual editor, source text review, custom QA checks, task-based access control, custom domain, invoice payment |
| Business | Contact sales | Custom | 10 managers, SSO via SAML, audit log, IP allowlist, sign-in policies, security log |

Crowdin defines **hosted words** as the number of words to be translated multiplied by the number of target languages — uploading 500 words into a project with 10 target languages is 5,000 hosted words, and the allowance covers all projects in the account. Add-ons include a translations CDN at **$3 per 1 million requests** and **$2 per 10GB** of data transfer (free up to 1 million requests and 10GB), plus extra hosted words and managers (priced on the page). Crowdin excludes VAT.

One moving part: the Crowdin page as read on 22 December 2026 lists Pro **from $75** and Team **from $450**. A third-party tracker that logs vendor pricing pages recorded Pro at **$50**, Team at **$150** and a Team+ plan at **$450** on 3 October 2026, and the present $75 / $450 on 18 December 2026 — so the entry prices rose sharply in the last quarter of 2026 and Team+ is no longer listed. Budget from the December figures.

## POEditor: priced by strings, not seats

POEditor bills by the number of **strings** — the sum of terms and translations across hosted projects. Its FAQ's example: 100 terms fully translated into one language and 50% translated into a second count as 100 + 100 + 50 = 250 strings. Contributors are unlimited from the Start plan up (Free allows 5).

| Plan | Monthly | Every 6 months (−10%) | Annual (−15%) | String limit |
| --- | --- | --- | --- | --- |
| Free | **$0** | — | — | 1,000 (5 contributors, 20 images) |
| Start | **$20** | $18 | $17 | 3,000 |
| Plus | **$60** | $54 | $51 | 10,000 |
| Premium | **$160** | $144 | $136 | 30,000 |
| Enterprise | **$260** | $234 | $221 | 100,000 |

All plans include unlimited projects, the API, AI translation, AI quality evaluation, the official MCP server and image handling (Free is limited to 20 images). Translation memory and history, Git integrations and third-party access start at Start. The audit log, Slack and Teams integrations and one template workflow start at Plus. Custom workflows, glossary, webhooks and callbacks start at Premium, and backups and single sign-on only at Enterprise.

## Lokalise: per-account tiers with processing limits

Lokalise offers a 14-day trial with no credit card and no free plan. Its pricing page lists four tiers; the monthly/yearly toggle was set to the yearly view when we read the page, and third-party trackers that check the page each month record these as annual-billing prices.

| Plan | Price per month | What a third-party tracker reports as included |
| --- | --- | --- |
| Explorer | **$149** | 60,000 processed words a year (reported by Better i18n, checked 28 November 2026) |
| Growth | **$379** | 225,000 processed words a year |
| Advanced | **$1,049** | 1,000,000 processed words a year; translation-memory management, snapshots and branching (per PTC, November 2026) |
| Enterprise | Custom | Custom security and support |

Lokalise's own comparison table on the page did not render its numeric allowances to our text check, so the word figures above come from third-party reviews and should be confirmed with Lokalise before you budget. Lokalise meters **processed words** a year: imports and updates of source text, first-time translations, machine and AI translations and fuzzy translation-memory matches consume the quota, while manual edits to an existing translation do not.

## Phrase: one team price, two enterprise tiers

Phrase's page lists three plans, all billed annually (third-party reviews note annual or quarterly billing, with no monthly option), plus a 14-day trial.

| Plan | Price | Phrase Strings seats | Strings managed words | TMS processed words/year | MT units/year | AI units/year |
| --- | --- | --- | --- | --- | --- | --- |
| Team | **$1,245/mo billed annually** | 20 (unlimited TMS seats) | 1,200,000 | 2,500,000 | 12,000,000 | 25,000 |
| Business | Custom | 150 | 3,000,000 | 12,000,000 | 50,000,000 | 100,000 |
| Enterprise | Custom | 150+ | Custom | Custom | Custom | Custom |

Team also includes up to 20 Phrase Portal users, three Orchestrator workflows, one deployed custom AI model, six MT profiles and ten MT glossaries, and integrations to Figma, Slack, WordPress and more. Business adds custom metadata, branching, unlimited MT profiles and glossaries, advanced translation-memory features and single sign-on; Enterprise adds fully custom capacities and onboarding. Third-party trackers and Phrase's own comparison links record two smaller plans on the same page — **Freelancer at $27 a month** and **Software UI/UX at $525 a month** — billed annually; the pricing page text we read began at Team, and an earlier Starter plan no longer appears.

## The same project priced four ways

Take a small app with **1,000 translation keys totalling 5,000 words, translated into 8 languages**.

| Measure | Value | How it is worked out |
| --- | --- | --- |
| Crowdin hosted words | **40,000** | 5,000 words × 8 languages |
| Phrase Strings managed words | **40,000** | 5,000 words × 8 languages |
| POEditor strings | about **9,000** | 1,000 terms + 8,000 translations (1,000 × 8 languages) |
| Lokalise processed words | about **40,000** a year | 40,000 words processed once |

| Platform | Plan that fits the project | Annual cost (annual billing) |
| --- | --- | --- |
| Crowdin | Free (40,000 hosted words, one private project, translations donated) | **$0** |
| POEditor | Plus (10,000 strings) | **$612** ($51 × 12) |
| Crowdin | Pro (80,000 hosted words, no translation donation) | **$900** ($75 × 12) |
| Lokalise | Explorer (reported 60,000 processed words) | **$1,788** ($149 × 12; allowance unconfirmed on the page) |
| Phrase | Software UI/UX (third-party figure) | **$6,300** ($525 × 12) |
| Phrase | Team (1.2M managed + 2.5M processed words) | **$14,940** ($1,245 × 12) |

Two things stand out. First, if you can live with one private project and donating translations to Crowdin's shared memory, the same 40,000-word project is free there; paying $900 a year buys privacy (no donation) and double the word allowance. Second, POEditor's string meter prices the same project at $612 a year — a fifth of Lokalise Explorer — because it charges per term translated, not per word. On the other side, Phrase Team is priced for an organisation with vendors, multiple products and millions of words, not for a five-person app.

## What we did not verify

We did not run trials or process a file through any platform; all prices and inclusions are from the vendors' pricing pages read on 22 December 2026. Lokalise's word allowances, Phrase's Freelancer and Software UI/UX prices, and Phrase's billing cadence come from third-party trackers rather than text we could read on the vendor page. Currency selectors (Phrase, POEditor) default to different currencies by region, so figures here are US dollars as displayed. AI translation costs beyond included machine-translation and AI units vary by engine and are not part of the plan prices above. Prices exclude tax.

## Sources

- Crowdin, [Pricing](https://crowdin.com/pricing) — Free, Pro from $75/mo billed annually ($900/year), Team from $450/mo annual-only ($5,400/year), Business on request; hosted words definition; CDN add-on; checked 22 December 2026.
- POEditor, [Pricing](https://poeditor.com/pricing/) and [FAQ](https://poeditor.com/help/faq) — Free 1,000 strings; Start $20/$18/$17; Plus $60/$54/$51; Premium $160/$144/$136; Enterprise $260/$234/$221; string counting; checked 22 December 2026.
- Lokalise, [Pricing](https://lokalise.com/pricing) — Explorer $149, Growth $379, Advanced $1,049, Enterprise custom; 14-day trial; checked 22 December 2026.
- Phrase, [Pricing plans](https://phrase.com/pricing/) — Team $1,245/month billed annually; capacities table (20 Strings seats, 1.2M managed words, 2.5M processed words/year, 12M MTUs, 25,000 AI units); Business and Enterprise custom; checked 22 December 2026.
- Better i18n, [Lokalise alternatives for developers](https://better-i18n.com/en/blog/lokalise-alternatives-for-developers/) — third-party price table checked 28 November 2026 (Lokalise 60,000 / 225,000 / 1,000,000 processed words; Phrase $525/$1,245); checked 22 December 2026.
- PTC, [Lokalise vs Phrase vs Crowdin (2026)](https://ptc.wpml.org/comparisons/lokalise-vs-phrase-vs-crowdin/) — 11 November 2026; Lokalise processed-word rules, Phrase billing cadence, Crowdin plan structure; checked 22 December 2026.
- SaaS Pricing Tracker, [Localization and translation management pricing 2026](https://tracker.kimsalmi.com/pricing/localization) — readings of 3 October and 18 December 2026 showing Crowdin Pro $50 → $75 and Team $150 → $450, Phrase Freelancer $27 and Software UI/UX $525; checked 22 December 2026.

If you are budgeting the human side of the same job, our [translation cost guide](/blog/translation-cost-deepl-vs-chatgpt-vs-google-translate-2026/) prices 1 million words across DeepL, ChatGPT and Google Translate.
