---
title: "DeepL vs ChatGPT vs Google Translate: what 1 million words of translation costs in December 2026"
description: DeepL's plans are priced in characters, Google's API in characters, OpenAI's in tokens, and Google Translate's consumer tool in nothing at all. Converted to the same unit, with a 90,000-word book translated into three languages as the worked example.
slug: translation-cost-deepl-vs-chatgpt-vs-google-translate-2026
seo_desc: "DeepL, ChatGPT and Google Translate: what 1 million words of translation costs in December 2026, with a 90,000-word book worked out."
date: 2026-12-17
tags: translation, ai tools, pricing
---

Translation is the one AI category where the cheapest option is genuinely free and the most expensive one is still cheap in absolute terms. The difficulty is that the four routes are metered in three different units — characters, tokens and flat fees — so the only way to compare them is to convert everything into the same thing.

This guide uses **1,000 words** and **1 million words** as the units, with one assumption stated plainly: **1 word ≈ 6 characters** in Latin-script text, and **1 word ≈ 1.33 tokens** for a modern LLM tokeniser. Prices are those published on 17 December 2026, before tax.

## The four routes

| Route | How you pay | Published price | What it is |
| --- | --- | --- | --- |
| Google Translate (web and app) | Nothing | £0 | Consumer translation, no API, no glossary |
| DeepL Pro | Monthly plan with a character allowance | €7.49 to €49.99 a month | Document translation, glossaries, style rules |
| Google Cloud Translation | Per character | $20 per million characters (NMT), first 500,000 free | API for products and pipelines |
| DeepL API | Monthly base plus characters | €23.80 a month plus €22 per extra million characters | API with glossaries and document endpoints |
| ChatGPT | Subscription or per token | $20 a month, or $2/$10 per million tokens | General model used as a translator |

Reloading that as cost per word is where it gets interesting.

## DeepL Pro: character allowances that decide the plan

DeepL's translator plans are sold by characters per month, and the character allowance is the whole story:

| Plan | Price a month | Characters included | Words, at 6 characters a word | Cost per 1,000 words |
| --- | --- | --- | --- | --- |
| Free | €0 | 50,000 | 8,333 | €0 |
| Individual | €7.49 (billed annually) | 300,000 | 50,000 | €0.15 |
| Team | €24.99 per user (billed annually) | 1,000,000 | 166,667 | €0.15 |
| Business | €49.99 per user (billed annually) | Unlimited, fair use | Unlimited | €0.05 at 1M words a month |

Two things jump out. **The rate per word does not improve as you move from Individual to Team** — €0.15 per 1,000 words at both — you are buying volume, not a discount. And the only plan whose per-word cost falls is **Business**, because it is a flat fee: translate 100,000 words a month on Business and you are paying €0.50 per 1,000 words; translate a million and it is €0.05.

The other difference is operational. Individual allows **3 document translations a month**, 1 glossary with 5 entries per language pair, and files up to 30 MB. Team allows 20 documents, 5 glossaries with up to 1,000 entries each, and SSO. Business allows 100 documents, unlimited glossaries, translation memory and files up to 100 MB. If you are translating a book chapter by chapter, the glossary limit on Individual is the constraint that matters long before the character allowance is.

## DeepL API: the model changed in 2025/26

DeepL's API used to be sold as API Free (500,000 characters a month) and API Pro (a monthly fee plus per-character usage). **Neither can be bought any more.** The current plans are:

| Plan | Price | Included characters | Over-usage |
| --- | --- | --- | --- |
| API Developer | €0 | 1,000,000 once, never resets | Upgrade to Growth |
| API Growth | €23.80 a month billed annually | 12,000,000 a year | €22 per extra million, 50 million a month cap |
| API Enterprise | Custom | Custom | Negotiated |

At €22 per million characters, the API works out at **€0.132 per 1,000 words** once you are past the included volume — cheaper than the Pro plans' €0.15. Exact included volumes and overage rates are published on DeepL's API pricing page and have changed twice in two years, so confirm them at the point of order. The catch is the free allowance: 1 million characters **once**, not monthly. Existing API Free accounts keep their 500,000 a month, but new accounts do not get it.

Document translation is charged differently from text, and third-party guides reading DeepL's API documentation report a **minimum charge of 50,000 characters per document** — so a 6,000-word short story translated as a DOCX is billed as if it were 50,000 characters, 8.3× its actual size. Text API calls do not have that minimum.

## Google Cloud Translation: $20 a million, half a million free

Google's translation API is the simplest pricing in the market:

| Model | Price per million characters | Free each month |
| --- | --- | --- |
| NMT (neural machine translation) | $20.00 | First 500,000 characters |
| LLM text translation | $10.00 input + $10.00 output | None |
| Adaptive translation | $25.00 input + $25.00 output | None |
| Document translation (NMT) | $0.08 per page | None |

For plain text, NMT at $20 per million characters is **$0.12 per 1,000 words** before the free allowance, **$0.11 after it**, and **$110 for a million words** once the first 500,000 characters are deducted. The LLM option bills input and output separately, and translation output is roughly the same length as input, so at $10 + $10 it lands at about **$120 per million words** — roughly the same as NMT, with more flexibility and more variance.

Google also bills per target language: translate 5,000 characters into two languages and you are charged 10,000.

## ChatGPT: tokens, not characters

A general model translates well, and it is priced in tokens, which are the cheapest unit in this comparison:

| Route | Price | Calculated cost per 1,000 words | Per 1 million words |
| --- | --- | --- | --- |
| ChatGPT Plus | $20 a month | — (limited by usage windows) | — |
| API, gpt-6.2-sol | $2 in / $10 out per million tokens | $0.016 | $15.96 |
| API, gpt-6.1-terra | $1 in / $5 out per million tokens | $0.008 | $7.98 |
| API, gpt-6-luna | $0.10 in / $0.50 out per million tokens | $0.0008 | $0.80 |

A million words is about 1.33 million input tokens and, translated, a similar number of output tokens. At GPT-6.2 Sol rates that is **$2.66 of input plus $13.30 of output — $15.96 for a million words**, roughly eight times cheaper than DeepL's API rate and seven times cheaper than Google's NMT.

That number is real arithmetic on published rates, but it is not the bill you will pay, for three reasons. **Retries and quality passes multiply it** — a two-pass workflow with a review step doubles or triples the token count. **Output can be longer than input** in languages such as German, which is billed on the output side. And **a subscription is not a per-word price**: ChatGPT Plus at $20 has five-hourly and weekly limits, so a million-word project is not something a Plus plan will finish in an afternoon.

## The worked example: a 90,000-word book into three languages

| Route | Calculation | Cost |
| --- | --- | --- |
| Google Translate web | Free, manual copy and paste | €0 |
| ChatGPT Plus | $20, but usage limits make three languages impractical in one month | $20 |
| DeepL Individual | 540,000 characters per language × 3 = 1.62M; allowance is 300,000 | Not possible |
| DeepL Team | 1.62M against 1M per user | Not possible on one seat |
| DeepL Business | Flat fee, unlimited characters | €49.99 |
| DeepL API Growth | 1.62M inside the 12M annual allowance | €23.80 |
| Google Cloud NMT | (1.62M − 0.5M free) × $20/M | $22.40 |
| Google Cloud LLM | 1.62M in + 1.62M out at $10/M | $32.40 |
| ChatGPT API, GPT-6.2 Sol | 360,000 in + 360,000 out tokens | $4.32 |

Two conclusions follow. For a **one-off book**, the DeepL API's included 12 million characters make it the cheapest managed option at €23.80, and Business is the cheapest flat fee if you need documents and glossaries without watching a meter. For **regular volume**, the token-priced model is an order of magnitude cheaper — $4.32 for a three-language book — as long as you build the pipeline and accept the quality control work that DeepL's glossary and style-rule features do for you.

## What you give up at each price

- **Free Google Translate** — no glossary, no document formatting, no API, no way to enforce terminology. Fine for reading, not for publishing.
- **DeepL Individual/Team** — glossaries and style rules are the reason to pay: a 1,000-entry glossary on Team is how you keep product names and legal terms consistent across chapters and languages.
- **DeepL API** — same engine, no web interface, and the 50,000-character minimum on documents.
- **Google Cloud NMT** — cheapest per character at scale, 500,000 characters free a month, but the least control over tone.
- **ChatGPT API** — cheapest of all and the most flexible (you can ask for a style guide in the prompt), but every retry, review pass and formatting fix is billed, and quality varies by language pair.

For European language pairs where terminology consistency matters and a human will review the output, DeepL's €22 to €49.99 is buying the review time it saves. For high-volume, low-stakes translation — product descriptions, support articles, internal documentation — the token-priced route is now roughly ten times cheaper per word, which is the single biggest change in this market in the past two years.

## What this guide is not

It does not judge translation quality, which depends on the language pair and the text. The word and token conversions are assumptions, not measurements — a Korean or Japanese source word is not six characters. DeepL's prices are quoted in euros with VAT included on Pro plans and exclude tax on API plans; Google and OpenAI bill in US dollars. Prices and plan names change: DeepL has already retired two API plans, so confirm the current rate before committing to an annual term.

## Sources

- DeepL, [DeepL Pro plans and API pricing](https://www.deepl.com/en/pro-api) — Individual €7.49, Team €24.99, Business €49.99 per month billed annually, characters per plan, document limits, glossary limits, file sizes, free plan's 50,000 characters; API Growth at €23.80 a month billed annually with 12 million characters a year included and €22 per extra million, checked 17 December 2026.
- DeepL Help Center, [DeepL API plans](https://support.deepl.com/hc/en-us/articles/360021200939-DeepL-API-plans) — API Free and API Pro no longer purchasable, Developer plan's one-time 1,000,000 characters, Growth plan structure, 50 million character monthly limit, checked 17 December 2026.
- Google Cloud, [Cloud Translation pricing](https://cloud.google.com/translate/pricing) — NMT $20 per million characters after the first 500,000 free, LLM $10 input and $10 output per million characters, adaptive translation $25, document translation $0.08 per page, billing per target language, checked 17 December 2026.
- OpenAI, [ChatGPT plans and pricing](https://chatgpt.com/pricing/) — Free, Go $8, Plus $20, Pro from $100, usage limits, checked 17 December 2026.
- OpenAI, [API pricing](https://platform.openai.com/docs/pricing) — gpt-6.2-sol $2/$10, gpt-6.1-terra $1/$5, gpt-6-luna $0.10/$0.50 per million tokens, checked 17 December 2026.
