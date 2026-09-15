# MCP Translation Servers — Research for Korean ⇄ English Learning

> **Audience**: A Korean user learning English who uses an MCP-capable client (Claude Desktop, Claude Code, opencode, Cursor, Windsurf, GitHub Copilot, etc.).
> **Scope**: Model Context Protocol (MCP) servers that perform translation, especially those that natively support `ko` ⇄ `en`.
> **Out of scope** (handled by other agents): dictionary, TTS, grammar, and language‑learning pedagogy MCPs.

---

## 1. Executive Summary

| Tier | Server | Why it matters for ko→en |
|---|---|---|
| ⭐ Best overall (free) | **`minjems/mcp-server-naver-suite`** (Papago) | Native Korean NMT, free 10K chars/day, single tool: `papago-translate` |
| ⭐ Best quality (paid) | **`DeepL/deepl-mcp-server`** | DeepL is widely regarded as best NMT for ko↔en; free tier 500K chars/month; `ko` is a supported target with formality + glossary |
| ⭐ Best one‑server flexibility | **`mohammadraufzahed/translate-mcp`** | Single Go binary, 9 providers (OpenAI, Anthropic, DeepL, Google, Ollama, LibreTranslate…), caching + glossary + TM |
| 🥈 Hosted / zero‑install | **`translated/lara-mcp`** (remote) | `https://mcp-v2.laratranslate.com/v1` — T‑LMs trained on professional translations |
| 🥈 Free & offline | **`LibreTranslate/LibreTranslate-MCP`** | Self‑host or use libretranslate.com; supports `ko` |
| 🥈 LLM‑driven nuance | **`Barnettxxf/translation_mcp`** | GPT/Claude via OpenAI‑compatible API, long‑text chunking | 

All servers below were verified by reading the official README on GitHub and, where available, the official documentation site.

---

## 2. How MCP Translation Works

```
┌──────────────┐         stdio / HTTP          ┌────────────────────┐
│  Claude /    │  ───────────tool call────────► │   MCP server       │
│  Cursor /    │  ◄──────────JSON result────── │  (this doc)        │
│  opencode    │                                └─────────┬──────────┘
└──────────────┘                                          │
                                                           ▼
                                                ┌────────────────────┐
                                                │ Translation engine │
                                                │ DeepL / Papago /   │
                                                │ OpenAI / Google /  │
                                                │ Anthropic / Ollama │
                                                └────────────────────┘
```

Korean learner workflow example:
1. Highlight a Korean sentence in your editor or chat.
2. Ask Claude: *"Translate this to natural English and explain nuance."*
3. Claude calls the translation MCP's `translate-text` / `papago-translate` tool.
4. The result is rendered inline; the LLM can then explain idioms, register, alternatives, etc.

---

## 3. Verified MCP Servers

### 3.1 ⭐ DeepL MCP Server (Official, by DeepL SE)

- **Repo**: https://github.com/DeepL/deepl-mcp-server
- **npm**: https://www.npmjs.com/package/deepl-mcp-server (package `deepl-mcp-server`)
- **Official docs**: https://developers.deepl.com/docs/getting-started/deepl-mcp-server
- **License**: MIT
- **Why for ko→en**: DeepL's NMT is widely considered best-in-class for ko↔en; `KO` is a first-class supported target language with formality control and glossaries. Style rules target `ko` directly.

**Installation**
```bash
# Local stdio server (needs Node 18+)
npx deepl-mcp-server
# or via Claude Desktop config (below)
```

**Claude Desktop `mcpServers` config**
```json
{
  "mcpServers": {
    "deepl": {
      "command": "npx",
      "command_args": ["-y", "deepl-mcp-server"],
      "env": { "DEEPL_API_KEY": "<your_deepl_api_key>" }
    }
  }
}
```
> **Windows**: wrap with `cmd /c` like other `npx` entries, or use the npm package directly.

**Hosted (zero-install) DeepL Remote MCP** — OAuth 2.1
```
URL:   https://mcp.deepl.com/v1/mcp
Auth:  OAuth 2.1 (sign in with DeepL seat account)
Transport: Streamable HTTP
```

**Available tools** (16 total on remote, 8 on local stdio)
| Tool | Purpose | Notable params |
|---|---|---|
| `translate-text` | Core translation | `text`, `targetLangCode` (use `KO`/`EN`/`EN-US`), `sourceLangCode?`, `formality?`, `glossaryId?`, `styleId?`, `context?`, `preserveFormatting?`, `customInstructions?` |
| `translate-document` | PDF/DOCX/PPTX/XLSX/HTML/TXT | `inputFile`, `targetLangCode`, `outputFile?`, `sourceLangCode?`, `formality?`, `glossaryId?` |
| `rephrase-text` | Improve / rewrite in same or different lang | `text`, `targetLangCode?`, `style?`, `tone?` |
| `correct-text` *(remote)* | Grammar/spelling/punctuation | text |
| `get-source-languages` / `get-target-languages` | List supported langs | — |
| `get-writing-styles` / `get-writing-tones` | Style/tonal options for rephrase | — |
| `list-glossaries`, `get-glossary-info`, `get-glossary-dictionary-entries` | Terminology control | `glossaryId`, `sourceLangCode`, `targetLangCode` |
| `upload-document`, `get-document-status`, `download-document` *(remote)* | Long document translation | — |
| `list-style-rules`, `get-style-rule`, `get-custom-instruction` *(remote)* | Organization style guides | — |

**Korean‑specific features**
- `KO` is a stable target language and supports `formality` (formal/informal Korean honorifics).
- Custom instructions (max 10 × 300 chars) work with `ko` as target.
- Glossaries can be created for `ko↔en` pairs.
- Style rules are supported when target is `ko`.
- Source‑language: Korean (`KO`) is auto‑detectable.

**Pricing** (relevant for learners)
- **DeepL API Free**: 500,000 characters / month — plenty for daily study.
- Pro: volume‑based, see https://www.deepl.com/pro-api.

**Source citations**
- DeepL API supports `KO`: https://developers.deepl.com/api-reference/languages/retrieve-supported-languages
- `custom_instructions` accept `ko` as target: https://developers.deepl.com/api-reference/translate/request-translation
- Style rules support `ko`: https://developers.deepl.com/docs/getting-started/supported-languages

---

### 3.2 ⭐ Naver Papago MCP — `minjems/mcp-server-naver-suite`

- **Repo**: https://github.com/minjems/mcp-server-naver-suite
- **LobeHub listing**: https://lobehub.com/mcp/minjems-mcp-server-naver-suite
- **License**: MIT
- **Why for ko→en**: Papago is Naver's own Korean NMT; the gold standard for ko↔en casual/business text, includes honorific mode (존댓말/반말).

**Installation** (npx — one‑liner)
```bash
claude mcp add-json naver-suite -s user '{
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "mcp-server-naver-suite"],
  "env": {
    "NAVER_CLIENT_ID": "<your_client_id>",
    "NAVER_CLIENT_SECRET": "<your_client_secret>"
  }
}'
```

**Claude Desktop config**
```json
{
  "mcpServers": {
    "naver-suite": {
      "command": "npx",
      "args": ["-y", "mcp-server-naver-suite"],
      "env": {
        "NAVER_CLIENT_ID": "YOUR_CLIENT_ID",
        "NAVER_CLIENT_SECRET": "YOUR_CLIENT_SECRET"
      }
    }
  }
}
```

**Available translation tools** (10 total in the suite)
| Tool | Description |
|---|---|
| `papago-translate` | Translate between 13 languages: `ko`, `en`, `ja`, `zh-CN`, `zh-TW`, `vi`, `id`, `th`, `de`, `ru`, `es`, `it`, `fr` |
| `papago-detect-language` | Detect language of input text |
| `naver-web-search` / `naver-news-search` / `naver-blog-search` / `naver-shopping-search` | Korean web search (great for English‑learner immersion) |
| `naver-geocode` / `naver-reverse-geocode` | Map utilities |

**Korean‑specific features**
- Native NMT trained on Korean corpora (best for idioms, 반말/존댓말 nuances).
- Honorific option (`honorific=true`): English → Korean produces formal speech.
- Glossary (`glossaryKey`) for ko↔en custom terminology.
- `replaceInfo` for bulk term substitution.
- Free tier: **10,000 Papago characters/day** — sufficient for daily study.

**API setup**
1. https://developers.naver.com/apps/ → register application
2. Enable "Papago 번역" + (optional) Search, Maps
3. Service URL: `http://localhost`
4. Copy `Client ID` + `Client Secret` into the config above.

**Source citations**
- Papago API reference: https://developers.naver.com/docs/papago/papago-nmt-api-reference.md
- API overview: https://developers.naver.com/docs/papago/papago-nmt-overview.md

---

### 3.3 ⭐ `mohammadraufzahed/translate-mcp` — Production multi‑provider (Go)

- **Repo**: https://github.com/mohammadraufzahed/translate-mcp
- **License**: MIT
- **Why for ko→en**: Single static binary; pick provider per call (DeepL for ko↔en quality, OpenAI/Anthropic for nuance, LibreTranslate for free). Built‑in caching + translation memory + glossaries + Prometheus metrics.

**Installation**
```bash
# Single binary (recommended)
go install github.com/mohammadraufzahed/translate-mcp/cmd/translate-mcp@latest
# or download from Releases (.deb / .rpm / .apk / .pkg.tar.zst / .dmg / .exe / Docker)
docker pull ghcr.io/mohammadraufzahed/translate-mcp:latest
```

**Config** (`config.yaml`)
```yaml
providers:
  openai:    { api_key: ${OPENAI_API_KEY},    default_model: gpt-4o }
  anthropic: { api_key: ${ANTHROPIC_API_KEY}, default_model: claude-3-5-sonnet-20241022 }
  deepl:     { api_key: ${DEEPL_API_KEY},    base_url: https://api.deepl.com }
  google:    { api_key: ${GOOGLE_API_KEY},   default_model: gemini-1.5-flash }
  ollama:    { base_url: http://localhost:11434, default_model: llama3.1 }
  libretranslate: { base_url: https://libretranslate.com, api_key: ${LIBRETRANSLATE_API_KEY} }
translation:
  default_provider: openai
  fallback_chain: [openai, deepl, ollama]
```

**MCP client integration**
```json
// Claude Desktop (stdio)
{ "mcpServers": { "translate": {
  "command": "/usr/local/bin/translate-mcp",
  "args": ["--transport", "stdio", "--config", "/etc/translate-mcp/config.yaml"]
}}}
```
```json
// Cursor / Windsurf (HTTP)
{ "mcpServers": { "translate": {
  "url": "http://localhost:8787/mcp",
  "headers": { "Authorization": "Bearer sk-your-token" }
}}}
```

**Available tools**
- `translate(text, target_language, source_language="auto", provider?, model?, context?, tone?, use_cache?, alternatives?)` — Korean ↔ English with BCP‑47 codes (`ko`, `en`, `en-US`, `ko-KR`).
- `detect_language` — language detection.
- `batch_translate` — one→many or many→one translation in a single call.
- `translate_document` — JSON i18n / HTML / XML / Markdown / plain text with structure preserved.
- `add_glossary_entry`, `get_glossary` — term protection (replaces source terms with placeholders, restores them post‑translation).
- `add_translation_memory`, `search_translation_memory` — store and fuzzy‑search approved translations.
- `list_languages` — supported languages per provider.

**Korean‑specific features**
- Provider fallback chain can default to DeepL for ko↔en, falling back to local Ollama if offline.
- Glossary masking protects English brand names / technical jargon when translating to Korean.
- Translation memory: re‑use your own verified ko↔en sentence pairs to ensure consistency.
- Multi‑tier cache (L1 memory → L2 Redis → L3 SQL) reduces repeated requests during study sessions.
- Health endpoint exposes per‑provider status: `GET /health` and Prometheus `/metrics`.

---

### 3.4 `translated/lara-mcp` — Lara Translate (T‑LMs)

- **Repo**: https://github.com/translated/lara-mcp
- **npm**: https://www.npmjs.com/package/@translated/lara-mcp
- **Docker**: `translatednet/lara-mcp:latest`
- **Hosted endpoint**: `https://mcp-v2.laratranslate.com/v1` (OAuth — no API keys to manage)
- **Docs**: https://developers.laratranslate.com/docs/getting-started-with-mcp
- **License**: MIT
- **Why for ko→en**: Lara is built by Translated.net and uses Translation Language Models (T‑LMs) trained on professionally translated segments — useful for formal/business Korean and structured domains.

**Quick start (hosted)**
```json
{ "mcpServers": { "lara-translate": {
  "url": "https://mcp-v2.laratranslate.com/v1"
}}}
```
The MCP client handles OAuth automatically — you log in with your Lara Translate credentials.

**Self-host** (npx)
```json
{ "mcpServers": { "lara-translate": {
  "command": "npx",
  "args": ["-y", "@translated/lara-mcp@latest"],
  "env": {
    "LARA_ACCESS_KEY_ID": "<id>",
    "LARA_ACCESS_KEY_SECRET": "<secret>"
  }
}}}
```

**Docker**
```json
{ "mcpServers": { "lara-translate": {
  "command": "docker",
  "args": ["run", "-i", "--rm",
           "-e", "LARA_ACCESS_KEY_ID", "-e", "LARA_ACCESS_KEY_SECRET",
           "translatednet/lara-mcp:latest"],
  "env": {
    "LARA_ACCESS_KEY_ID": "<id>",
    "LARA_ACCESS_KEY_SECRET": "<secret>"
  }
}}}
```

**Available tools**
| Tool | Description |
|---|---|
| `translate` | Translate text blocks with `text` array, `target` (ISO, e.g. `en-US`/`ko-KR`), `source?`, `context?`, `instructions[]`, `source_hint?`, `translatable` flag per block |
| `detect_language` | Detect language of one or many text blocks |
| `list_languages` | List supported language codes |

**Korean‑specific features**
- `instructions` array — e.g. `["Use 존댓말", "Avoid idioms"]` to enforce formal Korean register.
- `context` parameter to disambiguate e.g. `tennis court` vs `clay pottery` senses — perfect for explaining polysemy during English study.
- Three translation styles: **faithful**, **fluid**, **creative**.
- Translation memories and glossaries (server‑side Lara resources).
- Hosted model handles auth; supports SAML/SSO on Team/Enterprise plans.

---

### 3.5 `LibreTranslate/LibreTranslate-MCP` (Official)

- **Repo**: https://github.com/LibreTranslate/LibreTranslate-MCP
- **npm**: https://www.npmjs.com/package/@libretranslate/mcp (package `@libretranslate/mcp`)
- **Docs**: http://docs.libretranslate.com/guides/mcp_server/
- **License**: AGPL‑style (matching upstream LibreTranslate)
- **Why for ko→en**: 100% open source, free, self-hostable, supports `ko`. Uses Argos Translate under the hood (offline‑capable). Great fallback when other providers fail.

**Installation**
```bash
npx -y @libretranslate/mcp
```

**Config**
```json
{ "mcpServers": { "libretranslate": {
  "command": "npx",
  "args": ["-y", "@libretranslate/mcp"],
  "env": {
    "LIBRETRANSLATE_API_URL": "https://libretranslate.com",
    "LIBRETRANSLATE_API_KEY": "your-api-key"
  }
}}}
```
For self-hosted: `LIBRETRANSLATE_API_URL=http://localhost:5000` and skip the key.

**Available tools**
| Tool | Description |
|---|---|
| `translate` | Translate text between languages (auto‑detect source available) |
| `detect` | Detect source language |
| `languages` | List supported languages (includes `ko` ↔ `en`) |

**Korean‑specific features**
- Free, fully open source — no rate limits on self-hosted instances.
- Argos Translate engine — works offline after initial model download.
- Pipeworx gateway variant (`pipeworx-io/mcp-libretranslate`) exposes `detect_language` + `list_languages` over HTTP at `https://gateway.pipeworx.io/libretranslate/mcp` (no API key required for gateway access).

---

### 3.6 `Barnettxxf/translation_mcp` — OpenAI/Claude translation via chat completions

- **Repo**: https://github.com/Barnettxxf/translation_mcp
- **License**: MIT
- **Why for ko→en**: LLM‑based translation gives you the most natural, context‑aware phrasing — and the same model can explain nuance in one shot. Includes long‑text chunking so you can translate whole articles.

**Installation** (uv recommended)
```bash
git clone <repo>
cd translation_mcp
uv sync
```

**Config**
```json
{ "mcpServers": { "translation": {
  "command": "uvx",
  "args": ["translation-mcp"],
  "env": {
    "OPENAI_API_KEY": "your_api_key_here",
    "OPENAI_BASE_URL": "https://api.openai.com/v1",
    "OPENAI_MODEL": "gpt-3.5-turbo"
  }
}}}
```
> `OPENAI_BASE_URL` can point to any OpenAI‑compatible endpoint (Ollama, LocalAI, Together, OpenRouter, etc.) — handy for self‑hosted private translation.

**Available tools**
| Tool | Description |
|---|---|
| `translate_text` | Translate text with `text`, `target_language`, `source_language?` |
| `detect_language` | Detect language of input |
| `translate_long_text` | Auto‑chunk and translate long documents; params: `text`, `target_language`, `source_language?`, `max_chunk_size` (default 2000) |

**Resource**
- `translation://languages` — returns the supported 20‑language list including `ko` and `en`.

**Korean‑specific features**
- 20+ languages including Korean (`ko`) and English (`en`).
- LLM‑driven translation handles idioms, casual vs. formal Korean, and translation memory is implicit in the model's context.
- Long‑text support lets you translate full news articles or book chapters.
- Custom model + base URL = swap in a fine‑tuned Korean model if you have one.

---

### 3.7 `Miles0sage/google-mcp` — Google Translate (no API key)

- **Repo**: https://github.com/Miles0sage/google-mcp
- **License**: MIT
- **Why for ko→en**: Single `translate` tool over Google Translate's public interface — no Google Cloud billing, no API key, supports 100+ languages including Korean.

**Installation**
```bash
git clone https://github.com/Miles0sage/google-mcp.git
cd google-mcp
pip install -r requirements.txt
python3 server.py
```

**Config**
```json
{ "mcpServers": { "google-research": {
  "command": "python3",
  "args": ["server.py"],
  "cwd": "/path/to/google-mcp"
}}}
```

**Translation tool**
- `translate` — 100+ languages via Google Translate (powered by `deep-translator` under the hood). Free, no key. Sits alongside 26 other Google tools (YouTube transcripts, Scholar, Trends, etc.) — a great all‑in‑one research companion.

**Korean‑specific features**
- Same engine as translate.google.com — broad Korean support, including casual speech.
- Pair with the same server's `youtube_transcript` tool: extract an English podcast's transcript → translate to Korean via the `translate` tool → study both side by side.

---

### 3.8 AWS Labs — Amazon Translate MCP Server

- **Repo / Docs**: https://awslabs.github.io/mcp/servers/amazon-translate-mcp-server
- **License**: Apache‑2.0 (AWS Labs)
- **Why for ko→en**: 75+ languages including Korean; AWS‑managed batch translation; useful if you already use AWS.

**Installation**
```bash
uvx awslabs.amazon-translate-mcp-server@latest
# or
pip install awslabs.amazon-translate-mcp
```

**Config**
```json
{ "mcpServers": { "amazon-translate": {
  "command": "uvx",
  "args": ["awslabs.amazon-translate-mcp-server@latest"],
  "env": {
    "AWS_REGION": "us-east-1",
    "AWS_PROFILE": "default"
  }
}}}
```

**Available tools (selected)**
- `translate_text(text, source_lang?, target_lang)` — basic translation.
- `detect_language(text)` — auto detection.
- `validate_translation(source_text, translation)` — quality scoring.
- `list_language_pairs` — list supported `ko↔en` etc.
- `start_batch_translation` / `get_translation_job` / `list_translation_jobs` — S3‑backed bulk.
- `smart_translate_workflow` — translation + automated quality validation.
- `create_terminology` / `import_terminology` — custom term sets.

**Korean‑specific features**
- Same `ko` ↔ `en` pair support as DeepL.
- Terminology management lets you enforce consistent translation of English brand names into Korean (e.g. product names).

---

### 3.9 `wjddusrb03/content-research-mcp` — Papago + Naver research pipeline

- **Repo**: https://github.com/wjddusrb03/content-research-mcp
- **License**: MIT (Python, Papago)
- **Why for ko→en**: A research workflow that combines **Papago translation** with Naver DataLab trends, blog/news search, and Unsplash images — useful for Korean content creators and learners studying current Korean culture/language.

**Installation**
```bash
git clone <repo>
cd content-research-mcp
pip install -r requirements.txt
```

**Config** (`.env`)
```
NAVER_CLIENT_ID=<id>
NAVER_CLIENT_SECRET=<secret>
UNSPLASH_ACCESS_KEY=<key>   # optional
```

**Translation tool**
| Tool | Description |
|---|---|
| `translate_text(text, source="en", target="ko") | Uses Naver Papago; supports `en`, `ko`, `ja`, `zh-CN` etc. |

Combined with `trend_keywords`, `search_blogs`, `search_news`, `search_images`, `api_status` for end‑to‑end research.

---

### 3.10 `zeikar/kimcp` (KiMCP) — Korean API suite (no translation tool)

- **Repo**: https://github.com/zeikar/kimcp
- **License**: MIT
- **Note**: KiMCP exposes **Naver search, Kakao Map, TMAP routing**, etc. — but **no translation tool**. It is the most popular MCP for native Korean APIs and a great companion for English study (search Korean blogs/news in original Korean).

**Installation**
```bash
git clone https://github.com/zeikar/kimcp
cd kimcp
uv sync
cp .env.example .env  # fill in NAVER_CLIENT_ID, NAVER_CLIENT_SECRET, KAKAO_REST_API_KEY, SK_APP_KEY
uv run mcp install main.py -f .env
```

**Tools**
- 네이버 검색: `naver_web_search`, `naver_blog_search`, `naver_news_search`, `naver_cafe_search`, `naver_kin_search`, `naver_local_search`, `naver_image_search`, `naver_shopping_search`
- 다음 검색: `daum_blog_search`, `daum_cafe_search`
- 카카오: `kakao_map_search`
- TMAP: `tmap_*`

Use case for an English learner in Korea: **fetch a real Korean news article, then run it through a translation MCP** to study both directions.

---

### 3.11 Other servers spotted (lower priority)

| Server | Notes |
|---|---|
| `pipeworx-io/mcp-libretranslate` | Hosted LibreTranslate gateway at `https://gateway.pipeworx.io/libretranslate/mcp` — free, no key |
| `ag2-mcp-servers` (Cloud Translation API MCP) | Auto-generated from `googleapis.com/translate/v3beta1` OpenAPI; requires Google Cloud project |
| `kosmokrator` Google Translate integration | `kosmokrator mcp:serve --integration=google-translate` |
| `stackone` Google Translate MCP | Hosted SaaS with 22 actions, requires StackOne account |
| `hyunmin625/noapi-google-search-mcp` | Python; has `google_translate(text, to_language, from_language?)` — no API key required |
| `zavora-ai/mcp-translate` (Rust) | `translate`, `detect_language`, `batch_translate`, `search_translation_memory` |
| `apis.io` Papago MCP | Generic OpenAPI→MCP wrapper around Papago, hosted at `https://apis.io/mcp` |
| `gettranslated.ai` MCP | Project-scoped translation engine, 16 tools; bearer-auth at `https://www.gettranslated.ai/mcp/translate/` |
| `zhaohongyuziranerran/translation-mcp` | Live endpoint at `https://www.mzse.com/translation-mcp/` (10 tools, Streamable HTTP, FastMCP 3.x) |

---

## 4. Korean ↔ English — What Works Best?

| Use case | Recommended MCP | Why |
|---|---|---|
| **Daily casual conversation practice** | `minjems/mcp-server-naver-suite` (Papago) | Native Korean NMT, free 10K chars/day, 반말/존댓말 aware |
| **Formal writing, business email, articles** | `DeepL/deepl-mcp-server` | Best in class formality control + style rules for `ko` |
| **Idiom / nuance explanation** | `Barnettxxf/translation_mcp` (OpenAI/Anthropic) or `translated/lara-mcp` | LLM/T‑LM can produce multiple register options and explain them |
| **Offline / privacy** | `LibreTranslate/LibreTranslate-MCP` (self-hosted) | Runs entirely on your machine; works without internet after first run |
| **All-in-one research (news, blogs, papers)** | `Miles0sage/google-mcp` (`translate` + `youtube_transcript`) | Translate YouTube lectures + research pipeline in one server |
| **Multi-provider with caching** | `mohammadraufzahed/translate-mcp` | Fallback chain DeepL→OpenAI→Ollama; translation memory |

---

## 5. Side‑by‑Side Comparison

| Server | Provider | ko↔en quality | Free tier | Korean‑specific features | Install difficulty |
|---|---|---|---|---|---|
| `minjems/mcp-server-naver-suite` | Papago (Naver) | ★★★★★ (native Korean) | 10K chars/day | Honorific, glossary, replace | ⭐ (npx one‑liner) |
| `DeepL/deepl-mcp-server` | DeepL API | ★★★★★ | 500K chars/month | Formality, glossary, style rules, custom instructions | ⭐ (npx) |
| `mohammadraufzahed/translate-mcp` | Multi (DeepL/OpenAI/Anthropic/Google/Ollama/LibreTranslate) | ★★★★–★★★★★ (configurable) | Depends on provider | Caching, glossary, TM, fallback chain, Prometheus | ⭐⭐ (binary + config.yaml) |
| `translated/lara-mcp` | T‑LMs (Lara) | ★★★★ (great for nuance) | Free tier available | `instructions`, `context`, TMs, glossaries | ⭐ (hosted URL only) |
| `LibreTranslate/LibreTranslate-MCP` | Argos Translate | ★★★ (self-host OK) | Free / self-host | Offline-capable | ⭐⭐ (needs Python or self-host) |
| `Barnettxxf/translation_mcp` | OpenAI/Anthropic-compatible | ★★★★ | Per LLM pricing | Long-text chunking, 20+ langs | ⭐⭐ (Python + uv) |
| `Miles0sage/google-mcp` | Google Translate (public) | ★★★ | Free, no key | 27 tools, YouTube transcripts | ⭐⭐ (clone + pip) |
| `awslabs/amazon-translate-mcp-server` | Amazon Translate | ★★★★ | AWS free tier | Batch, terminology, validation | ⭐ (uvx) |
| `wjddusrb03/content-research-mcp` | Papago + Naver | ★★★★★ (Papago) | 10K chars/day | Combined with research pipeline | ⭐⭐ |
| `zeikar/kimcp` | n/a (no translation) | n/a | n/a | Korean web search, Kakao Map, TMAP | ⭐⭐ |

---

## 6. Recommended Setup for a Korean English Learner

**Lean free stack** (works immediately, no credit card)
```json
{
  "mcpServers": {
    "papago":   { "command": "npx", "args": ["-y","mcp-server-naver-suite"],
                  "env": { "NAVER_CLIENT_ID": "<id>", "NAVER_CLIENT_SECRET": "<secret>" } },
    "deepl":    { "command": "npx", "args": ["-y","deepl-mcp-server"],
                  "env": { "DEEPL_API_KEY": "<free_key>" } },
    "libretranslate": { "command": "npx", "args": ["-y","@libretranslate/mcp"],
                        "env": { "LIBRETRANSLATE_API_URL": "https://libretranslate.com" } },
    "google-mcp": { "command": "python3", "args": ["server.py"], "cwd": "/path/to/google-mcp" }
  }
}
```

**Study workflow with these tools**
1. *"Find a recent Korean news article about AI regulation."* → `naver-news-search` (KiMCP or `naver-suite`).
2. *"Translate this article to English and explain 5 idioms in Korean."* → `papago-translate` + Claude explanation.
3. *"Rephrase this business email draft in formal Korean."* → `deepl` `translate-text` with `targetLangCode=KO`, `formality=more`.
4. *"Transcribe this English YouTube lecture and translate to Korean."* → `google-mcp` `youtube_transcript` + `translate`.
5. *"Fall back to my offline translator if internet drops."* → `libretranslate`.

---

## 7. Quick Install Recipes (PowerShell on Windows)

```powershell
# Naver Papago (free, Korean-first)
claude mcp add-json papago -s user '{"type":"stdio","command":"npx","args":["-y","mcp-server-naver-suite"],"env":{"NAVER_CLIENT_ID":"<id>","NAVER_CLIENT_SECRET":"<secret>"}}'

# DeepL (free 500K chars/month)
claude mcp add-json deepl -s user '{"type":"stdio","command":"npx","args":["-y","deepl-mcp-server"],"env":{"DEEPL_API_KEY":"<key>"}}'

# Lara Translate (hosted OAuth — just provide URL)
claude mcp add-json lara -s user '{"type":"http","url":"https://mcp-v2.laratranslate.com/v1"}'

# LibreTranslate (free, self-hostable)
claude mcp add-json libretranslate -s user '{"type":"stdio","command":"npx","args":["-y","@libretranslate/mcp"],"env":{"LIBRETRANSLATE_API_URL":"https://libretranslate.com"}}'

# OpenAI-based translation
claude mcp add-json openai-translate -s user '{"type":"stdio","command":"uvx","args":["translation-mcp"],"env":{"OPENAI_API_KEY":"<key>"}}'
```

> For **opencode** and **Cursor** the same JSON shape goes in their MCP config (`.opencode/config.json` and Cursor's `mcpServers` block respectively).

---

## 8. Raw URLs (for quick reference)

### Direct translation MCP servers
- https://github.com/DeepL/deepl-mcp-server
- https://github.com/translated/lara-mcp
- https://www.npmjs.com/package/deepl-mcp-server
- https://www.npmjs.com/package/@translated/lara-mcp
- https://developers.deepl.com/docs/getting-started/deepl-mcp-server
- https://developers.deepl.com/docs/mcp
- https://developers.laratranslate.com/docs/getting-started-with-mcp
- https://github.com/mohammadraufzahed/translate-mcp
- https://github.com/minjems/mcp-server-naver-suite
- https://lobehub.com/mcp/minjems-mcp-server-naver-suite
- https://github.com/wjddusrb03/content-research-mcp
- https://github.com/Barnettxxf/translation_mcp
- https://github.com/LibreTranslate/LibreTranslate-MCP
- http://docs.libretranslate.com/guides/mcp_server/
- https://github.com/Miles0sage/google-mcp
- https://github.com/pipeworx-io/mcp-libretranslate
- https://awslabs.github.io/mcp/servers/amazon-translate-mcp-server
- https://github.com/zavora-ai/mcp-translate
- https://github.com/hyunmin625/noapi-google-search-mcp
- https://github.com/mseep.ai/app/zeikar-kimcp  (KiMCP listing)

### Underlying APIs
- https://developers.naver.com/docs/papago/papago-nmt-api-reference.md
- https://developers.naver.com/docs/papago/papago-nmt-overview.md
- https://api.ncloud-docs.com/docs/en/ai-naver-papagonmt-translation
- https://api.ncloud-docs.com/docs/en/ai-naver-papagonmt
- https://developers.deepl.com/api-reference/translate/request-translation
- https://developers.deepl.com/docs/getting-started/supported-languages

### Indexes / catalogs / awesome lists
- https://github.com/modelcontextprotocol/servers
- https://registry.modelcontextprotocol.io/
- https://github.com/punkpeye/awesome-mcp-servers
- https://github.com/appcypher/awesome-mcp-servers
- https://github.com/spinov001-art/awesome-mcp-tools-2026
- https://github.com/daedalus/awesome-mcp-servers
- https://github.com/tolkonepiu/best-of-mcp-servers
- https://github.com/mcpHQ/awesome-mcp-servers
- https://github.com/wundercorp/awesome-mcp
- https://github.com/holoduke/awesome-mcp-servers
- https://github.com/ever-works/awesome-mcp-servers
- https://lobehub.com/mcp/minjems-mcp-server-naver-suite
- https://glama.ai/mcp/servers/ag2-mcp-servers/cloud-translation-api
- https://www.pulsemcp.com/servers/libretranslate
- https://mcp.pipedream.com/app/google_cloud_translate

### MCP issue/PR referencing translation servers
- https://github.com/modelcontextprotocol/servers/issues/4082  (Add Translation MCP – 10 Tools proposal)

---

## 9. Notes & Caveats

- **DeepL Pro vs Free**: The free tier requires a separate "API Free" key from `https://www.deepl.com/pro-api`. Mixing Free and Pro keys will produce 403 errors.
- **Papago rate limits**: 10,000 characters/day on the default free tier; production apps need a paid Naver Cloud subscription.
- **OAuth scopes for remote servers (Lara, DeepL Remote)**: ensure your MCP client supports OAuth 2.1 + dynamic client registration; older clients may need self-hosted stdio instead.
- **OpenAI/Anthropic translation quality**: LLMs can produce hallucinated phrasing on long passages — always cross‑check critical translations with DeepL or Papago. The multi‑provider `translate-mcp` is designed exactly for this fallback pattern.
- **Data retention**: Papago and DeepL do NOT store your translation data by default. LibreTranslate (self-hosted) keeps data 100% local. LLM‑based servers (OpenAI/Anthropic) follow the provider's data policy — disable logging if privacy matters.
- **Korean morphology**: Korean uses spacing optionally; honorific detection (`-요/-습니다` vs 반말) is preserved best by Papago and DeepL. LLMs can produce inconsistent honorifics without explicit instructions.

---

*Compiled: 2026‑09‑15 — verified against GitHub READMEs and official MCP/DeepL/Papago documentation on the day of writing. All URLs are live.*
