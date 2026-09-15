# MCP Servers for Grammar Checking & Proofreading
**Research for**: Korean learner of English using opencode
**Last updated**: 2026-09-15
**Scope**: MCP servers (Model Context Protocol) that provide grammar checking, proofreading, and writing-assistance tools callable from AI clients like Claude Desktop, Claude Code, Cursor, Windsurf, and **opencode**.

---

## Executive Summary

| # | Server | Free / Paid | Korean-L1 Friendly | Best For |
|---|---|---|---|---|
| 1 | **bln-mcp-grammar-server** (BeLikeNative) | **Free**, no API key | ✅ **L1-aware** | Korean-learner tuned explanations |
| 2 | grammar-police-mcp | Free | ❌ | Passive middleware auto-correct |
| 3 | mcp-grammar-checker (olga1988olga) | Free (rate-limited public API) | ⚠️ via language param | General public LanguageTool access |
| 4 | languagetool-mcp-server (dpesch) | **Paid** — LanguageTool Pro | ⚠️ via language param | Pro-grade grammar (40k chars/text) |
| 5 | writing-tools-mcp (wdm0006) | Free (MIT) | ❌ | Readability + AI detection + style |
| 6 | writestat-mcp (labeveryday) | Free (GPL-3.0) | ❌ | Readability + AI-pattern detection |
| 7 | prose-rich-mcp (justinritchie) | Free | ❌ | 5 linters + AI-tell detector |
| 8 | lexilint-mcp (raunakkathuria) | Free tier + Premium | ❌ | Offline spell + BYOK grammar |
| 9 | grammarly-mcp (BjornMelin) | **Paid** (Grammarly Pro + Browserbase) | ❌ | AI-detect + plagiarism |
| 10 | wsc-mcp (theserverlessdev) | Free + paid tiers | ❌ | AI-slop + style linter |
| 11 | ProWritingAid via viaSocket | **Paid** | ❌ | Detailed writing reports |
| 12 | grammar-fix-ai-mcp | Free | ❌ | AI-powered fix |
| 13 | mcp-server-pronunciation (JuhongPark) | Free | ✅ **Korean-L1 profile** | Voice + grammar + fluency coaching |
| 14 | Microsoft Style Guide MCP | Free | ❌ | Microsoft-style docs |
| 15 | Australian Style Manual MCP | Free | ❌ | Government plain-English style |

> **🏆 Best Grammar MCP for English Writing Practice (Korean learner):**
> **bln-mcp-grammar-server** — the only MCP server designed *specifically* for non-native English speakers with **L1-aware explanations**; **no API key required**; runs locally; 70 rules across grammar, style, tone, and translation.

---

## 1. bln-mcp-grammar-server — BeLikeNative (RECOMMENDED for Korean learners)

**Repository**: https://github.com/theluckystrike/bln-mcp-grammar-server
**NPM**: runs via 
ode src/index.mjs
**License**: MIT
**Free / Paid**: ✅ **100% Free, no API key**
**Languages**: English (with L1-aware explanations configurable to any language, including Korean)

### Why it's the best for a Korean learner
This server is **the only one explicitly designed for non-native English speakers**. Its check_grammar tool accepts a language parameter representing the *writer's* native language, so when you set language: "ko" it produces Korean-targeted explanations of English errors (e.g., "이 문장의 어순은 한국어 화자가 자주 틀리는 패턴입니다").

### Tools
| Tool | Description | Processing |
|---|---|---|
| check_grammar | Grammar, spelling, punctuation + **L1-aware explanations** | Local rule-based (50+ regex rules) |
| improve_writing | Style, wordiness, passive voice, sentence length | Local rule-based |
| 	ranslate | Translate between languages | Returns prompt for host AI |
| djust_tone | Formal/casual/professional/diplomatic etc. | Returns prompt for host AI |

### Configuration
\\\jsonc
// opencode.jsonc (or claude_desktop_config.json)
{
  "mcp": {
    "belikenative": {
      "type": "local",
      "command": ["node", "/absolute/path/to/mcp-server/src/index.mjs"],
      "enabled": true
    }
  }
}
\\\

### Transport: stdio (local)

---

## 2. grammar-police-mcp

**Repository**: https://github.com/acforu/grammar-police-mcp
**NPM**: 
pm install -g grammar-police-mcp
**License**: MIT
**Free / Paid**: ✅ **Free**
**Languages**: English (general; no L1 tuning)

### How it works
Designed as a **middleware** that intercepts your raw input. You add a system-prompt instruction telling Claude to call check_grammar on every message before responding. The tool returns correction hints, then the LLM fixes them.

### Configuration
\\\jsonc
// opencode.jsonc
{
  "mcp": {
    "grammar-police": {
      "type": "local",
      "command": ["npx", "-y", "grammar-police-mcp"],
      "enabled": true
    }
  }
}
\\\

Then add to your agent's system prompt / CLAUDE.md:
\\\markdown
## Tool Usage
You have access to a tool named \grammar-police\. Call the \check_grammar\ tool with the user's raw input to check for English grammar errors before generating your response.
\\\

---

## 3. mcp-grammar-checker (olga1988olga) — Free public LanguageTool

**Repository**: https://github.com/olga1988olga/mcp-grammar-checker
**Glama**: https://glama.ai/mcp/servers/olga1988olga/mcp-grammar-checker
**License**: MIT
**Free / Paid**: ✅ **Free** (rate-limited public LanguageTool API); can self-host for unlimited use

### Tool
- check_grammar(text: str, language: str = "de-DE") → returns issues with suggestions + context
- Supports any language LanguageTool supports (en-US, en-GB, ko, de-DE, etc.)

### Configuration
\\\jsonc
{
  "mcp": {
    "grammar-checker": {
      "type": "local",
      "command": ["uv", "run", "--directory", "/absolute/path/to/mcp-grammar-checker", "python", "server.py"],
      "enabled": true
    }
  }
}
\\\

> Note: uses the public pi.languagetool.org which is rate-limited. Self-host LanguageTool for production.

---

## 4. languagetool-mcp-server (dpesch) — Pro LanguageTool

**Repository (Codeberg)**: https://codeberg.org/dpesch/languagetool-mcp-server
**NPM**: @dpesch/languagetool-mcp-server → 
px @dpesch/languagetool-mcp-server
**NPM Registry**: https://www.npmjs.com/package/%40dpesch%2Flanguagetool-mcp-server
**License**: Open source
**Free / Paid**: ⚠️ **PAID** — requires LanguageTool Pro subscription (free tier has no API)

### Why consider it
Uses the official LanguageTool Pro API: **40,000 characters per check**, color-coded suggestions (spelling 🟥 grammar 🟧 punctuation 🟨 style 🟦 typography ⚪ other ⚫), picky mode for stricter checking, custom rule enable/disable.

### Tools
- lt_check_text — full check with categorized suggestions
- lt_check_text_summary — short version
- lt_list_languages — all supported language codes

### Configuration
\\\jsonc
{
  "mcp": {
    "languagetool": {
      "type": "local",
      "command": ["npx", "-y", "@dpesch/languagetool-mcp-server"],
      "enabled": true,
      "environment": {
        "LANGUAGETOOL_API_KEY": "your-pro-api-key"
      }
    }
  }
}
\\\

---

## 5. writing-tools-mcp (wdm0006)

**Repository**: https://github.com/wdm0006/writing-tools-mcp
**Stars**: ~10
**License**: MIT
**Free / Paid**: ✅ **Free, open source**
**Languages**: English only (spaCy + textstat + GPT-2)

### Tools (15+)
| Tool | Purpose |
|---|---|
| list_tools | List available tools |
| character_count / word_count | Counts |
| spellcheck | Misspelled words |
| eadability_score | Flesch, Kincaid, Fog (full/section/paragraph) |
| eading_time | Estimated reading time |
| keyword_density / keyword_frequency / 	op_keywords / keyword_context | Keyword analysis |
| passive_voice_detection | Detect passive voice |
| perplexity_analysis | GPT-2-based AI detection |
| stylometric_analysis | Sentence length, TTR, POS ratios, readability grades, Burrows' Delta — z-scored against a corpus baseline |
| stylometric_delta | Compare draft vs revision |
| nalyze_sections | Per-section rollup |

### Configuration
\\\jsonc
{
  "mcp": {
    "writingtools": {
      "type": "local",
      "command": ["uvx", "--from", "git+https://github.com/wdm0006/writing-tools-mcp", "writing-tools-mcp"],
      "enabled": true
    }
  }
}
\\\

> Pre-install spaCy: \uv pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl\

---

## 6. writestat-mcp (labeveryday)

**Repository**: https://github.com/labeveryday/writestat-mcp
**PyPI**: https://pypi.org/project/writestat-mcp/
**License**: GPL-3.0
**Free / Paid**: ✅ **Free**

### Tools
- nalyze_text — Flesch-Kincaid, SMOG, etc.
- ind_hard_sentences — Complex sentences with explanations
- check_ai_phrases — Pattern-based AI detection (60+ patterns)
- detect_ai_ml — ML detection via GPT-2 perplexity (optional [ml] extra)
- atch_analyze — Parallel batch processing
- compare_texts — Before/after comparison

### Configuration
\\\jsonc
{
  "mcp": {
    "writestat": {
      "type": "local",
      "command": ["uvx", "writestat-mcp"],
      "enabled": true
    }
  }
}
\\\

Or with ML detection: \uvx "writestat-mcp[ml]"\ (~500 MB download).

---

## 7. prose-rich-mcp (justinritchie)

**Repository**: https://github.com/justinritchie/prose-rich-mcp
**License**: Open source
**Free / Paid**: ✅ **Free, no API key, no network**

### Tools (six + one combined)
| Tool | What it catches |
|---|---|
| lint_proselint | Adverbs, clichés, hyperbole, redundancy, vague modifiers |
| lint_alex | Gender/ableist/racial insensitive language |
| lint_writegood | Passive voice, weasel words, lexical illusions |
| lint_blocklint | Non-inclusive identifiers (master/slave) |
| eadability_stats | Flesch, Flesch-Kincaid, Gunning Fog, SMOG, Coleman-Liau, ARI, Dale-Chall (via textstat) |
| check_ai_tells | LLM signature phrases ("delve", "leverage", "tapestry", "It's important to note") |
| udit_all | All six in one call |

### Prerequisite
\\\ash
npm install -g alex write-good
\\\

### Configuration
\\\jsonc
{
  "mcp": {
    "prose-rich": {
      "type": "local",
      "command": ["prose-rich-mcp"],
      "enabled": true
    }
  }
}
\\\

> Note: explicitly *not* a grammar checker — use LanguageTool or Claude for that. Best paired with writing-tools-mcp.

---

## 8. lexilint-mcp (raunakkathuria)

**NPM**: https://registry.npmjs.org/lexilint-mcp
**Glama**: https://glama.ai/mcp/servers/raunakkathuria/lexilint-mcp
**License**: Proprietary (Premium .99/mo or .99 lifetime; free tier limited)
**Free / Paid**: 💰 **Free tier + Premium**

### Tools
- spell_check — ✅ **100% offline**, en-US/en-GB, no API key, no tokens consumed
- grammar_check — BYOK (Gemini free, OpenAI/Anthropic require Premium)
- check_text — Combined spell + optional grammar

### Languages
Free: en-US, en-GB; Premium: es, fr, de, pl, ru, tr

### Configuration
\\\jsonc
{
  "mcp": {
    "lexilint": {
      "type": "local",
      "command": ["npx", "-y", "lexilint-mcp"],
      "enabled": true,
      "environment": {
        "GEMINI_API_KEY": "your-gemini-api-key"
      }
    }
  }
}
\\\

Get a free Gemini key at https://aistudio.google.com.

---

## 9. grammarly-mcp (BjornMelin)

**Repository**: https://github.com/BjornMelin/grammarly-mcp
**Stars**: 9
**License**: MIT
**Free / Paid**: ⚠️ **PAID** — Grammarly Pro (for AI detection + plagiarism) + Browserbase/Browser Use Cloud subscription

### How it works
**Automates Grammarly's web UI** via Stagehand + Browserbase browser automation. **Does NOT use Grammarly's API** (Grammarly doesn't expose one). Rewrites text via Claude to reduce AI-detection scores.

### Tool
- grammarly_optimize_text(text, mode, max_ai_percent, max_plagiarism_percent, max_iterations, tone, ...)

### Configuration
\\\jsonc
{
  "mcp": {
    "grammarly": {
      "type": "local",
      "command": ["node", "/path/to/grammarly-mcp/dist/server.js"],
      "enabled": true,
      "environment": {
        "BROWSER_PROVIDER": "stagehand",
        "BROWSERBASE_API_KEY": "bb_xxx",
        "BROWSERBASE_PROJECT_ID": "xxx"
      }
    }
  }
}
\\\

> Not recommended for Korean-learner use — overkill, expensive, and English-only.

---

## 10. wsc-mcp (Writing Style Checker)

**Repository**: https://github.com/theserverlessdev/wsc
**NPM**: https://npm.io/package/wsc-mcp
**License**: Open source
**Free / Paid**: ✅ Free; hosted MCP at cloudflare workers

### Tools
- check_text — All 8 detectors
- check_file — Local file analysis with .wscrc.json config
- ix_duplicates — Remove duplicate adjacent words
- list_word_lists — Inspect detector word lists

### Detection rules (counts)
- Weasel Words: 95
- Passive Voice: 260 irregular verbs + regular -ed
- Duplicate Words: adjacent, case-insensitive
- Long Sentences: threshold 30 words
- Nominalizations: 245 pairs (utilization → use)
- Hedging: 100 phrases
- Filler Adverbs: 139
- **AI Tells**: 98 words + 111 inflections + 83 phrases + 12 structural patterns ("delve", "leverage", "tapestry", "It's not just X — it's Y")

### Configuration
\\\jsonc
{
  "mcp": {
    "writing-style-checker": {
      "type": "local",
      "command": ["npx", "wsc-mcp"],
      "enabled": true
    }
  }
}
\\\

---

## 11. ProWritingAid via viaSocket (hosted)

**Listing**: https://viasocket.com/mcp/prowritingaid
**Free / Paid**: ⚠️ **PAID** (viaSocket free for lifetime under fair use; ProWritingAid subscription required)

### How it works
Hosted MCP endpoint connects AI clients (ChatGPT, Claude, Cursor) to ProWritingAid actions — grammar checking, style improvement, detailed reports.

> Not a self-hostable server. Requires viaSocket MCP endpoint URL. Limited documentation for opencode use.

---

## 12. grammar-fix-ai-mcp (MEOK AI Labs)

**PyPI**: https://pypi.org/project/grammar-fix-ai-mcp/
**Free / Paid**: ✅ Free

### Tools
- ix_grammar — Grammar errors, homophones, punctuation, capitalization
- check_spelling — Dictionary-based spell check
- improve_readability — Flesch-Kincaid etc.
- nalyze_tone — Formal/informal, positive/negative, assertive

---

## 13. mcp-server-pronunciation (JuhongPark) — **KOREAN-L1 PROFILE**

**Repository**: https://github.com/juhongpark/mcp-server-pronunciation
**PyPI**: https://pypi.org/project/mcp-server-pronunciation/
**Glama**: https://glama.ai/mcp/servers/JuhongPark/mcp-server-pronunciation
**License**: Open source
**Free / Paid**: ✅ **Free, 100% local**

> **This is unique** — the only MCP server with a bundled **Korean-L1 learner profile** that addresses typical Korean-speaker pronunciation patterns (r/l, th→s, final-cluster deletion, intrusive onset vowel). Voice-based — requires microphone.

### Tools
- converse — voice chat + light coaching
- practice — drill specific sentence with phoneme-level feedback
- quick_practice, etry, suggest_sentence, ecord, ssess, check_mic

### Configuration
\\\jsonc
{
  "mcp": {
    "pronunciation": {
      "type": "local",
      "command": ["uvx", "mcp-server-pronunciation"],
      "enabled": true
    }
  }
}
\\\

> Optional [phoneme] extra adds wav2vec2 forced alignment (~360 MB, ~95 MB RAM int8-quantized).

---

## 14. Microsoft Style Guide MCP (mbender-ms)

**Repository**: https://github.com/mbender-ms/mslearn-authoring-mcp-server
**License**: MIT
**Free / Paid**: ✅ **Free**

### Tools
- nalyze_content — Comprehensive style analysis
- get_style_guidelines — Retrieve specific rules
- suggest_improvements — Rewrite suggestions
- search_style_guide — Search official docs

Two versions: **web-enabled** (fetches live from learn.microsoft.com) and **offline**.

---

## 15. Australian Style Manual MCP (JeromeErasmus)

**Repository**: https://github.com/JeromeErasmus/mcp-style-guide
**License**: MIT
**Free / Paid**: ✅ **Free**

### Tools
- etch_style_page — Single page from Australian Government Style Manual
- search_style_content — Full-text search across 155+ pages
- download_all_content — Bulk download for offline use
- ewrite_with_style_guide — Apply guidelines to a document

### Configuration
\\\jsonc
{
  "mcp": {
    "style-manual-au": {
      "type": "local",
      "command": ["python", "/path/to/mcp_server_web.py"],
      "enabled": true
    }
  }
}
\\\

---

## How to Use These with opencode

### Config location
- **Project**: \<project>/opencode.jsonc\ (highest priority)
- **Global**: \~/.config/opencode/opencode.json\

### Basic structure
\\\jsonc
{
  "\": "https://opencode.ai/config.json",
  "mcp": {
    "belikenative": {
      "type": "local",
      "command": ["node", "/absolute/path/to/mcp-server/src/index.mjs"],
      "enabled": true
    },
    "writingtools": {
      "type": "local",
      "command": ["uvx", "--from", "git+https://github.com/wdm0006/writing-tools-mcp", "writing-tools-mcp"],
      "enabled": true
    }
  }
}
\\\

### Enable only for a specific agent (recommended for grammar tools)
\\\jsonc
{
  "\": "https://opencode.ai/config.json",
  "mcp": {
    "belikenative": {
      "type": "local",
      "command": ["node", "/absolute/path/to/mcp-server/src/index.mjs"],
      "enabled": true
    }
  },
  "tools": {
    "belikenative_*": false
  },
  "agent": {
    "english-coach": {
      "tools": {
        "belikenative_*": true
      }
    }
  }
}
\\\

### Environment variables (for BYOK servers)
\\\jsonc
{
  "mcp": {
    "languagetool-pro": {
      "type": "local",
      "command": ["npx", "-y", "@dpesch/languagetool-mcp-server"],
      "enabled": true,
      "environment": {
        "LANGUAGETOOL_API_KEY": "{env:LANGUAGETOOL_API_KEY}"
      }
    }
  }
}
\\\

### CLI commands (opencode v2)
- \opencode mcp list\ — show configured servers
- \opencode mcp auth <name>\ — OAuth handshake for remote server
- \opencode mcp debug <name>\ — diagnose connection

### Disable a server temporarily
Set \"enabled": false\ (v1) or \"disabled": true\ (v2) — keeps config intact.

---

## Recommended Stack for a Korean English Learner

For a single, well-rounded setup covering **grammar + style + readability + AI-tell detection + Korean-L1-specific tips**, without any paid subscriptions:

| Slot | Pick | Reason |
|---|---|---|
| **L1-aware grammar explanations** | ln-mcp-grammar-server | Only one built for Korean-style errors |
| **Strong grammar checker** | mcp-grammar-checker (olga1988olga) | LanguageTool free, supports en-US |
| **Readability + AI detection** | writing-tools-mcp | Most mature, has stylometric baseline comparison |
| **AI-tell detector** | prose-rich-mcp (check_ai_tells) or wsc-mcp | Catches LLM signatures so the learner knows not to mimic them |
| **Optional: spoken practice** | mcp-server-pronunciation | Korean-L1 phoneme profile + voice coaching |

### Drop the file into \~/.config/opencode/opencode.json\
\\\jsonc
{
  "\": "https://opencode.ai/config.json",
  "mcp": {
    "belikenative": {
      "type": "local",
      "command": ["node", "/absolute/path/to/bln-mcp-grammar-server/src/index.mjs"],
      "enabled": true
    },
    "grammar-checker": {
      "type": "local",
      "command": ["uv", "run", "--directory", "/path/to/mcp-grammar-checker", "python", "server.py"],
      "enabled": true
    },
    "writingtools": {
      "type": "local",
      "command": ["uvx", "--from", "git+https://github.com/wdm0006/writing-tools-mcp", "writing-tools-mcp"],
      "enabled": true
    },
    "prose-rich": {
      "type": "local",
      "command": ["prose-rich-mcp"],
      "enabled": true
    }
  }
}
\\\

---

## Decision Matrix

| Need | Use |
|---|---|
| Grammar explanations tuned for a Korean speaker | **bln-mcp-grammar-server** |
| Generic, free grammar checker | **mcp-grammar-checker** |
| Paid pro grammar (40k chars/check, picky mode) | **languagetool-mcp-server (dpesch)** |
| Readability + style analytics | **writing-tools-mcp** or **writestat-mcp** |
| AI-tell / AI-generation detection | **wsc-mcp** or **writing-tools-mcp** |
| 100% offline spell check + BYOK grammar | **lexilint-mcp** |
| Grammarly-equivalent features | **grammarly-mcp (BjornMelin)** — but requires Grammarly Pro + Browserbase |
| Detailed writing reports (ProWritingAid-style) | **ProWritingAid via viaSocket** |
| Voice-based practice with Korean-L1 phoneme profile | **mcp-server-pronunciation (JuhongPark)** |
| Microsoft / corporate style compliance | **mslearn-authoring-mcp-server** |
| Plain-English / government style | **mcp-style-guide (Australian Style Manual)** |

---

## Raw URLs (all sources preserved)

### GitHub / Codeberg repos
- https://github.com/theluckystrike/bln-mcp-grammar-server
- https://github.com/acforu/grammar-police-mcp
- https://codeberg.org/dpesch/languagetool-mcp-server
- https://github.com/wdm0006/writing-tools-mcp
- https://github.com/labeveryday/writestat-mcp
- https://github.com/justinritchie/prose-rich-mcp
- https://github.com/olga1988olga/mcp-grammar-checker
- https://github.com/BjornMelin/grammarly-mcp
- https://github.com/theserverlessdev/wsc
- https://github.com/mbender-ms/mslearn-authoring-mcp-server
- https://github.com/JeromeErasmus/mcp-style-guide
- https://github.com/juhongpark/mcp-server-pronunciation
- https://github.com/Marsmanleo/LinguaMCP
- https://github.com/languagetool-org/languagetool
- https://github.com/amperser/proselint
- https://github.com/btford/write-good
- https://github.com/winterjung/mcp-korean-spell
- https://github.com/gih2yun/bareun-mcp
- https://github.com/wsc-mcp

### NPM packages
- https://www.npmjs.com/package/grammar-police-mcp
- https://www.npmjs.com/package/%40dpesch%2Flanguagetool-mcp-server
- https://www.npmjs.com/package/wsc-mcp
- https://registry.npmjs.org/lexilint-mcp
- https://npm.io/package/wsc-mcp

### PyPI packages
- https://pypi.org/project/writestat-mcp/
- https://pypi.org/project/grammar-fix-ai-mcp/
- https://pypi.org/project/mcp-server-pronunciation/

### Glama / mcp.so / registry listings
- https://glama.ai/mcp/servers/olga1988olga/mcp-grammar-checker
- https://glama.ai/mcp/servers/raunakkathuria/lexilint-mcp
- https://glama.ai/mcp/servers/wdm0006/writing-tools-mcp
- https://glama.ai/mcp/servers/theluckystrike/bln-mcp-grammar-server
- https://glama.ai/mcp/servers/JuhongPark/mcp-server-pronunciation
- https://glama.ai/mcp/servers/justinritchie/prose-rich-mcp
- https://glama.ai/mcp/servers/morahan/spellchecker-mcp-server
- https://mcp.so/servers/lexilint
- https://mcprepository.com/BjornMelin/grammarly-mcp

### viaSocket / commercial
- https://viasocket.com/mcp/prowritingaid
- https://viasocket.com/mcp/wikipro/page/23

### Documentation
- https://dev.opencode.ai/docs/mcp-servers/
- https://opencode.ai/v2/docs/mcp-servers
- https://opencode.ai/docs/config/
- https://dev.languagetool.org/http-server.html
- https://modelcontextprotocol.io/

### Awesome / directory lists
- https://github.com/mcpHQ/awesome-mcp-servers
- https://github.com/wong2/awesome-mcp-servers
- https://github.com/daedalus/awesome-mcp-servers
- https://github.com/punkpeye/awesome-mcp-servers
- https://github.com/patriksimek/awesome-mcp-servers-2
- https://github.com/jaw9c/awesome-remote-mcp-servers
- https://github.com/tolkonepiu/best-of-mcp-servers
- https://mcpservers.org/
- https://mcpfind.org/blog/opencode-mcp-server-setup-guide

### Companion tools (raw linters, not MCP)
- https://github.com/amperser/proselint — proselint linter
- https://github.com/btford/write-good — write-good linter
- https://vale.sh/ — Vale style enforcer (mentioned by prose-rich-mcp README)
- https://languagetool.org/ — official LanguageTool site
- https://aistudio.google.com — free Gemini API key (for lexilint)
- https://www.browserbase.com — Browserbase for grammarly-mcp
- https://app.grammarly.com — Grammarly (UI-only access via grammarly-mcp)
- https://prowritingaid.com — ProWritingAid
- https://bareun.ai — Korean NLP (Bareun MCP)
