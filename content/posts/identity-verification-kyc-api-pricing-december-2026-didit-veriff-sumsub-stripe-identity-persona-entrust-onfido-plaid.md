---
title: "Identity verification (KYC) API pricing in December 2026: Didit $0.33 per check, Veriff from $0.80, Sumsub from $1.35, Stripe Identity $1.50, Persona from $250 a month — and what 100, 500, 1,000, 5,000 or 10,000 checks cost"
description: "Published identity verification prices range from Didit at $0.33 per finished check (Free plan, $10 monthly credit) and Veriff Essential at $0.80 ($49 monthly minimum) to Sumsub Basic at $1.35 ($149 minimum), Stripe Identity at $1.50 with no minimum, and Persona Essential from $250 a month on a 12-month term. Most vendors also publish a volume discount (Didit Growth $99 with 4% off, Scale $299 with 10% off), Veriff charges $0.64 extra for PEP and sanctions screening, and Sumsub bundles AML into its $1.85 Compliance tier. Here is the full rate card, the cost of 100 to 10,000 checks, and where the pages leave gaps."
slug: identity-verification-kyc-api-pricing-december-2026-didit-veriff-sumsub-stripe-identity-persona-entrust-onfido-plaid
date: 2026-12-28
tags: identity verification, KYC, AML, Didit, Veriff, Sumsub, Stripe Identity, Persona, Entrust IDV, Onfido, Plaid, SaaS pricing, December 2026
---

**Identity verification looks like a single per-check price until you notice that each vendor meters something different.** **Didit** charges **$0.33 per finished check** on its Free plan ($10 of credit a month); **Veriff** starts at **$0.80** ($49 monthly minimum) and adds human review and fraud tools at $1.39 and $1.89; **Sumsub** starts at **$1.35** ($149 minimum) and bundles AML screening at **$1.85**; **Stripe Identity** is **$1.50 per verification** with no monthly fee and the first 50 free; **Persona** starts at **$250 a month** on a 12-month minimum contract.

The gap widens at volume. At **1,000 checks a month**, our arithmetic on list prices gives **$299 on Didit Scale** (using its $350 monthly credit), **$800 on Veriff Essential**, **$1,000 on Persona Essential** (using the third-party reading of 500 included services), **$1,350 on Sumsub Basic**, **$1,500 on Stripe Identity**, and **$1,850 on Sumsub Compliance** with AML included. **Plaid** and **Entrust IDV** (the former Onfido) publish no per-check rate at all.

Everything below was checked on **28 December 2026** against the vendors' own pricing pages — didit.me/pricing, veriff.com/pricing, sumsub.com/pricing, stripe.com/identity and stripe.com/pricing, withpersona.com/pricing, plaid.com/pricing and Plaid's billing documentation — and, where a figure is not printed on the vendor page, third-party readings dated December 2026 are marked as such. Taxes are extra. Monthly totals are our arithmetic on the published rates.

## At a glance

| Vendor | Billing unit | Cheapest paid entry | Minimum or term | Free tier or trial | AML screening | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **Didit** | Per finished check | **$0.33** full ID check on Free; $0.3168 on Growth ($99/mo); $0.297 on Scale ($299/mo) | No commitment on Free; Growth and Scale monthly or yearly | Free plan with **$10 credit a month** (work email); 14-day Scale trial | $0.20 watchlist screening | 220+ countries; top-ups last 12 months |
| **Veriff** | Per verification decision | **$0.80** Essential; $1.39 Plus; $1.89 Premium | $49 / $99 / $209 monthly minimum | 15-day Premium trial, up to 50 sessions | +$0.64 per check (+$0.09 ongoing monitoring) | Self-serve under 5,000 verifications/mo; Enterprise above |
| **Sumsub** | Per successful verification | **$1.35** Basic; **$1.85** Compliance | $149 / $299 monthly minimum | 14-day trial, 50 checks | Included on Compliance | Basic excludes AML; Custom for KYB and transaction monitoring |
| **Stripe Identity** | Per completed verification | **$1.50** per ID document + selfie; 50¢ per ID-number lookup | None | **First 50 verifications free** | Not offered | Above 2,000 identities a month: custom pricing |
| **Persona** | Per successful verification + platform floor | **$250 a month** Essential | 12-month minimum term on Essential | Startup Program (by application) | Report type; counts as a service (third-party) | Growth and Enterprise quote only |
| **Entrust IDV** (ex-Onfido) | Quote | Not published | Quote | Not published | Quote | Onfido brand retired; acquired 9 April 2024 |
| **Plaid Identity Verification** | Per attempt, several fee events | Not published (shown after Production access) | Growth annual; EU/UK Custom only | Free Trial plan (US/Canada, 10 Production Items; IDV not in the bundled list) | Monitor is a separate product | Anti-Fraud Engine, data source, document and selfie checks billed separately |

## Didit: the cheapest published rate, with credit plans

Didit publishes every price and gives a free plan with **$10 of credit each month** on work-email sign-up — about 30 full ID checks. A "full ID check (KYC)" is built from four priced parts: **ID document $0.15**, **passive liveness $0.10**, **face match 1:1 $0.05** and **device and IP analysis $0.03**, totalling **$0.33**.

| Didit price list | Price | Notes |
| --- | --- | --- |
| Full ID check (document, liveness, face match, device and IP) | **$0.33** per finished session | Free plan list price |
| ID document only | $0.15 | Standalone API |
| Age estimation from a selfie | $0.10 | Standalone API |
| Watchlist / AML screening | $0.20 | Per person or company |
| Proof of address | $0.20 | Per check |
| Business verification (KYB) | From $2.00 | Per company |
| Payment check | $0.001 | After monthly allowance |
| Authentication | Free for first **50,000** active users a month | Passkeys, bot protection, device fingerprint |

| Didit plan | Monthly fee | Monthly credit | Discount | Full ID check price | Credit buys (about) |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | $10 (work email) | List price | **$0.33** | 30 checks |
| **Growth** | **$99** ($1,128 a year) | $115 | **4% off** | **$0.3168** | 363 checks |
| **Scale** | **$299** ($3,408 a year) | $350 | **10% off** | **$0.297** | 1,178 checks |
| **Enterprise** | From **$15,000 a year** | Contract credit | 15%–40% off | Contract price | Quoted |

Credit resets monthly and unused credit does not roll over; top-ups are added at face value, work across products and last **12 months**. A 14-day Scale trial needs no card. You pay only for checks that finish.

## Veriff: three self-serve tiers and per-check extras

Veriff's self-serve plans are for businesses with fewer than 5,000 verifications a month; above that it is Enterprise, quoted. All three plans include automated verification and liveness; you pay for IDV decisions, not retries.

| Veriff plan | Per verification | Monthly minimum | What it adds |
| --- | --- | --- | --- |
| **Essential** | **$0.80** | **$49** | Automated AI decision, document data extraction, hosted verification page, PDF export, 3-month data retention |
| **Plus** | **$1.39** | **$99** | Human review specialists when automation cannot decide, video session recording, fraud detection (Risk Insights, FaceBlock, CrossLinks), 6-month retention |
| **Premium** | **$1.89** | **$209** | End-user flow branding, session deletion via API, bulk export, customisable analytics |
| **Enterprise** | Custom | Custom | For 5,000+ verifications a month; volume discounts |

| Veriff extra | Price per verification | Availability |
| --- | --- | --- |
| PEP and sanctions screening | **+$0.64** | All plans |
| Ongoing monitoring | **+$0.09** | All plans |
| Extended data retention (2 years) | +$0.30 | All plans |
| Additional extracted data fields (up to 10) | +$0.30 | Plus and Premium |

Extras are charged on top of the monthly minimum commitment. There is a 15-day Premium free trial with up to 50 sessions and no credit card. Coverage is 230+ countries and 12,500+ documents, in 50 languages and dialects.

## Sumsub: AML bundled into the Compliance tier

| Sumsub plan | Per verification | Monthly minimum | Included |
| --- | --- | --- | --- |
| **Basic** | **$1.35** | **$149** | ID verification, liveness and face match, Sumsub ID, reusable KYC, email and phone verification, Travel Rule |
| **Compliance** | **$1.85** | **$299** | Basic plus AML screening, ongoing AML monitoring, address verification, Travel Rule |
| **Custom** | Quote | Quote | Non-document verification, database validation, business verification, transaction monitoring, fraud prevention, ongoing monitoring |

Sumsub charges for **successful verifications only** — an applicant who drops out is not billed — and the monthly minimum is a floor: above it, extra checks are charged pro rata. A "user verification" is billed at full cost even if the customer does not use every feature in the bundle. There is a 14-day free trial with 50 checks.

## Stripe Identity: pay as you go, first 50 free

| Stripe Identity item | Price | Notes |
| --- | --- | --- |
| ID document verification and selfie | **$1.50** per verification (US page) | Charged when a user completes verification |
| Same, UK page | **£1.25** per verification | Localised list price, not a currency conversion |
| ID number lookup | **50¢** (35p in the UK) | Currently US Social Security numbers only |
| Monthly fee | **None** | Pay as you go |
| Free allowance | **First 50 verifications free** | For new customers |
| Volume pricing | Custom above **2,000** identities a month | Or for a unique business model |

Stripe does not sell an AML screening product. A third-party reading (11 December 2026) says Stripe bills per completed verification whether the result is verified or unverified, unlike vendors that bill on a successful outcome — worth confirming on your own flow. Stripe's fraud product Radar is separate: pay-as-you-go from $0.05 per screened transaction, or from $10 a month.

## Persona: platform pricing from $250 a month

Persona's pricing page shows **Essential from $250 a month with a minimum contract term of 12 months**, and quotes **Growth** and **Enterprise** on request. Its model is volume-based and it bills **per successful verification** — drop-offs are not charged. Essential includes five end-user flow templates and one theme.

Persona's own page does not print the per-service rate. Third-party readings dated 10–11 December 2026 say Essential includes **500 services a month**, with each verification or report beyond that at **$1.50**, and that unused services expire rather than roll over. Eligible startups (under $5M raised and/or under 50 employees, by application) can apply for the one-year Startup Program with a monthly allowance of free services. Treat the 500-service bundle and $1.50 rate as third-party until Persona confirms them in a quote.

## Entrust IDV (formerly Onfido): quote only

Entrust completed its acquisition of Onfido on **9 April 2024** and has retired the Onfido brand; the product is sold as **Entrust Identity Verification**. Onfido's old pricing URL redirects to Entrust's pricing page, which publishes no per-verification rate, no minimum commitment and no public trial (checked by third parties on 22 and 26 December 2026). Any exact Onfido "per check" number circulating on comparison sites has no primary source — ask Entrust sales for a written quote and compare it against a published benchmark.

## Plaid Identity Verification: price shown after Production access

Plaid's pricing page lists plans — Pay as You Go, Growth, Custom — but not unit rates. Its billing documentation says detailed pricing for Pay-as-You-Go and Growth appears before you submit a Production access request, and that Identity Verification uses a **fee model with several billable events per attempt**: the **Anti-Fraud Engine** (first check, typically when the user enters a phone number), the **Data Source verification** (cost varies by the user's country), the **document check** and the **selfie check**. A retry is billed like a new session.

Two constraints matter for Small businesses: **EU and UK customers can only use Custom plans**, and Plaid's free Trial plan (US/Canada, 10 Production Items, for teams created on or after 15 April 2026) lists eight bundled products that do not include Identity Verification. A current promotion offers six months of credits for Identity Verification and Monitor (500 calls per SKU per month) on a 12-month agreement with a **$500 monthly minimum** and at least one other Plaid product.

## What the checks cost at 100, 500, 1,000, 5,000 and 10,000 a month

Our arithmetic on the list prices above, using the cheapest plan each vendor offers at that volume. Excludes taxes and extras such as AML screening.

| Vendor and plan | 100 checks | 500 checks | 1,000 checks | 5,000 checks | 10,000 checks |
| --- | --- | --- | --- | --- | --- |
| **Didit — cheapest plan** | **$23** (Free, $33 − $10 credit) | **$142.40** (Growth) | **$299** (Scale) | **$1,434** (Scale) | **$2,919** (Scale) |
| Didit Free | $23 | $155 | $320 | $1,640 | $3,290 |
| Didit Growth ($99, $115 credit) | $99 | $142.40 | $300.80 | $1,568 | $3,152 |
| Veriff Essential | $80 | $400 | $800 | $4,000 | Enterprise quote |
| Veriff Plus | $139 | $695 | $1,390 | $6,950 | Enterprise quote |
| Sumsub Basic | $149 (minimum) | $675 | $1,350 | $6,750 | $13,500 |
| Sumsub Compliance | $299 (minimum) | $925 | $1,850 | $9,250 | $18,500 |
| Stripe Identity | $150 ($75 first month) | $750 | $1,500 | Custom quote | Custom quote |
| Persona Essential | $250 (floor) | $250 (third-party: 500 included) | $1,000 (third-party: $1.50 over 500) | Quote | Quote |
| Entrust IDV / Plaid | Quote | Quote | Quote | Quote | Quote |

How to read the table:

- **Didit is the cheapest at every volume shown**, but only because its plan fee buys credit — at 500 checks, Growth costs $142.40 in total because the $115 credit absorbs part of the $158.40 check bill. At 1,000 checks, Scale at $299 is cheaper than Growth at $300.80 because the $350 credit covers $297 of checks.
- **Veriff's minimum commitments bite at low volume.** At 100 checks, Essential costs $80 because 100 × $0.80 is already above the $49 minimum; Sumsub Basic costs $149 for the same 100 checks because the $149 minimum exceeds $135 of usage.
- **Stripe is the most expensive published rate at volume**, but has no floor — at 100 checks a month it costs $150 against Persona's $250 floor.
- **Persona's floor rewards steady use near 500 services.** At 500 checks the $250 floor works out at $0.50 a check — the cheapest published effective rate — but at 100 checks it is $2.50 a check, and at 1,000 it climbs to $1,000 on the third-party per-service figure.
- **Annual billing lowers Didit.** Growth is $1,128 a year and Scale $3,408 (5% less) — $94 and $284 a month.

## Adding AML screening

| Vendor | How AML is priced | Cost of a full ID check plus AML (our arithmetic) |
| --- | --- | --- |
| **Didit** | $0.20 watchlist screening per person or company | **$0.53** |
| **Veriff** | +$0.64 PEP and sanctions screening; +$0.09 ongoing monitoring | **$1.44** on Essential ($0.80 + $0.64); **$2.03** on Plus ($1.39 + $0.64) |
| **Sumsub** | Included in Compliance at $1.85 | **$1.85** |
| **Stripe Identity** | No AML product | Not available ($1.50 check only) |
| **Persona** | Watchlist and sanctions reports are a report type; third-party says they draw on the same service allowance | Quote / counts as a service |
| **Plaid** | Monitor is a separate product | Quote |

## Where the pages differ or leave gaps

- **"Per verification" means different things.** Didit bills per **finished session**; Veriff per **IDV decision, not retries**; Sumsub per **successful verification**; Persona per **successful verification**; Stripe charges when a user **completes** the flow — and a third-party reading says a failed Stripe verification costs the same as a passed one. A flow with a high failure or drop-off rate can double the effective cost per approved user at some vendors.
- **Persona's per-service rate is not on its page.** Its pricing page shows only "Starting at $250/month (minimum contract term of 12 months)" and "volume-based pricing". The 500 included services and $1.50 beyond that come from third-party readings of 10–11 December 2026; unused services expiring is also third-party.
- **Stripe prices are localised, not converted.** The US page shows $1.50 and 50¢; the UK page shows £1.25 and 35p. The ID-number lookup is currently US Social Security numbers only, and pricing becomes custom above 2,000 identities a month. Stripe offers no AML screening.
- **Sumsub's bundle is all-or-nothing.** A Basic customer pays $1.35 per verification even if they do not use every feature in the bundle, and Compliance is $1.85 with AML; the Custom tier is the only route to KYB, transaction monitoring and non-document verification.
- **Veriff's extras sit outside the minimum.** PEP and sanctions screening ($0.64), ongoing monitoring ($0.09), 2-year retention ($0.30) and extra data fields ($0.30) are charged on top of the monthly minimum commitment. Veriff's published pricing page is dated 23 October 2026.
- **Didit's free credit needs a work email.** The $10 monthly credit is for work-email sign-ups and resets each month; top-ups last 12 months; Enterprise starts at $15,000 a year. It is not available to every sign-up.
- **Plaid does not publish rates.** Pricing appears only in the Production access flow; EU and UK customers can only use Custom plans; Identity Verification is billed per attempt event, and retries are billed as new sessions.
- **Entrust (Onfido) publishes no price.** Onfido's old pricing link redirects to Entrust; third-party checks on 22 and 26 December 2026 found no rate card. Do not rely on unsourced per-check numbers.
- **Taxes and trial limits vary.** All prices above are in USD before tax unless stated; trials (Veriff 15 days/50 sessions, Sumsub 14 days/50 checks, Didit 14-day Scale trial) differ in length and limits.

## How to choose

1. **Start on the free plans to measure drop-off.** Didit's $10 monthly credit (about 30 checks) or Veriff's 15-day trial will show your pass and completion rates before you commit; Stripe's first 50 verifications are free with no monthly fee.
2. **If you need AML from day one, compare Sumsub Compliance with Veriff plus screening.** At 1,000 checks, Sumsub Compliance is $1,850 all-in; Veriff Essential plus $0.64 screening is $1,440 plus $90 ongoing monitoring ($1,530) — cheaper on those list prices, but Veriff's human review and fraud tools start on Plus.
3. **At steady volume near 500–1,000 checks, check the plan credit maths.** Didit Growth/Scale and Persona Essential can be far cheaper than pure per-check rates because the monthly fee includes credit or services; below that, the floors dominate.
4. **If your onboarding already runs on Stripe, value the zero minimum.** At under 100 checks a month, Stripe at $150 can undercut Persona's $250 floor and avoids another integration; above about 200 checks a month, Didit and Veriff's published rates overtake it.
5. **EU/UK businesses wanting Plaid IDV should expect a sales process.** Only Custom plans are available, and pricing is disclosed after Production access — get a written quote in the same fee-event format so it can be compared with published rates.

## Sources

- Didit, [Pricing](https://didit.me/pricing) and [Business Console pricing](https://business.didit.me/pricing) — Free $0 with $10 monthly work-email credit (about 30 full checks), full ID check $0.33 (document $0.15, liveness $0.10, face match $0.05, device/IP $0.03), ID document only $0.15, age estimation $0.10, AML screening $0.20, proof of address $0.20, KYB from $2.00, payment check $0.001, authentication free first 50,000 users, Growth $99 ($115 credit, 4% off, $0.3168, $1,128/year), Scale $299 ($350 credit, 10% off, $0.297, $3,408/year), Enterprise from $15,000/year, top-ups last 12 months, 220+ countries; checked 2026-12-28.
- Veriff, [Pricing and KYC plans](https://www.veriff.com/pricing) — Essential $0.80 ($49 minimum), Plus $1.39 ($99), Premium $1.89 ($209), Enterprise custom above 5,000/month, 15-day Premium trial up to 50 sessions, pay per IDV decision not retries, PEP and sanctions +$0.64, ongoing monitoring +$0.09, extended retention +$0.30, extra fields +$0.30, 230+ countries, 12,500+ documents; checked 2026-12-28.
- Sumsub, [Pricing and plans](https://sumsub.com/pricing/) — Basic $1.35 ($149 minimum), Compliance $1.85 ($299 minimum), Custom quote, feature lists, 14-day trial with 50 checks, charged for successful verifications only, full-cost bundle note; checked 2026-12-28.
- Stripe, [Identity](https://stripe.com/identity), [UK Identity](https://stripe.com/gb/identity) and [Pricing](https://stripe.com/pricing) — $1.50 per verification, 50¢ per ID number lookup (US SSN), first 50 verifications free, custom above 2,000 identities/month, £1.25 and 35p on the UK page, Radar from $0.05 per screened transaction or $10/month; checked 2026-12-28.
- Persona, [Pricing](https://withpersona.com/pricing) — Essential starting at $250/month with a 12-month minimum term, Growth and Enterprise quote, volume-based pricing, pay per successful verification, five flow templates on Essential, Startup Program; checked 2026-12-28.
- Plaid, [Pricing](https://plaid.com/pricing/) and [Pricing and billing](https://plaid.com/docs/account/billing/) — Pay as You Go, Growth, Custom; rates shown only after Production access; Identity Verification fee events (Anti-Fraud Engine, Data Source, document, selfie), retries billed as new sessions, EU/UK Custom-only, Trial plan US/Canada with 10 Production Items, and [Identity Verification and Monitor offer](https://plaid.com/offers/identity-verification-monitor/) (six months of 500 calls per SKU per month, 12-month agreement, $500/month minimum, another Plaid product required); checked 2026-12-28.
- Dossier-style third-party readings: [Identity Verification API Costs: Persona vs Veriff vs Sumsub vs Stripe Identity vs Entrust](https://badilhost.com/cloud-identity-verification-apis-for-startups-compared-on-cost/) (11 December 2026) — Persona Essential 500 included services then $1.50, Stripe billing on completed verification whether verified or not; [Identity Verification Pricing 2026](https://identityverificationcost.com/) (5 December 2026) — per-check list table; [Best Identity Verification (KYC) APIs for AI Apps](https://andrew.ooo/answers/best-identity-verification-kyc-apis-2026/) (14 December 2026) — plan details and trial terms; [Onfido (Entrust) Pricing 2026](https://kycpricing.com/onfido-entrust-pricing) (checked 22 December 2026) and [Onfido (now Entrust IDV) review](https://startwithidentity.com/vendors/identity-verification/onfido/) (26 December 2026) — no published rate, quote only; third-party, checked 2026-12-28.

## Related guides

More authentication, security and developer-tool pricing: [Authentication and user management pricing December 2026](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [Secrets management pricing December 2026](/blog/secrets-management-pricing-december-2026-doppler-infisical-bitwarden-aws-azure-key-vault-google-secret-manager/), [CAPTCHA and bot protection pricing December 2026](/blog/captcha-bot-protection-pricing-december-2026-recaptcha-hcaptcha-turnstile-mtcaptcha-friendly-captcha-altcha/), [Password manager pricing 2026](/blog/password-manager-pricing-bitwarden-1password-proton-pass-2026/), [SMS API pricing December 2026](/blog/sms-api-pricing-december-2026-twilio-vonage-sinch-telnyx-aws-sns/), [Merchant-of-record pricing December 2026](/blog/merchant-of-record-pricing-december-2026-paddle-polar-creem-dodo-stripe-lemon-squeezy/) and [Subscription billing software pricing December 2026](/blog/subscription-billing-software-pricing-december-2026-stripe-billing-chargebee-recurly-paddle-billsby-maxio/).
