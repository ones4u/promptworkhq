---
title: "Authentication pricing in December 2026: Clerk $25, Auth0 $700 at 10,000 users, Supabase $25 and Firebase $275 at 100,000 — the monthly-active-user maths"
description: "Authentication is billed per monthly active user, and the free tiers decide the bill. Clerk gives 50,000 MRU per app on Hobby and charges $25 a month (Pro) including 50,000 more, then $0.02 per extra user — about $1,025 at 100,000 users. Auth0 is free to 25,000 MAU, then $700 a month (Essentials) or $1,600 (Professional) at 10,000 users on the monthly slider. Supabase is free to 50,000 MAU and $25 on Pro for 100,000. Firebase Authentication with Identity Platform is free to 50,000 MAU, then $0.0055 per user — $275 at 100,000. Here are the plans, the add-ons and the cost at 10,000, 100,000 and 1,000,000 users."
slug: authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau
date: 2026-12-22
tags: authentication, auth, SaaS pricing, micro-SaaS, Clerk, Auth0, Supabase, Firebase, 2026
---

Every app that lets people sign in has to answer the same question: build it, or rent it. In December 2026 the main rented options are **Clerk**, **Auth0**, **Supabase Auth** and **Firebase Authentication (with Google Identity Platform)** — and all four bill on a monthly-active-user measure, but with different definitions, different free tiers and very different prices once you pass them.

The gap is large. At **100,000 monthly active users**, the published self-service price ranges from **$25 a month** (Supabase Pro) to **$1,025 a month** (Clerk Pro) and **$275** (Firebase Identity Platform), with Auth0 moving to a custom tier above 30,000. This guide sets out each provider's December 2026 pricing, what counts as an active user and the add-ons that turn a cheap headline into a bigger bill. All figures were checked on **22 December 2026** against each vendor's own pricing pages, linked at the end. Prices are US dollars before tax.

## The four providers at a glance

| Provider | Free tier | Entry paid plan (monthly billing) | Included in the paid plan | Overage |
| --- | --- | --- | --- | --- |
| **Clerk** | Hobby: **50,000 MRU per app**, unlimited apps | **Pro $25/mo** ($20/mo billed annually) | 50,000 MRU per app; MFA, passkeys, no branding | $0.02 per MRU to 100k, $0.018 to 1M, $0.015 to 10M, $0.012 above |
| **Auth0** | Free: **25,000 MAU** | **Essentials $35/mo** up to 500 MAU; **Professional $240/mo** up to 500 MAU | More MAU is chosen on a slider; at 10,000 MAU: $700 (Essentials) / $1,600 (Professional) | Custom above 30,000 MAU ("custom tiers") |
| **Supabase** | Free: **50,000 MAU** (2 active projects; pauses after a week of inactivity) | **Pro from $25/mo** | **100,000 MAU**, one project, $10 compute credit covering a Micro instance | $0.00325 per MAU above 100,000 |
| **Firebase (Identity Platform)** | **50,000 MAU** free | Identity Platform pay-as-you-go (no fixed plan fee; standard Firebase Auth is free) | 50,000 MAU | $0.0055 per MAU to 100k, $0.0046 to 1M, $0.0032 to 10M, $0.0025 above |

## What counts as a "user": MAU, MRU and the fine print

- **Clerk — MRU.** Clerk counts a **retained user**: "a user counts as retained when they return at least 24 hours after signing up." The free tier is 50,000 MRU **per application**, and every plan allows unlimited applications.
- **Auth0 — External Active Users.** Anyone non-internal who "authenticated during a given month for a given tenant." MAU above the slider's top setting (30,000+) is custom.
- **Supabase — Monthly Active Users.** A user who signs in or refreshes their token during the billing cycle. Users who sign in through a third-party provider (Clerk, Firebase Auth, Auth0, AWS Cognito) count as **Third-Party MAUs** — same 50,000 free / 100,000 Pro quota, then $0.00325 each.
- **Firebase — Monthly Active Users.** Any account that has signed in within a given month. Inactive users are stored at no cost. Anonymous users are not counted as MAU if automatic clean-up is enabled.

## Clerk: 50,000 MRU free, then $0.02 a user

Clerk sells itself on prebuilt sign-in and user-management screens for React, Next.js and mobile apps. Its pricing has three tiers plus add-ons.

| Plan | Monthly | Annual (per month) | Included MRU per app | Dashboard seats |
| --- | --- | --- | --- | --- |
| **Hobby** | $0 | $0 | 50,000 | Up to 3 |
| **Pro** | **$25** | **$20** | 50,000 | Up to 3 |
| **Business** | **$300** | **$250** | 50,000 | 10 included, +$20/mo each |

**Hobby (free)** gives unlimited applications, up to 3 social connections, passwords, email codes and links, sign-in tokens, Web3 wallets, custom domain, a fixed 7-day session lifetime and 1-day application logs. It does **not** include passkeys, MFA, custom session length, removing Clerk branding or SMS codes.

**Pro** adds unlimited social connections, passkeys, biometric sign-in, MFA, SMS authentication, custom session length, 7-day logs, brand removal and 1 SSO connection per app. Extra MRU are charged in bands:

| Monthly retained users per app | Price per additional MRU/month |
| --- | --- |
| 50,001–100,000 | **$0.02** |
| 100,001–1,000,000 | **$0.018** |
| 1,000,001–10,000,000 | **$0.015** |
| 10,000,001+ | **$0.012** |

- **At 10,000 MRU:** Pro is **$25/month** (all inside the 50,000 included).
- **At 100,000 MRU:** $25 + 50,000 × $0.02 = **$1,025/month**.
- **At 1,000,000 MRU:** $25 + (50,000 × $0.02 = $1,000) + (900,000 × $0.018 = $16,200) = **$17,225/month**.

**Add-ons:**

- **SSO connections:** 1 included per app; 2–15 cost $75/month each, 16–100 $60, 101–250 $48.
- **Directory Sync:** 1 connection included; non-included connections are priced the same as SSO, and billing for Directory Sync connections starts **1 January 2027**.
- **Satellite domains:** $10/month each.
- **SMS codes:** US and Canada **$0.01 per SMS**; international at market rate.
- **B2B Authentication (enhanced):** $100/month or $85/month billed annually; 100 monthly retained organisations included, then $1 each.
- **Administration (unlimited impersonations):** $100/month or $85/month annual.
- **Clerk Billing:** 0.7% of billing volume on top of Stripe's own fees.
- **Protect:** free up to 10,000 checks a month, then $0.002 per check.

## Auth0: a 25,000-user free tier, then a price slider

Auth0's pricing page asks for three choices — B2C or B2B, monthly or yearly billing, and a monthly-active-user slider from 500 to 30,000+. The monthly-billing slider prices we read on 22 December 2026 were:

| Monthly active users | Essentials | Professional |
| --- | --- | --- |
| **500** | **$35/mo** | **$240/mo** |
| **10,000** | **$700/mo** | **$1,600/mo** |
| **20,000** | **$1,400/mo** | **$3,200/mo** |
| **30,000+** | Custom tiers | Custom tiers |

- **Free** covers up to **25,000 MAU** with 1 custom domain, 5 organisations, 1 enterprise connection, unlimited social connections, passwordless sign-in, passkeys, basic attack protection and community support.
- **Essentials** adds Pro MFA (OTP and Duo), role-based access control per organisation, 10 organisations, audit-log streaming, separate production and development environments and standard support.
- **Professional** adds custom database connections, enterprise MFA (phone, email, WebAuthn, push via the Guardian app), cross-app SSO, custom token exchange and enhanced attack protection. M2M tokens are an add-on.
- **M2M tokens:** 1,000 included on Free and Essentials, 5,000 on Professional.
- **Log retention:** 1 day on Free, 5 days on Essentials, 10 days on Professional, 30 days on Enterprise.
- **Enterprise** is quote-based with a 99.99% SLA, custom user and SSO tiers, private deployment options and advanced security add-ons.

Auth0's free tier is generous up to 25,000 MAU, but the self-service jump is steep: at **10,000 MAU**, Essentials costs **$700/month** and Professional **$1,600/month** — roughly 28× and 64× Clerk's Pro price for the same headcount.

## Supabase: database plus 50,000 auth users free

Supabase is an open-source Postgres platform; Auth is one part of it. If your app already wants Postgres, storage and auth from one vendor, its pricing is the simplest of the four.

| Plan | Price | Auth MAU included | Database and other limits |
| --- | --- | --- | --- |
| **Free** | $0 | **50,000 MAU** | 500 MB database, 5 GB egress, 1 GB file storage; 2 active projects; paused after 1 week of inactivity |
| **Pro** | From **$25/mo** | **100,000 MAU** | 8 GB disk per project, 250 GB egress, 100 GB file storage; first project included; $10/mo compute credits covering one Micro instance; 7-day backups |
| **Team** | From **$599/mo** | **100,000 MAU** | Adds SOC 2 / ISO 27001, SSO for the Supabase dashboard, 14-day backups, 28-day logs |
| **Enterprise** | Custom | Custom | Uptime SLAs, private Slack channel, premium support |

- **Overage:** **$0.00325 per MAU** above 100,000 (same for Third-Party MAUs). At 1,000,000 MAU that is $25 + 900,000 × $0.00325 = **$2,950/month**.
- **Spend cap:** the Pro plan has a spend cap **enabled by default**; you switch it off to pay for overages.
- **SAML 2.0 SSO:** not available on Free; on Pro and Team, 50 SSO MAU included, then **$0.015 per SSO MAU**.
- **Phone MFA:** $75/month for the first project, then $10/month per additional project.
- **Custom domain:** $10/month flat fee; **point-in-time recovery** $100/month per 7 days retention; **log drains** $60 per drain per project.
- **Compute:** Pro includes $10/month in compute credits — enough for one **Micro** instance (1 GB RAM, shared CPU). Larger instances (Small $15, Medium $60, Large $110, XL $210, up to 16XL $3,730) are billed hourly; additional projects start at $10/month.
- **Free plan caveat:** projects pause after a week of inactivity (fine for a prototype, not for production).

## Firebase Authentication: free email/social, Identity Platform for scale

Firebase has two layers:

1. **Firebase Authentication (standard):** email/password, social and anonymous sign-in carry **no MAU charge** on the Spark or Blaze plans. **Phone authentication** requires the Blaze plan and is billed per SMS sent.
2. **Firebase Authentication with Identity Platform:** an optional upgrade that adds MFA, blocking functions, multi-tenancy, SAML/OIDC and audit logging. It is billed per MAU at Google Cloud Identity Platform rates.

| Monthly active users (Tier 1: email, phone, anonymous, social) | Price per MAU |
| --- | --- |
| 0–50,000 | **Free** |
| 50,000–100,000 | **$0.0055** |
| 100,000–1,000,000 | **$0.0046** |
| 1,000,000–10,000,000 | **$0.0032** |
| 10,000,000+ | **$0.0025** |

- **At 100,000 MAU:** 50,000 × $0.0055 = **$275/month**.
- **At 1,000,000 MAU:** $275 + 900,000 × $0.0046 = **$4,415/month**.
- **SAML and OIDC users (Tier 2):** first **50** free, then **$0.015 per MAU** per project.
- **Phone and MFA SMS:** billed per SMS sent; the first **10 SMS a day** are not billed.
- Google's own examples: a consumer app with 225,000 MAU costs $850/month; an enterprise SaaS with 45,000 MAU costs **$0**; a hybrid service with 131,000 MAU costs $418/month.

## The cost at 10,000, 100,000 and 1,000,000 active users

Monthly billing for Clerk, Pro's list price for Supabase (which covers 100,000 MAU and one Micro instance), Identity Platform rates for Firebase. Auth0's slider prices are monthly-billing list prices; above 30,000 MAU it is custom.

| Active users | Clerk Pro | Auth0 Essentials / Professional | Supabase | Firebase Identity Platform |
| --- | --- | --- | --- | --- |
| **10,000** | **$25** | $700 / $1,600 | **$0** (Free) | **$0** |
| **50,000** | **$25** (50k included) | Custom slider above 30k | **$0** (Free) | **$0** |
| **100,000** | **$1,025** | Custom | **$25** (Pro) | **$275** |
| **1,000,000** | **$17,225** | Custom | **$2,950** | **$4,415** |

- **Up to 50,000 users, Supabase and Firebase are free** (and Clerk's Hobby is free to 50,000 MRU per app if you can live with its feature limits). Auth0's free tier stops at 25,000.
- **At 100,000 users**, Supabase Pro ($25) and Firebase ($275) are an order of magnitude cheaper than Clerk Pro ($1,025) on published self-service rates.
- **At one million users**, Supabase's $0.00325 per MAU is the lowest published rate of the four; Clerk's tiered $0.018 per MRU is the highest.
- **The table excludes** add-ons like SSO, directory sync, SMS, phone MFA, extra compute and seats — and for Auth0 anything above 30,000 users, which requires a quote.

## Add-ons and hidden lines

| Cost | Clerk | Auth0 | Supabase | Firebase |
| --- | --- | --- | --- | --- |
| **MFA** | Pro plan | Essentials (OTP/Duo) / Professional (phone, email, WebAuthn, push) | Basic MFA included; Phone MFA $75/mo + $10/project | Identity Platform |
| **SAML/SSO** | 1 connection included; extras $75/mo (2–15) | 1 enterprise connection on Free; plans include 10 organisations on Essentials/Professional | 50 SSO MAU included on Pro; $0.015/MAU after | 50 SAML/OIDC MAU free; $0.015/MAU after |
| **SMS** | $0.01/SMS US & Canada + market rate international | Add-on / per provider SMS pricing | Not listed on pricing page | Per SMS, first 10/day free |
| **Seats** | 3 dashboard seats on Pro; 10 on Business (+$20) | Admin/contributors: 3 on Free, unlimited on paid | Unlimited team members | Not a pricing unit |
| **B2B / organisations** | B2B add-on $100/mo or $85/mo annual | Organisations: 5 Free / 10 Essentials & Professional | Not listed | Multi-tenancy via Identity Platform |

## Which one fits

- **A small app that wants the best prebuilt UI and developer experience:** **Clerk Pro at $25/month** covers 50,000 MRU — excellent value until you pass 50,000 users, where $0.02 a user adds up quickly.
- **Already on Supabase / Postgres:** **Supabase Auth** is free to 50,000 MAU and $25 on Pro to 100,000 — the cheapest way to add auth to a Postgres app, with extra charges for SAML SSO and phone MFA.
- **Google Cloud shop or a mobile-first app:** **Firebase Authentication** is free for email/social up to 50,000 MAU with Identity Platform; above that $0.0055 per user is predictable and cheap — watch SMS costs.
- **Enterprise B2B SSO and compliance:** **Auth0** is the most expensive at scale on the slider, but its enterprise connections, organisations and add-on catalogue are designed for B2B SaaS with many corporate customers.

## Sources

- Clerk, [Pricing](https://clerk.com/pricing) — Hobby, Pro $25/$20, Business $300/$250, MRU definition, overage bands, SSO and Directory Sync add-ons (billing from 1 January 2027), SMS price, B2B, Administration, Billing and Protect add-ons; checked 22 December 2026.
- Auth0, [Pricing](https://auth0.com/pricing) — Free (25,000 MAU), Essentials and Professional slider prices at 500, 10,000 and 20,000 MAU with monthly billing, 30,000+ custom, MFA, M2M, log retention; checked 22 December 2026.
- Supabase, [Pricing](https://supabase.com/pricing) and [Billing on Supabase](https://supabase.com/docs/guides/platform/billing-on-supabase) — Free 50,000 MAU, Pro $25 with 100,000 MAU, Team $599, overage $0.00325, SAML SSO, phone MFA, compute and add-ons; checked 22 December 2026.
- Supabase, [Monthly Active Third-Party Users](https://supabase.com/docs/guides/platform/manage-your-usage/monthly-active-users-third-party) and [Monthly Active SSO Users](https://supabase.com/docs/guides/platform/manage-your-usage/monthly-active-users-sso) — MAU definitions and overage; updated 3 November 2026; checked 22 December 2026.
- Firebase, [Firebase Pricing](https://firebase.google.com/pricing) — standard Authentication and Identity Platform free allowances (50K MAU, 50 SAML/OIDC MAU); checked 22 December 2026.
- Google Cloud, [Identity Platform pricing](https://cloud.google.com/identity-platform/pricing) — Tier 1 and Tier 2 MAU rates, phone SMS, pricing examples; checked 22 December 2026.
- Our own guides: [AI app builders pricing: Lovable, Bolt, v0, Replit](/blog/ai-app-builders-lovable-bolt-v0-replit-2026/), [LLM gateway pricing December 2026](/blog/llm-gateway-pricing-december-2026-openrouter-portkey-cloudflare-vercel-litellm/), [Usage-based auth is not the only per-user cost — HR and payroll software pricing](/blog/hr-payroll-software-pricing-december-2026-gusto-rippling-deel-bamboohr-onpay/), [Project management and issue tracking pricing](/blog/project-management-issue-tracking-pricing-december-2026-linear-jira-asana-clickup-monday-basecamp/).
