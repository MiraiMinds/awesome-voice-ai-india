# Awesome Voice AI India [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of platforms, speech models, datasets, telephony, frameworks and rules for building voice AI and AI phone calls in India.

Last checked: 1 December 2026

Every link was opened on that date, and each description restates what the linked page itself says. The page text behind each line is quoted in [VERIFY.md](VERIFY.md), and the same entries are in `data/entries.json`. Entries are alphabetical within each section; nothing is ranked. Descriptions do not quote prices; the section on pricing references below links sources that do.

This list is maintained by Mirai Minds, which sells Voice Infra, one of the platforms listed. Its entries follow the same rules as everyone else's.

## Contents

- [Voice agent platforms](#voice-agent-platforms)
  - [India-focused platforms](#india-focused-platforms)
  - [Global platforms used in India](#global-platforms-used-in-india)
- [Speech models and APIs](#speech-models-and-apis)
  - [Commercial APIs](#commercial-apis)
  - [Open models](#open-models)
- [Datasets and benchmarks](#datasets-and-benchmarks)
- [Telephony](#telephony)
  - [Providers](#providers)
  - [Notes from provider docs](#notes-from-provider-docs)
  - [IVR prompt audio](#ivr-prompt-audio)
- [Frameworks and building blocks](#frameworks-and-building-blocks)
  - [Voice agent frameworks](#voice-agent-frameworks)
  - [Turn-taking and voice activity](#turn-taking-and-voice-activity)
  - [Indian-language text tools](#indian-language-text-tools)
- [Regulations and compliance](#regulations-and-compliance)
  - [Commercial calls (TRAI TCCCPR)](#commercial-calls-trai-tcccpr)
  - [Number series](#number-series)
  - [Customer tools](#customer-tools)
  - [Laws](#laws)
- [Pricing references](#pricing-references)
- [Guides and reading](#guides-and-reading)
  - [Guides](#guides)
  - [Papers](#papers)

## Voice agent platforms

Hosted platforms for building AI agents that make and answer phone calls.

### India-focused platforms

- [Bolna](https://www.bolna.ai/) - Voice AI agents for phone calls, built without code; calling campaigns in 22+ languages, Hinglish included.
- [CallMissed](https://www.callmissed.com/) - AI receptionist for Indian businesses that answers calls and WhatsApp in Hindi, English and 21 more Indian languages.
- [Convin](https://convin.ai/) - Customer-conversation platform with AI phone call agents, real-time agent assist and automated call QA.
- [Edesy](https://edesy.in/ai-voice-agent) - Platform for AI voice agents that answer and make calls in 75+ languages, including 14 Indian languages and Hinglish.
- [Exotel Voice AI Agents](https://exotel.com/products/gen-ai-voice-agents/) - Voice AI agents that run on Exotel's own licensed telephony; the page lists 30+ languages and a bring-your-own-model option.
- [Gnani.ai](https://www.gnani.ai/) - Enterprise voice agents built on speech and language models it trains in-house; 40+ languages.
- [Haptik Voice AI Agents](https://www.haptik.ai/voice-ai-agents) - Voice AI agents for inbound and outbound calls; the page cites support for 100+ languages.
- [MyOperator Voice AI Agent](https://myoperator.com/ai-voicebot-for-calls) - Voice AI agent inside MyOperator's business phone system; inbound and outbound calls in 10 languages, with handoff to a person.
- [Outpero](https://outpero.com/) - AI telecalling software: agents call new leads and work through call lists in 7 Indian languages.
- [OyeHello](https://oyehello.ai/) - AI voice agent and telecaller for calls in Hindi, Hinglish and 9 more Indian languages, plus website chat and WhatsApp.
- [Ozonetel Voice AI Agents](https://ozonetel.com/voice-ai-agents/) - Voice AI agents from the Ozonetel cloud contact-centre platform; the page cites 12+ languages.
- [Raya](https://getraya.app/) - Voice AI platform for phone conversations in Indian languages; says it runs its own telephony, in-house ASR and TTS.
- [Ringg AI](https://www.ringg.ai/) - Agents for inbound and outbound calls, WhatsApp, chat and web, in 20+ languages.
- [Sarvam Voice Agents](https://www.sarvam.ai/products/voice-agents) - Sarvam's builder for voice agents, with telephony, tools and call analytics; supports the major Indian languages.
- [Skit.ai](https://skit.ai/in/) - Voice AI for debt collection, marketing and servicing calls.
- [Smallest.ai Atoms](https://docs.smallest.ai/voice-agents/overview) - Voice agent platform on its own Pulse speech-to-text and Lightning text-to-speech; agent settings list Hindi and eight more Indian languages.
- [SquadStack](https://www.squadstack.ai/) - Voice AI agents for sales calls in nine languages: Hindi, English, Tamil, Telugu, Kannada, Marathi, Malayalam, Gujarati and Bengali.
- [Tabbly](https://www.tabbly.io/) - No-code AI voice agent platform; lists English and Indian languages such as Hindi, Tamil and Marathi.
- [TaskVox](https://taskvox.in/) - AI calling agents with a built-in lead CRM; calls in Hindi, English and 8 more Indian languages.
- [Tellco AI](https://tellco.ai/) - AI calling agents on its own Indian telephony and self-hosted models, with a built-in CRM; English, Hindi and other Indian languages.
- [Voice Infra by mirai minds](https://voice.miraiminds.co/) - AI calling agents and speech APIs (TTS, STT, LLM) in 10 Indian languages; speech recognition and the language model run on its own GPUs in India.
- [VoiceCallingAI](https://voicecallingai.com/) - No-code AI voice agents for Indian businesses in 11 languages (10 Indian plus English); data kept in India.
- [Voni AI](https://voniaicall.com/) - Inbound and outbound AI calling for businesses in Gujarat; Hindi, Gujarati and 10+ Indian languages.
- [Yellow.ai Nexus VOX](https://yellow.ai/nexus-vox/) - Enterprise voice AI agents with voice cloning; the page cites 500+ languages.

### Global platforms used in India

Platforms built for a global market. Each line notes what the platform documents about India or Indian languages.

- [Bland AI](https://www.bland.ai/) - Platform for AI phone agents that says it builds the models used on the call; its language list includes Hindi.
- [Deepgram Voice Agent API](https://deepgram.com/product/voice-agents) - One API for speech-to-text, text-to-speech and LLM orchestration; its pricing page lists India among Voice Agent regions.
- [ElevenLabs Agents](https://elevenlabs.io/india) - ElevenLabs' voice agent platform; its India page is aimed at real-time customer conversations in Indian languages.
- [Retell AI](https://www.retellai.com/) - Voice agent platform for inbound and outbound calls; its language table lists Hindi (hi-IN) and Kannada (kn-IN).
- [Synthflow](https://synthflow.ai/) - Voice agents for contact centres, BPOs and multi-location brands, sold as an annual enterprise agreement.
- [Vapi](https://vapi.ai/) - Developer platform for voice agents; free Vapi numbers are US inbound-only, so outbound calls use a number imported from a provider.

## Speech models and APIs

Speech-to-text (STT) and text-to-speech (TTS) with Indian-language support.

### Commercial APIs

- [Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/available-voices.html) - Text-to-speech; the voice list has Hindi (hi-IN) and Indian English (en-IN) voices.
- [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) - Speech-to-text; the supported-languages table lists Hindi, Bengali, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil, Telugu and Indian English.
- [Azure AI Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support) - Speech-to-text and text-to-speech; the language tables list Indian locales including Hindi, Bengali, Gujarati, Marathi, Tamil and Telugu.
- [Bhashini APIs](https://dibd-bhashini.gitbook.io/bhashini-apis/available-models-for-usage) - API documentation for Bhashini; lists the ASR, translation and TTS models on the platform, the languages each covers and who built it (AI4Bharat, IIT Madras and others).
- [Cartesia Sonic](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest) - Text-to-speech in 44 languages; the docs describe Hinglish and Romanized Hindi input.
- [Deepgram](https://developers.deepgram.com/docs/models-languages-overview) - Speech-to-text; the models and languages overview lists Hindi, Gujarati, Kannada, Marathi, Tamil and Telugu.
- [ElevenLabs](https://elevenlabs.io/docs/overview/models) - Text-to-speech and speech-to-text models; the models page lists Hindi, Gujarati, Kannada, Punjabi, Tamil, Telugu and Urdu among supported languages.
- [Gnani.ai speech APIs](https://docs.gnani.ai/api/STT/languages) - Speech-to-text (Prisma) in 9 Indian languages plus Indian English, with automatic Indic language detection; text-to-speech in 9 Indian languages plus English.
- [Google Cloud Speech-to-Text](https://docs.cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages) - Speech-to-text; the supported-languages table lists Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Assamese, Odia and Indian English.
- [Google Cloud Text-to-Speech](https://docs.cloud.google.com/text-to-speech/docs/list-voices-and-types) - Text-to-speech; the voice list covers Hindi, Bengali, Gujarati, Kannada, Malayalam, Marathi, Punjabi, Tamil, Telugu, Urdu and Indian English.
- [Plivo Koyal](https://www.plivo.com/blog/introducing-koyal-text-to-speech/) - Plivo's in-house text-to-speech for voice agents, announced 18 November 2026; 14 languages including Hindi, Bengali, Tamil, Telugu and Odia.
- [Sarvam Bulbul](https://www.sarvam.ai/apis/text-to-speech) - Text-to-speech API for Indian languages (Bulbul v3 and v4 Flash); 11 languages.
- [Sarvam Saaras](https://www.sarvam.ai/apis/speech-to-text) - Speech-to-text API (Saaras v4) for 22 Indian languages plus English, with diarization, timestamps, translation and transliteration outputs.
- [Smallest.ai Lightning and Pulse](https://smallest.ai/text-to-speech) - Lightning text-to-speech (70+ languages, including Indian Hindi voices) and Pulse speech-to-text (38+ languages).

### Open models

Weights or code you can download. Check each license before commercial use.

- [Indic Parler-TTS (AI4Bharat)](https://huggingface.co/ai4bharat/indic-parler-tts) - Text-to-speech in 20 Indic languages and English, extending Parler-TTS. Apache-2.0; gated download.
- [Indic-Speak (Bodhan AI)](https://huggingface.co/bodhan-ai/indic-speak) - Text-to-speech for 22 Indian languages and English. Open weights under a custom license (see the card); gated download.
- [Indic-TTS (AI4Bharat)](https://github.com/AI4Bharat/Indic-TTS) - Text-to-speech models and training code for languages of India, from the paper "Towards Building Text-To-Speech Systems for the Next Billion Users". MIT.
- [IndicConformer (AI4Bharat)](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) - Speech recognition for all 22 official Indian languages. MIT; download requires accepting the terms on Hugging Face.
- [IndicF5 (AI4Bharat)](https://huggingface.co/ai4bharat/IndicF5) - Text-to-speech for 11 Indian languages. MIT; gated download.
- [IndicWav2Vec (AI4Bharat)](https://github.com/AI4Bharat/IndicWav2Vec) - wav2vec 2.0 speech model pretrained on 40 Indian languages, with fine-tuning and evaluation scripts. MIT.
- [MMS (Meta)](https://huggingface.co/facebook/mms-1b-all) - Speech recognition fine-tuned on 1,162 languages, Indian languages among them; per-language TTS checkpoints such as mms-tts-hin exist too. CC BY-NC 4.0 (non-commercial).
- [SeamlessM4T v2 (Meta)](https://huggingface.co/facebook/seamless-m4t-v2-large) - Speech recognition and speech/text translation with 101 speech-input languages, including Hindi, Bengali, Tamil and Telugu. CC BY-NC 4.0 (non-commercial).
- [Shuka v1 (Sarvam)](https://huggingface.co/sarvamai/shuka-1) - Audio language model that takes speech in Indic languages directly as input. Llama 3 license.
- [svara-TTS (Kenpath)](https://huggingface.co/kenpath/svara-tts-v1) - Multilingual text-to-speech for 19 languages (18 Indic plus Indian English). Apache-2.0.
- [Veena (Maya Research)](https://huggingface.co/maya-research/Veena) - Text-to-speech for Hindi and English, including code-mixed text. Apache-2.0.
- [Whisper (OpenAI)](https://github.com/openai/whisper) - Multilingual speech recognition and translation; its language list includes Hindi, Bengali, Tamil, Telugu, Marathi and other Indian languages. MIT.

## Datasets and benchmarks

Indian-language speech data. Licenses are as stated on each page. Most AI4Bharat sets on Hugging Face ask you to accept terms before download.

- [FLEURS (Google)](https://huggingface.co/datasets/google/fleurs) - Speech benchmark in 102 languages, including Assamese, Bengali, Gujarati, Hindi, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil, Telugu and Urdu. CC BY 4.0.
- [IndicVoices (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/IndicVoices) - Natural and spontaneous speech: 23.7K hours from 51K speakers in 400+ districts and 22 languages, of which 11.2K hours are transcribed. CC BY 4.0; gated.
- [IndicVoices-R (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/indicvoices_r) - TTS-quality speech: 1,704 hours from 10,496 speakers across all 22 scheduled Indian languages. CC BY 4.0; gated.
- [Kathbath (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/Kathbath) - Read-speech ASR data from the IndicSUPERB benchmark: 1,684 hours in 12 Indian languages from 1,218 contributors in 203 districts. The card text says CC0; the Hugging Face tag says CC BY 4.0.
- [Lahaja (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/Lahaja) - Multi-accent Hindi ASR benchmark: 12.5 hours from 132 speakers in 83 districts. MIT; gated.
- [MUCS 2021: code-switching (OpenSLR 104)](https://openslr.org/104/) - Hindi-English and Bengali-English code-switched speech from the MUCS 2021 challenge. CC BY-SA 4.0.
- [MUCS 2021: multilingual (OpenSLR 103)](https://openslr.org/103/) - Hindi, Marathi and Odia train and test sets from the MUCS 2021 challenge for low-resource Indian languages; license linked on the page.
- [OpenSLR crowdsourced Indian-language sets](https://openslr.org/resources.php) - Multi-speaker recordings of native speakers of Malayalam (SLR63), Marathi (SLR64), Tamil (SLR65), Telugu (SLR66), Gujarati (SLR78) and Kannada (SLR79). CC BY-SA 4.0.
- [Rasa (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/Rasa) - Expressive TTS dataset with emotions and several speaking styles; 44 speaker-language pairs across all 22 Indian languages. CC BY 4.0; gated.
- [Shrutilipi (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/Shrutilipi) - ASR corpus mined from All India Radio news bulletins: 6,400+ hours in 12 Indian languages. CC BY 4.0; gated.
- [Svarah (AI4Bharat)](https://huggingface.co/datasets/ai4bharat/Svarah) - Benchmark of Indian-accented English: 9.6 hours from 117 speakers across 65 districts in 19 states. CC BY 4.0; gated.
- [Vaani (IISc and ARTPARK)](https://huggingface.co/datasets/ARTPARK-IISc/Vaani) - Image-prompted spontaneous speech: about 31,278 hours from 156K speakers in 165 districts, with 2,122 hours transcribed. CC BY 4.0; gated.
- [Vistaar (AI4Bharat)](https://github.com/AI4Bharat/vistaar) - 59 ASR benchmarks across Indian languages and domains, training sets with 10,700+ hours in 12 languages, and the IndicWhisper models trained on them. MIT.

## Telephony

Phone numbers, SIP trunks and audio streaming for voice agents in India.

### Providers

- [Airtel Business SIP Trunk](https://www.airtel.in/b2b/sip-trunk) - SIP trunk from Airtel; up to 30 simultaneous calls on one number.
- [Exotel AgentStream](https://developer.exotel.com/docs/agentstream/overview) - Streams live call audio from Exotel calls to your bot over WebSocket and plays the reply back into the call.
- [Knowlarity](https://www.knowlarity.com/) - Cloud telephony: virtual numbers, IVR, toll-free numbers and contact-centre software.
- [MyOperator](https://myoperator.com/) - Business phone system with virtual and toll-free numbers, IVR, call routing and call recording.
- [Ozonetel](https://ozonetel.com/) - Cloud contact centre with inbound and outbound calling, auto dialers, virtual numbers and toll-free services.
- [Plivo](https://www.plivo.com/) - Voice API, SIP trunking and a voice agent product; Indian numbers need KYC and an India data-region account.
- [Tata Tele Business Services SIP Trunk](https://www.tatatelebusiness.com/voice-services/sip-trunk-services/) - SIP trunk on one IP link carrying 20 to 1,500 simultaneous calls.
- [Twilio (India voice guidelines)](https://www.twilio.com/en-us/guidelines/in/voice) - Twilio's India page: outbound calls to India can only come from non-Indian numbers, and voice OTP is not permitted.
- [Vobiz](https://www.vobiz.ai/) - Telephony for AI voice agents: SIP trunking, phone numbers including India, and real-time audio streaming.

### Notes from provider docs

Provider documentation that explains Indian calling rules for voice agents.

- [Plivo: calling in India over SIP trunking](https://www.plivo.com/docs/voice-agents/sip-trunking/deploy/calling-in-india) - For voice agents on SIP trunks: call media must terminate on infrastructure in India, or the call fails.
- [Plivo: India calling regulations](https://www.plivo.com/docs/voice/concepts/india-calling) - Who may call within India, the media-anchoring rule and which number series (140, landline, 160) fits which call type. See also: [140-series provisioning](https://www.plivo.com/docs/voice/concepts/140-series-provisioning).

### IVR prompt audio

The audio file an IVR or PBX plays: formats, rates and converters.

- [Asterisk: audio and video capabilities](https://docs.asterisk.org/Operation/Asterisk-Audio-and-Video-Capabilities/) - Codecs and file formats Asterisk reads and writes, G.711 A-law and μ-law among them, and signed-linear files from 8 kHz to 192 kHz.
- [Exotel: greeting messages](https://developer.exotel.com/docs/call-support/call-features/greeting-message) - The greeting file Exotel takes: WAV, 8000 Hz, mono, 16-bit, up to 5 MB, best kept under 30 seconds, with an FFmpeg command to convert one.
- [ivr-audio-india](https://github.com/MiraiMinds/ivr-audio-india) - Bash script around FFmpeg that converts a recording to the file Exotel, MyOperator, Asterisk/FreePBX or a G.711 line accepts, then checks it with ffprobe. Kept by Mirai Minds. MIT.

## Frameworks and building blocks

### Voice agent frameworks

- [Asterisk AudioSocket](https://docs.asterisk.org/Configuration/Channel-Drivers/AudioSocket/) - Simple TCP protocol for streaming call audio and DTMF between Asterisk and your own service.
- [Bolna (open source)](https://github.com/bolna-ai/bolna) - Open-source code for conversational voice agents; README lists Twilio and Plivo for calls, with Exotel marked "coming soon". MIT.
- [jambonz](https://jambonz.org/) - Self-hosted voice platform that connects to SIP networks and plugs in any STT, TTS or LLM; its site notes it can run in-country.
- [LiveKit Agents](https://github.com/livekit/agents) - Framework for real-time voice agents, with Sarvam STT and TTS plugins; its turn detector supports Hindi among 14 languages. Apache-2.0. See also: [Sarvam STT plugin](https://docs.livekit.io/agents/models/stt/sarvam/), [Sarvam TTS plugin](https://docs.livekit.io/agents/models/tts/sarvam/), [turn detector](https://docs.livekit.io/agents/logic/turns/turn-detector/).
- [NVIDIA NeMo Speech](https://github.com/NVIDIA-NeMo/Speech) - Toolkit for training and serving ASR and TTS models; its multilingual MagpieTTS release lists Hindi. Apache-2.0.
- [Pipecat](https://github.com/pipecat-ai/pipecat) - Open-source framework for voice agents, with Sarvam STT and TTS services and guides for Exotel and Plivo telephony. BSD-2-Clause. See also: [Sarvam STT](https://docs.pipecat.ai/api-reference/server/services/stt/sarvam), [Sarvam TTS](https://docs.pipecat.ai/api-reference/server/services/tts/sarvam), [Exotel guide](https://docs.pipecat.ai/pipecat/telephony/exotel-websockets), [Plivo guide](https://docs.pipecat.ai/pipecat/telephony/plivo-websockets).
- [TEN Framework](https://github.com/TEN-framework/ten-framework) - Open-source framework for real-time conversational voice agents. Apache-2.0 with additional conditions (see its LICENSE).

### Turn-taking and voice activity

- [Silero VAD](https://github.com/snakers4/silero-vad) - Small voice activity detector trained on corpora covering 6,000+ languages. MIT.
- [Smart Turn](https://github.com/pipecat-ai/smart-turn) - Open turn-detection model for voice agents; supports 23 languages, including Hindi, Bengali and Marathi. BSD-2-Clause.

### Indian-language text tools

Normalization, transliteration and translation for the text around speech.

- [Indic NLP Library](https://github.com/anoopkunchukuttan/indic_nlp_library) - Python text processing for Indian languages: normalization, tokenization, script conversion, romanization. MIT.
- [IndicTrans2 (AI4Bharat)](https://github.com/AI4Bharat/IndicTrans2) - Translation models for all 22 scheduled languages of India. MIT.
- [IndicXlit (AI4Bharat)](https://github.com/AI4Bharat/IndicXlit) - Transliteration models for 21 Indic languages, useful for romanized (Hinglish-style) text. MIT.

## Regulations and compliance

Official sources. This is not legal advice: read the gazetted text and take advice for your own case.

### Commercial calls (TRAI TCCCPR)

The rules that cover promotional, service and transactional calls, including automated and AI calls.

- [TCCCPR 2018: all amendments in one text](https://www.trai.gov.in/sites/default/files/2026-11/CR_10112026.pdf) - TRAI's Telecom Commercial Communications Customer Preference Regulations (TCCCPR), the rules for commercial calls and messages, with amendments up to 2026 in one text; released 9 November 2026. TRAI notes the gazetted text prevails.
- [TCCCPR 2018: amendment 2 (February 2025)](https://www.trai.gov.in/sites/default/files/2025-02/Regulation_12022025.pdf) - Second Amendment, 12 February 2025; its explanatory memorandum routes promotional robocalls to 140-series numbers and service and transactional robocalls to the 1600 series.
- [TCCCPR 2018: amendment 3 (September 2026)](https://www.trai.gov.in/sites/default/files/2026-09/Regulation_18092026.pdf) - Third Amendment, 18 September 2026. Defines application-to-person (A2P) calls, including artificial-voice calls; senders must declare A2P calls and their caller-ID ranges to the operator in advance, or the calls count as unsolicited. See also: [TRAI press release 119/2026](https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf).
- [TCCCPR 2018: amendment 4 (November 2026)](https://www.trai.gov.in/sites/default/files/2026-11/Regulation_TCCCPR_04112026.pdf) - Fourth Amendment, 4 November 2026; regulation 35A (a termination charge on A2P calls, added by the Third Amendment) starts only from a date TRAI will notify.
- [TRAI: unsolicited commercial communication](https://www.trai.gov.in/tcccpr) - TRAI's pages for customers and senders: preference and consent registration, complaints, and principal entity, header and template registration.

### Number series

Which number series a business must call from.

- [TRAI: 140 and 1600 series clarified (July 2026)](https://trai.gov.in/sites/default/files/2026-07/PR_No91of2026.pdf) - Press release of 10 July 2026: 1600-series numbers are for service and transaction calls by BFSI-regulated entities and government; 140xx numbers are for promotional calls by any sector.
- [TRAI: 1600 series deadlines for BFSI (November 2025)](https://trai.gov.in/sites/default/files/2025-11/PR_No.135of2025.pdf) - Press release of 19 November 2025 on the direction setting dates by which RBI, SEBI and PFRDA regulated entities must move to 1600-series numbers.
- [TRAI: 1601 series for other sectors (August 2026)](https://trai.gov.in/sites/default/files/2026-08/PR_No113of2026_1.pdf) - Press release of 10 August 2026: a 1601 series for service and transactional calls outside BFSI and government, starting with utilities, courier and logistics.

### Customer tools

- [Sanchar Saathi: Chakshu](https://sancharsaathi.gov.in/sfc/) - Department of Telecommunications portal for reporting suspected fraud calls and spam.
- [TRAI DND app](https://www.trai.gov.in/portals-apps/trai-apps) - TRAI's app for customers to register and manage Do Not Disturb preferences.

### Laws

- [The Digital Personal Data Protection Act, 2023](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf) - Gazette text of India's personal data law, hosted by MeitY.
- [The Digital Personal Data Protection Rules, 2025 (PIB backgrounder)](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf) - Government backgrounder on the Digital Personal Data Protection Rules, notified on 14 November 2025.
- [The Telecommunications Act, 2023](https://www.trai.gov.in/sites/default/files/2024-09/Telecommunications_01012024.pdf) - Gazette text (No. 44 of 2023) of the law on telecom services, networks and spectrum.

## Pricing references

Descriptions in this list leave prices out. These references collect published rates, each with its source and the date it was read.

- [india-ai-calling-prices](https://github.com/MiraiMinds/india-ai-calling-prices) - Open dataset (CSV and JSON) of the per-minute prices AI calling companies publish in India, each row with its source URL and read date. Kept by Mirai Minds, one of the companies listed. CC BY 4.0.
- [Voice AI in India: published rates](https://voice.miraiminds.co/voice-ai-india) - Chart of the per-minute rates 13 platforms print, read on 30 November 2026. Published by Mirai Minds, which sells one of the platforms compared.

Each platform's own pricing page, where it has one, is in the `pricing_page_url` field of [data/entries.json](data/entries.json). We found no independent comparison of Indian AI calling prices that sources and dates each figure; the comparisons we found were published by vendors. If you know one, please open a pull request.

## Guides and reading

### Guides

- [Building for Indian Languages (Sarvam docs)](https://docs.sarvam.ai/api/getting-started/building-for-india) - Code-mixing, scripts, 8 kHz telephony audio, pronunciation control and transliteration, mapped to API settings.
- [Hinglish and Romanized Hindi (Cartesia docs)](https://docs.cartesia.ai/build-with-cartesia/capability-guides/advanced-capabilities) - How to send Hinglish and Romanized Hindi text to a TTS model, with worked examples for digits and English read-outs.
- [TRAI rules for AI calling in India](https://voice.miraiminds.co/guides/trai-rules-ai-calling-india) - DLT sender registration, 140 vs 1600 series, A2P declaration, DND, consent and DPDP, each rule dated. Published by Mirai Minds.
- [Voice AI glossary](https://voice.miraiminds.co/glossary) - Terms of voice AI and Indian calling (barge-in, endpointing, WER, μ-law, DND, TRAI rules) in plain words. Published by Mirai Minds.

### Papers

- [IndicSUPERB: A Speech Processing Universal Performance Benchmark for Indian languages](https://arxiv.org/abs/2208.11761) - Kathbath and benchmarks for six speech tasks, from ASR to language identification, in 12 Indian languages (2022).
- [IndicVoices-R: Unlocking a Massive Multilingual Multi-speaker Speech Corpus for Scaling Indian TTS](https://arxiv.org/abs/2409.05356) - Enhances noisy ASR recordings into TTS training data: 1,704 hours from 10,496 speakers in 22 Indian languages (2024).
- [IndicVoices: Towards building an Inclusive Multilingual Speech Dataset for Indian Languages](https://arxiv.org/abs/2403.01926) - First IndicVoices release (7,348 hours, 145 districts, 22 languages) and an open blueprint for collecting speech data at scale (2024).
- [LAHAJA: A Robust Multi-accent Benchmark for Evaluating Hindi ASR Systems](https://arxiv.org/abs/2408.11440) - Hindi ASR across accents: existing models score poorly, and accuracy drops for speakers from North-East and South India (2024).
- [Rasa: Building Expressive Speech Synthesis Systems for Indian Languages in Low-resource Settings](https://arxiv.org/abs/2407.14056) - Expressive TTS data in Assamese, Bengali and Tamil, and how much neutral and emotional speech a usable voice needs (2024).
- [Svarah: Evaluating English ASR Systems on Indian Accents](https://arxiv.org/abs/2305.15760) - Six open-source and two commercial English ASR systems tested on Indian-accented speech (2023).
- [Towards Building ASR Systems for the Next Billion Users](https://arxiv.org/abs/2111.03945) - 17,000 hours of raw speech in 40 Indian languages used to pretrain wav2vec-style models (2021).
- [Towards Building Text-To-Speech Systems for the Next Billion Users](https://arxiv.org/abs/2211.09536) - Compares acoustic models, vocoders and training choices for Indian-language TTS, with models for 13 languages (2022).
- [Vistaar: Diverse Benchmarks and Training Sets for Indian Language ASR](https://arxiv.org/abs/2305.15386) - The 59 Vistaar benchmarks and IndicWhisper, fine-tuned on 10.7K hours in 12 Indian languages (2023).

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md), then open a pull request. Vendors may add or correct their own entry under the same rules; please say so in the pull request.

The list is released under CC0 1.0 (see the LICENSE file). Maintained by [Mirai Minds](https://github.com/MiraiMinds). Corrections and additions are welcome by pull request.
