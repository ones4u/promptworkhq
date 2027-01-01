---
title: "AI voice in December 2026: ElevenLabs at $18 per 100,000 characters and the OpenAI TTS shutdown on 6 January"
description: ElevenLabs, Google Cloud, Amazon Polly and OpenAI priced per character, per minute and per finished hour — plus why OpenAI's speech endpoint disappears on 6 January 2027 and what its replacement actually is.
seo_title: "AI voice pricing 2026: ElevenLabs $18 per 100,000 chars"
seo_desc: "ElevenLabs, Google Cloud, Amazon Polly and OpenAI voice priced per character, per minute and per hour — and OpenAI's TTS shutdown on 6 January 2027."
slug: ai-voice-tts-cost-2026-elevenlabs-openai-google-amazon
date: 2026-12-17
tags: AI tools, voice, SaaS pricing
---

## Quick Summary (TL;DR)

- **At about 900 characters a minute (150 words), 1 million characters is roughly 18.5 hours of speech — so the per-million list prices become a price per hour: about $0.22 an hour on Amazon Polly Standard, Google Cloud WaveNet and Standard ($4 per million), $0.81–$1.62 on OpenAI `tts-1` and Polly Neural and the $30 engines, and about $10–$11 an hour on ElevenLabs Creator and Pro.** The spread between the cheapest and dearest route is roughly 40×.
- **ElevenLabs remains the premium option and the one that sells a voice rather than synthesis: Free $0 (10,000 credits), Starter $6 (30,000), Creator $22 (121,000), Pro $99 (600,000), Scale $299 (1.8 million), Business $990 (6 million), one credit per character (half a credit on Turbo, Flash and v3 Conversational), with unused credits rolling over for up to two months.** The commercial licence starts at Starter; professional voice cloning starts at Creator.
- **OpenAI's speech models `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` shut down on 6 January 2027 — four days after this re-check — and the replacement, `gpt-realtime-2.1-mini`, is not supported on the `/v1/audio/speech` endpoint.** Google Cloud Chirp 3 HD and Amazon Polly Generative are the direct per-character alternatives at $30 per million characters, with free tiers; checked at the vendors on 2 January 2027. **Checked 2027-01-02.**

Text-to-speech is sold in at least four different units. ElevenLabs sells subscription credits at one credit per character. Google Cloud and Amazon Polly bill per million characters through an API. OpenAI used to do the same and now bills tokens. And a voice agent is priced per minute, because the audio is generated live and never stored.

That makes the sticker prices incomparable, so here is the conversion that matters. **At about 900 characters a minute — 150 words, a normal narration pace — 100,000 characters is roughly 1 hour 51 minutes of finished audio, and a million characters is about 18.5 hours.** With that, everything below becomes a price per hour of speech.

One structural fact changes the market this month: **OpenAI's speech models shut down on 6 January 2027.** Anyone running `tts-1`, `tts-1-hd` or `gpt-4o-mini-tts` in a product has a few weeks to move, and the replacement is not a drop-in.

Figures are list prices in US dollars before tax, read from each vendor's own pages on **17 December 2026** and re-checked on **2 January 2027**.

## The price per million characters

| Vendor and engine | Per 1 million characters | About per hour of speech |
| --- | --- | --- |
| Amazon Polly, Standard | $4.00 | $0.22 |
| Google Cloud, WaveNet | $4.00 | $0.22 |
| OpenAI, `tts-1` | $15.00 | $0.81 |
| Amazon Polly, Neural | $16.00 | $0.86 |
| Amazon Polly, Generative | $30.00 | $1.62 |
| Google Cloud, Chirp 3 HD | $30.00 | $1.62 |
| OpenAI, `tts-1-hd` | $30.00 | $1.62 |
| Google Cloud, Instant custom voice | $60.00 | $3.24 |
| Amazon Polly, Long-Form | $100.00 | $5.40 |
| ElevenLabs, Creator plan | about $181.80 | about $10.91 |
| ElevenLabs, Pro plan | about $165.00 | about $9.90 |

The gap between the top and the bottom of that table is roughly **40×**, and the difference is not audio quality in the abstract. It is what the service sells: Polly and Google sell synthesis, ElevenLabs sells a voice — cloning, emotion, and the licence to sound like a particular person.

## ElevenLabs: credits, and one credit is one character

| Plan | Monthly | Paid yearly | Credits a month | Speech included | Extra minute |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 10,000 | about 10 min | — |
| Starter | $6 | $60 a year ($5) | 30,000 | about 30 min | $0.20 |
| Creator | $22 | $220 a year ($18.33) | 121,000 | about 121 min | $0.18 |
| Pro | $99 | $990 a year ($82.50) | 600,000 | about 600 min | $0.17 |
| Scale | $299 | $2,990 a year ($249.17) | 1,800,000 | about 1,800 min | — |
| Business | $990 | $9,900 a year ($825) | 6,000,000 | about 6,000 min | — |

Four rules govern the bill:

- **One credit per character** for text to speech on the website, on every model. Through the API, the Turbo, Flash and v3 Conversational models cost **half a credit per character**, which halves the cost of high-volume, latency-sensitive work.
- **A single generation is capped** at 10,000 characters on Eleven v4 and 5,000 on the other models, so a long script is chunked and stitched.
- **Unused credits roll over for up to two months**, capped at three times your monthly allowance — a real advantage over the cloud vendors, where unused characters simply vanish.
- **The commercial licence starts at Starter ($6).** The Free plan is non-commercial, which rules it out for anything published. Professional voice cloning starts at Creator.

At the Creator price a million characters costs about $181, which is more than ten times Polly's Neural engine. What you are buying at that price is a clone of a specific voice and the right to use it commercially; if all you need is a clear, neutral read of a script, you are overpaying by an order of magnitude. For where the same voices are used in AI podcast tools, see our guide to [AI podcast tools](/blog/ai-podcast-tools-pricing-december-2026-riverside-podcastle-alitu-adobe-podcast-zencastr/) and for dubbing, [AI dubbing cost 2026](/blog/ai-dubbing-cost-2026-rask-maestra-dubverse-elevenlabs/).

## OpenAI: the speech endpoint closes on 6 January 2027

OpenAI priced speech two ways. The older models bill by character — **$15 per million on `tts-1` and $30 per million on `tts-1-hd`** — and `gpt-4o-mini-tts` bills tokens: $0.60 per million text tokens in and $12 per million audio tokens out, which OpenAI used to estimate at about $0.015 a minute.

All three were deprecated on 1 October 2026 and shut down on **6 January 2027**. OpenAI's guide points developers to **`gpt-realtime-2.1-mini`** through the Realtime API, and says plainly that this model is "not a supported model for `/v1/audio/speech`".

That is the part to plan around. A Realtime model streams audio in a session over WebRTC, WebSocket or SIP; it does not take a block of text and return an MP3. Pipelines that batch-narrate articles, generate podcast segments or pre-render IVR prompts need a different vendor or a different architecture, and a realtime model may need prompting to read text verbatim rather than respond to it.

For anyone staying with OpenAI, the cost becomes token-metered and therefore harder to forecast: it depends on how long the audio runs, not on how many characters you sent. If you need a voice agent rather than pre-recorded audio, the per-minute pricing is in our guide to [AI phone agents](/blog/ai-phone-agents-cost-vapi-retell-bland-2026/); if you are choosing a video generator to go with the voice track, see [AI video generation cost](/blog/ai-video-generation-cost-veo-runway-kling-2026/).

## Google Cloud: three engines, three prices

| Engine | Per 1 million characters | Free each month |
| --- | --- | --- |
| WaveNet | $4.00 | 4 million characters |
| Chirp 3 HD | $30.00 | 1 million characters |
| Instant custom voice | $60.00 | None |

Chirp 3 HD is the current-generation model and is priced like Amazon's Generative engine and OpenAI's HD model — $30 per million. WaveNet is the older, cheaper option and is still the value pick for long-form reading where a slightly more synthetic voice is acceptable. Google also offers Gemini-era speech models billed in audio tokens rather than characters, which puts them in the same "hard to forecast" category as OpenAI's.

The free tiers are unusually generous here: **4 million WaveNet characters a month** is about 74 hours of speech before you are billed at all.

## Amazon Polly: four engines, one price list

| Engine | Per 1 million characters | Free tier |
| --- | --- | --- |
| Standard | $4.00 | 5 million characters a month |
| Neural | $16.00 | 1 million characters a month for 12 months |
| Generative | $30.00 | 100,000 characters a month for 12 months |
| Long-Form | $100.00 | 500,000 characters a month for 12 months |

Polly's pricing page adds two useful facts. **Caching and replaying generated speech costs nothing extra**, which matters for any application that repeats the same prompts — a phone menu narrated once and served a million times is billed once. And a million characters is, by AWS's own example, about **23 hours 8 minutes** of speech, which is a slower pace than the 900 characters a minute used above; at that pace the per-hour figures come down by about a fifth.

Long-Form at $100 per million is the audiobook engine, and it is priced accordingly: ten hours of narration runs to about $180.

## What a real project costs

**A 30-minute narrated video** — about 27,000 characters:

| Route | Cost |
| --- | --- |
| Amazon Polly, Neural | $0.43 |
| Google Cloud, Chirp 3 HD | $0.81 |
| OpenAI, `tts-1-hd` (until 6 January 2027) | $0.81 |
| ElevenLabs, Creator | $22 — but it covers 121 minutes, so four such videos a month |

**A 10-hour audiobook** — about 540,000 characters:

| Route | Cost |
| --- | --- |
| Amazon Polly, Neural | $8.64 |
| Amazon Polly, Generative | $16.20 |
| Google Cloud, Chirp 3 HD | $16.20 |
| Amazon Polly, Long-Form | $54.00 |
| ElevenLabs, Pro | $99 (600,000 credits, one month) |
| ElevenLabs, Creator | $99 (five months of allowance) |

The same book costs **$8.64 on Polly Neural and about $99 on ElevenLabs** — eleven times as much. Whether that is worth it depends entirely on whether the voice itself is the product. For an audiobook where the narrator's identity matters, it is a normal production cost; for a screen-reader feature, it is a budget error.

## The costs the price list hides

- **Regeneration is charged again.** Every take you discard is characters you paid for. A 3× retake habit turns the $8.64 audiobook into $26.
- **SSML and markup count.** Google bills every character in the request including spaces and SSML tags.
- **Latency is a separate product.** For a live voice agent, per-character pricing is the wrong lens; you want the per-minute rate of a realtime API, and ElevenLabs prices low-latency speech from about 5 cents a minute at its Business tier.
- **Cloning is a licence question.** Only ElevenLabs' plans and Polly's generative voice cloning (free to create, billed at the generative rate) offer it at this level. A cloned voice generally requires the subject's consent, and the vendor holds the record of that.
- **Commercial rights are tiered.** ElevenLabs' Free plan forbids commercial use; its Starter plan is the cheapest way to publish legally.

## What this guide is not

It is not a listening test: the engines differ most in prosody, pronunciation of names and handling of long sentences, and no price table shows that. It does not include the realtime and conversational APIs as line items, or the resellers that wrap these engines into studio tools. And it does not cover speech-to-text ([AI transcription cost](/blog/ai-transcription-cost-2026-assemblyai-deepgram-google-openai/)), which is billed differently again; for a talking-head video add an avatar, priced in [AI avatar video cost](/blog/ai-avatar-video-cost-heygen-synthesia-2026/).

## Frequently Asked Questions

### How much does AI text-to-speech cost per hour of audio?

At about 900 characters a minute — 150 words — 1 million characters is roughly **18.5 hours** of speech. On that basis Amazon Polly Standard and Google Cloud WaveNet cost about **$0.22 an hour**, OpenAI `tts-1` about **$0.81**, Polly Neural **$0.86**, Polly Generative and Google Chirp 3 HD **$1.62**, and ElevenLabs Creator and Pro about **$10–$11 an hour**.

### Which AI voice provider is cheapest?

For straight narration, **Amazon Polly Standard and Google Cloud WaveNet at $4 per million characters** (about $0.22 an hour) are the floor — and both include generous free monthly characters (Polly 5 million Standard, Google 4 million WaveNet). The $30-per-million engines (Chirp 3 HD, Polly Generative, OpenAI `tts-1-hd`) cost about $1.62 an hour; ElevenLabs is the most expensive at roughly 40× the floor.

### What happens to OpenAI's text-to-speech on 6 January 2027?

`tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` **shut down on 6 January 2027**. OpenAI points developers to **`gpt-realtime-2.1-mini`** through the Realtime API, but says it is not supported on `/v1/audio/speech` — so batch pipelines need another vendor or another architecture, and OpenAI's cost becomes token-metered.

### How much does ElevenLabs cost?

Free $0 for 10,000 credits; **Starter $6** for 30,000; **Creator $22** for 121,000; **Pro $99** for 600,000; **Scale $299** for 1.8 million; **Business $990** for 6 million; Enterprise by quote. Annual billing is ten months' price. One credit is normally one character (half a credit on Turbo, Flash and v3 Conversational), and unused credits roll over for up to two months.

### What are the free tiers?

Polly Standard 5 million characters a month (first 12 months for the paid engines: Neural 1 million, Generative 100,000, Long-Form 500,000); Google Cloud WaveNet 4 million characters a month, Chirp 3 HD 1 million; ElevenLabs Free 10,000 credits a month, non-commercial; OpenAI's per-character models have no free tier.

### How many characters are in an hour of speech?

About **54,000 characters** at 900 characters a minute (150 words a minute). AWS's own example uses a slower pace: it puts 1 million characters at about **23 hours 8 minutes** — about 720 characters a minute — which lowers every per-hour figure by roughly a quarter.

## Sources

- ElevenLabs, [Pricing](https://elevenlabs.io/pricing) — Free 10,000 credits, Starter $6 for 30,000, Creator $22 for 121,000, Pro $99 for 600,000, Scale $299 for 1.8 million, Business $990 for 6 million; annual billing at ten months' price; one credit per character, half a credit on Turbo, Flash and v3 Conversational; extra minutes $0.17 to $0.20; rollover up to two months capped at three times the allowance; commercial licence from Starter; professional voice cloning from Creator, checked 2 January 2027.
- OpenAI, [Text to speech guide](https://developers.openai.com/api/docs/guides/text-to-speech) — "The `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` models are deprecated and will shut down on January 6, 2027. Migrate to `gpt-realtime-2.1-mini` using the Realtime API", and that the replacement is not supported on `/v1/audio/speech`, checked 2 January 2027.
- OpenAI, [API pricing](https://developers.openai.com/api/docs/pricing) — `tts-1` $15 per million characters, `tts-1-hd` $30, `gpt-4o-mini-tts` $0.60 per million text tokens and $12 per million audio tokens, checked 2 January 2027.
- Google Cloud, [Text-to-Speech pricing](https://cloud.google.com/text-to-speech/pricing) — Chirp 3 HD $30 per million characters with 1 million free each month, Instant custom voice $60, WaveNet $4 with 4 million free; characters including spaces and SSML are billed, checked 2 January 2027.
- Amazon Web Services, [Amazon Polly pricing](https://aws.amazon.com/polly/pricing/) — Standard $4, Neural $16, Generative $30, Long-Form $100 per million characters; free tiers of 5 million, 1 million, 100,000 and 500,000 characters; caching and replay at no extra cost; 1 million characters about 23 hours 8 minutes, checked 2 January 2027.
