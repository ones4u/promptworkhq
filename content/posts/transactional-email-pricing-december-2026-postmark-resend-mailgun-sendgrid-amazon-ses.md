---
title: "Transactional email pricing in December 2026: Postmark $15, Resend $20, Mailgun $15 and SendGrid $19.95 a month for 10,000 emails — Amazon SES undercuts them all at $1.60"
description: "At 10,000 transactional emails a month in December 2026, Postmark Basic costs $15, Mailgun Basic $15, SendGrid Essentials $19.95 and Resend Pro $20 — while Amazon SES Essentials bills $1.60 (or $1.00 on à la carte pricing). At 50,000 emails Resend is $20, SendGrid $19.95, Mailgun Foundation $35 and Postmark $55. Postmark has no annual plan and includes 45-day retention; Resend has no annual discounts, 3,000 free emails a month and $0.90 per 1,000 overage; Mailgun throws in a dedicated IP at Scale. Here are the plan tables, the 10k-to-1M comparison and the overage traps."
slug: transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses
date: 2026-12-20
tags: transactional email, SMTP, email API, Postmark, Resend, Mailgun, SendGrid, Amazon SES, SaaS pricing, December 2026
---

**Transactional email — password resets, receipts, order confirmations and alerts — is the cheapest infrastructure a micro-SaaS buys, and in December 2026 the gap between providers is wide.** At **10,000 emails a month**, Postmark Basic and Mailgun Basic both cost **$15**, SendGrid Essentials is **$19.95** and Resend Pro is **$20** — while **Amazon SES Essentials costs $1.60** (or **$1.00** on à la carte pricing). At **50,000 emails**, Resend Pro is **$20** and SendGrid Essentials is **$19.95**, against Mailgun Foundation at **$35** and Postmark Basic at **$55**.

The headline price is only half the story. Postmark includes **45 days of message retention**, a detailed feature table and inbound email on Pro; Resend bundles **3,000 free emails a month** (100 a day) and sells overage at **$0.90 per 1,000**; Mailgun includes a **dedicated IP at Scale** and charges extra IPs at $59 a month; SendGrid sells a **60-day trial only** (100 a day) with no permanent free plan; and Amazon SES has **no monthly plan at all**, just per-email rates plus a $105 or $500 monthly platform fee on its Pro and Enterprise plans.

All prices below were checked on **20 December 2026** on the vendors' own pricing pages — [postmarkapp.com/pricing](https://postmarkapp.com/pricing), [resend.com/pricing](https://resend.com/pricing), [mailgun.com/pricing](https://www.mailgun.com/pricing/), [Twilio's SendGrid Email API pricing page](https://www.twilio.com/en-us/products/email-api/pricing) (sendgrid.com/pricing now redirects to twilio.com/en-us/sendgrid) and [aws.amazon.com/ses/pricing](https://aws.amazon.com/ses/pricing/) — in US dollars, before tax. Where a price sits on a volume slider rather than in the page text, we say so and give a third-party reading from November–December 2026.

For the marketing side of email, see our guide to [email marketing pricing in December 2026](/blog/email-marketing-pricing-december-2026-mailchimp-kit-beehiiv-mailerlite-brevo/); for the rest of a small SaaS stack, see [VPS and cloud hosting](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [domain registrar and DNS pricing](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/) and [uptime and cron monitoring](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/).

## The price list at a glance

| Provider | Free tier | Entry paid plan | What 100,000 emails costs | Overage per 1,000 | Retention | Annual billing |
| --- | --- | --- | --- | --- | --- | --- |
| **Postmark** | 100 emails/mo forever | **Basic $15/mo** — 10,000 emails | **$115** (Basic 125k) | $1.80 Basic / $1.30 Pro / $1.20 Platform | 45 days (up to 365 as add-on) | No annual plans |
| **Resend** | **3,000 emails/mo** (100/day) | **Pro $20/mo** — 50,000 emails | **$35** (Pro 100k) | $0.90 | 30 days | No — monthly plans only |
| **Mailgun** | 3,000 emails/mo (100/day) | **Basic $15/mo** — 10,000 emails | **$90** (Scale 100k) | from $1.80 Basic / $1.30 Foundation / $1.10 Scale | 1 day / 5 days / 30 days | Monthly billing only |
| **SendGrid (Twilio)** | Trial: 100/day for 60 days | **Essentials $19.95/mo** — 50,000 emails | **$34.95** (Essentials 100k) | Not published ("may apply") | 3 days Essentials / 7 days Pro | No annual price shown |
| **Amazon SES** | None listed | **Essentials $0.16 per 1,000** | **$16** (Essentials; $10 à la carte) | Tiered per-email rates | Via VDM at $0.07/1,000 | Pay-as-you-go |

## Postmark: 45-day retention and the most expensive tier above 10,000

Postmark's pricing page starts every paid plan at **10,000 emails a month** with a volume slider, and there is no annual plan ("Not right now", the page says).

| Plan | Price at 10,000 emails | Extra emails per 1,000 | Domains | Users | Inbound email |
| --- | --- | --- | --- | --- | --- |
| **Basic** | **$15.00/mo** | $1.80 | 5 | Up to 4 | No |
| **Pro** | **$16.50/mo** | $1.30 | 10 | Up to 6 | Yes |
| **Platform** | **$18.00/mo** | $1.20 | Unlimited | Unlimited | Yes |

- **Free Developer plan:** 100 emails a month, no overage allowed, never expires.
- **Add-ons:** dedicated IPs start at **$50 a month per IP**, available to senders of 300,000+ emails a month on Pro or higher; custom activity retention starts at **$5 a month**; DMARC monitoring starts at **$14 a month per domain**.
- **Slider tiers** (third-party readings of Postmark's volume slider, 5 December 2026): 50,000 emails $55 Basic / $60.50 Pro / $66 Platform; 125,000 $115 / $126.50 / $138; 300,000 $245 / $269.50 / $294; 700,000 $455 / $500.50 / $546; 1.5 million $775 / $852.50 / $930. Above 300,000 the overage drops to $1.70 / $1.25 / $1.15.
- **No rollover:** unused emails do not carry into the next month. Overage is calculated at the end of the billing cycle and added to the next bill.

## Resend: the cheapest mainstream per-email price, monthly only

Resend's pricing page focuses on two headline points: **Pro $20 a month for 50,000 emails** and **Scale $90 a month for 100,000 emails**, with overage at **$0.90 per 1,000**.

| Plan | Price | Emails a month | Overage per 1,000 | Domains |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 3,000 (100/day) | not available | 3 |
| **Pro** | **$20** | 50,000 | $0.90 | 10 |
| **Pro** | **$35** | 100,000 | $0.90 | 10 |
| **Scale** | **$90** | 100,000 | $0.90 | 1,000 |
| Scale (slider, third-party reading) | $160 / $350 / $650 / $825 / $1,150 | 200k / 500k / 1M / 1.5M / 2.5M | $0.80 / $0.70 / $0.65 / $0.52 / $0.46 | 1,000 |

- **Overage is opt-in.** You turn on "Transactional Overages" in team settings; without it, sending stops at the monthly quota and you are offered an upgrade. Overages are billed in blocks of 1,000 emails.
- **Every recipient counts.** One email to three recipients counts as three against the quota.
- **Dedicated IPs** are a **$30 a month add-on on the Scale plan**, only for customers sending more than 3,000 emails a day. Extra domains are **$20 a month** (adds 100 domains); SSO is **$150 a month** on Scale; extra inboxes cost $1 each a month (3 included).
- **No annual discounts:** Resend's FAQ states "we only provide monthly plans". Registered nonprofits can apply for 50% off paid plans.
- **Stacking overage can beat the next tier:** at 300,000 emails, Pro 100k ($35) plus 200,000 overage at $0.90 ($180) totals **$215**, cheaper than Scale 500k at $350; at 200,000 it is $35 + $90 = **$125**, again cheaper than Scale 500k.

## Mailgun: three tiers, a dedicated IP at Scale and validation top-ups

Mailgun's pricing page runs a slider (50,000 emails/month shows Foundation) and four plans.

| Plan | Price | Emails included | Overage per 1,000 | Log retention | Domains |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | 3,000/mo (100/day) | — | 1 day | 1 |
| **Basic** | **$15/mo** | 10,000 | from $1.80 | 1 day | 1 |
| **Foundation** | **$35/mo** (free for 1st month) | 50,000 | from $1.30 | 5 days | 1,000 |
| **Scale** | **$90/mo** (free for 1st month) | 100,000 | from $1.10 | 30 days | 1,000 |

- **Dedicated IPs:** one is included on Scale (the FAQ also mentions "Foundation 100k, Growth and Scale"); extra IPs are **$59 per IP per month**.
- **Validations** are priced separately: from **$1.20 per 100** on lower plans and **$0.80 per 100** on Scale, which includes 5,000 validations.
- **Higher slider tiers** (third-party readings, November–December 2026): Scale 250k $215, 500k $400, 750k $550, 1M $700, 2.5M $1,250; overage falls to $0.90 / $0.75 / $0.60 / $0.50 / $0.40.
- **Billing:** monthly, in arrears — plan cost and extras are billed at the start of each month for the previous month. There is no annual plan. Users are unlimited from Foundation upwards.

## SendGrid: now sold on Twilio.com, with a 60-day trial and no permanent free plan

SendGrid's old pricing URL now redirects to Twilio, and the pricing page says "We moved in together on Twilio.com!" The plans are **Free Trial**, **Essentials**, **Pro** and **Premier**.

| Plan | Starting price | Volume range on the slider | Included |
| --- | --- | --- | --- |
| **Free Trial** | $0 for 60 days | 100 emails/day | No credit card required; no permanent free plan |
| **Essentials** | **$19.95/mo** | 50,000–100,000 emails/mo | 1 teammate, 3 days activity history, 2 event webhooks, no dedicated IP |
| **Pro** | **$89.95/mo** | 100,000–2,500,000 emails/mo | 1 dedicated IP, 1,000 teammates, 2,500 validations, 7 days history |
| **Premier** | Custom | 5,000,000+ | 5,000 validations, custom |

- **Tier prices at the slider steps** (third-party reading, 5 December 2026): Essentials 50,000 **$19.95**, 100,000 **$34.95**; Pro 100,000 **$89.95**, 300,000 **$249**, 700,000 **$499**, 1.5 million **$799**, 2.5 million **$1,099**.
- **Overage is not published.** SendGrid's FAQ (expanded on the page, 20 December 2026) says: "Send past what your plan includes and overage charges may apply on top of your monthly rate. If you're regularly pushing your limit, upgrading to the next tier usually beats paying overages." Essentials stops at 100,000 emails, so a 200,000-email sender has to buy Pro at 300,000 emails ($249) rather than pay overage.
- **No annual price is shown**, and there is no option to buy a smaller plan than 50,000 emails.

## Amazon SES: the cheapest per email, with platform fees on Pro and Enterprise

Amazon SES has no monthly subscription in the style of the others. It offers three pricing plans (Essentials, Pro, Enterprise) plus à la carte pricing, with tiered rates applied marginally — each rate applies only to emails inside that tier.

| Plan | 0–10M emails/mo | 10–100M emails/mo | Over 100M emails/mo | Fixed monthly fee |
| --- | --- | --- | --- | --- |
| **Essentials** | **$0.16 per 1,000** | $0.14 per 1,000 | $0.11 per 1,000 | None |
| **Pro** | $0.22 per 1,000 | $0.17 per 1,000 | $0.12 per 1,000 | **$105 per account per region per month** |
| **Enterprise** | $0.23 per 1,000 | $0.18 per 1,000 | $0.13 per 1,000 | **$500 per account per region per month** |
| **À la carte** | **$0.10 per 1,000** | $0.10 per 1,000 | $0.10 per 1,000 | None |

- **Extras on à la carte:** attachment data **$0.12 per GB**; dedicated IPs (standard) **$24.95 per IP per month**; managed dedicated IPs **$15 per account per month plus $0.08 per 1,000 emails** (0–10M, falling to $0.04 and $0.02 at higher volumes); Global Endpoints **+$0.03 per 1,000**; email validation **$0.01 each**; inbound email **$0.10 per 1,000**.
- **Default plan change:** new SES accounts and account-region combinations with no metered SES activity since **1 June 2025** start on the **Essentials** plan from **21 July 2026**, and you can switch to à la carte at any time.
- **No free tier is listed on the pricing page** — unlike the other four, SES is purely pay-as-you-go.
- **AWS's own worked example:** 250,000 emails of 32 KB a month on Essentials costs 250 × $0.16 = $40.00 plus $0.96 of attachment data = **$40.96**; on Pro, 2 million emails costs $440 + $7.68 + the $105 fee = **$552.68**.

## What each volume actually costs

Cheapest published combination for each volume (monthly billing, US dollars, before tax). Where a figure is from a third-party reading of a volume slider, it is marked †.

| Emails a month | Postmark | Resend | Mailgun | SendGrid | Amazon SES (Essentials) |
| --- | --- | --- | --- | --- | --- |
| **10,000** | **$15** (Basic) | $20 (Pro 50k) | **$15** (Basic) | $19.95 (Essentials 50k) | **$1.60** ($1.00 à la carte) |
| **50,000** | $55 (Basic 50k)† | **$20** (Pro 50k) | $35 (Foundation) | **$19.95** (Essentials 50k) | **$8.00** ($5.00) |
| **100,000** | $115 (Basic 125k)† | **$35** (Pro 100k) | $90 (Scale 100k) | **$34.95** (Essentials 100k)† | **$16.00** ($10.00) |
| **300,000** | $245 (Basic 300k)† | **$215** (Pro 100k + 200k overage) | $215 (Scale 250k)† | $249 (Pro 300k)† | **$48.00** ($30.00) |
| **1,000,000** | $775 (Basic 1.5M)† | **$650** (Scale 1M)† | $700 (Scale 1M)† | $799 (Pro 1.5M)† | **$160** ($100) |

Three patterns stand out:

- **SES is 5–10× cheaper on pure sending at every volume**, but you pay for it in configuration (verified identities, attachment data charges, and the $105 or $500 plan fees if you want Pro or Enterprise features).
- **Resend is the cheapest of the self-serve SaaS plans at 50,000 and 100,000 emails**, and its overage lets a Pro plan stay competitive at 300,000 ($215, against $249 at SendGrid and $245 at Postmark).
- **Postmark becomes the most expensive above 10,000** — $55 at 50,000 against $19.95–$35 elsewhere — and the premium buys 45-day retention and inbound email rather than a lower unit price.

## Worked example: a micro-SaaS sending 40,000 emails a month

Say a small app sends 40,000 password resets, receipts and alerts a month (around 1,300 a day, with a peak of 5,000 a day):

| Provider | Cheapest plan that covers 40,000 | Monthly | Notes |
| --- | --- | --- | --- |
| Amazon SES | Essentials | **$6.40** | Plus $0.12/GB attachment data; no free tier |
| SendGrid | Essentials 50k | **$19.95** | 3 days activity history, 1 teammate |
| Resend | Pro 50k | **$20.00** | 30 days retention, 10 domains, 5 webhook endpoints |
| Mailgun | Foundation 50k | **$35.00** | 5 days logs, 1,000 domains, free first month |
| Postmark | Basic 50k | **$55.00** | 45 days retention, up to 4 users, 5 domains |

At **20,000 emails**, the arithmetic changes: Postmark Basic 10k ($15) plus 10,000 extra at $1.80 = **$33**, Mailgun Basic ($15) plus 10,000 extra at $1.80 = **$33**, Resend Pro 50k = **$20**, SendGrid Essentials 50k = **$19.95**, SES = **$3.20**.

## Traps to check before you pay

- **"Free plan" means different things.** Resend (3,000/mo, 100/day), Mailgun (3,000/mo, 100/day) and Postmark (100/mo) have permanent free tiers. SendGrid's is a 60-day trial only, and SES has none listed.
- **No annual discounts at any of the four SaaS providers.** Postmark explicitly says it has no annual plans, Resend says it only offers monthly plans, Mailgun bills monthly in arrears, and SendGrid shows no annual price.
- **Overage rules differ.** Postmark, Mailgun and SendGrid bill extra emails after the cycle; Resend stops sending at the quota unless you opt into pay-as-you-go; SendGrid does not publish its overage rate and Essentials stops at 100,000 emails.
- **Per-recipient vs per-email billing.** Resend counts every recipient of an API send; SES charges per recipient too. A newsletter sent through the transactional API can quietly eat the quota.
- **Retention is a paid feature.** Postmark keeps 45 days by default (extendable to 365 days from $5 a month), Resend 30 days, Mailgun 1/5/30 days by plan, SendGrid 3/7 days and SES only if you pay for Virtual Deliverability Manager ($0.07 per 1,000).
- **Dedicated IPs have thresholds.** Postmark: from $50/IP/month, only at 300,000+ emails on Pro or higher. Resend: $30/month on Scale, only above 3,000 emails a day. Mailgun: included at Scale, $59/IP/month after that. SendGrid: included on Pro and Premier. SES: $24.95/IP/month à la carte or $15/month managed plus per-email fees.
- **Mailgun and SendGrid include validation credits** (Scale: 5,000 on Mailgun; Pro: 2,500 on SendGrid). Price validations separately if you clean lists in bulk.
- **Watch where SendGrid lives now.** sendgrid.com/pricing redirects to twilio.com/en-us/sendgrid, and the actual plans sit at twilio.com/en-us/products/email-api/pricing — older bookmarks and comparison articles may quote stale prices.
- **SES attachment data is metered.** At $0.12 per GB, 40,000 emails with a 50 KB attachment adds about $0.24 a month; at millions of emails with larger attachments it becomes a real line item.

## Sources

- Postmark, [Pricing](https://postmarkapp.com/pricing) — Free $0 (100 emails/month, no overages), Basic $15, Pro $16.50, Platform $18 at 10,000 emails/month; extra emails $1.80 / $1.30 / $1.20 per 1,000; 45-day retention; up to 4 / 6 / unlimited users; 5 / 10 / unlimited domains; dedicated IPs from $50/IP/month at 300,000+ emails on Pro or higher; custom retention from $5/month; DMARC monitoring from $14/month per domain; no annual plans; no rollover; checked 20 December 2026.
- Resend, [Pricing](https://resend.com/pricing) — Free $0 (3,000 emails/month, 100/day, 3 domains); Pro $20 (50,000) and $35 (100,000); Scale $90 (100,000); overage $0.90 per 1,000; dedicated IPs $30/month on Scale above 3,000 emails/day; extra domains $20/month (100 more); SSO $150/month; inboxes $1/month each after 3; automations $0.0015/run; 30-day retention; monthly plans only; nonprofits 50% off; overage opt-in via "Transactional Overages"; each recipient counts; checked 20 December 2026.
- Mailgun, [Pricing](https://www.mailgun.com/pricing/) — Free (3,000 emails/month included, 100/day, 1 domain, 1-day logs); Basic $15 (10,000; overage from $1.80/1,000); Foundation $35 (50,000; free first month; overage from $1.30/1,000; 1,000 domains; 5-day logs); Scale $90 (100,000; free first month; overage from $1.10/1,000; 5,000 validations; dedicated IP pools; SSO; 30-day logs); validations from $1.20/100 and $0.80/100 on Scale; extra dedicated IPs $59/IP/month; users unlimited from Foundation; monthly billing in arrears; checked 20 December 2026.
- Twilio SendGrid, [Email API pricing](https://www.twilio.com/en-us/products/email-api/pricing) (sendgrid.com/en-us/pricing redirects to twilio.com/en-us/sendgrid) — Free Trial $0 for 60 days (100 emails/day, no credit card); Essentials starting $19.95/month (50,000–100,000 emails; 1 teammate; 3 days activity history; 2 event webhooks); Pro starting at $89.95/month (100,000–2,500,000 emails; 1 dedicated IP; 1,000 teammates; 2,500 validations; 7 days history); Premier custom; FAQ: overage charges may apply and upgrading usually beats overages; checked 20 December 2026.
- Amazon Web Services, [Amazon SES pricing](https://aws.amazon.com/ses/pricing/) — Essentials $0.16 / $0.14 / $0.11 per 1,000; Pro $0.22 / $0.17 / $0.12 plus $105 per account per region per month; Enterprise $0.23 / $0.18 / $0.13 plus $500; à la carte $0.10/1,000; attachment data $0.12/GB; dedicated IPs standard $24.95/IP/month; managed $15/account/month plus $0.08 / $0.04 / $0.02 per 1,000; Global Endpoints +$0.03/1,000; validation $0.01; inbound $0.10/1,000; new accounts with no SES activity since 1 June 2025 default to Essentials from 21 July 2026; worked examples; checked 20 December 2026.
- AskGPU, [SendGrid pricing vs Mailgun, Postmark, SES and Resend](https://askgpu.com/transactional-email-pricing-sendgrid-mailgun-ses/) (published 5 December 2026) — third-party reading of SendGrid's slider (Essentials 50k $19.95, 100k $34.95; Pro 100k $89.95, 300k $249, 700k $499, 1.5M $799, 2.5M $1,099), Postmark slider tiers, Resend tiers and SES comparison table; checked 20 December 2026.
- Volanea, [Resend pricing vs Mailgun, Postmark, SendGrid & SES](https://www.volanea.com/compare/email-api-pricing-compared) (10 November 2026) — third-party compile of slider tiers for Resend, Mailgun, Postmark and SendGrid, including Mailgun Scale 250k $215, 500k $400, 750k $550, 1M $700 and overage rates; checked 20 December 2026.
