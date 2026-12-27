---
title: "In-app subscription platform pricing in December 2026: RevenueCat free to $2,500 then 1%, Adapty free to $5,000, Qonversion 0.8% over $7,000, Apphud free to $10,000 — and Superwall bills only on its paywalls"
description: "Revenue-based pricing has become the standard for in-app subscription infrastructure. In December 2026 RevenueCat is free up to $2,500 of monthly tracked revenue (MTR) and then takes 1% of all of it; Adapty is free under $5,000 and then charges 1% of the month's full tracked revenue, continuing even if revenue later drops below the threshold; Qonversion charges 0.8% once MTR passes $7,000; Apphud is free up to $10,000, then Pro 0.99% (minimum $49 a month) or Expert 1.19% (minimum $59); and Superwall's subscription infrastructure is free at any scale while its paywall product charges 1% of paywall-attributed revenue above $10,000. Worked bills from $2,000 to $100,000, the Apple and Google Play cuts underneath them, and the small print. Checked 27 December 2026."
slug: in-app-subscription-platform-pricing-december-2026-revenuecat-adapty-superwall-qonversion-apphud-monthly-tracked-revenue
date: 2026-12-27
tags: in-app subscriptions, RevenueCat, Adapty, Superwall, Qonversion, Apphud, mobile app pricing, monthly tracked revenue, Apple App Store, Google Play, December 2026
---

**Every major in-app subscription platform now prices on a share of revenue, not on seats or feature tiers — and the thresholds do more work than the percentages.** In December 2026: **RevenueCat** is free up to **$2,500** of monthly tracked revenue (MTR) and then takes **1%** of the whole amount; **Adapty** is free while revenue is under **$5,000** a month and then charges **1%** of that month's full tracked revenue (and keeps billing if you later fall below $5,000); **Qonversion** charges **0.8%** once MTR passes **$7,000**; **Apphud** is free up to **$10,000** MTR, then **0.99%** with a **$49** monthly minimum (Pro) or **1.19%** with a **$59** minimum (Expert); and **Superwall** gives its subscription infrastructure away at any scale and charges **1%** only on revenue that passes through its paywalls, free up to **$10,000** of monthly attributed revenue (MAR).

Because the fee is a percentage of revenue measured **before the store's cut**, the platform bill is only one of three slices. Under it sit Apple's or Google Play's commission and your own payment costs; in the UK, EEA and US, Google Play's new fee structure since **30 June 2026** separates a **10% service fee** from a **5% billing fee** for subscriptions.

Prices below were read from each vendor's own pages on **27 December 2026** (checked 2026-12-27). All amounts are in US dollars and exclude tax. Break-even figures and worked bills are our own arithmetic.

## Five platforms, one metric: what each charges

| Platform | Free until | Above that | What is counted | Small print |
| --- | --- | --- | --- | --- |
| **RevenueCat** | **$2,500** MTR a month | **1% of MTR** — $25 at $2,500, $100 at $10,000 | Monthly tracked revenue: paid subscriptions, renewals and one-time purchases, in USD, before the platform cut | No charge in months under $2,500; all features included on the single Pro plan; credit card optional at sign-up but some features are restricted after $2,500 without one; Enterprise custom |
| **Adapty** | **$5,000** a month (rolling 30 days) | **1% of that month's full tracked revenue** | All revenue tracked by Adapty in a billing month, before the store cut | Billing starts once you cross $5,000 over the last 30 days and continues each month even if revenue later falls below $5,000; a "Builder only" plan (paywall builder, A/B tests, analytics on your own purchase stack) is 1% of flow revenue and is set up with sales; Enterprise custom |
| **Qonversion** | **$7,000** MTR a month | **0.8% of total tracked revenue** — $64 at $8,000, $400 at $50,000 | Monthly tracked revenue through the Qonversion SDK: subscriptions, renewals, one-time purchases | One Pro plan with every feature, unlimited apps and seats; no seat, per-app or feature fees; Enterprise adds contracts, SLA and a success manager |
| **Apphud** | **$10,000** MTR a month (Free plan, 1 seat) | **Pro 0.99%** of MTR, at least **$49/month** (5 seats); **Expert 1.19%**, at least **$59/month** (10 seats) | Total gross revenue tracked by Apphud across all apps, before store commissions and VAT | Paid plans are free in any month when MTR is below $1,000; on the Free plan above $10,000 there is a 14-day grace period, after which dashboard access stops but receipt validation and purchase processing continue; Enterprise custom |
| **Superwall** | **$10,000** MAR on the Indie plan ($0/month); subscription infrastructure free at any scale | **1% of MAR** on the paywall product; Startup **$49/month + 1%**, Scale **$199/month + 1%**, Enterprise custom flat fee | Monthly attributed revenue (MAR): only purchases made on a Superwall-rendered paywall; revenue from elsewhere is never charged | Entitlement APIs, purchase APIs, webhooks, SQL query access and subscription analytics are free on every plan; no tracked-revenue threshold on the infrastructure layer; same 1% at any size |

## The monthly bill at different revenue levels (our arithmetic)

| Tracked revenue in the month | RevenueCat (1% over $2,500) | Adapty (1% over $5,000) | Qonversion (0.8% over $7,000) | Apphud Free / Pro (0.99%, min $49) | Superwall Indie, if 100% of revenue goes through its paywalls (1% over $10,000 MAR) |
| --- | --- | --- | --- | --- | --- |
| **$2,000** | $0 | $0 | $0 | $0 / $0 | $0 |
| **$5,000** | $50 | $0 | $0 | $0 / $0 | $0 |
| **$6,000** | $60 | $60 | $0 | $0 / $0 | $0 |
| **$10,000** | $100 | $100 | $80 | $0 / $99 | $0 |
| **$20,000** | $200 | $200 | $160 | $198 / $238 (Expert) | $200 |
| **$50,000** | $500 | $500 | $400 | $495 / $595 (Expert) | $500 |
| **$100,000** | $1,000 | $1,000 | $800 | $990 / $1,190 (Expert) | $1,000 |

- **Apphud Pro at $10,000** is $99 by the 0.99% rate, but the Free plan covers up to $10,000, so the practical bill there is $0. Apphud's minimums ($49 Pro, $59 Expert) only bite below $4,950 and $4,958 of MTR respectively — but paid plans are free in any month below $1,000 MTR anyway.
- **Superwall is the odd one out** because MAR is narrower than MTR. If only half of a $50,000-a-month app's revenue flows through Superwall paywalls, MAR is $25,000: Indie $250, Startup $49 + $250 = $299, Scale $199 + $250 = $449. If none of it does, the whole platform costs $0 (Superwall's own example on its pricing page: $50,000 a month of subscriptions with none through a Superwall paywall costs $0).
- **The Superwall plans differ by features, not by rate.** Startup adds surveys, localisation and collaborators; Scale adds a dedicated account manager, Demand Score targeting, refund protection and transaction-abandon offers. All three pay the same 1% of MAR.

## Underneath: the store cuts that set the base

The platform fee is charged on revenue **before** Apple or Google takes its share. In December 2026 the store rules look like this.

| Channel | Standard | Small / new developer | Notes |
| --- | --- | --- | --- |
| **Apple App Store — paid apps and in-app purchases** | **30%** | **15%** in the App Store Small Business Program | Program open to developers with up to $1 million of proceeds in the prior calendar year (and the current year), and to new developers; the 15% starts 15 days after the end of the Apple fiscal month in which enrollment is approved; crossing $1 million in the current year brings back the standard rate |
| **Apple App Store — auto-renewable subscriptions** | **30%** during each subscriber's first year of paid service, **15%** after a year | **15% from the first payment** for Small Business Program members | One year of paid service is counted per subscription group; a renewal within 60 days of expiry resumes the clock, after 60 days it restarts and the rate returns to 70% |
| **Google Play — auto-renewing subscriptions (new fee structure)** | **10% service fee + 5% billing fee** when using Play Billing = **15%** in practice | First **$1 million** of annual earnings: **10% + 5% billing fee** | New structure rolled out in the EEA, UK and US on **30 June 2026**, Australia and Japan on 30 September 2026, Korea, Türkiye and South Africa on 31 December 2026, and the rest of the world on 30 September 2027; external web links carry the 10% service fee with **no** billing fee |
| **Google Play — other transactions (new fee structure)** | New installs: **20% + 5%** billing fee; existing installs: **25% + 5%** billing fee (or **20%** via external web link) | First $1 million: 10% + billing fee; Apps Experience or Games Level Up programs: 15% + billing fee (new installs) or 20% + billing fee (existing) | "New" or "existing" depends on whether the user's first install or first update from Play happened before or after the regional rollout date |
| **Google Play — markets still on the old schedule** | 15% on the first $1 million, 30% above; subscriptions **15%** regardless of earnings | — | Applies until each region's rollout date; enrollment in the 15% tier is not automatic |
| **Web with your own payment provider** | Stripe US domestic cards **2.9% + $0.30** per successful payment (see our [micro-SaaS cost guide](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/)) | — | No store commission; you handle tax and refunds |

## What a $20,000-a-month app keeps after both cuts (our arithmetic)

Assume the full $20,000 is tracked revenue (MTR), all subscriptions, and the platform is RevenueCat at 1% ($200). Tax, hosting, support and marketing are not deducted.

| Where the $20,000 is sold | Store or processor cut | RevenueCat 1% of $20,000 | Left |
| --- | --- | --- | --- |
| iOS, Small Business Program (15%) | $3,000 | $200 | **$16,800** |
| iOS, standard, subscriber in year one (30%) | $6,000 | $200 | **$13,800** |
| iOS, standard, subscriber after one year of paid service (15%) | $3,000 | $200 | **$16,800** |
| Google Play, EEA/UK/US from 30 June 2026, Play Billing (10% + 5%) | $3,000 | $200 | **$16,800** |
| Google Play, external web link (10% service fee, no billing fee) | $2,000 | $200 | **$17,800** (before your own processing costs) |

- **The 1% is charged on the gross $20,000, not on the $13,800–$17,800 you receive.** That is explicit in RevenueCat's and Adapty's definitions of tracked revenue ("before the platform cut").
- **Your platform choice can move the bill by about 0.2% of revenue.** At $100,000 MTR: RevenueCat or Adapty $1,000, Apphud Pro $990, Qonversion $800. At the same revenue the Apple standard first-year rate versus the Small Business Program is a $15,000 difference — the store route matters far more than the subscription SDK.
- **If the app signs up through the App Store Small Business Program**, the 15% applies from the first billing cycle, whether or not the subscriber has passed one year.

## Notes and discrepancies

- **RevenueCat's threshold wording is inclusive at $2,500.** The pricing page says "pay nothing for up to $2,500" and "pay 1% once you hit $2,500", while the FAQ says "for $2.5K, we'll charge you $25". We have treated $2,500 as the first charged level; months below $2,500 are free.
- **Adapty's free band is "under $5,000", not "up to $5,000".** Its FAQ says billing begins once you cross $5,000 over the last 30 days and then continues "even if it later falls below $5K". At exactly $5,000 the page is ambiguous; we show $0 there.
- **Adapty's Builder-only plan is not a self-serve price.** It is quoted as 1% of flow revenue but "set up with our sales team".
- **Apphud's paid tiers do not simply replace the free plan.** The Free plan (1 seat) is for apps under $10,000 MTR; Pro and Expert unlock A/B testing, integrations, more seats and raw data. Paid plans are free in any month when MTR is under $1,000, and the Free plan above $10,000 keeps receipt validation and purchase processing running after a 14-day grace period, but loses the dashboard.
- **Qonversion's rate applies to the whole of tracked revenue**, not only the part above $7,000: its FAQ gives $64 at $8,000 and $400 at $50,000.
- **Superwall's MAR is not MTR.** Only purchases made through a Superwall-rendered paywall count, and imported or pre-integration subscribers are never billed. The $49 (Startup) and $199 (Scale) monthly fees sit on top of the 1% of MAR.
- **None of these five is a payment processor.** Apple, Google, Stripe or Paddle collects the money and pays the developer; the platform's percentage is billed separately by the platform.
- **Google Play's billing fee depends on the payment route.** From 30 June 2026 the 5% billing fee applies to purchases through Play Billing (or alternative billing); external web links carry the 10% service fee only. The new schedule's other-transaction rates depend on whether an install is "new" or "existing".
- **Not covered here:** web-only subscription billing tools (Stripe Billing, Chargebee, Paddle and others have their own guide), tax, refunds and chargebacks, and the Apple EU alternative business terms.

## Sources

- RevenueCat, [Pricing & Plans](https://www.revenuecat.com/pricing) — free up to $2,500 MTR, then 1% of MTR; $25 at $2,500; no charge in months under $2,500; MTR includes subscriptions, renewals and one-time purchases before the platform cut; all features included; Enterprise custom; checked 2026-12-27.
- RevenueCat, [Account settings and billing](https://www.revenuecat.com/docs/welcome/set-up-revenuecat/account-management) — MTR definition and billing periods; free below $2,500, 1% above; $26 on $2,600; 30-day grace period to add a card; features restricted after the grace period; checked 2026-12-27.
- Adapty, [Pricing](https://adapty.io/pricing/) — free while under $5,000/month; 1% of monthly tracked revenue once you pass $5,000; billing continues if revenue later falls below $5,000; Builder on your stack 1% of flow revenue; Enterprise custom; checked 2026-12-27.
- Superwall, [Pricing](https://superwall.com/pricing) — Indie $0/month free up to $10,000 MAR then 1% of MAR; Startup $49/month + 1%; Scale $199/month + 1%; Enterprise custom flat fee; infrastructure free at any scale; MAR defined as paywall-attributed revenue only; checked 2026-12-27.
- Qonversion, [Pricing](https://qonversion.io/pricing) — Pro free at or under $7,000 MTR, then 0.8% of tracked revenue; $64 at $8,000 and $400 at $50,000; unlimited apps and seats; Enterprise custom; checked 2026-12-27.
- Apphud, [Pricing](https://apphud.com/pricing) — Free up to $10,000 MTR (1 seat); Pro 0.99% of MTR, at least $49/month (5 seats); Expert 1.19% of MTR, at least $59/month (10 seats); paid plans free in months below $1,000 MTR; 14-day grace period over $10,000 on the Free plan; MTR is gross revenue before store commissions and VAT; checked 2026-12-27.
- Apple Developer, [App Store Small Business Program](https://developer.apple.com/app-store/small-business-program/) — 15% commission for developers with up to $1 million in proceeds in the prior calendar year and new developers; standard rate once the threshold is passed; proceeds adjusted 15 days after the end of the fiscal month of approval; checked 2026-12-27.
- Apple Developer, [Auto-renewable Subscriptions](https://developer.apple.com/app-store/subscriptions/) — 70% during a subscriber's first year of paid service, 85% after a year; Small Business Program members receive 85% from the first billing cycle; checked 2026-12-27.
- Google Play Console Help, [Service fees](https://support.google.com/googleplay/android-developer/answer/112622?hl=en) — new fee structure (10% service fee + 5% billing fee for subscriptions; 20%/25% + billing fee for other transactions; first $1M at 10% + billing fee); old schedule: 15% on first $1M, 30% above, subscriptions 15%; checked 2026-12-27.
- Google Play Console Help, [Understanding Google Play's lower service fees](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en) — rollout dates (30 June 2026 EEA/UK/US; 30 September 2026 AU/JP; 31 December 2026 KR/TR/ZA; 30 September 2027 rest of world); new vs existing installs; external web link rates; checked 2026-12-27.
- Android Developers Blog, [Expanded billing choice and lower fees on Google Play](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html) (24 June 2026) — separation of service fee and billing fee from 30 June 2026; 10% service fee on first $1M including auto-renewing subscriptions; 5% billing fee in the US, UK and EEA; checked 2026-12-27.
- Stripe, [Pricing](https://stripe.com/pricing) — 2.9% + $0.30 per successful domestic card payment in the US; checked 2026-12-27.

## Related guides

More on what a subscription app costs to run: [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/), [Subscription billing software pricing December 2026](/blog/subscription-billing-software-pricing-december-2026-stripe-billing-chargebee-recurly-paddle-billsby-maxio/), [Merchant of record pricing December 2026](/blog/merchant-of-record-pricing-december-2026-paddle-polar-creem-dodo-stripe-lemon-squeezy/), [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [Product analytics pricing December 2026](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [AI app builders](/blog/ai-app-builders-lovable-bolt-v0-replit-2026/), [Ecommerce platform pricing December 2026](/blog/ecommerce-platform-pricing-december-2026-shopify-bigcommerce-squarespace-wix-woocommerce/), [Online course platform pricing December 2026](/blog/online-course-platform-pricing-december-2026-kajabi-teachable-thinkific-podia-skool/), [Creator membership platform fees December 2026](/blog/creator-membership-platform-fees-december-2026-patreon-ko-fi-buy-me-a-coffee-memberful/).
