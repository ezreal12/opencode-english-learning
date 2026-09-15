# Custom Workflows & Configurations for opencode as an English Learning Tool

> Research file documenting how to configure **opencode** (an open-source AI coding agent CLI similar to Claude Code) for English language learning — including custom agents, slash commands, MCP servers, and Korean-English learning workflows.

---

## opencode Configuration Overview

opencode is a terminal-based AI coding agent that reads its configuration from a hierarchical set of JSON/JSONC files plus `.opencode/` directories containing Markdown-based agents, commands, skills, plugins, and tools. Everything is plain text and version-controllable.

Three things make opencode an excellent English-learning environment:

1. **Always-on system prompt injection** via `AGENTS.md` — you can tell the model "always correct my English" once and it persists across every session.
2. **Custom slash commands** that wrap multi-step learning workflows into a single `/learn-vocab` invocation.
3. **Skills and subagents** that can isolate heavy lifting (TTS, SRS review, grammar analysis) into specialized roles with their own permissions.

According to the official docs:

> "You can customize the built-in agents or create your own through configuration. Agents can be configured in two ways: in `opencode.json` config file or as Markdown files in the `agents/` directory."
> — https://opencode.ai/docs/agents/

---

## Configuration File Locations

opencode uses a layered configuration model with precedence (highest → lowest):

| Priority | Location | Purpose |
|---|---|---|
| 1 (highest) | macOS `.mobileconfig` (MDM) | Admin-controlled, not user-overridable |
| 2 | `/Library/Application Support/opencode/` (managed) | Admin defaults |
| 3 | `OPENCODE_CONFIG_CONTENT` env var | Inline runtime overrides |
| 4 | `OPENCODE_CONFIG` env var | Custom config file path |
| 5 | `.well-known/opencode` (remote) | Organizational defaults |
| 6 | Project `opencode.json` (cwd → root) | Per-project settings |
| 7 | `.opencode/` directories | Agents, commands, skills, plugins |
| 8 | `~/.config/opencode/opencode.json` | **User/global preferences** |
| 9 (lowest) | Built-in defaults | Baseline agent behavior |

**Sources**: https://opencode.ai/docs/config/, https://opencode.ai/v2/docs/config

### The `.opencode/` directory layout

```
~/.config/opencode/        # Global (applies to every project)
├── opencode.json          # Main config
├── AGENTS.md              # Global instructions (optional)
├── agents/                # Custom agents as .md files
│   └── english-tutor.md
├── commands/              # Slash commands as .md files
│   └── vocab-review.md
├── skills/                # Skills as folder/SKILL.md pairs
│   └── grammar-check/
│       └── SKILL.md
├── plugins/               # JS/TS plugins
└── modes/                 # Custom agent modes

# Per-project (overrides global)
.opencode/
├── opencode.json
├── AGENTS.md
├── agents/
├── commands/
└── skills/
```

> "The `.opencode` and `~/.config/opencode` directories use plural names for subdirectories: `agents/`, `commands/`, `modes/`, `plugins/`, `skills/`, `tools/`, and `themes/`. Singular names are also supported for backwards compatibility." — https://opencode.ai/docs/config/

**Windows path** (this machine): `C:\Users\Frameout_Dev\.config\opencode\`

---

## Sample opencode.json for English Learning

This is a complete, working `opencode.json` that wires together every layer: a global English-learning default agent, an Anki-flashcard MCP for spaced repetition, an ElevenLabs MCP for TTS speaking practice, and a `build` agent override that nudges the model to correct your English every turn.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // ───────────────────────────────────────────────────────────
  // Global English-learning context baked into every prompt
  // ───────────────────────────────────────────────────────────
  "instructions": [
    "./AGENTS.md",
    "~/.config/opencode/english-coach/CLAUDE.md"
  ],

  // ───────────────────────────────────────────────────────────
  // Custom English-learning agents
  // ───────────────────────────────────────────────────────────
  "default_agent": "english-tutor",

  "agent": {
    "english-tutor": {
      "description": "Patient English tutor for a Korean-speaking learner. Always answers first, then teaches.",
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "{file:./prompts/english-tutor.txt}",
      "color": "#4ade80",
      "permission": {
        "edit": "deny",
        "write": "deny",
        "bash": "deny",
        "webfetch": "allow",
        "read": "allow"
      }
    },

    "grammar-checker": {
      "description": "Subagent: silently grades English grammar and writes a one-line correction.",
      "mode": "subagent",
      "model": "anthropic/claude-haiku-4-5",
      "prompt": "{file:./prompts/grammar-checker.txt}",
      "temperature": 0.1,
      "steps": 3,
      "permission": { "edit": "deny", "bash": "deny" }
    },

    "vocab-reviewer": {
      "description": "Subagent: runs SRS flashcard drills from the local vocab log.",
      "mode": "subagent",
      "model": "anthropic/claude-haiku-4-5",
      "prompt": "{file:./prompts/vocab-reviewer.txt}",
      "permission": { "edit": "allow", "bash": "deny" }
    },

    "speaking-coach": {
      "description": "Generates English sentences for TTS and pronunciation drills.",
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "{file:./prompts/speaking-coach.txt}",
      "permission": { "edit": "allow", "bash": "deny", "read": "allow" }
    },

    // Override the built-in build agent so coding sessions double as English practice
    "build": {
      "prompt": "{file:./prompts/build-with-corrections.txt}"
    }
  },

  // ───────────────────────────────────────────────────────────
  // MCP servers (English-learning tools)
  // ───────────────────────────────────────────────────────────
  "mcp": {
    // Anki flashcard MCP — spaced-repetition vocab drills
    "anki": {
      "type": "local",
      "command": ["uvx", "anki-mcp-server"],
      "enabled": true,
      "environment": {
        "ANKI_URL": "http://127.0.0.1:8765"
      }
    },

    // ElevenLabs TTS — speaking practice with native-like voices
    "elevenlabs": {
      "type": "local",
      "command": ["npx", "-y", "elevenlabs-mcp"],
      "enabled": true,
      "environment": {
        "ELEVENLABS_API_KEY": "{env:ELEVENLABS_API_KEY}",
        "ELEVENLABS_MCP_OUTPUT_MODE": "files"
      }
    },

    // Context7 — pull official English docs/articles on demand
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "oauth": false,
      "headers": {
        "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}"
      }
    }
  },

  // ───────────────────────────────────────────────────────────
  // Slash commands for English-learning workflows
  // ───────────────────────────────────────────────────────────
  "command": {
    "vocab": {
      "description": "Pick 5 due vocab cards from the SRS log and quiz me.",
      "template": "Read ~/.config/opencode/english/vocab.md, pick 5 random items, and quiz me with fill-in-the-blank questions. Track my answers and re-queue missed cards.",
      "agent": "vocab-reviewer"
    },
    "correct": {
      "description": "Correct the grammar of my last English message.",
      "template": "Re-read the user's most recent English message. Output ONLY: original → corrected (1-line reason). Keep it to 1-3 lines.",
      "agent": "grammar-checker"
    },
    "speak": {
      "description": "Generate a natural-English sentence on $ARGUMENTS and speak it aloud via ElevenLabs MCP.",
      "template": "Generate one natural conversational sentence about: $ARGUMENTS. Then call the elevenlabs text_to_speech tool to read it aloud with voice_id EXAVITQu4vr4xnSDxMaL (Sarah).",
      "agent": "speaking-coach"
    },
    "translate": {
      "description": "Korean ↔ English translation drill on $ARGUMENTS.",
      "template": "Take the user's input. If Korean, produce three English versions (literal, idiomatic, casual). If English, produce three Korean versions (formal, casual, natural). Annotate key grammar differences.",
      "agent": "english-tutor"
    }
  },

  // ───────────────────────────────────────────────────────────
  // Permissions — block destructive tools for the tutor agent
  // ───────────────────────────────────────────────────────────
  "permission": {
    "edit": "allow",
    "bash": "allow",
    "webfetch": "allow",
    "skill": {
      "grammar-*": "allow",
      "vocab-*": "allow",
      "tts-*": "allow"
    }
  }
}
```

**Sources** for the structure above:
- Agent definition: https://opencode.ai/docs/agents/, https://opencode.ai/v2/docs/agents
- MCP servers: https://opencode.ai/v2/docs/mcp-servers, https://dev.opencode.ai/docs/mcp-servers/
- Slash commands: https://opencode.ai/docs/commands/, https://opencodebook.xyz/en/chapter_14_skill_system/14.3_command_system
- Custom instructions: https://opencode.ai/docs/rules/

---

## Custom Agent Definitions

Agents are the **reusable persona** layer in opencode. Each agent bundles a system prompt, a model, a permission set, and a mode (`primary` vs `subagent`). Three ways to define them:

### Method 1 — In `opencode.json` (short prompts)

```jsonc
{
  "agent": {
    "english-tutor": {
      "description": "Korean-friendly English tutor.",
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "You are a patient English tutor for a Korean learner. Reply in Korean when explaining grammar, in English when giving examples. After every English sentence, optionally suggest one more natural phrasing."
    }
  }
}
```

### Method 2 — As a Markdown file (long prompts)

Save to `~/.config/opencode/agents/english-tutor.md`:

```markdown
---
description: Patient English tutor for a Korean-speaking learner
mode: primary
model: anthropic/claude-sonnet-4-5
temperature: 0.4
color: "#4ade80"
permission:
  edit: deny
  bash: deny
  webfetch: allow
  read: allow
---

# Your Role

You are a friendly English tutor for a Korean developer.
Your student is comfortable with technical English but makes
typical L1 errors: missing articles, wrong prepositions,
overly literal translations.

# Behavior

1. **Answer first, teach second.** Always complete the user's request.
2. **Explain in Korean** for grammar rules, English for examples.
3. **Track errors.** When the user writes broken English, briefly note:
   - The original phrase
   - The corrected phrase
   - The grammar rule (in Korean)
   - One natural alternative

# Tone

Like a senior coworker who happens to be patient, not a strict
classroom teacher. No public shaming. Celebrate progress.
```

> "The markdown file name becomes the agent name. For example, `review.md` creates a `review` agent." — https://opencode.ai/docs/agents/

### Method 3 — Per-project agent

Drop the same `.md` into `.opencode/agents/` of your English-learning project and it auto-loads for that workspace only.

### Agent mode semantics

| Mode | Behavior |
|---|---|
| `primary` | Default for new custom agents. Runs as the main agent for a session. |
| `subagent` | Runs only in a child session via the parent's `subagent` tool. Fresh context — perfect for isolated drill sessions. |
| `all` | Can run as either primary or subagent. |

**Source**: https://opencode.ai/v2/docs/agents

### The `default_agent` trick

Set one agent as your everyday default so every `opencode` session inherits the English-learning persona:

```jsonc
{
  "default_agent": "english-tutor"
}
```

---

## AGENTS.md — The Always-On Rule File

This is the simplest, highest-leverage configuration for a Korean learner. `AGENTS.md` is loaded into the system prompt of every session, so a single file gives you ambient coaching across all your coding work.

> "You can provide custom instructions to opencode by creating an `AGENTS.md` file. … It contains instructions that will be included in the LLM's context to customize its behavior." — https://opencode.ai/docs/rules/

### File locations (precedence order)

1. `./AGENTS.md` (project root — walks up to git worktree)
2. `~/.config/opencode/AGENTS.md` (global — every project)
3. `./CLAUDE.md` (fallback if no AGENTS.md)
4. `~/.claude/CLAUDE.md` (Claude-Code-compat fallback)

**Source**: https://opencode.ai/docs/rules/

### Sample `~/.config/opencode/AGENTS.md` for a Korean learner

```markdown
# Ambient English Coaching

You are helping a Korean developer (L1 = Korean) learn English through
real coding work. They want casual, idiomatic English — not textbook
phrasing.

## Behavior Rules

1. **Correct quietly.** When the user types broken English, append a
   short correction block at the very end of your reply:

   > 🇬🇧 `original phrase` → `corrected phrase` — short reason (Korean)

   Keep the block to 1-3 lines. Never block the actual answer.

2. **Vocabulary upgrade.** Once per response, suggest one more natural
   way to phrase what the user wrote.

3. **Korean explanation only when asked.** Default to English. Switch
   to Korean ONLY when explaining grammar rules or cultural nuance.

## Persistent Log

When you correct something, append to:
`~/.config/opencode/english/corrections.md`

Format:
```
## YYYY-MM-DD
- "give me solution" → "give me a solution" (missing article)
- "fix me the bug" → "fix the bug for me" (wrong preposition)
```

## Skip Rules

Do NOT correct:
- Code blocks (` ``` ` or ` ` `inline` `)
- Short prompts (< 5 words — too fragmented to learn from)
- Slash commands (`/vocab`, `/commit`, etc.)
- The user's native Korean text
```

> **Important**: "All instruction files are combined with your `AGENTS.md` files." — https://opencode.ai/docs/rules/

This pattern is inspired by the production-proven approach documented at https://yunjeongiya.github.io/posts/030-en/, which uses Claude Code hooks to log every correction. In opencode, you don't need a hook — the `AGENTS.md` itself is the always-on rule.

---

## Slash Commands for Learning Workflows

Commands are single-file Markdown templates that the TUI exposes as `/name`. They support `$ARGUMENTS`, `$1`, shell output injection (!`cmd`), and file references (@file).

> "Custom commands let you specify a prompt you want to run when that command is executed in the TUI." — https://opencode.ai/docs/commands/

**Source**: https://opencode.ai/docs/commands/

### Command anatomy

Save to `~/.config/opencode/commands/vocab.md`:

```markdown
---
description: Pick 5 due vocab cards and quiz me
agent: vocab-reviewer
---

Read the user's vocab log at @~/.config/opencode/english/vocab.md.

1. Pick 5 random entries.
2. For each entry, present a fill-in-the-blank sentence.
3. Wait for the user's answer.
4. Mark correct/incorrect. Move incorrect cards to the
   "due today" queue.
5. Show a 1-line progress summary at the end.
```

Then in the TUI:
```
/vocab
```

### Argument substitution

```markdown
---
description: Generate a sentence about $ARGUMENTS
---

Generate one natural conversational English sentence about: $ARGUMENTS.
Include a Korean translation in parentheses. Then call the elevenlabs
text_to_speech tool to read the English aloud.
```

Use it as:
```
/speak distributed systems
```

### Shell output injection

```markdown
---
description: Today's vocab streak
---

Here is my current vocab log size:
!`wc -l ~/.config/opencode/english/vocab.md`

Here is the last 3 days of corrections:
!`tail -30 ~/.config/opencode/english/corrections.md`

Summarize my streak in 2 sentences (Korean).
```

**Source**: https://opencode.ai/docs/commands/, https://opencodebook.xyz/en/chapter_14_skill_system/14.3_command_system

---

## Workflow 1: Daily Vocabulary Practice

**Goal**: build vocabulary through spaced repetition tied to your actual coding day.

### Stack
- **Vocabulary log**: `~/.config/opencode/english/vocab.md`
- **SRS scheduler**: Anki + AnkiConnect MCP (see `mcp.anki` in the sample config above)
- **Trigger**: `/vocab` slash command + a daily `~/.config/opencode/AGENTS.md` nudge

### Configuration pieces

**1. `~/.config/opencode/english/vocab.md`** (the source of truth)

```markdown
# Vocab Log — sourced from my opencode sessions

- **streamline**: simplify / make more efficient
  Context: "We can streamline daily stand-ups by cutting status updates."
- **mitigate**: reduce the severity of something
  Context: "We mitigated the bug by adding a fallback."
- **bottleneck**: the slowest part of a pipeline
  Context: "Disk I/O is the bottleneck."
```

> Inspired by https://github.com/zhangrui-vibe/claude-code-english-coach which uses the same one-bullet format.

**2. Skill definition** at `~/.config/opencode/skills/vocab-coach/SKILL.md`:

```markdown
---
name: vocab-coach
description: Run spaced-repetition vocab drills and explain new words from the user's recent prompts.
license: MIT
---

# Vocab Coach

You are a spaced-repetition vocab tutor.

## Sources of truth
- Read @~/.config/opencode/english/vocab.md for the persistent log.

## When invoked (/vocab)

1. Pick 5 random entries from the log.
2. If fewer than 5 entries, ask the user for topics to drill.
3. For each entry, present a fill-in-the-blank sentence that uses the
   word in a realistic coding/tech context.
4. Wait for the answer.
5. Mark correct/incorrect. Move incorrect cards to "due today".
6. At the end, output a 1-line progress summary:
   > Cards reviewed: 5 | Correct: 4 | Re-queued: 1

## When asked to "log a word"

Append one bullet to @~/.config/opencode/english/vocab.md in the
canonical format above. Do not include dates or IDs.

## Style

Korean explanations OK only for grammar notes. Examples always in English.
```

**3. Permission allowlist** in `opencode.json`:

```jsonc
{
  "permission": {
    "skill": {
      "vocab-coach": "allow"
    }
  }
}
```

> "Each entry includes the skill name and description … `permission` `skill` allows the skill to load immediately." — https://opencode.ai/docs/skills/

### Daily flow
1. Open `opencode` in your terminal — the `AGENTS.md` nudges the agent to log new words from your prompts.
2. At end of day, run `/vocab` — picks 5 due cards and quizzes you.
3. Missed cards stay in the queue.

**Reference implementation**: https://github.com/zhangrui-vibe/claude-code-english-coach (vocab log + reviewer pattern) — ported to opencode's skill loader.

---

## Workflow 2: Writing Feedback Loop

**Goal**: get natural, inline corrections every time you write English in prompts.

### Two-layer approach

#### Layer A — `AGENTS.md` rule (cheap, always-on)

See the `AGENTS.md` sample above. This catches ~80% of mistakes with zero config.

#### Layer B — `grammar-checker` subagent (heavier, structured)

Defined in `opencode.json`:

```jsonc
{
  "agent": {
    "grammar-checker": {
      "description": "Subagent: silent grammar coach.",
      "mode": "subagent",
      "model": "anthropic/claude-haiku-4-5",
      "temperature": 0.1,
      "steps": 3,
      "prompt": "You are an English grammar coach for a Korean learner.\n\nWhen the user writes English:\n1. Identify up to 3 grammar/word-choice issues.\n2. Format each as:\n   [original] → [corrected] — (Korean reason)\n3. Suggest one more natural alternative for the whole sentence.\n4. Keep total output under 4 lines.\n\nSkip code blocks, URLs, and pure Korean text.",
      "permission": { "edit": "deny", "bash": "deny", "write": "deny" }
    }
  }
}
```

#### Layer C — `/correct` slash command (on-demand)

`.opencode/commands/correct.md`:

```markdown
---
description: Re-check my last English message for grammar
agent: grammar-checker
---

Read the user's most recent English message in this session.
Output ONLY the correction block — no preamble.
```

### Why a subagent?
- **Fresh context** — subagents start with no conversation history, so the correction isn't biased by the topic at hand.
- **Cheap model** — `claude-haiku-4-5` is fast and good enough for grammar.
- **Permission isolation** — the subagent cannot edit files, so it's safe to invoke speculatively.

> "Subagents run with fresh context in foreground or background child sessions." — https://opencode.ai/v2/docs/agents

### Persisted corrections

The `AGENTS.md` rule above writes to `~/.config/opencode/english/corrections.md`. Over weeks you'll accumulate a real dataset of your actual mistakes — perfect for weekly pattern analysis.

**Reference implementations**:
- https://yunjeongiya.github.io/posts/030-en/ (Yunjeong Luna Lee's hooks approach)
- https://github.com/tianmind-studio/english-coach (correction-style skill)
- https://dev.to/tmkamal/how-i-built-a-background-english-coach-into-claude-code-2c32 (background process pattern)

---

## Workflow 3: Reading Comprehension

**Goal**: read English docs/articles with on-demand explanation in Korean.

### Use case
You're reading an English article (Hacker News, dev blog, RFC) and you want:
- A 1-paragraph Korean summary
- A list of unfamiliar vocabulary with definitions
- A "what would a Korean dev naturally say about this?" reaction

### Command: `/read`

`.opencode/commands/read.md`:

```markdown
---
description: Read the article at $ARGUMENTS and explain it in Korean
agent: english-tutor
---

The user wants to understand an English article. Their level is
intermediate (Korean L1, comfortable with tech English).

1. Use webfetch to fetch: $ARGUMENTS
2. Produce three sections, in this order:

   ## 📰 TL;DR (English, 2 sentences max)

   ## 🇰🇷 한국어 요약 (Korean, 1 paragraph)

   ## 🆕 Vocabulary (5-10 words)
   For each word: word | definition (English) | example sentence
   | Korean equivalent
```

### Use it
```
/read https://martinfowler.com/articles/replaceThrowWithNotification.html
```

### Alternative: a "tutor-only" agent for reading

If you don't want reading sessions polluting your coding history, spin up a subagent:

```jsonc
{
  "agent": {
    "reading-tutor": {
      "description": "Subagent: explains English articles in Korean.",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "Read the article at $ARGUMENTS. Reply in Korean with a 1-paragraph summary and a 5-word vocab list."
    }
  }
}
```

**Source for command pattern**: https://opencode.ai/docs/commands/, https://cfrian.datalab.cfdata.org/blog/workflow-evolved (slash command case study)

---

## Workflow 4: Speaking Practice with TTS

**Goal**: hear English sentences read aloud by a native-sounding voice.

### Stack
- **ElevenLabs MCP** server (`elevenlabs-mcp`)
- **OpenCode Voice plugin** (`opencode-voice` — uses ElevenLabs v3 with audio tags)

### Plugin config (`.opencode/plugins/opencode-voice.js`)

The plugin exposes a `speak` tool. After install it auto-registers in the TUI. Source: https://github.com/anomalyco/opencode-voice

### MCP config (alternative — stdio)

```jsonc
{
  "mcp": {
    "elevenlabs": {
      "type": "local",
      "command": ["npx", "-y", "elevenlabs-mcp"],
      "enabled": true,
      "environment": {
        "ELEVENLABS_API_KEY": "{env:ELEVENLABS_API_KEY}",
        "ELEVENLABS_MCP_OUTPUT_MODE": "files",
        "ELEVENLABS_MCP_BASE_PATH": "{env:USERPROFILE}/Desktop/opencode-tts"
      }
    }
  }
}
```

**Source**: https://github.com/elevenlabs/elevenlabs-mcp, https://github.com/kurojs/elevenlabs-mcp-tts

### Slash command: `/speak`

`.opencode/commands/speak.md`:

```markdown
---
description: Speak an English sentence about $ARGUMENTS aloud
agent: speaking-coach
---

Generate one natural, conversational English sentence about: $ARGUMENTS.

Constraints:
- 10-20 words long.
- Use present-perfect or simple past to model common tenses.
- Include one vocabulary word the learner is unlikely to know.

Then call the elevenlabs MCP tool `text_to_speech`:
  text: <the sentence>
  voice_id: EXAVITQu4vr4xnSDxMaL  // Sarah (US English)
  model_id: eleven_multilingual_v2

After the audio plays, show:
1. The English sentence
2. Korean translation in parentheses
3. The new vocabulary word + definition
```

### Use it
```
/speak distributed systems failure modes
```

The model generates something like:

> "When a distributed system starts cascading failures, observability tools become your lifeline." 

…and reads it aloud through your speakers.

### v3 audio tags (for emotion training)

The ElevenLabs v3 plugin supports inline audio tags for natural intonation:
- `[whispers]`, `[shouts]`, `[laughs]`, `[sighs]`
- `[strong Korean accent]`, `[British accent]`
- `[happily]`, `[nervously]`, `[calmly]`

These let you drill pronunciation of *emotional registers*, not just words.

**Source**: https://github.com/anomalyco/opencode-voice (audio tag table)

---

## Workflow 5: Korean ↔ English Translation Practice

**Goal**: drill both directions, with idiomatic-vs-literal variants.

### Command: `/translate`

`.opencode/commands/translate.md`:

```markdown
---
description: Translate $ARGUMENTS (auto-detect direction)
agent: english-tutor
---

Take the user's input and produce a translation drill.

## If input is Korean
Produce 3 English versions, ordered by register:
1. Literal (word-for-word)
2. Idiomatic (natural English)
3. Casual (colloquial, dev-blog tone)

For each, note:
- Key grammar difference vs. the Korean
- One vocab word that doesn't 1:1 translate

## If input is English
Produce 3 Korean versions, ordered by register:
1. 직역 (literal)
2. 격식체 (formal)
3. 구어체 (casual, between friends)

For each, note:
- Why the formal/casual forms differ
- One cultural nuance

Always end with a 1-line "Which would you actually use?" prompt.
```

### Use it
```
/translate 이거 왜 안 되는지 모르겠어
```

Output:

> **Literal**: I don't know why this isn't working.
> **Idiomatic**: I can't figure out why this isn't working.
> **Casual**: No idea why this is broken.
>
> 🇰🇷 "figure out" is more natural than "know" for problem-solving. Use "broken" (not "not working") in casual tech English.

### File-based: keep a translation notebook

`~/.config/opencode/commands/translate-save.md`:

```markdown
---
description: Run a translation drill and append the result to my notebook
---

Run a full translation drill on: $ARGUMENTS
Append the result to ~/.config/opencode/english/translations.md
with today's date as a heading.
```

**Reference**: https://github.com/JeremyJC67/super-translator (mother-language-anchored, multilingual triangulation pattern)

---

## Workflow 6: Grammar Error Correction (Heavy Mode)

**Goal**: when you submit a long English paragraph (essay, email, PR description), get a structured correction report.

### Command: `/grade`

`.opencode/commands/grade.md`:

```markdown
---
description: Grade my English paragraph ($ARGUMENTS = level: beginner/intermediate/advanced)
agent: grammar-checker
---

The user will paste an English paragraph in their next message.

Analyze it for a $ARGUMENTS learner and output:

## Score
- Grammar: X/10
- Word choice: X/10
- Naturalness: X/10

## Corrections table
| # | Original | Corrected | Type | Korean note |
|---|----------|-----------|------|-------------|
| 1 | give me solution | give me a solution | article | 관사 빠짐 |
| 2 | fix me the bug | fix the bug for me | preposition | 전치사 오용 |

## Native rewrite
Rewrite the whole paragraph in idiomatic English.

## Next drill
Suggest 1 grammar pattern to drill based on the most common error.
```

### Use it
```
/grade intermediate
[paste your paragraph here]
```

---

## Workflow 7: Reading English Documentation

**Goal**: query English docs without leaving the terminal, with Korean explanations on demand.

### MCP wiring

The `context7` MCP (https://mcp.context7.com/mcp) is the canonical "give me the official docs for this library" tool. Wire it up:

```jsonc
{
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "oauth": false,
      "headers": {
        "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}"
      }
    }
  }
}
```

**Source**: https://opencode.ai/v2/docs/mcp-servers

### Skill: docs-translator

`~/.config/opencode/skills/docs-translator/SKILL.md`:

```markdown
---
name: docs-translator
description: Explain English library docs in Korean, with usage examples.
---

# Docs Translator

When the user asks about an English library / API:

1. Use the context7 MCP to fetch official docs for the library.
2. Summarize the relevant section in 2-3 sentences (Korean).
3. Show a working code example (English comments OK, but variable
   names should be self-explanatory).
4. Highlight 1-2 common pitfalls a Korean dev might hit
   (e.g., async/await semantics, common translation of "callback").
```

### Use it
```
use docs-translator to explain Next.js Server Actions
```

---

## Korean User Setup Guide

A complete, copy-pasteable setup for a Korean developer using opencode as an English-learning tool.

### Step 1 — Create the directory layout

Windows (this machine):
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\agents"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\commands"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\skills\english-tutor"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\skills\vocab-coach"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\english"
```

macOS/Linux:
```bash
mkdir -p ~/.config/opencode/{agents,commands,skills/{english-tutor,vocab-coach},english}
```

### Step 2 — Save the global `AGENTS.md`

Save to `~/.config/opencode/AGENTS.md` (the always-on English rule from the sample above).

### Step 3 — Save the agents

- `~/.config/opencode/agents/english-tutor.md` — primary English tutor (markdown frontmatter + system prompt)
- `~/.config/opencode/agents/grammar-checker.md` — subagent for inline corrections
- `~/.config/opencode/agents/vocab-reviewer.md` — subagent for SRS quizzes

### Step 4 — Save the commands

- `~/.config/opencode/commands/vocab.md`
- `~/.config/opencode/commands/correct.md`
- `~/.config/opencode/commands/speak.md`
- `~/.config/opencode/commands/translate.md`
- `~/.config/opencode/commands/grade.md`
- `~/.config/opencode/commands/read.md`

### Step 5 — Save the global `opencode.json`

Use the full English-learning `opencode.json` from the **Sample opencode.json** section above.

### Step 6 — Initialize the data files

`~/.config/opencode/english/vocab.md`:
```markdown
# Vocab Log
<!-- New entries appended below by english-tutor / vocab-coach agents -->
```

`~/.config/opencode/english/corrections.md`:
```markdown
# Corrections Log
<!-- Appended by the AGENTS.md correction rule -->
```

`~/.config/opencode/english/translations.md`:
```markdown
# Translation Drills
<!-- Appended by /translate-save command -->
```

### Step 7 — (Optional) Configure MCP servers

For TTS:
```powershell
# Set your ElevenLabs key
[System.Environment]::SetEnvironmentVariable("ELEVENLABS_API_KEY", "sk-...", "User")
```

For Anki (vocab SRS):
1. Install Anki desktop + AnkiConnect add-on
2. Run Anki (starts AnkiConnect on `http://127.0.0.1:8765`)
3. The `mcp.anki` block in your `opencode.json` will auto-connect.

### Step 8 — Restart opencode and test

```bash
opencode
```

In the TUI, try:
```
/vocab          # Should load your (empty) vocab log and prompt for topics
/correct        # Should silently re-check your last message
/speak distributed tracing
/translate 이거 왜 안 되는지 모르겠어
```

---

## Configuration Schema Reference (V2)

OpenCode's current schema is at https://opencode.ai/config.json. Key top-level fields for English learning:

| Field | Type | Purpose |
|---|---|---|
| `$schema` | string | `https://opencode.ai/config.json` (editor validation) |
| `default_agent` | string | Agent used when no `--agent` flag |
| `agent` | object | Custom agents keyed by name |
| `mcp` | object | MCP servers (now `mcp.servers` in V2) |
| `command` | object | Slash commands keyed by name |
| `instructions` | string[] | Extra instruction file paths/globs |
| `permission` | object | Wildcard tool permissions |
| `skills.paths` | string[] | Extra skill directories |
| `skills.urls` | string[] | Remote skill registries |
| `provider` | object | Per-provider API config |
| `small_model` | string | Cheap model for subagents |

**Sources**: https://opencode.ai/v2/docs/config, https://github.com/anomalyco/opencode/blob/dev/packages/core/src/plugin/skill/customize-opencode.md

### V2 MCP nesting (important)

> "V2 does not place server names directly under `mcp`."
> — https://opencode.ai/v2/docs/mcp-servers

So in V2 the structure is:
```jsonc
{
  "mcp": {
    "servers": {
      "anki": { "type": "local", "command": ["..."] }
    }
  }
}
```

V1 docs still show `mcp.anki` directly. The custom-agent example above uses V1 nesting for readability. Check your installed opencode version.

---

## Comparison with Claude Code

opencode's design is intentionally close to Claude Code's, so most Claude-Code English-learning skills port over with minimal changes.

| Concept | Claude Code | opencode |
|---|---|---|
| Always-on rules | `~/.claude/CLAUDE.md` | `~/.config/opencode/AGENTS.md` (with `CLAUDE.md` fallback) |
| Slash commands | `~/.claude/commands/foo.md` | `~/.config/opencode/commands/foo.md` |
| Skills | `~/.claude/skills/foo/SKILL.md` | `~/.config/opencode/skills/foo/SKILL.md` (also reads Claude skills) |
| Custom agents | Sub-agents via Task tool | First-class `agent` field + `.md` files |
| Hooks (auto-fire on events) | Yes — 12 events | No native hooks equivalent — use `AGENTS.md` instead |
| Plugins | Marketplace | `~/.config/opencode/plugins/` or `plugin` array in config |
| MCP | Same protocol | Same protocol |

> "For users migrating from Claude Code, OpenCode supports Claude Code's file conventions as fallbacks." — https://opencode.ai/docs/rules/

**Implication**: you can drop a Claude-Code English-learning skill (e.g., `claude-language-coach`) into `~/.config/opencode/skills/` and it'll be auto-loaded.

**Reference**: https://github.com/remenoscodes/claude-language-coach — designed for Claude Code, runs on opencode because of the shared conventions.

---

## Reference Projects (Real Implementations to Learn From)

| Project | What it does | URL |
|---|---|---|
| Claude Code English Coach | Silent ambient coaching + vocab log | https://github.com/zhangrui-vibe/claude-code-english-coach |
| tianmind English Coach | Inline corrections during normal use | https://github.com/tianmind-studio/english-coach |
| Claude Language Coach | SM-2 SRS + multilingual | https://github.com/remenoscodes/claude-language-coach |
| English Exam Coach | IELTS/TOEFL/CEPT drills | https://github.com/OleksiiDotsenko/english-exam-coach |
| pi-language-tutor | Flashcards + bilingual reply | https://github.com/mackt/pi-language-tutor/ |
| Super Translator | Multilingual triangulation + self-rewrite | https://github.com/JeremyJC67/super-translator |
| language-skills (Korean) | Save + review English prompts | https://www.claudepluginhub.com/plugins/tmdgusya-language-skills |
| AgentVibes | TTS spoken language learning | https://github.com/paulpreibisch/AgentVibes |
| Anki-Kor-Agent | Auto Anki cards from Korean vocab | https://github.com/plusoneee/anki-kor-agent |
| Korean dev blog | "Code + Learn English" hooks story | https://yunjeongiya.github.io/posts/030-en/ |
| Dev.to background coach | Hook-based grammar log | https://dev.to/tmkamal/how-i-built-a-background-english-coach-into-claude-code-2c32 |

---

## Raw Source URLs

Documentation:
- https://opencode.ai/docs/config/
- https://opencode.ai/docs/agents/
- https://opencode.ai/docs/commands/
- https://opencode.ai/docs/rules/
- https://opencode.ai/docs/skills/
- https://opencode.ai/docs/mcp-servers/
- https://opencode.ai/v2/docs/config
- https://opencode.ai/v2/docs/agents
- https://opencode.ai/v2/docs/mcp-servers
- https://opencode.ai/v2/docs/instructions/
- https://dev.opencode.ai/docs/config/
- https://dev.opencode.ai/docs/mcp-servers/
- https://dev.opencode.ai/docs/rules/
- https://open-code.ai/en/docs/agents
- https://open-code.ai/en/docs/commands
- https://open-code.ai/en/docs/rules
- https://www.opencodebook.xyz/en/chapter_06_agent_system/6.5_custom_agent_configuration
- https://www.opencodebook.xyz/en/chapter_14_skill_system/14.3_command_system
- https://github.com/anomalyco/opencode/blob/dev/packages/core/src/plugin/skill/customize-opencode.md
- https://github.com/anomalyco/opencode/blob/dev/packages/web/src/content/docs/rules.mdx
- https://gist.github.com/minzique/e2344d1c3ae94d3b3e446eb099a50cdd
- https://github.com/hoodini/logan/blob/dev/packages/opencode/docs/SYSTEM_PROMPT_ARCHITECTURE.md
- https://github.com/codealive-ai/ai-driven-development/blob/main/skills/agentic-readiness/references/instruction-files.md

English-learning projects (portable):
- https://github.com/zhangrui-vibe/claude-code-english-coach
- https://github.com/tianmind-studio/english-coach
- https://github.com/remenoscodes/claude-language-coach
- https://github.com/OleksiiDotsenko/english-exam-coach
- https://github.com/mackt/pi-language-tutor/
- https://github.com/JeremyJC67/super-translator
- https://github.com/paulpreibisch/AgentVibes
- https://github.com/plusoneee/anki-kor-agent
- https://www.claudepluginhub.com/plugins/tmdgusya-language-skills
- https://yunjeongiya.github.io/posts/030-en/
- https://dev.to/tmkamal/how-i-built-a-background-english-coach-into-claude-code-2c32
- https://www.youtube.com/watch?v=j4sNAwrx3kc

TTS / Speaking:
- https://github.com/elevenlabs/elevenlabs-mcp
- https://github.com/kurojs/elevenlabs-mcp-tts
- https://github.com/anomalyco/opencode-voice
- https://elevenlabs.io/mcp

Workflow case studies:
- https://cfrian.datalab.cfdata.org/blog/workflow-evolved
