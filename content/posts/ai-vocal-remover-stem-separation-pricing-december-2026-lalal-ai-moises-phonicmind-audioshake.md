---
title: "AI vocal remover and stem separation pricing in December 2026: LALAL.AI from $7.50 a month, Moises Premium $39.99 a year, PhonicMind $9.99–$29.99 a month, AudioShake from $20 — and the 30% holiday cut on LALAL.AI"
description: "AI stem separation is priced three ways: by fast-queue minutes (LALAL.AI Lite $7.50/mo billed annually or $9.99 monthly, Pro $15/mo annual or $19.99 monthly, with minutes charged as file length × number of stems), by subscription with fair use (Moises Premium $5.99/mo or $39.99/yr, Pro $29.99/mo), or per song (PhonicMind $6.99 single, Sing/Play/Studio $9.99–$29.99/mo; AudioShake Indie $20–$60/mo for 4–20 stems, API about $0.54–$1.80 a minute). LALAL.AI was running a 30% first-year holiday discount ($5.25 and $10.50 a month). Here are the plan tables, the cost per 3.5-minute song and the free options."
slug: ai-vocal-remover-stem-separation-pricing-december-2026-lalal-ai-moises-phonicmind-audioshake
date: 2026-12-24
tags: AI audio, vocal remover, stem separation, LALAL.AI, Moises, PhonicMind, AudioShake, Demucs, pricing, December 2026
---

**Removing a vocal or splitting a song into stems is now a commodity subscription, but the plans are not priced the same way.** LALAL.AI sells **fast-queue minutes** that are consumed as *file length × number of stems selected*. Moises sells a **practice app subscription** with unlimited fair-use separation from **$5.99 a month or $39.99 a year**. PhonicMind sells **depth of output** — from a $6.99 one-off Studio conversion to $29.99 a month for lossless stems. AudioShake sells **stems per month** for creators and an API priced per minute for developers.

For a typical 3.5-minute pop song split into vocals and instrumental (two stem types), LALAL.AI deducts **7 minutes** — 3.5 × 2 — from your fast-queue balance. That makes **LALAL.AI Lite at $7.50 a month billed annually ($90)** good for about **12 such songs a month on the fast queue**, with unlimited slower "relaxed queue" processing on top. Moises Premium at **$39.99 a year** has no monthly cap inside its fair-use limit. PhonicMind Play at **$18.99 a month** exports MP3 stems for songs up to 10 minutes. AudioShake's Indie Label tier at **$60 a month** gives 20 stems, or **$3.00 a stem**.

Everything below was checked on **24 December 2026**. LALAL.AI, PhonicMind and Moises figures come from their own pricing pages, upgrade pages or US App Store listing; Moises's web prices appear only after login, so its app-store prices are used and the difference is noted. AudioShake's pricing URL returned 404 on the check date, so its plan prices are from third-party readings of its pricing page made in October 2026 and its API rate from a November 2026 comparison. Dollar prices exclude tax unless stated.

## Quick comparison

| Tool | Entry paid plan | Billing model | Free tier | Top consumer plan | What makes it different |
| --- | --- | --- | --- | --- | --- |
| **LALAL.AI** | **Lite $7.50/mo** billed annually ($90); $9.99 monthly | Fast-queue minutes (file length × stems) + unlimited relaxed queue | Starter: 10 relaxed-queue minutes, previews only, no downloads | **Pro $15/mo** annual ($180); $19.99 monthly | Web, desktop, mobile, VST plug-in, API; local processing (Lyra) on Pro |
| **Moises** | **Premium $5.99/mo** or $39.99/yr | Subscription, unlimited fair use | 5 separations a month, up to 5 minutes per track | **Pro $29.99/mo** | Practice tools (chords, metronome, pitch/tempo), drum-part stems, 180-minute uploads on Pro |
| **PhonicMind** | **Sing $9.99/mo** or $99.90/yr | Per song depth (playback only → MP3 → FLAC) | Free preview of about 30 seconds | **Studio $29.99/mo** or $299.90/yr; $6.99 single song | Up to 16 stem classes; interactive player with lyrics and chords |
| **AudioShake** | **Indie Starter $20/mo** (4 stems/month as MP3; $216/yr) | Stems per month, or API per minute | 200 credits, MP3, files up to 10 minutes | Indie Label / Pro $60/mo (20 stems) | Dialogue / music / effects splits for video, multi-speaker, API and SDK |
| **Demucs (HTDemucs v4)** | Free | — | — | — | Open-source four-stem model, MIT code, non-commercial weights |
| **BandIt-v2** | Free | — | — | — | Open-source dialogue/music/effects separator, Apache-2.0 code, CC-BY-SA-4.0 weights |

## LALAL.AI: minutes-based, with a 30% holiday discount

LALAL.AI's pricing page shows annual billing by default. On 24 December 2026 it listed:

| Plan | Annual billing (per month) | Annual total | Fast-queue minutes | Relaxed queue | Upload limit | Extras |
| --- | --- | --- | --- | --- | --- | --- |
| **Starter** | **$0** | $0 | — | 10 minutes, previews only | 200 MB | No downloads |
| **Lite** | **$7.50/mo** | **$90** | **90 min/month** | Unlimited (files up to 20 min) | 2 GB | Downloads, batch processing, 1 voice pack slot |
| **Pro** | **$15/mo** | **$180** | **250 min/month** | Unlimited (files up to 20 min) | 2 GB | Everything in Lite plus VST plug-in, local processing with Lyra, API access, 3 voice pack slots |

- **Monthly prices** are $9.99 for Lite and $19.99 for Pro (annual saves about 25%).
- **Holiday promotion.** LALAL.AI's upgrade page ("Jingle All the Stems") was offering **30% off the first year**: Lite **$5.25/month billed $63 annually** and Pro **$10.50/month billed $126 annually**, renewing at the standard rate after the first year.
- **Top-ups.** Extra fast minutes come in one-off packs of **750, 3,000 and 5,000 minutes**, which do not expire and can be bought with or without a subscription (ByTask's October 2026 reading listed $50, $190 and $300).
- **How minutes are spent.** LALAL.AI's FAQ: for Vocal Remover and Stem Splitter, minutes deducted = **file duration × number of stem types selected**. So a 3.5-minute song:
  - Vocal Remover (vocal + instrumental, 2 types) = **7 minutes**.
  - Stem Splitter with 4 stems = **14 minutes**; 6 stems = **21 minutes**.
  - Files longer than 20 minutes can only be processed in the fast queue.
- **Queues.** Processing starts in the fast queue each month until the monthly allowance is used, then switches automatically to the relaxed queue. Both give the same quality; the relaxed queue just waits for server capacity. Unused fast minutes do not roll over.
- **After cancelling**, access and remaining minutes last until the end of the billing period; then fast minutes expire and the account reverts to Starter. Subscriptions are non-refundable. Voice pack slots and the voices in them are kept for at least 60 days after cancellation (llms.txt, updated 14 July 2026).
- **What it is good at.** A web tool with a large choice of stem types (up to 10 stem types in the Stem Splitter), voice changer, voice cloner, batch processing, a VST plug-in for DAWs and API access on Pro.

## Moises: the practice app with unlimited fair-use separation

Moises prices through the app stores; the US App Store listing was the readable price list on the check date, and independent checks say the web checkout shows prices only after login.

| Plan | Price (US App Store) | Separation limits | Features |
| --- | --- | --- | --- |
| Free | $0 | **5 separations a month**, up to 5 minutes per track; 2 or 4 preset stems | Chords preview, metronome, pitch/BPM tools, setlists, ads |
| **Premium** | **$5.99/month** or **$39.99/year** ($3.33/month) | Unlimited fair-use separations; up to 5 instruments; 20 minutes per file | Full practice tools, lyrics, ad-free, watermark-free exports |
| **Pro** | **$29.99/month** | Up to 180-minute uploads; Hi-Fi models | Drum-part stems (kick, snare, cymbals), multimedia stems, WAV export, VST plug-in, Voice Studio, AI Studio |

- **Annual Premium ($39.99) is 44% cheaper than paying $5.99 monthly** for a year ($71.88).
- **Web prices differ.** Fullspectra (7 December 2026) notes web prices appear only after login; one third-party summary put the web Premium checkout near $3.99/month. Treat the App Store figures as the confirmed ones and check the web price after logging in.
- **Pro jumped to $29.99.** Older reviews list Pro near $10 a month; the US App Store listed $29.99 on 27 November 2026. Check the in-app price before upgrading.
- **Best for** musicians practising with a track: muting parts, slowing down without changing pitch, chord detection and a metronome wrapped around the stem separation. Not built for bulk stem export.

## PhonicMind: pay for output depth, not minutes

PhonicMind V.2.0's pricing page on 24 December 2026 lists three subscriptions, annual prices and a one-off conversion:

| Plan | Monthly | Annual | Max song length | Queue speed | Output |
| --- | --- | --- | --- | --- | --- |
| **Sing** | **$9.99/mo** | $99.90/yr | 5 minutes | 1 song / 30 minutes | Lead vocals, backing vocals, instrumental; lyrics; 192 kbps MP3 playback in player; **no downloads** |
| **Play** | **$18.99/mo** | $189.90/yr | 10 minutes | 1 song / 10 minutes | Up to 8 recognised stems out of 16 classes, chords, metronome; 256 kbps; **MP3 exports** of any mix or soloed stem |
| **Studio** | **$29.99/mo** | $299.90/yr | 20 minutes | 1 song / 1 minute | Everything in Play; 320 kbps; **Mix.flac + Stems.flac.zip**; fastest queue |
| **Single Studio Conversion** | **$6.99 one-off** | — | one song | Studio-grade | Full Studio-grade output, lossless export ready |

- **Free preview.** PhonicMind processes a short sample (typically around 30 seconds) from the middle of a song so you can hear the separation before paying.
- **Annual billing saves about 17%** ($99.90 vs $119.88; $189.90 vs $227.88; $299.90 vs $359.88).
- **Sing has no downloads** — it is a karaoke-style player only. If you need files, the entry point is Play ($18.99) or the $6.99 single conversion.
- **Best for** one-off jobs: the $6.99 single Studio conversion is the cheapest paid route in this guide for a single song with FLAC stems.

## AudioShake: stems per month for creators, credits per minute for developers

AudioShake's pricing page (audioshake.ai/pricing) returned 404 on 24 December 2026. The figures below are from PeepsTune's reading of the AudioShake pricing page on 15 October 2026 and CataleoSoftware's summary, which agree with each other.

| Plan | Price | Stems per month | Effective per stem | Output |
| --- | --- | --- | --- | --- |
| Free | $0 | 200 credits to start | — | MP3 export, files up to 10 minutes, stem separation and lyric editing |
| **Indie Starter** | **$20/month** ($216/yr) | **4 stems** | **$5.00** | MP3 at 44.1 kHz |
| Indie Starter with WAV | $39/month ($421/yr) | 4 stems | $9.75 | WAV (uncompressed PCM) |
| **Indie Standard** | **$39/month** ($421/yr) | **10 stems** | **$3.90** | MP3 |
| Indie Standard with WAV | $69/month ($745/yr) | 10 stems | $6.90 | WAV |
| **Indie Label / Pro** | **$60/month** ($648/yr) | **20 stems** | **$3.00** | MP3 |
| Indie Label / Pro with WAV | $99/month ($1,069/yr) | 20 stems | $4.95 | WAV |
| Enterprise | On request | custom | — | SSO, SLA, team workspaces |

- **API pricing** is charged by the minute: about **$0.54–$1.80 per minute** pay-as-you-go, with 1.5 credits per minute for each dialogue/music/effects stem and 10 credits per minute for music removal (Milliframe comparison, checked 29 November 2026). A native SDK is available through sales.
- **Music.ai (Moises's B2B arm)** is the cheaper developer option: **$0.05 per minute** for dialogue/music/effects separation pay-as-you-go, with a **$25/month Pro** tier that runs 10 jobs at once instead of 2.
- **Best for** video and podcast producers who need dialogue, music and effects split apart, multi-speaker separation or a batch API — not for a musician who wants one song a week.

## Cost per song: 3.5 minutes, vocals and instrumental (2 stems)

| Route | Monthly cost | Songs included | Cost per song | Notes |
| --- | --- | --- | --- | --- |
| **LALAL.AI Lite**, annual | $7.50 | 90 fast minutes = **12 songs** fast, unlimited relaxed after | **$0.58** (all fast minutes used) | Relaxed queue covers overflow |
| LALAL.AI Lite, holiday first year | $5.25 | 12 songs fast | **$0.41** | First year only, renews at $90/yr rate |
| **LALAL.AI Pro**, annual | $15.00 | 250 fast minutes = **35 songs** | **$0.42** | VST, local Lyra, API |
| LALAL.AI Pro, monthly | $19.99 | 35 songs | **$0.56** | No annual commitment |
| **Moises Premium**, annual | $3.33 | Unlimited fair use (20 min per file) | **≈$0.17** at 20 songs/month | Practice app, not batch export |
| Moises Pro | $29.99 | Unlimited — 180 min uploads, Hi-Fi models | ≈$0.75 at 40 songs/month | $29.99 monthly only |
| **PhonicMind Play** | $18.99 | No monthly cap stated; queue 1 song / 10 min | **$0.95** at 20 songs/month | MP3 exports, 10-minute songs |
| PhonicMind Studio | $29.99 | No monthly cap stated; queue 1 song / 1 min | $1.50 at 20 songs/month | FLAC stems |
| PhonicMind single | **$6.99 one-off** | 1 song | **$6.99** | Cheapest for a single job |
| **AudioShake Indie Label** | $60 | 20 stems | **$3.00** | MP3; WAV costs $99 |
| AudioShake API | pay-as-you-go | — | about **$0.54–$1.80/min** of audio | Developer route |
| Demucs / BandIt | $0 | unlimited (your hardware) | $0 | Open-source licences apply |

- The per-song figures are arithmetic on each plan's published limits, not quotes. LALAL.AI assumes two stem types per song; a four-stem split doubles its minutes.
- **If you process dozens of songs a month**, LALAL.AI's relaxed queue (unlimited on paid plans) means the fast-minute allowance is not a hard ceiling — it only sets how many get priority speed.
- **If you need one clean split occasionally**, the PhonicMind $6.99 single conversion avoids a subscription entirely.

## Free and open-source options

| Tool | What it does | Licence note |
| --- | --- | --- |
| **Demucs (HTDemucs v4)** | Four music stems (vocals, drums, bass, other) | Code MIT; weights trained on the non-commercial MUSDB18-HQ dataset; Milliframe notes the project is no longer maintained |
| **BandIt / BandIt-v2** | Dialogue, music and effects | Code Apache-2.0; v1 weights CC-BY-NC-4.0, v2 weights CC-BY-SA-4.0 |
| Desktop GUI wrappers (e.g. Ultimate Vocal Remover) | Run open-source models locally | Check each project's own licence before commercial use |

- Free models cost nothing but need a reasonably capable computer (a GPU helps) and some setup. For commercial release, the dataset licence behind the weights is the point to check — MUSDB18-HQ is non-commercial, so Demucs weights are not a clean licence for paid production work.

## Traps to check before you pay

| Trap | Where it bites |
| --- | --- |
| **Minutes multiplied by stems** | LALAL.AI deducts file length × stem types; a 4-stem split uses twice the minutes of a vocal remover |
| **Fast vs relaxed queue** | LALAL.AI's unlimited relaxed queue is slower; files over 20 minutes cannot use it |
| **No rollover** | LALAL.AI unused fast minutes expire each month |
| **Song-length caps** | Moises Premium 20 minutes; PhonicMind Sing 5 min, Play 10 min, Studio 20 min; LALAL.AI relaxed queue 20 min |
| **No downloads on the cheap tier** | PhonicMind Sing has no downloads; LALAL.AI Starter is previews only; Moises Free is limited |
| **Promo is first-year only** | LALAL.AI's 30% holiday price renews at $90 / $180 a year |
| **Prices behind login or in an app** | Moises web prices show after login and differ from App Store prices; vendors also localise prices by country |
| **Rights** | Separating a track does not grant a licence to the recording or the composition; for a commercial release you still need the rights holders' permission |

## Related guides

Our other AI and media pricing guides cover [AI music generation](/blog/ai-music-generation-cost-suno-elevenlabs-2026/), [AI voice and text-to-speech](/blog/ai-voice-tts-cost-2026-elevenlabs-openai-google-amazon/), [AI video generation](/blog/ai-video-generation-cost-veo-runway-kling-2026/), [AI caption and subtitle tools](/blog/ai-caption-subtitle-tools-pricing-submagic-captions-veed-capcut-2026/), [podcast tools](/blog/ai-podcast-tools-pricing-december-2026-riverside-podcastle-alitu-adobe-podcast-zencastr/) and [stock media subscriptions](/blog/stock-media-subscription-pricing-december-2026-adobe-stock-shutterstock-storyblocks-envato-elements-artlist/).

## Sources

- LALAL.AI, [Pricing](https://www.lalal.ai/pricing/) — Starter $0, 10 relaxed-queue minutes, previews only; Lite $7.50/mo billed annually $90, 90 fast minutes/month, unlimited relaxed, 2 GB, 1 voice pack slot; Pro $15/mo billed annually $180, 250 fast minutes, VST, local Lyra, API, 3 voice pack slots; minutes = file length × stem separation types; 20-minute relaxed-queue limit; no rollover; non-refundable; checked 24 December 2026.
- LALAL.AI, [Upgrade](https://www.lalal.ai/upgrade/) — holiday 30% off first-year prices: Lite $5.25/mo $63 billed annually, Pro $10.50/mo $126 billed annually, renews at standard rate; checked 24 December 2026.
- LALAL.AI, [llms.txt](https://www.lalal.ai/llms.txt) (last updated 14 July 2026) — subscription plus non-expiring top-ups of 750, 3,000 and 5,000 fast minutes; voice pack slots retained at least 60 days after cancellation; checked 24 December 2026.
- ByTask AI, [LALAL.AI vs Moises](https://bytaskai.com/compare/lalal-ai-vs-moises/) (sources checked 24 November 2026) — LALAL.AI monthly $9.99 Lite / $19.99 Pro; top-ups Master (750 min) $50, Premium (3,000 min) $190, Enterprise (5,000 min) $300; Moises free tier 5 tracks a month and app-store prices above web prices; checked 24 December 2026.
- Moises, [App Store listing](https://apps.apple.com/us/app/moises-the-musicians-app/id1515796612) as recorded by ToolGPA (checked 27 November 2026) and ReviewRamble (12 December 2026) — Premium $5.99/month or $39.99/year; Pro $29.99/month; free 5 separations a month; Premium unlimited fair use, up to 5 instruments, 20 minutes per file; Pro Hi-Fi models, drum parts, 180-minute uploads, WAV export, VST plug-in; checked 24 December 2026.
- Fullspectra, [Moises](https://fullspectra.org/tools/moises/) (curated 7 December 2026) — web prices shown only after login; App Store Premium $5.99/month or $39.99/year, Pro $29.99/month; checked 24 December 2026.
- PhonicMind, [Pricing](https://phonicmind.com/plans/) — Sing $9.99/mo or $99.90/yr (5 min, no downloads); Play $18.99/mo or $189.90/yr (10 min, 8 stems, MP3 export); Studio $29.99/mo or $299.90/yr (20 min, FLAC); Single Studio Conversion $6.99; 16 stem classes; checked 24 December 2026.
- PeepsTune, [PhonicMind pricing](https://www.peepstune.com/apps/phonicmind/pricing/) (read 8 October 2026) — same plan prices; free preview processes a short sample of typically around 30 seconds; checked 24 December 2026.
- PeepsTune, [AudioShake](https://www.peepstune.com/apps/audioshake/) (read 15 October 2026) and CataleoSoftware, [AudioShake](https://cataleosoftware.com/software/audioshake/) — Indie Starter $20/month (4 stems, $5.00/stem) or $216/year; Indie Standard $39/month (10 stems, $3.90/stem) or $421/year; Indie Label/Pro $60/month (20 stems, $3.00/stem) or $648/year; WAV options $39/$69/$99 per month or $421/$745/$1,069 per year; free 200 credits; audioshake.ai/pricing returned 404 on 24 December 2026.
- Milliframe, [Audio stem separation APIs: prices](https://milliframe.com/compare/audio-stem-separation-apis) (checked 29 November 2026) — AudioShake about $0.54–$1.80 per minute pay-as-you-go (1.5 credits/min per DME stem, 10 for music removal); Music.ai $0.05/min DME, Pro $25/month for 10 concurrent jobs; Demucs MIT code with non-commercial MUSDB18-HQ weights and no longer maintained; BandIt Apache-2.0 code with CC-BY-NC-4.0 / CC-BY-SA-4.0 weights; checked 24 December 2026.
