---
title: "Pentest and bug bounty pricing 2027: HackerOne, Bugcrowd, Intruder"
description: "Most penetration testing and bug bounty platforms publish no price: HackerOne, Bugcrowd, Cobalt and Pentera quote, Intigriti and YesWeHack quote, and only Intruder and Detectify list plan prices. The public markers: Intruder Cloud $239 a month ($2,870 a year) and Pro $399 ($4,790), Detectify from €0 to €15,000 a year plus per-domain fees, pentest add-ons from $3,500 a test, Bugcrowd fixed test units at $5,000, $8,000 and $15,000, Cobalt's $3,500 Autonomous Pentest offer and Pentera at $120,000 a year on AWS Marketplace."
seo_desc: "Pentest and bug bounty pricing 2027: Intruder $239/$399 a month, Detectify €0–€15,000/yr, pentests from $3,500, Bugcrowd units $5k–$15k, HackerOne quote, Pentera $120,000/yr."
seo_title: "Pentest and bug bounty pricing 2027: what is actually public"
slug: penetration-testing-bug-bounty-platform-pricing-2027-hackerone-bugcrowd-intruder-cobalt-pentera-detectify
date: 2027-01-02
tags: saas pricing, penetration testing, bug bounty, security, hackerone, bugcrowd, intruder, cobalt, detectify, pentera
---

Penetration testing is sold in three different shapes, and only one of them comes with a price list. **Subscription scanners (Intruder, Detectify) publish plan prices; per-test and continuous pentest services (Cobalt, Intruder's pentest add-on, Bugcrowd's test units) publish some fixed prices; bug bounty and platform programmes (HackerOne, Bugcrowd, Intigriti, YesWeHack) publish nothing beyond occasional AWS Marketplace listings.** The result is that two quotes for "a pentest" — one for a managed engagement, one for a scanner subscription with an add-on test — can differ by an order of magnitude and cover different work.

This guide collects what is public as of **2 January 2027**, separates vendor-published figures from third-party reads of AWS Marketplace, and prices a realistic small-company programme.

## Quick Summary (TL;DR)

- **Only two vendors publish plan prices. Intruder runs a free tier plus Cloud at $239 a month ($2,870 a year) and Pro at $399 a month ($4,790), excluding VAT, and sells an AI web-app pentest from $3,500 per test. Detectify charges annual platform fees from €0 (Starter) to €2,500 (Standard), €5,000 (Professional) and €15,000 (Enterprise), with extra per-domain and per-target fees that are not published.**
- **HackerOne, Bugcrowd, Cobalt, Pentera (and Intigriti and YesWeHack) are quote-only.** Public markers: Bugcrowd's AWS Marketplace pen-test units at **$5,000 (Small), $8,000 (Medium) and $15,000 (Large)**, cloud $5,000 and mobile $8,000 or $13,000; Cobalt's **$3,500 per test** promotional Autonomous Pentest; Pentera **$120,000 for 12 months** on AWS Marketplace; HackerOne's platform listed at **$500,000 for a 12-month contract** on AWS Marketplace.
- **Bug bounty rewards are separate from the platform fee.** HackerOne says customers set their own reward table and a rewards service fee applies on top of the platform subscription, quoted per programme. For a small company, a scanner subscription plus one or two fixed-price pentests is usually far cheaper than a managed bounty programme; a bounty makes sense once you have enough public assets and researcher interest to justify the platform fee plus rewards. **Checked 2027-01-02.**

## What each provider publishes

| Provider | Model | Published price (read 2 January 2027) | What drives the bill |
| --- | --- | --- | --- |
| **HackerOne** | Platform editions Professional / Enterprise / Enterprise Plus, plus H1 Bounty and H1 Pentest | **Quote only** (AWS Marketplace listing: $500,000 for a 12-month platform contract) | Programme scope, assets, products activated, researcher rewards and rewards service fee |
| **Bugcrowd** | Bug bounty, managed VDP, pen test | **Quote**; AWS Marketplace pen-test units $5,000 / $8,000 / $15,000, cloud $5,000, mobile $8,000 or $13,000 | Fixed test units on a 12-month contract, rewards, triage |
| **Cobalt** | PTaaS; credits (1 credit = 8 hours of testing); Autonomous Pentest | **Quote** for Standard/Premium/Enterprise credit tiers; **Autonomous Pentest $3,500 per test** (limited-time offer) | Annual credit package, complexity, delivery speed |
| **Pentera** | Automated security validation platform | **Quote**; AWS Marketplace $120,000 for 12 months | Annual platform licence, listed dimensions |
| **Intruder** | Vulnerability scanner subscription + AI pentest add-on | **Free**; **Cloud $239/mo ($2,870/yr)**; **Pro $399/mo ($4,790/yr)**; Enterprise custom; **AI pentest from $3,500/test** (ex VAT) | Base fee plus fee per target; licence used for 30 days |
| **Detectify** | External attack surface and application scanning | **Starter €0**, **Standard from €2,500/yr**, **Professional from €5,000/yr**, **Enterprise from €15,000/yr** | Annual platform fee by users/teams plus unpublished per-domain and per-target fees |
| **Intigriti, YesWeHack** | Bug bounty / VDP | **Quote only** — no rate card found | Programme size, rewards, managed services |

"Quote only" means the vendor's pricing page showed no figure when read on 2 January 2027. The AWS Marketplace figures are third-party reads of the listings in late December 2026 (Invadel, pentestingcost.com, itbusinessdigest), not vendor pricing pages.

## Scanner subscriptions: Intruder and Detectify

### Intruder

Intruder's free plan gives weekly external vulnerability scans, cloud checks for one connected account, weekly container image scans for two images, three users and a 14-day trial of Cloud features with five licences. **Cloud** adds daily cloud and container checks, web app and API testing, monitoring on the top 10 ports, five AI investigation credits and integrations; **Pro** adds internal agent-based scanning, 10 cloud accounts, top 50 ports and 10 AI investigation credits; **Enterprise** is custom. Intruder charges a **base fee plus a small fee per target**; a licence is used each time you scan a target and stays used for 30 days. Set-up is monthly rolling or annual (annual saves 20% on the listed rates).

| Intruder plan | Listed monthly | Listed annual | Notes |
| --- | --- | --- | --- |
| Free | $0 | $0 | Weekly external scans, 3 users, 1 cloud account, 2 container images |
| **Cloud** | **$239/month** | **$2,870/year** | Web app and API testing, top 10 ports, 5 AI credits |
| **Pro** | **$399/month** | **$4,790/year** | Internal scanning, 10 cloud accounts, top 50 ports, 10 AI credits |
| Enterprise | Custom | Custom | All ports, unlimited cloud accounts, 50 AI credits |
| AI web application pentest | — | **From $3,500 per test** | Add-on, scoped and launched on the platform |

One caveat: on 2 January 2027 Intruder's pricing page rendered the plan names and features but the Cloud and Pro dollar figures appeared as placeholders; the $239/$2,870 and $399/$4,790 figures above were read from December 2026 renders (M2Toolkit 12 December 2026, Invadel 13 December 2026). Confirm them in the booking flow before budgeting. Prices exclude VAT.

### Detectify

Detectify publishes annual platform fees in euros, but the platform fee is not the whole cost: **Surface Monitoring is charged per domain, Application Scanning and API Scanning per target, and those unit prices are not on the page.**

| Detectify plan | Annual platform fee | Users and teams | Included |
| --- | --- | --- | --- |
| **Starter** | **from €0** | Up to 5 users, 1 team | REST and GraphQL API scanning, standard integrations, email support |
| **Standard** | **from €2,500** | Up to 10 users, 1 team | SSO (Okta, Ping, OneLogin, SAML), professional support |
| **Professional** | **from €5,000** | Unlimited users, 2 teams | Internal scanning in one environment, IP range discovery, all integrations, white-label reports, dedicated CSM, 1 internal agent |
| **Enterprise** | **from €15,000** | Unlimited users and teams | 3 internal agents, SLA, solutions engineer, quarterly business reviews |

Add-ons: **PCI ASV scanning €500 a year**, additional environments at a fee, and non-profits get 30% off. Detectify says its ASV scans are run by Clone Systems, not Detectify itself — check that company on the PCI SSC list if PCI compliance is the reason you are buying.

## Per-test and continuous pentest: Cobalt, Intruder, Bugcrowd

| Provider | Published price | What it buys | Billing notes |
| --- | --- | --- | --- |
| **Cobalt Autonomous Pentest** | **$3,500 per test** (limited-time offer) | Web application testing scoped in the Cobalt platform, findings in 24 hours with proof of exploit, Cobalt Core pentester oversight | Offer terms printed on the page: test must be initiated and completed before 31 December 2026; the page still displayed the offer on 2 January 2027 |
| **Intruder AI pentest** | **From $3,500 per test** | AI-powered web application pentest, alongside the scanner subscription | Starting price; scope sets the final figure |
| **Bugcrowd pen-test units** (AWS Marketplace) | **$5,000 Small, $8,000 Medium, $15,000 Large**; cloud $5,000; mobile $8,000 or $13,000 | Fixed pen-test units on a 12-month AWS Marketplace contract | Larger tests (up to "Plus Pen Tests") quoted |
| **Pentera** (AWS Marketplace) | **$120,000 for 12 months** | Annual automated security validation platform | One listed dimension; the page asks buyers to request a private offer |
| **HackerOne platform** (AWS Marketplace) | **$500,000 for a 12-month contract** | HackerOne platform access for 12 months | Bounty rewards and rewards service fee are separate; HackerOne's own site says pricing is scoped per programme |

### Cobalt's credit model

Cobalt sells **credits: one credit equals 8 hours of offensive security testing**, delivered through a mix of automation and human testers. Credits are sold in annual packages (Standard, Premium, Enterprise) that include scoping, testing, retesting and platform access. **Credits do not roll over into the next contract year**, but unlimited on-demand retesting is included throughout the term and additional credits can be bought mid-year. Because no per-credit price is published, the only public dollar figure is the $3,500 Autonomous Pentest offer.

## Bug bounty platforms: HackerOne, Bugcrowd, Intigriti, YesWeHack

Bug bounty pricing has three components, and only one of them is usually visible:

1. **Platform subscription or programme fee** — HackerOne sells Professional, Enterprise and Enterprise Plus editions and scopes the price to the programme; Bugcrowd quotes by programme; Intigriti and YesWeHack quote too. The only public numbers found were AWS Marketplace listings (HackerOne $500,000 for 12 months) and third-party estimates for HackerOne of roughly $20,000 to more than $200,000 a year — estimates that conflict and should not be combined into a forecast.
2. **Rewards paid to researchers** — set by the customer, approved payout by payout, paid directly to researchers; HackerOne says a rewards service fee applies to the bounty programme and is confirmed in the quote.
3. **Triage and managed services** — validation, programme management and reporting, quoted or included depending on the model.

What to ask every bounty vendor: whether the proposal covers a self-managed or platform-managed programme, whether triage and validation are included, whether the amount is a platform fee, a minimum annual commitment or a suggested reward budget, and what the exit terms are.

## A worked comparison for a small company

A SaaS company with five web applications wants an annual test plus continuous scanning. Using only published figures (and labelling third-party AWS reads):

| Approach | What it covers | Annual cost using public figures |
| --- | --- | --- |
| **Scanner subscription + AI pentest** (Intruder) | Continuous external, cloud and web scanning plus one AI pentest | **$2,870 (Cloud annual) + $3,500 = $6,370** (or $4,790 + $3,500 = $8,290 with Pro) |
| **External monitoring** (Detectify Standard) | Surface and application scanning for up to 10 users | **From €2,500 platform fee + per-domain and per-target fees** (unit prices not published) |
| **Fixed pen-test units** (Bugcrowd, AWS Marketplace) | One Medium and one Large test unit | **$8,000 + $15,000 = $23,000** on a 12-month contract |
| **Cobalt credits / Autonomous Pentest** | Managed pentest programme | **Quote**; single Autonomous Pentest at $3,500 while the offer lasts |
| **Automated validation platform** (Pentera) | Continuous automated validation | **$120,000 for 12 months** (AWS Marketplace listing) |
| **Bug bounty programme** (HackerOne, Bugcrowd) | Continuous researcher inflow plus triage | **Quote**; platform plus rewards plus rewards service fee |

For most small companies the left column is the pragmatic start: a scanner subscription for coverage between tests, one or two fixed-price pentests a year for depth, and a bounty programme only once there is enough public surface and researcher interest to justify the platform fee plus rewards.

## What the published figures do not include

- **Researcher rewards and triage** in bounty programmes, which sit outside the platform fee.
- **Per-domain and per-target fees** at Detectify, and Intruder's fee per target beyond the base fee.
- **VAT** (Intruder and Detectify quote before tax; Detectify prices are in euros, others in dollars).
- **Internal networks, remediation time and staff time** to act on findings.
- **Contract length**: Bugcrowd's units are on a 12-month AWS Marketplace contract; Cobalt credits are annual and do not roll over; Pentera's listing is for 12 months.

Compliance frameworks also shape what you buy: a SOC 2 or ISO 27001 audit will ask for evidence of testing, and vendors such as Intruder market their reports for exactly that. Our guides to [code security tools](/blog/code-security-pricing-december-2026-snyk-semgrep-sonarqube-github-gitguardian/), [SOC 2 and ISO 27001 compliance automation](/blog/soc-2-iso-27001-compliance-automation-pricing-december-2026-vanta-drata-secureframe-sprinto-scytale-scrut-strike-graph-thoropass-hyperproof-audit-cost/), [secrets management](/blog/secrets-management-pricing-december-2026-doppler-infisical-bitwarden-aws-azure-key-vault-google-secret-manager/), [authentication providers](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [web application firewalls](/blog/website-firewall-waf-malware-cleanup-pricing-december-2026-cloudflare-sucuri-wordfence-patchstack-aws-waf/) and [security awareness training](/blog/security-awareness-training-pricing-2027-knowbe4-huntress-riot-sosafe-hoxhunt-proofpoint-per-seat/) cover the rest of the security stack.

## What this comparison cannot tell you

It cannot give you a quote: HackerOne, Bugcrowd, Cobalt, Pentera, Intigriti and YesWeHack price per programme or scope. The AWS Marketplace figures are third-party reads in late December 2026 and can change; the Cobalt $3,500 offer's printed terms require the test to be initiated and completed before 31 December 2026 even though the page still showed it on 2 January 2027. Intruder's plan dollars were read in December 2026 renders because the 2 January page displayed placeholders. All prices exclude tax unless stated.

## Frequently Asked Questions

### How much does a penetration test cost in 2027?

Published fixed prices: **Intruder's AI web application pentest from $3,500 per test**, **Cobalt's Autonomous Pentest $3,500 per test** (limited-time offer), and **Bugcrowd pen-test units at $5,000 (Small), $8,000 (Medium) and $15,000 (Large)** on AWS Marketplace, with cloud $5,000 and mobile $8,000 or $13,000. Traditional managed pentests and Cobalt's credit tiers are quoted per scope.

### Does HackerOne publish its prices?

No. HackerOne sells Professional, Enterprise and Enterprise Plus editions plus H1 Bounty and H1 Pentest, scoped per programme, and says a rewards service fee applies to the bounty programme, confirmed in the quote. Its AWS Marketplace listing prices the platform at **$500,000 for a 12-month contract**; third-party estimates range from about $20,000 to more than $200,000 a year and conflict, so treat them as planning ranges only.

### How much does Intruder cost?

Intruder has a **free** tier (weekly external scans, three users) and lists **Cloud at $239 a month or $2,870 a year** and **Pro at $399 a month or $4,790 a year**, before VAT, with annual billing 20% cheaper. Cloud and Pro are a base fee plus a fee per target, a licence stays used for 30 days, and Enterprise is custom. The AI pentest add-on starts at $3,500 per test. Check the live page in the booking flow: on 2 January 2027 the dollar figures rendered as placeholders in one read.

### What does Detectify cost?

Detectify's annual platform fees are **€0 (Starter), from €2,500 (Standard), from €5,000 (Professional) and from €15,000 (Enterprise)**, by users and teams. Every plan also pays extra per domain for Surface Monitoring and per target for Application Scanning, which are not published on the pricing page. PCI ASV scanning adds €500 a year, and non-profits get 30% off.

### How much does Pentera cost?

Pentera does not publish a pricing page; its AWS Marketplace listing shows **$120,000 for 12 months**, one listed dimension, and asks buyers to request a private offer. The final price is negotiated.

### Are bug bounty rewards included in the platform fee?

No. HackerOne says customers set their own reward table and approve every payout, rewards are paid directly to researchers, and a **rewards service fee** applies to the bounty programme and is confirmed in the quote. Budget for three lines: platform subscription, researcher rewards and triage or managed services.

## Sources (all checked 2027-01-02)

- HackerOne, [H1 Pricing](https://www.hackerone.com/h1-pricing) — platform editions Professional, Enterprise and Enterprise Plus; H1 Bounty and H1 Pentest products; pricing scoped to the programme and not listed publicly; customers set reward tables, rewards paid directly to researchers, rewards service fee confirmed in the quote; read 2 January 2027.
- Intruder, [Pricing](https://www.intruder.io/pricing) — Free (weekly external scans, 3 users, 1 cloud account, 2 container images, 14-day trial with 5 licences); Cloud (DAST, top 10 ports, 5 AI credits); Pro (internal agent-based scanning, 10 cloud accounts, top 50 ports, 10 AI credits); Enterprise custom; AI web application pentests from $3,500 per test; base fee plus fee per target, licence used 30 days, annual plan saves 20%, prices exclude VAT; read 2 January 2027.
- Detectify, [Pricing](https://www.detectify.com/pricing/) — Starter from €0 (5 users, 1 team), Standard from €2,500 (10 users), Professional from €5,000 (unlimited users, 2 teams, 1 internal agent), Enterprise from €15,000 (unlimited, 3 agents, SLA); additional costs for assets, domains, environments and IP ranges; PCI ASV scanning €500 a year; 30% non-profit discount; read 2 January 2027.
- Cobalt, [Pentest Pricing](https://www.cobalt.io/platform/pricing) — Standard, Premium, Enterprise tiers quote-only; credits: 1 credit = 8 hours of testing, sold in annual packages, no rollover, unlimited on-demand retesting, extra credits available mid-year; Cobalt Autonomous Pentest $3,500 per test limited-time offer (must be initiated and completed before 31 December 2026); read 2 January 2027.
- Third-party: pentestingcost.com, [Penetration Testing Platform Pricing 2026](https://pentestingcost.com/penetration-testing-platform-pricing/) — prices read 9–26 December 2026: Bugcrowd AWS Marketplace pen-test units $5,000 Small, $8,000 Medium, $15,000 Large, cloud $5,000, mobile $8,000 or $13,000; Pentera $120,000 for 12 months (AWS Marketplace, read 9 December 2026); HackerOne platform $500,000 for a 12-month contract (AWS Marketplace, read 29 December 2026); Cobalt $3,500 offer still listed 1 January 2027; checked 2 January 2027.
- Third-party: Invadel, [Penetration Testing Platform Pricing 2026: What PTaaS Costs](https://invadel.com/blog/penetration-testing-platform-pricing/) — 13 December 2026: Intruder AI web app pentest from $3,500 per test; Cloud $239 a month ($2,870 a year); Pro $399 a month ($4,790 a year); Enterprise custom; checked 2 January 2027.
- Third-party: M2Toolkit, [12 Best Pentesting & Vulnerability Tools (2027)](https://www.m2toolkit.com/blog/best-penetration-testing-platforms) — 12–13 December 2026: Intruder Cloud USD 239/mo or 2,870/yr, Pro USD 399 or 4,790 (ex VAT, 20% off annual, 14-day trial with 5 licences, base fee plus per-target fee, licence used 30 days); Detectify platform fees and PCI ASV €500 a year; checked 2 January 2027.
- Third-party: itbusinessdigest, [What does penetration testing cost in 2027?](https://itbusinessdigest.com/penetration-testing-software-cost/) — 9 December 2026: Pentera AWS Marketplace $120,000/year; Cobalt Autonomous Pentest $3,500 per test promotional; Detectify tiers €0/€2,500/€5,000/€15,000; HackerOne and Bugcrowd quote-only; checked 2 January 2027.
- Third-party: Position is Everything, [Bug Bounty Platform Pricing 2027](https://www.positioniseverything.net/bug-bounty-platform-pricing/) — 16 December 2026: no vendor-verified 2027 rate card for HackerOne, Bugcrowd, Intigriti, YesWeHack or Cobalt; third-party HackerOne estimates of about $20,000 to more than $200,000 a year conflict and should not be combined; checked 2 January 2027.
