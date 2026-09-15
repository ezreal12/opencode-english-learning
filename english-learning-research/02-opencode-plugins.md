# OpenCode Plugins — Research for English Learning (Korean User Perspective)

> **Research date**: 2026-09-15
> **Audience**: Korean developer learning English through OpenCode
> **Scope**: Plugin system, discovery, known plugins, language-learning plugins, custom development

---

## 1. Plugin System Overview

### 1.1 What is an OpenCode Plugin?

OpenCode plugins are **JavaScript/TypeScript modules** that extend OpenCode's behavior by hooking into internal events and customizing behavior. Plugins can:
- Add new features (custom tools, slash commands, agents)
- Integrate with external services (TTS, translation, memory)
- Modify default behavior (transform messages, headers, system prompts)
- Add UI elements (TUI components, status indicators)

> Source: <https://opencode.ai/docs/plugins/>

### 1.2 Two Loading Methods

**Method A — From local files (auto-discovered):**

```
.opencode/plugins/          # Project-level
~/.config/opencode/plugins/ # Global
```

Files placed here are loaded automatically at startup.

**Method B — From npm packages (declared in config):**

```jsonc
// opencode.json or opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    "opencode-translate",
    "opencode-wakatime",
    "@jeffgukang/opencode-english-ssam",
    ["opencode-translate", { "lang": "Korean", "model": "openai/gpt-5.4-mini" }]
  ]
}
```

Both **regular** (`opencode-foo`) and **scoped** (`@org/foo`) npm packages are supported. The tuple form `[package, options]` allows passing per-plugin configuration.

> Source: <https://opencode.ai/docs/plugins/>, <https://dev.opencode.ai/docs/plugins/>

### 1.3 Plugin Load Order (sequential, hooks run in sequence)

1. **Global config** (`~/.config/opencode/opencode.json`)
2. **Project config** (`opencode.json` in project root)
3. **Global plugin directory** (`~/.config/opencode/plugins/`)
4. **Project plugin directory** (`.opencode/plugins/`)

> Source: <https://opencode.ai/docs/plugins/>

### 1.4 Installation Mechanics

- **npm plugins**: installed automatically by **Bun** at startup. Packages and dependencies cached in `~/.cache/opencode/node_modules/`.
- **Local plugins**: loaded directly from the plugin directory. To use external npm packages, drop a `package.json` into the config directory listing the dependencies you need.

> Source: <https://opencode.ai/docs/plugins/>

### 1.5 Plugin API (V1 vs V2)

OpenCode ships two plugin API generations:

- **V1** (current `opencode.json` "plugin" key): function returning hooks object. Supports `chat.message`, `chat.params`, `tool.execute.before/after`, `experimental.chat.messages.transform`, etc.
- **V2** (the newer `opencode.json` "plugins" key): `Plugin.define({ id, setup(ctx) })` with domain-based transforms (`ctx.session.hook`, `ctx.tool.transform`, `ctx.command.transform`).

Both can co-exist in one package via `Plugin.define(...).server = ...`.

> Source: <https://opencode.ai/v2/docs/build/plugins>, <https://opencode.ai/v2/docs/build/plugins/migrate-v1>

### 1.6 Available Hooks (V1 — relevant subset)

From `packages/plugin/src/index.ts` ([sst/opencode](https://github.com/sst/opencode/blob/dev/packages/plugin/src/index.ts)):

| Hook | Purpose | Useful For Translation/English Learning |
|------|---------|----------------------------------------|
| `event` | Subscribe to all events | React to user input |
| `chat.message` | Modify user message before send | **Translate Korean → English** |
| `chat.params` | Modify LLM parameters | Inject tutoring personality |
| `experimental.chat.system.transform` | Modify system prompt | Inject English tutor rules |
| `experimental.chat.messages.transform` | Modify full message history | Rewrite prompts to English |
| `tool.execute.before/after` | Modify tool args / output | Filter prompts before tools |
| `compaction hooks` | Customize compaction | — |

> Source: <https://github.com/sst/opencode/blob/dev/packages/plugin/src/index.ts>

---

## 2. Plugin Discovery

### 2.1 Official Channels

| Channel | URL | Notes |
|---------|-----|-------|
| **Official Plugins docs** | <https://opencode.ai/docs/plugins/> | Authoritative API reference |
| **Official Ecosystem list** | <https://opencode.ai/docs/ecosystem/> | Curated by OpenCode team |
| **GitHub: anomalyco/opencode** | <https://github.com/anomalyco/opencode> | Source of truth |
| **V2 Plugin docs** | <https://opencode.ai/v2/docs/build/plugins> | Newer Plugin.define API |

> The official ecosystem page (<https://opencode.ai/docs/ecosystem/>) lists ~40 community plugins.

### 2.2 Community Aggregators

| Aggregator | URL | Scale | Format |
|------------|-----|-------|--------|
| **awesome-opencode** | <https://github.com/awesome-opencode/awesome-opencode> | ~60+ plugins, 9k stars | Hand-curated YAML + auto README |
| **awesome-opencode (Mintlify)** | <https://awesome-opencode-awesome-opencode.mintlify.app/> | 58 plugins, 4 agents, 29 projects | Web UI |
| **OpenDock** | <https://www.opendock.net/> | **1,880 plugins**, 1.7M/mo installs | Auto-indexed from npm `opencode-plugin` keyword |
| **Tommertom/opencode-plugin-marketplace** | <https://github.com/Tommertom/opencode-plugin-marketplace> | Community-driven SolidJS UI | Marketplace + `/plugin` command |
| **opencode-marketplace (NikiforovAll)** | <https://github.com/NikiforovAll/opencode-marketplace> | CLI marketplace | npm package `opencode-marketplace` |
| **opencode.cafe** | <https://opencode.cafe> | Community aggregator | Web |
| **opencode.im/plugins** | <https://opencode.im/plugins> | Web directory | ~45 plugins |
| **ClaudePluginHub** | <https://www.claudepluginhub.com/skills/m98-fluent/fluent-vocab> | Cross-tool skills | Web |

> **How to list your plugin**: Add `"opencode-plugin"` to the `keywords` array in `package.json`. OpenDock's crawler picks it up the next day.

> Source: <https://www.opendock.net/about/>

### 2.3 Discovery via npm

```bash
npm search opencode-plugin
npm search opencode translate
npm search opencode english
```

Popular npm-tagged packages include: `opencode-translate`, `opencode-auto-translate`, `@semirhuduti/opencode-tts-voice`, `opencode-engram-learning`, `@navopw/opencode-memory`.

> Source: <https://www.npmjs.com/search?q=opencode-plugin>

### 2.4 The Marketplace Unification Effort (2026)

Two major PRs landed in 2026 to create a **unified OpenCode Marketplace**:

- **PR #40085 / #40108** ([anomalyco/opencode](https://github.com/anomalyco/opencode/pulls)) — SQLite-backed registry, catalog sources (OpenAI Plugins, GitHub Copilot Plugins, Claude Code Plugins adapters), atomic profile planning, lock-file verification.
- CLI commands: `opencode plugin marketplace add/list/install/update/import/export/lock/verify`.
- Discovery paths: `.opencode/marketplace.json`, `.agents/plugins/marketplace.json`, `.codex-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.plugin/marketplace.json`.

> This is significant: it means **Claude Code skills, GitHub Copilot plugins, and OpenAI plugin manifests** can all be discovered and installed in OpenCode going forward.

---

## 3. Known Plugins (Selected)

The full ecosystem is ~1,880 plugins per OpenDock. Below are the ones most relevant to an English-learning user.

### 3.1 Official Ecosystem List Highlights

From <https://opencode.ai/docs/ecosystem/>:

| Plugin | Description |
|--------|-------------|
| `opencode-daytona` | Run sessions in isolated Daytona sandboxes |
| `opencode-helicone-session` | Inject Helicone session headers |
| `opencode-openai-codex-auth` | Use ChatGPT Plus/Pro instead of API billing |
| `opencode-gemini-auth` | Use Gemini plan instead of API billing |
| `opencode-antigravity-auth` | Use Antigravity's free models |
| `opencode-google-antigravity-auth` | Google Antigravity OAuth with Google Search |
| `opencode-devcontainers` | Multi-branch devcontainer isolation |
| `opencode-dynamic-context-pruning` | Optimize token usage |
| `opencode-vibeguard` | Redact secrets/PII before LLM calls |
| `opencode-websearch-cited` | Native websearch with Google-grounded citations |
| `opencode-wakatime` | Track usage with Wakatime |
| `opencode-morph-fast-apply` / `opencode-morph-plugin` | Fast Apply API, WarpGrep search |
| `oh-my-opencode` | Bundled multi-agent orchestration (Korean-developed) |
| `opencode-skillful` | Lazy-load prompts on demand |
| `opencode-supermemory` | Persistent cross-session memory |
| `opencode-background-agents` | Claude Code-style async agents |
| `opencode-workspace` | 16-component multi-agent harness |
| `opencode-goal-plugin` | Session-scoped `/goal` workflow |
| `opencode-tavily`, `opencode-firecrawl` | Web search/scraping via CLIs |

### 3.2 Translation Plugins (Relevant to Korean English Learners)

| Plugin | Author | Korean Support | Notes |
|--------|--------|----------------|-------|
| **opencode-translate** | ysm-dev | ✅ Explicit `lang: "Korean"` | Best balance; npm + per-session trigger `$en` |
| **opencode-auto-translate** | dogalyir | ✅ Any language works | Toggle with `/translate` or Ctrl+Shift+T; preserves code/URLs |
| **opencode-translate** (alt) | sxlong2022 | ✅ Example uses Korean (`ko`) | Translates question tool prompts; LLM-normalized |
| **opencode-translate-local** | camucamulemon7 | ✅ Same API; local install | Local single-file plugin (no npm) |
| **opencode-input-translator** | tyeongkim | ✅ Korean user | OpenAI-compatible API; preserves code blocks |

### 3.3 Voice / TTS / STT Plugins (Useful for Pronunciation / Listening)

| Plugin | Tech | Useful For |
|--------|------|------------|
| `opencode-voice` (anomalyco) | ElevenLabs v3 with audio tags | Hearing AI responses aloud |
| `@semirhuduti/opencode-tts-voice` | Kokoro TTS (local) | Local English voice playback |
| `opencode-tts-voice` | Edge TTS (default) | Free TTS via Microsoft Edge voices |
| `@renjfk/opencode-voice` | Whisper STT + Piper TTS | Speak prompts + hear responses |
| `opencode-speaker` (herquiloidehele) | OpenAI / ElevenLabs | Narrate agent events |
| `opencode-voice-plugin` (Olbrasoft) | EdgeTTS HTTP API | Generic TTS API integration |

### 3.4 Memory & Learning Plugins

| Plugin | Purpose |
|--------|---------|
| `opencode-engram-learning` (mertso13/nagisanzenin) | Evidence-based learning engine — FSRS spaced repetition, `/learn`, `/review`, `/coach` |
| `thinking-cap` (shreyas-makes) | Turns idle agent time into repo-local spaced-repetition flashcards |
| `@navopw/opencode-memory` | Multilingual memory with Transformers.js + ONNX embeddings |
| `opencode-memory-plugin` (csuwl) | OpenClaw-style memory with vector search |
| `@mem0/opencode-plugin` | Mem0 persistent memory |

### 3.5 Korean-Developed Plugins (regardless of category)

| Plugin | Author | Description |
|--------|--------|-------------|
| **`opencode-english-ssam`** | JeffGuKang (🇰🇷) | **English tutor plugin for OpenCode** — corrects Korean-English prompts. See §4.1 |
| `oh-my-opencode` | code-yeongyu (🇰🇷) | Background agents, LSP/AST/MCP tools, Korean README |
| `opencode-resolve` | jshsakura (🇰🇷) | Lightweight resolver loop with Korean README (`README.ko.md`) |
| `opencode-tui-utils` | Blue-B (🇰🇷) | Missing TUI commands; README in ko/ja/zh |
| `opencode-contexty` | ttalkkak-lab (🇰🇷) | Context engineering plugin; Korean README |
| `@hoyeon0722/opencode-setup` (`oc-setup`) | mercuryPark (🇰🇷) | Environment setup plugin |
| `opencode-biz-plugin` | SL-IT-AMAZING (🇰🇷) | Memory plugin ("opencode-plugin-brain") with Obsidian vault |
| `opencode-input-translator` | tyeongkim (🇰🇷) | Translates non-English input to English |
| `opencode-translate` (alt) | sxlong2022 (🇰🇷) | Korean→English translator |
| `opencode-translate-local` | camucamulemon7 (🇰🇷) | Local single-file variant |

---

## 4. Language Learning Plugins

This is the most important section for the Korean user.

### 4.1 ⭐ opencode-english-ssam — Korean-English Tutor

> **GitHub**: <https://github.com/JeffGuKang/english-ssam>
> **npm**: <https://www.npmjs.com/package/opencode-english-ssam>
> **Author**: Jeff Kang (JeffGuKang) 🇰🇷 — explicitly created for Korean English learners

**What it does**: Transforms the AI assistant into a **grammar-aware tutor** that corrects and improves your English prompts **before** executing them. The name "쌤 (Ssam)" is Korean slang for "teacher (선생님)".

**Install (npm method)**:

```jsonc
// ~/.config/opencode/opencode.json
{
  "plugin": ["opencode-english-ssam"]
}
```

**Install (manual method)**:

```bash
curl -fsSL https://raw.githubusercontent.com/JeffGuKang/english-ssam/main/scripts/install.sh | bash -s -- --global
```

**What you see on every prompt**:

```
🎓 English Check

Your prompt: "I want make new function for calculate price"

Suggested revision: "I want to make a new function to calculate the price"

| Original       | Corrected         | Why                          |
|----------------|-------------------|------------------------------|
| want make      | want to make      | "want" requires "to" + verb  |
| new function   | a new function    | Article "a" needed           |
| for calculate  | to calculate      | Use "to" for purpose         |
| price          | the price         | Specific price needs "the"   |
```

**Focus areas for Korean speakers** (built-in):

- **Articles (a/an/the)** — Korean has no articles
- **Prepositions** — in/on/at logic differs from Korean
- **Plurals** — Korean often omits plural markers
- **Word Order** — Korean (SOV) vs English (SVO)

**Multilingual READMEs available**: English, 한국어 (`README.ko.md`), 日本語 (`README.ja.md`), 中文 (`README.zh.md`).
**License**: MIT.

> **Verdict**: This is the **single most relevant plugin for a Korean English learner** using OpenCode. It is purpose-built for the exact problem.

### 4.2 opencode-translate — Korean → English Bridge

> **GitHub**: <https://github.com/ysm-dev/opencode-translate>
> **npm**: <https://www.npmjs.com/package/opencode-translate>

**Why it matters for English learning**: The plugin lets you write prompts in Korean while the underlying LLM always receives English. This is supported by [LILT benchmarks](https://lilt.com/blog/multilingual-ai-coding-gap-non-english-developers) showing frontier models scoring **5/5 in English vs 0–1/5 in Korean** on identical tasks, and Anthropic's own numbers (Korean 96.6% vs English baseline). Korean also incurs a ~1.25× token cost.

**Config example**:

```jsonc
{
  "plugin": [
    ["opencode-translate", {
      "model": "openai/gpt-5.4-mini",
      "variant": "minimal",
      "lang": "Korean"
    }]
  ]
}
```

**Usage**: Prefix any message with `$en` to activate translation for the session.

**Learning benefit**: You compose in Korean, the model reasons in English, then you read **both** — your Korean input is preserved alongside the English translation, giving you continuous exposure to correct technical English. Over time, internalising the translations improves your technical English.

### 4.3 opencode-auto-translate — Bidirectional Translation

> **GitHub**: <https://github.com/dogalyir/opencode-auto-translate>
> **npm**: <https://www.npmjs.com/package/opencode-auto-translate>

**Capabilities**:

- Translates user prompts to English before sending to model
- Translates assistant text back to your `lang`
- Preserves code, URLs, tool calls, reasoning
- Localizes `question` tool prompts (with answers restored to English for the model)
- Toggle via `/translate` or `Ctrl+Shift+T`
- Fail-open: translation errors never replace original content
- TUI prompt badge shows current language state

**Config**:

```jsonc
{
  "$schema": "https://unpkg.com/opencode-auto-translate@latest/dist/translate.schema.json",
  "enabled": true,
  "model": "openai/gpt-5.6-luna",
  "lang": "Spanish",
  "input": "show original + translation",
  "output": "show original + translation"
}
```

> **Learning modes**: `show original + translation` is best for learners — every assistant response shows both English and your native language side-by-side.

### 4.4 opencode-input-translator — Inbound-Only Translation

> **GitHub**: <https://github.com/tyeongkim/opencode-input-translator> 🇰🇷

**How it works**:

1. Intercepts outgoing user messages via `experimental.chat.messages.transform` hook
2. Detects language — skips English, empty, synthetic messages
3. **Preserves code blocks** so they're never translated
4. Translates prose to English using your configured OpenAI-compatible model
5. Replaces message text with translation

**Config**:

```bash
TRANSLATOR_API_KEY=... TRANSLATOR_BASE_URL=... TRANSLATOR_MODEL=gpt-5-nano-2025-08-07
```

```json
{ "plugin": ["opencode-input-translator@latest"] }
```

> Korean developer (tyeongkim). Designed to be simple — just your OpenAI-compatible API endpoint.

### 4.5 sxlong2022/opencode-translate (alt)

> **GitHub**: <https://github.com/sxlong2022/opencode-translate>

- Translates user-authored text parts from `sourceLanguage` → English
- Shows `→ EN: ...` preview under translated user parts
- Translates assistant text back to `displayLanguage` (Korean by config)
- Localizes the `question` tool's questions/options into display language
- Default translator model: `anthropic/claude-haiku-4-5`

**Config**:

```json
{
  "plugin": [
    ["opencode-translate", {
      "translatorModel": "anthropic/claude-haiku-4-5",
      "triggerKeywords": ["$en"],
      "sourceLanguage": "ko",
      "displayLanguage": "ko"
    }]
  ]
}
```

### 4.6 opencode-translate-local (camucamulemon7)

> **GitHub**: <https://github.com/camucamulemon7/opencode-translate-local>

Single-file local plugin (no npm install needed). Adds `alwaysOn`, `$raw` skip-translation trigger, `baseURL`/`apiKey` overrides, `OPENCODE_TRANSLATE_*` env-var fallbacks. Localhost-only by default (refuses remote URLs unless `allowRemote` set).

### 4.7 ⭐ opencode-engram-learning — Evidence-Based Spaced Repetition

> **GitHub**: <https://github.com/mertso13/engram>
> **npm**: <https://www.npmjs.com/package/opencode-engram-learning>

**Purpose**: A complete evidence-based learning engine. Teaches concepts, writes the assessment, grades it blind, schedules reviews on FSRS (Anki's modern default). Brings Socratic-tutor methodology to OpenCode.

**Slash commands**:

- `/learn <topic>` — 5–60 min intake → concept map → pretest → teaching → blind grading → schedule
- `/review` — 2–4 min due-concept free recall, interleaved
- `/coach` — retention stats, calibration, schedule tuning, local HTML dashboard, n-of-1 experiments

**Why it matters for English learning**: You can `/learn english-articles` or `/learn english-phrasal-verbs` and the engine builds spaced-repetition review schedules adapted to **your** measured retention. Honest with unmeasured concepts.

**Install**:

```json
{
  "plugin": ["opencode-engram-learning"]
}
```

### 4.8 thinking-cap — Idle-Time Flashcards

> **GitHub**: <https://github.com/shreyas-makes/thinking-cap>

When OpenCode becomes busy, this plugin shows due flashcards in a **terminal sidecar** (split pane). When the chat finishes, it can promote durable assistant reasoning into new cards. Heuristic transcript-to-card generation. Local SQLite + markdown storage.

> Useful for ambient review of English vocabulary/concepts you encounter in coding.

### 4.9 fluent-vocab (Claude Skill — reference)

> **Source**: <https://www.claudepluginhub.com/skills/m98-fluent/fluent-vocab>

A Claude Code skill that runs **interactive vocabulary drill sessions** with three rotating modes:

1. Recognition (target → native)
2. Production (native → target)
3. Cloze (fill-in-the-blank)

Uses SM-2 spaced repetition. Gates auto-invocation with `disable-model-invocation: true` — fires only on explicit `/fluent-vocab`.

> Not yet an OpenCode plugin, but the pattern shows the **direction** language-learning plugins are heading. The unified marketplace effort (§2.4) means Claude Code skills like this can be installed into OpenCode directly.

---

## 5. Custom Plugin Development

### 5.1 Minimal Plugin Skeleton

```ts
// .opencode/plugins/my-plugin.ts
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "experimental.chat.messages.transform": async (_input, output) => {
      // Modify messages before they reach the model
      for (const m of output.messages) {
        // Example: translate Korean user text to English
      }
    },
    tool: {
      mytool: tool({
        description: "English check tool",
        args: {
          text: tool.schema.string(),
        },
        async execute(args, context) {
          return `Checked: ${args.text}`
        },
      }),
    },
  }
}
```

### 5.2 Custom Tools

```ts
import { type Plugin, tool } from "@opencode-ai/plugin"

export const CustomToolsPlugin: Plugin = async (ctx) => {
  return {
    tool: {
      vocab_lookup: tool({
        description: "Look up English vocabulary with definitions, examples, and Korean translations",
        args: {
          word: tool.schema.string().describe("English word to look up"),
        },
        async execute(args, context) {
          // Could call an API, query a dictionary file, etc.
          return `# ${args.word}\n\nDefinition...\n\nExample...\n\n한국어 번역...`
        },
      }),
    },
  }
}
```

> If your plugin tool has the same name as a built-in tool, the plugin tool takes precedence.

### 5.3 Plugin with External npm Dependencies

1. Create `package.json` in the config directory:

```json
{
  "dependencies": {
    "my-dep": "1.0.0"
  }
}
```

2. OpenCode runs `bun install` at startup.
3. Import from your plugin normally.

### 5.4 Plugin Publishing (V2 — `Plugin.define`)

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "opencode-english-ssam",
  async setup(ctx) {
    // Register hooks/transforms via the context
    ctx.session.hook("prompt", async (input, output) => {
      // ...
    })
  },
})
```

**Package manifest**:

```json
{
  "name": "opencode-english-ssam",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./src/index.ts"
  },
  "dependencies": {
    "@opencode/plugin": "latest"
  },
  "keywords": ["opencode-plugin", "english", "tutor", "korean"]
}
```

> Source: <https://opencode.ai/v2/docs/build/plugins>

### 5.5 Starter Templates

| Resource | URL |
|----------|-----|
| Official plugin template | <https://github.com/zenobi-us/opencode-plugin-template> (CICD, release-please, bun publish) |
| Plugin docs example plugin | <https://github.com/sst/opencode/blob/dev/packages/plugin/src/example.ts> |
| opencode-translate source | <https://github.com/ysm-dev/opencode-translate> (read as a clean reference) |
| opencode-auto-translate source | <https://github.com/dogalyir/opencode-auto-translate> (most polished example with TUI) |
| opencode-english-ssam source | <https://github.com/JeffGuKang/english-ssam> (closest to learning use-case) |

---

## 6. Recommended Plugins for English Learning

### 6.1 Top 5 Recommendations for a Korean User

| Rank | Plugin | Why |
|------|--------|-----|
| ⭐⭐⭐⭐⭐ | **opencode-english-ssam** (JeffGuKang) | Purpose-built English tutor; corrects Korean-English prompts; focuses on articles/prepositions/plurals/SVO word order |
| ⭐⭐⭐⭐⭐ | **opencode-translate** (ysm-dev) | Lets you write Korean prompts while LLM reasons in English; explicit `lang: "Korean"` support; continuous English exposure |
| ⭐⭐⭐⭐ | **opencode-engram-learning** | Build spaced-repetition English vocab/concept decks with FSRS; `/learn`, `/review`, `/coach` |
| ⭐⭐⭐⭐ | **opencode-auto-translate** | Bidirectional translation with TUI toggle (`/translate`, `Ctrl+Shift+T`); "show original + translation" mode perfect for learners |
| ⭐⭐⭐ | **@semirhuduti/opencode-tts-voice** | Hear English AI responses spoken aloud (Kokoro TTS, local) — listening practice while coding |

### 6.2 Complete Setup Example

A Korean developer learning English while coding with OpenCode:

```jsonc
// ~/.config/opencode/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    // 1. Grammar correction on every prompt
    "opencode-english-ssam",

    // 2. Translate Korean prompts to English (for the model)
    ["opencode-translate", {
      "model": "openai/gpt-5.4-mini",
      "variant": "minimal",
      "lang": "Korean"
    }],

    // 3. Hear AI responses spoken aloud (English listening)
    ["@semirhuduti/opencode-tts-voice", {
      "voice": "af_heart",
      "speed": 1.0,
      "speakResponses": true,
      "speakQuestions": true
    }],

    // 4. Spaced-repetition vocab/concept review
    "opencode-engram-learning"
  ]
}
```

**Daily workflow**:

1. Write prompt in **Korean** → `opencode-translate` converts to English for the model.
2. Model thinks/reasons in **English** → `opencode-auto-translate` (if added) brings assistant text back to Korean.
3. **opencode-english-ssam** highlights grammar issues in your prompt before it runs.
4. Assistant responses spoken aloud via **@semirhuduti/opencode-tts-voice** for listening practice.
5. Use `/learn english-phrasal-verbs` or `/review` with **opencode-engram-learning** for vocab drill.

### 6.3 What to Skip

- **opencode-supermemory** / **@navopw/opencode-memory** — useful but not English-learning specific. Skip unless you also want persistent coding memory.
- **opencode-voice** (anomalyco) — requires ElevenLabs API key (paid). Prefer local Kokoro TTS unless you need the audio tags.
- **opencode-speaker** — narrates agent *events* (start/stop), not assistant prose. Less useful for content listening.

---

## 7. Korean-Developed Plugins — Detailed View

| Plugin | Repository | Description | English-Learning Use? |
|--------|------------|-------------|------------------------|
| `opencode-english-ssam` | [JeffGuKang/english-ssam](https://github.com/JeffGuKang/english-ssam) | Korean-English grammar tutor; corrects prompts | ⭐ Direct |
| `oh-my-opencode` | [code-yeongyu/oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) | Multi-agent orchestration, LSP/AST tools | ⚪ Indirect (boosts coding) |
| `opencode-resolve` | [jshsakura/opencode-resolve](https://github.com/jshsakura/opencode-resolve) | Resolver loop with coder subagent | ⚪ Indirect |
| `opencode-tui-utils` | [Blue-B/opencode-tui-utils](https://github.com/Blue-B/opencode-tui-utils) | Missing TUI commands (`/disconnect`, `/lsp-toggle`, `/plugin-list`) | ⚪ Indirect |
| `opencode-contexty` | [ttalkkak-lab/opencode-contexty](https://github.com/ttalkkak-lab/opencode-contexty) | Context engineering (HSCMM/AASM) | ⚪ Indirect |
| `@hoyeon0722/opencode-setup` | [mercuryPark/oc-setup](https://github.com/mercuryPark/oc-setup) | Environment setup CLI/plugin | ⚪ Indirect |
| `opencode-biz-plugin` | [SL-IT-AMAZING/opencode-biz-plugin](https://github.com/SL-IT-AMAZING/opencode-biz-plugin) | Memory plugin ("opencode-plugin-brain") | ⚪ Indirect |
| `opencode-input-translator` | [tyeongkim/opencode-input-translator](https://github.com/tyeongkim/opencode-input-translator) | Korean/other → English input translation | ⭐ Direct |
| `opencode-translate` (alt) | [sxlong2022/opencode-translate](https://github.com/sxlong2022/opencode-translate) | Korean prompt translation | ⭐ Direct |
| `opencode-translate-local` | [camucamulemon7/opencode-translate-local](https://github.com/camucamulemon7/opencode-translate-local) | Local-file variant of translate | ⭐ Direct |

> **Korean plugin ecosystem is active**: at least 10 known Korean-developed plugins across translation, setup, memory, and tutor categories.

---

## 8. Limitations & Gaps

1. **No dedicated English-learning plugin ecosystem** — `opencode-english-ssam` is a lone standout. No companion plugins for grammar drills, IELTS prep, business English, etc.
2. **No off-the-shelf spaced-repetition English deck** — Engram (`opencode-engram-learning`) builds decks dynamically from dialogue, but you cannot (yet) drop in a pre-made deck like Anki's IELTS/TOEFL packs.
3. **TTS voice quality** — Local Kokoro voices are passable but not native-quality; ElevenLabs voices are better but require API key. No "slow learner mode" (slower, clearer enunciation) yet.
4. **No STT for speaking practice** — `@renjfk/opencode-voice` has STT, but it transcribes prompts, not for pronunciation scoring. No phoneme-level feedback plugin exists yet.
5. **Translation plugins can leak native language back** — if `opencode-auto-translate` is in "translation only" mode (`input: "translation"`), you lose the visible Korean, reducing learning exposure. Use `show original + translation` mode instead.
6. **Translation plugins do not teach** — they only translate. The tutor plugin (`opencode-english-ssam`) actually explains grammar, which is the closest thing to teaching.
7. **No Korean-language OpenCode docs for plugins specifically** — official docs are translated (Korean exists at `README.ko.md`), but the plugin ecosystem docs are English-only.

---

## 9. Conclusion

For a Korean developer using OpenCode to learn English, the optimal setup combines:

1. **opencode-english-ssam** — *the* Korean-English tutor plugin. Must-have.
2. **opencode-translate** (ysm-dev) — Korean prompts → English model input. Highly recommended.
3. **opencode-engram-learning** — Spaced repetition for vocabulary/concepts you encounter.
4. **@semirhuduti/opencode-tts-voice** (Kokoro) — Listen to English assistant responses while coding.
5. (Optional) **opencode-auto-translate** — Bidirectional display if you want Korean UI but English model context.

The OpenCode plugin ecosystem is **young but rapidly maturing** (1,880 indexed plugins as of 2026-09), with active Korean participation in the translation and tutor categories. The unified marketplace effort (Claude Code / Copilot plugin adapters) suggests the ecosystem will grow significantly in late 2026.

---
## Raw Source URLs

### Official Documentation
- <https://opencode.ai/docs/plugins/>
- <https://opencode.ai/v2/docs/plugins/>
- <https://opencode.ai/v2/docs/build/plugins>
- <https://opencode.ai/v2/docs/build/plugins/migrate-v1>
- <https://opencode.ai/v2/docs/build/plugins/effect/>
- <https://opencode.ai/v2/docs/cli/plugins>
- <https://opencode.ai/docs/ecosystem/>
- <https://opencode.ai/docs/config/>
- <https://opencode.ai/docs/plugins.md>
- <https://dev.opencode.ai/docs/plugins/>
- <https://github.com/sst/opencode/blob/dev/packages/plugin/src/index.ts>
- <https://github.com/sst/opencode/blob/dev/packages/plugin/src/example.ts>
- <https://github.com/anomalyco/opencode/blob/79879b43/packages/web/src/content/docs/plugins.mdx>
- <https://github.com/anomalyco/opencode/blob/47f33329/packages/opencode/src/plugin/index.ts>

### Aggregators & Directories
- <https://github.com/awesome-opencode/awesome-opencode>
- <https://awesome-opencode-awesome-opencode.mintlify.app/>
- <https://awesome-opencode-awesome-opencode.mintlify.app/browsing-guide>
- <https://awesome-opencode-awesome-opencode.mintlify.app/about>
- <https://awesomeopencode.com/>
- <https://www.opendock.net/>
- <https://www.opendock.net/about/>
- <https://www.opendock.net/plugins/>
- <https://opencode.cafe>
- <https://opencode.im/plugins>
- <https://github.com/Tommertom/opencode-plugin-marketplace>
- <https://opencode-plugin-market.web.app>
- <https://github.com/NikiforovAll/opencode-marketplace>
- <https://www.npmjs.com/package/opencode-marketplace>
- <https://deepwiki.com/awesome-opencode/awesome-opencode>
- <https://deepwiki.com/awesome-opencode/awesome-opencode/4.1-plugins>
- <https://deepwiki.com/awesome-opencode/awesome-opencode/7.1-featured-plugins>

### Marketplace PRs
- <https://github.com/anomalyco/opencode/pull/40085>
- <https://github.com/anomalyco/opencode/pull/40108>
- <https://github.com/anomalyco/opencode/pull/7413>
- <https://github.com/anomalyco/opencode/issues/28696>

### Translation Plugins (Korean-relevant)
- <https://github.com/ysm-dev/opencode-translate>
- <https://www.npmjs.com/package/opencode-translate>
- <https://registry.npmjs.org/opencode-translate/-/opencode-translate-1.0.6.tgz>
- <https://github.com/dogalyir/opencode-auto-translate>
- <https://www.npmjs.com/package/opencode-auto-translate>
- <https://github.com/sxlong2022/opencode-translate>
- <https://github.com/camucamulemon7/opencode-translate-local>
- <https://github.com/tyeongkim/opencode-input-translator>
- <https://github.laiyagushi.com/dogalyir/opencode-auto-translate>

### English-Learning Plugins
- <https://github.com/JeffGuKang/english-ssam>
- <https://www.jsdelivr.com/package/npm/opencode-english-ssam>
- <https://github.com/mertso13/engram>
- <https://registry.npmjs.org/opencode-engram-learning/-/opencode-engram-learning-.tgz>
- <https://github.com/shreyas-makes/thinking-cap>
- <https://www.claudepluginhub.com/skills/m98-fluent/fluent-vocab>

### TTS / Voice Plugins
- <https://github.com/anomalyco/opencode-voice>
- <https://github.com/semirhuduti/opencode-tts-voice>
- <https://github.com/Long104/opencode-tts-voice>
- <https://www.npmjs.com/package/@semirhuduti/opencode-tts-voice>
- <https://github.com/renjfk/opencode-voice/>
- <https://www.npmjs.com/package/@renjfk/opencode-voice>
- <https://github.com/vadyarus/opencode-voice>
- <https://github.com/herquiloidehele/opencode-speaker>
- <https://github.com/Olbrasoft/opencode-voice-plugin>
- <https://registry.npmjs.org/opencode-tts>

### Memory / Learning Plugins
- <https://github.com/navopw/opencode-memory>
- <https://www.npmjs.com/package/@navopw/opencode-memory>
- <https://github.com/csuwl/opencode-memory-plugin>
- <https://github.com/JungleLiu-LHJ/vocab-coach> (note: OpenClaw, similar pattern)

### Korean-Developed Plugins
- <https://github.com/JeffGuKang/english-ssam> (English tutor)
- <https://github.com/code-yeongyu/oh-my-opencode> (Multi-agent)
- <https://github.com/jshsakura/opencode-resolve> (Resolver)
- <https://github.com/Blue-B/opencode-tui-utils> (TUI commands)
- <https://github.com/ttalkkak-lab/opencode-contexty> (Context engineering)
- <https://github.com/mercuryPark/oc-setup> (Setup)
- <https://github.com/SL-IT-AMAZING/opencode-biz-plugin> (Memory "brain")
- <https://github.com/tyeongkim/opencode-input-translator> (Translation)
- <https://github.com/sxlong2022/opencode-translate> (Translation)
- <https://github.com/camucamulemon7/opencode-translate-local> (Translation)
- <https://github.com/anomalyco/opencode/blob/e7cc8259b52fc730cc2357efa91a91e7f7006c71/README.ko.md>

### Other Useful Ecosystem Pages
- <https://www.npmjs.com/search?q=opencode-plugin>
- <https://github.com/anomalyco/opencode>
- <https://opencode.ai/discord>
- <https://lilt.com/blog/multilingual-ai-coding-gap-non-english-developers> (LILT benchmark)
- <https://platform.claude.com/docs/en/build-with-claude/multilingual-support> (Anthropic numbers)
- <https://github.com/zenobi-us/opencode-plugin-template> (CICD template)

---

*Document saved to `C:\Users\Frameout_Dev\Desktop\work\test4\english-learning-research\02-opencode-plugins.md`*
