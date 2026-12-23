---
title: "SMS API pricing in December 2026: Telnyx from $0.004, AWS from $0.00645, Sinch $0.0078, Twilio $0.0083 and Vonage $0.0086 per US text — plus the carrier fees and 10DLC fees that decide the real bill"
description: "US outbound SMS list prices in December 2026 run from $0.004 a part at Telnyx ($0.0055 toll-free, $0.007 short code) to $0.0086 at Vonage, with Sinch at $0.0078, Twilio at $0.0083 and AWS at about $0.00645. Every US long-code message also carries a carrier fee of $0.0025 to $0.005, so the all-in cost of a US text lands between about $0.0075 and $0.0136. Add 10DLC brand and campaign fees ($4.50 brand, $15 review, $1.50 to $10 a month), number rental ($1 to $1.28 a month), and much higher rates abroad — Twilio charges $0.056 to the UK and $0.112 to Germany per segment. Here are the rates, carrier fees, worked monthly bills and the registration costs."
slug: sms-api-pricing-december-2026-twilio-vonage-sinch-telnyx-aws-sns
date: 2026-12-23
tags: SMS API, Twilio, Vonage, Sinch, Telnyx, AWS SNS, 10DLC, messaging pricing, December 2026
---

**A US text message through an SMS API costs between $0.004 and $0.0086 in the provider's list price — but that is not what you pay.** US carriers add a **per-message carrier fee of $0.0035 to $0.005** on outbound long-code traffic, and every business sending from a US local number must register a **10DLC brand and campaign** with The Campaign Registry. The all-in cost of one outbound US text in December 2026 is therefore roughly **$0.0075 at Telnyx to $0.0136 at Vonage** (plus registration), before you send a single message abroad.

The headline list prices checked on 23 December 2026 are: **Telnyx $0.004** per part (10DLC), **AWS about $0.00645**, **Sinch $0.0078**, **Twilio $0.0083** and **Vonage $0.0086**. Every provider puts its own carrier fee table and registration schedule on top, and they are not identical. For a small SaaS sending 10,000 US texts a month the message fee is about **$40 (Telnyx) to $86 (Vonage)**, and carrier fees add another **$38 to $50**.

This guide compares the five providers on the numbers that make up the bill: message rate, carrier fee, inbound, MMS, number rental, 10DLC registration, volume tiers and international rates.

## US outbound SMS list prices

Per segment or message part, US long code (10DLC), standard pay-as-you-go.

| Provider | Outbound SMS | Inbound SMS | Outbound MMS | Carrier fee (outbound) | Number (monthly) |
| --- | --- | --- | --- | --- | --- |
| **Telnyx** | **$0.004** + carrier fee at cost | $0.004 + carrier fee | $0.015 + carrier fee | AT&T $0.0035, T-Mobile $0.0045, Verizon $0.005, US Cellular $0.005 | $1.00 + $0.10 for SMS/MMS = $1.10 |
| **AWS End User Messaging / SNS** | **about $0.00645** + carrier fees | Varies by destination | $0.02 + $0.01 carrier fee | Passed through at cost; varies by sender type | 10DLC $1.00; toll-free $2.00 |
| **Sinch** | **$0.0078** (10DLC and toll-free); short code $0.009 | $0.0078 | $0.02 (10DLC) / $0.018 (toll-free) | "Carrier fees apply" — not printed on the pricing page | 10DLC $1.00 + $1.00 setup; toll-free $2.00 + $2.00 setup |
| **Twilio** | **$0.0083** (long code, toll-free, short code) | $0.0083 | $0.022 | AT&T $0.0035, T-Mobile $0.0045, Verizon $0.005, US Cellular $0.005, others $0.0042 | Long code $1.15 (leased) or $0.50 (bring your own); toll-free $2.15 |
| **Vonage** | **$0.0086** (US virtual number) | $0.00691 | — | $0.0025 to $0.0050 by carrier (AT&T $0.0035, T-Mobile $0.0045, Verizon $0.005) | $1.28 + $1.09 one-time setup |

Telnyx also publishes $0.0055 for toll-free and $0.007 for short code; Twilio's short code is $0.0083 per segment plus a short-code lease; Sinch's short code is $0.009. Twilio adds a **$0.001 failed-message processing fee** for messages that end in a "Failed" status.

## What one US text really costs: list price plus carrier fee

| Provider | List price | Carrier fee band | All-in per outbound text | Blended estimate used below |
| --- | --- | --- | --- | --- |
| Telnyx | $0.0040 | $0.0035–$0.0050 (at cost) | **$0.0075–$0.0090** | $0.0078 (Telnyx's own $0.0038 blended example) |
| AWS | $0.00645 | Passed through at cost | from about **$0.0065** plus carrier | not modelled |
| Sinch | $0.0078 | Not printed; carriers charge the same $0.0035–$0.0050 band | about **$0.0113–$0.0128** | $0.0120 |
| Twilio | $0.0083 | $0.0035–$0.0050 | **$0.0118–$0.0133** | $0.0125 |
| Vonage | $0.0086 | $0.0025–$0.0050 | **$0.0111–$0.0136** | $0.0128 |

The carrier fee is charged on **each billable segment**, not each message you write. A 190-character text with an emoji is two segments and pays the fee twice. On Twilio, the combination of list price and carrier fee makes Verizon the most expensive US carrier and AT&T the cheapest; the carrier mix of your audience matters as much as the vendor.

## Worked monthly bill: 1,000, 10,000 and 100,000 US outbound texts

Assumes single-part messages, one long-code number, the blended carrier fee above, and excludes 10DLC registration (shown in the next table).

| Volume per month | Twilio | Vonage | Sinch | Telnyx | AWS (excl. carrier fee) |
| --- | --- | --- | --- | --- | --- |
| 1,000 texts | $8.30 + $4.20 + $1.15 = **$13.65** | $8.60 + $4.20 + $1.28 = **$14.08** | $7.80 + $4.20 + $1.00 = **$13.00** | $4.00 + $3.80 + $1.10 = **$8.90** | $6.45 + $1.00 = **$7.45** |
| 10,000 texts | $83 + $42 + $1.15 = **$126.15** | $86 + $42 + $1.28 = **$129.28** | $78 + $42 + $1.00 = **$121.00** | $40 + $38 + $1.10 = **$79.10** | $64.50 + $1.00 = **$65.50** |
| 100,000 texts | $830 + $420 + $1.15 = **$1,251.15** | $860 + $420 + $1.28 = **$1,281.28** | $780 + $420 + $1.00 = **$1,201.00** | $400 + $380 + $1.10 = **$781.10** | $645 + $1.00 = **$646.00** |

Vonage adds a one-time $1.09 number setup and Sinch a $1.00 setup fee in the first month. At 100,000 texts a month, a 0.43-cent difference in the per-message base rate is worth about $430 a month — more than the fixed number fees combined.

## Volume tiers

| Provider | Tier structure |
| --- | --- |
| Telnyx | Automatic discount above 100M parts a month: next 150M $0.0020, next 250M $0.0015, next 500M $0.0010, next 1B $0.0005; inbound SMS follows the same steps. MMS: $0.0135, $0.0110, $0.0100, $0.0090 |
| Twilio | Pay-as-you-go with "discounts as you scale"; the US SMS page prints no volume tiers, and says volume pricing can apply to the Twilio fee but not to the carrier fee |
| Sinch | Pay-as-you-go per-message rates; no public volume ladder printed on the US pricing page |
| Vonage | Usage-based; custom pricing via sales for volume |
| AWS | Tiered per-destination pricing through AWS End User Messaging; check the console/price tool for the current US rate |

## 10DLC registration: what it adds before you send

US carriers require a registered brand and campaign for application-to-person messaging from 10-digit long codes. The fees are set by The Campaign Registry and the carriers and passed through by the providers.

| Fee | Amount | Notes |
| --- | --- | --- |
| Brand registration (sole proprietor or low-volume standard) | **$4.50** one-time | $4.00 for a sole-proprietor brand on some provider schedules |
| Standard brand registration including secondary vetting | **$46.00** one-time | $4.50 brand registration plus $41.50 standard vetting |
| Standard vetting (if bought separately) | $41.50 per request | Sets the brand's trust score |
| Campaign vetting / review | **$15.00** per submission | Charged again on resubmission |
| Campaign fee — sole proprietor | **$2.00 / month** | One campaign per brand |
| Campaign fee — low-volume mixed | **$1.50 / month** | Up to about 2,000 segments a day to T-Mobile |
| Campaign fee — standard | **$10.00 / month** | Higher throughput, up to 5 campaigns per brand |
| Campaign fee — charity / emergency | $3.00 / $5.00 a month | Special use cases |
| T-Mobile campaign activation | $50 one-time | Postponed "until further notice" on AWS's price page |
| Extra AWS company fees | $4.50 company registration; $12.50 authentication plus verification email; $41.50 company vetting | Listed on AWS End User Messaging pricing |

A small brand's first payment therefore includes the **$4.50 brand fee, $15 campaign review and three months of campaign fees up front** (Telnyx collects three months up front), which is why Telnyx's worked example for a brand sending 2,000 texts a month starts at **$65.60–$68.60** and settles to about **$26–$29 a month** from month four.

## Inbound, MMS and number costs

| Item | Twilio | Vonage | Sinch | Telnyx |
| --- | --- | --- | --- | --- |
| Inbound SMS | $0.0083 + carrier fee | $0.00691 + carrier fee | $0.0078 | $0.004 + carrier fee |
| Outbound MMS | $0.022 (long code) | — | $0.02 (10DLC) | $0.015 |
| Inbound MMS | $0.0165 (long code) | — | $0.02 (10DLC) | $0.005 |
| Long-code rental | $1.15 / month | $1.28 / month + $1.09 setup | $1.00 / month + $1.00 setup | $1.10 / month (incl. SMS/MMS) |
| Toll-free rental | $2.15 / month | — | $2.00 / month + $2.00 setup | from $1.00 / month + $0.10 |
| Short code | Lease available | — | $500 random / $1,000 vanity per month + $1 setup | $1,000 / month ($1,500 vanity) |

Inbound matters more than it looks for two-factor authentication and replies: Twilio and Vonage both charge less to receive a US text than to send one, while Sinch and Telnyx charge the same rate in both directions.

## International rates: the US is the cheap market

Twilio's country rate cards, in US dollars per outbound segment (current as of November 2026), show how quickly the price rises outside North America.

| Destination | Outbound SMS per segment | Inbound SMS | Multiple of the US rate | Local number (monthly) |
| --- | --- | --- | --- | --- |
| United States | $0.0083 | $0.0083 | 1.0× | Long code $1.15 |
| Canada | $0.0083 | — | 1.0× | — |
| Australia | $0.0515 | $0.0075 | 6.2× | — |
| United Kingdom | **$0.056** (short code $0.0524) | $0.0075 | 6.7× | Mobile $2.50; clean local $1.15; short code $1,667 |
| India | $0.0832 | — | 10.0× | — |
| Germany | **$0.112** | $0.0075 | 13.5× | — |

An independent UK comparison published in July 2026 put UK outbound rates at roughly $0.036 (MessageBird), $0.037 (Plivo), $0.044 (Sinch), $0.05 (AWS SNS), $0.055 (Telnyx) and $0.056 (Twilio) per message — a reminder that the US ranking does not carry over to other countries, and that the rate card for your main destination needs its own check.

## How billing units turn a cheap rate into a big bill

- **Segments, not messages.** A single GSM-7 text holds **160 characters**; once it splits, each part holds **153 characters** and is billed separately. One emoji, a curly apostrophe or a non-Latin character switches the message to UCS-2: **70 characters** for a single part, **67** per part after that. A 190-character follow-up with an emoji becomes three UCS-2 segments.
- **Carrier fees on every segment.** The $0.0035–$0.005 carrier fee is charged per segment too, so a long message costs double on both halves of the bill.
- **Alphanumeric sender IDs are one-way.** Outside North America Twilio offers an alphanumeric sender ID at no monthly rental, but recipients cannot reply — wrong for conversational 2FA.
- **Retries and failed messages.** Twilio charges $0.001 for a message that ends in "Failed", and SMS Protect monitoring on AWS adds $0.01 per message.
- **Number and setup fees.** Small, but they show up in month one: Vonage's $1.09 setup, Sinch's $1.00 setup, Telnyx's $0.10 SMS add-on.

## Sources

- Twilio, [SMS pricing in the United States](https://www.twilio.com/en-us/sms/pricing/us) (pricing current as of November 2026) — outbound SMS $0.0083 long code, toll-free and short code; inbound $0.0083; MMS $0.022 outbound / $0.0165 inbound; carrier fees by carrier ($0.0035–$0.005); number pricing $1.15 leased / $0.50 bring your own; $0.001 failed-message fee; checked 23 December 2026.
- Twilio, [SMS pricing in the United Kingdom](https://www.twilio.com/en-us/sms/pricing/gb) (current as of November 2026) — UK outbound $0.056 mobile number or alphanumeric sender ID, $0.0524 short code; inbound $0.0075; clean local $1.15, mobile $2.50, short code $1,667; checked 23 December 2026.
- Twilio Help Center, [Pricing and fees for A2P 10DLC service](https://help.twilio.com/articles/1260803965530-A2P-10DLC-Campaign-Registration-Guide) — brand registration $4.50, standard brand $46 including $41.50 vetting, $15 campaign vetting, monthly campaign fees $2 sole proprietor / $1.50 low-volume / $10 standard / $3 charity / $5 emergency; checked 23 December 2026.
- Vonage, [SMS pricing](https://www.vonage.com/communications-apis/sms/pricing/) and [API pricing](https://www.vonage.com/communications-apis/pricing/) — US virtual number SMS from $0.00860 per message; checked 23 December 2026. Inbound $0.00691, carrier fees $0.0025–$0.0050 and $1.28 + $1.09 number costs as tracked by [TextStack](https://textstackhq.com/pricing/vonage) (last checked 23 December 2026) and QuartzSpire's vendor-page comparison (6 December 2026).
- Sinch, [Pricing SMS](https://sinch.com/pricing/sms/) — US 10DLC and toll-free $0.0078, short code $0.009, MMS $0.02 / $0.018, 10DLC number $1.00 + $1.00 setup, toll-free $2.00 + $2.00 setup, short code $500 / $1,000 a month, "carrier fees apply"; checked 23 December 2026.
- Telnyx, [SMS API pricing](https://telnyx.com/pricing/messaging), [Numbers pricing](https://telnyx.com/pricing/numbers) and [10DLC registration pricing](https://telnyx.com/pricing/ten-dlc) — $0.004 per part US long code, $0.0055 toll-free, $0.007 short code, carrier fees passed through at cost ($0.0038 blended in Telnyx's example), volume tiers, MMS $0.015, number $1.00 + $0.10, brand $4.50, campaign $10 / $1.50 a month, vetting $41.50, campaign review $15; checked 23 December 2026.
- Amazon Web Services, [Amazon SNS pricing](https://aws.amazon.com/sns/pricing/), [AWS End User Messaging pricing](https://aws.amazon.com/end-user-messaging/pricing/) and [Amazon SNS SMS pricing](https://aws.amazon.com/sns/sms-pricing/) — per-destination SMS pricing; 10DLC number $1.00 a month, toll-free $2.00 a month, company registration $4.50, authentication plus verification email $12.50, company vetting $41.50, campaign $10 regular / $2 low-volume a month, $50 T-Mobile campaign activation postponed; US SMS at about $0.00645 per part + carrier fees (AWS's SMS table requires JavaScript; the $0.00645 figure is from the published SNS rate cited in Serverless Framework's guide and APIbenchmarks' June 2026 check); checked 23 December 2026.
- Serverless Framework, [The Ultimate Guide to Amazon SNS](https://www.serverless.com/guides/amazon-sns) (updated March 2026) — US SMS $0.00645 per message and other destination examples; checked 23 December 2026.
- [United Kingdom SMS API pricing comparison](https://yoonkyu-lee.github.io/sms-api-pricing/sms-api-pricing-gb.html) (15 July 2026) — independent UK outbound comparison covering MessageBird, Plivo, Sinch, AWS SNS, Telnyx and Twilio; checked 23 December 2026.

For the rest of the messaging stack, see our guides to [transactional email pricing](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [email marketing pricing](/blog/email-marketing-pricing-december-2026-mailchimp-kit-beehiiv-mailerlite-brevo/), [email verification pricing](/blog/email-verification-pricing-december-2026-zerobounce-emailable-millionverifier-kickbox-bouncer/), [authentication pricing](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/) and [business phone system pricing](/blog/business-phone-system-pricing-december-2026-quo-ringcentral-dialpad-aircall-zoom-google-voice/).
