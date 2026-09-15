# MCP Dictionary & Vocabulary Servers for Korean English Learners

> Research date: 2026-09-15
> Scope: MCP servers that provide English dictionary lookups, vocabulary definitions, thesaurus, etymology, and word usage examples, plus Anki/SRS integrations for memorization.

This document catalogs Model Context Protocol (MCP) servers useful for a Korean user learning English. It covers four main buckets — **Dictionary APIs**, **Thesaurus / Word Relations**, **Etymology & Multilingual**, **Spaced Repetition / Anki** — plus curated recommendations at the bottom.

---

## How MCP Servers Help an English Learner

When wired into an AI client (Claude Desktop, opencode, Cursor, Cline, Zed, etc.) an MCP dictionary server lets the assistant:

- Look up any word and return definitions, phonetics, parts of speech, and usage examples in the chat.
- Provide synonyms, antonyms, rhymes, and word relations inline.
- Pull etymology (word origins) for deeper understanding.
- Generate and manage spaced-repetition flashcards (Anki) on demand.
- Build personal dictionaries and track learning over time.

---

## 1. Dictionary APIs (English Dictionary Lookup)

### 1.1 Traves-Theberge/Word_of_the_day — Free Dictionary API wrapper

- **Repo**: https://github.com/Traves-Theberge/Word_of_the_day
- **License**: MIT
- **Language**: TypeScript / Node.js
- **Data source**: Free Dictionary API (`https://api.dictionaryapi.dev/api/v2/entries/en/<word>`) — **free, no auth**
- **Korean support**: English-only; no Korean translations
- **What it does**: Word definitions + random word-of-the-day with difficulty levels (easy/medium/hard)
- **Tools**:
  - `get_word_definition(word, language="en")` — phonetics, meanings, synonyms, antonyms, etymology when available, audio URLs
  - `get_random_word(difficulty)` — categorized random word for daily vocabulary

**Configuration**:
```json
{
  "mcpServers": {
    "word-of-the-day": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": "/path/to/Word_of_the_day"
    }
  }
}
```

**Why it matters**: The Free Dictionary API bundles many English dictionaries (WordNet + Wiktionary + others) so single calls usually return phonetics, multiple parts of speech, examples, synonyms, and even origins. Best "no-cost, no-API-key" starting point.

---

### 1.2 pipeworx-io/mcp-dictionary — Free Dictionary API (hosted gateway)

- **Repo**: https://github.com/pipeworx-io/mcp-dictionary
- **License**: MIT
- **Type**: Hosted Streamable HTTP (no local install)
- **Korean support**: English-only
- **Tools**:
  - `define_word` — definition, pronunciation, POS, examples
  - `get_synonyms` — synonyms and antonyms

**Configuration**:
```json
{
  "mcpServers": {
    "dictionary": {
      "url": "https://gateway.pipeworx.io/dictionary/mcp"
    }
  }
}
```

Same data as Traves-Theberge but hosted — zero install. The endpoint also exposes the Pipeworx shared meta-tools (`ask_pipeworx`, `discover_tools`, etc.) so it can route across 1,476+ data sources if you allow it.

---

### 1.3 tannmaycoding/Dictionary-MCP — Merriam-Webster wrapper

- **Repo**: https://github.com/tannmaycoding/Dictionary-MCP
- **License**: unspecified in repo
- **Language**: Python
- **Data source**: Merriam-Webster API (free developer key required)
- **Korean support**: English-only
- **What it does**: Meanings, parts of speech, stems, pronunciation, stem info

**Configuration**:
```json
{
  "mcpServers": {
    "dictionary-mcp": {
      "command": "python",
      "args": ["Path\\to\\main.py"],
      "cwd": "Path\\to\\mcp\\folder",
      "env": {
        "PATH": "Path\\to\\env\\Scripts;%PATH%",
        "MERRIAM_WEBSTER_KEY": "<your-key>"
      }
    }
  }
}
```

**Why it matters**: Most authoritative free English dictionary; you get a Merriam-Webster developer key at https://dictionaryapi.com/.

---

### 1.4 meowrain/mcp-server-cambridge-dict — Cambridge Dictionary wrapper

- **Repo**: https://github.com/meowrain/mcp-server-cambridge-dict
- **License**: MIT
- **Language**: TypeScript / Node.js
- **Data source**: Scrapes Cambridge Dictionary (`https://dictionary.cambridge.org`)
- **Korean support**: English-only (Cambridge entries, no Korean translations)
- **Tool**: `lookup_word(word)` — pronunciation, definition, example sentences

**Configuration**:
```json
{
  "mcpServers": {
    "mcp-server-cambridge-dict": {
      "command": "npx",
      "args": ["-y", "mcp-server-dictionary"],
      "disabled": false
    }
  }
}
```

Available via Smithery at `https://smithery.ai/server/@meowrain/mcp-server-cambridge-dict`.

---

### 1.5 pdfinn/oedmcp — Oxford English Dictionary 2nd Edition (local data)

- **Repo**: https://github.com/pdfinn/oedmcp
- **License**: MIT (code only — OED data is proprietary to Oxford University Press)
- **Language**: Go 1.21+
- **Data source**: OED2 in Plan 9 dictionary format (you must supply the data files: `oed2` ~520 MB, `oed2index` ~5.6 MB)
- **Korean support**: English-only
- **Tools**:
  - `oed_lookup(word, include_etymology?)`
  - `oed_etymology(word)`
  - `oed_search(prefix, limit)`
  - `oed_random`
  - `oed_multi_lookup(words)` — batch lookup

**Configuration**:
```json
{
  "mcpServers": {
    "oed": {
      "command": "/absolute/path/to/oedmcp",
      "env": {
        "OED_DATA_PATH": "/path/to/your/oed2",
        "OED_INDEX_PATH": "/path/to/your/oed2index"
      }
    }
  }
}
```

Optional HTTP transport: `./oedmcp --enable-http --http-addr 127.0.0.1:7087` (health, metrics, SSE endpoints).

**Why it matters**: If you already own the OED2 Plan 9 dictionary files, this is the most authoritative English dictionary with quotations and full etymological history. Otherwise, free servers above are sufficient.

---

### 1.6 pipeworx-io/mcp-wordnik — Wordnik API wrapper (hosted)

- **Repo**: https://github.com/pipeworx-io/mcp-wordnik
- **License**: MIT
- **Type**: Hosted Streamable HTTP
- **Data source**: Wordnik (`https://api.wordnik.com/v4`) — free developer key required
- **Korean support**: English-only
- **Tools** (12):
  - `definitions(word, ...)` — definitions with optional POS, source dicts
  - `examples(word, ...)` — usage examples
  - `top_example(word, ...)`
  - `related(word, ...)` — related words (synonyms, antonyms, etc.)
  - `phrases(word, ...)` — bigram phrases
  - `pronunciations(word, ...)`
  - `hyphenation(word, ...)`
  - `frequency(word, startYear?, endYear?)` — **word frequency over time** — useful for picking vocab by commonness
  - `word_of_the_day(date?)`
  - `random_word(...)`, `random_words(...)`
  - `search(query, ...)`

**Configuration**:
```json
{
  "mcpServers": {
    "wordnik": {
      "url": "https://gateway.pipeworx.io/wordnik/mcp"
    }
  }
}
```

Wordnik developer key: https://developer.wordnik.com/.

---

### 1.7 pipeworx-io/mcp-wiktionary — Wiktionary (multilingual, hosted)

- **Repo**: https://github.com/pipeworx-io/mcp-wiktionary
- **License**: MIT
- **Type**: Hosted Streamable HTTP
- **Data source**: Wikimedia REST API + MediaWiki Action API
- **Korean support**: Yes — passes any `lang` parameter (e.g. `ko`, `en`, `ja`). Useful for looking up English words with Korean-side context too.
- **Tools**:
  - `definition(word, lang?)`
  - `summary(word, lang?)`
  - `search(query, lang?, limit?)`
  - `etymology(word, lang?)` — **etymology / origin**
  - `pronunciations(word, lang?)` — IPA rows

**Configuration**:
```json
{
  "mcpServers": {
    "wiktionary": {
      "url": "https://gateway.pipeworx.io/wiktionary/mcp"
    }
  }
}
```

**Why it matters for a Korean learner**: Wiktionary is one of the few free dictionaries with first-class **Korean-side definitions** (`lang=ko`) plus etymological information. No API key required.

---

## 2. Thesaurus / Word Relations / Word-Finding

### 2.1 pipeworx-io/mcp-words — Datamuse API wrapper (hosted)

- **Repo**: https://github.com/pipeworx-io/mcp-words
- **License**: MIT
- **Type**: Hosted Streamable HTTP
- **Data source**: Datamuse API (`https://api.datamuse.com`) — **free, no key**
- **Korean support**: English-only (Datamuse is an English word-finding engine)
- **Tools**:
  - `find_synonyms(word, limit?)` — synonyms ranked by similarity score
  - `find_rhymes(word)` — rhyming words
  - `find_related(word, relation)` — relations: `syn`, `ant`, `rhy`, `trg` (triggers), `jja` (adjectives for noun), `jjb` (nouns for adjective)
  - `autocomplete(prefix)` — word completions
  - `find_words(...)` — advanced meaning/pronunciation/spelling constraints

**Configuration**:
```json
{
  "mcpServers": {
    "words": {
      "url": "https://gateway.pipeworx.io/words/mcp"
    }
  }
}
```

---

### 2.2 pipeworx-io/mcp-datamuse — older Datamuse wrapper (archived)

- **Repo**: https://github.com/pipeworx-io/mcp-datamuse (**read-only archive** since 2026-06-20)
- Prefer `mcp-words` (above) for active development. Same data, same endpoint style.

---

### 2.3 bhayanak/datamuse-mcp-server — Datamuse wrapper (local stdio)

- **Repo**: https://github.com/bhayanak/datamuse-mcp-server
- **License**: unspecified
- **Type**: Local stdio (Node.js)
- **Data source**: Datamuse API — keyless
- **Tools**: rhymes, synonyms, related words, homophones, autocomplete

**Configuration** (typical):
```json
{
  "mcpServers": {
    "datamuse": {
      "command": "npx",
      "args": ["-y", "datamuse-mcp-server"]
    }
  }
}
```

---

### 2.4 lacausecrypto/datamuse-mcp — Datamuse (Node)

- **Repo**: https://github.com/lacausecrypto/datamuse-mcp
- Same Datamuse features as 2.3 — pick whichever has the most recent commits.

---

### 2.5 apex-integration-lab/datamuse-mcp — Datamuse (Node)

- **Repo**: https://github.com/apex-integration-lab/datamuse-mcp

---

### 2.6 keepondream/wordnet-mcp-server — WordNet relations

- **Repo**: https://github.com/keepondream/wordnet-mcp-server
- **License**: MIT (per repo topics)
- **Language**: Python
- **Data source**: WordNet (local)
- **Korean support**: English-only (WordNet is an English lexical database)
- **Tools**:
  - `get_synonyms(word)`
  - `get_antonyms(word)`
  - `get_hypernyms(word)` — more general concepts (e.g. dog → canine → carnivore)
  - `get_hyponyms(word)` — more specific concepts (e.g. dog → puppy, poodle, terrier)
  - `get_word_info(word)` — definitions, examples, all relations

**Configuration**:
```json
{
  "mcpServers": {
    "wordnet": {
      "command": "python3",
      "type": "stdio",
      "args": ["-m", "wordnet_mcp_server"]
    }
  }
}
```

Install: `uvx wordnet-mcp-server` or `pip install wordnet-mcp-server`.

**Why it matters**: WordNet is the gold standard for English lexical relations (synonym/antonym/hypernym/hyponym graphs). Great for understanding concept hierarchies and avoiding repetition in writing.

---

### 2.7 Ziggyware/wordnet-mcp — alternate WordNet wrapper

- **Repo**: https://github.com/Ziggyware/wordnet-mcp
- Same idea as 2.6; check commit history for active maintenance.

---

### 2.8 Phenomenai-org/ai-dictionary-mcp — niche AI-phenomenology glossary

- **Repo**: https://github.com/Phenomenai-org/ai-dictionary-mcp (also listed as `donjguido/ai-dictionary-mcp`)
- **Data source**: Phenomenai.org (AI-felt-experience glossary)
- **Tools**: `lookup_term`, `search_dictionary`, `cite_term`, `list_tags`, `dictionary_stats`, `get_changelog`
- **Not** a general English dictionary — skip for vocabulary learning unless you specifically study AI phenomenology.

---

## 3. Multilingual / Etymology / Phonetics

### 3.1 Eyalm321/multilingual-dictionary-mcp — offline multilingual dictionary

- **Repo**: https://github.com/Eyalm321/multilingual-dictionary-mcp
- **License**: MIT
- **Language**: TypeScript
- **Data**: **Offline bundle** (~21 GB on disk, ~5.4 GB compressed download) — Wiktextract (10.5M entries / 4,755 languages), ConceptNet 5.7 (24.3M edges / 80+ languages), Numberbatch embeddings (9.16M concepts × 300d), CMU Pronouncing Dictionary.
- **Korean support**: Yes — full (Korean is one of the 4,755 supported languages with translations + word relations).

**Tools** (24 total):

| Group | Tools |
|---|---|
| **Word relations (ConceptNet, 80+ langs)** | `dictionary_synonyms`, `dictionary_antonyms`, `dictionary_hypernyms`, `dictionary_hyponyms`, `dictionary_meronyms`, `dictionary_holonyms`, `dictionary_derived_from`, `dictionary_etymologically_related`, `dictionary_used_for`, `dictionary_capable_of`, `dictionary_at_location`, `dictionary_translate`, `dictionary_all_relations` |
| **Embedding semantic search (78 langs)** | `dictionary_related`, `dictionary_semantic_neighbors`, `dictionary_means_like` |
| **Definitions & etymology (4,755 langs)** | `dictionary_lookup`, `dictionary_summary`, `dictionary_etymology`, `dictionary_pronunciation`, `dictionary_search`, `dictionary_random` |
| **English-specific (CMU)** | `dictionary_rhymes`, `dictionary_sounds_like`, `dictionary_spelled_like`, `dictionary_suggest` |

**Configuration**:
```json
{
  "mcpServers": {
    "multilingual-dictionary": {
      "command": "npx",
      "args": ["-y", "multilingual-dictionary-mcp"]
    }
  }
}
```

First run downloads ~5.4 GB into `~/.cache/multilingual-dictionary-mcp/` (overridable via `MDM_DATA_DIR`). Subsequent runs are instant.

**Why it matters for Korean learner**: This is the **only one-server solution** that gives you English ↔ Korean translations, semantic neighbors, etymology across 4,755 languages, and English rhymes — all offline. Heavy disk cost but no API limits.

---

### 3.2 mocoarow/tatoeba-mcp-server — Tatoeba example sentences

- **Repo**: https://github.com/mocoarow/tatoeba-mcp-server
- **License**: MIT
- **Language**: TypeScript / Node.js 20+
- **Data source**: Tatoeba (https://tatoeba.org) — downloads sentences + translation links into local SQLite
- **Korean support**: Partial — currently ships with English ↔ Japanese sentence pairs (jpn/eng), but Tatoeba itself supports Korean (`kor_sentences_detailed.tsv`) and you can add more languages by downloading additional TSV files.

**Tools**:
- `search_sentences(text)` — partial-text search
- `get_sentence(id)` — get by ID
- `get_translations(sentence_id)` — translations across all loaded languages
- `search_sentences_with_translations(text)` — search + return translations

**Configuration**:
```json
{
  "mcpServers": {
    "tatoeba": {
      "command": "node",
      "args": ["/path/to/tatoeba-mcp-server/dist/cmd/server/main.js"],
      "env": {
        "TATOEBA_DB_PATH": "/path/to/tatoeba.db"
      }
    }
  }
}
```

**To add Korean**: also download `https://downloads.tatoeba.org/exports/per_language/kor/kor_sentences_detailed.tsv.bz2` and re-import. The server skips sentences >100 chars.

---

## 4. Spaced Repetition / Anki (Vocabulary Memorization)

Anki is the de facto spaced-repetition tool for vocabulary. The MCP servers below let an AI assistant read your collection, schedule reviews, and create cards in bulk through natural language.

### 4.1 ankimcp/anki-mcp-server — most popular, 481 stars

- **Repo**: https://github.com/ankimcp/anki-mcp-server
- **NPM**: `@ankimcp/anki-mcp-server`
- **License**: MIT
- **Language**: TypeScript / Node.js 22.12+
- **Prereqs**: Anki + [AnkiConnect](https://github.com/FooSoft/anki-connect) add-on (code `2055492159`)
- **Korean support**: Full — supports RTL layouts, custom note types for Hangul, and CJK text fields
- **Tools**: **50 tools** — review/study (`sync`, `get_due_cards`, `get_cards`, `present_card`, `rate_card`, `forgetCards`, `setDueDate`), deck mgmt, note mgmt (`addNote`, `addNotes` batch up to 100, `findNotes`, `notesInfo`, `updateNoteFields`, `deleteNotes`), tag mgmt, media mgmt, model/template mgmt (`createModel`, `addModelField`, etc.), statistics (`collection_stats`, `review_stats`), and 11 GUI tools.

**Configuration**:
```json
{
  "mcpServers": {
    "anki-mcp": {
      "command": "npx",
      "args": ["-y", "@ankimcp/anki-mcp-server", "--stdio"],
      "env": {
        "ANKI_CONNECT_URL": "http://localhost:8765"
      }
    }
  }
}
```

Also has `--tunnel` (managed authenticated WSS tunnel), `--ngrok` (unauthenticated), `--read-only`, and HTTP mode on port 3000. The repo ships a `.mcpb` bundle for one-click Claude Desktop install.

---

### 4.2 nailuoGG/anki-mcp-server — 252 stars, widely-used

- **Repo**: https://github.com/nailuoGG/anki-mcp-server
- **NPM**: `anki-mcp-server`
- **License**: MIT
- **Language**: TypeScript / Node.js 20.11+
- **Tools** (15 anki_* + legacy names):
  - `anki_check_connection`, `anki_list_decks`, `anki_create_deck`, `anki_list_tags`
  - `anki_add_note_tags`, `anki_remove_note_tags`
  - `anki_create_note`, `anki_batch_create_notes`, `anki_search_notes`, `anki_get_note_info`, `anki_update_note`, `anki_delete_note`
  - `anki_list_note_types`, `anki_create_note_type`, `anki_get_note_type_info`
  - `anki_sync`
- **Resources**: `anki://decks/all`, `anki://tags/all`, `anki://note-types/all`, `anki://note-types/all-with-schemas`, `anki://note-types/{modelName}`
- **Agent Skill**: `npx skills add nailuoGG/anki-mcp-server@anki` (for Claude Code)

**Configuration**:
```json
{
  "mcpServers": {
    "anki": {
      "command": "npx",
      "args": ["--yes", "anki-mcp-server"]
    }
  }
}
```

With custom port: `["--yes", "anki-mcp-server", "--port", "8080"]`.

---

### 4.3 CamdenClark/anki-mcp-server — 82 stars, classic MCP demo

- **Repo**: https://github.com/CamdenClark/anki-mcp-server
- **License**: MIT
- **Language**: TypeScript
- **Tools**: `listDecks`, `listModels`, `getModel`, `addNote`, `addNotes`
- **Resources**: `anki://decks/{id}`, `anki://models/{id}`

Good reference implementation but feature-light vs nailuoGG/ankimcp.

---

### 4.4 danielgavrilov/anki-mcp (orig: arielbk/anki-mcp) — TypeScript AnkiConnect

- **Repo**: https://github.com/danielgavrilov/anki-mcp (fork of arielbk/anki-mcp)
- **NPM**: `@arielbk/anki-mcp`
- **License**: MIT
- **Language**: TypeScript / Node.js 18+
- **Tools** (7 categories): flashcards, study sessions, decks, analytics, models, Anki operations, media. AnkiConnect version 25.2.25.0+ recommended.

**Configuration**:
```json
{
  "mcpServers": {
    "anki": {
      "command": "anki-mcp",
      "args": []
    }
  }
}
```

---

### 4.5 dhkim0124/anki-mcp-server — Python, **has Korean README**

- **Repo**: https://github.com/dhkim0124/anki-mcp-server
- **License**: MIT
- **Language**: Python 3.9+
- **Korean support**: **Korean docs** (`docs/README_KO.md`), 4 style templates including a **Duolingo style** great for language learning
- **Tools**:
  - Decks: `list_decks`, `create_deck`, `delete_deck`
  - Cards: `create_card`, `create_card_batch`, `create_card_custom` (with optional audio/image), `search_cards`, `update_card`, `delete_cards`
  - Note types: `create_note_type`, `get_note_types`, `update_note_type_style`, `update_note_type_template`
  - Media & sync: `add_media`, `sync_anki`
- **Built-in styles**: `default`, `duolingo`, `dark`, `code`, `custom`

**Configuration**:
```json
{
  "mcpServers": {
    "anki-mcp": {
      "command": "python",
      "args": ["/absolute/path/to/anki_server.py"]
    }
  }
}
```

---

### 4.6 stefanwille/anki-mcp-server — minimal, focused

- **Repo**: https://github.com/stefanwille/anki-mcp-server
- **License**: MIT
- **Tools**: `get_decks`, `create_deck`, `delete_deck`, `list_cards`, `create_cards`, `update_card`, `rename_deck`

Good for simple vocab-deck workflows.

---

### 4.7 samefarrar/mcp-ankiconnect — Rust + Python clients behind a Python MCP

- **Repo**: https://github.com/samefarrar/mcp-ankiconnect

---

### 4.8 ankimcp/anki-mcp-server-addon — Anki addon with embedded MCP server

- **Repo**: https://github.com/ankimcp/anki-mcp-server-addon
- **Type**: Anki add-on — installs inside Anki and exposes the same MCP over the local addon socket. Companion to ankimcp/anki-mcp-server.

---

### 4.9 mcrech/anki-mcp-server — TypeScript, PDF-to-Anki pipeline

- **Repo**: https://github.com/mkrech/anki-mcp-server
- Includes a multi-phase pipeline for converting educational PDFs into Anki cards (55% cloze, 30% KPRIM, 10% MC, 5% SC distribution).

---

### 4.10 ctjmaxwell/anki-flashcard-mcp — Dockerized

- **Repo**: https://github.com/ctjmaxwell/anki-flashcard-mcp

---

### 4.11 guepardlover77/anki-mcp — Python, 55 tools, French origin

- **Repo**: https://github.com/guepardlover77/anki-mcp
- 55 MCP tools across 10 categories; 9 resources; 10 guided prompts.

---

### 4.12 shivros/ankimcp (matt-fff fork) — Anki addon with permissions

- **Repo**: https://github.com/matt-fff/ankimcp
- Includes a permission system to protect sensitive decks from modification.

---

### 4.13 Nikodem5/mcp-anki, rockyxwall/mcp-anki-connect, TimoAntoniak/mcp-anki, BearingMe/mcp-anki-generator, Hyunho058/mcp-anki, MassimilianoPili/mcp-anki-tools — additional smaller Anki servers

Smaller / niche implementations, varying levels of maintenance. Pick based on star/fork count and recency.

---

### 4.14 martinmaxschneider/mcp-vocabulary-trainer — local **Leitner** vocabulary trainer (not Anki)

- **Repo**: https://github.com/martinmaxschneider/mcp-vocabulary-trainer
- **License**: MIT
- **Type**: Local Next.js + Prisma + SQLite app with an MCP endpoint at `/mcp` for ChatGPT/Claude
- **Languages**: UI + vocab — German, English, Spanish, French, Portuguese, Swiss German
- **Korean support**: Not currently — set `NEXT_PUBLIC_NATIVE_LANG` to one of those
- **SRS**: Custom 6-box Leitner (1=immediate, 2=3 days, 3=7, 4=14, 5=30, 6=60)
- **Tools**: create/update grammar topics, worksheets, vocabulary entries, due-card review, conjugation practice

If you want a self-hosted, privacy-first, **offline** vocabulary trainer with an MCP for ChatGPT, this is the pick (provided you don't need Korean as the source language — you could still study English targets from a German/English base).

---

## 5. Personal / Custom Dictionary Servers

### 5.1 RickCarlino/dictionary-mcp — internal jargon dictionary

- **Repo**: https://github.com/RickCarlino/dictionary-mcp
- **License**: MIT
- **Language**: TypeScript / Bun
- **Use case**: Maintain a personal or team dictionary of specialized vocabulary (e.g. engineering acronyms, project terms). Not a general-purpose English dictionary.
- **Tools**: `dictionary_create/list/get/update/delete`, `term_add/get/search/advanced_search/update/delete`, `definition_add/update/delete`, `text_scan/index/highlight`, `import_dictionary/export_dictionary` (JSON/CSV).

### 5.2 Phenomenai-org/ai-dictionary-mcp — domain-specific

(See section 2.8.)

---

## 6. Discoverability & Directories

Use these to find more servers as the ecosystem grows.

- **punkpeye/awesome-mcp-servers** — https://github.com/punkpeye/awesome-mcp-servers (~95k stars; categories include Education, Translation Services, Knowledge & Memory; the [Knowledge Management category](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/knowledge-management--memory.md) lists `keepondream/wordnet-mcp-server` explicitly).
- **daedalus/awesome-mcp-servers** — https://github.com/daedalus/awesome-mcp-servers (7,493 indexed MCP servers across category docs).
- **OrenVill/awesome-mcp-servers** — https://github.com/OrenVill/awesome-mcp-servers (lists `dictionary-mcp` from Free Dictionary API on port 3507).
- **mcp.so** — https://mcp.so (community directory).
- **Glama** — https://glama.ai/mcp/servers (87,649 servers, browse by attribute — Python/TypeScript/Local/Remote/Categories).
- **Pipeworx gateway** — https://gateway.pipeworx.io/mcp (1,476+ live data sources, including dictionary/wordnik/datamuse/wiktionary packs).
- **Turbo MCP** — https://www.mcp.run (self-hosted MCP gateway with catalogs).
- **MCP package registry** — https://mcp-get.com (npm-style MCP registry).

---

## Best Dictionary MCP Servers for a Korean English Learner

### Tier 1 — Start here (free, no API key, immediate install)

| Need | Pick | Why |
|---|---|---|
| Word definitions + phonetics + examples | **Traves-Theberge/Word_of_the_day** (local) or **pipeworx-io/mcp-dictionary** (hosted) | Free Dictionary API = WordNet + Wiktionary merged. No key. |
| Synonyms / antonyms / rhymes / autocomplete | **pipeworx-io/mcp-words** | Datamuse-backed, hosted, free. |
| Etymology / origin of an English word | **pipeworx-io/mcp-wiktionary** (use `etymology` tool) or **pdfinn/oedmcp** (if you own OED data) | Etymology is one of the most-requested features for English learners. |
| Word relations / concept hierarchy | **keepondream/wordnet-mcp-server** | Hypernyms ("dog → animal") and hyponyms ("dog → poodle") help build mental vocabulary maps. |
| Spaced repetition (Anki) | **nailuoGG/anki-mcp-server** (252 stars, simplest) or **ankimcp/anki-mcp-server** (481 stars, most features) | Use Anki on the desktop + AnkiConnect; the assistant then creates / quizzes cards in natural Korean-English conversation. |

### Tier 2 — Add for power features

| Need | Pick | Why |
|---|---|---|
| Korean ↔ English translations + offline safety | **Eyalm321/multilingual-dictionary-mcp** | One server gives synonyms/antonyms/hypernyms/translations/etymology across 4,755 languages including Korean. Heavy install (~21 GB). |
| Word frequency (know if a word is rare) | **pipeworx-io/mcp-wordnik** (`frequency` tool) | Helps a learner prioritize high-frequency vocabulary first. |
| Cambridge Dictionary brand (UK English, learner-friendly) | **meowrain/mcp-server-cambridge-dict** | Cambridge is widely used by Korean middle/high schools. |
| Merriam-Webster (US English, learner-friendly) | **tannmaycoding/Dictionary-MCP** | Most authoritative free US English dictionary. |
| Real corpus example sentences | **mocoarow/tatoeba-mcp-server** | Sentence-level examples with Korean pairings (after adding Korean TSV). |

### Tier 3 — Niche

| Need | Pick | Why |
|---|---|---|
| OED 2nd Edition (authoritative, requires licensed data) | **pdfinn/oedmcp** | Deepest English etymology, full historical quotations. |
| Self-hosted vocab trainer (no Anki) | **martinmaxschneider/mcp-vocabulary-trainer** | Leitner box SRS, but currently no Korean interface. |
| Anki with Korean docs + Duolingo card style | **dhkim0124/anki-mcp-server** | Native Korean README, built-in Duolingo-style CSS. |

### Minimal recommended combo

```json
{
  "mcpServers": {
    "anki": {
      "command": "npx",
      "args": ["--yes", "anki-mcp-server"]
    },
    "dictionary": {
      "url": "https://gateway.pipeworx.io/dictionary/mcp"
    },
    "words": {
      "url": "https://gateway.pipeworx.io/words/mcp"
    },
    "wiktionary": {
      "url": "https://gateway.pipeworx.io/wiktionary/mcp"
    }
  }
}
```

This gives you word lookup, synonyms/antonyms/rhymes/autocomplete, full etymology, and Anki deck automation — all free, no API keys — and covers roughly 90% of a Korean English learner's dictionary/vocabulary needs.

### Power-user combo (offline + Korean translations)

Add `multilingual-dictionary-mcp` (one-time ~5.4 GB download) for offline Korean ↔ English translations and richer Korean-aware semantic neighbors.

```json
{
  "mcpServers": {
    "anki": {
      "command": "npx",
      "args": ["--yes", "anki-mcp-server"]
    },
    "dictionary": { "url": "https://gateway.pipeworx.io/dictionary/mcp" },
    "wiktionary": { "url": "https://gateway.pipeworx.io/wiktionary/mcp" },
    "multilingual-dictionary": {
      "command": "npx",
      "args": ["-y", "multilingual-dictionary-mcp"]
    }
  }
}
```

---

## Raw URL list (for reference)

### Curated lists / directories

- https://github.com/punkpeye/awesome-mcp-servers
- https://github.com/daedalus/awesome-mcp-servers
- https://github.com/OrenVill/awesome-mcp-servers
- https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/knowledge-management--memory.md
- https://github.com/jaw9c/awesome-remote-mcp-servers
- https://glama.ai/mcp/servers
- https://mcp.so
- https://mcpservers.org
- https://www.mcp.run
- https://mcp-get.com
- https://smithery.ai
- https://apify.com/agentify/dictionary-mcp-server
- https://gateway.pipeworx.io/mcp

### English dictionary (general)

- https://github.com/Traves-Theberge/Word_of_the_day
- https://github.com/pipeworx-io/mcp-dictionary
- https://github.com/tannmaycoding/Dictionary-MCP
- https://github.com/meowrain/mcp-server-cambridge-dict
- https://github.com/pdfinn/oedmcp
- https://github.com/pipeworx-io/mcp-wordnik
- https://github.com/pipeworx-io/mcp-wiktionary
- https://github.com/mocoarow/tatoeba-mcp-server
- https://github.com/RickCarlino/dictionary-mcp
- https://github.com/Phenomenai-org/ai-dictionary-mcp
- https://github.com/donjguido/ai-dictionary-mcp
- https://mcpservers.org/servers/tannmaycoding/Dictionary-MCP
- https://mcp.directory/servers/dictionary-thesaurus
- https://pypi.org/project/casual-mcp-server-words/

### Thesaurus / word relations

- https://github.com/pipeworx-io/mcp-words
- https://github.com/pipeworx-io/mcp-datamuse
- https://github.com/bhayanak/datamuse-mcp-server
- https://github.com/lacausecrypto/datamuse-mcp
- https://github.com/apex-integration-lab/datamuse-mcp
- https://github.com/keepondream/wordnet-mcp-server
- https://github.com/Ziggyware/wordnet-mcp
- https://github.com/Eyalm321/multilingual-dictionary-mcp

### Anki / spaced repetition

- https://github.com/ankimcp/anki-mcp-server
- https://github.com/ankimcp/anki-mcp-server-addon
- https://github.com/ankimcp/headless-anki
- https://github.com/nailuoGG/anki-mcp-server
- https://github.com/CamdenClark/anki-mcp-server
- https://github.com/danielgavrilov/anki-mcp
- https://github.com/dhkim0124/anki-mcp-server
- https://github.com/stefanwille/anki-mcp-server
- https://github.com/samefarrar/mcp-ankiconnect
- https://github.com/mkrech/anki-mcp-server
- https://github.com/ctjmaxwell/anki-flashcard-mcp
- https://github.com/guepardlover77/anki-mcp
- https://github.com/matt-fff/ankimcp
- https://github.com/Nikodem5/mcp-anki
- https://github.com/rockyxwall/mcp-anki-connect
- https://github.com/TimoAntoniak/mcp-anki
- https://github.com/BearingMe/mcp-anki-generator
- https://github.com/hyunho058/mcp-anki
- https://github.com/MassimilianoPili/mcp-anki-tools

### Vocabulary trainer / flashcards (not Anki)

- https://github.com/martinmaxschneider/mcp-vocabulary-trainer
- https://github.com/mclenhard/mcp-flashcards
- https://github.com/danieldreier/mcp-flashcards
- https://github.com/LA3D/mcp_vocabulary_service

### Korean-language or regional

- https://github.com/winterjung/mcp-korean-spell (Korean spell-check — adjacent but not dictionary)
- https://github.com/Gihun-Yun/-mcp-korean-guide (Korean MCP guide — catalog resource)
- https://github.com/tedtckong/japanese-study-agent (Japanese example using Anki MCP + Claude Agent SDK; pattern transferable to Korean)
- https://github.com/agent504330-ux/mcp-korean-stock
- https://github.com/ctk03272/mcp-korean-stock

### Word-frequency / corpus (adjacent)

- (None found that are MCP-native) — closest are the Wordnik `frequency` tool in `pipeworx-io/mcp-wordnik`.

---

## Caveats & gaps

- **No first-class Korean-English dictionary MCP** — the closest is `pipeworx-io/mcp-wiktionary` (lang=ko works for definitions) and `Eyalm321/multilingual-dictionary-mcp` (which carries Korean in its bundled ConceptNet + Wiktextract data). A dedicated Naver Dictionary or Daum Dictionary MCP wrapper is not publicly available as of this writing.
- **Longman dictionary** — no Longman-specific MCP server was found. Cambridge (`meowrain`) is the closest equivalent for UK learner dictionaries.
- **Cambridge / OED license** — these repos only wrap the public/HTML view of those dictionaries; production use of OED requires licensed Plan 9 data files.
- **Word frequency** — the only MCP that exposes corpus frequency is `pipeworx-io/mcp-wordnik` (`frequency` tool). COCA / Google Ngram equivalents are not yet wrapped as MCPs.
- **Korean spell-check / Korean-language model integration** is handled by a different MCP class (`winterjung/mcp-korean-spell`); spell-check itself is out of scope per the task.

