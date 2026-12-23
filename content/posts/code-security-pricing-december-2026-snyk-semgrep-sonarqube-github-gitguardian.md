---
title: "Code security and secret scanning in December 2026: Snyk Team from $25 a month, Semgrep Teams $30 per contributor, SonarQube Team $34 for 100k lines, GitHub Secret Protection $19 and Code Security $30 per committer — and what GitGuardian does not publish"
description: "Five application-security platforms, four different meters. Snyk's Team plan is $25 a month flat for up to 10 developers with 100 projects and 1,000 Snyk Code tests; its Enterprise plan bills credits at $1 each (Code and Open Source cost 1 credit per active contributor per day, about $30 a month). Semgrep Teams starts at $30 per contributor a month for Code or Supply Chain, $15 for Secrets. SonarQube Team starts at $34 a month for 100,000 lines of private code, with Gitar AI code review at $20 per user a month billed annually. GitHub charges $19 per active committer for Secret Protection and $30 for Code Security, with public repos free. GitGuardian's free tier covers 25 developers but its paid Growth and Enterprise tiers are quote-only. Here is a 10-developer team priced out five ways."
slug: code-security-pricing-december-2026-snyk-semgrep-sonarqube-github-gitguardian
date: 2026-12-23
tags: code security, SAST, SCA, secrets scanning, Snyk, Semgrep, SonarQube, GitHub Advanced Security, GitGuardian, pricing, December 2026
---

**Application-security tools look similar in a demo but are priced on four different meters: a flat monthly fee per team, a fee per contributor, a fee per 1,000 lines of code, or a fee per active committer.** For a **10-developer team**, Snyk's Team plan is **$25 a month flat**, Semgrep Teams is **$30 per contributor a month** for code or supply-chain scanning, SonarQube Team starts at **$34 a month** for 100,000 lines of private code, and GitHub charges **$19 per active committer** for Secret Protection and **$30** for Code Security — **$490 a month** for both. GitGuardian's free tier covers 25 developers, but its paid tiers are quote-only.

Everything below was checked on **23 December 2026** on each vendor's own pricing page and GitHub's billing documentation. Prices are in US dollars, billed monthly unless stated, and exclude tax. Free tiers are included because for a small product they often decide the bill.

## The price list at a glance

| Vendor | Product | Free tier | Paid entry price | Billing unit | Main paid features |
| --- | --- | --- | --- | --- | --- |
| **Snyk** | Code (SAST), Open Source (SCA), IaC, Container, Secrets | **$0** — 5 projects; 100 Snyk Code tests, 200 Open Source tests, 300 IaC tests, 100 Container tests a month | **Team from $25/mo** (billed monthly) | Flat per month for teams of up to 10 developers | 100 projects; 1,000 Snyk Code tests/mo; Jira integration; next-business-day support; up to 10 developers |
| **Semgrep** | Code (SAST), Supply Chain (SCA), Secrets, AI triage and autofix | **$0** — up to 10 contributors and 10 repositories; 60 AI credits; Code and Supply Chain $0 | **Teams from $30/mo per contributor** (Code or Supply Chain); **Secrets $15/mo per contributor** | Per contributor | 500 private repositories max; 20 AI credits per developer a month; SSO; Pro rules; cross-file analysis |
| **Sonar** (SonarQube) | Code quality, SAST, AI code review (Gitar), Advanced Security add-on | **$0** — private projects up to 50k lines of code; public open-source repos free; free IDE extension and CLI | **Team starts at $34/mo** for up to 100k lines of code | Lines of code in private projects | Team plan for under 50 developers; 35+ languages; 14-day trial; Advanced Security included in the trial; Gitar AI Code Review $20/user/mo billed annually |
| **GitHub** (Advanced Security) | Secret Protection, Code Security (CodeQL, Dependabot, AI Scan) | **$0 on public repositories** — code scanning, secret scanning, push protection, dependency review | **Secret Protection $19; Code Security $30** per active committer/month | Per active committer | Needs a GitHub Team or GitHub Enterprise plan; metered monthly billing; AI Scan and agentic autofix use Code Security AI credits |
| **GitGuardian** | Secrets detection and non-human identity security | **$0** — up to 25 developers; unlimited real-time scanning; up to 500 historical detections; 10,000 API calls/mo | **Quote only** (Growth and Enterprise) | Per developer/seat, not published | Growth adds CI/CD and container monitoring, endpoint protection, remediation playbooks, AI risk scoring, SSO/SCIM, up to 10 teams; Enterprise adds unlimited public monitoring, NHI governance and self-hosting |

## Snyk: $25 a month flat, then credits at $1 each

Snyk's self-serve pricing has two products, and the split matters.

**Free ($0):** 5 projects, with separate monthly test limits for each scanner — Snyk Code (SAST) 100 tests, Snyk Open Source 200 tests, Snyk Infrastructure as Code 300 tests and Snyk Container 100 tests.

**Team (from $25 a month, billed monthly):** for development teams of **up to 10 developers**, 100 projects, **1,000 Snyk Code tests a month**, Jira integration and next-business-day support. Snyk counts a "contributing developer" as someone who has made a commit to a private repository it monitors in the **last 90 days**; public open-source contributions do not count.

**Enterprise (credit-based):** Snyk's newer Enterprise platform bills in credits where **1 credit = $1**, and each capability has a daily credit rate:

| Snyk capability | Billing unit | Credits per unit | Monthly equivalent at 30 days |
| --- | --- | --- | --- |
| Code (SAST) | Active contributor per day | 1.0 | About $30 per contributor |
| Open Source (SCA) | Active contributor per day | 1.0 | About $30 per contributor |
| Infrastructure as Code | Active contributor per day | 0.33 | About $9.90 per contributor |
| Secrets | Active contributor per day | 0.66 | About $19.80 per contributor |
| Container | Monitored image per day | 0.33 | About $9.90 per image |
| API and Web (DAST) | Provisioned target per day | 3.0 | About $90 per target |
| Evo AI-SPM | Active contributor per day | 0.66 | About $19.80 per contributor |
| Evo ADS — coding agent security | Active machine per day | 1.0 | About $30 per machine |
| Evo COS — AI pentesting | Assessment | 4,000 | $4,000 per assessment |

Unused credits expire at the end of the contract term. The AI capabilities (AI pentesting, coding-agent security) are not on the Free or Team plans — they require an Enterprise platform subscription.

## Semgrep: $30 per contributor, $15 for secrets

Semgrep sells three products separately on the Teams tier: **Code (SAST) at $30 per contributor a month**, **Supply Chain (SCA) at $30**, and **Secrets at $15**. That makes the arithmetic easy — and 50% more expensive if you want code plus secrets ($45 per contributor).

**Free Edition ($0):** up to **10 contributors** and **10 repositories**, 60 AI credits in total, Code and Supply Chain at $0 per contributor, public repositories unlimited, Pro rules, AI-powered detection and triage, and CI/CD deployment via Semgrep's own infrastructure.

**Teams (from $30 per contributor a month):** 500 private repositories maximum, 20 AI credits per developer a month, SSO, award support, cross-file analysis, custom rules.

**Enterprise (custom):** 50 AI credits per developer a month, unlimited repositories, on-premise source control support, custom CI/CD integrations, dedicated account manager and volume pricing.

Semgrep counts a contributor as someone who has made **at least one commit to your organisation's private repository** in the past 90 days — the same 90-day test as Snyk and GitHub.

## SonarQube: $34 a month for 100,000 lines

Sonar prices the SonarQube Cloud Team plan by **lines of code**, not by seat:

- **Free tier:** private projects up to **50,000 lines of code**, free forever; public OSI-licensed repositories free; SonarQube for IDE and CLI free.
- **Team (starts at $34 a month):** analysis of up to **100,000 lines of code**, for teams of **under 50 developers**, 35+ languages, EU or US data region, 14-day trial. Higher line-of-code tiers are available.
- **Gitar AI Code Review:** the page bundles it at **$20 per user a month, billed annually** (Core plan), unlimited public and private repositories.
- **Enterprise (over 50 developers):** SonarQube Enterprise plus add-ons. SonarQube Advanced Security (advanced SAST and SCA) is included in the Team trial but is an additional subscription; Enterprise features include SSO, SCIM, portfolios, OWASP and MISRA reporting, zero data retention and BYOK with LLMs.
- **Self-hosted SonarQube Server:** Developer, Enterprise and Data Center editions are priced per instance per year by lines of code.

Sonar's billing counts **only lines of code in private projects**; branches count at the size of the largest branch, not multiplied by number of analyses.

## GitHub: $19 for secrets, $30 for code, free on public repos

GitHub Advanced Security is now two products sold per **active committer**:

| Product | Price | What it adds on private repositories |
| --- | --- | --- |
| **GitHub Secret Protection** | **$19 per active committer/month** | Secret scanning across git history, pull requests, issues and wikis; push protection; validity checks and AI-detected unstructured secrets; custom patterns; dismissal and bypass controls; security insights |
| **GitHub Code Security** | **$30 per active committer/month** | CodeQL code scanning; Copilot Autofix; AI Scan for pull requests and repositories (uses AI credits); dependency review; Dependabot custom auto-triage; security campaigns |
| **Both** | **$49 per active committer/month** | Everything above |

On **public repositories**, code scanning, secret scanning, push protection and dependency review are free; AI Scan, agentic autofix and other AI features consume **Code Security AI credits** even on public repos. The licenses require a **GitHub Team or Enterprise** plan; Team organisations have been able to buy them without Enterprise since **1 April 2025**.

An **active committer** is someone with a commit pushed to a repository with that feature enabled in the last **90 days**; GitHub App bots are ignored. Billing is metered monthly, so the bill follows the number of committers that quarter.

## GitGuardian: free for 25 developers, quote-only after that

GitGuardian is the secrets specialist. Its **free Starter tier** is more generous on people than the others:

| Feature | Free | Growth | Enterprise |
| --- | --- | --- | --- |
| Price | **$0** | Quote only | Quote only |
| Developers | Up to **25** | Seat-based, price not published | Custom |
| Real-time internal secrets scanning | Unlimited | Yes — code, CI/CD, containers, custom | Yes |
| Historical scan detections | Up to 500 | Yes | Yes |
| Public secrets monitoring | No | Limited | Unlimited |
| API calls | 10,000/month | Higher | Custom |
| Repository scan size | 1 GB | 12 GB | 60 GB |
| Remediation, SSO, endpoint protection | No | Yes (endpoint protection included up to seat count) | Yes plus NHI governance and self-hosting |
| Teams | — | Up to 10 | Unlimited |

GitGuardian's paid prices are not on its pricing page; the tiers are "Custom" / "Let's talk". It counts a developer for internal monitoring as an active contributor who has committed in the last 90 days, and for public monitoring as anyone who has made a public commit on GitHub.

## A 10-developer team, priced five ways

Assumption: **10 active developers, 20 private repositories, about 100,000 lines of code**, monthly billing, no enterprise negotiation.

| Vendor and plan | Monthly cost | What that buys |
| --- | --- | --- |
| **Snyk Team** | **$25** | 100 projects; Code, Open Source, IaC and Container scanning; 1,000 Snyk Code tests/mo; up to 10 developers |
| **Semgrep Teams — Code only** | **$300** ($30 × 10) | SAST with 20 AI credits per developer; up to 500 private repos |
| **Semgrep Teams — Code + Secrets** | **$450** ($45 × 10) | SAST plus secrets detection |
| **SonarQube Team** | **$34** | Up to 100k lines of code, 35+ languages, 35+ developer team limit |
| **SonarQube Team + Gitar AI Code Review** | **$234** ($34 + $20 × 10, billed annually) | SonarQube plus AI pull-request review |
| **GitHub Secret Protection only** | **$190** ($19 × 10) | Secret scanning and push protection on private repos |
| **GitHub Code Security only** | **$300** ($30 × 10) | CodeQL, Autofix, dependency review |
| **GitHub both** | **$490** ($49 × 10) | Secrets plus code security, on top of the GitHub Team or Enterprise plan |
| **GitGuardian Growth** | Quote only | Secrets across code, CI/CD, containers, with endpoint protection |

The spread is the point: **$25 to $490 a month** for the same 10 developers depending on vendor and scope, before any enterprise tier. The cheap flat-rate Snyk Team plan is aimed at teams of up to 10 and 100 projects; Semgrep and GitHub scale per person; Sonar scales by codebase size.

## How the vendors define a billable developer

| Vendor | Definition on its pricing page |
| --- | --- |
| Snyk | A developer who has committed to a private repository monitored by Snyk in the last 90 days; public open-source contributions do not count |
| Semgrep | Someone who has made at least one commit to your organisation's private repository scanned by Semgrep in the past 90 days |
| GitHub | An active committer who has pushed a commit to a repository with Advanced Security enabled within the last 90 days; GitHub App bots ignored |
| GitGuardian | Internal: active contributor with a commit in the last 90 days; public monitoring: any publicly active developer on GitHub |
| Sonar | Not per developer: lines of code in private projects (largest branch counted once) |

## What is free and what is not

- **Public repositories** are cheap everywhere. GitHub gives code scanning, secret scanning, push protection and dependency review free on public repos; Semgrep's free edition allows unlimited public repos; Sonar is free for OSI-licensed public repos; Snyk's free trial is unlimited on open-source projects.
- **Private repositories** are where every vendor starts charging, and where the free tiers shrink: Snyk 5 projects, Semgrep 10 contributors and 10 repos, Sonar 50k lines, GitGuardian 25 developers.
- **AI features have their own meters.** Semgrep's AI credits (60 free, 20 per developer on Teams, 50 on Enterprise), GitHub's Code Security AI credits (AI Scan, agentic autofix) and Snyk's Evo capabilities on Enterprise are not included by default in the entry plans.
- **Container and DAST scanning** are extra on most plans. Snyk charges container scanning per monitored image on Enterprise and DAST per provisioned target; Semgrep sells Code, Supply Chain and Secrets separately.

## Sources

- Snyk, [Plans and pricing](https://snyk.io/plans/) — Free $0 (5 projects; Snyk Code 100, Open Source 200, IaC 300, Container 100 tests a month), Team from $25/month billed monthly for up to 10 developers (100 projects, 1,000 Snyk Code tests/month, Jira, next-business-day support), contributing-developer definition (commit to a private repo in the last 90 days), Enterprise credit rate card (1 credit = $1; Code 1.0, Open Source 1.0, IaC 0.33, Secrets 0.66, Container 0.33 per image/day, API and Web 3.0 per target/day, Evo AI-SPM 0.66, Evo ADS 1.0, Evo COS 4,000 credits per assessment), Evo not available on Free or Team; checked 23 December 2026.
- Semgrep, [Pricing and plans](https://semgrep.dev/pricing) — Free Edition (up to 10 contributors and 10 repositories, 60 AI credits, Code and Supply Chain $0, Pro rules, cross-file analysis, 35+ languages), Teams starting at $30 per month per contributor for Code or Supply Chain and $15 for Secrets (20 AI credits per developer per month, 500 private repos, SSO), Enterprise custom (50 AI credits, unlimited repos, on-prem SCM), contributor definition; checked 23 December 2026.
- Sonar, [Plans and pricing](https://www.sonarsource.com/plans-and-pricing/) — free tier for private projects up to 50k LOC and OSS repos; Team starts at $34 monthly for up to 100k LOC for under 50 developers, 14-day trial, 35+ languages and 35+ languages listed, EU or US data region; Gitar AI Code Review $20/user/month billed annually (Core plan); Advanced Security additional subscription; Enterprise over 50 developers; SonarQube Server priced per instance per year by LOC; checked 23 December 2026.
- GitHub, [Security plans: Secret Protection and Code Security](https://github.com/security/plans) — Secret Protection $19 per active committer/month, Code Security $30 per active committer/month, free public repositories, feature lists, AI credits for AI Scan and agentic autofix; checked 23 December 2026.
- GitHub Docs, [GitHub Advanced Security license billing](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security) — two SKUs, active committer defined by a commit pushed within the last 90 days, bots ignored, public repository features free, requires GitHub Team or Enterprise, metered monthly billing; checked 23 December 2026.
- GitHub Changelog, [GitHub Advanced Security is here for GitHub Team organizations](https://blog.github.com/changelog/2025-04-01-github-advanced-security-is-here-for-github-team-organizations/) (1 April 2025) — Team organisations can buy Secret Protection at $19 and Code Security at $30 per month per active committer without Enterprise; checked 23 December 2026.
- GitGuardian, [Plans and pricing](https://www.gitguardian.com/pricing) — free tier up to 25 devs, unlimited real-time scanning, 500 historical detections, 10,000 API calls/month, 1 GB repo scan; Growth and Enterprise "Custom" with 12 GB and 60 GB repo scanning, endpoint protection included up to seat count, AI risk scoring, SSO/SCIM up to 10 teams, unlimited public monitoring and NHI governance in Enterprise; developer definitions; checked 23 December 2026.

For the rest of the developer stack, see our guides to [AI code review tools](/blog/ai-code-review-coderabbit-greptile-graphite-2026/), [CI/CD runners](/blog/ci-cd-pricing-december-2026-github-actions-circleci-buildkite-gitlab-runners/), [authentication pricing](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [error tracking and logging](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/) and [uptime, SSL and cron monitoring](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/).
