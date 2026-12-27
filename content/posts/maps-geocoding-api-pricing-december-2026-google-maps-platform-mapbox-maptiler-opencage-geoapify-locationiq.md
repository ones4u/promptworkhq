---
title: "Maps and geocoding API pricing in December 2026: Google Maps Platform Dynamic Maps $7 per 1,000 after 10,000 free, Mapbox 50,000 map loads and 100,000 temporary geocodes free, MapTiler Flex $30, OpenCage from $50, Geoapify from $59, LocationIQ from $45"
description: "Google Maps Platform charges $7 per 1,000 Dynamic Maps loads beyond 10,000 a month (falling to $5.60, $4.20, $2.10 and $0.53 in the higher bands) and $5 per 1,000 Geocoding requests beyond 10,000, with subscriptions at $100 for 50,000 calls, $275 for 100,000 and $1,200 for 250,000. Mapbox gives 50,000 map loads, 100,000 temporary geocodes and 50,000 Static Images a month free; permanent geocoding has no free tier and costs $5 per 1,000. MapTiler Flex is $30 a month for 25,000 map sessions and 500,000 API requests; OpenCage runs from $50 for 10,000 requests a day; Geoapify from $59 for 10,000 credits a day; LocationIQ from $45 (maps only) or $100 for all APIs. What 100,000, 500,000 and 1 million geocodes or map loads a month cost on each, what counts as a unit, and the differences between the official pages — checked 28 December 2026."
slug: maps-geocoding-api-pricing-december-2026-google-maps-platform-mapbox-maptiler-opencage-geoapify-locationiq
date: 2026-12-28
tags: maps API, geocoding API, Google Maps Platform, Mapbox, MapTiler, OpenCage, Geoapify, LocationIQ, SaaS pricing, December 2026
---

**A map on a page and an address lookup look like the same purchase, but the six main providers sell them in four different units.** **Google Maps Platform** bills per SKU in volume tiers with a free monthly cap for each SKU: **Dynamic Maps** (map loads) costs **$7.00 per 1,000** after 10,000 free a month, **Geocoding** **$5.00 per 1,000** after 10,000 free, and **Autocomplete** **$2.83 per 1,000** after 10,000 free. **Mapbox** gives **50,000 map loads**, **50,000 Static Images** and **100,000 temporary geocoding requests** a month free, then charges **$5.00**, **$1.00** and **$0.75 per 1,000**; **permanent** geocoding has no free tier and costs **$5.00 per 1,000**. **MapTiler** charges **$30 a month** on Flex for **25,000 map sessions** and **500,000 API requests**. **OpenCage** (geocoding only) starts at **$50 a month** for 10,000 requests a day, **Geoapify** at **$59** for 10,000 credits a day, and **LocationIQ** at **$45** for maps only or **$100** for all APIs.

For a small SaaS the difference is not marginal. Geocoding **1 million addresses a month** costs **$3,550 on Google**, **$600 on Mapbox's temporary geocoding**, **$500 on OpenCage**, **$200 on LocationIQ**, **$179 on Geoapify** and **$105 on MapTiler's API-request pool**. Displaying **1 million map loads a month** costs **$4,970 on Google Dynamic Maps**, **$3,050 on Mapbox GL JS** and **$2,467.50 on MapTiler sessions**. The catches are what each provider counts and whether you may store the result.

Everything below was checked on **28 December 2026** against the providers' own pricing pages: Google Maps Platform's core services pricing list (last updated 16 December 2026), subscriptions page, pricing categories and Places API billing page (18 December 2026), mapbox.com/pricing, maptiler.com/cloud/pricing, opencagedata.com/pricing, geoapify.com/pricing and locationiq.com/pricing. All totals at 100,000 to 1 million units are our arithmetic on the published rates; they are not quotes.

## The six providers at a glance

| Provider | Billing unit | Free each month | First paid price | Notable limit |
| --- | --- | --- | --- | --- |
| **Google Maps Platform** | Per SKU per 1,000 calls, tiered by monthly volume | **10,000 per Essentials SKU, 5,000 per Pro SKU, 1,000 per Enterprise SKU** | **Dynamic Maps $7.00/1,000; Geocoding $5.00/1,000; Static Maps $2.00/1,000** | Field mask decides the SKU (and the price) |
| **Mapbox** | Per product, per 1,000 (or per 1,000 MAU for mobile SDKs) | **50,000 map loads, 50,000 static images, 100,000 temporary geocodes, 100,000 directions/matrix, 25,000 mobile MAU** | **Map loads $5.00/1,000; static images $1.00/1,000; temporary geocoding $0.75/1,000; permanent geocoding $5.00/1,000** | Temporary geocoding cannot be stored or cached |
| **MapTiler** | Sessions (SDK map loads) and API requests | **5,000 sessions, 1,000 search sessions, 100,000 API requests** (non-commercial/testing) | **Flex $30/mo**: 25,000 sessions + 500,000 API requests | Free plan is not for commercial use; prices exclude VAT |
| **OpenCage** | Requests, on a daily quota | **2,500 requests/day** (trial, testing only) | **X-Small $50/mo**: 10,000 requests/day | Geocoding only (OpenStreetMap); prices include VAT |
| **Geoapify** | Credits, on a daily quota (1 credit = 1 simple request) | **3,000 credits/day** (commercial use allowed with attribution) | **API 10 $59/mo**: 10,000 credits/day | Daily quotas are soft limits; prices exclude taxes |
| **LocationIQ** | Requests / map views, on a daily quota (or monthly on larger plans) | **5,000 requests/day** (limited commercial use, attribution link) | **Maps Lite $45/mo** (maps only) or **Developer $100/mo** (all APIs) | Maps Lite has no geocoding API |

## Google Maps Platform: per-SKU tiers and the field-mask trap

Google's global price list is published per SKU. Under pay-as-you-go each SKU has its own monthly free cap — **10,000 events for Essentials, 5,000 for Pro and 1,000 for Enterprise** — and then volume bands. Prices are per 1,000 events, in USD.

| SKU | Category | Free/month | Up to 100,000 | 100,001–500,000 | 500,001–1M | 1M–5M | 5M+ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Dynamic Maps** (map loads) | Essentials | 10,000 | **$7.00** | $5.60 | $4.20 | $2.10 | $0.53 |
| Static Maps | Essentials | 10,000 | **$2.00** | $1.60 | $1.20 | $0.60 | $0.15 |
| **Geocoding** | Essentials | 10,000 | **$5.00** | $4.00 | $3.00 | $1.50 | $0.38 |
| Autocomplete Requests | Essentials | 10,000 | **$2.83** | $2.27 | $1.70 | $0.85 | $0.21 |
| Place Details Essentials | Essentials | 10,000 | **$5.00** | $4.00 | $3.00 | $1.50 | $0.38 |
| Place Details Pro | Pro | 5,000 | **$17.00** | $13.60 | $10.20 | $5.10 | $1.28 |
| Text Search Pro | Pro | 5,000 | **$32.00** | $25.60 | $19.20 | $9.60 | $2.40 |
| Nearby Search Pro | Pro | 5,000 | **$32.00** | $25.60 | $19.20 | $9.60 | $2.40 |
| Address Validation Pro | Pro | 5,000 | **$17.00** | $13.60 | $10.20 | $5.10 | $1.28 |

- **Bands apply to the month's volume per SKU**, and Google aggregates usage across all projects linked to the same billing account to pick the tier.
- **The field mask chooses the SKU.** For Place Details, Nearby Search and Text Search (New), Google bills "at the highest SKU applicable to any field in your field mask": adding a Pro field such as `places.location` or `displayName` moves the whole request to the Pro rate and lowers its free cap from 10,000 to 5,000. A wildcard (`*`) field mask triggers the highest Enterprise + Atmosphere SKU ($40 per 1,000 for Text Search Enterprise + Atmosphere, 1,000 free).
- **Google's own worked example:** 200,000 Autocomplete requests in a month = first 10,000 free, next 90,000 × $2.83/1,000 = $254.70, next 100,000 × $2.27/1,000 = $227.00 → **$481.70**.

### Google Maps Platform subscriptions

Google also sells three fixed-fee subscription plans with one combined call limit across the included SKUs:

| Plan | Price | Combined calls/month | Included SKUs |
| --- | --- | --- | --- |
| **Starter** | **$100/mo** | **50,000** | 2: Dynamic Maps, Geocoding |
| **Essentials** | **$275/mo** | **100,000** | 20 SKUs (adds Embed, Maps SDK, Static Maps, Autocomplete, Geolocation, Places Details Essentials, Routes Essentials, Weather Essentials, and more) |
| **Pro** | **$1,200/mo** | **250,000** | 37 SKUs (adds Dynamic Street View, Elevation, Routes Pro, Nearby/Text Search Pro, Place Details Pro, Address Validation Pro, Pollen, Weather Pro) |

- **Free caps do not apply to the subscribed SKUs.** While a subscription is active, the standard monthly pay-as-you-go free caps "don't apply to SKUs included in your active subscription plan"; calls over the combined limit are billed at standard pay-as-you-go rates.
- **One subscription per Cloud Billing account**, and it accrues incrementally each day until cancelled.
- **Break-even against pay-as-you-go on Dynamic Maps alone:** 50,000 map loads cost $280 pay-as-you-go (10,000 free + 40,000 × $7) against **$100 on Starter**; 100,000 cost $630 against **$275 on Essentials**; 250,000 cost $1,470 against **$1,200 on Pro**. A mixed workload can shift those break-evens because Starter only includes two SKUs.

## Mapbox: 50,000 map loads and 100,000 temporary geocodes free

Mapbox prices each product separately, each with its own free allowance and volume bands. The rates below are per 1,000.

| Product | Billed by | Free/month | First band | Next bands |
| --- | --- | --- | --- | --- |
| **Mapbox GL JS** (web maps) | Map loads | **50,000** | **$5.00** (50,001–100,000) | $4.00 to 200,000; $3.00 to 1M; $2.50 to 5M; 5M+ contact sales |
| Static Images API | Requests | **50,000** | **$1.00** (50,001–500,000) | $0.80 to 1M; $0.60 to 5M; 5M+ contact sales |
| **Temporary Geocoding API** | Requests | **100,000** | **$0.75** (100,001–500,000) | $0.60 to 1M; $0.45 to 5M; 5M+ contact sales |
| **Permanent Geocoding API** | Requests | **None** | **$5.00** (1–500,000) | $4.00 to 1M; 1M+ contact sales |
| Directions, Map Matching, Optimization, Matrix | Requests / elements | **100,000** | **$2.00** (100,001–500,000) | $1.60 to 1M; $1.20 to 5M; 5M+ contact sales |
| Maps SDKs for Mobile | Monthly active users | **25,000** | **$4.00 per 1,000 MAU** (25,001–125,000) | $3.20 to 250,000; $2.40 to 1.25M; 1.25M+ contact sales |

- **Temporary vs permanent geocoding is the line that decides real bills.** Temporary geocoding (the default, with 100,000 free requests) is for looking an address up and showing it: the results "cannot be stored or cached". If you save coordinates to a database you need `permanent=true`, which has **no free tier**, costs **$5.00 per 1,000** up to 500,000, allows storage and supports batch requests.
- **A map load is a `Map` object created in GL JS**, and it includes all the vector and raster tile requests for that map. A single-page app that creates a new map on every route change pays for each one.
- **Mapbox's own worked example:** 1,000,000 temporary geocoding requests = 100,000 free + 400,000 × $0.75/1,000 ($300) + 500,000 × $0.60/1,000 ($300) = **$600**.

## MapTiler: $30 a month for 25,000 map sessions and 500,000 API requests

MapTiler measures map usage in **sessions** (a page or app load that initialises a map) and everything else in **API requests**.

| | Free | Flex | Custom |
| --- | --- | --- | --- |
| Price | **$0** | **$30/month** (USD, excl. VAT) | Prepaid volume contract |
| Map sessions / month | 5,000 | **25,000** | Custom |
| Search sessions / month | 1,000 | 3,000 | Custom |
| 3D sessions / month | 2,000 | 10,000 | Custom |
| API requests / month | 100,000 | **500,000** | Custom |
| Storage | 5 GB (1 file) | 10 GB | Custom |
| Team seats | — | 3 | SSO, 99.9% SLA |
| Commercial use | Not included on Free | Included | Included |

Extra usage on Flex: **sessions $2.50 per 1,000**; search sessions $2.50 per 1,000; 3D sessions $6.00 per 1,000; **API requests $0.15 per 1,000**; data processing $5.00 per 500 datasets; 3D data processing $9.00 per 100M points.

- **What a session covers:** a session starts when a map initialises and resets when the browser tab is reloaded, after 6 continuous hours, or at 10,000 requests. Panning and zooming inside a session are not billed separately.
- **What counts as a request:** vector tile 1; rendered raster 512px tile **4**; rendered raster 256px tile 1; static map API image **15**; geocoding 1; routing **8**; export 50. A vector map view typically generates about 4 requests; a 256px raster map view 10–16.
- **Read the fine print on the free plan:** the page calls Free suitable for "testing, PoC, prototyping, personal, or non-commercial use", and the comparison table leaves commercial use unticked for Free.

## OpenCage: geocoding only, from $50 a month

OpenCage is an OpenStreetMap-based geocoding and geosearch API with no map tiles. Its plans are daily request quotas billed monthly, prices inclusive of VAT.

| Plan | Price/month | Requests/day | Stated cost per 1,000 | Rate limit |
| --- | --- | --- | --- | --- |
| Free trial | $0 | **2,500** | — | 1 request/sec; files up to 100 rows; testing only |
| **X-Small** | **$50** | **10,000** | ≈ **$0.16** | 15 requests/sec |
| **Small** | **$125** | **30,000** | ≈ **$0.14** | 20 requests/sec |
| **Medium** | **$500** | **125,000** | ≈ **$0.13** | 25 requests/sec; SSO |
| **Large** | **$1,000** | **300,000** | ≈ **$0.11** | 40 requests/sec; SSO |
| Enterprise | From **$2,000** | Custom | — | Custom limits, SLA |

- **Soft limits:** billing is based on your daily average over the month, not a hard daily cut-off. "No surge pricing": a short spike does not trigger an overage charge; if every day is over the average, OpenCage asks you to move tier next month.
- **Daily quota to monthly volume (our arithmetic):** the X-Small 10,000/day works out at about **300,000 requests** in a 30-day month; Small about **900,000**; Medium about **3.75 million**; Large about **9 million**.

## Geoapify: daily credits, from $59

Geoapify uses a single credit that covers geocoding, places, routing and tiles. One credit is one simple request such as geocoding, places or routing; map tiles count differently (the FAQ notes tile rate limits can be multiplied by four).

| Plan | Price/month | Credits/day | Approximate monthly capacity (×30, our arithmetic) |
| --- | --- | --- | --- |
| **Free** | $0 | **3,000** | ≈ 90,000 |
| **API 10** | **$59** | 10,000 | ≈ 300,000 |
| **API 25** | **$109** | 25,000 | ≈ 750,000 |
| **API 50** | **$179** | 50,000 | ≈ 1,500,000 |
| **API 100** | **$299** | 100,000 | ≈ 3,000,000 |
| **API 250** | **$609** | 250,000 | ≈ 7,500,000 |
| Custom | From **$860** | Unmetered | Dedicated endpoint/server options |

- **Commercial use on Free is allowed**, as long as you keep the credit quota, rate limits, API feature limits and the required Geoapify attribution ("Powered by Geoapify").
- **Limits are soft**; paid plans include a 99.5% availability SLA (10% discount below 99.5%, 50% below 99%).
- **Batch requests** "can decrease costs by up to 50%". Prices exclude VAT/sales tax.

## LocationIQ: from $45 (maps) or $100 (all APIs)

LocationIQ sells request credits: one credit is one map view or one call to any API, and unsuccessful requests are not charged.

| Plan | Price/month | Included | Rate limit | Notes |
| --- | --- | --- | --- | --- |
| **Free** | $0 | **5,000 requests/day** | 2 req/sec | Limited commercial use with "Search by LocationIQ.com" link |
| **Maps Lite** | **$45** | 10,000 map views/day | 15 req/sec | Map APIs only — no geocoding |
| **Developer** | **$100** | 25,000 requests/day | 20 req/sec | All APIs; soft daily limits (+100%) |
| **Startup** | **$200** | 60,000 requests/day | 22 req/sec | Priority support; no map limits |
| **Growth Plus** | **$500** | 7,500,000 requests/month | 30 req/sec | No daily limits |
| **Business Plus** | **$950** | 30,000,000 requests/month | 40 req/sec | Dedicated AWS endpoints |
| Enterprise | Custom | Up to 10 billion/day | Custom | Dedicated servers, SLAs |

Annual billing gives two months free: **Maps Lite $450/yr, Developer $990/yr, Startup $2,000/yr, Growth Plus $5,000/yr, Business Plus $9,500/yr**. Daily-quota plans at 30 days give about **150,000** requests a month on Free, **750,000** on Developer and **1.8 million** on Startup.

## What 100,000, 500,000 and 1 million geocodes cost

Assumptions: one geocode = one request, no other SKUs. Google uses pay-as-you-go. Mapbox shows temporary (not storable) and permanent separately. MapTiler is shown both ways — geocoding billed as **API requests** (REST calls on Flex's 500,000 pool) and as **search sessions** (SDK search box, 3,000 included on Flex, then $2.50 per 1,000). OpenCage, Geoapify and LocationIQ use the cheapest plan whose quota covers a 30-day month.

| Provider | 100,000 / month | 500,000 / month | 1,000,000 / month |
| --- | --- | --- | --- |
| **Google Geocoding** | **$450.00** | **$2,050.00** | **$3,550.00** |
| **Mapbox Temporary Geocoding** | **$0** (inside 100,000 free) | **$300.00** | **$600.00** |
| **Mapbox Permanent Geocoding** | **$500.00** | **$2,500.00** | **$4,500.00** |
| **MapTiler Flex — API requests** | **$30.00** | **$30.00** | **$105.00** |
| **MapTiler Flex — search sessions** | **$272.50** | **$1,272.50** | **$2,522.50** |
| **OpenCage** | **$50.00** (X-Small) | **$125.00** (Small) | **$500.00** (Medium) |
| **Geoapify** | **$59.00** (API 10) | **$109.00** (API 25) | **$179.00** (API 50) |
| **LocationIQ** | **$100.00** (Developer) | **$100.00** (Developer) | **$200.00** (Startup) |

How each figure is built:

- **Google:** 100,000 = 10,000 free + 90,000 × $5.00/1,000 = $450. 500,000 adds 400,000 × $4.00/1,000 = $1,600 → $2,050. 1,000,000 adds 500,000 × $3.00/1,000 = $1,500 → $3,550.
- **Mapbox temporary:** 500,000 = 400,000 × $0.75/1,000 = $300; 1,000,000 = $300 + 500,000 × $0.60/1,000 = $300 → $600 (matches Mapbox's own example).
- **Mapbox permanent:** 500,000 × $5.00/1,000 = $2,500; 1,000,000 = $2,500 + 500,000 × $4.00/1,000 = $2,000 → $4,500.
- **MapTiler API requests:** Flex $30 includes 500,000 requests; 1,000,000 = $30 + 500,000 × $0.15/1,000 = $75 → $105.
- **MapTiler search sessions:** $30 + (100,000 − 3,000) × $2.50/1,000 = $272.50; at 1M: $30 + 997,000 × $2.50/1,000 = $2,522.50.

## What 100,000, 500,000 and 1 million map loads cost

| Provider | 100,000 map loads / month | 500,000 / month | 1,000,000 / month |
| --- | --- | --- | --- |
| **Google Dynamic Maps** | **$630.00** | **$2,870.00** | **$4,970.00** |
| **Mapbox GL JS** | **$250.00** | **$1,550.00** | **$3,050.00** |
| **MapTiler Flex (sessions)** | **$217.50** | **$1,217.50** | **$2,467.50** |

- **Google:** 100,000 = 10,000 free + 90,000 × $7.00 = $630; 500,000 = $630 + 400,000 × $5.60 = $2,240 → $2,870; 1,000,000 = $2,870 + 500,000 × $4.20 = $2,100 → $4,970.
- **Mapbox:** 100,000 = 50,000 × $5.00 = $250; 500,000 = $250 + 100,000 × $4.00 ($400) + 300,000 × $3.00 ($900) = $1,550; 1,000,000 = $250 + $400 + 800,000 × $3.00 ($2,400) = $3,050.
- **MapTiler:** $30 + 75,000 × $2.50/1,000 = $217.50; 500,000: $30 + 475,000 × $2.50/1,000 = $1,217.50; 1,000,000: $30 + 975,000 × $2.50/1,000 = $2,467.50.

## Choosing between them

- **Cheapest geocoding at scale (if you can store the data):** MapTiler's API-request pool ($30 for 500,000 requests on Flex, $0.15 per 1,000 after) and Geoapify ($59 for 10,000 credits a day) are far below Google's $5.00-per-1,000 first band. Both are OpenStreetMap-based and carry attribution conditions.
- **Cheapest if you must geocode on demand and never store:** Mapbox's temporary geocoding has the largest free allowance (100,000 a month) and costs $600 at 1 million against Google's $3,550.
- **If you need rich place data (ratings, hours, photos):** Google Places is the one that has it, and the Pro and Enterprise SKUs are priced accordingly — $17 per 1,000 for Place Details Pro, $32 per 1,000 for Text Search Pro, $40 for Text Search Enterprise + Atmosphere.
- **If a map is the product:** MapTiler's session model (25,000 sessions for $30, then $2.50 per 1,000) is the simplest to forecast from page views; Mapbox GL JS has a bigger free tier (50,000 loads) and Google Dynamic Maps costs the most above 100,000 loads.
- **If the budget is tiny:** OpenCage X-Small ($50 for 10,000 requests a day) and Geoapify Free (3,000 credits a day, commercial use with attribution) cover a small app for nothing or near it; LocationIQ's free 5,000 requests a day requires an attribution link.
- **Watch the unit before you model:** a Google "map load" is one Dynamic Maps call; a MapTiler session can include thousands of tile requests; a Google geocode with a rich field mask may bill at a higher SKU; Mapbox permanent geocoding is not the same product as the 100,000 free temporary geocodes.

## Discrepancies and fine print on the official pages

- **Google's free "cap" is per SKU, not a $200 credit.** The current pricing page lists free usage caps per SKU (10,000 Essentials, 5,000 Pro, 1,000 Enterprise; 100,000 for Map Tiles API SKUs) and says each SKU you call receives its own monthly cap. Older guides referring to a single $200 monthly Google Maps credit do not match the December 2026 price list.
- **Google's Subscription vs pay-as-you-go free caps:** the subscriptions page says standard pay-as-you-go free caps "don't apply to SKUs included in your active subscription plan". So if you subscribe to Starter ($100 for 50,000 calls), your first 50,000 Dynamic Maps/Geocoding calls are inside the subscription, not on top of the 10,000 free cap.
- **Google's Places Pro and Enterprise rates** are per SKU and depend on the fields requested; the same Place Details call can cost $5.00 (Essentials) or $17.00 (Pro) per 1,000 depending on the field mask. Always set an explicit field mask.
- **Mapbox's "100,000 free geocoding" is temporary only.** Permanent geocoding has no free tier and is the product you need if you store addresses; third-party comparisons that quote a single "geocoding" price often blur the two.
- **MapTiler's free plan is not for commercial use**, even though the top of the page describes it as free to start with. The comparison table ticks commercial use for Flex only, and the extra-usage rates say "prices do not include VAT".
- **OpenCage's stated "≈ $0.16 per 1,000" on X-Small** is their rounding: $50 ÷ (10,000 × 30) = $0.1667 at a 30-day month. The daily quotas are soft limits based on the monthly daily average, and prices include VAT.
- **Geoapify's "per day" credits:** the plans quote credits per day, not per month; the monthly capacity column in this article is our ×30 arithmetic. Prices exclude taxes, and the Free plan allows commercial use with attribution.
- **LocationIQ's $45 Maps Lite plan does not include the geocoding API** — only map APIs. For geocoding, the cheapest tier is Developer at $100 a month (25,000 requests/day).
- **Daily quotas are not monthly guarantees:** OpenCage, Geoapify and LocationIQ express most tiers as requests/credits per day; a month with 31 days gives slightly more capacity, and their soft-limit policies differ.

## Sources

- Google for Developers, [Google Maps Platform core services pricing list](https://developers.google.com/maps/billing-and-pricing/pricing) (last updated 16 December 2026) — per-SKU prices and volume bands for Maps, Places API (New), Geocoding, Autocomplete, and the official 200,000-request Autocomplete example; checked 2026-12-28.
- Google for Developers, [Pricing categories](https://developers.google.com/maps/billing-and-pricing/pricing-categories) (16 December 2026) — Essentials 10,000, Pro 5,000, Enterprise 1,000 free caps per SKU per month; checked 2026-12-28.
- Google for Developers, [Places API usage and billing](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing) (18 December 2026) — field-mask billing at the highest SKU, wildcard `*` triggers Enterprise + Atmosphere; checked 2026-12-28.
- Google for Developers, [Google Maps Platform Subscriptions](https://developers.google.com/maps/billing-and-pricing/subscriptions) (16 December 2026) — Starter $100 / 50,000 calls, Essentials $275 / 100,000, Pro $1,200 / 250,000, included SKUs, free-cap interaction; checked 2026-12-28.
- Mapbox, [Pricing](https://www.mapbox.com/pricing) — GL JS map loads, Static Images, Temporary and Permanent Geocoding, Directions/Matrix, Mobile SDK pricing bands and the 1,000,000-request geocoding example; checked 2026-12-28.
- MapTiler, [Pricing](https://www.maptiler.com/cloud/pricing/) — Free and Flex $30 plans, included sessions and API requests, extra-usage rates, commercial-use row, VAT note; [Map usage: sessions vs requests](https://docs.maptiler.com/guides/account/sessions-vs-requests/) — request counts for tiles, static maps, geocoding, routing, export; checked 2026-12-28.
- OpenCage, [Pricing](https://opencagedata.com/pricing) — Free trial 2,500/day, X-Small to Large daily quotas and stated per-1,000 rates, Enterprise from $2,000, soft limits, VAT inclusive; checked 2026-12-28.
- Geoapify, [API Pricing](https://www.geoapify.com/pricing/) — Free 3,000 credits/day, API 10 to API 250 plans, Custom from $860, credit definition, commercial use on Free, attribution, 99.5% SLA, batch discount; checked 2026-12-28.
- LocationIQ, [Pricing](https://locationiq.com/pricing) — Free 5,000 requests/day, Maps Lite $45, Developer $100, Startup $200, Growth Plus $500, Business Plus $950, annual prices, request credit definition, maps-only restriction on Maps Lite; checked 2026-12-28.

## Related guides

More API pricing compared: [Weather API pricing December 2026](/blog/weather-api-pricing-december-2026-openweather-weatherapi-visual-crossing-open-meteo-tomorrow-io/), [Screenshot API pricing December 2026](/blog/screenshot-api-pricing-december-2026-screenshotone-urlbox-apiflash-screenshotapi-microlink-browserless/), [CDN pricing December 2026](/blog/cdn-pricing-december-2026-cloudflare-cloudfront-bunny-fastly-google-cloud-per-gb-flat-plans-1tb-10tb/), [Cloud storage pricing December 2026](/blog/cloud-storage-pricing-december-2026-google-one-icloud-onedrive-dropbox/), [AI search API pricing 2026](/blog/ai-search-api-pricing-exa-tavily-brave-serper-2026/), [Object storage pricing December 2026](/blog/object-storage-pricing-december-2026-cloudflare-r2-backblaze-b2-wasabi-aws-s3-digitalocean-spaces-storj/) and [Micro-SaaS running costs December 2026](/blog/micro-saas-running-costs-december-2026-three-stacks-zero-70-129-vercel-supabase-clerk-resend-posthog-uptimerobot/).
