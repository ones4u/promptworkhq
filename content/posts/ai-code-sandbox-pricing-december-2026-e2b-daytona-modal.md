---
title: "AI code sandboxes in December 2026: E2B, Daytona and Modal — what 100,000 sandbox-hours cost ($11,580 to $23,800) and the plan fees that decide the bill"
description: "AI agents need somewhere safe to run the code they write. In December 2026 the three main sandbox providers bill by the second on CPU and memory but price the machine differently: E2B at $0.0504 per vCPU-hour and $0.0162 per GiB-hour with a $150/month Pro plan; Daytona at $0.0706 per core-hour (one core is 2 vCPUs with SMT) and $0.0113 per GiB-hour, with a $250/month Team plan; Modal sandboxes at $0.1419 per core-hour and $0.0240 per GiB-hour because sandboxes pay the non-preemptible rate. The same 2 vCPU / 4 GiB workload for 100,000 hours costs $16,560 on E2B, $11,580 on Daytona and $23,796 as a Modal Sandbox — or $7,913 as a preemptible Modal Function."
slug: ai-code-sandbox-pricing-december-2026-e2b-daytona-modal
date: 2026-12-19
tags: AI sandbox, E2B, Daytona, Modal, pricing, AI agents, December 2026
---

An **AI code sandbox** is the disposable computer an AI agent runs code in: a Python script it generated, a web app it is building, a browser it is clicking through. The agent writes the code, the sandbox executes it in isolation, and the sandbox is paused or deleted when the task is done. **E2B**, **Daytona** and **Modal** are the three most direct vendors for that job in December 2026.

All three bill by the second for CPU and memory while the sandbox runs, and all three give free credits to start. But they do not price the same machine the same way: they count **vCPUs or physical cores**, they treat **preemptible and non-preemptible** work differently, and **plan fees** (E2B Pro $150, Daytona Team $250, Modal Team $250) arrive when you cross a concurrency or session-length limit.

The result, for the **same 2 vCPU / 4 GiB sandbox running 100,000 hours in a month**, ranges from **$11,580 on Daytona at its entry CPU tier** to **$23,796 as a Modal Sandbox** — with E2B at **$16,560** in between. Change the shape and the ranking changes again: a tiny 0.125-core Modal default sandbox costs **$0.0207 an hour**, so 100,000 hours of that is **$2,070**. Shape matters more than vendor.

All rates below were read on **19 December 2026** from E2B's pricing page and billing docs, Daytona's pricing page (the daytona.com pricing card) and billing docs, and Modal's pricing page. Prices are in US dollars, per second or per hour as stated, before tax.

## The three providers at a glance

| | **E2B** | **Daytona** | **Modal** |
| --- | --- | --- | --- |
| Entry plan | Hobby: **$0** with a **$100 one-time credit** | Starter: **$0** + compute, **$200 one-time credits** ($100 for adding a card + $100 for verifying email) | Starter: **$0** + compute, **$30/month** free credits |
| Paid plan | **Pro $150/month** (+ usage) | **Team $250/month** + compute | **Team $250/month** + compute, **$100/month** credits |
| Enterprise | Custom (from **$2,000/month** commit, 500 concurrent) | Custom | Custom |
| CPU rate | **$0.0504 per vCPU-hour** (1 vCPU $0.000014/s) | **$0.0706 per core-hour** (Zen 3 / Ice Lake / Graviton 4 / Arm Cortex / M4); one core = **2 vCPUs** where SMT is on | **Sandbox**: $0.00003942/core/sec = **$0.1419 per physical-core-hour**; **Function** (preemptible): $0.0000131/core/sec = **$0.0472/core-hour** |
| Memory rate | **$0.0162 per GiB-hour** ($0.0000045/GiB/s) | **$0.0113 per GiB-hour** | **Sandbox**: $0.00000667/GiB/sec = **$0.0240/GiB-hour**; **Function**: $0.00000222/GiB/sec = **$0.0080/GiB-hour** |
| Session limit | 1 hour Hobby / **24 hours Pro** (pausing resets it) | **24 hours Starter / 48 hours Team** | No fixed plan session limit; billed while running |
| Concurrency included | 10 Hobby / **100 Pro** (to 1,100 with add-ons) | **100 Starter / 5,000 Team** | **250 containers Starter / 10,000 Team** |
| Max sandbox | 8 vCPU / 8 GiB Hobby; up to 32 vCPU / 32 GiB Pro on request | Up to 64 cores / 128 GiB | Burst to 4 cores / 8 GiB on the default sandbox |
| GPU | No GPU rate published | **Yes** — from RTX 4090 $0.57/hr to B300 $5.17/hr | **Yes** — from T4 $0.54/hr to B300 $8.99/hr |
| Billing stop | Running only; paused/killed sandboxes not billed | Stopped/paused not billed for compute; persistent disk still billed | Scale to zero ends billing; default **60-second keepalive** after last input is billed |

## What each provider charges, line by line

### E2B: $0.0504 per vCPU-hour, $0.0162 per GiB-hour, $150 for Pro

E2B charges a plan fee plus per-second usage. The rates are the same on Hobby and Pro: **$0.000014 per vCPU per second** (about **$0.0504 per vCPU-hour**) and **$0.0000045 per GiB per second** (about **$0.0162 per GiB-hour**). Disk is included (10 GiB free on Hobby, 20 GiB free on Pro on the pricing table).

The formula from E2B's docs is `(vCPUs × $0.000014 + GiB × $0.0000045) × seconds running`. E2B's own worked example: a default **2 vCPU / 512 MiB** sandbox costs **$0.00003025 a second, about $0.109 an hour**. A 1 vCPU / 0.5 GiB sandbox is **$0.0585 an hour** — the $100 Hobby credit covers about 1,700 hours of that, or about 918 hours of the 2 vCPU example.

The limits are where the plan fee comes in. Hobby allows **10 concurrent sandboxes** and **1-hour** continuous sessions. Pro ($150/month) raises that to **100 concurrent** sandboxes, **24-hour** sessions and up to **32 vCPU / 32 GiB** on request (contact support). Extra concurrency is sold in packs: **+500 sandboxes for $500/month**, up to 1,100 (`+$1,000/month` for Pro++ 1,100 on the pricing estimator); SSO is a **$300/month** add-on on Pro. Enterprise starts at a **$2,000/month commit** with 500 concurrent included. Paused sandboxes keep their state indefinitely and do not count toward concurrency; pausing resets the continuous-runtime clock. The pricing page lists vCPU, RAM and disk only — **no GPU rate**.

### Daytona: $0.0706 per core-hour at entry, with a core = 2 vCPUs

Daytona bills by the second on **cores** and GiB. The entry class (AMD Zen 3, Intel Ice Lake, AWS Graviton 4, Arm Cortex, Apple M4) is **$0.0706 per core-hour**; Zen 4 / Intel Rapids / Graviton 5 / M4 Pro is **$0.118**, and Zen 5 / M5 Pro **$0.164**. Memory is **$0.0113 per GiB-hour**. Ephemeral SSD is free; persistent block storage, volumes, snapshots and images are **$0.000108 per GiB-hour**. Windows costs **$0.12 per core-hour** extra and macOS **$0.00574 per core-hour**; Linux is $0.

The unit matters: **one core equals 2 vCPUs where SMT is available and enabled**, and 1 vCPU where it is not (Daytona's FAQ names AWS Graviton, Arm Cortex and Apple silicon among chips without SMT). So a "2 cores / 4 GiB" sandbox is 4 vCPUs on an SMT chip. Daytona's own pricing estimator shows **2 Zen 3 cores + 4 GiB + 32 GiB ephemeral disk for 2,000 hours = $373** — $282 for the cores, $91 for memory, **$0.1865 an hour**.

The plans: **Starter $0 + compute** (100 concurrent sandboxes, 7 GPUs, 24-hour sessions, 3 organization members, $200 one-time credits). **Team $250/month + compute** (5,000 sandboxes, 50 GPUs, 48-hour sessions, unlimited members, **$100/month** in credits). Enterprise custom. **Preemptible capacity is 30% off cores and memory**, but may be reclaimed. Region selection multiplies the list price by **1.15–2x**. Stopped or paused sandboxes are not billed for compute, though persistent disk keeps billing.

GPUs, per hour: Nvidia GB10 $0.06, RTX 4090 $0.57, RTX 5090 $0.74, L40S $1.14, RTX PRO 6000 $1.95, H100 $2.47, H200 $2.87, AMD MI355X $3.56, B200 $4.30, B300 $5.17.

### Modal: $0.1419 per core-hour for Sandboxes, a third of that for Functions

Modal's list CPU rate is **$0.0000131 per physical core per second** (about **$0.0472 per core-hour**, and one physical core is 2 vCPUs), with memory at **$0.00000222 per GiB per second** (about **$0.0080 per GiB-hour**). But **Sandboxes are priced at the non-preemptible rate**, which is **3x**: $0.00003942 per core per second (**$0.1419 per core-hour**) and $0.00000667 per GiB per second (**$0.0240 per GiB-hour**). Modal's FAQ says this plainly: "Modal Sandboxes are priced at the rate of non-preemptible Functions"; Functions are preemptible by default, and setting non-preemptible execution triples the CPU and memory rate for any container.

A **default-sized Sandbox** — the minimum 0.125 core and 128 MiB — costs **$0.0207 an hour** and can burst to 4 cores and 8 GiB reliably. Compute is charged on whichever is higher, what you request or what you use, with a minimum of 0.125 cores and 128 MiB per container. Modal bills during application load time and during processing, and by default keeps containers alive for **60 seconds after the last input**, which is also billed; the timeout is configurable. Region selection is **1.15–1.75x** the base price. Volumes are **$0.09 per GiB-month**, and network egress is **$0.04 per GiB** after the plan's allowance (1 TiB/month Starter, 10 TiB/month Team).

Plans: **Starter $0 + compute** with **$30/month free credits**, 3 seats, 250 containers, 10 concurrent GPUs; **Team $250/month + compute** with **$100/month** credits, unlimited seats, 10,000 containers, 50 concurrent GPUs; Enterprise custom. Model APIs on Modal are billed per token from the first request and are not covered by the included compute.

GPUs, per hour (GPU only — CPU and memory are billed on top): T4 $0.54, L4 $0.74, A10 $0.99, L40S $1.99, A100 40GB $2.19, A100 80GB $2.69, RTX PRO 6000 $3.39, H100 $4.29, H200 $4.99, B200 $7.49, B300 $8.99.

## The same sandbox, priced three ways

A **2 vCPU / 4 GiB** sandbox is a common agent shape (E2B's code-interpreter template uses 2 vCPU / 2 GiB; its desktop template 8 vCPU / 8 GiB). For one hour:

| Provider and shape | Hourly rate | 1,000 hours | 100,000 hours |
| --- | --- | --- | --- |
| **E2B**, 2 vCPU / 4 GiB | **$0.1656** (2 × $0.0504 + 4 × $0.0162) | $165.60 | **$16,560** |
| **Daytona**, 1 core (= 2 vCPU) / 4 GiB, entry class | **$0.1158** ($0.0706 + 4 × $0.0113) | $115.80 | **$11,580** |
| **Daytona**, 2 cores (= 4 vCPU) / 4 GiB, entry class | **$0.1864** | $186.40 | **$18,640** |
| **Daytona**, preemptible, 1 core / 4 GiB | **$0.08106** (30% off) | $81.06 | **$8,106** |
| **Modal Sandbox**, 1 physical core (= 2 vCPU) / 4 GiB | **$0.2380** ($0.1419 + 4 × $0.0240) | $237.96 | **$23,796** |
| **Modal Function** (preemptible), 1 core / 4 GiB | **$0.0791** ($0.0472 + 4 × $0.0080) | $79.13 | **$7,913** |
| **E2B**, 1 vCPU / 0.5 GiB | **$0.0585** | $58.50 | **$5,850** |
| **Modal**, default Sandbox (0.125 core / 128 MiB) | **$0.0207** | $20.70 | **$2,070** |

Add the plan fees that the concurrency requires. **100,000 sandbox-hours in a 30-day month (720 hours) is an average of 139 sandboxes running non-stop.** That is over E2B Pro's included 100 concurrent (so Pro + the $500/month Pro+ concurrency pack: **$16,560 + $150 + $500 = $17,210**), over Daytona Starter's 100 concurrent (so Team, $250/month: **$11,580 + $250 = $11,830**), and within Modal Starter's 250 containers (so **$23,796** with no plan fee). If your traffic is all at once for a shorter burst — say 500 concurrent sandboxes for 200 hours — the concurrency ceiling decides the plan instead of the average.

## Worked examples

**A support bot: 1,000 sessions a day, 3 minutes each, on E2B.** At 2 vCPU / 512 MiB, a sandbox costs $0.00003025 a second. 1,000 × 180 seconds × $0.00003025 = **$5.45 a day**, about **$163 a month**. The $100 Hobby credit covers the first 18 days of that rate.

**Daytona's own estimator: 2 cores + 4 GiB, 2,000 hours.** $282 of cores + $91 of memory = **$373 a month**; ephemeral disk is free. On the preemptible rate the same shape would be about 30% less, but can be reclaimed.

**A batch job on Modal that can be preempted.** If the work is a Function rather than a Sandbox, the same 1 core / 4 GiB costs **$0.0791 an hour** rather than $0.2380 — 100,000 hours is **$7,913** instead of $23,796. Modal Sandboxes cannot be preempted, so they pay the 3x non-preemptible rate; that is the single biggest lever on a Modal bill.

**A GPU task, one H100 for 100 hours.** Daytona lists H100 at $2.47 per hour → **$247** of GPU, plus its core and memory charges. Modal lists H100 SXM5 at $4.29 per hour → **$429** of GPU alone, plus CPU and memory for the container (for example, 4 physical cores and 32 GiB adds 4 × $0.0472 + 32 × $0.0080 = $0.44 an hour at preemptible Function rates, or 3x that on a Sandbox). E2B publishes no GPU rate.

## Reading the bill: five things that move the number

1. **vCPU or core?** E2B prices vCPUs directly. Daytona's core is 2 vCPUs with SMT and 1 vCPU without it, so the same "2 vCPU" costs twice as many cores on an Arm or Apple chip. Modal's core is a physical core (2 vCPUs).
2. **Preemptible or not?** Daytona's preemptible rate is 30% off but "may be reclaimed". Modal's Sandboxes are non-preemptible and pay 3x the Function rate; its Functions are preemptible by default.
3. **Keepalives and load time.** Modal bills container load time and, by default, the 60 seconds after the last input before scale-to-zero. Make the timeout shorter if your agent runs in short bursts.
4. **Paused or stopped sandboxes.** E2B pauses free (and pausing resets the 1-hour or 24-hour continuous-runtime clock). Daytona does not bill compute for stopped or paused sandboxes, but persistent disk keeps billing. Modal stops billing once it has scaled to zero. No one bills compute for sandboxes that are not running.
5. **Regions and OS.** Daytona's region selection is 1.15–2x base prices, plus $0.12 per core-hour for Windows and $0.00574 for macOS. Modal's region selection is 1.15–1.75x base prices. E2B's pricing page lists no regional multiplier.

## Quick checklist

1. **Build your shape first, then compare.** A 2 vCPU / 4 GiB sandbox for 100,000 hours is $11,580 on Daytona (entry class, 1 core), $16,560 on E2B, $23,796 as a Modal Sandbox — but a 0.125-core Modal default is $2,070 for the same hours.
2. **Check the concurrency ceiling for the plan you picked.** 100,000 hours in a month needs ~139 running at once: E2B Pro includes 100 (Pro+ pack $500/month for 600), Daytona Starter 100 (Team $250/month for 5,000), Modal Starter 250 containers.
3. **Use the free credits as a trial budget.** E2B: $100 one-time on Hobby. Daytona: $200 one-time on personal organizations ($100 for a card + $100 for email verification). Modal: $30 a month, every month, on Starter.
4. **If the job can tolerate preemption, say so.** Daytona preemptible saves 30%; Modal Functions are preemptible by default and cost a third of Sandbox rates.
5. **Watch the keepalive.** Modal's 60-second idle window is billed by default; set it to what your agent actually needs.
6. **Count disk and egress separately.** Daytona persistent storage and volumes are $0.000108 per GiB-hour, Modal volumes $0.09 per GiB-month and egress $0.04 per GiB after the included allowance.
7. **Need GPUs?** Daytona and Modal publish GPU rates (Daytona H100 $2.47/hr, Modal H100 SXM5 $4.29/hr, each plus CPU and memory); E2B publishes no GPU rate.

Rates and plan features in this guide were read from the vendors' own pages on 19 December 2026 and may change; check the vendor page before committing. This is general information, not a recommendation to buy any plan.

## Sources

- E2B, [Pricing](https://e2b.dev/pricing) — Hobby free with $100 one-time credit, sessions up to 1 hour, 10 concurrent sandboxes, up to 8 vCPU / 8 GiB; Pro $150/month (+ usage), sessions up to 24 hours, 100 concurrent expandable to 1,100, up to 32 vCPU / 32 GiB on request, SSO add-on $300/month, +500 concurrency $500/month; Enterprise from $2,000/month commit with 500 concurrent; per-second rates: vCPU $0.000014/s each (1–8), $0.000224/s (16), $0.000448/s (32); memory $0.00000225/s (0.5 GiB) to $0.000036/s (8 GiB); disk 10 GiB Hobby / 20 GiB Pro free; template defaults (base 2 vCPU / 512 MiB, code interpreter 2 vCPU / 2 GiB, desktop 8 vCPU / 8 GiB); checked 19 December 2026.
- E2B, [Billing & limits](https://docs.e2b.dev/billing) and [How do I calculate the price of a sandbox?](https://docs.e2b.dev/faq/calculate-sandbox-price) — plan table (Pro $150/month, Hobby $100 one-time credit, max continuous runtime 1 hour / 24 hours, concurrent sandboxes 10 / 100–1,100, paused sandbox retention unlimited), cost formula, $0.0504 per vCPU-hour and $0.0162 per GiB-hour, 2 vCPU / 512 MiB example about $0.109/hour, no charge while paused or killed; checked 19 December 2026.
- Daytona, [Pricing](https://www.daytona.com/pricing) — rates: compute core/hour $0.0706 (Zen 3 / Ice Lake / Graviton 4 / Arm Cortex / M4), $0.118 (Zen 4 / Rapids / Graviton 5 / M4 Pro), $0.164 (Zen 5 / M5 Pro); memory $0.0113/GiB/hour; ephemeral SSD $0; persistent block, volumes, snapshots, images $0.000108/GiB/hour; Linux $0, macOS $0.00574, Windows $0.12 per core-hour; GPUs GB10 $0.06 to B300 $5.17; Starter $0 + compute with $100 for adding a card + $100 for verifying email, 100 sandboxes, 7 GPU cards, 24-hour sessions, 3 members; Team $250 + compute, $100/month credits, 5,000 sandboxes, 50 GPUs, 48-hour sessions, unlimited members; Enterprise custom; preemptible 30% off cores and memory; region selection 1.15–2x base prices; one core = 2 vCPUs where SMT is available; billed per second; stopped or paused sandboxes not billed for compute; 2 cores + 4 GiB for 2,000 hours = $373; checked 19 December 2026.
- Daytona, [Billing docs](https://www.daytona.com/docs/billing.md) — compute billed on the higher of guarantee or use, per second, priced per hour; image builds; stopped/paused not billed for compute but persistent disk and saved memory billed; preemptible lower price; CPU type tiers; region multiplier; checked 19 December 2026.
- Modal, [Pricing](https://modal.com/pricing) — GPU per-second rates (B300 $0.002497/s to T4 $0.000150/s); CPU $0.0000131/core/s (physical core, 2 vCPU equivalent; minimum 0.125 cores); memory $0.00000222/GiB/s (minimum 128 MiB); volumes $0.09/GiB/month; egress $0.04/GiB; Starter $0 + compute, $30/month credits, 3 seats, 250 containers, 10 GPU concurrency, 1 TiB egress; Team $250 + compute, $100/month credits, unlimited seats, 10,000 containers, 50 GPU concurrency, 10 TiB egress; Enterprise custom; Modal Sandbox pricing: CPU non-preemptible $0.00003942/core/sec, memory non-preemptible $0.00000667/GiB/sec, default-sized Sandbox $0.0207/hour; region selection 1.15–1.75x; non-preemptible execution 3x base; 60-second keepalive billed by default; Sandboxes priced at non-preemptible Function rates; checked 19 December 2026.
