---
title: "DMARC and email authentication monitoring pricing in December 2026: PowerDMARC from $8, OnDMARC from $9, URIports from $6, dmarcian from $19.99 and EasyDMARC from $35.99 — plus quote-only Valimail and Sendmarc"
description: "DMARC monitoring is sold by domains, email volume or reports, and seats, so the same job costs anywhere from about $1.20 to $40 a domain a month. On 26 December 2026 PowerDMARC's Basic plan was $8 a month (from $6.42 billed annually) for 5 domains and 50,000 compliant emails, rising to $250 for 2 million; Red Sift OnDMARC Express was from $9 a month billed annually for 4 domains and up to 1 million emails a month with 30 days of history; URIports Pebble was $6 a month billed annually ($72 a year) for 5 domains and 100,000 reports a month; dmarcian Basic was $19.99 a month billed annually ($239.88) for 2 domains and 100,000 messages, with a free non-business Personal plan; EasyDMARC DMARC Plus was $35.99 a month billed annually ($431.88) for 2 domains and 100,000 emails. Valimail and Sendmarc publish no price for paid plans. Here are the tiers, cost per domain, what each meter counts and the discrepancies. Checked 26 December 2026."
slug: dmarc-email-authentication-monitoring-pricing-december-2026-easydmarc-dmarcian-powerdmarc-ondmarc-valimail-sendmarc
date: 2026-12-26
tags: DMARC, email authentication, SPF, DKIM, email security, EasyDMARC, dmarcian, PowerDMARC, OnDMARC, URIports, Valimail, Sendmarc, SaaS pricing, December 2026
---

**DMARC monitoring tools do one job — read the reports mailbox providers send about your domain and show you who is sending email as you — but they meter it in four different ways: domains, emails, reports and seats.** On **26 December 2026** (checked 2026-12-26), **URIports Pebble** was **$6 a month billed annually ($72 a year)** for 5 domains and 100,000 reports a month; **PowerDMARC Basic** started at **$8 a month ($6.42 billed annually)** for 5 active domains and 50,000 compliant emails, rising to **$250 a month** for 2 million emails; **Red Sift OnDMARC Express** was **from $9 a month billed annually** for up to 4 domains and up to 1 million emails a month; **dmarcian Basic** was **$19.99 a month billed annually ($239.88 a year)** for 2 active domains and 100,000 messages; and **EasyDMARC DMARC Plus** was **$35.99 a month billed annually ($431.88 a year)** for 2 domains and 100,000 emails. **Valimail** and **Sendmarc** publish no price for their paid plans at all.

That means the same small business with two or three sending domains can pay as little as **about $1.20 a domain a month** (URIports or PowerDMARC) or **$18 a domain a month** on EasyDMARC Plus — and higher tiers climb to **$24.88–$33.27 a domain** on dmarcian Plus and Enterprise and **$40** on PowerDMARC's 2 million-email tier — with different history, volume allowances and features for the money. This guide sets out the published tiers, divides the price by the domain and volume caps so the plans can be compared, and flags where the vendors' own pages disagree.

## What you are actually buying

A DMARC monitor does not stop spoofed email by itself. It:

- **collects DMARC aggregate reports** (RUA) that mailbox providers send when someone sends mail claiming to be your domain;
- **identifies the sending sources** — your own mail server, your newsletter tool, your invoicing system, and any spoofer — and checks whether SPF and DKIM pass;
- **lets you manage DNS records** for DMARC, SPF, DKIM, and often MTA-STS, TLS-RPT and BIMI;
- **alerts you** to new or suspicious senders and gives you data to move your DMARC policy from `p=none` (monitor) to `p=quarantine` or `p=reject` (enforce).

Everything below is about the monitoring and management layer. The mailbox providers' own bulk-sender rules are a separate topic, and the "compliance" wording some vendors use in plan names refers to those provider requirements rather than to a UK regulator.

## Entry plans side by side

Prices are the vendors' published figures on 26 December 2026, in the currency shown. Monthly means month-to-month billing; annual means the monthly equivalent when paid yearly.

| Vendor | Entry plan | Monthly | Annual (per month) | Annual total | Domains | Volume a month | History | Free plan or trial |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **URIports** | Pebble | $7 | **$6** | **$72** | 5 | 100,000 reports (unlimited email volume) | 30 days | 1-month trial, no card |
| **PowerDMARC** | Basic (50k tier) | $8 | **$6.42** | **$77.04** | 5 active | 50,000 compliant emails | 1 year | Free personal plan; 15-day trial |
| **Red Sift OnDMARC** | Express | Not shown | **From $9** | **$108** | Up to 4 | Up to 1 million emails | 30 days | 14-day trial, no card |
| **dmarcian** | Basic | $24 | **$19.99** | **$239.88** | Up to 2 active | 100,000 messages | 3 months | Free Personal plan (non-business); 30-day trial |
| **EasyDMARC** | DMARC Plus | $44.99 | **$35.99** | **$431.88** | 2 | From 100,000 emails | 3 months | No free tier on the business pricing page |
| **Valimail** | Monitor | Free | Free | $0 | Not stated on the pricing page | Not stated | Not stated | Free Monitor plan |
| **Sendmarc** | Free Trial (Free Basic Reporting) | Free | Free | $0 | 1 | Up to 5,000 emails | 21 days | Listed as a free trial |

Users are **unlimited** on Red Sift OnDMARC Express and EasyDMARC Plus and Premium, **2** on PowerDMARC Basic and **1** on dmarcian Basic. URIports does not state a user number on its Pebble card; team access starts on Stone.

## PowerDMARC: priced by compliant email volume, five domains included

PowerDMARC's Basic plan includes **5 active domains, 2 platform users and one year of data history**, with unlimited inactive domains. You pick an email-volume tier; annual billing takes about 20% off.

| Basic volume tier | Monthly | Annual (per month) | Annual total | Cost per domain a month (annual) |
| --- | --- | --- | --- | --- |
| **50,000 compliant emails** | **$8** | **$6.42** | **$77.04** | **$1.28** |
| **100,000** | $15 | $12 | $144 | $2.40 |
| **200,000** | $45 | $36 | $432 | $7.20 |
| **500,000** | $120 | $96 | $1,152 | $19.20 |
| **2,000,000** | $250 | $200 | $2,400 | $40.00 |

- **Compliant emails only.** PowerDMARC says it charges for emails that pass DMARC, not for spoofed or invalid mail sent in your name. It counts compliant email sent to external recipients; internal mail usually is not counted.
- **What Basic includes:** hosted DMARC and BIMI, hosted MTA-STS and TLS-RPT, a built-in AI agent, an MCP server for AI tools, API access (1,500 calls and 5 API keys a month on Basic), scheduled PDF reports and forensic (RUF) report processing.
- **What it does not include on Basic:** hosted SPF (PowerSPF, an add-on) and hosted DKIM (Enterprise only); reputation monitoring, real-time alerts, Google Postmaster and Microsoft SNDS integrations, and the inbox placement analyzer are Enterprise features.
- **Free plan and trial:** a free personal plan (1 active domain, 10,000 compliant emails, 10 days of history, 1 user) and a **15-day free trial** without a card.
- **Taxes:** PowerDMARC's FAQ says **taxes are included** in its prices — one of only two vendors here that is explicit about it.
- **Enterprise, API and Partner plans:** custom quotes; extra active domains above 5 also go through sales.

Our arithmetic gives PowerDMARC the lowest cost per domain at the 50,000-email tier ($1.28), but the cost per domain climbs quickly if you need more volume — at 2 million emails the same 5 domains cost $40 each a month.

## dmarcian: two meters, a free non-business plan and an enterprise finish

dmarcian counts **active domains** (domains or subdomains that send legitimate email) and **DMARC-capable messages a month**; forwarded and fraudulent mail does not count. Inactive or parked domains are unlimited on every plan.

| Plan | Monthly | Annual (per month) | Annual total | Active domains | Messages a month | Users | History |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Personal** | $0 | $0 | $0 | Up to 2 | 1,250 | 1 | 1 month |
| **Basic** | $24 | **$19.99** | **$239.88** | Up to 2 | 100,000 | 1 | 3 months |
| **Plus** | $240 | **$199** | **$2,388** | Up to 8 | 1,000,000 | 3 | 1 year |
| **Enterprise** | $600 | **$499** | **$5,988** | Up to 15 | 5,000,000 | Unlimited | Unlimited |
| **Custom** | Quote | Quote | Quote | Custom | Custom | Custom | Custom |

- **Personal is free but non-business only.** dmarcian says it audits Personal accounts and that an account holding a business domain will expire. Business use starts on Basic, with a **30-day trial** and no credit card.
- **Annual saving:** $4.01 a month on Basic (16.7%), $41 a month on Plus and $101 a month on Enterprise.
- **Feature steps:** alerts and forensic (RUF) reports start on Basic; IP safelisting and user access controls on Plus; **Domain Discovery, API access and single sign-on are Enterprise only**.
- **Prices exclude taxes.** dmarcian states USD prices with parity for CAD and EUR on its regional instances.
- **Both meters apply.** Two domains sending a million messages a month need Plus, not Basic; a company with one domain and three sending subdomains has four active domains, which is past Basic's cap of 2.

## EasyDMARC: two self-serve tiers, unlimited users

EasyDMARC's business pricing page lists two published plans and two custom ones.

| Plan | Monthly | Annual (per month) | Annual total | Domains | Volume a month | History | Users | Notable extras |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **DMARC Plus** | $44.99 | **$35.99** | **$431.88** | 2 | From 100,000 emails | 3 months | Unlimited | 36+ integrations |
| **DMARC Premium** | $89.99 | **$71.99** | **$863.88** | 4 | From 100,000 emails | 1 year | Unlimited | AI agents, proactive alerts, EasySPF, email support, dedicated CS manager (annual only) |
| **Deliverability** | Custom | Custom | Custom | Up to unlimited | Custom | Up to 3 years | Unlimited | DNS Manager, sender insights, delivery analytics, reputation monitoring, inbox placement tests, email investigation |
| **Enterprise: Email Trust** | Custom | Custom | Custom | Up to unlimited | Custom | Up to 3 years | Unlimited | Threat intelligence, SSO, API access, audit logs, dedicated engineer |

- **Unlimited users on every tier** is EasyDMARC's main structural difference from dmarcian and PowerDMARC.
- **Annual billing is exactly 20% off** ($44.99 → $35.99 and $89.99 → $71.99).
- **API access, SSO and audit logs sit on Enterprise**, not Plus or Premium; the dedicated customer success manager on Premium comes with annual billing only.
- **No free tier is shown on the business pricing page** read on 26 December 2026. Third-party guides still describe a free personal tier (1 domain, 1,000 emails, 14 days of history); it is not on the page we read, so do not budget on it.
- Volume above the starting 100,000-email tier and more than four domains are quoted by sales, not published.

## Red Sift OnDMARC: one published price, everything else by quote

OnDMARC publishes a single self-serve price. **Express starts at $9 a month billed annually** (the page shows only the annual figure; third-party trackers quote $12 a month if billed monthly) and includes:

- **up to 4 domains**, **up to 1 million emails a month**, **30 days of data history**, up to **10 SPF lookups** and **unlimited platform users**;
- dynamic management of DMARC, SPF, DKIM, MTA-STS, TLS-RPT and BIMI, the Investigate tool, 2FA, and email support;
- a **14-day free trial** with no credit card. OnDMARC supports payment in USD, EUR, GBP and AUD.

Above Express, **Essentials, Enterprise and Premier** are all "contact us": 25 active sender domains (upgradable) on Essentials and Enterprise, 50 on Premier, unlimited email volume, unlimited parked domains, one year of history and unlimited SPF lookups.

**A conflict to flag:** the OnDMARC pricing page lists forensic reporting, API access, smart alerts and Event Hub in the "Core features" block shown on every plan, including Express. A third-party plan breakdown published in December 2026 says Express **excludes** forensic reporting, API, smart alerts, Event Hub, role-based access control and SAML/SSO. The vendor page is ambiguous about which features are in Express; ask OnDMARC in writing before relying on API or forensic reports on the $9 plan.

## URIports: a flat $1.20 a domain a month on every tier

URIports prices by **reports a month** rather than emails, and leaves email volume unlimited. The USD pricing page shows:

| Plan | Monthly | Annual (per month) | Annual total | Domains | Reports a month | History |
| --- | --- | --- | --- | --- | --- | --- |
| **Pebble** | $7 | **$6** | **$72** | 5 | 100,000 | 30 days |
| **Stone** | $33 | **$30** | **$360** | 25 | 500,000 | 30 days |
| **Mountain** | $133 | **$120** | **$1,440** | 100 | 2,500,000 | 90 days |
| **Himalaya** | $530 | **$480** | **$5,760** | 400 | 10,000,000 | 90 days |
| **Sand** (personal and hobby) | — | — | **$15 a year** | 3 | 10,000 | Not stated |

- **Every standard tier works out at $14.40 a domain a year, or $1.20 a domain a month** at its domain cap (our arithmetic). The tiers simply scale domains and reports together.
- On Stone and above you can add **10 domains for $12 a month**.
- **Push notifications, custom block rules, DNS monitor, hosted MTA-STS and certificate monitor** are listed from Stone onward; Pebble lists push notifications and custom block rules, with DNS monitor and hosted MTA-STS as an optional add-on (+$6 a month on the page).
- **One-month free trial, no payment details.** A European (EUR) page shows the same plans in euro (€6 monthly, €5 annual for Pebble per third-party listings); the USD page we read is the one quoted here.

## Quote-only: Valimail and Sendmarc

**Valimail** publishes only its free plan. **Monitor** is free, with **5 users**, **10 SPF lookups** and "limited" automated DMARC; the pricing page does not state a domain or volume limit. The paid **Enforce** tiers — Starter, Premium, Enterprise — each read **"Contact us for custom pricing"**, and the BIMI add-on, Amplify, is also quote-only. Third-party web archives show Enforce Starter listed as "starting at $5,000/year" until September 2026; the figure was gone from the live page by October 2026, so treat $5,000 as history, not a current price. Valimail says a quote depends on email volume, domains and subdomains, sending services and organisation size.

**Sendmarc** publishes a free trial ("Free Basic Reporting": **1 domain, up to 5,000 emails a month, 21 days of data history, 1 portal user**, aggregate reports and 2FA, with DMARC configuration only). Its paid plans — **Premium**, **Microsoft, Google & Yahoo Compliance**, and **Enterprise & Government** — all say **"Get a quote"** and list unlimited emails, domains, data history and portal users. On the pricing page the Compliance plan repeats Premium's feature list word for word, so ask what it adds. The MSP platform is also quote-only. No price, currency or billing period is shown.

## Cost per domain, and what the meters count

Dividing the annual-billing price by the plan's domain cap gives the cost per domain a month. Every number in this table is **our arithmetic** from the vendors' published prices.

| Vendor and plan | Annual total | Domains at the cap | Cost per domain a year | Cost per domain a month |
| --- | --- | --- | --- | --- |
| **URIports Pebble** | $72 | 5 | $14.40 | **$1.20** |
| **URIports Stone** | $360 | 25 | $14.40 | **$1.20** |
| **URIports Mountain** | $1,440 | 100 | $14.40 | **$1.20** |
| **URIports Himalaya** | $5,760 | 400 | $14.40 | **$1.20** |
| **PowerDMARC Basic (50k)** | $77.04 | 5 | $15.41 | **$1.28** |
| **Red Sift OnDMARC Express** | $108 | 4 | $27.00 | **$2.25** |
| **PowerDMARC Basic (100k)** | $144 | 5 | $28.80 | **$2.40** |
| **dmarcian Basic** | $239.88 | 2 | $119.94 | **$10.00** |
| **EasyDMARC Plus** | $431.88 | 2 | $215.94 | **$18.00** |
| **EasyDMARC Premium** | $863.88 | 4 | $215.97 | **$18.00** |
| **dmarcian Plus** | $2,388 | 8 | $298.50 | **$24.88** |
| **dmarcian Enterprise** | $5,988 | 15 | $399.20 | **$33.27** |
| **PowerDMARC Basic (2M)** | $2,400 | 5 | $480.00 | **$40.00** |

Why the numbers are not like-for-like:

- **Volume meter.** PowerDMARC and EasyDMARC count **emails** sent as your domain (PowerDMARC only compliant ones; EasyDMARC "from 100,000 emails"); dmarcian counts **DMARC-capable messages** (forwarded and fraudulent mail excluded); URIports counts **reports** received and leaves email volume unlimited; OnDMARC allows up to 1 million emails a month on Express.
- **Domain meter.** dmarcian counts active **domains and subdomains** that send legitimate mail; a company with one domain and three sending subdomains is on four active domains, past Basic's cap. PowerDMARC counts active domains and leaves inactive ones unlimited; URIports and EasyDMARC use domains as listed.
- **History.** 30 days on OnDMARC Express and URIports Pebble and Stone; 3 months on dmarcian Basic and EasyDMARC Plus; 1 year on PowerDMARC Basic, dmarcian Plus and EasyDMARC Premium; unlimited or up to 3 years on the top tiers.
- **Seats.** Unlimited on OnDMARC Express and EasyDMARC; 2 on PowerDMARC Basic; 1 on dmarcian Basic; team access from URIports Stone.

## Discrepancies and not published

1. **OnDMARC Express feature list.** The pricing page lists forensic reporting, API access, smart alerts and Event Hub as core features on every plan, while a December 2026 third-party breakdown says Express excludes them. Confirm with Red Sift before choosing Express for API or forensic reports.
2. **OnDMARC monthly price.** The page shows only "Starting at $9 per month / billed annually"; a $12 monthly figure appears only in third-party trackers.
3. **Valimail's old $5,000 floor.** Enforce Starter showed "starting at $5,000/year" in web archives until September 2026; by 9 October 2026 the live page read "Contact us for custom pricing". No current price is published.
4. **Sendmarc's plans are not differentiated on the page.** Premium, the Microsoft/Google/Yahoo Compliance plan and Enterprise & Government all list unlimited emails, domains, history and users, and the Compliance card repeats Premium's text word for word.
5. **EasyDMARC's free tier.** Third-party guides describe a free personal tier; the business pricing page we read lists only Plus, Premium, Deliverability and Enterprise.
6. **Deterministic taxes.** PowerDMARC says taxes are included; dmarcian says its prices exclude taxes; EasyDMARC, OnDMARC and URIports do not say on the pages we read.
7. **Custom tiers publish nothing.** EasyDMARC Deliverability and Enterprise, PowerDMARC Enterprise, API and Partner, dmarcian Custom, URIports above 400 domains, Valimail Enforce and Sendmarc paid plans are all quote-only. Any budget for more than 4–15 domains should be built on a written quote.

## Which option fits which job

- **One or two domains, low volume, cheapest per domain:** URIports Pebble ($72 a year for 5 domains, 100,000 reports a month) or PowerDMARC Basic at the 50,000-email tier ($77.04 a year for 5 domains).
- **A few domains and up to a million emails a month, with unlimited users:** Red Sift OnDMARC Express at $108 a year — the most generous entry-tier volume in this group — if you can live with 30 days of history and confirm the feature list.
- **Small business that wants a free non-business monitor first:** dmarcian Personal (2 domains, 1,250 messages, 1 month) or Valimail Monitor (5 users, 10 SPF lookups).
- **Two domains with a year of history and unlimited users:** EasyDMARC DMARC Plus at $431.88 a year; dmarcian Basic at $239.88 is cheaper per year but covers only 2 domains, 3 months of history and 1 user.
- **Many domains:** URIports scales at a flat $1.20 a domain a month up to 400 domains on Himalaya; dmarcian Plus and Enterprise cap at 8 and 15 active domains before Custom.
- **Enterprise features (SSO, API, domain discovery, threat intelligence):** dmarcian Enterprise ($5,988 a year), EasyDMARC Enterprise, PowerDMARC Enterprise, or a quote from Valimail or Sendmarc.

## Sources

- URIports, [Pricing](https://www.uriports.com/pricing) — Pebble $7/$6, Stone $33/$30, Mountain $133/$120, Himalaya $530/$480, Sand $15/year, domains, reports, history, add-on domains at $12 a month for 10, save 10% annual, one-month free trial; checked 2026-12-26.
- PowerDMARC, [PowerDMARC Pricing](https://powerdmarc.com/power-dmarc-pricing-policy/) — Basic $8/$6.42 (50k) to $250/$200 (2M), 5 active domains, 2 users, 1 year history, taxes included, free personal plan, 15-day trial, 1,500 API calls and 5 API keys on Basic, Hosted SPF add-on, Enterprise custom; checked 2026-12-26.
- dmarcian, [Pricing](https://dmarcian.com/pricing/) — Personal $0, Basic $24/$19.99, Plus $240/$199, Enterprise $600/$499, domains, messages, users, history, feature steps, taxes excluded, 30-day trial, CAD/EUR parity; checked 2026-12-26.
- EasyDMARC, [Business Packages](https://easydmarc.com/pricing/businesses) — DMARC Plus $44.99/$35.99, Premium $89.99/$71.99, Deliverability and Enterprise custom, 2/4 domains, starting from 100,000 emails, 3 months/1 year history, unlimited users, API/SSO/audit logs on Enterprise, CSM annual only on Premium; checked 2026-12-26.
- Red Sift, [OnDMARC Pricing](https://redsift.com/pulse-platform/ondmarc/pricing) — Express from $9 a month billed annually, up to 4 domains, up to 1m monthly emails, 30 days history, 10 SPF lookups, unlimited users, 14-day trial, USD/EUR/GBP/AUD, Essentials/Enterprise/Premier contact us; checked 2026-12-26.
- Valimail, [Pricing](https://www.valimail.com/pricing/) — Monitor free (5 users, 10 SPF lookups, limited automated DMARC), Enforce Starter/Premium/Enterprise and Amplify "contact us for custom pricing"; checked 2026-12-26.
- Sendmarc, [Pricing](https://sendmarc.com/pricing-page/) — Free Trial (1 domain, 5k emails, 21 days, 1 user), Premium, Microsoft, Google & Yahoo Compliance and Enterprise & Government "Get a quote", unlimited emails/domains/history/users on paid plans; checked 2026-12-26.
- Third-party references, flagged in the text: Palisade, [Valimail pricing](https://www.palisade.email/learning/valimail-pricing) (updated 13 November 2026) — confirms no published Enforce price and records the removed $5,000 Enforce Starter figure; Unspam, [Red Sift OnDMARC pricing](https://unspam.email/alternatives/ondmarc/pricing) (December 2026) — states Express excludes forensic reporting, API, smart alerts and Event Hub; dmarchECK, [DMARC monitoring pricing](https://dmarcheck.com/blog/dmarc-monitoring-pricing) (25 October 2026) — euro figures for URIports; Reachkit, [EasyDMARC pricing and review](https://reachkit.ai/directory/tools/easydmarc) (November 2026) — describes a free tier and 14-day trial; checked 2026-12-26.

## Related guides

More email and infrastructure subscription pricing: [Email marketing platforms](/blog/email-marketing-pricing-december-2026-mailchimp-kit-beehiiv-mailerlite-brevo/), [transactional email APIs](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [email verification tools](/blog/email-verification-pricing-december-2026-zerobounce-emailable-millionverifier-kickbox-bouncer/), [email hosting](/blog/business-email-hosting-pricing-december-2026-zoho-mail-fastmail-proton-google-workspace-microsoft-365/), [domain registrar and DNS pricing](/blog/domain-registrar-dns-pricing-december-2026-cloudflare-porkbun-namecheap-godaddy/) and [shared web hosting](/blog/shared-web-hosting-pricing-december-2026-hostinger-ionos-20i-krystal-siteground-dreamhost-kinsta/).
