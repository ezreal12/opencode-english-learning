# MCP Servers for Text-to-Speech & Speech — English Learning (Korean User Perspective)

**Research date**: September 2026
**Target user**: Korean learner of English, using opencode / Claude / Cursor with MCP
**Goal**: Map the ecosystem of MCP servers that provide TTS, STT, voice cloning, and pronunciation feedback for English learning.

---

## Table of Contents

1. [Executive Summary & Recommendation](#executive-summary--best-tts-mcp-for-english-pronunciation-practice)
2. [Cloud TTS MCP Servers](#cloud-tts-mcp-servers)
   - [ElevenLabs (Official)](#elevenlabs-official-mcp)
   - [OpenAI TTS (Multiple Servers)](#openai-tts-mcp-servers)
   - [Google Cloud TTS / Chirp 3:HD](#google-cloud-tts-mcp)
   - [Microsoft Azure Speech (Foundry Tools)](#microsoft-azure-speech-mcp)
   - [Amazon Polly](#amazon-polly-mcp)
3. [Local / Offline TTS MCP Servers](#local--offline-tts-mcp-servers)
   - [Kokoro-82M (best local quality, 54 voices)](#kokoro-82m-mcp-servers)
   - [Coqui XTTS-v2 (voice cloning)](#coqui-xtts-v2-mcp)
   - [Piper ONNX (offline)](#piper-onnx-mcp-servers)
   - [Qwen3-TTS (clone + design)](#qwen3-tts-mcp)
   - [Local OS fallback (`say`/`SAPI`/`espeak`)](#local-os-fallback-mcps-say--espeak--sapi)
4. [Speech-to-Text (Whisper) MCP Servers](#speech-to-text-whisper-mcp-servers)
5. [Pronunciation-Specific MCPs (THE critical category for English learners)](#pronunciation-specific-mcps-for-english-learning)
6. [Korean / Bilingual TTS MCPs (for comparison)](#korean--bilingual-tts-mcps)
7. [Realtime Voice (OpenAI Realtime / Voicebox)](#realtime-voice)
8. [Multi-Provider Gateway MCPs](#multi-provider-gateway-mcps)
9. [General Setup Guide for English Pronunciation Practice](#general-setup-guide-for-english-pronunciation-practice)
10. [Raw URL List](#raw-url-list)

---

## Executive Summary: Best TTS MCP for English Pronunciation Practice

For a Korean learner, **the single best TTS MCP for English pronunciation practice is NOT a TTS server at all — it is `mcp-server-pronunciation` by JuhongPark** (https://github.com/JuhongPark/mcp-server-pronunciation). It combines Whisper STT, pronunciation scoring, IPA alignment, and Korean-L1-specific learner hints into one server.

For TTS *only* (i.e. listen-and-repeat, model pronunciation), the best choices are:

| Tier | Recommendation | Why |
|------|----------------|-----|
| **Free local, best quality** | Kokoro MCP (e.g. `mrfqcentic/mcp-kokoro-tts`, `mitchthestonky/claude-tts-mcp`) | 54 voices, 8 languages, British + American English, completely free, runs on CPU |
| **Best English naturalness, paid** | ElevenLabs official MCP (`elevenlabs/elevenlabs-mcp`) | Top-tier prosody, voice cloning, 32 languages, free 10k credits/month |
| **Best local voice cloning** | Coqui XTTS (`Simonlfr/mcp-coqui-tts`) | Clone any voice from 3-second sample, 16 languages including Korean |
| **All-in-one for English learning** | `mcp-server-pronunciation` | Whisper + IPA + Korean-L1 hints in one tool |
| **Cheapest cloud, decent quality** | gTTS (`ahamed-kashif/tts-mcp-server`) | Free, no API key, 60+ languages — fine for basic listening |
| **Privacy-first offline** | `Engr-FaizanAli/text-to-speech-mcp` | Uses host's built-in SAPI/say/espeak, zero network, zero API key |

**Korean learner-specific recommendation**:
1. **Primary**: `JuhongPark/mcp-server-pronunciation` (the only English-learning MCP with Korean-L1 hints)
2. **TTS for listening**: `sanastasiou/kokoro-tts-mcp` (Kokoro-82M, choose `bf_emma` for British RP or `am_michael` for American)
3. **Optional paid upgrade**: `elevenlabs/elevenlabs-mcp` for highest-fidelity English model voices

---

## Cloud TTS MCP Servers

### ElevenLabs (Official MCP)

| Field | Value |
|-------|-------|
| GitHub | https://github.com/elevenlabs/elevenlabs-mcp |
| PyPI | https://pypi.org/project/elevenlabs-mcp |
| Maintainer | ElevenLabs (official) |
| License | MIT |
| Tools | TTS, voice cloning, sound effects, music, dubbing, speech-to-text, voice changer, audio isolation |
| TTS voices | All ElevenLabs premade voices + library voices + custom voices (Rachel, Bella, Domi, Elli, Josh, Arnold, Adam, Sam, Antoni, Sarah, etc.). Multilingual v2 supports 32+ languages. |
| Quality | Highest among cloud TTS — frequently #1 on Artificial Analysis leaderboard |
| Pricing (2026) | Free: 10,000 credits/mo (~10 min audio). Starter $6/mo (30k). Creator $22/mo (121k). Pro $99/mo (600k). API: Multilingual v2/v3 $0.10/1k chars, Flash/Turbo $0.05/1k chars ([source](https://elevenlabs.io/pricing/api)) |
| Multilingual v2 Korean support | YES — `eleven_multilingual_v2` explicitly supports Korean |

**OpenCode / Claude Desktop configuration** ([README](https://github.com/elevenlabs/elevenlabs-mcp/blob/main/README.md)):

```jsonc
{
  "mcpServers": {
    "ElevenLabs": {
      "command": "uvx",
      "args": ["elevenlabs-mcp"],
      "env": {
        "ELEVENLABS_API_KEY": "<insert-api-key-here>"
      }
    }
  }
}
```

**English learning use case**: Pick a male/female American voice (e.g. `Adam`, `Rachel`) and use it as the "model" voice for shadowing practice. Clone your own voice to compare pronunciation progress over time.

**Best companion Korean MCP**: none from ElevenLabs directly, but ElevenLabs *can speak Korean* via the multilingual model — useful for bilingual comprehension drills.

---

### Other ElevenLabs MCP Variants

- **kurojs/elevenlabs-mcp-tts** (https://github.com/kurojs/elevenlabs-mcp-tts) — simpler Node.js implementation; default voice `01Sca6E8phd1rq7mKoii`, model `eleven_multilingual_v2`, Linux PulseAudio playback. ([source](https://github.com/kurojs/elevenlabs-mcp-tts))
- **carlosvidal/elevenlabs-mcp** (https://github.com/carlosvidal/elevenlabs-mcp) — Tools: `list_voices`, `text_to_speech` (max 5000 chars/call), `get_quota`.
- **fabienbutz/elevenlabs-mcp** (https://github.com/fabienbutz/elevenlabs-mcp) — 27 tools, raw `fetch()` instead of SDK because SDK produces inferior audio.
- **neomorrison/elevenlabs-mcp** (https://github.com/neomorrison/elevenlabs-mcp) — Full ElevenLabs API server, Python FastMCP + uv.
- **mamertofabian/elevenlabs-mcp-server** (https://github.com/mamertofabian/elevenlabs-mcp-server) — SvelteKit web client + SQLite history.

---

### OpenAI TTS MCP Servers

OpenAI TTS API offers 13 voices on the latest `gpt-4o-mini-tts` model (`alloy`, `ash`, `ballad`, `coral`, `echo`, `fable`, `marin`, `cedar`, `nova`, `onyx`, `sage`, `shimmer`, `verse`); the `tts-1` and `tts-1-hd` models support a smaller 9-voice subset. For best quality, OpenAI recommends `marin` or `cedar`. (Source: https://developers.openai.com/api/docs/guides/text-to-speech)

#### Pricing (July 2026, verified)
- `tts-1`: $15.00 per 1M characters
- `tts-1-hd`: $30.00 per 1M characters
- `gpt-4o-mini-tts`: $0.60 / 1M text input tokens, $12.00 / 1M audio output tokens
- Free tier: New OpenAI API accounts get $5 one-time credit (no recurring monthly free quota). Free tier rate limits: 3 RPM, 200 RPD.
- (Sources: https://developers.openai.com/api/docs/pricing ; https://knowara.com/ai-tools/voice/openai-tts-review/)

#### Top MCP server recommendations

**blacktop/mcp-tts** (https://github.com/blacktop/mcp-tts) — Multi-provider gateway. Five tools: `say_tts` (macOS local), `elevenlabs_tts`, `google_tts` (Google Gemini TTS), `openai_tts`, `sixtydb_tts`. All 10 OpenAI voices (`alloy`, `ash`, `ballad`, `coral`, `echo`, `fable`, `nova`, `onyx`, `sage`, `shimmer`, `verse`). Three OpenAI models: `gpt-4o-mini-tts` (default), `tts-1`, `tts-1-hd`. Custom voice instructions via `OPENAI_TTS_INSTRUCTIONS`. Sequential TTS by default. Free-tier ElevenLabs keys only get premade voices.

```bash
claude mcp add say \
  -e GOOGLE_AI_API_KEY=your_key \
  -e ELEVENLABS_API_KEY=your_key \
  -e OPENAI_API_KEY=your_key \
  -- mcp-tts
```

**JosefGold/tts-mcp** (https://github.com/JosefGold/tts-mcp) — Pure OpenAI focus, Python. Default model `gpt-4o-mini-tts`. Tools: `speak` (model-tunable, queue-based, blocking/non-blocking playback). Requires PortAudio. ([source](https://github.com/JosefGold/tts-mcp))

**yossato/openai-tts-mcp-server** (https://github.com/yossato/openai-tts-mcp-server) — Streaming playback, presets management.

**kristofferv98/MCP_tts_server** (https://github.com/kristofferv98/MCP_tts_server) — Unified Kokoro + OpenAI TTS. OpenAI voices: `alloy`, `ash`, `ballad`, `coral`, `echo`, `fable`, `nova`, `onyx`, `sage`, `shimmer`. Default model `gpt-4o-mini-tts`. Natural-language voice customization supported.

**ybouhjira/claude-code-tts** (https://github.com/ybouhjira/claude-code-tts) — Go-based plugin. 6 voices: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`. Worker-pool queue. Deterministic auto-speak via Stop hook. macOS (afplay), Linux (mpv/ffplay/mpg123), Windows (PowerShell).

**nakamurau1/tts-mcp** (https://mcp.directory/servers/openai-tts) — CLI + MCP modes. npx available.

**Other OpenAI TTS-only servers**:
- `slot181/tts-mcp` — CLI + MCP for OpenAI TTS
- yossato/openai-tts-mcp-server, mcp-cursor-tts (https://pypi.org/project/mcp-tts/) — Cursor-focused, 9 voice presets including NYC cabbie and chill surfer for character practice

**English learning use case**: `marin` or `cedar` voice for natural narration; `onyx` for male, `nova` for female conversational American English. Drive with custom instructions: `"speak slowly and clearly, with neutral American English, suitable for a Korean learner to shadow"`.

---

### Google Cloud TTS MCP

**that-lucas/tts-mcp** (https://github.com/that-lucas/tts-mcp) — Profile-driven Google Cloud TTS MCP. Locked-per-profile voice/language/model/format — agent only controls text + speed + pitch.

```jsonc
{
  "mcp": {
    "speech": {
      "type": "local",
      "command": ["tts-mcp", "--profile", "opencode"],
      "enabled": true,
      "timeout": 120000
    }
  }
}
```

```json
{
  "default_profile": "opencode",
  "profiles": {
    "opencode": {
      "voice": "en-US-Chirp3-HD-Fenrir",
      "language": "en-US",
      "model": "models/chirp3-hd",
      "format": "wav",
      "speaking_rate": 1.0,
      "pitch": 0.0
    }
  }
}
```

#### Available voices (July 2026)

**Chirp 3:HD (premium, GA, $30/1M chars)** — Generative voices with strong emotional resonance. Names drawn from astronomy: Aoede, Charon, Fenrir, Kore, Leda, Orus, Puck, Zephyr, Algieba, Alnilam, Autonoe, Callirrhoe, Despina, Enceladus, Erinome, Gacrux, Iapetus, Laomedeia, Pulcherrima, Rasalgethi, Sadachbia, Sadaltager, Schedar, Sulafat, Umbriel, Vindemiatrix, Zubenelgenubi. ([source: Google docs](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd))

**WaveNet / Neural2** — Classic neural voices for en-US, en-GB, en-AU, en-IN etc. (`en-US-Neural2-A`, …J, …L through …R`). Studio voices for premium long-form.

#### Pricing summary (verified July 2026)
| Tier | Price | Free tier |
|------|-------|-----------|
| Standard | $4 / 1M chars | 4M chars/mo |
| WaveNet | $4 / 1M chars | 1M chars/mo |
| Neural2 | $16 / 1M chars | 1M chars/mo |
| Chirp 3: HD | $30 / 1M chars | 1M chars/mo |
| Studio | $160 / 1M chars | 100K chars/mo |

(Sources: https://cloud.google.com/text-to-speech/pricing ; https://texttolab.com/blog/google-cloud-tts-pricing)

#### Blacktop `mcp-tts` exposes `google_tts` tool
Uses Google Gemini TTS (not the Cloud TTS API directly) when `GOOGLE_AI_API_KEY` or `GEMINI_API_KEY` is set. Different from Cloud TTS but same MCP tool shape.

**English learning use case**: `en-US-Neural2-J` (male) or `en-US-Neural2-F` (female) for free tier practice. Chirp 3:HD `Fenrir` (male) or `Kore` (female) for premium natural-sounding shadowing.

---

### Microsoft Azure Speech MCP

#### Official: Azure MCP Server
https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/ai-services-speech

Two tools: `speech stt recognize` (STT) and `speech tts synthesize` (TTS).

```bash
"Convert the text 'Hello, this is a pronunciation practice' to speech using endpoint https://myservice.cognitiveservices.azure.com/ and save to output.wav"
```

Required parameters: Endpoint, Text, Output file path. Optional: Language (`en-US`), Voice (`en-US-JennyNeural`), Format (`Riff24Khz16BitMonoPcm`, `Audio24Khz96KBitRateMonoMp3`, `Ogg16Khz16BitMonoOpus`).

#### Pricing (2026)
- **0.5 million characters free per month** for Neural TTS (across all neural voices) — better than AWS free tier but less generous than Google
- Neural: per 1M characters (volume tiers: 0–80M, 80M–400M, 400M–2B, 2B+)
- HD voices, AOAI voices, Custom Neural Voice, Personal Voice billed separately
- (Source: https://azure.microsoft.com/en-us/pricing/details/speech/)

#### Voice catalog (highlights)
**en-US**: `en-US-JennyNeural` (female, 14 styles including `assistant`, `cheerful`, `newscast`, `whispering`, `hopeful`, `friendly`, `sad`). `en-US-AriaNeural` (female, 15 styles). `en-US-GuyNeural` (male). `en-US-DavisNeural` (male). `en-US-JennyMultilingualNeural` (multilingual — speaks en, de, es, fr, it, ja, ko, pt, zh). HD versions: `en-US-Jenny:DragonHDLatestNeural`, `en-US-Aria:DragonHDLatestNeural`.

(Sources: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support ; https://github.com/MicrosoftDocs/azure-ai-docs/blob/main/articles/ai-services/speech-service/includes/language-support/tts.md)

**en-GB**: `en-GB-RyanNeural`, `en-GB-SoniaNeural`. **en-AU**: `en-AU-NatashaNeural`, `en-AU-WilliamNeural`. **en-IN**: `en-IN-NeerjaNeural`, `en-IN-PrabhatNeural`.

Visemes (lip-sync poses) are supported on `en-US` neural voices — useful if paired with an avatar/face for app integration.

#### Third-party Azure Speech MCP
**sheikkinen/ms-tts** (https://github.com/sheikkinen/ms-tts) — Node.js proxy. Languages en-US, fi-FI, es-ES, de-DE, fr-FR, sv-SE. Auto-selects optimal voice per language.
```json
{"mcpServers":{"audio-tts":{"command":"node","args":["/path/to/mcp-server.mjs"],"env":{"AZURE_SPEECH_KEY":"your-key","AZURE_SPEECH_REGION":"westeurope"}}}}
```

**English learning use case**: `en-US-JennyNeural` with style `newscast` for clear neutral American narration. `en-GB-RyanNeural` for British accent exposure.

---

### Amazon Polly MCP

#### Pricing (us-east-1, July 2026)
| Tier | Price | Free tier |
|------|-------|-----------|
| Standard | $4.00 / 1M chars | 5M chars/mo for 12 months |
| Neural | $16.00 / 1M chars | 1M chars/mo for 12 months |
| Long-Form | $100.00 / 1M chars | 500K chars/mo for 12 months |
| Generative | $30.00 / 1M chars | 100K chars/mo for 12 months |

(Sources: https://aws.amazon.com/polly/pricing/ ; https://aws.amazon.com/polly/faqs/)

**Critically**, Polly's free tier expires after 12 months — for permanent free TTS, Google Cloud TTS is better. Polly gives you 100% unlimited replay of cached speech at no extra cost (great for repeated listening practice).

#### English voices (highlights)
American English: `Joanna` (female, neutral), `Matthew` (male), `Salli` (female), `Kimberly` (female), `Kendra` (female), `Justin` (male, child), `Joey` (male). British English: `Emma` (female), `Brian` (male), `Amy` (female). Australian English: `Russell` (male), `Nicole` (female). Neural2 versions of each. Generative engine adds expressive conversational delivery.

#### MCP servers

**sbbhimji/tts-mcp-server** (https://github.com/sbbhimji/tts-mcp-server) — Direct Polly integration via AWS CLI Agent Orchestrator. Voices Joanna, Matthew, Salli explicitly mentioned. Python 3.8+, `uv` runner.

**MCPBridge Amazon Polly** (https://mcpbridge.org/mcp/amazonaws-com-polly/) — Auto-generated from OpenAPI spec; 9 endpoints mapped. Uses `@modelcontextprotocol/server-openapi`. Spec source: `https://api.apis.guru/v2/specs/amazonaws.com/polly/2016-06-10/openapi.json`. README notes: "Amazon Polly API requires no authentication credentials" — but you must configure AWS IAM with `polly:SynthesizeSpeech` permissions, scoped to least-privilege.

```json
{
  "mcpServers": {
    "amazonaws-com-polly": {
      "command": "npx",
      "args": ["-y","@modelcontextprotocol/server-openapi","https://api.apis.guru/v2/specs/amazonaws.com/polly/2016-06-10/openapi.json"],
      "env": {"AMAZON_POLLY_API_KEY": "your_amazon_polly_api_key"}
    }
  }
}
```

**blacktop/mcp-tts** also has an `elevenlabs_tts`, `openai_tts`, `google_tts`, `say_tts`, and historically has had `sixtydb_tts` — but no first-party Polly tool.

**Zapier MCP** (https://zapier.com/mcp/amazon-polly) — Polly via Zapier; surface-level TTS tool only ("Speak Text" action).

**English learning use case**: `Joanna` (neutral female American) or `Matthew` (warm male American) on the **Generative** engine for the most natural prosody. Use **SSML** `<prosody rate="slow">` to slow speech for shadowing.

---

### Cartesia MCP

**cartesia-ai/cartesia-mcp** (https://github.com/cartesia-ai/cartesia-mcp/) — Cartesia's Sonic TTS (ranked #1 for naturalness, sub-90ms latency, 44 languages). Tools: `text_to_speech`, `speech_to_text`, `list_voices`, `clone_voice`, `localize_voice`, pronunciation dictionaries, `voice_change`.

**English learning use case**: Sonic's pronunciation-dictionary tools let you fix custom pronunciation (great for teaching trilled Rs, th-sounds, or names). Voice cloning from 3-second samples — Korean learner can clone a native speaker's voice for comparison.

---

## Local / Offline TTS MCP Servers

### Kokoro-82M MCP Servers

Kokoro-82M is currently the highest-quality small TTS model: 82M parameters, Apache 2.0, ranked #1 in TTS Arena, ~312 MB download, runs on CPU, supports 9 languages and ~54 voices. ([HuggingFace](https://huggingface.co/hexgrad/Kokoro-82M))

#### Voice catalog (built-in)
**American English (af_, am_)**
- Female: `af_heart` (default), `af_bella`, `af_nicole`, `af_nova`, `af_sarah`, `af_sky`
- Male: `am_adam`, `am_echo`, `am_eric`, `am_liam`, `am_michael`
**British English (bf_, bm_)**
- Female: `bf_emma`, `bf_isabella`
- Male: `bm_george`, `bm_lewis`
**Other languages**: Spanish (ef_, em_), French (ff_), Hindi (hf_, hm_), Italian (if_, im_), Japanese (jf_, jm_), Portuguese (pf_, pm_), Mandarin (zf_).

**Voice blending** (advanced): mix voices with ratios, e.g. `af_bella(2)+af_sky(1)` or `am_adam(3)+bf_emma(1)+bf_isabella(1)`.

#### Recommended Kokoro MCP servers

**sanastasiou/kokoro-tts-mcp** (https://github.com/sanastasiou/kokoro-tts-mcp) — Best production-quality: 100-300ms latency with GPU acceleration, voice blending, seamless Claude Desktop integration. Docker-image available ([ghcr.io/remsky/kokoro-fastapi](https://github.com/remsky/kokoro-fastapi)) runs the OpenAI-compatible API at `http://localhost:8880`. ([source](https://github.com/sanastasiou/kokoro-tts-mcp))

```bash
docker run -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:latest
```
```json
{
  "mcpServers": {
    "claude-voice-tts": {
      "command": "uv",
      "args": ["--directory","/home/USERNAME/.local/share/claude-code-voice-mcp-server","run","claude-voice-mcp"],
      "env": {"KOKORO_BASE_URL": "http://localhost:8880"}
    }
  }
}
```

**mrfqcentic/mcp-kokoro-tts** (https://github.com/mrfqcentic/mcp-kokoro-tts) — Standalone Python server; no Docker required. `uvx mcp-kokoro-tts` runs it. Auto-provisions Kokoro weights + spaCy `en_core_web_sm` on first start. ([@pypi/mcp-kokoro-tts](https://pypi.org/project/mcp-kokoro-tts/))

```json
{
  "mcpServers": {
    "mcp-kokoro-tts": {
      "command": "uvx",
      "args": ["mcp-kokoro-tts"],
      "env": {"TTS_VOICE": "af_heart"}
    }
  }
}
```

**ross-sec/kokoro_mcp_server** (https://github.com/ross-sec/kokoro_mcp_server) — Pure TypeScript (no Python deps). Default `af_heart`. SSE + stdio transports.

**mitchthestonky/claude-tts-mcp** (https://github.com/mitchthestonky/claude-tts-mcp) — Auto-speak mode (Claude reads every reply). Mute/unmute toggle. 54 voices across 8 languages.

**ard1102/kokoro-tts-mcp-server** (https://github.com/ard1102/kokoro-tts-mcp-server) — Docker-ready, stdio + HTTP modes. Tools: `generate_speech`, `list_voices`, `play_audio`, `check_tts_status`.

**ramonamg17/kokoro-tts-mcp** (https://github.com/ramonamg17/kokoro-tts-mcp) — Wraps the kokoro-fastapi container. Multilingual: en, pt-br, es, fr, de, it, ja, ru.

**giannisanni/kokoro-tts-mcp** (https://github.com/giannisanni/kokoro-tts-mcp) (also listed on Glama https://glama.ai/mcp/servers/giannisanni/kokoro-tts-mcp) — Single tool `generate_speech(text, voice, speed, save_path, play_audio)`.

**aparsoft/kokoro-mcp-server** (https://github.com/aparsoft/kokoro-mcp-server/) — TTS toolkit with librosa audio enhancement, batch processing, voice packs.

**hammeiam/koroko-speech-mcp** (https://github.com/hammeiam/koroko-speech-mcp) — Listed on awesome-mcp-servers.

**English learning use case**: `bf_emma` for British RP female, `am_michael` for American male, `af_heart` for default warm female. Voice-blend `af_bella(2)+af_sky(1)` for a custom accent. Phonemization goes through `espeak-ng` (good for `th`, `r`, vowel purity).

---

### Coqui XTTS-v2 MCP

**Simonlfr/mcp-coqui-tts** (https://github.com/Simonlfr/mcp-coqui-tts) — Only first-party Coqui XTTS MCP server. Tools: synthesize, clone voice from audio sample (5–10 sec), chunk-long-text. Multilingual models `tts_models/multilingual/multi-dataset/xtts_v2` and `your_tts`.

#### XTTS-v2 supported languages (16)
Arabic, Chinese (zh-cn), Czech, Dutch, English, French, German, Hindi, Hungarian, Italian, Japanese, **Korean**, Polish, Portuguese, Russian, Spanish, Turkish. (Source: https://coqui-tts.readthedocs.io/en/latest/models/xtts.html)

#### Features
- Voice cloning from a single 3-second WAV
- Cross-language voice cloning (clone a native English speaker and have them speak Korean)
- 24kHz output
- <200ms streaming latency
- Fine-tuning support

#### Pricing & License
**XTTS-v2 is licensed for non-commercial use only** (Coqui Public Model License / CPML). Commercial users must purchase a separate license from Coqui. ([Source: https://docs.pipecat.ai/api-reference/server/services/tts/xtts](https://docs.pipecat.ai/api-reference/server/services/tts/xtts))

#### Configuration
```bash
pip install coqui-tts[server]
tts-server --model_name tts_models/multilingual/multi-dataset/xtts_v2 --language_idx en
# Web UI on http://localhost:5002
# OpenAI-compatible /v1/audio/speech endpoint
```

```json
{
  "mcpServers": {
    "coqui-tts": {
      "command": "uv",
      "args": ["--directory","/path/to/mcp-coqui-tts","run","server.py"]
    }
  }
}
```

**English learning use case**: Clone a native English speaker's voice from a 10-second clip and have them speak English sentences for listening practice. Korean support means you can also clone a Korean teacher's voice for grammar examples.

**Reference**: clusterzx/coqui-tts-local-server (https://github.com/clusterzx/coqui-tts-local-server) — OpenAI-compatible HTTP server wrapping XTTS-v2. 16 languages. Hot/Cold worker architecture. Standard voices: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`.

---

### Piper ONNX MCP Servers

Piper VITS ONNX models, fast local CPU inference. English voices from [Piper voice library](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/VOICES.md).

**nizovtsevnv/piper-mcp-server** (https://github.com/nizovtsevnv/piper-mcp-server) — Rust binary. Single tool `synthesize`. Returns base64 OGG/Opus audio. Native audio encoding (no ffmpeg). Auto IPA phonemization via espeak-ng. Optional CUDA. Dual transport: stdio + HTTP with Bearer auth.

**trulander/piper-tts-mcp** (https://github.com/trulander/piper-tts-mcp) — HTTP-only. Tools: `speak`. Returns JSON with `audio_url`, size, format. Auto-downloads models. LRU caching of last 3 audio files. Default model: `ru_RU-denis-medium`.

**CryptoDappDev/piper-tts-mcp** (https://github.com/CryptoDappDev/piper-tts-mcp) — Python. Default voice `en_GB-cori-high` (British English female). Tools: `speak` with `speaker_id`, `length_scale`, `noise_scale`, `volume`. Docker-packaged.

**English learning use case**: Lightweight, low-resource. Good for old laptops or for streaming many short sentences (vocabulary flashcards, drill mode). High-quality British female `en_GB-cori-high` is a great RP model voice.

---

### Qwen3-TTS MCP Servers

Alibaba Qwen3-TTS (1.7B params) — voice synthesis, cloning, design. 10 languages, 9 premium speaker voices. ([source: qwen3-tts docs](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice))

**Voice presets** (`*CustomVoice` checkpoint)
| Language | Speakers |
|----------|----------|
| English | Ryan, Aiden, Ethan, Chelsie, Serena, Vivian |
| Chinese | Vivian, Serena, Uncle_Fu, Dylan, Eric |
| Japanese | Ono_Anna |
| **Korean** | **Sohee** |

#### MCP servers

**Allen-han21/qwen3-tts-mcp** (https://github.com/Allen-han21/qwen3-tts-mcp) — Korean-friendly README. Tools: `tts_speak`, `tts_design` (e.g. "차분한 영국 내레이터"), `tts_clone` (5-10 sec sample), `tts_voices`, `tts_interview`.

**darkautism/qwen3-tts** (https://github.com/darkautism/qwen3-tts) — Single Go binary. CLI, OpenAI-compatible HTTP API, MCP stdio bridge. Models auto-download from HuggingFace.

**hz1ulqu01gmnZH4/qwen3-tts-mcp** (https://github.com/hz1ulqu01gmnZH4/qwen3-tts-mcp) — Python `fastmcp` server. Tools: `speak`, `clone_voice`. Requires CUDA GPU.

**laixiao/qwen3-tts-skill** (https://github.com/laixiao/qwen3-tts-skill) — Another variant.

**clawhub/qwen-tts** (npm) — Qwen3-TTS-12Hz-1.7B-CustomVoice under Claude skill ecosystem.

**English learning use case**: Use `Serena` (English female), `Ethan` (English male) for natural narration. `Sohee` for Korean accent reference. Voice cloning from any 5-10 second sample.

**Note**: Requires CUDA GPU (~4 GB VRAM); not viable on a basic laptop.

---

## Speech-to-Text (Whisper) MCP Servers

### Top Whisper MCP servers

**bitfarer/whisper-mcp** (https://github.com/bitfarer/whisper-mcp) — Whisper.cpp + faster-whisper. Auto-detects GPU, falls back to CPU. Default model `large-v3-turbo`. Tools: `transcribe`, `get_model_info`. Multi-format audio (mp3, wav, m4a, webm). Word-level timestamps optional. ([source](https://github.com/bitfarer/whisper-mcp))

**SmartLittleApps/local-stt-mcp** (https://github.com/SmartLittleApps/local-stt-mcp) — Apple Silicon optimized (15x realtime on M1/M2/M3/M4). whisper.cpp + ffmpeg for format conversion. Optional Pyannote.audio for speaker diarization (free with HF token). Tools: `transcribe`, `transcribe_long`, `transcribe_with_speakers`, `list_models`, `health_check`, `version`.

**jwulff/whisper-mcp** (https://github.com/jwulff/whisper-mcp) — Lightweight whisper.cpp wrapper. Model choices: `tiny.en`, `base.en` (default), `small.en`, `medium.en`, `large`. Pairs with [apple-voice-memo-mcp](https://github.com/jwulff/apple-voice-memo-mcp) for full voice memo loop.

**samihalawa/insanely-fast-whisper-mcp** (https://github.com/samihalawa/insanely-fast-whisper-mcp) — Whisper + Flash Attention 2. Models `openai/whisper-large-v3` (default), `distil-whisper/large-v2` (2x faster, recommended). Optional HF token for Pyannote speaker diarization. Tools: `transcribe`, `transcribe_with_diarization`, `get_supported_models`. ([source](https://github.com/samihalawa/insanely-fast-whisper-mcp))

**whisper-mcp-server (crates.io)** (https://crates.io/crates/whisper-mcp-server) — Rust binary. Native audio decoding (WAV, OGG/Opus, MP3/FLAC/AAC/Vorbis — no ffmpeg). Auto 16kHz mono resampling. HTTP transport + Bearer auth + session IDs. Language override per request.

**ZahiriNatZuke/whisper-transcribe-mcp** (https://github.com/ZahiriNatZuke/whisper-transcribe-mcp) — Backend-agnostic. Faster-whisper local (offline) OR OpenAI Whisper API (cloud). Auto-falls-back if no API key.

**mfleurival/whisper-mcp-v2** (https://github.com/mfleurival/whisper-mcp-v2) — OpenAI Whisper API only. Multiple response formats (`json`, `text`, `srt`, `vtt`, `verbose_json`). Adjustable temperature.

**@clawbow/mcp-whisper** (https://www.npmjs.com/package/@clawbow/mcp-whisper) — Three backends: OpenAI API, whisper-cli (Python), whisper.cpp server. Auto-detects available backend. Env vars: `OPENAI_API_KEY`, `WHISPER_PROVIDER` (`openai`/`local`/`whisper-cli`/`auto`).

**English learning use case**: Whisper `large-v3` or `large-v3-turbo` for highest Korean-accented English accuracy. `base.en` for low-resource machines. Speaker diarization for conversation-pair practice.

---

## Pronunciation-Specific MCPs for English Learning

This is the most important section for a Korean learner.

### JuhongPark/mcp-server-pronunciation (RECOMMENDED PRIMARY)

**GitHub**: https://github.com/JuhongPark/mcp-server-pronunciation
**PyPI**: https://pypi.org/project/mcp-server-pronunciation/  (v0.3.0)
**Glama**: https://glama.ai/mcp/servers/JuhongPark/mcp-server-pronunciation

**Why this stands out**: it is the ONLY MCP server I found that targets *pronunciation feedback for English learners* in general, and explicitly ships **Korean-L1 pronunciation-pattern hints**. (Source: https://github.com/JuhongPark/mcp-server-pronunciation)

#### Tools
| Tool | Purpose |
|------|---------|
| `converse` | (primary) record + transcribe + quick feedback + assistant guidance |
| `practice` | drill — record user reading a specific reference sentence, return detailed assessment |
| `quick_practice` | pick a random sentence (phoneme focus + difficulty) and drill it |
| `retry` | re-record last sentence; compare against previous attempt |
| `suggest_sentence` | suggest a practice sentence (focus = `th` / `f_v` / `r_l` / `vowels` / `general`; difficulty = beginner / intermediate / advanced) |
| `record` | raw audio recording + WAV saving |
| `assess` | detailed analysis of an existing WAV (with full drill pipeline if reference text given) |
| `check_mic` | list audio input devices |

#### Pipeline
1. Mic capture via PyAudio / sounddevice
2. faster-whisper local transcription (default `base.en`, ~150 MB)
3. Needleman-Wunsch word alignment vs reference sentence
4. CMUdict phoneme-sequence diff — per-word expected vs produced IPA
5. **Learner-profile hints** — current rule pack includes Korean-L1 patterns:
   - `r/l` confusion (라면/lalam)
   - `th` → `s` substitution
   - Final cluster deletion
   - Intrusive onset vowel
6. Minimal-pair drills (e.g., for `r/l`: rice vs lice, rocker vs locker)
7. Prosody checks: word stress placement, sentence-final rising intonation on declaratives, intra-clause hesitation pauses

#### Optional `[phoneme]` extra
```
pip install 'mcp-server-pronunciation[phoneme]'
```
- Adds wav2vec2 CTC forced alignment to mitigate Whisper bias on rare proper nouns / domain terms
- ~200 MB of torch CPU wheels, ~360 MB weights downloaded from PyTorch Hub
- Verifies which reference words the user *actually* produced, not what Whisper's decoder rewrote them as
- Catches false positives that Whisper mis-transcribes
- Runs CPU-only by default, int8 quantized (~95 MB RAM)

#### Requirements
- Python 3.11+
- Working microphone
- ~150 MB disk for `base.en` Whisper model (or up to `large-v3` if you want max accuracy for Korean accents)
- ~360 MB more for `[phoneme]` extra
- Uses `mcp>=1.2` Python SDK, targets MCP spec `2025-06-18`

#### Usage examples (from README)
```
You: "Give me a sentence to practice with 'th' sounds."
Assistant (calls suggest_sentence focus=th): "Try this: The three brothers thought thoroughly about their future."
You: "Record me reading it."
Assistant (calls practice): returns alignment table, per-word confidence, phoneme issues, prosody notes.
```

```
You: "Let's have a voice chat. I'll ask about the weekend. Use the converse tool."
Assistant (calls converse): records, transcribes, notes irregular-verb errors.
Assistant replies: "Oh nice — what kind of apples did you **buy**? And by the way, the past tense of 'buy' is 'bought' — I noticed it."
```

#### Privacy
- Local-only. Audio never leaves the machine
- Whisper weights downloaded once from HuggingFace; wav2vec2 weights from PyTorch Hub
- No telemetry. No analytics
- Temp WAVs auto-deleted on server exit (override with `MCP_PRONUNCIATION_AUDIO_RETENTION=keep`)

#### Caveats (from the project itself)
- "Pronunciation feedback remains an experimental coaching signal"
- Bugs, runtime errors, inaccurate transcripts, inaccurate feedback, platform-specific recording issues can still occur
- Not a clinical / standardized-test / employment assessment
- Korean-L1 hints are rule-based; can miss errors or over-trigger on ASR mistakes
- Planned to use Speechocean762 (CC BY 4.0) for benchmark-backed scoring

**Why this is uniquely well-suited for a Korean learner**: Korean has well-documented L2 English phoneme interference (ㄹ /r/l/, ㅅ /s/ for English /θ/, final consonant simplification, epenthesis). This MCP ships those specific rule-packs out of the box and combines them with phoneme-level alignment, which you would otherwise have to bolt together from Whisper + a phoneme analysis tool yourself.

---

### fasuizu-br/speech-ai-examples

**GitHub**: https://github.com/fasuizu-br/speech-ai-examples — Speech AI MCP server with pronunciation assessment (phoneme-level scoring, 17 MB model, < 300 ms latency), TTS, and STT. 8 tools for AI agents building language learning, accessibility, and voice applications. (Source: [TensorBlock awesome list](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/multimedia-processing.md))

### Chivox MCP (commercial, hosted)

**Site**: https://www.chivox.com/en/products/mcp-server — Hosted MCP server for pronunciation scoring at the phoneme level. Mandarin tones + English (en-US, en-GB, en-AU) rubrics aligned with IELTS, TOEFL, Cambridge YLE, K-12 reading assessments. 16 assessment tools.

Returns deterministic JSON shape (same audio+reference → same fields). Tools accept `audio_url` or `audio_base64` (mp3, wav, ogg, m4a, aac, pcm). Each call returns `{overall, accuracy, pron, fluency, details[].phone[]}`. For English mispronunciations `phoneme_error: { expected, actual }` is included.

(Note: this is a commercial product. Pricing not published.)

**English learning use case**: Same role as JuhongPark MCP but commercial, exam-grade rubrics, Mandarin-first (very useful if learning Mandarin for cross-reference).

### Other pronunciation-related MCP servers

**mcai/podcast-tts-mcp** — Multilingual podcast conversations with alternating male and female voices via Microsoft Edge TTS. ([TensorBlock awesome list](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/multimedia-processing.md))

**vidau-ai/asr_mcp_server** — Whisper ASR + TTS speech synthesis. ([TensorBlock awesome list](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/multimedia-processing.md))

---

## Korean / Bilingual TTS MCPs

These are useful for *comparison* (Korean ↔ English) or for self-monitoring Korean pronunciation if a learner is also working on Korean presentation skills.

### feedingstick321-maker/cosyvoice2-ko-sft-mcp

**Glama**: https://glama.ai/mcp/servers/feedingstick321-maker/cosyvoice2-ko-sft-mcp — Local MCP server for CosyVoice2 (0.5B params, FunAudioLLM/CosyVoice2-0.5B base + Korean SFT, Epoch 3 weights from `sonselfa/CosyVoice2-KO-SFT-v6-epoch3`). Korean prosody-styled speech synthesis on the user's PC (no central inference server).

- **Hardware**: Targets ~12 GB VRAM GPU (works on RTX 3060 12 GB; comfortable on RTX 5060 Ti 16 GB)
- **Privacy**: synthesis text + reference audio never sent to external TTS API
- **Tools**: `prepare_model`, `register_voice`, `synthesize` (registered voice), `synthesize_zero_shot`
- **Offline after setup**: `HF_HUB_OFFLINE=1` after model is cached
- **Pin-verified**: Korean weights pinned to HF commit `f8d5c2f4732e5248467d2945208f7e5056305818`, SHA-256 verified

```bash
codex mcp add cosyvoice-ko -- "$PWD\.venv\Scripts\cosyvoice-ko-mcp.exe"
claude mcp add --transport stdio --scope user cosyvoice-ko -- "$PWD\.venv\Scripts\cosyvoice-ko-mcp.exe"
```

```
Agent request: cosyvoice-ko의 teacher 음성으로 다음 문장을 합성하고 WAV 경로를 알려줘:
"오늘 회의는 오후 세 시에 시작합니다."
```

### Allen-han21/qwen3-tts-mcp (Korean voice)

**GitHub**: https://github.com/Allen-han21/qwen3-tts-mcp — Already covered above under Qwen3-TTS. Notable Korean capability: voice preset `Sohee` is included in the `*CustomVoice` checkpoint. Korean README. Tools: `tts_speak`, `tts_design`, `tts_clone`, `tts_voices`, `tts_interview`.

### daewooki/tts-mcp-server (remote OpenAI TTS, Korean instructions)

**GitHub**: https://github.com/daewooki/tts-mcp-server — Korean-language README; remote MCP server (SSE transport) wrapping OpenAI TTS for Korean users. Configured at `http://YOUR_SERVER_IP:8080/sse`. Bearer token `tts-mcp-token-2025`. Test: "안녕하세요를 음성으로 변환해주세요", "Hello world를 nova 음성으로 변환해주세요".

### jeonghyeon-net/voice-mcp-demo (Apple Silicon voice assistant)

**GitHub**: https https://github.com/jeonghyeon-net/voice-mcp-demo — Claude Code voice conversation demo. STT = MLX Whisper (Apple Silicon), TTS = Kokoro (multilingual: ja, en, zh). VAD = Silero VAD + RMS dual filter.

Tools: `listen()` (record mic — Korean hardcoded), `speak(text)` (Japanese TTS — hardcoded output), `listen_fixed(duration)`.

Kokoro language codes:
| Code | Language |
|------|----------|
| `a` | American English |
| `b` | British English |
| `j` | Japanese |
| `z` | Mandarin |
| `k` | Korean (note: README says Kokoro 82M does NOT actually support Korean well) |

README's note: "Kokoro 82M은 한국어 TTS를 지원하지 않습니다. 한국어 음성 출력이 필요하면 다른 TTS 엔진(Edge TTS, Google TTS 등)을 사용하세요." For Korean use, use Edge TTS / Google TTS instead.

### Other Korean-related

- **Krekun/mcp-voicevox** — VoiceVox (Japanese) MCP server; not Korean, but useful cross-reference if a learner also studies Japanese.
- **felores/narrate** (https://github.com/felores/narrate) — Multi-provider TTS gateway; Korean requires `GEMINI_API_KEY` since Gemini TTS supports Korean.

### Verdict on Korean TTS MCPs for English learners

None of the Korean-focused MCPs are necessary for *English* learning, but they are useful if you want to:
- Compare your Korean accent to native Korean model voices
- Practice English ↔ Korean switching (code-switching exercises)
- Build a bilingual study corpus (read English L1 news + Korean L2 translation)

---

## Realtime Voice

### OpenAI Realtime API (not strictly MCP, but tight integration)

**Docs**: https://developers.openai.com/api/docs/guides/realtime-mcp

The OpenAI Realtime API can call remote MCP servers itself. Set `tools: [{ type: "mcp", server_url: "https://...", allowed_tools: [...] }]` in `session.update` or `response.create`. Built-in voices: `alloy`, `ash`, `ballad`, `coral`, `echo`, `sage`, `shimmer`, `verse`, `marin`, `cedar` (OpenAI recommends `marin` / `cedar` for best quality). ([source](https://developers.openai.com/api/docs/guides/realtime-conversations))

This means any MCP server listed in this document can be plugged into a voice conversation agent. English learning pattern:

```javascript
{
  "type": "session.update",
  "session": {
    "type": "realtime",
    "model": "gpt-realtime-2.1",
    "output_modalities": ["text"],
    "tools": [
      {
        "type": "mcp",
        "server_label": "pronunciation",
        "server_url": "https://your-host/mcp-server-pronunciation",
        "allowed_tools": ["practice", "converse"],
        "require_approval": "never"
      }
    ]
  }
}
```

### Voice / Realtime voice agent servers

- **microsoft/azure-ai-foundry realtime agents** — Microsoft Foundry hosts voice agents that combine TTS + STT + Azure OpenAI.
- **Realtime MCP tutorial** at Skilly (https://tryskilly.app/learn/openai-mcp-server-tutorial/) — Skilly's voice tutor uses MCP to give Realtime access to 3 tools.
- **OpenAI Audio transcription models** (https://developers.openai.com/api/docs/pricing) — `gpt-4o-transcribe` $2.50/$10 per 1M tokens, `gpt-4o-mini-transcribe` $1.25/$5 per 1M. `gpt-transcribe` $0.0045/min. These can run alongside any MCP.

Note: Realtime sessions max 60 minutes. Cannot change voice mid-session once audio has been emitted. ([source](https://developers.openai.com/api/docs/guides/realtime-conversations))

---

## Multi-Provider Gateway MCPs

These expose 5+ TTS providers from a single MCP, useful for A/B testing voice quality.

### felores/narrate (most ambitious gateway)

**GitHub**: https://github.com/felores/narrate — Provider-agnostic TTS gateway supporting Cloud (ElevenLabs, OpenAI, Gemini, xAI, Fish Audio) + Local (Voicebox, system). Same keys, same voices, every harness. Three interfaces: CLI · HTTP · MCP. Installer scripts for Claude Code, OpenCode, Pi, Codex. macOS (launchd), Windows (SAPI + Task Scheduler), Linux (systemd).

OpenCode plugin: auto-voice every response ending with `🤖 BOT:` marker. Provides `narrate_speak` tool.

```bash
curl -fsSL https://raw.githubusercontent.com/felores/narrate/main/integrations/opencode/install.sh | bash
```

MCP tools: `narrate.speak({text, voice?, voice_id?, provider?})`, `narrate.list_voices`, `narrate.list_providers`.

Providers:
- ElevenLabs (cloud, ELEVENLABS_API_KEY)
- OpenAI TTS (cloud, OPENAI_API_KEY)
- Gemini TTS (cloud, GEMINI_API_KEY; requires ffmpeg for PCM→WAV)
- xAI Grok TTS (cloud, XAI_API_KEY; voices `eve`, `ara`, `rex`, `sal`, `leo`)
- Fish Audio (cloud, FISH_AUDIO_API_KEY; voice cloning)
- Voicebox (local proxy; voice cloning + 7 local engines + 23 languages)
- System (`say`/`espeak`/SAPI; zero-dep fallback)

### blacktop/mcp-tts (already covered)

### michaelyuwh/mcp-text-to-speech

**GitHub**: https://github.com/michaelyuwh/mcp-text-to-speech/blob/main/README.md — Offline-first multi-engine. Engines: pyttsx3, espeak, festival, Coqui TTS, gTTS, Azure, Polly, Watson. Auto-detects. Docker-ready.

### Other MCP entries from awesome lists

- **DAISYS** (https://github.com/daisys-ai/daisys-mcp) — High-quality TTS / text-to-voice via the DAISYS platform.
- **AllVoiceLab** (https://www.allvoicelab.com/mcp) — TTS + voice cloning + video translation.
- **Creatify** (https://github.com/TSavo/creatify-mcp) — TTS for video generation.
- **VideoDB Director** (https://github.com/video-db/agent-toolkit/tree/main/modelcontextprotocol) — Voice cloning, multilingual transcription, content moderation.

---

## General Setup Guide for English Pronunciation Practice

### Minimal setup (zero cost, offline)

For a Korean learner who wants *immediate* phonetic feedback without an API key:

1. **Clone JuhongPark/mcp-server-pronunciation**
   ```bash
   pip install mcp-server-pronunciation
   # optional phoneme extras:
   pip install 'mcp-server-pronunciation[phoneme]'
   ```
2. **Add to opencode.jsonc** (`C:\Users\Frameout_Dev\AppData\Roaming\opencode\opencode.jsonc`)
   ```jsonc
   {
     "mcp": {
       "pronunciation": {
         "type": "local",
         "command": ["python", "-m", "mcp_server_pronunciation"],
         "enabled": true
       }
     }
   }
   ```
3. **Optional — add Kokoro for shadowing**
   ```jsonc
   {
     "mcp": {
       "tts": {
         "type": "local",
         "command": ["uvx", "mcp-kokoro-tts"],
         "enabled": true,
         "env": { "TTS_VOICE": "am_michael" }
       }
     }
   }
   ```
4. **Practice loop**:
   - Ask the agent: "Suggest a sentence with `r_l` focus at intermediate difficulty"
   - Read it aloud
   - The agent calls `practice` → you get an alignment table, IPA diff, Korean-L1 hints
   - Re-listen via Kokoro TTS (`speak` → `am_michael` voice), then repeat

### Mid-tier setup (one-time cloud spend)

Combine a paid high-quality TTS (ElevenLabs or Google Chirp 3:HD) with the local Whisper STT in `mcp-server-pronunciation`:

```jsonc
{
  "mcp": {
    "pronunciation": { "type": "local", "command": ["python", "-m", "mcp_server_pronunciation"], "enabled": true },
    "elevenlabs":      { "type": "local", "command": ["uvx", "elevenlabs-mcp"], "enabled": true,
                          "env": { "ELEVENLABS_API_KEY": "..." } },
    "openai-realtime": { "type": "local", "command": ["uvx", "openai-realtime-mcp"], "enabled": true,
                          "env": { "OPENAI_API_KEY": "..." } }
  }
}
```

Add OpenAI Realtime voice for low-latency spoken conversation with the agent. Subscribe to `mcp_approval_request` events when `require_approval: "always"`.

### Advanced setup (full-stack)

Use the OpenAI Realtime API to call multiple MCP servers in one session:

- `mcp-server-pronunciation` for feedback pipeline
- `elevenlabs-mcp` for TTS playback (or `coqui-tts` for self-hosted cloning)
- `whisper-mcp` for batch STT of podcasts/lectures (download audio, transcribe, study)

### What to look for when choosing an MCP server

| Use case | Recommended server |
|----------|--------------------|
| Pronunciation feedback (Korean-aware) | **JuhongPark/mcp-server-pronunciation** |
| Free, high-quality English TTS | `mrfqcentic/mcp-kokoro-tts` or `sanastasiou/kokoro-tts-mcp` |
| Highest naturalness cloud TTS | `elevenlabs/elevenlabs-mcp` |
| Korean-accented STT best recognition | Whisper `large-v3` via `bitfarer/whisper-mcp` |
| Voice cloning (3-10 sec sample) | `Simonlfr/mcp-coqui-tts` (XTTS, 16 languages) or `cartesia-ai/cartesia-mcp` |
| Local privacy, no network | `Engr-FaizanAli/text-to-speech-mcp` (OS native) or `mcp-kokoro-tts` |
| Low-resource / old laptop | `CryptoDappDev/piper-tts-mcp` (Piper ONNX) |
| Multi-provider A/B | `felores/narrate` (CLI+HTTP+MCP) or `blacktop/mcp-tts` |
| Microsoft Azure integration | Azure MCP Server official `speech tts synthesize` |
| Exam-grade rubrics (paid) | Chivox MCP |

### Practice recommendations for a Korean learner

1. **Minimum daily practice (10 min)**:
   - Use `quick_practice` with focus = "th" or "r_l" for 3 sentences
   - Get IPA diff + minimal pairs
   - Then play the model's pronunciation back via Kokoro `bf_emma` (British) or `am_michael` (American)
   - Repeat

2. **Conversation practice (15 min)**:
   - Use `converse` to record free-form English speech
   - Whisper transcribes + JuhongPark returns grammar / fluency / top issue
   - OpenAI Realtime voice (any `marin` or `cedar`) replies in spoken English
   - Repeat loop

3. **Voice cloning for self-comparison (advanced)**:
   - Coqui XTTS voice clone from 10 sec of your own voice → compare over time
   - Or clone a native speaker (`bf_emma`, `am_michael`) and have them read your target sentences

4. **Avoid**:
   - Chinese-targeted TTS (DAISYS, ChatTTS) for *English* pronunciation reference
   - Cloud TTS only (always combine STT + scoring for self-checking)
   - Very small Whisper models (`tiny`, `base`) for serious Korean-accented practice
     - Whisper rewrites rare/common word errors via its language model; use `large-v3` if possible

---

## Raw URL List

### Pronunciation-specific (Korean L1-aware)
- https://github.com/JuhongPark/mcp-server-pronunciation
- https://pypi.org/project/mcp-server-pronunciation/
- https://glama.ai/mcp/servers/JuhongPark/mcp-server-pronunciation
- https://claudemarketplaces.com/mcp/io.github.juhongpark/pronunciation
- https://github.com/fasuizu-br/speech-ai-examples
- https://www.chivox.com/en/products/mcp-server
- https://github.com/boyzhong123/mcp22 (Chivox, GLama)

### ElevenLabs (official + variants)
- https://github.com/elevenlabs/elevenlabs-mcp
- https://github.com/elevenlabs/elevenlabs-mcp-server
- https://pypi.org/project/elevenlabs-mcp
- https://elevenlabs.io/blog/introducing-elevenlabs-mcp
- https://github.com/kurojs/elevenlabs-mcp-tts
- https://github.com/carlosvidal/elevenlabs-mcp
- https://github.com/fabienbutz/elevenlabs-mcp
- https://github.com/neomorrison/elevenlabs-mcp
- https://github.com/mamertofabian/elevenlabs-mcp-server
- https://github.com/nguyendinhsinh361/elevenlabs-mcp
- https://elevenlabs.io/pricing
- https://elevenlabs.io/pricing/api
- https://elevenlabs.io/docs/overview/administration/billing.mdx

### OpenAI TTS MCP
- https://github.com/blacktop/mcp-tts
- https://github.com/JosefGold/tts-mcp
- https://github.com/yossato/openai-tts-mcp-server
- https://github.com/ybouhjira/claude-code-tts
- https://github.com/kristofferv98/MCP_tts_server
- https://mcp.directory/servers/openai-tts
- https://github.com/nakamurau1/tts-mcp
- https://github.com/slot181/tts-mcp
- https://mcp.directory/servers/openai-tts
- https://developers.openai.com/api/docs/guides/text-to-speech
- https://developers.openai.com/api/docs/models/gpt-4o-mini-tts
- https://developers.openai.com/api/docs/pricing
- https://knowara.com/ai-tools/voice/openai-tts-review/
- https://apio.sh/apis/openai-tts
- https://developers.openai.com/api/docs/guides/realtime-mcp
- https://developers.openai.com/api/docs/guides/realtime-conversations
- https://developers.openai.com/api/docs/guides/realtime
- https://tryskilly.app/learn/openai-mcp-server-tutorial/

### Google Cloud TTS MCP
- https://github.com/that-lucas/tts-mcp
- https://pypi.org/project/tts-mcp/
- https://cloud.google.com/text-to-speech/pricing
- https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd
- https://texttolab.com/blog/google-cloud-tts-pricing
- https://costbench.com/software/ai-voice-tools/google-cloud-text-to-speech/
- https://speechify.com/blog/google-text-to-speech-api/

### Microsoft Azure Speech MCP
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/ai-services-speech
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/services/azure-mcp-speech-foundry-tools
- https://github.com/MicrosoftDocs/azure-ai-docs/blob/main/articles/ai-services/speech-service/includes/language-support/tts.md
- https://learn.microsoft.com/en-us/azure/ai-services/speech-service/text-to-speech
- https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support
- https://learn.microsoft.com/en-us/azure/ai-services/speech-service/rest-text-to-speech
- https://azure.microsoft.com/en-us/pricing/details/speech/
- https://github.com/sheikkinen/ms-tts

### Amazon Polly MCP
- https://github.com/sbbhimji/tts-mcp-server
- https://mcpbridge.org/mcp/amazonaws-com-polly/
- https://mcpbridge.org/config/amazonaws-com-polly/
- https://viasocket.com/mcp/amazon-polly
- https://zapier.com/mcp/amazon-polly
- https://aws.amazon.com/polly/pricing/
- https://aws.amazon.com/polly/faqs/
- https://www.signisys.com/blog/amazon-polly-the-complete-guide-to-aws-text-to-speech/
- https://www.factualminds.com/tools/amazon-polly-pricing-calculator/

### Kokoro MCP servers (local best-quality)
- https://github.com/sanastasiou/kokoro-tts-mcp
- https://github.com/mrfqcentic/mcp-kokoro-tts
- https://github.com/ross-sec/kokoro_mcp_server
- https://github.com/mitchthestonky/claude-tts-mcp
- https://github.com/ard1102/kokoro-tts-mcp-server
- https://github.com/ramonamg17/kokoro-tts-mcp
- https://github.com/giannisanni/kokoro-tts-mcp
- https://github.com/aparsoft/kokoro-mcp-server/
- https://github.com/hammeiam/koroko-speech-mcp
- https://pypi.org/project/mcp-kokoro-tts/
- https://glama.ai/mcp/servers/giannisanni/kokoro-tts-mcp
- https://www.flowhunt.io/ko/mcp-servers/kokoro-tts/
- https://github.com/remsky/kokoro-fastapi
- https://huggingface.co/hexgrad/Kokoro-82M

### Coqui XTTS MCP
- https://github.com/Simonlfr/mcp-coqui-tts
- https://github.com/clusterzx/coqui-tts-local-server
- https://glama.ai/mcp/servers/Simonlfr/mcp-coqui-tts
- https://coqui-tts.readthedocs.io/en/latest/models/xtts.html
- https://coqui-tts.readthedocs.io/en/latest/server.html
- https://docs.coqui.ai/en/stable/models/xtts.html
- https://coqui-tts.readthedocs.io/en/latest/cloning.html
- https://docs.pipecat.ai/api-reference/server/services/tts/xtts

### Piper MCP
- https://github.com/nizovtsevnv/piper-mcp-server
- https://github.com/trulander/piper-tts-mcp
- https://github.com/CryptoDappDev/piper-tts-mcp
- https://lib.rs/crates/piper-mcp-server
- https://github.com/rhasspy/piper (Piper upstream)
- https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/VOICES.md
- https://github.com/izzywn/podcast-tts-mcp

### Qwen3-TTS MCP
- https://github.com/Allen-han21/qwen3-tts-mcp
- https://github.com/darkautism/qwen3-tts
- https://github.com/hz1ulqu01gmnZH4/qwen3-tts-mcp
- https://github.com/laixiao/qwen3-tts-skill
- https://github.com/groxaxo/Qwen3-TTS-Openai-Fastapi
- https://www.skillavatars.com/articles/qwen3-tts-a1e7

### Whisper (STT) MCP
- https://github.com/bitfarer/whisper-mcp
- https://github.com/SmartLittleApps/local-stt-mcp
- https://github.com/jwulff/whisper-mcp
- https://github.com/samihalawa/insanely-fast-whisper-mcp
- https://github.com/ZahiriNatZuke/whisper-transcribe-mcp
- https://github.com/mfleurival/whisper-mcp-v2
- https://www.npmjs.com/package/@clawbow/mcp-whisper
- https://crates.io/crates/whisper-mcp-server
- https://github.com/jwulff/apple-voice-memo-mcp
- https://github.com/SYSTRAN/faster-whisper
- https://github.com/ggml-org/whisper.cpp

### Korean-TTS MCP (comparison)
- https://github.com/Allen-han21/qwen3-tts-mcp (Korean voice Sohee)
- https://glama.ai/mcp/servers/feedingstick321-maker/cosyvoice2-ko-sft-mcp
- https://github.com/daewooki/tts-mcp-server
- https://github.com/jeonghyeon-net/voice-mcp-demo
- https://huggingface.co/sonselfa/CosyVoice2-KO-SFT-v6-epoch3
- https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B

### Cartesia MCP
- https://github.com/cartesia-ai/cartesia-mcp/
- https://pypi.org/project/cartesia-mcp/
- https://www.cartesia.ai/sonic
- https://www.cartesia.ai/product/voice-cloning

### Local OS / Edge fallback
- https://github.com/Engr-FaizanAli/text-to-speech-mcp
- https://pypi.org/project/text-to-speech-mcp/
- https://github.com/blacktop/mcp-say
- https://github.com/ahamed-kashif/tts-mcp-server
- https://github.com/michael-L-i/cadence-code
- https://github.com/invisibleacropolis-ops/MCPTTS
- https://github.com/mcai/podcast-tts-mcp
- https://github.com/vidau-ai/asr_mcp_server
- https://github.com/Krekun/mcp-voicevox
- https://github.com/Engr-FaizanAli/text-to-speech-mcp/blob/main/CONFIGURATION.md

### Multi-provider gateways
- https://github.com/felores/narrate
- https://github.com/blacktop/mcp-tts
- https://github.com/michaelyuwh/mcp-text-to-speech
- https://www.allvoicelab.com/mcp
- https://github.com/daisys-ai/daisys-mcp
- https://github.com/TSavo/creatify-mcp
- https://github.com/video-db/agent-toolkit/tree/main/modelcontextprotocol

### Voice / Realtime
- https://developers.openai.com/api/docs/guides/realtime-mcp
- https://developers.openai.com/api/docs/guides/realtime-conversations
- https://developers.openai.com/api/docs/guides/realtime
- https://tryskilly.app/learn/openai-mcp-server-tutorial/

### Awesome lists / registries
- https://github.com/wong2/awesome-mcp-servers
- https://github.com/punkpeye/awesome-mcp-servers
- https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/multimedia-processing.md
- https://github.com/mkll/mcp-servers-awesome
- https://glama.ai/mcp/servers
- https://mcp.directory/
- https://mcpservers.org/

---

## Research notes

- **Search date**: 2026-09-15 (Asia/Seoul)
- **Tools used**: web_search_exa + targeted fetches
- **Voice pricing verified**: OpenAI, ElevenLabs, Google Cloud TTS, Microsoft Azure Speech, Amazon Polly (all July 2026 verified at official pricing pages)
- **MCP servers verified**: each has a GitHub URL or PyPI/npm/crates.io link
- **Korean user angle**: included Korean TTS MCPs as comparison; highlighted that JuhongPark/mcp-server-pronunciation is the only English-tutor MCP that ships Korean-L1 hints
- **Out of scope (per task)**: dictionary, translation, grammar MCPs were NOT researched

---

*End of research document.*
