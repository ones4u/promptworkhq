---
title: "Background job and durable workflow pricing in December 2026: Inngest from $99, Trigger.dev from $10 plus $0.0000338 a second, Upstash QStash $1 per 100,000 messages, Temporal $50 per million actions, Cloudflare Queues $0.40 per million operations"
description: "Five services run the same 'do this reliably later' job and bill it in five different units: Inngest counts executions (a run plus every step) with Pro from $99 a month for 1 million, then $50 per million; Trigger.dev counts compute-seconds at $0.0000338 a second on its default machine plus $0.000025 a run, on plans from $10; Upstash QStash bills $1 per 100,000 messages with 1,000 free a day; Temporal Cloud charges $50 per million actions (down to $25 at volume) with a $5 monthly credit; Cloudflare Queues charges $0.40 per million operations on the $5 Workers Paid plan, with about three operations per message. What 10,000, 100,000, 1 million and 10 million runs a month cost on each, what counts as a unit, free tiers, and the figures on the vendors' pages that do not add up — checked 28 December 2026."
slug: background-job-durable-workflow-pricing-december-2026-inngest-trigger-dev-upstash-qstash-temporal-cloudflare-queues
date: 2026-12-28
tags: background jobs, durable execution, workflow orchestration, Inngest, Trigger.dev, Upstash QStash, Temporal, Cloudflare Queues, SaaS pricing, December 2026
---

**A background job platform charges you to run code reliably after the request has ended — retry it if it fails, wait three days, wake up on a webhook — and the five main services bill that same job in five different units.** **Inngest** counts **executions**: every function run plus every step inside it, so a five-step run is six executions; Pro starts at **$99 a month** for 1 million executions, then **$50 per million**. **Trigger.dev** counts **compute-seconds** at **$0.0000338 a second** on its default Small 1x machine, plus **$0.000025 per run**, with plans from **$10 a month**. **Upstash QStash** charges **$1 per 100,000 messages** (1,000 free a day). **Temporal Cloud** charges **$50 per million actions**, falling to **$25 per million** at volume, with a **$5 monthly usage credit**. **Cloudflare Queues** charges **$0.40 per million operations** on the **$5-a-month Workers Paid plan**, and a message typically takes three operations: one write, one read and one delete.

That means the headline numbers are not comparable until you pin the workload: one run with five steps, taking ten seconds, 1 million times a month, costs **$349 on Inngest Pro**, **$363 on Trigger.dev**, **$10 on QStash**, about **$275–$550 on Temporal** depending on how many actions the workflow generates, and **$5.80 on Cloudflare Queues** — but QStash and Queues are message queues and schedulers, not multi-step durable workflow engines, and Temporal's action count depends on the workflow design.

Everything below was checked on **28 December 2026** against the vendors' own pricing and limits pages: inngest.com/pricing and its durable-execution limits page, trigger.dev/pricing, upstash.com/pricing/qstash, temporal.io/pricing, and developers.cloudflare.com/queues/platform/pricing. All cost tables at 10,000 to 10 million runs are our arithmetic on those list prices with the assumptions stated in each table; they are not quotes.

## The five billing units, side by side

| Service | Unit billed | Free tier | First paid tier | What counts as one unit |
| --- | --- | --- | --- | --- |
| **Inngest** | Execution | **50,000 executions / month**, 500,000 events, 5 seats | **Pro from $99/mo** — 1,000,000 executions, then **$50 per million** | Each function run **and** each `step.run()` execution: a run with 5 steps = **6 executions** |
| **Trigger.dev** | Compute-second + run | **$5 of usage credits / month**, 20 concurrent runs | **Hobby $10/mo** ($10 credits), **Pro $50/mo** ($50 credits) | **Time executing** on a chosen machine (Small 1x: **$0.0000338/sec**) plus **$0.000025 per run started**; waits over 5 seconds are free |
| **Upstash QStash** | Message | **1,000 messages / day** | Pay as you go **$1 per 100,000 messages**; Fixed 1M **$180/mo** | **One delivery attempt to one endpoint**. A retry is another message; a topic publish is billed per subscribed endpoint |
| **Temporal Cloud** | Action | **$150 credits for 90 days + $5 usage credit every month** | **$50 per million actions** (volume discounts down to **$25 per million**) | Workflow, Activity, Timer, Signal, Query, Schedule — every billable operation between your app and Temporal Cloud |
| **Cloudflare Queues** | Operation | **10,000 operations / day** on Workers Free (24-hour retention) | Included in **Workers Paid $5/mo** (account minimum): 1,000,000 operations, then **$0.40 per million** | Each **64 KB** of data **written, read or deleted**; a normal message = **3 operations** |

## Inngest: $99 a month for 1 million executions — and every step is an execution

Inngest is an event-driven durable workflow service with an open-source SDK. The thing to internalise before comparing prices is its definition of an execution: "An execution is metered per function run and per step inside that run. A function with 5 step.run() calls uses 6 executions total."

| | Free | Pro (from $99/mo) | Business (from $499/mo) | Enterprise |
| --- | --- | --- | --- | --- |
| Seats | 5 | 15, then **$10/seat** | 30, then $10/seat | Custom |
| Executions included | 50,000/mo | **1,000,000/mo**, then **$50 per 1,000,000** | **10,000,000/mo**, then **$25 per 1,000,000** | Custom |
| Concurrent steps | 5 | 100 included, then **$25 per 25** | 500 | Custom |
| Workers | 3 | 20 + add-on | 100 + add-on | Custom |
| Events ingested | 500,000/mo | 5,000,000/mo, then **$0.50 per 1,000,000** | 50,000,000/mo | Custom |
| Queue depth | 100,000 | 1,000,000 | 10,000,000 | Custom |
| Maximum run length | 30 days | 90 days | 366 days | Custom |
| Trace and log history | 24 hours | 7 days | 14 days | Up to 90 days |
| Realtime connections | 50 | 1,000 | 5,000 | Custom |

Other details that affect a bill:

- **No overage on Free.** "On Free, there's no metered overage — execution pauses once you hit the free quota, and you'll need to upgrade to resume."
- **Startup discount:** 50% off Pro for 12 months for qualifying startups (new customers, founded in the last 5 years, 3–24 employees, bootstrapped or raised $100K–$5M).
- **The overage text does not match the table.** The pricing FAQ says overage is "metered at tiered rates that decrease as volume grows (from **$0.000050 down to $0.000015** per execution, based on current published rates)". The published table says $50 per 1 million on Pro (= $0.00005 per execution) and $25 per 1 million on Business (= $0.000025). $0.000015 per execution would be $15 per million, which appears nowhere on the page. Use the table's $50/M and $25/M for estimates and treat $0.000015 as an unverified FAQ figure.

## Trigger.dev: $10 a month plus compute-seconds at $0.0000338

Trigger.dev is open source (Apache 2.0) and bills two things: **compute time while your task is executing**, and a **per-run invocation fee** of $0.000025 ($0.25 per 10,000 runs). You choose a machine size per task.

| Machine | vCPU | RAM | Cost per second |
| --- | --- | --- | --- |
| Micro | 0.25 | 0.25 GB | $0.0000169 |
| **Small 1x (default)** | 0.5 | 0.5 GB | **$0.0000338** |
| Small 2x | 1 | 1 GB | $0.0000675 |
| Medium 1x | 1 | 2 GB | $0.0000850 |
| Medium 2x | 2 | 4 GB | $0.0001700 |
| Large 1x | 4 | 8 GB | $0.0003400 |
| Large 2x | 8 | 16 GB | $0.0006800 |

| Plan | Price | Included credits | Concurrency | Notes |
| --- | --- | --- | --- | --- |
| **Free** | $0/mo | **$5 of credits per month** | 20 concurrent runs | 5 team members, 10 schedules, 1-day logs, 1 alert, 10 Realtime connections |
| **Hobby** | **$10/mo** | $10 of credits | 50 concurrent runs | 100 schedules, 7-day logs, 3 alerts, 150 Realtime connections |
| **Pro** | **$50/mo** | $50 of credits | 200+ concurrent runs, then $10/mo per 50 | 25+ team members then $20/seat; 1,000+ schedules then $10 per 1,000; 30-day logs; HIPAA BAA $500/mo add-on |
| **Custom** | Quote | — | — | — |

- **You pay only while executing.** "When waiting for a time period (wait.for or wait.until), a wait longer than 5 seconds does not count towards compute usage at all, and a wait of 5 seconds or less is billed in full." Waiting on subtasks is checkpointed and not billed.
- **Runs in the DEV environment are not charged.**
- **Trigger.dev's own worked example:** a 10-second task doing 100 runs a day on Small 1x = 10 × $0.0000338 + $0.000025 = **$0.000363 a run**, **$0.0363 a day**, **$1.09 a month**.
- **Credits cover usage on paid plans:** "On paid plans, your tasks keep running and usage past your included credits is billed at our compute usage rates." On Free, tasks stop when the $5 is used.
- **Limit:** 1,500 API requests per minute on all plans; `batchTrigger()` fits up to 1,000 tasks in one call.

## Upstash QStash: $1 per 100,000 messages, 1,000 a day free

QStash is a serverless message queue and scheduler that delivers HTTP requests to your endpoints with retries and delays. It does not store workflow state or run your steps.

| Plan | Price | Messages per day | Other limits |
| --- | --- | --- | --- |
| **Free** | $0 | **1,000** | 50 GB/month bandwidth, 1 MB message, 7-day max delay, 15-minute response, 3-day DLQ, parallelism 10 |
| **Pay as you go** | **$1 per 100,000 messages** | Unlimited | 50 GB bandwidth then $0.05/GB, 10 MB message, 1-year max delay, 2-hour response, 7-day DLQ, 100 parallelism |
| **Fixed 1M** | **$180/mo** | **1,000,000** | 1 TB bandwidth, 50 MB message, unlimited delay, 6-hour response, 30-day DLQ, parallelism 200 |
| **Fixed 10M** | **$420/mo** | **10,000,000** | 5 TB bandwidth, 12-hour response, 3-month DLQ, parallelism 1,000 |
| **Prod Pack add-on** | **+$200/mo** | — | Uptime SLA, encryption at rest, SOC 2, Prometheus, Datadog |
| **Enterprise** | Custom | 100M+ | Unlimited bandwidth, dedicated resources, SAML SSO |

- **A retry is a new message.** "Each delivery attempt counts as one message. The initial delivery counts as one message. In case of retries, each retry is counted as an additional message." Publishing to a topic is billed once per subscribed endpoint; a scheduled message is billed once for each trigger.
- **The Fixed plans are per day, not per month.** Fixed 1M at $180/mo means up to 1,000,000 messages **a day** (about 30 million a month if used every day).
- **Schedules:** the comparison table lists a maximum of 10 active schedules on Free and 1,000 on Pay as you go, while the Pay-as-you-go detail says "Active schedules: 1,000 (Free up to 1,000. Beyond that, $0.01 per active schedule)". The two lines disagree about Free; assume 10 if you are planning on the free tier.

## Temporal Cloud: $50 per million actions, down to $25 at volume

Temporal is a durable workflow orchestration platform. Pricing is per **action** — workflow, activity, timer, signal, query or schedule — plus storage for workflow history.

| Item | Price |
| --- | --- |
| Pay as you go | **Starting at $50 per million actions**; no base monthly fee |
| Volume discounts | Self-service down to **$25 per million actions**; larger discounts via a commit |
| Free credits | **$150 credits for 90 days + $5 usage credit every month** |
| Active storage (open workflows) | **$0.042 per GB-hour** |
| Retained storage (closed workflows) | **$0.00105 per GB-hour** |
| Developer support | 10% of usage |
| Business support add-on | Greater of **$500/mo or 10% of usage**; includes 2.5M actions, 2.5GB active storage, 100GB retained storage |
| Enterprise / Mission Critical | Quote; includes 10M actions, 10GB active storage, 400GB retained, SCIM |
| SLA | 99.9% (99.99% with HA option) |

Because an action is any billable operation, the action count per "run" depends on how many activities, timers and signals a workflow uses. A simple workflow might be 3–5 actions; one with retries, child workflows, several activities and timers can be far more. The $5 monthly credit equals **100,000 actions a month** at the $50-per-million rate.

## Cloudflare Queues: $0.40 per million operations, about three per message

Cloudflare Queues comes with Workers Paid. Once the account pays the **$5/month** Workers Paid minimum, Queues includes **1,000,000 operations a month**; additional operations cost **$0.40 per million**. Workers Free gets **10,000 operations a day** and 24-hour retention.

- **An operation is each 64 KB written, read or deleted.** Messages over 64 KB count as multiple operations; each message carries about 100 bytes of metadata.
- **Operations are per message, not per batch.** A batch of 10 processed messages incurs 10 writes, 10 reads and 10 deletes.
- **A typical delivery is 3 operations** (write, read, delete), so the official estimate is `((messages × 3) − 1,000,000) ÷ 1,000,000 × $0.40`. Retries add a read operation each; a Dead Letter Queue adds a write.
- **No egress or bandwidth charges.**
- **Retention:** 4 days by default, configurable up to 14 days on Workers Paid.
- **Queues:** first 10,000 included, then $0.10 per additional queue per month.
- **Cloudflare's worked example:** 1 million messages a day for 30 days (<64 KB each) = 90 million operations, minus 1 million free = 89 million × $0.40/million = **$35.60 a month** (plus the $5 Workers Paid plan).

## What the workload actually costs

Assumptions for the comparison table: **one run with 5 steps**, executing for **10 seconds on Trigger.dev's Small 1x machine**, **one QStash/Cloudflare message per run**, and **11 Temporal actions per run** (illustrative: one workflow start, five activities, five timers). Inngest counts 6 executions per run. Cloudflare Queues counts 3 operations per message and includes the $5 Workers Paid minimum.

| Runs per month | Inngest (5 steps) | Trigger.dev (10s, Small 1x) | Upstash QStash (1 message/run) | Temporal Cloud (11 actions/run) | Cloudflare Queues (3 ops/message) |
| --- | --- | --- | --- | --- | --- |
| **10,000** | Pro **$99** (60,000 executions; 50,000 free is not enough) | **$3.63** (within $5 Free credits) | **$0.10** (within 1,000/day free) | **$5.50** (less $5 monthly credit = $0.50) | **$5.00** (Workers Paid minimum) |
| **100,000** | Pro **$99** (600,000 executions) | **$36.30** | **$1.00** | **$55.00** | **$5.00** (300,000 ops within 1M) |
| **1,000,000** | Pro **$349** ($99 + 5M × $50/M) | **$363.00** | **$10.00** | **$550.00** | **$5.80** |
| **10,000,000** | Business **$1,749** ($499 + 50M × $25/M) | **$3,630.00** | **$100.00** | **$5,500.00** (or **$2,750** at $25/M) | **$16.60** |

If your runs have **one step** instead of five, Inngest's numbers fall sharply because each run is 2 executions, not 6:

| Runs per month (1 step) | Executions | Inngest | Trigger.dev (10s, same) |
| --- | --- | --- | --- |
| 10,000 | 20,000 | **Free $0** | $3.63 (Free credits) |
| 100,000 | 200,000 | **Pro $99** | $36.30 |
| 1,000,000 | 2,000,000 | **Pro $149** ($99 + 1M × $50/M) | $363.00 |
| 10,000,000 | 20,000,000 | **Business $749** ($499 + 10M × $25/M) | $3,630.00 |

And if the task takes **60 seconds** instead of 10 on Trigger.dev, the per-run cost is 60 × $0.0000338 + $0.000025 = **$0.002053**, so 1 million runs cost **$2,053** and 10 million **$20,530** — compute time dominates at that length. At 1 second per run, 1 million runs cost **$58.80**.

### Reading the table

- **Inngest vs Trigger.dev at this workload:** at 100,000 runs Inngest's $99 flat Pro is well above Trigger.dev's $36.30. At 1 million five-step runs they are almost level ($349 against $363). At 10 million runs Inngest's Business tier ($25 per million executions) pulls ahead: $1,749 against $3,630.
- **Step count is the Inngest lever.** A 5-step run is 6 executions: on Pro that is 6 × $0.00005 = **$0.0003 a run** beyond the included million, or $300 per million runs. A 1-step run is $0.0001 a run.
- **Compute time is the Trigger.dev lever.** The 10-second Small 1x run is $0.000363. A 60-second run is 5.7× that; waiting over 5 seconds is free, so long-delay workflows are much cheaper here than long-compute ones.
- **QStash and Cloudflare Queues are one layer down.** They deliver or queue a message; retries, delays and schedules are covered, but there is no multi-step workflow state in the product. At 10 million messages a month QStash is $100 pay-as-you-go and Cloudflare Queues is $16.60 including the plan — an order of magnitude below the workflow engines, because you write and host the orchestration yourself.
- **Temporal's price depends on the workflow.** At 11 actions per run it is the most expensive option in the table at every volume above 100,000 runs; at 3 actions per run the 1 million-run bill would be $150 at $50/M. It is priced for durable execution with long histories, retries, signals and versioning, not for one-shot jobs.

## Free tiers compared

| Service | What the free tier gives you | Roughly equivalent to |
| --- | --- | --- |
| Inngest | 50,000 executions, 500,000 events a month; pauses when used up | 8,333 five-step runs, or 25,000 one-step runs |
| Trigger.dev | $5 of credits a month (reset monthly) | About **13,774 runs** of a 10-second Small 1x task at $0.000363 |
| Upstash QStash | 1,000 messages a day | About **30,000 messages** in a 30-day month |
| Temporal Cloud | $150 credits for 90 days, then $5 a month | **100,000 actions** a month at $50/M from the $5 credit |
| Cloudflare Queues | 10,000 operations a day on Workers Free | About **3,333 messages** a day (3 operations each), 24-hour retention |

## Discrepancies and fine print on the pricing pages

- **Inngest's FAQ overage range:** the pricing table says $50 per million (Pro) and $25 per million (Business), while the FAQ says "from $0.000050 down to $0.000015 per execution". Only $0.00005 and $0.000025 match the table; $0.000015 ($15/million) is not shown anywhere else on the page.
- **Inngest "concurrent steps" overage:** $25 per 25 concurrent steps on Pro — small wording change ("25" vs "25 steps") can move a bill if you run large parallel fan-outs.
- **Trigger.dev credits:** the Free plan lists "$5/month free credits", Hobby "$10/month credits included" and Pro "$50/month credits included". Usage past the credits is billed at compute rates on paid plans; the plan fee and credits are not separate line items you can spend on anything else.
- **Trigger.dev per-run pricing:** $0.000025 per run is charged in addition to compute. A very short task (1 second on Micro at $0.0000169) costs $0.0000419, of which 40% is the invocation fee.
- **QStash Fixed plans are daily.** $180 a month buys 1 million messages **a day**, not per month. At 1 million messages a **month**, the $1-per-100,000 pay-as-you-go rate ($10) is cheaper than any fixed plan.
- **QStash free schedules:** the comparison table lists 10 active schedules on Free; the pay-as-you-go notes say "Free up to 1,000". The published page contradicts itself.
- **Temporal's "$50 per million" is a starting rate**; the page also says self-service volume discounts go down to $25 per million, so larger volumes pay less per action. Storage ($0.042/GB-hour active, $0.00105 retained) is extra and is not in the per-action figure. The Business support add-on is the greater of $500 a month or 10% of usage and includes 2.5M actions.
- **Cloudflare Queues is not $5 for the queue alone.** It requires the $5/month Workers Paid plan for the account; the 1 million included operations are account-wide for Queues. A 65 KB message and a 127 KB message both count as two operations per write/read/delete.
- **VAT is not mentioned on the US pricing pages.** Inngest, Trigger.dev, Upstash and Temporal list USD prices excluding any applicable taxes; Cloudflare's $5 is also before tax.

## Sources

- Inngest, [Pricing](https://www.inngest.com/pricing) — Free / Pro from $99 / Business from $499, executions and overage rates, seats, concurrency, events, startup discount, FAQ overage wording; checked 2026-12-28.
- Inngest, [Durable Execution limits](https://www.inngest.com/docs/durable-execution/limits) — plan limits table, definition of an execution (run + steps), maximum run length, trace history; checked 2026-12-28.
- Trigger.dev, [Cloud Pricing](https://trigger.dev/pricing) — Free / Hobby $10 / Pro $50 / Custom, included credits, compute per-second table, $0.000025 per run, wait rules, worked example, FAQ; checked 2026-12-28.
- Upstash, [QStash Pricing](https://upstash.com/pricing/qstash) — Free 1,000 messages/day, $1 per 100,000 messages, Fixed 1M $180/month, Fixed 10M $420/month, Prod Pack +$200/month, retry and topic billing, schedule limits; checked 2026-12-28.
- Temporal, [Temporal Cloud Pricing](https://temporal.io/pricing) — $50 per million actions, volume down to $25 per million, $150 credits for 90 days + $5 monthly credit, active/retained storage rates, support add-ons, action types; checked 2026-12-28.
- Cloudflare, [Queues pricing](https://developers.cloudflare.com/queues/platform/pricing/) — Workers Free 10,000 operations/day, Workers Paid 1,000,000 operations/month + $0.40/million, 64 KB operation definition, three operations per message, formula, worked examples, retention; checked 2026-12-28.

## Related guides

More developer infrastructure pricing: [Workflow automation pricing December 2026: Zapier, Make, n8n, Pipedream, Activepieces](/blog/workflow-automation-pricing-december-2026-zapier-make-n8n-pipedream-activepieces-tasks-executions-credits/), [ETL data pipeline pricing December 2026](/blog/etl-data-pipeline-pricing-december-2026-fivetran-airbyte-stitch-hevo-dbt/), [PaaS hosting pricing December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/), [Uptime, SSL and cron monitoring pricing December 2026](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/), [Transactional email pricing December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [LLM observability pricing](/blog/llm-observability-pricing-langfuse-helicone-langsmith-2026/) and [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
