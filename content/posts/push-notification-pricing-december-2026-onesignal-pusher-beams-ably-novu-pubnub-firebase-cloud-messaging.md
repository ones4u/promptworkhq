---
title: "Push notification pricing in December 2026: OneSignal from $19 a month plus $0.012 per MAU, Pusher Beams $29 for 10,000 devices, Ably $29, Novu $30, PubNub $25 — and Firebase Cloud Messaging, which is free"
description: "OneSignal's free plan now stops mobile push at 1,000 monthly active users (new customers from 1 September 2026, existing from 1 October 2026); Growth is $19 a month plus $0.012 per mobile MAU, and web push costs $0.004 per subscriber. Firebase Cloud Messaging is free with no message price. Pusher Beams charges by device from $29 for 10,000, Ably from $29 for 1,000 MAU ($0.05 per extra), Novu from $30 for 30,000 workflow runs, and PubNub $25 for 500 MAU. Here is what 1,000, 10,000, 50,000 and 100,000 users cost on each — checked 25 December 2026."
slug: push-notification-pricing-december-2026-onesignal-pusher-beams-ably-novu-pubnub-firebase-cloud-messaging
date: 2026-12-25
tags: push notifications, OneSignal, Firebase Cloud Messaging, Pusher Beams, Ably, Novu, PubNub, SaaS pricing, December 2026
---

**Push notifications come in two prices: free, and per-user.** Firebase Cloud Messaging (FCM) is a no-cost Firebase product with no per-message charge. Every managed platform on top of it bills by one of four meters — **monthly active users (MAU)**, **subscribers/devices**, **workflow runs**, or **transactions** — and the meter you pick matters more than the headline price. OneSignal, the most common choice for a small app, changed its free plan in autumn 2026: mobile push and in-app messages are now unlimited only for organisations with **fewer than 1,000 MAU**, and Growth costs **$19 a month plus $0.012 per mobile MAU** (and **$0.004 per web push subscriber**).

Below are the December 2026 prices for six ways to send a push: **OneSignal, Firebase Cloud Messaging, Pusher Beams, Ably, Novu and PubNub** — all from the providers' own pricing pages — followed by the same four user counts priced on each.

All figures were checked on **25 December 2026** (checked 2026-12-25) on the vendors' own pricing pages and documentation. Prices are US dollars, exclude tax, and are monthly unless stated.

## The rate card at a glance

| Service | Free tier | First paid plan | Main meter | Overage / unit rate | Quotes only |
| --- | --- | --- | --- | --- | --- |
| **Firebase Cloud Messaging (FCM)** | Free, no message price | — | None (speed limits) | $0 | — |
| **OneSignal** | Mobile push & in-app under **1,000 MAU**; web push 10,000 subscribers per send; 10,000 emails/mo | **Growth from $19/mo** | Mobile MAU, web push subscribers, email sends | **$0.012/MAU**; **$0.004/web push subscriber**; $1.50 per 1,000 emails after 20,000 free | Professional, Enterprise |
| **Pusher Beams** | Sandbox: **1,000 subscribers** | **Startup $29/mo** (10,000) | Subscribed devices | Tiered by device count | — |
| **Ably** | **500 MAU**, 6M messages/mo, 500 connections | **Pro $29/mo** (1,000 MAU) | Monthly active users | **$0.05 per MAU** over the bundle | Enterprise |
| **Novu** | **10,000 workflow runs/mo**, 5 workflows | **Pro $30/mo** (30,000 runs) | Workflow runs (one per subscriber per workflow) | **$1.20 per 1,000 runs**; subscribers unlimited | Enterprise |
| **PubNub** | **200 MAU or 1M transactions** | **Intro $25/mo** (500 MAU, 1.5M transactions) | MAU + transactions; storage | **$0.15 per MAU** over; storage $8/GB | Pro |

## OneSignal: the free plan changed on 1 September 2026, and Growth is metered

OneSignal's Free plan used to include unlimited mobile push. From **1 September 2026** for new organisations and **1 October 2026** for existing ones, it includes mobile push and in-app messaging only for organisations with **fewer than 1,000 monthly active users** (measured over a trailing 30-day period, across all apps in the organisation).

| OneSignal plan | Price | What is included |
| --- | --- | --- |
| **Free** | $0 | Mobile push and in-app messages under **1,000 MAU**; web push up to **10,000 subscribers per send**; **10,000 emails a month**; basic automation and analytics; OneSignal AI and MCP |
| **Growth** | **From $19/mo** plus usage | Mobile push **$0.012 per MAU** (in-app messaging included with mobile push, unlimited impressions); web push **$0.004 per subscriber**; email 20,000 free sends then **$1.50 per 1,000**; SMS/RCS available; month-to-month |
| **Professional** | Custom (annual contract) | Volume-based pricing, contact sales |
| **Enterprise** | Custom (annual contract) | Contact sales |

Rules that change the bill:

- **What counts as a MAU:** each mobile subscription with at least one session in your billing cycle, **whether or not the user has opted in to push** — mobile includes iOS, Android, Huawei, Amazon, macOS, Windows and Chrome extensions. A person using the app on two phones counts as **two MAU**. Web push, email and SMS subscriptions do not count toward MAU.
- **Billing rounds** to increments of 10 MAU (rounded down). Usage is a fixed platform fee plus variable usage.
- **What happens at the free limit:** you get notices at 75%, 90% and 100% of the limit and **24 hours to upgrade** before mobile push and in-app messages pause. Web push, email and SMS keep working under the free plan's own limits — web push and email do not depend on MAU.
- **When you cross the limit:** on the Free plan you are stuck until you upgrade; a deleted subscription re-enables the plan 30 days after deletion if you stay under 1,000 MAU for that period.
- **Worked Growth bills** (one platform fee + $0.012 × MAU): 2,000 MAU = **$43/mo**; 5,000 = **$79/mo**; 10,000 = **$139/mo**; 50,000 = **$619/mo**. Web push on Growth: 10,000 subscribers = $19 + $40 = **$59/mo**; 50,000 = **$219/mo**.

OneSignal's own pricing FAQ says the Growth plan includes "unlimited sends", so the variable is the size of your audience, not how many notifications you send.

## Firebase Cloud Messaging: free, with limits on speed rather than volume

FCM is listed among Firebase's **no-cost products** on the Firebase pricing page (alongside A/B Testing, Analytics, App Check, Crashlytics, In-App Messaging and Performance Monitoring) and Google's FCM product page says "There's no cost to using Cloud Messaging." There is no per-message charge and no monthly message cap.

The limits are on throughput and message size (from Google's FCM quotas, as summarised in December 2026):

| FCM limit | Number |
| --- | --- |
| Messages per project | **600,000 a minute** by default |
| Messages to one Android device | 240 a minute and 5,000 an hour |
| Collapsible messages to one device | Burst of 20 per app, then 1 every 3 minutes |
| Message size | 4,096 bytes (2,048 for topic messages) |
| Devices in one multicast call | **500** |

The costs sit around FCM, not in it: storing device tokens/installation IDs, your own server or Cloud Functions to send (Firebase Cloud Functions requires the pay-as-you-go Blaze plan; Google lists 2 million function invocations a month at no cost), and an **APNs authentication key** for iOS. FCM delivers the message; **segmentation, scheduling, analytics and in-app message flows you build yourself**. That is exactly what the paid platforms sell.

## Pusher Beams: $29 for 10,000 devices, unlimited notifications

Pusher Beams prices by **subscribed devices**, not MAU, and all tiers include unlimited notifications.

| Plan | Price | Subscribers (devices) | Support |
| --- | --- | --- | --- |
| **Sandbox** | Free | **1,000** | Standard |
| **Startup** | **$29/mo** | 10,000 | Standard |
| **Pro** | **$99/mo** | 50,000 | Standard |
| **Business** | **$199/mo** | 115,000 | Premium |
| **Premium** | **$399/mo** | 250,000 | Premium |

Beams covers web and mobile push (not desktop push). The per-device meter means the price depends on how many devices have opted in, not how many people opened the app this month — so a seasonal app with a large list but few monthly actives can pay more on Beams than on an MAU-priced service, and a highly active audience can pay less.

## Ably: $29 for 1,000 MAU, with push included in the MAU price

Ably moved new accounts to MAU pricing: one price covers every product, including **push notifications**, Pub/Sub, Chat and Spaces.

| Plan | Price | Included MAU | Extras |
| --- | --- | --- | --- |
| **Free** | $0 | **500 MAU** | 6,000,000 messages/mo, 500 concurrent connections, 500 channels, community support; going over restricts the account (1,600 messages/hour) until the next month |
| **Pro** | **$29/mo** (billed annually) | **1,000 MAU** | 99.999% uptime SLO, email support; **$0.05 per MAU** over the bundle |
| **Business** | **$349/mo** (billed annually) | 1,000 MAU | 99.999% SLA, SOC 2, HIPAA BAA, regional routing, guided onboarding; $0.05 per MAU over |
| **Enterprise** | Custom | Custom | SSO/SCIM, dedicated support, annual only |

An MAU at Ably is a person who used the app through Ably in a calendar month, identified by your `clientId` — a connection or a REST request both count; servers and agents do not. Ably adds no charge for push on top of the MAU price.

## Novu: $30 for 30,000 workflow runs, subscribers unlimited

Novu (open-source notification infrastructure) bills per **workflow run** — one execution of a workflow for one subscriber, however many channels it sends on. Subscribers are unlimited on every plan, and the fallback email, SMS or push inside a run costs nothing extra from Novu — **provider costs** (what Twilio, SES or FCM charge you) are separate.

| Plan | Price | Workflow runs/mo | Overage | Notes |
| --- | --- | --- | --- | --- |
| **Free** | $0 | **10,000** | Stops at cap | 5 workflows, 2 environments, 3 team members, 24-hour activity feed |
| **Pro** | **$30/mo** | **30,000** | **$1.20 per 1,000** | 20 workflows, 7-day activity feed, remove branding, more channels active |
| **Team** | **$250/mo** | **250,000** | $1.20 per 1,000 | 100 workflows, 10 environments, unlimited team members, RBAC, 90-day activity feed |
| **Enterprise** | Custom | 5M+ | Contract | SSO/SAML, SCIM, HIPAA, self-hosted option |

Triggering a workflow to a topic of 100 subscribers counts as **100 runs**. Runs across all environments count toward the same monthly total. The open-source Novu Community Edition can be self-hosted at no licence cost.

## PubNub: $25 for 500 MAU — but there are transactions too

PubNub bills by **MAU and transactions** (each MAU includes 3,000 transactions).

| Plan | Price | MAU included | Transactions included | Over MAU |
| --- | --- | --- | --- | --- |
| **Free** | $0 | **200 MAU** or 1M transactions | 1M | Restricted |
| **Intro** | **$25/mo** | **500 MAU** | 1.5M | **$0.15 per MAU**; may not buy extra MAU in advance |
| **Growth** | **$98/mo** | **1,000 MAU** | 3M | **$0.15 per MAU**; multi-region processing, audit log, SOC 2 |
| **Pro** | Custom | Custom | Custom | 99.999% SLA, SAML SSO, HIPAA BAA |

Message storage is included as 1 GB for 7 days on Free; on Intro and Growth, extra storage costs **$8/GB** with up to six months of history. PubNub also offers transaction-based pricing by agreement.

## The same user count on each platform

Monthly bill in US dollars for **mobile push to N monthly active users** (one notification run per subscriber a month for Novu). "—" means the count is outside the published tier or needs a quote. This is our arithmetic from the published rates; it is not a quote.

| MAU | FCM | OneSignal Growth | Pusher Beams (devices) | Ably Pro | PubNub Growth | Novu |
| --- | --- | --- | --- | --- | --- | --- |
| **1,000** | **$0** | $31 (or free under 1,000) | Free (Sandbox) | **$29** | $98 | Free (10,000 runs free) |
| **10,000** | **$0** | **$139** | **$29** | $479 | $1,448 | Free (10,000 runs free) |
| **50,000** | **$0** | **$619** | **$99** | $2,479 | $7,448 | **$54** |
| **100,000** | **$0** | **$1,219** | **$199** (Business, 115,000) | $4,979 | $14,948 | **$114** |

How the columns are built: OneSignal = $19 + $0.012 × MAU. Pusher Beams = the plan that covers the device count. Ably = $29 + $0.05 × (MAU − 1,000). PubNub = $98 + $0.15 × (MAU − 1,000). Novu = $30 + $1.20 per 1,000 runs above 30,000 (so at 50,000 runs: $30 + $24 = $54; at 100,000: $30 + $84 = $114). Ably and PubNub are general-purpose realtime platforms whose MAU price includes far more than push; if push is all you need, their per-MAU cost is the highest in the table.

## Choosing the meter that fits your app

| If your app… | The meter that usually wins | Why |
| --- | --- | --- |
| Is one app, one codebase, and you can build targeting yourself | **FCM ($0)** | No per-message or per-user fee; you pay in engineering time |
| Has under 1,000 monthly active mobile users | **OneSignal Free** | Free mobile push below 1,000 MAU; web push 10,000 per send; 10,000 emails |
| Has a large opted-in list but few monthly actives | **MAU-based** (OneSignal, Ably) | You pay for people who open the app, not devices that once opted in |
| Sends rarely and to a big list of devices | **Pusher Beams** | Fixed device tiers with unlimited sends — $29 covers 10,000 devices |
| Sends multi-channel workflows (push + email + in-app) per event | **Novu** | Workflow runs are cheap and subscribers are unlimited; you pay the email/SMS provider separately |
| Needs realtime messaging, presence and chat as well as push | **Ably or PubNub** | One MAU price covers Pub/Sub, presence, chat; push is included |
| Needs a web push widget on a website only | **OneSignal** | $0.004 per web push subscriber on Growth; 10,000 subscribers per send free |

Two practical warnings. First, **"unlimited notifications" is standard** — all six charge for audience or runs, not message volume, so a 100,000-send campaign and a 100-send campaign cost the same on most platforms. Second, **the meter definitions differ**: OneSignal counts a device as a MAU even if push is not enabled; Pusher Beams counts subscribed devices; Ably counts a person by `clientId`; Novu counts one run per subscriber per workflow; PubNub counts a user plus transactions. Compare the bill for your own numbers before switching.

## Related guides

Our other SaaS pricing guides: [SMS API pricing in December 2026](/blog/sms-api-pricing-december-2026-twilio-vonage-sinch-telnyx-aws-sns/), [transactional email pricing in December 2026](/blog/transactional-email-pricing-december-2026-postmark-resend-mailgun-sendgrid-amazon-ses/), [authentication pricing in December 2026](/blog/authentication-pricing-december-2026-clerk-auth0-supabase-firebase-mau/), [product analytics pricing in December 2026](/blog/product-analytics-pricing-december-2026-mixpanel-amplitude-posthog-heap/), [privacy-friendly web analytics pricing in December 2026](/blog/privacy-web-analytics-pricing-december-2026-plausible-fathom-umami-simple-analytics-posthog/), [feature flag pricing in December 2026](/blog/feature-flag-pricing-december-2026-launchdarkly-unleash-flagsmith-growthbook-configcat-statsig/), [error tracking and logging pricing in December 2026](/blog/error-tracking-logging-pricing-december-2026-sentry-rollbar-datadog-honeybadger-better-stack-new-relic/), [uptime, SSL and cron monitoring in December 2026](/blog/uptime-ssl-cron-monitoring-pricing-december-2026-uptimerobot-checkly-better-stack-healthchecks/) and [PaaS hosting pricing in December 2026](/blog/paas-hosting-pricing-december-2026-vercel-netlify-render-railway-fly-cloudflare/).

## Sources

- OneSignal, [Pricing](https://onesignal.com/pricing) — Free $0 with mobile push/in-app for organisations up to 1,000 MAU, web push 10,000 subscribers per send, email 10,000 sends/month; Growth from $19/mo with $0.012 per MAU, $0.004 per web push subscriber, email 20,000 free then $1.50/1,000; Professional and Enterprise custom; checked 2026-12-25.
- OneSignal, [Usage & billing documentation](https://documentation.onesignal.com/docs/en/billing-faq) — 1,000 MAU free limit (new customers 1 September 2026, existing 1 October 2026), MAU definition, two devices = two MAU, 10-MAU billing increments, what stops at the limit; checked 2026-12-25.
- OneSignal, [What's changing on OneSignal's Free plan](https://onesignal.com/blog/whats-changing-on-onesignals-free-plan/) (1 September 2026) and [Understanding OneSignal's pricing](https://onesignal.com/blog/understanding-onesignals-pricing/) — 24 hours to upgrade, 75/90/100% notices; checked 2026-12-25.
- Firebase, [Pricing](https://firebase.google.com/pricing) and [Firebase pricing plans](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans) (updated 18 December 2026) — Cloud Messaging (FCM) listed as no-cost; Blaze plan for Cloud Functions; checked 2026-12-25.
- Firebase, [Cloud Messaging](https://firebase.google.com/products/cloud-messaging) — "There's no cost to using Cloud Messaging"; checked 2026-12-25.
- devage, [Is Firebase Cloud Messaging (FCM) free? FCM vs OneSignal in 2026](https://www.devage.dev/guides/is-firebase-cloud-messaging-free-fcm-vs-onesignal) (17 December 2026) — FCM quota table (600,000 messages/min per project, 240/min and 5,000/hour per device, 4,096 bytes, 500 devices per multicast) citing Google's FCM quotas page; checked 2026-12-25.
- Pusher, [Beams pricing](https://pusher.com/beams/pricing/) — Sandbox free 1,000; Startup $29 10,000; Pro $99 50,000; Business $199 115,000; Premium $399 250,000; checked 2026-12-25.
- Ably, [Pricing](https://ably.com/pricing), [Free package](https://ably.com/docs/platform/pricing/free) and [Limits](https://ably.com/docs/platform/pricing/limits) — Free 500 MAU, 6M messages; Pro $29 and Business $349 for 1K MAU; $0.05 per MAU over; push included; checked 2026-12-25.
- Novu, [Pricing](https://www.novu.co/pricing/) and [Billing documentation](https://docs.novu.co/platform/account/billing) — Free 10K runs, Pro $30 for 30K runs, Team $250 for 250K, $1.20 per 1,000 extra runs, subscribers unlimited, run definition; checked 2026-12-25.
- PubNub, [Pricing](https://www.pubnub.com/pricing/) and [Plan comparison](https://www.pubnub.com/docs/pricing/quotas) (10 December 2026) — Free 200 MAU/1M transactions, Intro $25 for 500 MAU, Growth $98 for 1,000 MAU, $0.15 per MAU over, 3,000 transactions per MAU, $8/GB storage; checked 2026-12-25.
