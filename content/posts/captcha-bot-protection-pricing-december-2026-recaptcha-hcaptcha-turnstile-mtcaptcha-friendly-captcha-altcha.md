---
title: "CAPTCHA and bot protection pricing in December 2026: Cloudflare Turnstile is free with no request cap, reCAPTCHA Premium is $8 flat up to 100,000 assessments, hCaptcha Pro $99 a month (annual) for 100,000, MTCaptcha $25, Friendly Captcha €9 for 1,000 requests"
description: "Bot protection prices in December 2026: reCAPTCHA Essentials is free to 10,000 assessments a month (per organisation), Premium is $8 flat for 10,001–100,000 and then $1 per 1,000, Enterprise commits to $1 per 1,000 for at least 12 months. hCaptcha Pro is $99 a month billed annually ($139 monthly) for 100,000 evaluations then $0.99 per 1,000. Cloudflare Turnstile's free plan has unlimited challenges with 20 widgets and 10 hostnames each. MTCaptcha runs $25–$145 a month (annual) for 300,000 to 2 million evaluations. Friendly Captcha starts at €9 for only 1,000 requests and ALTCHA Cloud at €47 for 15,000 verifications. Monthly cost at 10k, 100k, 500k and 1M checks, plus the pricing-page fine print. Checked 25 December 2026."
slug: captcha-bot-protection-pricing-december-2026-recaptcha-hcaptcha-turnstile-mtcaptcha-friendly-captcha-altcha
date: 2026-12-25
tags: CAPTCHA, bot protection, reCAPTCHA, hCaptcha, Cloudflare Turnstile, MTCaptcha, Friendly Captcha, ALTCHA, API pricing, December 2026
---

**In December 2026 one serious bot-protection product is completely free at any volume, and the paid market splits into a cheap flat tier and a per-check meter.** Cloudflare's **Turnstile** free plan allows unlimited challenges (up to 20 widgets, 10 hostnames per widget). Google's **reCAPTCHA Premium** charges a flat **$8 a month** for 10,001–100,000 assessments, then **$1 per 1,000**. **hCaptcha Pro** includes 100,000 evaluations for **$99 a month billed annually** ($139 monthly) and charges **$0.99 per extra 1,000**. **MTCaptcha** sells volume in flat blocks — $25 a month (annual) for 300,000 checks. **Friendly Captcha** and **ALTCHA** price much smaller allowances per euro.

That makes the choice less about which puzzle is best and more about your monthly volume and where the next tier starts. Below is every published plan and the cost of the same workload on each.

All figures were checked on **25 December 2026** (checked 2026-12-25) on each vendor's own pricing or documentation page; Google's tier comparison page was last updated 16 December 2026.

## Plans at a glance

| Provider | Free tier | First paid tier | Unit included | Overage | Enterprise |
| --- | --- | --- | --- | --- | --- |
| **Google reCAPTCHA (Fraud Defense)** | Essentials: free up to **10,000 assessments** a calendar month (per organisation, all sites and accounts) | Premium: **$8 flat** for 10,001–100,000 assessments a month (requires a billing instrument) | Assessments | **$1.00 per 1,000** above 100,000 | Fixed monthly commitment at **$1 per 1,000**, minimum 12 months |
| **hCaptcha** | Basic: free, traditional CAPTCHA | Pro: **$99/mo billed annually** ($139 monthly), includes **100,000 evaluations** a month | Evaluations | **$0.99 per additional 1,000** | Custom quote |
| **Cloudflare Turnstile** | **Free: unlimited challenges**, 20 widgets, 10 hostnames per widget | None | Challenges | No cap on the free plan | Contact sales (unlimited widgets, any hostname, off-label, 30-day analytics) |
| **MTCaptcha** | 10,000 evaluations a month, 1 domain | Core: **$25/mo billed annually** ($29 monthly) for **300,000** evaluations | Evaluations | No published overage — move tier; no throttling on Pro and above | Custom |
| **Friendly Captcha** | Free non-commercial: 1 domain, **1,000 requests** a month | Starter: **€9/mo** for 1 domain, 1,000 requests | Requests | Move tier | Custom (above 50,000 requests the only option) |
| **ALTCHA Cloud** | 30-day free trial (no free tier listed) | Cloud: **€47/mo**, 3 sites, up to **15,000** verifications a month (soft limit) | Verifications | Soft limit — service keeps working, they contact you | Not shown on the Cloud price list; self-hosted Sentinel from €99/mo |

## The same monthly volume, priced

Monthly cost, using annual billing where the vendor publishes it (hCaptcha Pro $99, MTCaptcha $25/$81/$145, ALTCHA at 10 months for 12 = "2 months free").

| Volume per month | reCAPTCHA Essentials / Premium | reCAPTCHA Enterprise | hCaptcha Pro (annual / monthly) | Cloudflare Turnstile | MTCaptcha (annual / monthly) | Friendly Captcha | ALTCHA Cloud |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **10,000** | **$0** (Essentials or Premium) | $10 | $99 / $139 | **$0** | **$0** (Free) | €200 (Advanced; Growth caps at 5,000) | €47 (Cloud, up to 15,000) |
| **100,000** | **$8** (Premium flat) | $100 | $99 / $139 | **$0** | **$25 / $29** (Core) | Quote (Enterprise) | €137 (Cloud Plus, up to 150,000) |
| **500,000** | **$408–$500** (Premium; see note) | $500 | $495 / $535 | **$0** | **$81 / $95** (Pro, 1M) | Quote | Quote (above Cloud Max 300,000) |
| **1,000,000** | **$908–$1,000** (Premium; see note) | $1,000 | $990 / $1,030 | **$0** | **$81 / $95** (Pro, 1M) | Quote | Quote |

**The reCAPTCHA Premium note:** Google's table reads "10,001–100,000 assessments: $8.00 flat fee" and "More than 100,000 assessments: $1.00 per 1,000 assessments". It does not spell out whether the $1 per 1,000 applies only to the assessments above 100,000 ("$8 + $400" at 500,000 = $408) or to the whole volume ("$500 at $1 per 1,000"). The range in the table shows both readings; ask for a quote or watch the first bill if you will exceed 100,000 a month.

## Cost per 1,000 evaluations

| Provider (plan) | At 100,000 a month | At 1,000,000 a month |
| --- | --- | --- |
| **Cloudflare Turnstile (Free)** | **$0.00** | **$0.00** |
| **reCAPTCHA Premium** | **$0.08** | $0.91–$1.00 |
| **MTCaptcha Core / Pro (annual)** | **$0.25** | **$0.081** |
| **hCaptcha Pro (annual)** | **$0.99** | **$0.99** |
| **ALTCHA Cloud Plus (monthly, 150,000 cap)** | **€1.37** | Not available on Cloud Max |
| **Friendly Captcha Advanced** | €4.00 at 50,000 (its top tier) | Quote only |

## Google reCAPTCHA: three tiers with very different billing

| Tier | Monthly cost | Commitment | What it includes |
| --- | --- | --- | --- |
| **Essentials** | Free up to **10,000 assessments** a calendar month | None | Network bot defense (4 levels), visual challenges, global fraud report, enterprise dashboard, iOS and Android SDKs |
| **Premium** | Requires a billing instrument: 0–10,000 free; **10,001–100,000 = $8.00 flat**; above 100,000 = **$1.00 per 1,000** | Monthly plus pay-as-you-go | Adds account defense, password defense, SMS defense, transaction defense (carding and chargeback detection), policy-based challenge and policy engine (up to 3 rules), basic explainability |
| **Enterprise** | Fixed monthly volume commitment at **$1 per 1,000 assessments** | Subscription, minimum **12 months** | Adds account takeover analytics, related accounts API, site-specific fraud report, attack investigation, advanced explainability, dedicated account management |

The **10,000 free assessments are per organisation**, aggregated across all accounts and all sites — not per site. Some Premium and Enterprise features (password defense, SMS defense, transaction defense) "require an extra assessment", which counts towards the volume.

## hCaptcha: 100,000 evaluations included, then $0.99 a thousand

| Plan | Monthly billing | Annual billing | Included | Overage |
| --- | --- | --- | --- | --- |
| **Basic** | Free | Free | Traditional CAPTCHA, bot protection | — |
| **Pro** | **$139/month** | **$99/month** ($1,188 a year; "Save 29% ($480 per year)") | **100,000 evaluations a month** | **$0.99 per additional 1,000** |
| **Enterprise** | Custom | Custom | Risk scores, passive (no-CAPTCHA) mode, APT mitigation, SLAs, SAML SSO, analytics and reporting APIs | Custom |

Pro adds the 99.9% passive mode (fewer than 0.1% of legitimate users see a challenge), custom themes, analytics and invisible mode; a 14-day Pro trial needs no payment and the account falls back to Free if not continued. One marketing claim on the page — that hCaptcha is "up to 50% more cost-effective than reCAPTCHA" — is footnoted as based on customer-reported comparison data; it is a vendor claim, not a published benchmark. On the list prices above, reCAPTCHA Premium is far cheaper below 100,000 assessments ($8 against $99), and at 1 million a month the two are close ($908–$1,000 against $990).

## Cloudflare Turnstile: $0, but check the widget and hostname limits

| | Free | Enterprise |
| --- | --- | --- |
| Price | **Free** | Contact sales |
| Widgets | Up to **20** per account | Unlimited |
| Challenges / verification requests | **Unlimited** | Unlimited |
| Hostnames | **10 per widget** | Up to **200 per widget** |
| Any-hostname widget (no preconfigured list) | No | Yes |
| Analytics lookback | 7 days | 30 days |
| Ephemeral IDs | No | Yes |
| Off-label (remove Cloudflare branding) | No | Yes |
| China | No | Yes |
| Accessibility | WCAG 2.2 AAA | WCAG 2.2 AAA |

Turnstile can be embedded on any site without routing traffic through Cloudflare. The free plan includes all three widget types (Managed, Non-interactive, Invisible) and pre-clearance support. The limits that can bite are **10 hostnames per widget** (a SaaS with custom subdomains runs out quickly) and **20 widgets per account** (20 × 10 hostnames is 200 hostnames in total on the free plan). Cloudflare adds that customers with Enterprise Bot Management or Enterprise Turnstile can have the widget limit raised.

## MTCaptcha: flat volume blocks, annual saving is 13.8%–14.7% not 15%

| Plan | Monthly | Annual (per month / per year) | Evaluations a month | Domains | History |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | $0 | 10,000 | 1 | 7 days |
| **Core** | $29 | **$25** / $300 | 300,000 | 1 | 30 days |
| **Pro** | $95 | **$81** / $969 | 1,000,000 | 3 | 90 days |
| **Business** | $170 | **$145** / $1,734 | 2,000,000 | 6 | Unlimited |
| **Enterprise** | Custom | Custom | Custom | Unlimited | Unlimited |

The page says "save 15% with yearly billing". The actual discounts are **13.8%** on Core ($29 to $25) and **14.7%** on Pro ($95 to $81) and Business ($170 to $145). Only **successful** CAPTCHA transactions count towards the quota (bot traffic and failures do not), and MTCaptcha says it will not throttle or block Pro, Business or Enterprise accounts that go over the quota in a spike. Every paid plan has a 30-day free trial without a credit card.

## Friendly Captcha: privacy-first, but very small request allowances

| Plan | Price | Protected domains | Requests a month |
| --- | --- | --- | --- |
| **Free (non-commercial)** | €0 | 1 | 1,000 |
| **Starter** | **€9/mo** | 1 | 1,000 |
| **Growth** | **€39/mo** | 5 | 5,000 |
| **Advanced** | **€200/mo** | 50 | 50,000 |
| **Enterprise** | Custom | Unlimited | Unlimited |

Starter, Growth and Advanced come with a 30-day trial; the page we checked shows euro monthly prices only (no annual toggle). A site doing 100,000 checks a month would have to talk to sales, because the highest self-serve plan stops at 50,000. Friendly Captcha's proof-of-work "no image labeling" approach and EU data centres are its selling points; the free non-commercial plan is the same as Starter.

## ALTCHA: Cloud tiers with soft limits, and a self-hosted option

| ALTCHA Cloud | Price a month | Sites | Verifications a month (soft limit) | Annual billing |
| --- | --- | --- | --- | --- |
| **Cloud** | **€47** | 3 | up to 15,000 | 2 months free (≈ €39.17/mo over 12) |
| **Cloud Plus** | **€137** | 10 | up to 150,000 | 2 months free (≈ €114.17/mo) |
| **Cloud Max** | **€187** | 50 | up to 300,000 | 2 months free (≈ €155.83/mo) |

Every Cloud plan has a 30-day trial, and the limits are soft: if you go over, the service keeps working and ALTCHA emails you. Blocked requests (bots or invalid requests) do not count towards the allowance. For self-hosting, **ALTCHA Sentinel** is licensed at **€99/month** (Professional: 3 instances, 10 accounts, 10 users, 50 API keys) or **€799/month** (Enterprise: unlimited, SSO, audit logs, Oracle/MS SQL/ClickHouse), with a 30-day trial; there is also a WordPress plugin from **€18.90/month**. Note the annual "2 months free" is a **16.7%** discount, not a straight percentage shown on the page.

## What is not on any public price list

Enterprise bot-management vendors such as DataDome, Arkose Labs and HUMAN don't publish self-serve prices; neither do the custom tiers of the six providers above. For a high-volume site paying per check, the arithmetic is usually: Turnstile free if the 20-widget and 10-hostname limits fit; reCAPTCHA Premium between 10,001 and 100,000 checks at $8; MTCaptcha Pro for 300,000 to 1 million; hCaptcha Pro when you want the 100,000-evaluation plan and passive mode without enterprise sales.

## Practical checks before choosing

1. **Count your actual events.** A CAPTCHA protected page view is one assessment, but a form that calls verification on submit only is one per submission — the difference between 5,000 and 500,000 a month.
2. **Check what counts.** reCAPTCHA counts all assessments (and some features use an extra one); MTCaptcha counts only successful ones; ALTCHA does not count blocked requests.
3. **Check free-tier aggregation.** reCAPTCHA's 10,000 free assessments are per organisation, not per site.
4. **Check hostnames and widgets.** Turnstile's free limit is 20 widgets × 10 hostnames; a multi-tenant app with custom domains may need Enterprise. 
5. **Check the pricing-page fine print.** reCAPTCHA's over-100,000 wording, MTCaptcha's "15%" and hCaptcha's "29%" are all worth checking against your invoice (the hCaptcha figure is right: $480 on $1,668 is 28.8%).
6. **Accessibility and privacy obligations.** Turnstile and MTCaptcha both state WCAG compliance; the EU-based options (Friendly Captcha, ALTCHA) market data residency as the main differentiator.

## Related guides

More infrastructure and security pricing: [uptime, SSL and cron monitoring pricing](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/), [authentication pricing (Clerk, Auth0, Supabase, Firebase)](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [email verification pricing](/blog/email-verification-pricing-december-2026-zerobounce-emailable-millionverifier-kickbox-bouncer/), [cookie consent platform pricing](/blog/cookie-consent-platform-pricing-december-2026-cookiebot-cookieyes-termly-iubenda-usercentrics-complianz/), [link shortener and QR code pricing](/blog/link-shortener-qr-code-pricing-december-2026-bitly-short-io-tinyurl-rebrandly-qr-tiger/) and [web scraping API costs](/blog/web-scraping-api-cost-firecrawl-apify-scrapingbee-browse-ai-2026/).

## Sources

- Google Cloud, [reCAPTCHA pricing](https://cloud.google.com/recaptcha/pricing) — Essentials free to 10,000; Premium billing instrument, 1–10,000 free, 10,001–100,000 $8.00 flat, above 100,000 $1.00 per 1,000; Enterprise fixed monthly volume commitment at $1 per 1,000, minimum 12-month subscription; 10,000 free assessments per organisation; some features require an extra assessment; checked 2026-12-25.
- Google Cloud documentation, [Compare features between Google Cloud Fraud Defense tiers](https://docs.cloud.google.com/recaptcha/docs/compare-tiers) (last updated 2026-12-16) — tier features, commitment terms, extra-assessment footnote; checked 2026-12-25.
- hCaptcha, [Pricing](https://www.hcaptcha.com/pricing) — Basic free; Pro $139 monthly / $99 annual ("Save 29% ($480 per year)"), 100,000 evaluations included, $0.99 per additional 1,000; 14-day trial; Enterprise custom; customer-reported comparison claim footnote; checked 2026-12-25.
- Cloudflare, [Turnstile plans](https://developers.cloudflare.com/turnstile/plans/) (via search result of the official docs) — Free: unlimited challenges, 20 widgets, 10 hostnames per widget, 7-day analytics, all widget types, WCAG 2.2 AAA; Enterprise: contact sales, unlimited widgets, 200 hostnames per widget, any-hostname, ephemeral IDs, off-label; checked 2026-12-25.
- Cloudflare, [Turnstile overview](https://developers.cloudflare.com/turnstile/) — widget types (Managed, Non-interactive, Invisible), works without Cloudflare CDN, pre-clearance; checked 2026-12-25.
- MTCaptcha, [Pricing](https://www.mtcaptcha.com/pricing/) — Free 10,000/1 domain; Core $29/$25 ($300/yr) 300,000; Pro $95/$81 ($969/yr) 1,000,000; Business $170/$145 ($1,734/yr) 2,000,000; Enterprise custom; 30-day trial; "save 15% with yearly billing"; plan feature table; checked 2026-12-25.
- MTCaptcha, [Plans and captcha transaction quota](https://docs.mtcaptcha.com/faq-captcha-plans-quota) — only successful transactions counted; no throttling on Pro/Business/Enterprise; checked 2026-12-25.
- Friendly Captcha, [Signup / plans](https://friendlycaptcha.com/signup/) — Starter €9 (1 domain, 1,000 requests), Growth €39 (5, 5,000), Advanced €200 (50, 50,000), Enterprise custom, free non-commercial 1 domain 1,000 requests; checked 2026-12-25.
- ALTCHA, [Pricing](https://altcha.org/pricing/) — Cloud €47/€137/€187, 3/10/50 sites, soft limits 15,000/150,000/300,000 verifications, 30-day trial, 2 months free annual; Sentinel Professional €99, Enterprise €799, support plans, WordPress from €18.90; blocked requests not counted; checked 2026-12-25.
