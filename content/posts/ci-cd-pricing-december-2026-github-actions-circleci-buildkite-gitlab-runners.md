---
title: "CI/CD pricing in December 2026: GitHub Actions' $12 to $300 included compute, CircleCI's 30,000 credits and $0.006 a minute, Buildkite's $0.004 vCPU-minute and GitLab's 400 free minutes — what 1,000 and 10,000 Linux build minutes cost"
description: "GitHub Actions gives Free accounts $12 of included compute a month ($18 on Pro and Team, $300 on Enterprise), then charges $0.006 a minute for a 2-core Linux runner. CircleCI's Free plan includes 30,000 credits — 6,000 minutes on a small Docker container or 3,000 on medium — and Performance sells more at $15 per 25,000 credits. Buildkite Pro is $30 per active user with 4,000 Linux vCPU minutes and hosted agents at $0.004 per vCPU minute. GitLab Free gives 400 compute minutes a month per top-level group; extra minutes are $10 per 1,000. Here are the per-minute rates, the seats and the totals for 1,000 and 10,000 minutes."
slug: ci-cd-pricing-december-2026-github-actions-circleci-buildkite-gitlab-runners
date: 2026-12-23
tags: CI/CD, SaaS pricing, GitHub Actions, CircleCI, Buildkite, GitLab CI, developer tools, cloud compute
---

CI platforms all advertise a free tier and then bill something different: **dollars of included compute**, **credits**, **vCPU minutes** or **compute minutes**. A "minute" on a 2-core Linux machine is not the same unit from one provider to the next, and several charge for the people as well as the compute.

This guide converts the four mainstream options — **GitHub Actions, CircleCI, Buildkite and GitLab CI/CD** — onto the same Linux workload and prices two teams: a two-developer project running **1,000 Linux build minutes a month**, and a ten-developer team running **10,000**. All figures were read from the vendors' own pricing and documentation pages on **23 December 2026**. Prices are in US dollars and exclude tax. Where a provider publishes two ways of saying the same thing (GitHub's "minutes" on its pricing page and "included compute usage" in its billing docs), both are shown.

## The short answer

- **GitHub Actions:** free on **public repositories** and on self-hosted runners. On private repositories, **Free** includes **$12 of compute a month** (2,000 minutes on a 2-core Linux runner), **Pro and Team** include **$18** (3,000 minutes), **Enterprise Cloud** $300 (50,000 minutes); overage is **$0.006 a minute** for Linux 2-core x64, **$0.005** arm64, **$0.010** Windows, **$0.062** macOS. Team costs **$4 per user a month**, Enterprise $21.
- **CircleCI:** **Free** gives **30,000 credits a month** (6,000 minutes on small Docker at 5 credits/min, or 3,000 on medium at 10) to up to **5 active users**; **Performance** includes the same 30,000 free credits and sells more at **$15 per 25,000 credits** ($0.0006 a credit), so Linux medium works out at **$0.006 a minute**. Each active user beyond five costs 25,000 credits a month ($15).
- **Buildkite:** **Free** covers up to 5 users and **2,000 Linux vCPU minutes** a month on Small hosted agents. **Pro** is **$30 per active user a month** with **4,000 Linux vCPU minutes** included and hosted agents at **$0.004 per vCPU minute** (Small 2 vCPU = $0.008/min). Self-hosted agents are unlimited and unmetered; 10 agents are included on Pro, then $3.50 each.
- **GitLab:** **Free** includes **400 compute minutes a month per top-level group** (up to 5 users per group); **Premium** is **$29 per user a month billed annually** with **10,000 compute minutes** and unlimited licensed users; extra minutes are **$10 per 1,000**, one-time, valid 12 months and roll over.
- **2 developers, 1,000 Linux minutes a month:** GitHub **$0** (within $12), CircleCI **$0** (within 30,000 credits), Buildkite **$0** (within 2,000 vCPU minutes if run on Small), GitLab **$10** once the 400 free minutes run out (or $58 for two Premium seats).
- **10 developers, 10,000 Linux minutes a month:** GitHub Team **$82** (or GitHub Free **$48** with no Team features); CircleCI Performance **$120**; GitLab Premium **$290**; Buildkite Pro with hosted agents **$364**.

## The four meters, in one table

| Provider | Unit | Free tier | Entry paid plan | What overage costs | Seats |
| --- | --- | --- | --- | --- | --- |
| GitHub Actions | Included compute in dollars, then per-minute rates | $12 included compute/mo (Free); public repos free | Team $4/user/mo ($18 included) | Linux 1-core $0.002, 2-core $0.006, arm64 2-core $0.005, Windows 2-core $0.010, macOS $0.062 per minute | Seats included in GitHub plan |
| CircleCI | Credits | 30,000 credits/mo, 5 active users; open source up to 400,000 | Performance: $15 per 25,000 credits beyond the 30,000 free | 10 credits/min Docker Medium = $0.006/min; 200 credits/min macOS = $0.12/min | 5 included; extra user 25,000 credits ($15)/mo |
| Buildkite | Seats + vCPU minutes on hosted agents | 5 users, 10 concurrent jobs, 2,000 Linux vCPU minutes/mo | Pro $30/active user/mo | $0.004/vCPU-min Linux (AMD64 or ARM64); $0.02 Mac; $0.008 Windows | Per active user; self-hosted agents unmetered |
| GitLab CI/CD | Compute minutes (job time × cost factor) | 400 compute minutes/mo per top-level group, 5 users per group | Premium $29/user/mo billed annually (10,000 minutes) | $10 per 1,000 compute minutes (small Linux factor 1) | Per user; Free capped at 5 users per top-level group |

## Per-minute rates side by side

These are the list rates for the smallest standard Linux machine each platform sells, plus Windows and macOS where the providers publish them. The hardware is not identical — CircleCI's Linux medium has 2 CPU and 4 GB, Buildkite's Small 2 vCPU and 4 GB, GitHub's 2-core runner and GitLab's small instance are all in the same class, but not the same specification.

| | GitHub Actions | CircleCI | Buildkite | GitLab.com |
| --- | --- | --- | --- | --- |
| Linux 2 vCPU, x64 | **$0.006/min** | **$0.006/min** (Docker Medium, 10 credits) | **$0.008/min** ($0.004 × 2 vCPU) | **$0.01/compute min** (factor 1, small; $10 per 1,000) |
| Linux ARM64, 2 vCPU | **$0.005/min** | $0.0078/min (Arm Docker Medium, 13 credits) | **$0.008/min** ($0.004 × 2 vCPU) | $0.01/compute min (Arm small factor 1) |
| Windows, 2 vCPU class | **$0.010/min** (2-core) | $0.024/min (Windows Medium, 4 CPU, 40 credits) | **$0.016/min** ($0.008 × 2 vCPU) | $0.01/compute min (Windows medium, factor 1, Beta) |
| macOS, 6 vCPU class | $0.062/min (3- or 4-core M1/Intel) | **$0.12/min** (M4 Pro Medium, 200 credits) | **$0.12/min** (M4 Medium, 6 vCPU × $0.02) | $0.06/compute min (macOS M1 medium, factor 6, Beta) |
| Larger Linux | 4-core $0.012; 8-core $0.022; 16-core $0.042 | Docker Large $0.012; X-large $0.024; 2X-large $0.048 | Medium $0.016; Large $0.032 | Medium factor 2 ($0.02); Large factor 3 ($0.03) |
| Billing granularity | Rounded up to the whole minute per job | Per second, rounded up to the next credit | Per second, metered to the second | Per second (duration ÷ 60 × factor) |
| Self-hosted runners | Free; no per-minute charge | No per-build-minute charge, but needs at least 1 credit | Unlimited and unmetered on every plan | Unlimited and not counted in the quota |

## The plan details behind the free tiers

**GitHub Actions.** GitHub's pricing page still describes the allowances in minutes — **2,000 CI/CD minutes a month on Free, 3,000 on Team, 50,000 on Enterprise** — while its billing documentation explains that the allowance is really a **dollar amount of included compute**: $12 on Free, $18 on Pro and Team, $300 on Enterprise Cloud. At $0.006 a minute for Linux 2-core x64 those are 2,000, 3,000 and 50,000 minutes. Included compute resets each billing cycle. Standard runners on **public repositories**, GitHub Pages and Dependabot are free. Artifact and GitHub Packages storage share a separate allowance (500 MB on Free, 1 GB on Pro, 2 GB on Team, 50 GB on Enterprise); the Actions cache has its own **10 GB per repository**. Over the allowance: **$0.25 per GB-month** for shared artifact storage, **$0.07** for cache and custom images. Larger runners are available on Team and Enterprise Cloud only and are billed even on public repositories: Linux 4-core $0.012, 8-core $0.022, 16-core $0.042, 32-core $0.082 per minute; macOS 12-core $0.077; macOS M2 Pro 5-core $0.102; a Linux 4-core GPU runner $0.052.

**CircleCI.** Credits are spent in real time on compute, active users and add-ons. On the **Free** plan you get **30,000 credits a month** that expire at the end of the month, up to **5 active users**, 1 GB of network transfer and 2 GB of storage. Open-source organisations on the Free plan can use up to **400,000 credits a month** for Linux, Arm and Docker builds (equivalent to 80,000 minutes at 5 credits/min) and 30,000 credits for macOS. On **Performance**, the 30,000 credits are still included free each month; beyond that, credits are **$15 per 25,000**. The price list also sets the credit cost of each resource class: Docker Small 5, Medium 10, Medium+ 15, Large 20, X-large 40; Gen 2 Docker 6/12/18/24/48; Arm Docker Medium 13, Large 26; Linux VM Medium 10, Large 20; Windows VM Medium 40, Large 120; macOS M4 Pro Medium 200, Large 400; GPUs 160–1,000 credits a minute. Non-compute items are charged in credits too: **Docker layer caching 200 credits per job**, storage and network egress 420 credits per GB, IP ranges 450 credits per GB, Smarter Testing 3,000 credits per 100,000 test atoms, and **25,000 credits per additional active user per month**. Performance credits roll over month to month and expire after a year; when the balance hits zero, CircleCI refills about 25% of your monthly subscription (minimum 25,000 credits). Prepaid bulk buying starts at **1 million credits for $600** (the same $0.0006 a credit), with discounts from 5 million credits for $3,000. Concurrency: 30 concurrent jobs on Free and 80 on Performance for Docker, Linux and Windows (macOS 1 on Free and 15 on Performance); self-hosted runner tasks 5 on Free, 20 on Performance and unlimited on Scale.

**Buildkite.** Free: up to **5 users**, up to **10 concurrent jobs**, up to **2,000 Linux vCPU minutes a month** (Small shape only), 250,000 test executions and 1 GB of test traces. Pro is **$30 per active user a month** (up to 50 users) with **4,000 Linux AMD64 vCPU minutes**, up to 250 concurrent self-hosted agents (10 included, then **$3.50 per agent a month**), 1 million test executions and 10 GB of traces ($0.50/GB after). Hosted agents are billed per vCPU minute, metered to the second, with no rounding: **Linux $0.004/vCPU-minute** on AMD64 or ARM64 — Small (2 vCPU) $0.008/min, Medium (4 vCPU) $0.016/min, Large (8 vCPU) $0.032/min; **Mac $0.02/vCPU-minute** — M4 Medium (6 vCPU) $0.12/min, M4 Large (12 vCPU) $0.24/min; **Windows $0.008/vCPU-minute** — Small $0.016/min, Medium $0.032/min, Large $0.064/min. Every new account gets a 30-day all-access trial without a card. Self-hosted agents run on your own machines and are unmetered.

**GitLab.** On GitLab.com, the **Free** tier gives **5 users per top-level group**, **400 compute minutes a month** per top-level group, 10 GiB of storage per project and built-in CI/CD. **Premium** ($29 per user a month, billed annually) lifts it to unlimited licensed users, **10,000 compute minutes** a month, 500 GiB storage and advanced CI/CD, plus promotional GitLab Credits worth $8 per user a month for AI features. **Ultimate** is custom-priced with 50,000 compute minutes. Extra compute minutes are sold as a **one-time purchase at $10 per 1,000**, valid for 12 months, used only after the monthly quota, roll over month to month and survive a tier change; GitLab's documentation notes that expiry is not yet enforced but not guaranteed. A **compute minute is job duration ÷ 60 × cost factor** (created and pending time excluded). The factors for GitLab-hosted runners: Linux x86-64 small 1, medium 2, large 3, xlarge 6, 2xlarge 12; GPU medium 7; Linux Arm64 small/medium/large 1/2/3; macOS M1 medium 6 and M2 Pro large 12 (both Beta); Windows medium 1 (Beta). Public projects in GitLab's open-source programme pay factor 0.5. Self-hosted runners do not draw on the quota.

## Scenario 1: two developers, 1,000 Linux 2-vCPU minutes a month

| Platform | Plan used | Maths | Monthly cost |
| --- | --- | --- | --- |
| GitHub Actions | Free (private repo) | 1,000 × $0.006 = $6, inside the $12 included | **$0** |
| CircleCI | Free | 1,000 × 10 credits = 10,000, inside 30,000 | **$0** |
| Buildkite | Free | Small is 2 vCPU: 1,000 × 2 = 2,000 vCPU minutes, exactly the free allowance | **$0** |
| GitLab | Free + 1,000 extra minutes | 400 included, 600 over → one 1,000-minute pack at $10 | **$10** (one-time, valid 12 months) |
| GitLab | Premium | $29 × 2 seats, 10,000 minutes included | $58 |

At this size, three platforms cost nothing. GitLab Free runs out after 400 compute minutes — about 400 minutes on small Linux — and the $10 pack is the cheapest way to stay on it, provided two users are within the five-user Free limit.

## Scenario 2: ten developers, 10,000 Linux 2-vCPU minutes a month

| Platform | Plan | Seats | Compute and overage | Monthly total |
| --- | --- | --- | --- | --- |
| GitHub Actions | **Team** | 10 × $4 = **$40** | 10,000 × $0.006 = $60, less $18 included = **$42** | **$82** |
| GitHub Actions | **Free** (no Team features) | $0 | $60 less $12 included = **$48** | **$48** |
| CircleCI | **Performance** | 5 included; 5 extra × 25,000 credits = 125,000 credits | 10,000 × 10 = 100,000 credits; total 225,000 less 30,000 free = 195,000 → 8 blocks of 25,000 × $15 = **$120** | **$120** |
| CircleCI (5 users only) | Performance | 0 extra | 100,000 less 30,000 = 70,000 → 3 blocks = **$45** | **$45** |
| GitLab | **Premium** (annual) | 10 × $29 = **$290** | 10,000 minutes included (small Linux factor 1) | **$290** |
| GitLab | Free + packs | not possible for 10 users (Free caps a group at 5 users) | — | — |
| Buildkite | **Pro** + hosted Linux | 10 × $30 = **$300** | 10,000 min × 2 vCPU = 20,000 vCPU minutes, less 4,000 included = 16,000 × $0.004 = **$64** | **$364** |
| Buildkite | Pro + self-hosted agents | $300 | $0 — self-hosted agents unmetered | **$300** plus your servers |

How to read it:

- **GitHub Free is cheaper than Team at this volume** — $48 against $82 — if you do not need Team features such as protected branches, required reviewers or code owners. Team's $4 per seat buys those more than it buys compute.
- **CircleCI is the cheapest of the metered plans for 10,000 medium minutes at ten seats** if you treat the seat credits correctly: five extra active users consume 125,000 credits, which is the bulk of the bill. With five users it falls to $45.
- **GitLab looks expensive because of seats, not minutes.** At $29 per user a month, the 10,000 included minutes cover the whole workload; the cost is the ten seats.
- **Buildkite is the seat-heavy option with hosted agents**, but the hosted rate is the lowest per vCPU minute of the four ($0.004). Teams that already run their own machines run Buildkite for the seat price alone — and the same logic applies to GitHub and GitLab self-hosted runners, which are free.
- **The machine is not the same.** A "2 vCPU" Linux runner from one vendor is not the other's; if your pipeline needs 4 vCPU, CircleCI Docker Large (20 credits, $0.012/min) costs $120 for 10,000 minutes of compute alone, Buildkite Medium $0.016/minute, GitHub Linux 4-core $0.012/minute, GitLab medium factor 2.

## Where the bills diverge

| Extra | GitHub Actions | CircleCI | Buildkite | GitLab |
| --- | --- | --- | --- | --- |
| Free only on public repos | Yes (standard runners and self-hosted) | Open source: 400,000 Linux credits/mo on Free | Yes, open-source pricing on request | Public open-source programme: 0.5 factor; public forks 0.008 |
| Rounding | Whole minute per job | Per second, rounded to next credit | Per second, no rounding | Per second, fractional |
| Storage | Separate: $0.25/GB-month artifacts; $0.07 cache | 2 GB Free; then 420 credits/GB | Free 50 GB artefacts / Pro 250 GB; $0.05/GB-month overage | 10 GiB per project on Free |
| Users beyond included | Per-seat plan | 25,000 credits ($15) per extra active user | $30 per active user | $29/user (Premium) |
| Self-hosted runners | Free | No per-minute charge; 5 (Free) / 20 (Performance) concurrent tasks | Unlimited; 10 concurrent jobs on Free; agents $3.50 after 10 on Pro | Unlimited, no quota |
| Test analytics | Not included in Actions minutes | Smarter Testing 3,000 credits per 100,000 test atoms on Free | 250,000 test executions Free; 1M Pro; $15 per million after | Not part of compute minutes |
| Trial | Free plan | Free plan | 30-day all-access trial | Free plan |

## Practical checklist

1. **Work out the bill in the vendor's unit.** GitHub bills dollars of compute, CircleCI credits, Buildkite vCPU minutes and GitLab compute minutes; convert your monthly build duration × runner size first.
2. **Check whether your repository is public.** On GitHub Actions that makes standard runners free; on GitLab there is an open-source discount; on CircleCI there is a separate 400,000-credit open-source allowance.
3. **Add the seat cost before comparing.** For a ten-person team, seats swing the totals by $40–$290 a month.
4. **Check the size of the runner you actually use.** All four charge roughly linearly with cores; a "small" 2-core price is not comparable to a 4- or 8-core job.
5. **Mind rounding.** GitHub rounds each job up to the next whole minute, which matters for many short jobs; CircleCI and GitLab per-second metering can be cheaper for them.
6. **Check the free allowances reset.** GitHub's included compute, CircleCI's 30,000 free credits and GitLab's quota reset monthly; purchased CircleCI and GitLab credits roll over, free credits do not.

## What we did not verify

- **Taxes and currency conversion.** All prices are list prices in US dollars before applicable taxes; non-US billing and local pricing (GitLab's regional pricing, for example) were not checked.
- **Negotiated and enterprise pricing.** CircleCI's Scale plan and Buildkite's Enterprise plan are quoted privately; GitHub Enterprise Cloud and GitLab Ultimate are listed here only where a public figure exists.
- **GitLab's monthly (non-annual) Premium price.** The pricing page shows $29 per user per month billed annually; the monthly-billing price was not displayed on that page.
- **GitHub Pro's separate seat price.** GitHub's documentation lists Pro at $18 included compute, but the pricing page checked covers Free, Team and Enterprise; Pro's own seat price was not used in the scenarios.
- **The exact hardware equivalence between platforms.** "Linux 2 vCPU" means different CPU generations, memory and disk on each; the scenario totals are list-price arithmetic, not benchmarked performance.
- **Discounts and promotions.** GitLab's included AI credits are described as a promotional offer; prepaid discounts and annual plans (other than GitLab Premium) were not modelled.

## Sources

- GitHub, [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) — per-minute rates: Linux 1-core $0.002, 2-core $0.006, arm64 2-core $0.005, Windows 2-core $0.010, macOS $0.062; larger runners and GPU rates; rounding to the nearest whole minute; checked 23 December 2026.
- GitHub, [Billing and usage for GitHub Actions](https://docs.github.com/en/actions/concepts/billing-and-usage) and [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) — included compute usage $12 Free, $18 Pro, $18 Team, $300 Enterprise Cloud; storage $0.25/$0.07 per GB-month; cache 10 GB per repository; free on public repositories and self-hosted runners; checked 23 December 2026.
- GitHub, [Pricing](https://github.com/pricing) — Free $0 (2,000 CI/CD minutes), Team $4 per user/month (3,000 minutes), Enterprise $21 per user/month (50,000 minutes); checked 23 December 2026.
- CircleCI, [Pricing](https://circleci.com/pricing/) — Free 30,000 credits, 5 active users, 5,000 build minutes on small Docker; Performance from $15, 30,000 credits plus $15 per 25,000; additional users $15; open source 400,000 credits; prepaid 1 million credits for $600; credits expiry and refill; checked 23 December 2026.
- CircleCI, [Credit pricing (price list)](https://circleci.com/product/features/resource-classes/) — credits per minute by resource class, Docker layer caching, storage and network credits, user credits; last updated 8 October 2026; checked 23 December 2026.
- CircleCI, [Using credits](https://circleci.com/docs/guides/plans-pricing/credits/) and [Plans overview](https://circleci.com/docs/guides/plans-pricing/plan-overview/) — free plan limits, open-source allowances, rollover, auto-refill, per-second billing, concurrency; checked 23 December 2026.
- Buildkite, [Pricing](https://buildkite.com/pricing) — Free 5 users, 10 concurrent jobs, 2,000 Linux vCPU minutes; Pro $30 per active user, 4,000 Linux AMD64 vCPU minutes, 10 agents included then $3.50; hosted agent rates $0.004 Linux, $0.02 Mac, $0.008 Windows per vCPU minute; 30-day all-access trial; checked 23 December 2026.
- GitLab, [Pricing](https://about.gitlab.com/pricing/) — Free 400 compute minutes, 5 users per top-level group, 10 GiB storage; Premium $29 per user/month billed annually, 10,000 compute minutes; Ultimate 50,000 minutes; compute minutes $10 per 1,000, one-time; checked 23 December 2026.
- GitLab, [Compute minutes](https://docs.gitlab.com/ci/pipelines/compute_minutes/) — formula job duration ÷ 60 × cost factor; cost factors by runner type; open-source discounts; checked 23 December 2026.
- GitLab, [Purchase additional compute minutes](https://docs.gitlab.com/subscriptions/gitlab_com/compute_minutes/) — one-time packs, monthly rollover, validity 12 months, expiry not enforced; checked 23 December 2026.

For the related developer-tool costs, see our guides to [error tracking and logging pricing](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/), [feature flag pricing](/blog/feature-flag-pricing-december-2026-launchdarkly-unleash-flagsmith-growthbook-configcat-statsig/) and [uptime, SSL and cron monitoring](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/).
