---
title: "AI support agents in December 2026: Intercom Fin, Zendesk and Tidio at 1,000 conversations a month"
description: Three ways to bill the same job — $0.99 per outcome, $1.50 per verified resolution, or a quota of conversations where AI and humans share the same pot. What each definition of the billable unit costs a 3-person team, and which one you are better off failing on.
slug: ai-support-agents-intercom-zendesk-tidio-2026
date: 2026-12-18
tags: AI tools, SaaS pricing, customer support
---

Customer support is the first AI category where the price list stopped quoting a subscription and started quoting a unit of work. Intercom sells **outcomes** at $0.99. Zendesk sells **verified resolutions** at $1.50, with an allowance built into the plan. Tidio sells **conversations** in quotas where the AI and your team draw from the same pot.

The three units are not synonyms, and the difference decides more of the bill than the rate does. Below are the plans each company published on **18 December 2026**, then the same month of support costed on all three.

## The workload

A small team: **3 human agents**, **1,000 incoming conversations a month**, of which the AI agent resolves **70%** — 700 resolved without a human, 300 escalated. That 70% is the assumption each vendor's own marketing implies is achievable; Intercom's page quotes a customer at a 79% resolution rate, and Tidio's Plus plan advertises "AI that solves up to 70% of customer problems".

## Intercom: $0.99 per outcome, plus seats

Fin AI Agent is on every Intercom plan at **$0.99 per outcome**; Fin Voice, if you use it, is **$1.99 per voice outcome**. The helpdesk seats are priced separately. On the annual view, **Essential is $19 per seat a month against a $29 list price**, a 35% saving shown as a new-customer offer; the Advanced and Expert tiers appear on the same page without a seat price in that view, so a team that needs workflow automation or SLAs has to get a quote.

Intercom also sells Fin without its helpdesk — "use Fin with an existing helpdesk such as Salesforce, Hubspot, or Freshdesk" — and lists three add-ons: **Pro from $100 per workspace a month** (including analysis of 500 conversations), **Copilot at $29 per teammate a month**, and **Proactive Support Plus from $99 per workspace a month**.

What counts as an outcome is the thing to read closely. Intercom bills one outcome per conversation when:

- the customer confirms the issue is resolved, **or**
- the customer does not ask for more help after Fin responds, **or**
- Fin completes a workflow (a "Procedure", which includes hand-offs).

The protections are real: you are charged at most once per conversation however many questions Fin answers, an outcome is refunded if the conversation is reopened, and nothing is charged if Fin cannot answer or the customer asks for a human.

The three-agent, 1,000-conversation month on Essential comes to:

| Line | Amount |
| --- | --- |
| 3 seats × $19 (annual, new-customer price) | $57.00 |
| 700 outcomes × $0.99 | $693.00 |
| **Monthly total** | **$750.00** |

That is **75 cents per conversation**. At the $29 list seat price the total is $780. And the arithmetic is linear in the resolution rate: at 50% resolution it is $552; at 85% it is $899.

## Zendesk: a resolution allowance, then $1.50 or $2.00

Zendesk's plan prices per agent a month, annual and monthly:

| Plan | Annual | Monthly | Included resolutions |
| --- | --- | --- | --- |
| Support Team | $19 | $25 | 5 per agent/month |
| Suite Team | $55 | $69 | 5 per agent/month |
| Suite Professional | $115 | $149 | 10 per agent/month |

All plans cap the annual allocation at **10,000** automated resolutions. Beyond the allowance, the pricing page lists **$1.50 for a committed automated resolution and $2.00 pay-as-you-go**.

Since **18 May 2026** Zendesk has been moving accounts to a **resolution tier** model, and this is where its price list is genuinely different from the other two:

| Tier | What it is | Billed? |
| --- | --- | --- |
| Assisted escalation | The AI helped, but a human resolved it | No |
| Contained resolution | The AI answered and the customer did not follow up, but the conversation failed the verification check | No |
| Verified resolution | The AI answered, the customer did not follow up, and an LLM check of the conversation confirms it was resolved | Yes |

The allowance is no longer a count of resolutions but a **currency pool** funded per agent seat per month — **$2 on Support Team, $5 on Suite Team and Professional, $10 on Enterprise**, capped at $5,000 a year — and it is drawn down at the tier price of whatever resolution is used. Conversations end 72 hours after the first message on messaging and email, or at hang-up on voice.

Costing the same month, on Suite Team with the pricing page's committed rate:

| Line | Amount |
| --- | --- |
| 3 agents × $55 | $165.00 |
| Resolution allowance, 3 × $5 | −$6.00 |
| 700 verified resolutions × $1.50 | $1,050.00 |
| **Monthly total** | **$1,209.00** |

That is **$1.21 per conversation** — 61% more than Intercom for the same workload. Two caveats make the comparison less brutal than it looks. First, Zendesk does not publish the per-resolution tier prices that apply to accounts on the new allowance model; $1.50 is the committed rate its pricing page shows, and an account on tiers is quoted individually, so the real figure depends on the contract. Second, Zendesk's definitions are the strictest of the three: a conversation the AI handled but a verification model judged unresolved is free, where Intercom would bill an outcome for the same silence.

## Tidio: conversation quotas, with AI and humans sharing one pot

Tidio does not sell resolutions. It sells **conversations**, and a conversation counts once **Lyro or your team replies in it** — however many messages follow, and whether or not Lyro resolved anything. The quota is shared between the AI and your human team.

| Plan | Price (annual billing) | Conversations |
| --- | --- | --- |
| Starter | $33/mo ($390/yr) | 50 AI + human |
| Growth | from $63/mo ($750/yr) | 100, up to 1,000 on a slider |
| Plus | from $300/mo plus usage | custom |
| Premium | custom | from 3,000 Lyro conversations, pay-per-resolution by agreement |

Add-ons on the annual view: **Flows $24/mo**, **Inbox AI from $8/mo**, **Help Center $10/mo**, **Voice $16/mo**. There is also a free plan.

Tidio is the cheapest of the three at the entry point — 10 seats are included, where Intercom charges $19–29 per seat — and the most expensive per resolution, because the unit ignores whether the AI succeeded. At 1,000 conversations a month with a 70% AI resolution rate, Intercom bills 700 units and Tidio bills 1,000.

The published unit rates are $0.66 per conversation on Starter ($33 for 50) and $0.63 on Growth ($63 for 100). Tidio's Growth slider goes up to 1,000 conversations, but the page does not print the price at that volume, so a 1,000-conversation month costs **roughly $630–660** on those unit rates and is quoted in the app rather than on the price list. Treat that as an estimate, not a quote. Pay-per-resolution exists only on Premium, by agreement, with a guaranteed 50% Lyro resolution rate.

## The three bills side by side

| | Intercom | Zendesk | Tidio |
| --- | --- | --- | --- |
| Billable unit | Outcome | Verified resolution | Conversation |
| Rate | $0.99 | $1.50 committed / $2.00 PAYG | in quota |
| Seats | $19–29 each | $19–149 each | included (10 on Starter/Growth) |
| 3 agents, 1,000 conversations, 70% resolved | **$750** | **≈$1,209** | **≈$630–660** |
| Per conversation | $0.75 | $1.21 | $0.63–0.66 |
| Fail the AI's answer | Free | Free | Billed |
| AI hands to a human | Free | Free (assisted escalation) | Billed |
| Cost if the AI gets better | Rises | Rises | Flat |

The last row is the one to think about. On Intercom and Zendesk, a better AI agent costs you more, because more resolutions are billable; on Tidio it costs nothing extra, because the conversation was going to be billed anyway. For a team at 40% resolution and aiming for 80%, the two per-resolution vendors will roughly double the AI line as the product improves — and the seat line will fall as human headcount stops growing. That is the intended trade, but it belongs in the model before you sign, not after.

## Which unit fits which team

- **A team that wants the AI to fail cheaply and improve fast**: Intercom. The outcome definition is the most forgiving of the three (silence after an answer counts, reopenings are refunded, hand-offs through a standard flow are free) and there is no charge for a conversation the AI cannot handle.
- **A team that already has a helpdesk and wants the AI layer only**: Intercom Fin without the Intercom helpdesk, or Zendesk's tiers if the existing stack is Zendesk. A verified-resolution model rewards a clean knowledge base, because unverified answers come free.
- **A team with low resolution rates, or a human-heavy mix**: Tidio. Paying per conversation means paying the same whether Lyro solves it or your team does, which is a bad deal at 80% resolution and a reasonable one at 30%.
- **A team at high volume**: read the Zendesk allowance mechanics before the rate. The allowance is a currency pool capped at $5,000 a year on Enterprise, and overage is billed monthly regardless of your subscription term; buying allowance ahead of overage is explicitly cheaper than paying overage.

## What we did not verify

These are the plans, prices and definitions the three vendors published on **18 December 2026**, in US dollars, before tax. We have not run 1,000 conversations through all three, so the 70% resolution rate is an assumption for comparison, not a measured outcome — real resolution rates depend on the knowledge base and the question mix, and Intercom's and Zendesk's own definitions mean their "resolution" numbers are counted differently from each other. Zendesk's per-resolution tier prices for accounts on the post-May-2026 model are not published, so its figure here uses the committed rate from its pricing page. Tidio's price at 1,000 conversations is set by an in-app slider and is not on the page.

## Sources

- Intercom, [Pricing](https://www.intercom.com/pricing) — Essential $19 per seat/month annual with $29 list price and 35% new-customer saving, Fin AI Agent at $0.99 per outcome on all plans including use with an existing helpdesk, Fin Voice $1.99 per voice outcome, the outcome definition (customer confirms, no further help requested, or a Procedure completes including hand-offs), one outcome per conversation with refunds on reopening, no charge if Fin cannot answer or a human is requested, Pro from $100 per workspace/month, Copilot $29 per teammate/month, Proactive Support Plus from $99 per workspace/month, checked 18 December 2026.
- Zendesk, [Pricing](https://www.zendesk.com/pricing/) — Support Team $19 annual / $25 monthly, Suite Team $55 / $69, Suite Professional $115 / $149 per agent/month; 5 included automated resolutions per agent/month on Support and Suite Team and 10 on Professional, up to 10,000 a year; committed automated resolutions $1.50 and pay-as-you-go $2.00, checked 18 December 2026.
- Zendesk help, [About automated resolution tiers](https://support.zendesk.com/hc/en-us/articles/9570369117338-About-automated-resolution-tiers) — tiers introduced 18 May 2026, verified resolution billed, contained resolution and assisted escalation not billed, LLM verification of resolved conversations, messaging and email conversations ending 72 hours after the first message, checked 18 December 2026.
- Zendesk help, [Managing resolution allowances](https://support.zendesk.com/hc/en-us/articles/10479587390106-Managing-resolution-allowances) — default allowance of $2 per agent seat/month on Support Team and $5/$10 on Suite plans, $5,000 annual maximum, allowance as a currency pool across tiers, overage billed monthly, checked 18 December 2026.
- Tidio, [Pricing](https://www.tidio.com/pricing/) — Starter $33/month billed annually ($390/year) for 50 AI + human conversations, Growth from $63/month ($750/year) for 100 conversations scaling to 1,000, Plus from $300/month plus usage, Premium custom with pay-per-resolution by agreement from 3,000 Lyro conversations, add-ons Flows $24, Inbox AI from $8, Help Center $10, Voice $16, checked 18 December 2026.
