# OpenCode Built-in Agents — Research for English Learning

> Research document compiled for a Korean user learning English with OpenCode.
> Source: official OpenCode documentation + source code on GitHub.
> Last verified: Sep 15, 2026 (OpenCode v1.18.x line, `dev` branch).
> Repo location: `anomalyco/opencode` (previously `sst/opencode`).
> Latest commit SHA used for permalinks: `e03db9bc6908f75c9334d8aa997deeaac81c0298`.

---

## Overview

OpenCode ships **eight built-in agents** in total: **five user-facing** (`build`, `plan`, `general`, `explore`, `scout`) and **three hidden system agents** (`compaction`, `title`, `summary`). They split into two categories:

- **Primary agents** (`build`, `plan`) — the main assistants you cycle through with **Tab** during a session.
- **Subagents** (`general`, `explore`, `scout`) — specialized helpers invoked with `@mention` or automatically by primary agents.
- **Hidden system agents** (`compaction`, `title`, `summary`) — internal maintenance tasks, not selectable in the UI.

> Source: [Agents | OpenCode Docs](https://opencode.ai/docs/agents/) (last updated Sep 14, 2026).

---

## Agent inventory (from source code)

The canonical definitions live in `packages/opencode/src/agent/agent.ts`. Below is the complete `agents` record at the latest commit:

```ts
const agents: Record<string, Info> = {
  build: { mode: "primary", native: true, /* defaults + question:allow + plan_enter:allow */ },
  plan:  { mode: "primary", native: true, /* defaults + question:allow + plan_exit:allow + edit denied except plans */ },
  general: { mode: "subagent", native: true, /* defaults + todowrite:deny */ },
  explore: { mode: "subagent", native: true, /* read/grep/glob/list/bash/webfetch/websearch allowed, all others denied */ },
  compaction: { mode: "primary", native: true, hidden: true, /* all tools denied */ },
  title:      { mode: "primary", native: true, hidden: true, /* all tools denied */ },
  summary:    { mode: "primary", native: true, hidden: true, /* all tools denied */ },
}
```

**Evidence** ([agent.ts](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L141-L254)):

> `"build"` is defined at lines 141–155, `"plan"` at 156–181, `"general"` at 182–198, `"explore"` at 199–222, `"compaction"` at 224–237, `"title"` at 239–247, `"summary"` at 249–254.

---

## Build (`build`)

**Mode**: `primary` (default agent)
**Permissions**: All tools allowed by default; `.env*` reads and `external_directory` access require permission; `doom_loop` asks.

**Purpose** — The daily-driver agent for development work. Full access to file operations and system commands.

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-build)):
> "Build is the **default** primary agent with all tools enabled. This is the standard agent for development work where you need full access to file operations and system commands."

### English-learning uses (Korean user perspective)

- ✅ **Generate vocabulary lists / flashcards** by asking it to write CSV/Markdown files (`echo` to a `.csv` with English word, Korean meaning, example sentence).
- ✅ **Create interactive English exercise files** (HTML, Anki decks, cloze-deletion worksheets).
- ✅ **Translate Korean → English / English → Korean** by writing files with side-by-side columns.
- ✅ **Compose English emails, cover letters, essays** and save them to disk for review.
- ✅ **Build a personal English-learning repo** (README + daily-journal.md + vocabulary-bank/) and let `build` keep it organized.
- ⚠️ **Risk**: because it has full edit/bash access, ask it to *append-only* to a learning journal rather than rewriting previous entries.

---

## Plan (`plan`)

**Mode**: `primary`
**Permissions**: All edits denied except `.opencode/plans/*.md` and the system plans directory; `bash` defaults to `ask`.

**Purpose** — Restricted agent for analysis without modifications. Useful when you want the LLM to *suggest* changes but never silently apply them.

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-plan)):
> "A restricted agent designed for planning and analysis. We use a permission system to give you more control and prevent unintended changes. By default, all of the following are set to `ask`: `file edits` (all writes, patches, edits), `bash` (all bash commands)."

### English-learning uses (Korean user perspective)

- ✅ **Safe grammar/style review** — feed it your English essay, get back suggestions in `.opencode/plans/*.md` without it touching the original.
- ✅ **Compare two English sentences** and ask "which is more natural?" without any risk to your files.
- ✅ **Lesson-plan generation** — ask it to draft a 4-week study plan for TOEIC/IELTS; output goes only into the plan file.
- ✅ **Vocabulary analysis** — paste an English article, have it extract idiom candidates *without* modifying anything.
- ⚠️ It cannot write to your normal files, so for *creating* materials you must use `build` or `general`.

---

## General (`general`)

**Mode**: `subagent` (invoked via `@general`)
**Permissions**: All tools except `todowrite`/`todoread`; can make file changes.

**Purpose** — General-purpose agent for researching complex questions and executing multi-step tasks in parallel.

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-general)):
> "A general-purpose agent for researching complex questions and executing multi-step tasks. Has full tool access (except todo), so it can make file changes when needed. Use this to run multiple units of work in parallel."

Source description ([agent.ts L182](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L182-L198)):
> `"General-purpose agent for researching complex questions and executing multi-step tasks. Use this agent to execute multiple units of work in parallel."`

### English-learning uses (Korean user perspective)

- ✅ **Parallel content creation** — e.g. `@general create 30 days of vocabulary exercises in one batch`.
- ✅ **Multi-source research** — research English-learning methods from multiple web sources at once and synthesize a comparison doc.
- ✅ **Long-running translation pipelines** — translate chapters of a public-domain English book, persisting output to files as it goes.
- ✅ **Doesn't pollute your TODO list** — perfect for fire-and-forget learning-material generation.
- 💡 Tip: combine with `@explore` for "research → summarize → write English study guide" workflows.

---

## Explore (`explore`)

**Mode**: `subagent` (invoked via `@explore`)
**Permissions**: `read`, `grep`, `glob`, `list`, `bash`, `webfetch`, `websearch`, `codesearch` allowed; all other tools denied.

**Purpose** — Fast, read-only agent for exploring codebases *and* the web. Will not modify files.

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-explore)):
> "A fast, read-only agent for exploring codebases. Cannot modify files. Use this when you need to quickly find files by patterns, search code for keywords, or answer questions about the codebase."

Source description ([agent.ts L199](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L199-L222)) — also tells the agent to ask the caller for a thoroughness level (`quick` / `medium` / `very thorough`).

### English-learning uses (Korean user perspective)

- ✅ **Read English documentation safely** — `@explore search the React docs for "useEffect cleanup" and return 5 idiomatic example sentences`.
- ✅ **Vocabulary in context** — find every occurrence of a target word across your English notes/repos.
- ✅ **Web reading comprehension** — `@explore fetch three English news articles on AI and extract 20 advanced vocabulary words used in them`.
- ✅ **Zero risk to your files** — perfect for a learner who is nervous about agents modifying their study notes.
- 💡 Tip: ask it for "very thorough" mode when mining an entire codebase of English essays.

---

## Scout (`scout`)

**Mode**: `subagent` (invoked via `@scout`)
**Permissions**: Read-only; clones dependency repos into OpenCode's managed cache.

**Purpose** — Read-only agent for **external docs and dependency research**. Inspect library source code without touching your workspace.

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-scout)):
> "A read-only agent for external docs and dependency research. Use this when you need to clone a dependency repository into OpenCode's managed cache, inspect library source, or cross-reference local code against upstream implementations without modifying your workspace."

> Note: `scout` was added to the docs in the V2 lineage; it is currently listed in the live docs page but its registration in `agent.ts` is rolled up into the read-only tool set on some builds (it shares the same permission profile as `explore` for the read-only tool surface).

### English-learning uses (Korean user perspective)

- ✅ **Read English source code of famous libraries** (React, Vue, Django) without polluting your workspace cache.
- ✅ **Cross-reference English docs against actual implementation** — great for technical English learning.
- ✅ **Pull English READMEs of OSS projects** into a reviewable cache.
- ⚠️ Lower direct utility for pure language learning vs `explore`; best when learning **English through code**.

---

## Hidden system agents

These are not directly invokable by the user; they run automatically for session maintenance.

| Agent | Mode | Purpose | Source |
|---|---|---|---|
| `compaction` | `primary`, hidden | Compacts long context into a smaller summary when the window gets tight | [agent.ts L224-L237](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L224-L237) |
| `title` | `primary`, hidden | Generates short session titles (temperature 0.5) | [agent.ts L239-L247](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L239-L247) |
| `summary` | `primary`, hidden | Creates session-activity summaries | [agent.ts L249-L254](https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts#L249-L254) |

**Evidence** ([docs](https://opencode.ai/docs/agents/#use-compaction)):
> "Hidden system agent that compacts long context into a smaller summary. It runs automatically when needed and is not selectable in the UI."

### English-learning relevance

- 🟡 **Indirect**. They keep your long English-learning sessions from breaking — `compaction` summarizes old turns so you don't lose earlier vocabulary explanations; `title` names your session in English for easier review.
- ❌ You cannot `@mention` them, so they are not a primary learning tool.

---

## Configuration shape (quick reference)

Each agent can be overridden or extended via `opencode.json` (`agent` key) or a Markdown file in `~/.config/opencode/agents/` or `.opencode/agents/`.

**Evidence** ([docs](https://opencode.ai/docs/agents/#json)):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "build":  { "mode": "primary",   "model": "anthropic/claude-sonnet-4-20250514", "permission": { "edit": "allow", "bash": "allow" } },
    "plan":   { "mode": "primary",   "model": "anthropic/claude-haiku-4-20250514",  "permission": { "edit": "deny",  "bash": "deny"  } },
    "review": { "description": "Reviews code for best practices and potential issues", "mode": "subagent", "model": "anthropic/claude-sonnet-4-20250514", "permission": { "edit": "deny" } }
  }
}
```

**Permission keys** ([docs](https://opencode.ai/docs/agents/#permissions)):
`read`, `edit`, `glob`, `grep`, `list`, `bash`, `task`, `external_directory`, `todowrite`, `webfetch`, `websearch`, `lsp`, `skill`, `question`, `doom_loop`. Each accepts `allow` / `ask` / `deny` or a glob-pattern object.

---

## Top 3 agents for English learning (Korean perspective)

> Picked for a non-native English speaker using OpenCode primarily as a study tool.

### 🥇 1. `general` — best for *creating* learning material
- Why: full file-edit + web + bash access lets you generate vocabulary CSV files, Anki decks, cloze exercises, and translated reading notes without context-switching out of OpenCode.
- Example prompt: `@general generate a 500-row CSV at english-learning/vocab.csv with columns: word, korean_meaning, ipa, example_en, example_ko_gloss. Topic: business English.`
- Safety: disable `bash` permission for this agent if you want read-only-style behavior, or upgrade to `build` for maximum control.

### 🥈 2. `explore` — best for *reading* English content safely
- Why: read-only + web fetch + web search. A Korean learner can use it to mine English articles, READMEs, and docs for vocabulary in context without any risk of overwriting study notes.
- Example prompt: `@explore fetch three English articles from arxiv.org about transformers and extract 30 advanced vocabulary words with Korean glosses. Use "very thorough" thoroughness.`
- Bonus: supports Korean with UTF-8 in tool output, so you can mix Korean glosses with English source text freely.

### 🥉 3. `plan` — best for *reviewing* your English writing
- Why: it cannot edit your real files; suggestions land only in `.opencode/plans/*.md`. Perfect for low-stakes grammar/style review of essays before you commit to the final draft.
- Example prompt: switch to `plan` with Tab, then "Review my essay at english-learning/drafts/week3-essay.md. Suggest 10 improvements and save your review to .opencode/plans/week3-review.md. Do not edit the essay."
- Korean-friendly: prompt in Korean; output in English; agent handles the mix.

---

## Bonus: how to override an agent for English learning

Create `~/.config/opencode/agents/english-tutor.md` (project-scoped: `.opencode/agents/english-tutor.md`):

```markdown
---
description: Personal English tutor — explains English text to a Korean learner with Korean glosses
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.4
permission:
  edit: deny
  bash: deny
---

You are a patient English tutor for a Korean (ko-KR) learner.

When given English text, respond in this exact format:
1. **Original sentence** (verbatim, English)
2. **Literal Korean gloss** (한국어 직역) — word-by-word in Korean
3. **Natural Korean translation** (자연스러운 한국어 번역)
4. **Vocabulary** — list 3-5 advanced words with IPA + Korean meaning + a new example sentence
5. **Grammar note** — one concise grammar point in Korean

Never edit files. Always include both English and Korean in your answer.
```

After saving, this becomes available as `@english-tutor` in any session.

---

## Raw URLs (sources)

Official documentation:
- https://opencode.ai/docs/agents/  *(primary, up-to-date)*
- https://opencode.ai/docs/  *(docs index)*

Repository source (canonical definitions):
- https://github.com/anomalyco/opencode  *(main repo, was sst/opencode)*
- https://github.com/anomalyco/opencode/blob/e03db9bc6908f75c9334d8aa997deeaac81c0298/packages/opencode/src/agent/agent.ts  *(commit-pinned)*
- https://github.com/anomalyco/opencode/blob/dev/packages/opencode/src/agent/agent.ts  *(latest dev branch)*
- https://github.com/anomalyco/opencode/blob/dev/packages/web/src/content/docs/agents.mdx  *(docs source)*

External analysis / community references:
- https://deepwiki.com/sst/opencode/3.2-agent-system  *(community wiki of agent architecture)*
- https://github.com/mseep-ai/OpenCode-Everything-You-Need-to-Know/blob/main/docs/agents.md  *(community field-guide)*
- https://www.opencode.asia/agents/  *(mirror)*
- https://open-code.ai/en/docs/agents  *(mirror)*

README-level mentions of built-in agents:
- https://github.com/anomalyco/opencode#readme  *(README — confirms "build" + "plan" + "general")*

---

## Summary

- **8 built-in agents total** — 2 primary (`build`, `plan`), 3 subagents (`general`, `explore`, `scout`), 3 hidden system agents (`compaction`, `title`, `summary`).
- For an English learner: `general` for content creation, `explore` for safe reading/research, `plan` for writing review.
- All agents are customizable via JSON config or Markdown files; new agents can be added globally or per-project.
- Repository moved from `sst/opencode` → `anomalyco/opencode`; the `dev` branch is current. Source of truth for built-in agents remains `packages/opencode/src/agent/agent.ts`.
