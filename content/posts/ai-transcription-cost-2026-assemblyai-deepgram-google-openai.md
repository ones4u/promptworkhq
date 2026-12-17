---
title: "AI transcription in December 2026: what 100 hours of audio costs on AssemblyAI, Deepgram, Google and OpenAI — $15 to $102 for the same files"
description: The per-hour price of speech-to-text now ranges from 15 cents to more than a dollar, and the gap is not about accuracy alone. Here are the published rates, the 100-hour and 1,000-hour bills, and the four billing rules that move the total more than the price list does.
slug: ai-transcription-cost-2026-assemblyai-deepgram-google-openai
date: 2026-12-18
tags: ai tools, transcription, api pricing, speech to text
---

Transcribing **100 hours of audio** — 6,000 minutes, roughly two years of weekly one-hour calls, or 200 half-hour interviews — costs **$15 on the cheapest published rate** and **$102 on the most expensive** among the four providers below. Same audio, same job, a 6.8× difference.

That range is real and it comes from published list prices, not from a quote. What it does not tell you is which bill you will actually get, because the unit each provider charges in, the rounding it applies and the add-ons you need for a usable transcript all change the total. This is the arithmetic, with every rate taken from the providers' own pricing pages on **18 December 2026**.

## The unit rates

| Provider and model | Published rate | Per hour |
| --- | --- | --- |
| AssemblyAI Universal-2 (pre-recorded) | $0.15 / hour | $0.15 |
| AssemblyAI STT-3.7 (pre-recorded) | $0.21 / hour | $0.21 |
| AssemblyAI STT-3.7-Realtime | $0.30 / hour | $0.30 |
| Deepgram Nova-3, monolingual (pay as you go) | $0.0048 / minute | $0.288 |
| Deepgram Nova-3, monolingual (Growth) | $0.0042 / minute | $0.252 |
| Deepgram Flux STT English | $0.0065 / minute | $0.39 |
| Google Speech-to-Text v2, standard recognition | $0.016 / minute | $0.96 |
| Google Speech-to-Text v2, dynamic batch | $0.003 / minute | $0.18 |
| OpenAI gpt-live-transcribe | $0.017 / minute | $1.02 |

Two things jump out. **AssemblyAI prices in hours, Deepgram and Google in minutes, OpenAI in minutes** — which makes comparison harder than it should be, and is why the per-hour column above exists. And **Google's own product carries a 5.3× internal spread** between standard recognition at $0.016 a minute and dynamic batch recognition at $0.003, for the same audio, with the difference being how urgently you need the result.

## The 100-hour bill

| Service and configuration | 6,000 minutes | 100 hours |
| --- | --- | --- |
| AssemblyAI Universal-2 | — | **$15.00** |
| AssemblyAI STT-3.7 + speaker labels | — | **$23.00** |
| AssemblyAI STT-3.7 + speaker labels + prompting | — | **$28.00** |
| Google STT v2, dynamic batch | 6,000 × $0.003 | **$18.00** |
| Deepgram Nova-3 | 6,000 × $0.0048 | **$28.80** |
| AssemblyAI STT-3.7 | — | **$21.00** |
| Deepgram Flux STT English | 6,000 × $0.0065 | **$39.00** |
| Deepgram Nova-3 + diarization | 6,000 × $0.0068 | **$40.80** |
| Google STT v2, standard | 6,000 × $0.016 | **$96.00** |
| OpenAI gpt-live-transcribe | 6,000 × $0.017 | **$102.00** |

The add-ons are not trivial at the low end. On AssemblyAI, **speaker diarization adds $0.02 an hour** — a 13% increase on Universal-2's $0.15 and a 10% increase on STT-3.7's $0.21 — and **keyterm prompting adds another $0.05 an hour on STT-3.7** only, which together with diarization is a 33% increase on that model. On Deepgram, **diarization is $0.0020 a minute**, which is 42% of the Nova-3 base rate. If your use case is interviews or meetings, price the version with speaker labels, because that is the version you will end up buying.

## The 1,000-hour bill

Scale changes the ranking less than people expect, but it does change the discount:

| Service | 1,000 hours (60,000 minutes) |
| --- | --- |
| AssemblyAI Universal-2 | **$150** |
| AssemblyAI STT-3.7 | **$210** |
| Deepgram Nova-3, Growth tier | **$252** |
| Deepgram Nova-3, pay as you go | **$288** |
| Google STT v2, standard | **$960** |
| OpenAI gpt-live-transcribe | **$1,020** |

Google's volume tiers only start to bite above **500,000 minutes a month** — 8,333 hours — where the rate falls from $0.016 to $0.010 a minute, and to $0.008 above a million minutes. A 1,000-hour workload never reaches them. Deepgram's Growth tier, by contrast, starts at **$4,000 a year in prepaid credits** and takes up to 20% off; its own pay-as-you-go tablet already shows the discounted rate as the current one, with the previous rate listed alongside ($0.0048 a minute, "was $0.0077").

## Four billing rules that move the total more than the price list

**1. Rounding.** Deepgram bills **per second of processed audio, with no block rounding** — a 14-second file bills as 14 seconds, and there is no minimum duration. Google rounds **each request up to the nearest second**. AssemblyAI prices in hours. If you transcribe thousands of very short clips — voicemails, call-centre segments, voice notes — per-second billing is worth more than a small difference in headline rate, because a per-minute product with a one-minute minimum can cost you 30× the audio length on 2-second clips.

**2. Channels.** Google bills **each audio channel separately** — a 30-second stereo call is billed as 60 seconds. Deepgram also bills multichannel audio by **total processed duration across channels**. Mono recordings avoid the issue entirely; stereo phone-system exports do not.

**3. Real-time versus pre-recorded.** Realtime pricing is a different product at a different price. AssemblyAI's realtime models are **$0.30 an hour** (and $0.45 for the voice-agent variant). Deepgram's Flux STT English, its low-latency line, is **$0.0065 a minute — $0.39 an hour** — against $0.0048 for Nova-3. OpenAI's gpt-live-transcribe at **$0.017 a minute** is a live transcription model, not a batch file service; using a real-time product for batch files is the most common way to overpay in this category.

**4. What "free" covers.** Deepgram gives **$200 in credit** with no card, which its own FAQ values at roughly **43,000 minutes — over 700 hours — of Nova-3**. Google's Speech-to-Text v1 gives **60 minutes free per month**, then $0.016 a minute with data logging, or **$0.024 a minute without data logging** — a 50% premium for not letting Google keep the audio. If your files are sensitive, that premium is part of the real price, and it is not visible in a like-for-like rate comparison.

## Which one to buy

The honest answer depends on three questions, in this order.

**Do you need speaker labels?** If yes, price the diarized rate, not the base rate. AssemblyAI's Universal-2 with diarization at **$0.17 an hour** is the cheapest published diarized rate on this page — but if you can wait for batch processing, Google's dynamic batch at $0.18 an hour before any diarization add-on is close enough that accuracy should decide it.

**Do you need it in minutes or by tomorrow?** Dynamic batch on Google at $0.003 a minute is the cheapest credible rate on this page for large backlogs — 100 hours for $18 — but it is explicitly the low-urgency tier. If a transcript is needed for a meeting that ended ten minutes ago, that option is not on the table.

**Is the audio long-form and clean?** For podcasts, lectures and interviews, the per-hour providers (AssemblyAI) are dramatically cheaper, and 100 hours costs less than a takeaway. For phone audio with heavy background noise, the premium models are where the accuracy argument starts — and accuracy is the one thing a price table cannot tell you. Every provider on this page publishes accuracy claims that are not comparable across providers; test on your own audio before committing a year of credits.

## Where the numbers can mislead

- **List price is not negotiated price.** All four providers sell custom and enterprise rates; the published rate is the ceiling for small users, not the floor for large ones.
- **Storage and egress are separate.** Google states plainly that storing audio in Cloud Storage, or using other Google Cloud resources alongside Speech-to-Text, is billed separately. AssemblyAI and Deepgram may also charge for storage or retention features not shown on the pricing table.
- **Model names move.** AssemblyAI's pricing page currently lists **STT-3.7** and **Universal-2** side by side with different rates for the same job; Deepgram lists **Nova-3** and the newer **Flux** line, with Flux priced higher. A quote written against a model name has a shelf life.
- **The cheapest line is not always the supported one.** Legacy models are retired. Check the deprecation notice before building a pipeline around a price that looks too good.

## What this guide is not

It does not benchmark accuracy, latency, language coverage or compliance on your audio, and it does not tell you which provider is best — those depend on your files, your languages and your data rules. Every rate here is a US dollar list price as published on the provider's own pricing page, excluding tax, checked on the date below. Prices in this category change often; re-check before you sign an annual commitment.

## Sources

- AssemblyAI, [Pricing](https://www.assemblyai.com/pricing) — pre-recorded STT-3.7 at $0.21/hour and Universal-2 at $0.15/hour; keyterm prompting $0.05/hour on STT-3.7 and included on Universal-2; prompting $0.05/hour; speaker diarization $0.02/hour; medical and vet modes $0.15/hour; realtime STT-3.7 at $0.30/hour and realtime agent at $0.45/hour with diarization $0.12/hour and PII redaction $0.12/hour; pay-as-you-go with no commitment, checked 18 December 2026.
- Deepgram, [Pricing](https://deepgram.com/pricing) — Nova-3 monolingual $0.0048/minute pay as you go ("was $0.0077") and $0.0042/minute on Growth; Nova-3 multilingual $0.0058/minute; Flux STT English $0.0065/minute and multilingual $0.0078/minute; add-ons redaction $0.0020/minute, keyterm prompting $0.0013/minute, entity detection $0.0017/minute, speaker diarization $0.0020/minute, smart formatting included; billing per second with no block rounding; multichannel billed by total processed duration; Growth from $4,000/year in prepaid credits for up to 20% off; $200 free credit valued at roughly 43,000 minutes of Nova-3; Voice Agent rates from $0.075/minute, checked 18 December 2026.
- Google Cloud, [Speech-to-Text pricing](https://cloud.google.com/speech-to-text/pricing) — Speech-to-Text v2 standard recognition $0.016/minute up to 500,000 minutes per month, $0.010 from 500,000 to 1,000,000, $0.008 to 2,000,000 and $0.004 above; dynamic batch recognition $0.003/minute; v1 recognition $0.016/minute with data logging after 60 free minutes per month and $0.024/minute without data logging; medical models $0.078/minute; each request rounded up to the nearest second; each audio channel billed separately; other Google Cloud resources billed separately, checked 18 December 2026.
- OpenAI, [API pricing](https://platform.openai.com/docs/pricing) — gpt-live-transcribe estimated at $0.017/minute for live transcription, gpt-realtime-translate at $0.034/minute, and the audio model rates listed alongside them, checked 18 December 2026.
