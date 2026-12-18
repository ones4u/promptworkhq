---
title: "AI phone agents in December 2026: Vapi, Retell AI and Bland AI — what 1,000 minutes of calls actually costs ($82 to $440)"
description: "Vapi charges $0.05 a minute for hosting and passes model costs through at cost — its own calculator puts 1,000 minutes at $82 to $129. Retell AI itemises voice infrastructure ($0.055), the LLM, the voice and telephony, with an advertised range of $0.07 to $0.44 a minute. Bland AI bundles everything at $0.14 a minute on Start or $0.12 plus $299 a month on Build. Worked 1,000-, 10,000- and 20,000-minute bills, the 14,950-minute Build crossover, and the add-ons that move the total."
slug: ai-phone-agents-cost-vapi-retell-bland-2026
date: 2026-12-18
tags: ai tools, voice ai, ai phone agents, vapi, retell ai, bland ai, api pricing
---

An AI phone agent — a voice bot that answers or makes calls, talks to a caller and can hand off to a person — is billed by the minute, but the minute is not priced the same way by the three platforms most often compared. **Vapi** charges a hosting fee and passes the model, transcription and voice bills through at cost. **Retell AI** itemises every component on one bill. **Bland AI** sells one bundled rate that includes its own model, transcription and speech.

The result is that "the price per minute" ranges from **$0.07 to $0.44** depending on what you actually run, and a 1,000-minute month lands anywhere from **$82 to $440**. Here is how each platform gets there, using the vendors' own pricing pages checked on **18 December 2026**. All prices are US dollar list prices, before tax and before phone-number fees unless stated; a 1,000-minute month is roughly 33 calls a day of one minute each. For the text-based equivalent, see our [AI support agents comparison](/blog/ai-support-agents-intercom-zendesk-tidio-2026/), and for the voice inside the call, our [AI voice TTS pricing guide](/blog/ai-voice-tts-cost-2026-elevenlabs-openai-google-amazon/).

## The short answer: 1,000 minutes of talk time

| Platform and setup | What the rate includes | 1,000 minutes a month |
| --- | --- | --- |
| **Vapi** — pay as you go, Vapi telephony | $0.05 hosting + providers at cost | **$82 to $129** (Vapi's own calculator) |
| Vapi — plus the Core package | Same + $29 a month | **$111 to $158** |
| Vapi — with Twilio outbound instead | Same + $0.014 a minute | **$96 to $143** |
| **Retell AI** — Tell-1 + platform voice + US telephony | $0.055 voice infrastructure + $0.035 LLM + $0.015 voice + $0.015 telephony | **$120** |
| Retell AI — same, no telephony cost (own SIP) | $0.055 + $0.035 + $0.015 | **$105** |
| Retell AI — advertised range | Itemised components | **$70 to $440** |
| **Bland AI** — Start | Bundled LLM, speech-to-text and text-to-speech; no platform fee | **$140** |
| Bland AI — Build | Bundled + $299 monthly platform fee | **$419** |

The spread comes from what is inside each number. Vapi's $82–$129 depends on which OpenAI model and which ElevenLabs voice you pick; Retell's range depends mostly on the LLM; Bland's rate does not move with the model because it uses its own.

## Vapi: $0.05 a minute for hosting, everything else at cost

Vapi's pricing page lists a **$0.05 a minute hosting fee** and says model costs are passed through **at cost** — no markup. With no success package, you get $5 in free credits, one included Vapi phone number, 4 concurrent calls and 14 days of raw data retention.

Vapi's own calculator, set to **1,000 minutes a month**, breaks the bill down as follows:

| Line | Rate on the pricing page | 1,000 minutes |
| --- | --- | --- |
| Vapi hosting | $0.05/min | **$50** |
| Transcriber — Deepgram | $0.0095–$0.0099/min | **$10** |
| Intelligence model — OpenAI | $0.0077–$0.0452/min | **$8 to $45** |
| Voice — ElevenLabs | $0.0146–$0.0238/min | **$15 to $24** |
| Transport — Vapi Telephony / SIP | Free | **$0** |
| **Estimated total** | | **$82 to $129** |

The same calculator lists Twilio transport at **$0.014 a minute outbound** and **$0.008 a minute inbound**, Vonage at $0.00814, and Telnyx at $0.0055 a minute — charged by the provider, not by Vapi.

**Success packages sit on top of the usage bill:**

| Package | Price | What it adds |
| --- | --- | --- |
| No Success Package | $0 | 4 concurrent calls, 14-day retention, Discord and email support without SLA |
| Core | **$29 a month** | 10 concurrent calls, 5 Vapi numbers, 30-day retention, zero data retention, 2-business-day response SLA |
| Pro | **10% of Vapi hosting fee, $999/month minimum** | 30 concurrent calls, 10 numbers, 180-day retention, RBAC + ZDR, 99% uptime SLA |
| Premier | Custom | Custom concurrency and retention, dedicated SIP, 99.9% uptime SLA |

The Pro minimum is worth understanding before choosing it. At $0.05 a minute of hosting, 10% is half a cent a minute, so the **$999 minimum is reached at $9,990 of hosting — 199,800 minutes a month**. At 1,000 minutes, Pro would charge $999 for $50 of hosting. Other add-ons: **HIPAA compliance $2,000 a month**, extra concurrency $10 per line a month, extra organizations $20 a month.

## Retell AI: itemised from voice infrastructure to telephony

Retell's pricing is **pay as you go with no platform fee** (its page says "no platform fees, no feature gating"), and it advertises **$0.07 to $0.44 a minute** for AI voice agents. That wide range exists because every part of a call is a separate line:

| Component | Rate |
| --- | --- |
| Voice infrastructure (Retell platform fee, every call) | **$0.055/min** |
| LLM — Tell-1 (Retell's own) | **$0.035/min** |
| LLM — OpenAI GPT (21 models) | From $0.0016/min |
| LLM — Anthropic Claude (8 models) | From $0.0032/min |
| LLM — Google Gemini / Muse | From $0.0080/min |
| Voice — Retell, Minimax, Fish, Cartesia, OpenAI, Inworld platform voices | **$0.015/min** |
| Voice — ElevenLabs (6 models) | From **$0.040/min** |
| Speech-to-speech — OpenAI GPT Realtime | From $0.070/min |
| Speech-to-speech — Grok Voice 3.0 | $0.135/min |
| Telephony — US Twilio/Telnyx number | **$0.015/min** |
| Telephony — your own SIP trunk | No charge |
| Phone numbers | Retell number $2/month; US toll-free $5/month; verified number $10/month |

Retell's own estimator, set to **550 one-minute calls**, shows three configurations: **Best value $0.105/min**, **Balanced $0.134/min** and **Most powerful $0.198/min**, assuming its Tell-1 LLM, a Retell voice and Retell voice infrastructure.

Adding the telephony line gives the all-in per-minute figure:

| Retell configuration | Per minute | 1,000 minutes |
| --- | --- | --- |
| Tell-1 + Retell voice + voice infrastructure (no phone) | $0.055 + $0.035 + $0.015 = **$0.105** | **$105** |
| Same + US Twilio/Telnyx telephony | $0.105 + $0.015 = **$0.120** | **$120** |
| Tell-1 + ElevenLabs voice ($0.040) + infrastructure + telephony | $0.055 + $0.035 + $0.040 + $0.015 = **$0.145** | **$145** |
| "Most powerful" estimator tier | **$0.198** | **$198** |
| Advertised range | **$0.07 to $0.44** | **$70 to $440** |

Add-ons and limits to budget for: knowledge base usage $0.005/min (storage is free for the first 10, then $8 a month each), PII removal $0.01/min, safety guardrails $0.005/min, advanced denoising $0.005/min, conversational personality $0.005/min, and $8 a month for each concurrent call beyond the first 20. Retell's billing rules are friendlier than some: calls are metered **to the nearest second**, failed calls are not billed, voicemail is billed only while the agent is active, and once a call is transferred **the AI fee stops** — only the telephony charge continues.

## Bland AI: one bundled rate — $0.14 or $0.12 plus $299

Bland's pricing page sells one number per minute that includes **its own language model, speech-to-text and text-to-speech**, with no token charges and no model-provider pass-throughs. Phone service is billed separately, either on your own carrier or through Bland at pass-through cost.

| Plan | Rate | Platform fee | Limits | Transfer time |
| --- | --- | --- | --- | --- |
| **Start** | **$0.14/min** | **$0** | 10 concurrent calls, 100 calls/day, 10 knowledge bases, 1 voice | $0.05/min |
| **Build** | **$0.12/min** | **$299/month** | 50 concurrent calls, 2,000 calls/day, 50 knowledge bases, 5 voices | $0.04/min |
| Enterprise | Custom | Custom | Custom concurrency, isolated infrastructure, BAA, SSO | Custom |

At 1,000 minutes:

- **Start:** 1,000 × $0.14 = **$140** a month.
- **Build:** $299 + (1,000 × $0.12) = **$419** a month.

Build only becomes cheaper than Start once the $299 platform fee is covered by the two-cent-a-minute saving:

**$299 ÷ ($0.14 − $0.12) = 14,950 minutes a month.**

At 10,000 minutes, Start is still $99 cheaper ($1,400 against $1,499). At 20,000 minutes, Build saves $101 ($2,699 against $2,800). Two other details: Bland says customers who bring their own telephony (Twilio or a SIP trunk) **do not pay transfer fees**, and Build's 2,000 calls-a-day cap only matters at high call volume — at one minute a call, 1,000 minutes is well inside Start's 100 calls a day.

## At scale: 1,000, 10,000 and 20,000 minutes a month

The same configurations at larger volumes (Vapi figures are its calculator's component ranges multiplied out; Retell uses the Tell-1 configurations above):

| Configuration | 1,000 min | 10,000 min | 20,000 min |
| --- | --- | --- | --- |
| Vapi — pay as you go, Vapi telephony | **$82 to $129** | **$818 to $1,289** | **$1,636 to $2,578** |
| Vapi — plus Core ($29) | $111 to $158 | $847 to $1,318 | $1,665 to $2,607 |
| Retell — Tell-1 + Retell voice + infrastructure, no phone | $105 | $1,050 | $2,100 |
| Retell — same + US Twilio/Telnyx telephony | $120 | $1,200 | $2,400 |
| Retell — Tell-1 + ElevenLabs voice + telephony | $145 | $1,450 | $2,900 |
| Bland — Start ($0.14, no fee) | $140 | $1,400 | $2,800 |
| Bland — Build ($0.12 + $299) | $419 | $1,499 | $2,699 |

At 1,000 minutes the cheapest configuration on this page is Vapi's pass-through calculator ($82–$129), with Retell's Tell-1 setup at $120 and Bland Start at $140. At 20,000 minutes Bland Build ($2,699) is cheaper than Bland Start ($2,800), Retell's Tell-1 set-up with telephony ($2,400) is cheaper still, and Vapi's range straddles both ends depending on the model and voice chosen.

## What moves the bill the most

- **The language model.** Vapi's own calculator shows the OpenAI line varying from **$0.0077 to $0.0452 a minute** — a $37.50 difference per 1,000 minutes. Retell's model list runs from $0.0016 a minute for GPT models to $0.135 a minute for Grok Voice 3.0 speech-to-speech.
- **The voice.** On Retell, a platform voice at $0.015 a minute against ElevenLabs from $0.040 adds $25 per 1,000 minutes. On Vapi, the ElevenLabs range is $0.0146–$0.0238 a minute.
- **Telephony.** Vapi's own SIP/telephony line is free, with Twilio outbound at $0.014 a minute; Retell's US Twilio/Telnyx line is $0.015 a minute and SIP trunking is free. At 1,000 minutes the difference is $0–$15.
- **Platform fees.** Bland Build adds $299 a month; Vapi's Core adds $29 and its Pro package has a $999-a-month minimum; Vapi's HIPAA add-on is $2,000 a month.
- **What counts as billable.** Retell bills per second for the whole call, including silence and hold time, and only for connected calls; transfers stop the AI fee. Bland charges its separate transfer rate for transferred minutes ($0.05 on Start, $0.04 on Build). Compare that with any provider's per-minute rounding before picking one.
- **Concurrency and limits.** Vapi's free package allows 4 concurrent calls; Retell includes 20; Bland Start 10. Beyond those, Vapi charges $10 a line a month and Retell $8 a concurrent call a month.

## Which one fits which job

- **Testing an idea at 1,000 minutes or fewer:** Vapi pay-as-you-go ($82–$129 on its calculator) or Retell's Tell-1 set-up ($105 without telephony, $120 with US telephony) are the lowest-cost ways to run real calls. Bland Start at $140 is the simplest bill to predict because the model, transcription and speech are all inside the rate.
- **You want to choose your own LLM, voice and phone carrier:** Vapi passes provider costs through at cost, and Retell itemises each component with free SIP trunking.
- **You want one predictable rate and bundled models:** Bland Start, until your volume approaches 14,950 minutes a month — then Build.
- **You care about compliance:** Vapi sells HIPAA as a $2,000-a-month add-on; Retell lists SOC 2 and HIPAA-ready enterprise terms; Bland lists SOC 2 Type II, HIPAA with a signed BAA and PCI DSS v4.0.1 self-attestation on its pricing FAQ.
- **You need scale:** get quotes at your real minutes — a 10,000-minute month costs between roughly $818 and $1,499 on these configurations, so the model and voice choice, not the headline rate, decides.

This guide does not test call quality, latency or accuracy, and does not recommend a vendor. Per-minute AI pricing changes often, and phone-number and carrier charges sit outside the AI rates above; re-check each vendor's pricing page before committing to a volume.

## Sources

- Vapi, [Pricing](https://www.vapi.ai/pricing) — $0.05/min hosting, models passed through at cost, $5 free credits, 4 concurrent calls, 14-day retention; Core $29/month, Pro 10% of hosting fee with $999/month minimum, Premier custom; calculator at 1,000 minutes: hosting $50, Deepgram $0.0095–$0.0099/min ($10), OpenAI $0.0077–$0.0452/min ($8–$45), ElevenLabs $0.0146–$0.0238/min ($15–$24), Vapi Telephony/SIP free, estimated total $82–$129; Twilio inbound $0.008/min and outbound $0.014/min, Vonage $0.00814/min, Telnyx $0.0055/min; HIPAA $2,000/month, extra concurrency $10/line/month, extra organizations $20/month; checked 18 December 2026.
- Retell AI, [Pricing](https://www.retellai.com/pricing) — pay as you go with no platform fee, advertised $0.07–$0.44/min; voice infrastructure $0.055/min; Tell-1 $0.035/min; OpenAI GPT from $0.0016/min, Claude from $0.0032/min, Gemini and Muse from $0.0080/min; speech-to-speech GPT Realtime from $0.070/min, Grok Voice 3.0 $0.135/min; platform voices $0.015/min, ElevenLabs from $0.040/min; US Twilio/Telnyx $0.015/min, SIP trunking no charge; Retell number $2/month, toll-free $5/month, verified $10/month; knowledge base $0.005/min and $8/month each after 10, PII removal $0.01/min, guardrails $0.005/min, denoising $0.005/min, conversational personality $0.005/min; first 20 concurrent calls included, $8/month each after; 550-call estimator: $0.105 / $0.134 / $0.198 per minute; per-second billing, connected calls only, transfer stops AI fee; checked 18 December 2026.
- Bland AI, [Pricing](https://www.bland.ai/pricing) — Start $0.14/min with $0 platform fee (10 concurrent, 100 calls/day, 10 knowledge bases, 1 voice, $0.05/min transfer); Build $0.12/min with $299/month platform fee (50 concurrent, 2,000 calls/day, 50 knowledge bases, 5 voices, $0.04/min transfer); bundled LLM, STT and TTS with no token charges; phone billed separately at pass-through cost; BYOT customers do not pay transfer fees; Enterprise custom; SOC 2 Type II, HIPAA BAA, PCI DSS v4.0.1 self-attested; checked 18 December 2026.
