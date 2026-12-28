---
title: "WhatsApp Business Platform pricing in December 2026: Meta's per-message rates from 0.09¢ (Turkey) to 15.97¢ (Netherlands), service replies billed from the 1,001st message, and what Twilio, 360dialog, Wati, Gupshup and Infobip add on top"
description: "Since 1 October 2026 Meta charges per delivered message by category and market: marketing from $0.0109 (Turkey) to $0.1597 (Netherlands), utility, authentication and service at $0.0009 to $0.0550, with each business phone number getting 1,000 free service messages a month and an AI 'Meta Business Agent' category at $2.00 per million tokens (about 4–5¢ a message). The businesses that connect you to the API add their own layer: Twilio $0.005 per message, 360dialog from €49/$59 per number a month plus 7% on Cloud API marketing, Wati from $64 a month with UK marketing at $0.1016, Gupshup ₹0 platform fee, Infobip no monthly fee but all-in rates from $0.001083 to $0.227221. Here are the rate cards, a 19,000-message UK worked example and the break-evens."
slug: whatsapp-business-api-pricing-december-2026-meta-per-message-rates-october-2026-twilio-360dialog-wati-gupshup-infobip
date: 2026-12-28
tags: WhatsApp Business API, WhatsApp Business Platform, Meta, messaging API, Twilio, 360dialog, Wati, Gupshup, Infobip, per-message pricing, SaaS pricing, December 2026
---

**Brands can send 1,000 WhatsApp marketing messages to Turkish numbers for $10.90, or to Dutch numbers for $159.70.** Meta's per-message pricing has been in force since 1 July 2025, and the **1 October 2026** rate card added two things that change budgets: **service replies (free-form messages inside the 24-hour customer service window) are now billed again** after the first **1,000 free service messages per business phone number per month**, and a fifth category, **Meta Business Agent**, arrived at **$2.00 per million tokens** — roughly **4–5 cents a message** at 20,000–25,000 tokens.

Meta bills the same per-message rate whichever Business Solution Provider (BSP) you use; the BSP adds its own fee. **Twilio** adds **$0.005 per message** inbound or outbound (plus Meta's fees), **360dialog** charges **€49 / $59 a month per number** on its Regular plan and adds a **7% surcharge on marketing sent through the Cloud API**, **Wati** starts at **$64 a month billed quarterly** (three users), **Gupshup** advertises a **₹0/month self-serve platform fee** and a prepaid wallet, and **Infobip** lists no monthly fee but publishes all-in per-message rates from **$0.001083 to $0.227221**, refreshed daily.

Everything below was checked on **28 December 2026** against Meta's "Pricing on the WhatsApp Business Platform" documentation and its **USD rate card effective 1 October 2026**, plus the official pricing pages and rate cards of Twilio, 360dialog, Wati, Gupshup and Infobip. Prices are in USD unless stated and exclude tax. Figures marked "our arithmetic" are ours.

## The five message categories since 1 October 2026

| Category | What it covers | Billed since | How it is priced |
| --- | --- | --- | --- |
| **Marketing** | Promotional template messages | 1 July 2025 (per message) | Per delivered message, by market; Cloud API fixed rate, Marketing Messages API can use a max-price feature |
| **Utility** | Transactional or informational templates (order confirmation, billing reminder) | 1 July 2025 | Per delivered message, by market; volume tiers exist |
| **Authentication** | One-time passcodes, login codes | 1 July 2025 | Per delivered message, by market; volume tiers exist; some markets have an "authentication-international" rate |
| **Service** | Free-form (non-template) replies inside an open 24-hour customer service window | **Billed at the utility rate from 1 October 2026** | Per delivered message, by market; no volume tiers; **first 1,000 per business phone number per month free** |
| **Meta Business Agent** | Non-template messages powered by Meta's own AI agent platform (introduced 1 July 2026) | 1 July 2026 | **$2.00 per 1 million tokens** (input and output; cache tokens free), one global rate; about 20,000–25,000 tokens per message = **4–5¢** |

Meta charges only for **delivered** messages from a business to a user; user-to-business messages are never charged. Template messages can be sent at any time; non-template messages can only be sent in reply inside the 24-hour customer service window.

## Meta's USD list rates, October 2026: selected markets

Per delivered message in USD. On Meta's USD rate card the **service rate equals the utility rate**; the authentication-international column is shown where Meta lists a separate rate.

| Market | Marketing | Utility / authentication / service | Authentication-international |
| --- | --- | --- | --- |
| Turkey | **$0.0109** | $0.0009 | — |
| India | $0.0118 | $0.0014 | **$0.0304** |
| Colombia | $0.0125 | $0.0008 | — |
| North America (US and Canada) | $0.0250 | $0.0034 | — |
| South Africa | $0.0379 | $0.0095 | $0.0200 |
| Poland | $0.0366 | $0.0122 | — |
| Mexico | $0.0397 | $0.0085 | — |
| Indonesia | $0.0411 | $0.0250 | **$0.1360** |
| Nigeria | $0.0516 | $0.0067 | **$0.0750** |
| United Arab Emirates | $0.0576 | $0.0157 | $0.0583 |
| Saudi Arabia | $0.0576 | $0.0107 | $0.0598 |
| Brazil | $0.0625 | $0.0068 | — |
| **United Kingdom** | **$0.0635** | **$0.0220** | — |
| Egypt | $0.0644 | $0.0036 | $0.0650 |
| Spain | $0.0707 | $0.0200 | — |
| Singapore | $0.0732 | $0.0160 | — |
| Italy | $0.0795 | $0.0300 | — |
| Russia | $0.0802 | $0.0400 | — |
| France | $0.0859 | $0.0300 | — |
| Ukraine | $0.0860 | $0.0298 | $0.0746 |
| Germany | **$0.1365** | **$0.0550** | — |
| Netherlands | **$0.1597** | **$0.0500** | — |
| Rest of Western Europe | $0.0592 | $0.0171 | — |
| Rest of Central and Eastern Europe | $0.0860 | $0.0212 | — |
| Rest of Asia Pacific | $0.0842 | $0.0113 | — |
| Rest of Latin America | $0.0740 | $0.0113 | — |
| Rest of Middle East | $0.0392 | $0.0091 | — |
| Rest of Africa | $0.0225 | $0.0040 | — |
| Other | $0.0604 | $0.0077 | — |

Since 1 October 2026 Meta's rate card covers **47 markets** — 39 named countries and 8 "Rest of…" regions — in **16 currencies** (USD, EUR, GBP, INR, IDR and others; some launched during 2026). If a recipient's country is not named on the card, the "Rest of…" region or "Other" rate applies.

## What 1,000 messages cost in selected markets (our arithmetic)

| Market | 1,000 marketing messages | 1,000 utility / service messages | Marketing ÷ utility ratio |
| --- | --- | --- | --- |
| Turkey | $10.90 | $0.90 | 12.1× |
| India | $11.80 | $1.40 | 8.4× |
| North America | $25.00 | $3.40 | 7.4× |
| Poland | $36.60 | $12.20 | 3.0× |
| Brazil | $62.50 | $6.80 | 9.2× |
| United Kingdom | **$63.50** | **$22.00** | 2.9× |
| Spain | $70.70 | $20.00 | 3.5× |
| Singapore | $73.20 | $16.00 | 4.6× |
| Rest of Asia Pacific (includes Australia, Japan, New Zealand) | $84.20 | $11.30 | 7.5× |
| France | $85.90 | $30.00 | 2.9× |
| Germany | **$136.50** | **$55.00** | 2.5× |
| Netherlands | **$159.70** | **$50.00** | 3.2× |

The cheapest market on the card, Turkey, costs **$0.0109** for a marketing message; the most expensive, the Netherlands, costs **$0.1597** — a **14.6×** spread. The marketing-to-utility gap is widest in Egypt (17.9×) and narrowest in Indonesia (1.6×).

## What is free, and what changed on 1 October 2026

| Item | Rule |
| --- | --- |
| Customer-to-business messages | **Free** in every market |
| First 1,000 service messages per business phone number per month | **Free** from 1 October 2026; per phone number, not per WhatsApp Business Account; resets monthly, no rollover; charged from the 1,001st |
| Free entry point (FEP) window | If a user messages from a Click-to-WhatsApp ad (Android or iOS app), marketing, utility, authentication and service messages in the window are free — Meta says the window **may remain open for up to 7 days**; Meta Business Agent messages are still charged |
| Failed or undelivered messages | Not charged (businesses pay only for delivered messages) |
| Utility and authentication volume tiers | Apply by monthly volume (utility and authentication only); service and marketing have no volume tiers |
| Pricing calendar | Meta may update prices only on **1 January, 1 April, 1 July or 1 October**; at least one month's notice for rate-card updates, three months for a new add-on, six months for a pricing model change |
| Next change: 1 January 2027 | On the **USD rate card, rates decrease for messages to India and Indonesia**; **Colombia** utility, authentication and service rates rise. The January 2027 cards are published on Meta's pricing page; the USD, INR and IDR cards are updated for currency consistency |

## The BSP layer: six ways to connect

| Provider | Monthly platform fee | Per-message add-on | Meta fees | Notable detail |
| --- | --- | --- | --- | --- |
| **Meta Cloud API (direct)** | None | None — you pay Meta's list rates | Passed through at list | 1,000 free service messages per number a month; you build and maintain the integration |
| **Twilio** | None | **$0.005 per message, inbound or outbound**; $0.001 per failed message | Passed through at Meta's rates | Link shortening and click tracking add-on $0.015 per message (first 1,000 free monthly); calling channel API $0.005 per minute in and out |
| **360dialog** | **€49 / $59** (Regular), **€99 / $119** (Premium), **€500 / $600** (Scale) per number a month | **7% surcharge on marketing** sent through the standard Cloud API endpoint; no markup through the Marketing Messages API | At Meta's rates | Prepaid 6- and 12-month Regular and Premium plans; subscriptions in EUR or USD; Scale includes up to 1,000 messages per second |
| **Wati** | **$64** Growth, **$135** Pro, **$315** Business per month billed quarterly | Messaging at Wati's own USD rate card; UK marketing $0.1016 vs Meta's $0.0635 | Included in Wati rate card | Growth 3 users (no extra users), Pro and Business 5 users; extra user $39 (Pro) or $89 (Business); extra number $29 a month; 7-day trial, no setup fee |
| **Gupshup** | **₹0/month** self-serve (zero platform fee); Enterprise custom | Prepaid wallet; per-message rate by market; third-party audits put the self-serve fee from about $0.001 per message | At actuals | 10 agent seats, 5 chatbots, 5 AI agents included; 1,000 AI messages a month free, then ₹1.00 each (India page); 18% GST on the India page |
| **Infobip** | None listed on the WhatsApp pricing page | All-in per-message price by country and type (includes any margin) | Built in | Rates from **$0.001083 to $0.227221** per message (last updated 22 December 2026); indicative rates refreshed daily; volume contracts via sales |

## Twilio's fee schedule in detail

| Charge | Amount | Notes |
| --- | --- | --- |
| WhatsApp message handling fee | **$0.005 per message** | Inbound or outbound; plus Meta's template fees passed through |
| Failed message processing fee | **$0.001 per message** | Only for messages that end in "Failed" status |
| Messaging Engagement Suite (link shortening, click tracking, scheduling) | **$0.015 per message** | First 1,000 free each month |
| WhatsApp Business Calling — Twilio channel API | **$0.005 per minute** | Inbound and outbound |
| WhatsApp Business Calling — Meta connectivity | Per-minute by customer country | Example: Rest of Asia Pacific outbound **$0.01140**, Rest of Central and Eastern Europe outbound **$0.00950**; inbound $0 |
| Pricing current as of | September 2026 | Twilio says prices may change without notice |

Because Twilio charges $0.005 on inbound messages too, a business that receives 3,000 customer replies a month pays **$15** to Twilio even though Meta charges nothing for incoming messages.

## 360dialog's plans and the 7% marketing surcharge

| Plan | Monthly (EUR) | Monthly (USD) | Prepaid 6 months | Prepaid 12 months |
| --- | --- | --- | --- | --- |
| Regular | €49 | **$59** | €264 / $318 | €490 / $590 |
| Premium | €99 | **$119** | €564 / $678 | €1,089 / $1,309 |
| Scale | €500 | **$600** | Not available | Not available |

Premium adds a faster support SLA and 48-hour business verification; Scale adds up to 1,000 messages per second and a 30-day assessment. 360dialog's own documentation says sending marketing through the standard messages endpoint (Cloud API) instead of the dedicated **Marketing Messages API** adds a **7% surcharge** to Meta's standard rate; there is no markup on marketing sent through the Marketing Messages API. Messages sent through Meta Business Agent are billed by token consumption, not by 360dialog.

## Wati's plans and rate card

| Plan | Price (USD, billed quarterly) | Users included | Extra user | Limits |
| --- | --- | --- | --- | --- |
| Growth | **$64 a month** | 3 | No additional users | 15k broadcasts a month; 2,000 AI credits; 10k API calls |
| Pro | **$135 a month** | 5 | $39 per user a month | Unlimited broadcasts; 5,000 AI credits; 200k API calls |
| Business | **$315 a month** | 5 | $89 per user a month | 4k messages a minute; volume discounts; 20,000 AI credits; 20M API calls |

Add-ons: extra WhatsApp numbers **$29 a month each**; Shopify integration **$4.99 a month**. Wati's page shows quarterly-billing prices with a "Save up to 10%" annual option; the monthly-billing prices were not displayed in the version we read. Wati charges messaging at its own USD rate card, dated **1 October 2026**, for the Growth and Pro plans. Its **marketing** rate is **1.6× Meta's list rate in every country we matched**:

| Market | Wati Growth/Pro USD rate card (marketing column) | Meta USD list rate (marketing) | Wati vs Meta (our arithmetic) |
| --- | --- | --- | --- |
| United Kingdom | **$0.1016** | $0.0635 | **+60%** |
| Germany | $0.2184 | $0.1365 | +60% |
| Netherlands | $0.2555 | $0.1597 | +60% |
| France | $0.1374 | $0.0859 | +60% |
| Spain | $0.1131 | $0.0707 | +60% |
| Italy | $0.1272 | $0.0795 | +60% |
| United States | $0.0400 | $0.0250 | +60% |
| Brazil | $0.1000 | $0.0625 | +60% |
| India | $0.0189 | $0.0118 | +60% |
| Turkey | $0.0174 | $0.0109 | +60% |

The PDF's text extraction returned only one rate column per country (the marketing rate). We could not read Wati's utility, authentication or service columns, so the total cost of a mixed campaign on Wati cannot be built from the extracted text; check the PDF or the Wati dashboard. The PDF also says every business gets **1,000 free service messages a month** and conversations started from a Click-to-WhatsApp ad are free.

## Gupshup and Infobip

| Provider | What its own pricing page says | What it does not publish |
| --- | --- | --- |
| **Gupshup** | "Zero platform fee"; self-serve ₹0/month, pay only for what you send from a prepaid wallet plus 18% GST (India page); 10 agent seats, 5 chatbots, 5 AI agents, 5 automated campaigns included; AI messages: 1,000 free a month then ₹1.00 each | A self-serve USD per-message rate on the pricing page (its rate card is per country, in INR on the page we read). Third-party audits put the self-serve fee from about **$0.001 per message**; enterprise pricing is custom |
| **Infobip** | Pay-as-you-go per delivered message by country and type; no monthly plan fee listed on the WhatsApp pricing page; indicative rates from **€0.000909 to €0.190003** or **$0.001083 to $0.227221** per message, last updated **22 December 2026**; prices refreshed daily and "final pricing may vary by volume, contract and account" | A self-serve monthly subscription price for WhatsApp (custom plans via sales); per-country rates are in its downloadable CSV/JSON |

Infobip's downloadable CSV separates **marketing**, **mmlite** (Meta's Marketing Messages API), **utility**, **authentication**, **authenticationInternational** and **freeForm**. A third-party audit read on 27 December 2026 put Infobip's UK all-in rates at **$0.08818** for marketing, **$0.0802** for Marketing Messages API marketing and **$0.0298** for utility, authentication and free-form replies — against Meta's list rates of $0.0635 and $0.0220, a **39%** and **36%** premium.

## Worked example: a UK campaign of 19,000 outbound messages

Volumes: **10,000 marketing**, **5,000 utility**, **1,000 authentication**, **3,000 service replies** (so 2,000 service messages are billable after the first 1,000 free), all to UK numbers. Meta's fees: 10,000 × $0.0635 = **$635**; 5,000 × $0.0220 = **$110**; 1,000 × $0.0220 = **$22**; 2,000 × $0.0220 = **$44**; total **$811**.

| Route | Platform fee | Meta / message fees | Monthly total |
| --- | --- | --- | --- |
| **Meta Cloud API direct** | $0 | $811 | **$811** |
| **Twilio** | $0 | $811 + 19,000 × $0.005 = $95 | **$906** (plus $0.001 per failed message; inbound replies add $0.005 each) |
| **360dialog Regular, marketing via Cloud API** | $59 | $811 + 7% × $635 = $44.45 | **$914.45** |
| **360dialog Regular, marketing via Marketing Messages API** | $59 | $811 | **$870** |
| **360dialog Premium, marketing via MM API** | $119 | $811 | **$930** |
| **360dialog Scale, marketing via MM API** | $600 | $811 | **$1,411** |
| **Wati Growth** | $64 | Wati rate card: UK marketing alone $1,016 vs Meta's $635 (+$381); other categories not readable from the PDF | Plan $64 + Wati message charges; if the other categories were at Meta rates, $811 + $381 + $64 = **$1,256** |
| **Gupshup self-serve** | ₹0 | $811 + per-message fee (reported from about $0.001: 19,000 × $0.001 = $19) | **$830** at a $0.001 fee (third-party figure) |
| **Infobip (third-party read of its page, 27 Dec 2026)** | $0 | 10,000 × $0.08818 = $881.80; 5,000 × $0.0298 = $149; 1,000 × $0.0298 = $29.80; 2,000 × $0.0298 = $59.60 | **$1,120.20** |

The ordering is not fixed — it depends on the country and the message mix. In this UK example, direct Meta is cheapest at $811; Gupshup's reported $0.001 fee is close behind at $830; Twilio at $906 and 360dialog on the Marketing Messages API at $870 undercut 360dialog's own Cloud API route ($914.45) because of the 7% surcharge; Wati's 60% marketing premium makes it the most expensive of the routes whose numbers we could fully compute, with Infobip's all-in $1,120.20 in a similar range.

## Break-even: when does a monthly BSP fee beat Twilio's $0.005 per message?

| Plan fee | Messages at which the fee equals Twilio's $0.005 per message (our arithmetic) |
| --- | --- |
| 360dialog Regular $59 | **11,800 messages** (if every message is sent with no 7% surcharge, e.g. Marketing Messages API) |
| Wati Growth $64 | 12,800 messages |
| 360dialog Premium $119 | 23,800 messages |
| Wati Pro $135 | 27,000 messages |
| Wati Business $315 | 63,000 messages |
| 360dialog Scale $600 | 120,000 messages |

With the 7% Cloud API marketing surcharge, 360dialog Regular's saving over Twilio shrinks to pennies per message on UK marketing: $0.005 (Twilio) minus $0.00445 (7% × $0.0635) = $0.00055 per message, so the $59 fee needs about **106,000 UK marketing messages a month** to break even against Twilio. For India marketing ($0.0118), the 7% surcharge is $0.000826, leaving a saving of $0.00417 per message and a break-even of about **14,100 messages**. On the Marketing Messages API (no surcharge) the break-even is simply the $59 ÷ $0.005 = 11,800 messages in the first table.

## The Meta Business Agent cost, in numbers

| Measure | Figure |
| --- | --- |
| Rate | **$2.00 per 1 million tokens** (input and output; cache tokens not charged) |
| Tokens per message | Usually **20,000–25,000** |
| Cost per message | **$0.04–$0.05** (4–5¢) |
| 10,000 messages | **$400–$500** |
| Meta's comparison with a third-party AI agent in Brazil | AI agent ~9¢ per message plus 0.68¢ delivery = ~9–10¢; Meta Business Agent ~4–5¢; 10,000 messages ~$968 vs ~$400–$500 |
| Example interaction: simple inquiry (4 messages, ~80k tokens) | ~16–20¢ |
| Example interaction: complex (10 messages, ~250k tokens) | ~40–50¢ |

Meta Business Agent messages are charged even inside a free entry point window, and no volume tiers or free tier apply to them.

## Where the sources disagree or leave a gap

- **Free entry point window length**: Meta's pricing documentation says the window "may remain open for up to 7 days". Infobip's WhatsApp pricing page describes a separate **72-hour** Click-to-WhatsApp Ads window for free service messages. Meta is the primary source; check how your BSP implements it.
- **"Rest of Asia Pacific" marketing rate**: Meta's USD card effective 1 October 2026 lists **$0.0842**; some third-party tables still show **$0.0732**, from the earlier card. The October 2026 figure is used above.
- **Wati rate card**: the PDF for Growth/Pro returned only the marketing column in text extraction (all 1.6× Meta); utility, authentication and service rates could not be confirmed. Wati also displays quarterly-billing prices by default, so the monthly-billing price may differ.
- **Gupshup USD rate**: its pricing page was read in its India/INR version (₹0 platform fee, 18% GST); the "$0.001 per message" figure comes from third-party audits, not from Gupshup's page. Confirm in writing before committing.
- **Infobip country rates**: the page gives a global range and downloadable CSV; the UK examples above are a third-party read of its CSV (27 December 2026). Infobip says its rates are indicative and final pricing may vary by volume, contract and account.
- **Meta's own wording on categories**: the pricing page says "5 different message categories" including Meta Business Agent, while the "Charges for marketing, utility, authentication and service messages" section covers four; the rate card CSV has columns for marketing, utility, authentication, authentication-international, service and Meta Business Agent ($2/1M tokens).
- **January 2027 update**: Meta says USD rates decrease for India and Indonesia and Colombia's utility, authentication and service rates rise from 1 January 2027, but the exact new USD numbers are in the January 2027 cards rather than the main page text.
- **Taxes**: Meta's rates exclude taxes; Gupshup's India page adds 18% GST; other providers may add local tax.

## Sources (all checked 2026-12-28)

- Meta, [Pricing on the WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) — five categories (marketing, utility, authentication, service, Meta Business Agent), per-message billing since 1 July 2025, Meta Business Agent $2.00 per 1M tokens and 20k–25k tokens per message, 47 markets and 16 currencies, 1,000 free service messages per business phone number per month from 1 October 2026, free entry point window up to 7 days, no charge for user messages, pricing calendar, 1 January 2027 updates (India and Indonesia down, Colombia up); checked 2026-12-28.
- Meta, USD rate card effective 1 October 2026 (linked from the pricing page as "USD list rates"), all 47 markets — marketing, utility, authentication, authentication-international, service and Meta Business Agent columns; checked 2026-12-28.
- Twilio, [WhatsApp Messaging Pricing](https://www.twilio.com/en-us/whatsapp/pricing) — $0.005 per message handling fee inbound or outbound, $0.001 failed message processing fee, Meta template fees passed through, $0.015 link shortening/click tracking add-on (first 1,000 free), calling channel API $0.005 per minute in/out, pricing current as of September 2026; checked 2026-12-28.
- 360dialog, [Pricing (client documentation)](https://docs.360dialog.com/docs/get-started/pricing) — Regular €49/$59, Premium €99/$119, Scale €500/$600 per number a month; prepaid 6 and 12 months (Regular €264/$318, €490/$590; Premium €564/$678, €1,089/$1,309); 7% surcharge on marketing via the standard Cloud API endpoint; no markup through Marketing Messages API; service messages first 1,000 free per number; checked 2026-12-28.
- Wati, [Pricing](https://www.wati.io/pricing/) — Growth $64, Pro $135, Business $315 a month billed quarterly; users included 3/5/5; extra users $39/$89; extra number $29 a month; Shopify $4.99 a month; 7-day trial and no setup fee; checked 2026-12-28; and [Wati USD rate card, Growth/Pro, 1 October 2026](https://cdn.clare.ai/pricing/Wati-Pricing-Rate-Card-Growth-Plan-Pro-Plan-USD-W.pdf) — marketing rates by country (UK $0.1016, Germany $0.2184, US $0.0400, India $0.0189), 1,000 free service messages a month, CTWA conversations free; checked 2026-12-28.
- Gupshup, [Pricing](https://www.gupshup.ai/pricing) — zero platform fee, self-serve ₹0/month, prepaid wallet plus 18% GST, 10 agent seats, 5 chatbot flows, 5 AI agents, 1,000 free AI messages then ₹1.00, enterprise custom; checked 2026-12-28.
- Infobip, [WhatsApp Business Platform pricing](https://www.infobip.com/whatsapp-business/pricing) and [WhatsApp price list CSV](https://www.infobip.com/pricing/whatsapp.csv) — per-message pricing by country and type, no monthly fee listed, range €0.000909–€0.190003 / $0.001083–$0.227221 per message, last updated 22 December 2026, rate types marketing, mmlite, utility, authentication, authenticationInternational, freeForm; checked 2026-12-28. Country examples (UK $0.08818 marketing, $0.0298 utility) from xsquarehub's audit of Infobip's page (27 December 2026); checked 2026-12-28.

## Related guides

More messaging and API pricing comparisons: [SMS API pricing December 2026](/blog/sms-api-pricing-december-2026-twilio-vonage-sinch-telnyx-aws-sns/), [AI phone agents cost 2026](/blog/ai-phone-agents-cost-vapi-retell-bland-2026/), [AI support agents 2026](/blog/ai-support-agents-intercom-zendesk-tidio-2026/), [Push notification pricing December 2026](/blog/push-notification-pricing-december-2026-onesignal-pusher-beams-ably-novu-pubnub-firebase-cloud-messaging/), [Transactional email pricing December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [Email marketing pricing December 2026](/blog/email-marketing-pricing-december-2026-mailchimp-kit-beehiiv-mailerlite-brevo/) and [AI chatbot builders cost 2026](/blog/ai-chatbot-builders-cost-chatbase-botpress-voiceflow-2026/).
