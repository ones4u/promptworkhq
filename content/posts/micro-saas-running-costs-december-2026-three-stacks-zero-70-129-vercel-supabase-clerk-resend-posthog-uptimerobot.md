---
title: "What a one-person micro-SaaS costs to run in December 2026: three stacks at $0, $70 and $129 a month — and how many $29 subscriptions pay for them"
description: "A micro-SaaS is a stack of subscriptions before it is a business. In December 2026 the free tier stack — Vercel Hobby, Supabase Free, Resend Free, PostHog Free and UptimeRobot Free — costs $0 a month plus Stripe's 2.9% + $0.30 per payment and 0.7% of subscription volume. The $70 solo stack adds Vercel Pro ($25), Supabase Pro ($25) and Resend Pro ($20); the $129 team stack adds Clerk Pro ($20 annual billing) and UptimeRobot Team ($39 annual). At $29 a month per customer, Stripe takes $1.34, leaving $27.66 — so 3 customers pay for the $70 stack and 5 pay for the $129 one. Worked break-evens at $12, $29, $49 and $99, the free-tier limits that bite first, and what the next 10,000 users cost. Checked 27 December 2026."
slug: micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot
date: 2026-12-27
tags: micro-SaaS, SaaS costs, subscription, Vercel, Supabase, Clerk, Resend, Stripe, PostHog, UptimeRobot, pricing, December 2026
---

**Before a micro-SaaS has customers, it has subscriptions. In December 2026 the whole stack can run at $0 a month on free tiers — Vercel Hobby for hosting, Supabase Free for database, auth and storage, Resend Free for transactional email, PostHog Free for analytics and error tracking, and UptimeRobot Free for uptime checks — with Stripe taking 2.9% + $0.30 per payment and 0.7% of subscription volume on top. The first real bill is the $70 solo stack: Vercel Pro $25, Supabase Pro $25 and Resend Pro $20. The $129 team stack adds Clerk Pro at $20 (billed annually) and UptimeRobot Team at $39 a month (annual billing).**

The arithmetic that matters: at **$29 a month per customer**, Stripe keeps **$1.34** (2.9% + $0.30 = $1.14, plus 0.7% Billing = $0.20), leaving **$27.66**. That means **3 customers cover the $70 stack** and **5 cover the $129 stack**; at **$49** it is 2 and 3, at **$12** it is 7 and 12.

Prices below were read from each vendor's own pricing page on **27 December 2026** (checked 2026-12-27). Everything is in US dollars and excludes tax. Break-even figures are our own arithmetic.

## Three stacks, same job

| Component | **Stack 0 — Free** | **Stack 1 — Solo $70/mo** | **Stack 2 — Team $129/mo** |
| --- | --- | --- | --- |
| Hosting | Vercel Hobby **$0** | Vercel Pro **$25** | Vercel Pro **$25** |
| Database & storage | Supabase Free **$0** | Supabase Pro **$25** | Supabase Pro **$25** |
| Authentication | Supabase Auth (included) | Clerk Hobby **$0** | Clerk Pro **$20** (billed annually) |
| Transactional email | Resend Free **$0** | Resend Pro **$20** | Resend Pro **$20** |
| Analytics & error tracking | PostHog Free **$0** | PostHog Free **$0** | PostHog Free **$0** |
| Uptime monitoring | UptimeRobot Free **$0** | UptimeRobot Free **$0** | UptimeRobot Team **$39** (billed annually) |
| Payments | Stripe — pay per transaction | Stripe — pay per transaction | Stripe — pay per transaction |
| **Fixed monthly total** | **$0** | **$70** | **$129** |
| **Fixed annual total** | **$0** | **$840** | **$1,548** |
| Plus domain (one .com) | about $11–$12 a year | about $11–$12 a year | about $11–$12 a year |

- **The domain is the only unavoidable cost on the free stack.** At-cost registrars were quoting around $11–$12 for a .com in December 2026.
- **Stack 1 adds the three things that break a real product: no paused database, a 50,000-email sending quota and a paid hosting plan with usage credit.** Stack 2 is for when you want role-based team accounts (Clerk Pro), white-label status pages and 30-second checks (UptimeRobot Team).
- **On the $70 stack, Vercel and Supabase are 35.7% each and Resend 28.6%.** On the $129 stack, UptimeRobot is the single biggest line at 30.2% ($39), before Vercel and Supabase at 19.4% each.

## The free stack: what $0 actually includes in December 2026

| Vendor | Free-tier limits (from the pricing page) | The first limit you will hit |
| --- | --- | --- |
| **Vercel Hobby** | $0/mo; automatic CI/CD, CDN, WAF, DDoS mitigation, analytics | Team features and spend controls are on Pro |
| **Supabase Free** | 50,000 monthly active users; 500 MB database; 5 GB egress; 1 GB file storage; 2 active projects | **Free projects pause after 1 week of inactivity** |
| **Resend Free** | 3,000 emails a month; **100 emails a day**; 3 domains; 3 inboxes | The 100-a-day cap: 100 sign-ups a day at two emails each exhausts it |
| **PostHog Free** | 1M analytics events; 5K session recordings; 1M feature-flag requests; 100K error-tracking exceptions; 1,500 survey responses a month; unlimited team members; 1 project | The 1-project limit |
| **UptimeRobot Free** | 50 monitors; 5-minute interval; HTTP, port, ping, keyword, API, UDP and DNS monitors; basic status pages | 5-minute checks and no login seats |

## Stack 1: the $70 solo stack, line by line

| Item | Price | What you get | What the next step costs |
| --- | --- | --- | --- |
| **Vercel Pro** | **$25/mo** list price. The page currently shows a Holiday Bundle at $20/mo ($10 first month) that renews at $25 | Everything in Hobby plus team collaboration and free viewer seats, a $20 included usage credit, $5 Token Pass (up to $100 in AI usage), advanced spend management, cold-start prevention, free custom domain | Spend is metered above the included credit; Token Pass Plus $20/team/month |
| **Supabase Pro** | **From $25/mo** for the first project | 100,000 MAU, 8 GB disk, 250 GB egress, 250 GB cached egress, 100 GB file storage, daily backups kept 7 days, 7-day logs, email support; includes **$10/mo compute credit** that covers one Micro instance | Extra MAU $0.00325 each; disk $0.125/GB; egress $0.09/GB; further projects from $10/mo; compute Small $15, Medium $60, Large $110, XL $210 |
| **Resend Pro** | **$20/mo** | 50,000 emails a month, no daily limit, 10 domains, 5 webhook endpoints, 3 inboxes | Extra emails $0.90 per 1,000 (pay-as-you-go); $1 per extra inbox; Scale $90/mo for 100,000 emails and 1,000 domains |
| **Clerk Hobby** | **$0** | Up to **50,000 MRU** per app, unlimited applications, 3 dashboard seats, custom domain, 7-day session lifetime, machine auth | Pro $20/mo billed annually: remove branding, MFA, custom session lifetime, SMS auth; extra MRU $0.02/mo |
| **PostHog Free** | **$0** | 1M events, 5K recordings, 100K exceptions a month | Pay-as-you-go above the free tier |
| **UptimeRobot Free** | **$0** | 50 monitors at a 5-minute interval | Solo $13/mo ($12 annual): 60-second interval, 10 monitors, SSL and DNS monitors |

- **Vercel's $20 included usage credit** is the reason the Pro step is not just $25 of features: most small apps stay inside it, so the effective bill is $25.
- **Supabase Pro's $25 includes the first Micro instance** ($10 compute credit), so a single-project database with 1 GB RAM costs $25, not $35.
- **Clerk Pro is quoted "billed annually" at $20 a month**; the page also has a monthly toggle, but the monthly figure was not in the text our reader returned.

## Stack 2: the $129 team stack

| Item | Price | What changes |
| --- | --- | --- |
| **Clerk Pro** | **$20/mo** billed annually | 50,000 MRU included per app; remove Clerk branding; MFA; custom session lifetime; SMS authentication; 7-day logs; 1 SSO connection included (additional $75/mo each); satellite domains $10/mo each |
| **UptimeRobot Team** | **$39/mo** billed annually ($46 monthly) | 100 monitors; **30-second** interval; 3 seats; 100 status pages, white-label; webhook, Zapier and PagerDuty |
| Everything in Stack 1 | $70 | Vercel Pro $25, Supabase Pro $25, Resend Pro $20 |

- **UptimeRobot's annual plan saves about 15%**: Team $39 instead of $46 a month; the annual totals on its comparison table are $468 for Team and $144 for Solo.
- **Clerk's Business plan jumps to $250/mo** (billed annually) for SOC 2, 10 dashboard seats and enterprise SSO — not part of this stack.
- **A second Clerk line item to watch is Directory Sync: $75/mo each from 1 January 2027** (the first connection is included in Pro until then).

## Payments: what Stripe takes out of every subscription

| Stripe product | Price | Applies to |
| --- | --- | --- |
| **Payments** | **2.9% + $0.30** per successful domestic card transaction | Every payment |
| **Billing** | **0.7%** of subscription volume | Recurring subscriptions (Payments pricing on top) |
| **Invoicing** | 0.4% per paid one-time invoice | Ad-hoc invoices (Payments pricing on top) |

So a **$29 monthly subscription** costs: 2.9% × $29 = $0.841, plus $0.30 = **$1.141**, plus 0.7% × $29 = **$0.203** — **$1.344** in total, about **4.6%** of the price. The founder keeps **$27.66**.

| Subscription price | Stripe fees (Payments + Billing) | Net per customer | Customers to cover $70/mo | Customers to cover $129/mo |
| --- | --- | --- | --- | --- |
| **$12/mo** | $0.73 | **$11.27** | **7** | **12** |
| **$29/mo** | $1.34 | **$27.66** | **3** | **5** |
| **$49/mo** | $2.06 | **$46.94** | **2** | **3** |
| **$99/mo** | $3.86 | **$95.14** | **1** | **2** |

- **The fixed 30 cents hurts cheap plans most.** At $12 the fee is 6.1% of the price; at $99 it is 3.9%.
- **At $29, three customers pay $82.97 net — enough for the $70 stack**; two bring $55.31 and do not.
- **This is gross cover only.** It leaves nothing for advertising, affiliate commissions, refunds, chargebacks or Corporation Tax; it is the line where the stack stops losing money.

## The free tiers that bite first, and what the upgrade costs

| Limit | Free figure | Cost to go past it |
| --- | --- | --- |
| Supabase project pausing | Paused after 1 week of inactivity | Pro $25/mo |
| Supabase database | 500 MB | Pro: 8 GB disk, $0.125/GB beyond |
| Supabase MAU | 50,000 | Pro: 100,000 included, then $0.00325/MAU |
| Resend daily send | 100 a day / 3,000 a month | Pro $20/mo: 50,000 a month, $0.90 per extra 1,000 |
| Clerk MRU | 50,000 per app | Pro $20/mo annual: 50,000 included, $0.02 each beyond |
| PostHog analytics | 1M events a month | Pay-as-you-go |
| UptimeRobot check interval | 5 minutes | Solo $12–$13/mo for 60 seconds; Team $39–$46/mo for 30 seconds |
| Vercel usage | Hobby | Pro $25/mo with $20 usage credit |

- **A 10,000-user app stays inside every free tier's user count** (Supabase 50,000 MAU, Clerk 50,000 MRU). What usually triggers the first bill is the **Resend 100-a-day cap** or a **paused Supabase project**.
- **At 100,000 MAU on Supabase Pro, the overage is $0.00325 per user**: 10,000 extra users costs $32.50 a month. Clerk's extra MRU is $0.02 each: 10,000 extra users would cost $200 a month — far above Supabase's rate, which is why a micro-SaaS usually keeps auth inside Supabase or moves to Clerk only when it needs MFA and organisation features.
- **Egress is the other slow meter:** Supabase Pro includes 250 GB; beyond that $0.09/GB.

## Notes and discrepancies

- **Vercel's price is moving with a promotion.** The page lists Pro at "$10 first month, $20 with the Holiday Bundle" and says the bundle "renews at $25/month until canceled", with a regular price of $25. We have used $25 as the steady-state price.
- **Clerk's monthly-billing price for Pro is not in the text our reader returned** (the page shows $20 "per month, billed annually" with a monthly toggle). The earlier authentication pricing guide quoted $25; treat $20 as the annual-billing rate.
- **UptimeRobot's page mixes monthly and annual figures** ($13 struck through to $12 for Solo, $46 to $39 for Team) — we used the annual figures for Stack 2, as labelled.
- **Resend offers no annual discount** ("we only provide monthly plans") and no free trial; the free plan is free forever.
- **PostHog's free tier is a monthly allowance that resets**, not a trial, and usage stops at the limit on the free plan, so it cannot generate a surprise bill.
- **Stripe's 2.9% + $0.30 is the US domestic-card rate.** Rates vary by country and payment method; international cards and currency conversion cost more.
- **Not included:** the domain, a business email inbox (Google Workspace or Zoho Mail), a support tool, legal documents, and marketing spend — each has its own guide.
- **All prices exclude tax.**

## Sources

- Vercel, [Pricing](https://vercel.com/pricing) — Hobby $0; Pro $25 regular price with the Holiday Bundle shown at $20/mo ($10 first month), renewing at $25; $20 included usage credit; $5 Token Pass (up to $100 AI usage); Token Pass Plus $20/team/month; checked 2026-12-27.
- Supabase, [Pricing](https://supabase.com/pricing) — Free: 50,000 MAU, 500 MB database, 5 GB egress, 1 GB file storage, 2 active projects, paused after 1 week of inactivity; Pro from $25: 100,000 MAU then $0.00325, 8 GB disk then $0.125/GB, 250 GB egress then $0.09/GB, 100 GB file storage then $0.0213/GB, daily backups 7 days, $10/mo compute credit; compute Micro $10 to XL $210; Team from $599; checked 2026-12-27.
- Clerk, [Pricing](https://clerk.com/pricing) — Hobby free: 50,000 MRU per app, 3 dashboard seats, custom domain, 7-day sessions; Pro $20/mo billed annually: 50,000 MRU included, $0.02/mo each additional, 1 SSO connection included, additional $75/mo, directory sync $75/mo from 1 January 2027, satellite domains $10/mo, MFA, SMS; Business $250/mo billed annually; checked 2026-12-27.
- Resend, [Pricing](https://resend.com/pricing) — Free $0: 3,000 emails/mo, 100/day, 3 domains, 3 inboxes; Pro $20/mo: 50,000 emails/mo, $0.90 per extra 1,000, 10 domains; Scale $90/mo: 100,000 emails/mo; $1 per extra inbox; dedicated IPs $30/mo add-on; no annual discounts; checked 2026-12-27.
- Stripe, [Pricing](https://stripe.com/pricing) — Payments 2.9% + $0.30 per successful domestic card transaction; Billing 0.7% of subscription volume; Invoicing 0.4% per one-time paid invoice; checked 2026-12-27.
- PostHog, [Pricing](https://posthog.com/pricing) — free monthly allowance: 1M analytics events, 5K session recordings, 1M feature-flag requests, 100K error-tracking exceptions, 1,500 survey responses, unlimited team members, 1 project, usage stops at the limit; checked 2026-12-27.
- UptimeRobot, [Pricing](https://uptimerobot.com/pricing/) — Free $0: 50 monitors, 5-minute interval; Solo $13 monthly / $12 annual: 10 monitors, 60-second interval; Team $46 monthly / $39 annual: 100 monitors, 30-second interval, 3 seats, white-label status pages; Scale $98 / $79; annual billing saves about 15%; checked 2026-12-27.

## Related guides

More pricing for the parts of a micro-SaaS: [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [Managed database pricing December 2026](/blog/managed-database-pricing-december-2026-supabase-neon-planetscale-mongodb-atlas-turso-cockroachdb/), [Authentication pricing December 2026](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [Transactional email pricing December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [Subscription billing software pricing December 2026](/blog/subscription-billing-software-pricing-december-2026-stripe-billing-chargebee-recurly-paddle-billsby-maxio/), [Product analytics pricing December 2026](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [Error tracking and logging pricing December 2026](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/), [Uptime, SSL and cron monitoring December 2026](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/), [Domain registrar and DNS pricing December 2026](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/), [Merchant of record fees December 2026](/blog/merchant-of-record-pricing-december-2026-paddle-polar-creem-dodo-stripe-lemon-squeezy/).
