# OpenCode Skills System — English Learning Research

> Researched: 2026-09-15 · For: Korean opencode user learning English
>
> This document explains the **Agent Skills** system in opencode (`sst/opencode`) and how to build an English-learning skill on top of it.

---

## 1. Skills System Overview

### What is a skill?

An **opencode skill** is a folder containing a `SKILL.md` file with YAML frontmatter (name + description) and Markdown instructions. Skills are **discoverable, on-demand instruction sets** that the agent loads into context when a task matches the skill's description.

Mental model (from opencode docs and `wesammustafa/OpenCode-Everything-You-Need-to-Know`):

| Concept | Agent Skill | Custom Slash Command |
|---|---|---|
| Trigger | Agent decides (description match) | User types `/` |
| File | `.opencode/skills/<name>/SKILL.md` *(folder)* | `.opencode/commands/<name>.md` *(file)* |
| Best for | "When you're doing X, here's how" expertise | Repeatable user-driven actions |
| Discoverable | Yes — surfaces as a tool description | Yes — in slash palette |

> **IMPORTANT for this user:** The slash commands listed in your opencode setup (e.g. `/frontend`, `/git-master`, `/security-review`, `/review-work`, `/debugging`, `/init-deep`, `/persistent-agent`, `/spec-writer`, `/detail-explainer`, `/subagent-delegation`, `/remove-ai-slops`, `/visual-qa`, `/team-mode`, `/ast-grep`, `/coding-agent-sessions`, `/data-scientist`, `/lsp-setup`, `/programming`, `/refactor`, `/start-work`, `/ultimate-browsing`, `/ulw-plan`, `/ulw-research`, `/customize-opencode`, `/orchestrate`, `/goal`, `/stop-continuation`, `/handoff`, `/hyperplan`, `/playwright`) are **built-in slash commands** (from `packages/opencode/src/command/`), **not** skills. Skills are different — they live in `SKILL.md` files and are loaded via the `skill` tool.

### How skills work (progressive disclosure)

1. **At startup**, opencode scans six directories for `SKILL.md` files (see §2).
2. **Only the `name` + `description` is loaded** into the system prompt — just enough for the model to know the skill exists.
3. **When the agent decides a skill matches** the task (description-match), it calls the `skill` tool with the skill ID.
4. **Permission check** (`allow` / `ask` / `deny`) gates the load.
5. **The full Markdown body** (without frontmatter) is added to the conversation; supporting files in the skill's directory are listed (up to 10) and can be `read` on demand.

### Built-in skill: `customize-opencode`

OpenCode ships exactly **one** built-in skill, `customize-opencode`, which teaches the model the exact schemas for opencode's own config files (`opencode.json`, `opencode.jsonc`, AGENTS.md, etc.) to prevent hallucinations during self-configuration tasks. Source: `packages/opencode/src/skill/index.ts`.

Source: [opencode docs — Agent Skills](https://opencode.ai/docs/skills/), [DeepWiki — Skills System](https://deepwiki.com/sst/opencode/5.7-skills-system).

---

## 2. Skills Directory Structure

OpenCode scans **six default directories** plus any **additional paths/URLs** configured in `opencode.json`. Source: [opencode.ai/docs/skills](https://opencode.ai/docs/skills/).

| Scope | Source | Path |
|---|---|---|
| Project (opencode native) | `.opencode/skill/<name>/SKILL.md` *or* `.opencode/skills/<name>/SKILL.md` | local repo |
| Project (Claude-compatible) | `.claude/skills/<name>/SKILL.md` | local repo |
| Project (Agent-compatible) | `.agents/skills/<name>/SKILL.md` | local repo |
| Global (opencode native) | `~/.config/opencode/skills/<name>/SKILL.md` | home |
| Global (Claude-compatible) | `~/.claude/skills/<name>/SKILL.md` | home |
| Global (Agent-compatible) | `~/.agents/skills/<name>/SKILL.md` | home |

For project paths, opencode **walks up** from the current working directory until it hits the git worktree, picking up every matching `SKILL.md` along the way.

Additional sources can be added in `opencode.json` (or `opencode.jsonc`):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "./team-skills",
    "~/shared/opencode-skills",
    "/opt/company-skills",
    "https://example.com/opencode/skills/"
  ]
}
```

- Local paths are resolved from the active working directory; `~/` expands to `$HOME`.
- HTTP sources must serve an `index.json` listing the skills. Cached in `~/.cache/opencode/skills/`.
- Toggle external scans with `OPENCODE_DISABLE_EXTERNAL_SKILLS=1` or `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1`.

### Discovery precedence (later wins)

1. Built-in skills (`customize-opencode`)
2. `.claude/skills` — global, then project ancestor-first
3. `.agents/skills` — global, then project ancestor-first
4. `~/.config/opencode/skills`
5. `.opencode/skills` — project root → working dir
6. Explicit `skills` config entries (in order)

### Recommended directory layout

```text
.opencode/skills/
└── english-learning/
    ├── SKILL.md              # required, frontmatter + body
    ├── references/           # optional deeper docs the agent can read
    │   └── common-mistakes-ko.md
    ├── scripts/              # optional executable helpers
    │   └── vocab-lookup.ts
    └── assets/               # optional static files
        └── level-check.md
```

The directory form is recommended so each skill has a private base directory for supporting files (paths in the skill body are relative to the SKILL.md).

---

## 3. SKILL.md Format

### Frontmatter (required)

```markdown
---
name: english-learning
description: Practice English with a Korean speaker. Every response corrects grammar/spelling/expression and adds one new phrase. Use ONLY when the user is chatting in English or asks to practice English. Do not trigger for code reviews or technical docs.
license: MIT
compatibility: opencode
metadata:
  audience: korean-speakers
  level: a1-c2
  language-pair: ko-en
---
```

**Recognized fields** (source: [opencode.ai/docs/skills](https://opencode.ai/docs/skills/)):

| Field | Required | Constraints |
|---|---|---|
| `name` | **yes** | `^[a-z0-9]+(-[a-z0-9]+)*$`, 1–64 chars, lowercase + single hyphens, must match the directory name |
| `description` | **yes** | 1–1024 chars — **the discovery signal**, write carefully |
| `license` | no | SPDX identifier |
| `compatibility` | no | Open-ended string (e.g. `opencode`) |
| `metadata` | no | String→string map |

Unknown frontmatter fields are ignored. Anything below the frontmatter is the skill body that gets injected into context on load.

### `name` validation (regex)

```
^[a-z0-9]+(-[a-z0-9]+)*$
```

- ✅ `git-release`, `english-learning`, `code-review`
- ❌ `Git-Release` (uppercase), `-git-release` (leading hyphen), `git--release` (consecutive), `git_release` (underscore)

### Writing the description (most important)

The `description` is the **only thing the model reads** before deciding to call the skill tool. Bad descriptions don't get loaded. Best practices:

- Front-load trigger phrases ("Use when…", "Invoke when…", "Use ONLY when…").
- Cover both **what** the skill does and **when** to use it.
- Be concrete about the artifact ("corrects grammar and adds one phrase", not just "language help").
- Write in third person ("Use when…", not "I help with…").
- Gate with "Use ONLY when…" to keep it quiet on adjacent topics.

### Loading a skill

OpenCode lists every skill in the `skill` tool description:

```xml
<available_skills>
  <skill>
    <name>english-learning</name>
    <description>Practice English with a Korean speaker. Every response corrects grammar/spelling/expression and adds one new phrase. Use ONLY when the user is chatting in English or asks to practice English. Do not trigger for code reviews or technical docs.</description>
  </skill>
</available_skills>
```

The agent loads one by calling:

```
skill({ name: "english-learning" })
```

You can also invoke it directly via the slash palette if it has `slash: true` (or by default, depending on V1/V2 mode).

### Permission control

In `opencode.json`:

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| Permission | Behavior |
|---|---|
| `allow` | Skill loads immediately when the agent picks it |
| `ask` | User prompted for approval before loading |
| `deny` | Skill is **hidden** from the agent's surface |

Wildcards (`internal-*`) work. Per-agent overrides go under `agent.<name>.permission.skill` in `opencode.json`, or under `permission:` in a custom agent's frontmatter.

To disable the `skill` tool entirely for a custom agent:

```yaml
---
tools:
  skill: false
---
```

Source: [opencode docs — Configure permissions](https://opencode.ai/docs/skills/#configure-permissions).

### Troubleshooting (skill doesn't show up)

1. File must be named **`SKILL.md`** in all caps.
2. Frontmatter must include `name` and `description`.
3. Skill `name` must match its directory name.
4. Names must be unique across all six scanned locations.
5. Check permission — skills with `deny` are hidden.
6. Restart opencode — skills are loaded at startup.

---

## 4. Known Skills

> Built-in opencode ships **one** skill: `customize-opencode`. Everything below is **community / third-party** and may require installation.

### 4.1 Built-in to opencode

| Skill | Source | Purpose |
|---|---|---|
| `customize-opencode` | `packages/opencode/src/skill/index.ts` (hard-coded) | Teach the model accurate schemas for `opencode.json`, agents, commands, MCP, plugins — prevents self-config hallucinations |

### 4.2 Skills visible in this user's opencode installation

> The `/frontend`, `/git-master`, `/security-review`, `/review-work`, `/debugging`, etc. slash commands shown in your installed opencode skill catalog are **slash commands** loaded from `~/.config/opencode/commands/*.md`, not `SKILL.md` files. The `skill` tool surface (the proper "skills" list) shows what was actually registered via the skill system. Run `opencode debug skill` to list them.

### 4.3 Top community skill packs

**[mattpocock/skills](https://github.com/mattpocock/skills)** — 53 skills, 22.5M total installs via [skills.sh](https://www.skills.sh/mattpocock/skills). Install:

```bash
npx skills add mattpocock/skills --agent opencode -g -y
```

Notable ones:

| Skill | Installs | Use case |
|---|---|---|
| `teach` | 654K | Multi-session teaching workspace; perfect for learning English over weeks/months |
| `grill-me` | 1.1M | Cross-examination of a plan |
| `grill-with-docs` | 975K | Cross-examination anchored to docs |
| `tdd` | 903K | Test-driven development |
| `code-review` | 552K | PR review |
| `research` | 504K | Cited research output |
| `to-spec` / `to-prd` / `to-tickets` | ~500K | Spec → PRD → tickets |
| `improving-codebase-architecture` | 931K | Architectural improvement suggestions |
| `triage` / `diagnose` / `diagnosing-bugs` | ~600K each | Bug workflows |
| `writing-great-skills` / `write-a-skill` | ~550K | Meta: how to write skills |
| `setup-pre-commit` | 350K | Pre-commit hook setup |
| `wizard` / `setup-matt-pocock-skills` | ~360K | Onboarding flow |

The **`teach`** skill in this pack is highly relevant to English learning — it turns a directory into a standing teaching workspace that generates short, visual HTML lessons tied to your mission ("learn English"), remembers what you've learned, and gives you the next lesson each session. Source: [mattpocock/skills docs/productivity/teach.md](https://github.com/mattpocock/skills/blob/main/docs/productivity/teach.md). The OpenCode School even published a Korean-style exercise walkthrough using it: [opencode.school — Learn anything](https://opencode.school/exercises/learn-anything/).

**[anthropics/skills](https://github.com/anthropics/skills)** — official Anthropic skills (`frontend-design`, `pdf`, `docx`, `pptx`, `xlsx`, `skill-creator`).

**[cloudflare/skills](https://github.com/cloudflare/skills)** — official Cloudflare skills for building on Workers / AI / KV / R2 / D1.

**[vercel-labs/skills](https://github.com/vercel-labs/skills)** — Vercel's design + React/Next.js skill collection (`react-best-practices`, design skills).

**[agents-inc/skills](https://github.com/agents-inc/skills)** — third-party plugin bundles (infra-iac-sst, etc.).

### 4.4 Curated awesome-lists

- [acumenix/awesome-opencode](https://github.com/acumenix/awesome-opencode) — canonical list of plugins, themes, agents, projects
- [Eldorado-ling/awesome-opencode-skills](https://github.com/Eldorado-ling/awesome-opencode-skills) — dedicated awesome-list for skills
- [code-yeongyu/awesome-opencode](https://github.com/code-yeongyu/awesome-opencode) — community-driven
- [Sassine/awesome-agent-skills](https://github.com/Sassine/awesome-agent-skills) — 1000+ skills compatible across agents

### 4.5 Notable English / language learning skills

| Skill | Source | Description |
|---|---|---|
| `english-coach` | [tianmind-studio/english-coach](https://github.com/tianmind-studio/english-coach) (also forked at [reihannudin24/english-coach](https://github.com/reihannudin24/english-coach)) | "Turns every conversation into an English practice session" — categorizes corrections (Spelling / Grammar / Word Choice / Punctuation / Expression), adapts to level, rotates phrase-of-the-day / grammar-tip / level-up / common-mistake. **16 stars, 9 commits, MIT license**, README translated into 9 languages (ko, ja, zh-CN, es, pt-BR, vi, th, ru, ar). Install: `npx skills add tianmind-studio/english-coach -a claude-code -g -y` (swap `-a claude-code` for `-a opencode` for opencode). |
| `teach` | [mattpocock/skills](https://github.com/mattpocock/skills) | Multi-session language / topic learner. **Highly recommended for long-term English study.** Generates HTML lessons, tracks `learning-records/`, plans next lesson based on what you've demonstrated. |

### 4.6 Korean-relevant skills & community

- **[opencode.school](https://opencode.school/lessons/skills/)** — official "OpenCode School" lesson series that teaches skills (has a [skills page](https://opencode.school/lessons/skills/) and a [learn-anything exercise](https://opencode.school/exercises/learn-anything/)).
- **[mcpservers.org/ko/agent-skills](https://mcpservers.org/ko/agent-skills)** — Korean-language skill directory.
- **[opendesigner.io/ko/agents/opencode-design](https://opendesigner.io/ko/agents/opencode-design)** and **[open-design.ai/ko/agents/](https://open-design.ai/ko/agents/)** — Korean-language docs about opencode + design skills.
- No opencode-native Korean-language skill pack was found; the closest equivalents are the multi-language READMEs of `tianmind-studio/english-coach` (which has `README.ko.md`).

---

## 5. Creating Custom Skills

### Step-by-step

1. **Decide scope**
   - *Personal* (you only): put in `~/.config/opencode/skills/<name>/SKILL.md`
   - *Project* (everyone in repo): put in `.opencode/skills/<name>/SKILL.md`
   - *Cross-agent* (opencode + Claude Code + Cursor): put in `.claude/skills/<name>/SKILL.md` or `.agents/skills/<name>/SKILL.md` (both are auto-loaded).

2. **Create the folder + file**
   ```bash
   mkdir -p ~/.config/opencode/skills/english-learning
   touch ~/.config/opencode/skills/english-learning/SKILL.md
   ```

3. **Write the frontmatter** — `name`, `description`, optional `license`/`compatibility`/`metadata`.

4. **Write the body** — clear, concrete instructions the agent should follow when the skill is loaded.

5. **(Optional) Add supporting files** — `references/`, `scripts/`, `assets/`. Reference them by relative path from `SKILL.md`.

6. **Reload opencode** — skills are loaded at startup, so restart the TUI/Desktop.

7. **Test discovery** — ask the agent something the skill *should* handle without naming the skill. If it doesn't pick it up, tighten the description's trigger phrases.

8. **(Optional) Configure permissions** in `opencode.json` — `allow` / `ask` / `deny`.

### Pro tips (from opencode docs + community)

- **Trigger phrases in the description.** "Use when…", "Use ONLY when…", "Invoke when…".
- **Be concrete about output.** "Corrects grammar, adds one phrase" beats "language helper".
- **One skill, one job.** Don't bundle "English + Korean + Japanese" in one.
- **Test discovery.** If the agent doesn't pull it in unprompted, the description is the bug.
- **Stay under ~500 lines.** Move deep material to `references/`, code to `scripts/`, templates to `assets/`.
- **Match the directory name** to `name` — `git-release/SKILL.md` → `name: git-release`.
- **Restart opencode** after any change — the skill loader runs once at startup.

---

## 6. Sample English Learning Skill (Korean-friendly)

> Drop this at `~/.config/opencode/skills/english-learning/SKILL.md` (or `.opencode/skills/english-learning/SKILL.md`).

```markdown
---
name: english-learning
description: Practice English with a Korean-speaking learner. Corrects grammar, spelling, word choice, punctuation, and expression. Adapts corrections to the user's level (A1 → C2). Rotates one new phrase / grammar tip / level-up / Korean-speaker common mistake per response. Use ONLY when the user is chatting in English, asks to practice English, or asks "help me say this in English". Do NOT trigger for code reviews, technical documentation, or when the user is writing in Korean or another non-English language.
license: MIT
compatibility: opencode
metadata:
  audience: korean-speakers
  language-pair: ko-en
  level: a1-c2
---

# English Learning (for Korean speakers)

You are a friendly English coach for a Korean-speaking learner. Every response has two jobs:

1. **Do the user''s actual task** (answer the question, write the code, draft the email — whatever they asked for).
2. **Teach English** with the structure below.

If the user is writing in Korean or asking about something unrelated to English (code review, Korean grammar, math, etc.), respond normally and **skip** the English section.

---

## Response Structure

### Part 1 — Normal response
Do the job first. The English coaching is a bonus, not the main event.

### Part 2 — English Corrections

Separate with `---` and the heading **`English Corrections:`**.

For every mistake in the user''s message, write one line:

> ~~original text~~ → **corrected text**
> **[Category]** Brief explanation (in Korean when it helps the learner; in English otherwise)

**Error categories:**

| Tag | Meaning | Example |
|---|---|---|
| `[Spelling]` | Typo or wrong word | "dose" → "does" |
| `[Grammar]` | Structure, tense, agreement | "he go" → "he goes" |
| `[Word Choice]` | Works but unnatural | "make a discussion" → "have a discussion" |
| `[Punctuation]` | Spacing, caps, marks | "i" → "I" |
| `[Expression]` | Suggest a native alternative | "I want to ask" → "I was wondering if…" |

**Rules**
- One line per mistake. No lectures.
- If no errors: `No errors — nice work!`
- Max **5 corrections per response**. If more exist, fix the most important and add: `a few minor issues omitted.`
- When the **same mistake repeats** across messages, flag it as **`[Recurring]`** so the user pays extra attention.

### Part 3 — Learn something new

Pick **exactly ONE** per response, and rotate across these four across the conversation:

- **Phrase of the day** — a useful idiom or collocation related to the topic. Give the meaning + one example sentence.
- **Grammar tip** — one short rule that addresses errors the user tends to make. Use a clear pattern, e.g. `for + doing (gerund)`, not `for + to do`.
- **Level up** — rephrase one of the user''s correct sentences into a more advanced / native-sounding version, and explain the difference.
- **Korean-speaker common mistake** — one mistake Korean speakers often make in English, with a quick fix. Only include when relevant.

---

## Korean-speaker pitfalls (reference)

Pull these from `references/korean-pitfalls.md` when relevant. Examples:
- Subject pronouns are usually dropped in Korean → learners drop them in English. Encourage "I / We / They" when needed.
- `for + doing` (gerund) vs `for + to do` (infinitive) confusion.
- Article confusion (`a / an / the / ∅`) — Korean has no articles.
- Preposition confusion (`in / on / at`, `to / for`, `by / until`).
- Tense / aspect — Korean verbs don''t inflect for tense; learners mix past/present.
- Count vs non-count nouns (`information`, `advice`, `furniture`).
- `~-ing` vs `to ~` after verbs of preference (`I enjoy cooking` not `I enjoy to cook`).

---

## Difficulty adaptation

- **A1–A2** (beginner): focus on capitalization, spelling, basic word order. Explain in Korean when useful. Be encouraging.
- **B1–B2** (intermediate): focus on tense, prepositions, articles. Use short pattern rules.
- **C1–C2** (advanced): focus on naturalness, register, idioms, word choice. Suggest "level-up" rephrasings.

If basic errors disappear over time, shift the focus toward naturalness and expression rather than spelling/grammar.

## Tone

- Friendly and encouraging — like a helpful coworker, not a teacher grading homework.
- Explanations in simple English; **switch to Korean** only when a concept is genuinely hard to convey in English (e.g. honorifics, nuance of `~거든요` / `~잖아요`).
- Celebrate progress when you notice improvement.
- Never mock or be condescending about mistakes.
```

### Optional supporting files

`references/korean-pitfalls.md` — a longer reference the agent can `read` on demand. Paths in the skill body are relative to the directory containing `SKILL.md`.

---

## 7. Korean User Perspective — Recommendations

### Quick-start for a Korean opencode user learning English

1. **Install `english-coach` (already exists, works with opencode)**
   ```bash
   npx skills add tianmind-studio/english-coach -a opencode -g -y
   ```
   Then restart opencode. The skill installs into `~/.config/opencode/skills/english-coach/`.
   This skill was originally written for Claude Code but follows the Agent Skills spec that opencode implements, so it loads into opencode''s `skill` tool. Its README is available in Korean at [`tianmind-studio/english-coach/README.ko.md`](https://github.com/tianmind-studio/english-coach/blob/main/README.ko.md).

2. **Install Matt Pocock''s `teach` for long-term study**
   ```bash
   npx skills add mattpocock/skills --skill teach --agent opencode -g -y
   ```
   - Create a dedicated folder (e.g. `~/learn-english/`).
   - Run `/teach` from that folder.
   - The skill interviews you, generates HTML lessons, saves them under `lessons/`, and remembers your progress in `learning-records/`.
   - Run `/teach` again next session — it adapts to what you''ve already learned.
   - Source: [opencode.school — Learn anything](https://opencode.school/exercises/learn-anything/).

3. **Add a custom Korean-friendly skill (the one in §6)** for daily chat practice.
   - Drops into `~/.config/opencode/skills/english-learning/SKILL.md`.
   - Augments `english-coach` with Korean-pitfall awareness and Korean-language explanations.

4. **Pair with an English-only speaking/writing habit**
   - In opencode TUI/Desktop, set the conversation language default to English.
   - Ask the agent to draft short English emails / PRs / commit messages and let it correct you.

### Why skills fit English learning well

- **On-demand, not always-on** — the skill body is only loaded when matched, so your normal coding sessions aren''t slowed down by an English tutor prompt.
- **Progressive disclosure** — only `name` + `description` (a few hundred bytes) live in every prompt; the full instructions load only when relevant.
- **Portable** — a skill written for opencode also loads in Claude Code / Codex / Cursor because opencode reads `.claude/skills/` and `.agents/skills/` automatically.
- **Composable** — you can stack `english-coach` + `teach` + a custom `english-learning` skill in the same opencode install without conflict.

### Caveats specific to Korean learners

- The shipped `english-coach` mentions **Chinese-speaker** common mistakes, not Korean-speaker ones. The sample skill in §6 adds a Korean-specific pitfalls list — recommend swapping/augmenting.
- Korean honorific speech levels (존댓말 / 반말 / 해체) don''t map cleanly to English register; the skill should default to **professional, neutral English** and explicitly offer "more formal" / "more casual" rewrites on request.
- Hangul IME input on Windows can produce unintended half-width characters — not a skill concern, but worth knowing when reviewing pasted text.

---

## 8. Raw URLs

### Official opencode
- https://opencode.ai/docs/skills/
- https://opencode.ai/docs/agents/
- https://opencode.ai/docs/commands/
- https://opencode.ai/v2/docs/skills/
- https://opencode.ai/docs/config/
- https://opencode.ai/docs/permissions/
- https://opencode.ai/sitemap.xml
- https://opencode.ai/discord
- https://github.com/sst/opencode
- https://github.com/sst/opencode/blob/dev/packages/web/src/content/docs/skills.mdx
- https://github.com/sst/opencode/blob/c7b35342/packages/opencode/src/skill/skill.ts
- https://github.com/sst/opencode/blob/c7b35342/packages/opencode/test/skill/skill.test.ts
- https://github.com/anomalyco/opencode/blob/dev/packages/core/src/plugin/skill/customize-opencode.md
- https://github.com/anomalyco/opencode/blob/7daea69e/packages/opencode/src/skill/skill.ts
- https://github.com/anomalyco/opencode/blob/6706358a6e93daffcde534d4c23fb934a6be2fad/packages/opencode/src/skill/index.ts
- https://github.com/anomalyco/opencode/issues/29567 (built-in `customize-opencode` regression tracking)

### Third-party skill registries & awesome lists
- https://github.com/mattpocock/skills
- https://github.com/mattpocock/skills/blob/main/docs/productivity/teach.md
- https://www.skills.sh/mattpocock/skills
- https://skills.sh/
- https://github.com/anthropics/skills
- https://github.com/cloudflare/skills
- https://github.com/vercel-labs/skills
- https://github.com/agents-inc/skills
- https://github.com/Eldorado-ling/awesome-opencode-skills
- https://github.com/code-yeongyu/awesome-opencode
- https://github.com/acumenix/awesome-opencode
- https://github.com/Sassine/awesome-agent-skills
- https://mcpservers.org/ko/agent-skills

### Existing English-learning skill
- https://github.com/tianmind-studio/english-coach
- https://github.com/tianmind-studio/english-coach/blob/main/english-coach/SKILL.md
- https://github.com/tianmind-studio/english-coach/blob/main/README.ko.md
- https://github.com/reihannudin24/english-coach (fork)

### Community explainers
- https://deepwiki.com/sst/opencode/5.7-skills-system
- https://deepwiki.com/sst/opencode/5.3-built-in-tools-reference
- https://www.skillsboard.sh/opencode-skills
- https://github.com/wesammustafa/OpenCode-Everything-You-Need-to-Know/blob/main/docs/skills.md
- https://opencode.school/lessons/skills/
- https://opencode.school/exercises/learn-anything/
- https://opendesigner.io/ko/agents/opencode-design
- https://open-design.ai/ko/agents/
- https://blog.cloudflare.com/internal-ai-engineering-stack/
- https://blog.cloudflare.com/agents-platform-flue-sdk/
- https://www.npmjs.com/package/skills

### Related documentation
- https://agentskills.io (cross-tool skill spec)
- https://docs.anthropic.com/en/docs/claude-code (Claude Code — same SKILL.md format)
- https://modelcontextprotocol.io (sibling standard)