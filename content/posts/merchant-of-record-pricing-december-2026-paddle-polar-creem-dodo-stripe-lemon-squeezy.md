---
title: "Merchant of record fees in December 2026: Paddle 5% + 50¢, Creem 3.9% + 40¢, Dodo 4% + 40¢, Polar from 3.4% + 30¢ and Stripe Managed Payments 6.4% + 30¢ — and Lemon Squeezy stops processing payments on 31 March 2027"
description: "For a micro-SaaS selling subscriptions globally, a merchant of record takes the sales-tax, VAT and chargeback work — for a fee. In December 2026 Paddle charges 5% + 50¢ per checkout transaction, Creem 3.9% + $0.40, Dodo Payments 4% + 40¢ on US cards (plus 1.5% international and 0.5% on subscriptions), Polar runs from 5% + 50¢ on its free Starter plan to 3.4% + 30¢ on a $400-a-month plan, and Stripe Managed Payments adds 3.5% on top of 2.9% + 30¢ processing — 6.4% + 30¢ in total. On a $29 monthly subscription a US card pays $1.53 at Creem, $1.71 at Dodo, $1.95 at Paddle and Polar Starter, $2.10 at Lemon Squeezy and $2.16 at Stripe Managed Payments. And Lemon Squeezy closed new sign-ups on 16 November 2026 and stops processing payments on 31 March 2027. Here are the fee tables, the surcharges and the break-even maths."
slug: merchant-of-record-pricing-december-2026-paddle-polar-creem-dodo-stripe-lemon-squeezy
date: 2026-12-21
tags: merchant of record, Paddle, Polar, Creem, Dodo Payments, Stripe Managed Payments, Lemon Squeezy, MoR, SaaS pricing, subscriptions, December 2026
---

**If you sell a micro-SaaS to customers in several countries, a merchant of record (MoR) becomes the legal seller of your product: it calculates, collects and remits VAT and sales tax, handles fraud screening and chargebacks, and pays you the balance.** In December 2026 the published headline rates range from **3.9% + 40¢** (Creem) and **4% + 40¢** on US cards (Dodo Payments) to **5% + 50¢** (Paddle, Polar's free Starter plan and the winding-down Lemon Squeezy) and **6.4% + 30¢** for Stripe Managed Payments on a US domestic card (3.5% Managed Payments plus 2.9% + 30¢ processing). Polar's paid plans cut its percentage to **3.4% + 30¢** in exchange for a monthly fee of up to $400.

The headline number is not the bill. Surcharges for non-US cards, PayPal, subscriptions and currency conversion, fixed fees per chargeback or refund, and payout fees can add a percentage point or more — and **Lemon Squeezy's shutdown, announced on 16 November 2026, is a reminder to keep your customer and subscription data exportable**.

All rates below were checked on **21 December 2026** on the vendors' own pages: [Paddle pricing](https://www.paddle.com/pricing) and its [Master Services Agreement](https://www.paddle.com/legal/terms) (last updated 3 December 2026), [Polar's fee documentation](https://polar.sh/docs/merchant-of-record/fees) and [polar.sh](https://polar.sh/), [Creem pricing](https://www.creem.io/pricing), [Dodo Payments pricing](https://dodopayments.com/pricing), [Stripe Managed Payments pricing](https://stripe.com/managed-payments/pricing) and [Stripe pricing](https://stripe.com/pricing), [Lemon Squeezy's fee docs](https://docs.lemonsqueezy.com/help/getting-started/fees), its [shutdown announcement](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy) and [migration guide](https://docs.lemonsqueezy.com/migration). Prices are in US dollars and exclude tax.

For the rest of a small SaaS stack, see our guides to [transactional email pricing](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [VPS and cloud hosting](/blog/vps-cloud-hosting-pricing-december-2026-hostinger-digitalocean-hetzner-cloudways-kinsta/), [domain registrar and DNS pricing](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/), [uptime and cron monitoring](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/) and [LLM gateway pricing](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/).

## The fee table at a glance

| Provider | Headline fee | Monthly fee | Surcharges on top | Dispute / refund charges | Status |
| --- | --- | --- | --- | --- | --- |
| **Paddle** | **5% + 50¢** per checkout transaction | None | None listed for payment methods; bespoke pricing for products under $10 | Chargeback or pre-chargeback alert up to $20/€20/£20 (40 AUD/CAD); checkout recovery 10%; FX margin 2%–3% | Open |
| **Creem** | **3.9% + $0.40** | $0 | "No international card fees"; subscriptions and usage billing included | Handled as MoR; no separate charge published on pricing page | Open |
| **Dodo Payments** | **4% + 40¢** on US domestic cards and wallets | $0 | +1.5% international cards; +3% PayPal; +3% BNPL; +0.5% subscriptions | $30 per dispute; $1 per refund; Visa RDR $18; Ethoca $27; 5% of recovered revenue | Open |
| **Polar — Starter** | **5% + 50¢** | $0 | +1.5% cards issued outside the US | $15 per dispute (reported in secondary reviews); payout fees | Open (orgs created on/after 27 May 2026) |
| **Polar — Pro** | **3.8% + 40¢** | **$20** | +1.5% non-US cards | Same | Open |
| **Polar — Growth** | **3.6% + 35¢** | **$100** | +1.5% non-US cards | Same | Open |
| **Polar — Scale** | **3.4% + 30¢** | **$400** | +1.5% non-US cards | Same | Open |
| **Polar — Early Member** | **4% + 40¢** | $0 | +0.5% subscriptions; +1.5% non-US cards | Same | Only orgs created **before 27 May 2026**, until they upgrade |
| **Stripe Managed Payments** | **3.5%** per successful Managed Payments transaction **+ standard processing** (2.9% + $0.30 on US domestic cards = **6.4% + $0.30**) | None | International cards and currency conversion extra; Stripe Billing separate | $15 dispute received fee; Stripe handles responses | Open (Stripe Checkout only) |
| **Lemon Squeezy** | **5% + 50¢** | None | +1.5% international cards; +1.5% PayPal; +0.5% subscriptions | Handled as MoR | **Closed to new stores; stops processing 31 March 2027** |

## Paddle: 5% + 50¢ and a long list of separate charges in the MSA

Paddle's pricing page is simple: **5% + 50¢ per Checkout transaction**, no monthly fee, and "no additional cost for managing payments, providing additional payment methods, migrating your subscriptions, and payment-related buyer support." High-volume businesses are pointed to custom pricing, and sellers with products **under $10** are told to contact Paddle for bespoke pricing.

The extra charges live in Paddle's Master Services Agreement (updated 3 December 2026):

- **Invoicing paid by bank transfer:** **3.5%** of SRP (instead of the Checkout rate).
- **Checkout Recovery** (abandoned-checkout emails): **10%** of each checkout successfully recovered.
- **Currency conversion** when a sale is converted into your payment currency: mid-market rate plus **2%** for USD/EUR/GBP, **2.5%** for CZK/DKK/NOK/THB and **3%** for other currencies.
- **International bank transfer payout:** **$15, €15 or £15**; local ACH transfers are free. Paying out in a currency different from your payment currency carries a conversion margin of up to **1.5%**.
- **Chargeback or pre-chargeback alert:** a fee of up to **$20, €20 or £20** (40 AUD/CAD), plus the disputed amount. Paddle's help centre says a chargeback fee is 20 USD/GBP/EUR (40 CAD/AUD) and is not refunded even if Paddle wins the dispute.

**Why it matters:** Paddle's percentage does not vary with card country on the pricing page, so for sellers with many non-US customers its 5% + 50¢ can beat providers that add 1.5% outside the US. But if you take large invoices by bank transfer, use Checkout Recovery, or get chargebacks, the effective cost is higher.

## Polar: 5% down to 3.4%, and the Early Member trap

Polar has four published plans plus a grandfathered rate for older accounts:

| Plan | Monthly fee | Per transaction | Cheaper than Starter above (Polar's own figures, $40 average order) |
| --- | --- | --- | --- |
| **Starter** | Free | **5% + 50¢** | — |
| **Pro** | **$20/mo** | **3.8% + 40¢** | About **$1,379/mo** in sales |
| **Growth** | **$100/mo** | **3.6% + 35¢** | About **$5,634/mo** |
| **Scale** | **$400/mo** | **3.4% + 30¢** | About **$19,048/mo** |
| **Early Member** | Free | **4% + 40¢**, plus **0.5%** on subscriptions | Orgs created before **27 May 2026** |

- **The Early Member rule is unforgiving:** organisations created before 27 May 2026 keep 4% + 40¢ (plus 0.5% on subscriptions) "for as long as they stay on it". Upgrading to any paid plan **retires Early Member for that organisation**; if you later downgrade you land on Starter at 5% + 50¢, not back on Early Member. Organisations created on or after 27 May 2026 start on Starter.
- **International cards add 1.5%** on every plan, including cards saved in Link; other payment methods do not incur it.
- **Subscriptions have no surcharge on current plans** (Starter, Pro, Growth, Scale); the 0.5% subscription fee applies only to Early Member.
- **Fees are calculated on the total the customer pays, tax included.** Polar's worked example: a $30 product bought from Sweden with 25% VAT is $37.50; Starter's fee is $2.38 + $0.56 international = **$2.94**; Pro is $1.83 + $0.56 = **$2.39**; Growth $2.26; Scale $2.14.
- **Polar says it may pass on new fees that Stripe introduces**, so the fee page is the one to re-read before each price change.

## Creem: 3.9% + 40¢ and no international surcharge

Creem's page lists one rate: **3.9% + 40¢ per successful transaction**, with **$0 monthly fees and $0 setup fees**, and it explicitly says **"No international card fees"** and "no hidden fees". The rate covers cards, Apple Pay and Google Pay, fraud detection, chargebacks, subscriptions, usage-based billing and custom meters. Payouts are processed on the **1st and 15th** of each month to a bank account or a USDC wallet. Enterprise pricing is custom.

- On a $29 sale Creem's fee is **$1.53** — the lowest fixed-rate fee in this comparison before any surcharges.
- Because Creem adds no international percentage, its advantage grows for sellers whose buyers are mostly outside the US (Creem's own comparison page assumes an international subscription paid with a premium card).
- Check payout and refund mechanics before committing; Creem's pricing page does not publish a per-dispute or per-refund charge.

## Dodo Payments: 4% + 40¢, plus a menu of surcharges

Dodo's standard plan is **4% + 40¢ per transaction** on US domestic cards and wallets, with no fixed monthly cost. The published fee page adds:

- **+1.5%** for cards and alternative payment methods outside the US.
- **+3%** when the buyer pays with **PayPal** or **BNPL** (Klarna, Afterpay/Clearpay).
- **+0.5%** for **subscriptions**, add-ons and usage-based billing.
- **India domestic (INR):** 4% + 15¢.
- **ACH Direct Debit (US) and SEPA Direct Debit (Europe):** 1.5% capped at $15 (ACH) or €15 (SEPA); this replaces the card fee and is not subject to the international or subscription surcharge.
- **Refunds:** **$1** per refund. **Disputes:** **$30** per dispute; Visa RDR $18 per dispute; Ethoca alerts $27; dispute deflections $15.
- **Payouts:** regular payouts free, but **$5 if the payout is under $1,000**; USD SWIFT payouts $25; adaptive currency (80+ currencies) charges the customer a 2–4% FX fee rather than the seller.
- **Included rather than extra:** tax management in 190+ countries, invoicing, analytics and digital delivery are listed as included on Dodo's standard plan (its fee table shows the 5%, 0.4%, 0.5% and $10/month lines as what "other providers charge").
- **Recovery features** (abandoned-cart emails, dunning, payment retries) are free to enable, with **5% of successfully recovered revenue** only.

**Why it matters:** for a US-heavy, one-off base Dodo is the cheapest of the published rates (4% + 40¢ vs Creem's 3.9% + 40¢ — Creem is 0.1% cheaper). For an international subscription paid with PayPal, Dodo's 4% + 1.5% + 3% + 0.5% + 40¢ can reach 9% + 40¢.

## Stripe Managed Payments: 3.5% on top of processing

Stripe's merchant of record product, Managed Payments, charges **3.5% per successful Managed Payments transaction**, which is **added to standard Stripe payments pricing** — **2.9% + $0.30** for domestic cards in the US, so **6.4% + $0.30** on a US domestic card sale. Stripe's page says the 3.5% covers indirect tax calculation, collection, filing and remittance in **80+ countries**, fraud prevention, dispute management, localized checkout and transaction-related customer support.

- **It is only available through Stripe Checkout** (full-page, embedded and payment links), not a custom direct integration.
- **Optional products are separate:** Stripe's FAQ says "optional products like Billing and local payment methods are separate". Subscriptions running on Stripe Billing therefore add Stripe Billing's own fee (reported as 0.7% of Billing volume on pay-as-you-go pricing).
- **Disputes:** a "dispute received fee" applies ($15 in secondary readings), even though Stripe decides whether to counter and submits the evidence; Stripe covers the evidence submission fee when it counters.
- **International cards and currency conversion** carry Stripe's standard extra percentages, so a non-US buyer costs more than 6.4% + 30¢.
- **Lemon Squeezy migrants:** Stripe's migration comparison page says Lemon Squeezy merchants who migrate get a **promotional 1.5% Managed Payments fee through 1 December 2027**.

## Lemon Squeezy: closed to new stores, stops processing on 31 March 2027

Lemon Squeezy announced on **16 November 2026** that it is winding down: **new store sign-ups closed that day**, and it **stops processing payments, including subscription renewals, on 31 March 2027**. Extensions will not be offered. Migration tooling for eligible stores launched on **2 December 2026**, and Lemon Squeezy recommends starting the migration by **mid-January 2027**.

For stores that are still on it, the fee docs list **5% + 50¢** on the total order value, plus **+1.5%** for international (outside the US) transactions, **+1.5%** for PayPal, **+0.5%** for subscriptions, **+5%** on payments recovered through abandoned-cart emails and **+3%** on affiliate referrals. Payouts are free to US bank accounts, 1% to non-US banks; PayPal payouts are $0.50 in the US or 3% (capped at $30) outside it. Its own worked example: a $20 product bought from France with 20% VAT is $24.00, the fee (5% + $0.50 + 1.5%) is $2.06 and the seller nets $17.94.

- Stripe Managed Payments is the suggested destination, but Lemon Squeezy's own announcement says Managed Payments is not available in every country Lemon Squeezy supported, and features such as digital fulfilment and storefronts need separate tools there.
- If you are on Lemon Squeezy: export customer, order and subscription data now; do not wait until the mid-January recommendation.

## Worked example: a $29 monthly subscription

No sales tax modelled; the fee is the headline rate plus the surcharges that apply to that payment mix. Polar and Lemon Squeezy calculate fees on the tax-inclusive total, so a VAT/GST-inclusive sale costs a little more than shown.

| Provider | US card | Non-US card | Notes |
| --- | --- | --- | --- |
| **Creem** | **$1.53** (5.3%) | **$1.53** (5.3%) | No international surcharge |
| **Dodo Payments** | **$1.71** (5.9%) — subscription; $1.56 one-off | **$2.14** (7.4%) — subscription; $2.00 one-off | +0.5% subscription, +1.5% international |
| **Paddle** | **$1.95** (6.7%) | **$1.95** (6.7%) | No card-country surcharge listed; MSA extras separate |
| **Polar — Starter** | **$1.95** (6.7%) | **$2.39** (8.2%) | +1.5% non-US card |
| **Polar — Pro** ($20/mo) | **$1.50** (5.2%) | **$1.94** (6.7%) | Plus $20 monthly fee |
| **Stripe Managed Payments** | **$2.16** (7.4%) | Higher (international card fee) | 2.9% + 30¢ + 3.5%; Billing extra for subscriptions |
| **Lemon Squeezy** (existing stores only) | **$2.10** (7.2%) | **$2.53** (8.7%) | +0.5% subscription, +1.5% international |

### A $50 one-off sale, US card

| Provider | Fee | Effective rate |
| --- | --- | --- |
| **Creem** | **$2.35** | 4.7% |
| **Dodo Payments** | **$2.40** | 4.8% |
| **Polar — Scale** (plus $400/mo) | $2.00 | 4.0% |
| **Polar — Pro** (plus $20/mo) | $2.30 | 4.6% |
| **Paddle / Polar — Starter / Lemon Squeezy** | $3.00 | 6.0% |
| **Stripe Managed Payments** | **$3.50** | 7.0% |

## When does a Polar paid plan pay off?

Polar publishes its own break-even points against Starter at a $40 average order value: **Pro ~$1,379/month in sales, Growth ~$5,634 and Scale ~$19,048**. At a smaller $29 average order the thresholds are slightly lower:

| Plan | Saving per sale vs Starter (at $29, US card) | Monthly fee | Break-even vs Starter at $29 AOV | Polar's published break-even at $40 AOV |
| --- | --- | --- | --- | --- |
| **Pro** | 5% + 50¢ − (3.8% + 40¢) = **$0.45** | $20 | About 45 sales, **~$1,294/mo** | ~$1,379/mo |
| **Growth** | 5% + 50¢ − (3.6% + 35¢) = **$0.56** | $100 | About 180 sales, **~$5,216/mo** | ~$5,634/mo |
| **Scale** | 5% + 50¢ − (3.4% + 30¢) = **$0.66** | $400 | About 603 sales, **~$17,470/mo** | ~$19,048/mo |

Below the threshold the free Starter plan is cheaper. And remember: once you upgrade from Early Member you cannot go back to 4% + 40¢.

## How to compare them for your own product

1. **Start with average order value.** The fixed fee (30¢–50¢) is 1.7% of a $29 sale and 5.6% of a $9 sale. If you sell below $10, Paddle and Lemon Squeezy already point you to bespoke pricing, and the fixed portion dominates.
2. **Count the share of non-US cards and PayPal.** Creem charges no international fee; Polar charges +1.5% on non-US cards; Dodo adds +1.5% international and +3% PayPal; Paddle lists no card-country surcharge.
3. **Count the subscription share.** Polar's current plans add nothing for subscriptions; Dodo adds 0.5%; Lemon Squeezy adds 0.5%; Stripe Billing is a separate fee.
4. **Add dispute and refund fees.** Paddle up to $20 per chargeback or alert, Dodo $30 per dispute and $1 per refund, Stripe's dispute received fee; Creem publishes none on its pricing page.
5. **Check payouts and currency.** Paddle charges $15 for international bank transfers and a 2%–3% FX margin; Dodo charges $5 on payouts under $1,000; Polar and Stripe have their own payout rules; Creem pays on the 1st and 15th.
6. **Price the exit.** Lemon Squeezy's shutdown is the case study: keep customer, order and subscription exports, and know whether your target MoR supports your country (Managed Payments is not available everywhere).

## Practical checklist

- **Under about $5,000 a month in sales:** Creem (3.9% + 40¢) or Dodo (4% + 40¢ on US cards) usually beat Paddle and Polar Starter on the headline rate; Dodo's surcharges matter if your buyers are outside the US or pay by PayPal.
- **Non-US-heavy customer base:** Creem's no-international-fee rate is the simplest to model; Paddle has no card-country surcharge but adds FX margins and payout fees.
- **Growing past about $1,300–$1,400 a month at a $40 order:** Polar Pro's $20 fee starts to pay for itself; Growth and Scale only make sense at much higher volume.
- **Already on Lemon Squeezy:** start the export and migration now — 31 March 2027 is a hard stop, and migrating merchants get a 1.5% Managed Payments promotional rate through 1 December 2027.
- **Want Stripe Checkout with tax handled:** Managed Payments costs 6.4% + 30¢ on a US domestic card before international or Billing fees — the most expensive headline here for US sales, but it keeps you inside Stripe.

## Sources

- Paddle, [Pricing](https://www.paddle.com/pricing) — 5% + 50¢ per checkout transaction, no monthly fee, custom pricing for high volume, bespoke pricing under $10, what is included; checked 21 December 2026.
- Paddle, [Master Services Agreement](https://www.paddle.com/legal/terms) (last updated 3 December 2026) — clause 3.2 Paddle Discount (Checkout 5% + $0.50; Invoicing by bank transfer 3.5%), 3.3 Checkout Recovery 10%, 7.1 FX margin 2%/2.5%/3%, 7.5 $15/€15/£15 international transfer and up to 1.5% margin, 10.4 chargeback fee up to 20 GBP/USD/EUR or 40 AUD/CAD; checked 21 December 2026.
- Paddle Help Center, [Understanding chargebacks with Paddle](https://www.paddle.com/help/manage/risk-prevention/understanding-chargebacks-with-paddle) — chargeback fee 20 USD/GBP/EUR or 40 CAD/AUD, not refunded if won, 0.65% acceptable chargeback rate; checked 21 December 2026.
- Polar, [Fees](https://polar.sh/docs/merchant-of-record/fees) — Starter 5% + 50¢, Pro $20 3.8% + 40¢, Growth $100 3.6% + 35¢, Scale $400 3.4% + 30¢, published break-evens ~$1,379/$5,634/$19,048, Early Member 4% + 40¢ plus 0.5% subscriptions for organisations created before 27 May 2026, +1.5% non-US cards, fees on tax-included total, $30 Sweden example, Scale is lowest public rate; checked 21 December 2026.
- Polar, [polar.sh](https://polar.sh/) — plan names and rates; checked 21 December 2026.
- Creem, [Pricing](https://www.creem.io/pricing) — 3.9% + $0.40, $0 monthly and setup fees, no international card fees, included features, payouts on the 1st and 15th to bank or USDC, custom enterprise pricing; checked 21 December 2026.
- Dodo Payments, [Pricing](https://dodopayments.com/pricing) — 4% + 40¢ US domestic cards and wallets, +3% BNPL and PayPal, +1.5% international, 4% + 15¢ INR domestic, 1.5% ACH/SEPA capped at $15/€15, +0.5% subscriptions, $1 refunds, $30 disputes, Visa RDR $18, Ethoca $27, deflections $15, $5 payout fee under $1,000, $25 USD SWIFT, included tax management/invoicing, 5% recovery fee, other providers' fees shown for comparison; checked 21 December 2026.
- Stripe, [Managed Payments pricing](https://stripe.com/managed-payments/pricing) and [Stripe pricing](https://stripe.com/pricing) — 3.5% per successful Managed Payments transaction plus standard payments pricing (2.9% + $0.30 domestic cards), 80+ countries tax, fraud and dispute management, Checkout only, optional products such as Billing separate; checked 21 December 2026.
- Lemon Squeezy, [Saying goodbye to Lemon Squeezy](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy) (16 November 2026) and [Migration: Lemon Squeezy is winding down](https://docs.lemonsqueezy.com/migration) — new sign-ups closed 16 November 2026, migration tooling 2 December 2026, recommended latest start mid-January 2027, payments stop 31 March 2027; checked 21 December 2026.
- Lemon Squeezy, [Fees](https://docs.lemonsqueezy.com/help/getting-started/fees) and [Migration comparison](https://docs.lemonsqueezy.com/migration/comparison) — 5% + 50¢, +1.5% international, +1.5% PayPal, +0.5% subscriptions, payout fees, France VAT example, Stripe Managed Payments 1.5% promotional fee for migrating merchants through 1 December 2027; checked 21 December 2026.
- Secondary checks (used only where the vendor page is silent): Stripe Billing 0.7% pay-as-you-go, Stripe dispute received fee and international card/currency percentages — fintechblues.com, [Stripe Managed Payments pricing and payouts](https://fintechblues.com/stripe-managed-payments-pricing-payouts/) (26 November 2026); Polar $15 dispute fee — stackwrite.com, [Merchant of record fees 2026](https://stackwrite.com/blog/merchant-of-record-fees-2026/) (24 October 2026); checked 21 December 2026.
