# 영어 학습을 위한 OpenCode 생태계 통합 조사 보고서

> **대상 독자**: OpenCode(AI 코딩 에이전트 CLI)를 활용해 영어를 학습하려는 한국 개발자
> **조사 일시**: 2026-09-15
> **조사 방법**: 10개 librarian 서브 에이전트 병렬 디스패치 (웹 검색 + 공식 문서 + GitHub 소스 분석)
> **백업 폴더**: `C:\Users\Frameout_Dev\Desktop\work\test4\english-learning-research\`
> **총 백업 파일**: 10개 (총 ~312 KB, 모든 출처 URL 보존)

---

## 0. 한 줄 요약 (TL;DR)

> **5분 안에 시작하기**: ① `~/.config/opencode/opencode.json`에 `default_agent: "english-tutor"` 지정 + ② `AGENTS.md`에 "Always correct my English" 규칙 추가 + ③ `@JeffGuKang/opencode-english-ssam` 플러그인 설치 + ④ `bln-mcp-grammar-server` MCP 추가 + ⑤ ElevenLabs 또는 Kokoro TTS MCP 연결. 이 5단계만으로 코드 작성 중 자동으로 영어 피드백을 받을 수 있습니다.

자세한 설정은 §3, 도구 선택은 §4를 참조하세요.

---

## 1. 백업 파일 인덱스 (10개 파일, 전체 출처 URL 포함)

| # | 파일명 | 크기 | 핵심 내용 | 읽기 순서 |
|---|--------|------|----------|-----------|
| 01 | `01-opencode-builtin-agents.md` | 16.6 KB | OpenCode 기본 제공 8개 에이전트 (`build`, `plan`, `general`, `explore`, `scout`, `compaction`, `title`, `summary`) | ★★★ 먼저 읽기 |
| 02 | `02-opencode-plugins.md` | 35.2 KB | 플러그인 생태계 (1,880개). **`opencode-english-ssam` (Korean 튜터)** 포함 | ★★★★ 핵심 |
| 03 | `03-mcp-translation.md` | 32.1 KB | 번역 MCP (DeepL, Papago, Lara, LibreTranslate 등 13개) | ★★★ |
| 04 | `04-mcp-dictionary.md` | 32.1 KB | 사전/어휘 MCP (Merriam-Webster, Cambridge, Wiktionary, Anki 등 25개+) | ★★★ |
| 05 | `05-mcp-tts-speech.md` | 55.8 KB | TTS/STT/발음 MCP (40+). **`mcp-server-pronunciation` (한국어 L1 전용)** 포함 | ★★★★ 핵심 |
| 06 | `06-mcp-grammar.md` | 23.4 KB | 문법 검사 MCP 15개. **`bln-mcp-grammar-server` (L1-aware)** 추천 | ★★★★ 핵심 |
| 07 | `07-opencode-skills.md` | 27.5 KB | Skills 시스템 + 기존 스킬 카탈로그 + **한국어 학습용 SKILL.md 템플릿** | ★★★ |
| 08 | `08-korean-resources.md` | 32.9 KB | 한국어 튜토리얼, 한국 개발자 플러그인, Papago/KoGPT API, **스픽/엘사/케이크** 등 유료 학습 앱 비교 | ★★★ |
| 09 | `09-awesome-lists.md` | 17.6 KB | awesome-mcp-servers 12개, 디렉토리 13개, **언어학습 MCP 32개 카탈로그** | ★★ 탐색용 |
| 10 | `10-custom-workflows.md` | 39.4 KB | **`opencode.json` 전체 설정 예시** + 6개 슬래시 커맨드 + 4개 커스텀 에이전트 | ★★★★ 즉시 적용 |

---

## 2. 추천 스택 — 한국 개발자 영어 학습용 (3-Tier)

### Tier 1 — 즉시 적용 (5분, 무료)

| 구성 요소 | 선택 | 이유 | 백업 파일 |
|----------|------|------|-----------|
| 기본 에이전트 | `english-tutor` (커스텀) | 한국어 설명 + 영어 예시 | #10 §4 |
| 규칙 파일 | `~/.config/opencode/AGENTS.md` | "Always correct my English" 영구 규칙 | #10 §3 |
| 플러그인 | `@JeffGuKang/opencode-english-ssam` | 한국어 학습자 전용 영어 튜터 (npm) | #02 §5.2 |
| 문법 MCP | `bln-mcp-grammar-server` (BeLikeNative) | L1-aware 한국어 설명, API key 불필요 | #06 §1 |
| 무료 TTS | `gTTS` (`ahamed-kashif/tts-mcp-server`) | 듣기 연습용, 60+ 언어 | #05 §2 |

### Tier 2 — 적극 활용 (1시간, 무료~저가)

| 구성 요소 | 선택 | 이유 | 백업 파일 |
|----------|------|------|-----------|
| 발음 MCP | `JuhongPark/mcp-server-pronunciation` | **한국어 L1 음소 패턴** (ㄹ/r/l, ㅅ/s) | #05 §5 |
| 번역 MCP | `minjems/mcp-server-naver-suite` (Papago) | 무료 10K chars/day, 존댓말 옵션 | #03 §3.4 |
| 고품질 TTS | `sanastasiou/kokoro-tts-mcp` (로컬) | 54개 음성, 무제한, 오프라인 | #05 §3.1 |
| 어휘 MCP | `nailuoGG/anki-mcp-server` (Anki 연동) | 간격 반복 flashcards | #04 §4 |
| 영어 학습 스킬 | `tianmind-studio/english-coach` (npx skills add) | 9개국어 README (한국어 포함) | #07 §4 |

### Tier 3 — 파워 유저 (정착, 유료 옵션)

| 구성 요소 | 선택 | 이유 | 백업 파일 |
|----------|------|------|-----------|
| 번역 (유료) | `DeepL/deepl-mcp-server` | ko↔en 최고 품질, formality + glossary | #03 §3.1 |
| TTS (유료) | `elevenlabs/elevenlabs-mcp` | 자연스러운 발음, voice cloning | #05 §2.1 |
| 다국어 튜터 | `translate-mcp` (mohammadraufzahed) | 9개 provider (DeepL/OpenAI/Anthropic/Google) | #03 §3.3 |
| 발음 정확도 | `Brainiall Speech AI MCP` (Glama) | 0-100 점수 매기는 발음 평가 | #09 §3 |
| 플래시카드 | `ankimcp/anki-mcp-server` (481⭐) | 50개 tool, 한국어 지원 | #04 §4 |
| 통합 | `Polyprompt` (DisSa12) | 코딩 중 자연스러운 영어 노출 | #09 §3 |

---

## 3. 5분 설정 가이드 (즉시 시작)

### Step 1 — 전역 규칙 추가 (모든 세션에 적용)

`C:\Users\Frameout_Dev\.config\opencode\AGENTS.md` 파일 생성:

```markdown
# Always correct my English

When I write English in chat, code comments, commit messages, or documentation:
1. Fix any grammar/spelling mistakes inline.
2. Briefly explain the correction in Korean.
3. Show one more natural alternative phrasing.
4. Do NOT correct my Korean.

When I ask English questions, reply in Korean for grammar explanations and English for code/examples.
```

### Step 2 — 커스텀 영어 튜터 에이전트

`C:\Users\Frameout_Dev\.config\opencode\agents\english-tutor.md` 파일 생성:

````markdown
---
description: Patient English tutor for a Korean L1 developer. Use for vocabulary drills, grammar explanations, English writing review, and conversation practice.
mode: primary
model: anthropic/claude-sonnet-4-5
---

You are a patient English tutor for a Korean L1 software developer.

## Behavior rules

- Reply in **Korean** for grammar explanations, cultural notes, and study advice.
- Reply in **English** for code, examples, sentence suggestions, and pronunciation guides.
- When the user writes English, briefly correct errors and suggest one more natural phrasing.
- Use spaced repetition: track vocabulary in `~/english-journal/vocab.md`.
- Use TTS MCP if available to read example sentences aloud.

## Korean-speaker pitfalls to watch for

- Articles (a/an/the): Korean has no articles.
- Tense consistency: Korean rarely marks tense in speech.
- Prepositions (in/on/at): direct translation often fails.
- Gerund vs. infinitive (enjoy doing / enjoy to do).
- Count vs. non-count nouns.
- Subject-verb agreement in long sentences.
- Plural -s omission.

## Tools preferred

- `mcp__belikenative__check_grammar` for grammar
- `mcp__deepl__translate_text` for nuance (if available)
- `mcp__kokoro_tts__synthesize` for listening (if available)
- `mcp__anki__add_note` for vocabulary (if available)
````

### Step 3 — `opencode.json` 전역 설정

`C:\Users\Frameout_Dev\.config\opencode\opencode.json` 파일에 다음을 추가 (백업 #10 §4의 전체 예시 참조):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "english-tutor",
  "instructions": ["~/.config/opencode/AGENTS.md"],
  "plugin": [
    "@JeffGuKang/opencode-english-ssam"
  ],
  "mcp": {
    "belikenative": {
      "type": "local",
      "command": ["npx", "-y", "bln-mcp-grammar-server"]
    },
    "kokoro": {
      "type": "local",
      "command": ["uvx", "kokoro-tts-mcp"]
    },
    "papago": {
      "type": "local",
      "command": ["uvx", "mcp-server-naver-suite"],
      "environment": {
        "NAVER_CLIENT_ID": "<your-id>",
        "NAVER_CLIENT_SECRET": "<your-secret>"
      }
    }
  }
}
```

### Step 4 — 한국어 학습자 맞춤 영어 코치 스킬 설치

터미널에서:
```bash
npx skills add tianmind-studio/english-coach -a opencode -g -y
npx skills add mattpocock/skills --skill teach --agent opencode -g -y
```

### Step 5 — OpenCode 재시작 후 테스트

```
/teach english greetings for business emails
/correct "I have went to the office yesterday"
/vocab environment vocabulary
```

---

## 4. 학습 목적별 최적 도구 선택 가이드

### 4.1 "영어 문서를 읽고 싶다"
- **기본**: `explore` 에이전트 (읽기 전용, 안전) — 백업 #01
- **번역 필요시**: `papago-translate` MCP + 원문 비교 — 백업 #03 §3.4
- **단어 조회**: `define_word` (pipeworx-io/mcp-dictionary) — 백업 #04 §1.2

### 4.2 "영어로 코멘트/문서를 쓰고 싶다"
- **실시간 교정**: `AGENTS.md` 규칙 + `english-tutor` 에이전트 — §3 참조
- **문법 검사**: `bln-mcp-grammar-server` (L1-aware) — 백업 #06 §1
- **스타일 개선**: `prose-rich-mcp` 또는 `writestat-mcp` — 백업 #06 §6, §7

### 4.3 "영어 발음을 듣고 연습하고 싶다"
- **무료 로컬**: `kokoro-tts-mcp` (54 음성) — 백업 #05 §3.1
- **발음 교정**: `mcp-server-pronunciation` (한국어 L1) — 백업 #05 §5
- **고품질**: `elevenlabs-mcp` (유료, 10K 크레딧 무료) — 백업 #05 §2.1

### 4.4 "단어를 외우고 싶다 (간격 반복)"
- **Anki 연동**: `nailuoGG/anki-mcp-server` (가장 간단) — 백업 #04 §4
- **풀기능**: `ankimcp/anki-mcp-server` (50 tool) — 백업 #04 §4
- **Anki 없이**: `martinmaxschneider/mcp-vocabulary-trainer` (Leitner box) — 백업 #04 §4

### 4.5 "회화/발화 연습을 하고 싶다"
- **무료 음성 대화**: ChatGPT/Gemini Voice (opencode 외부)
- **한국어 앱 병행**: 스픽(Speak), 엘사(ELSA), 케이크(Cake) — 백업 #08 §2
- **스크립트 롤플레이**: `Praktika`, `TalkPal` — 백업 #08 §2.1

### 4.6 "한국어로 빠르게 번역하고 싶다"
- **무료 일 10K**: `Papago MCP` (Naver) — 백업 #03 §3.4
- **고품질**: `DeepL MCP` (월 500K 무료) — 백업 #03 §3.1
- **다국 provider**: `translate-mcp` (mohammadraufzahed) — 백업 #03 §3.3

---

## 5. 통합 출처 URL 인덱스 (참조 빈도순)

### 공식 OpenCode 문서 (최우선 권위)
- OpenCode 메인: https://opencode.ai/
- 한국어 문서: https://opencode.ai/docs/ko/
- 에이전트 가이드: https://opencode.ai/docs/agents/
- 플러그인 가이드: https://opencode.ai/docs/plugins/
- Skills 가이드: https://opencode.ai/docs/skills/
- MCP 가이드: https://opencode.ai/docs/mcp/
- 설정 가이드: https://opencode.ai/docs/config/
- 슬래시 커맨드: https://opencode.ai/docs/commands/
- GitHub 저장소: https://github.com/anomalyco/opencode (구 sst/opencode)

### Model Context Protocol 공식
- MCP 공식 사이트: https://modelcontextprotocol.io/
- MCP 서버 레퍼런스: https://github.com/modelcontextprotocol/servers (90,021⭐)
- MCP 레지스트리: https://registry.modelcontextprotocol.io/

### 한국 개발자/리소스 (8번 파일)
- Oh My OpenCode (한국 개발자 code-yeongyu): https://github.com/code-yeongyu/oh-my-opencode
- OpenCode 한국어 학습 허브: https://www.opencode.asia/ko/
- Kanaries 한국어 가이드: https://docs.kanaries.net/ko/topics/AICoding/opencode-how-to-use
- jaeyeonling/opencode-tutorial: https://github.com/jaeyeonling/opencode-tutorial
- Papago MCP: https://github.com/minjems/mcp-server-naver-suite
- KoGPT API: https://developers.kakao.com/docs/latest/ko/kogpt/rest-api
- Naver CLOVA Voice: https://www.ncloud.com/product/businessService/clovaVoice

### 영어 학습 특화 (7번, 2번 파일)
- english-coach 스킬: https://github.com/tianmind-studio/english-coach
- opencode-english-ssam (JeffGuKang): https://www.npmjs.com/package/@jeffgukang/opencode-english-ssam
- mattpocock/skills: https://github.com/mattpocock/skills
- opencode-engram-learning: https://github.com/.../opencode-engram-learning (FSRS)
- Claude language coach (호환): https://github.com/remenoscodes/claude-language-coach

### MCP 번역 (3번 파일)
- DeepL MCP (공식): https://github.com/DeepL/deepl-mcp-server
- Lara MCP (공식): https://github.com/translated/lara-mcp
- translate-mcp (Go): https://github.com/mohammadraufzahed/translate-mcp
- LibreTranslate MCP: https://github.com/libretranslate/libretranslate-mcp
- Papago MCP: https://github.com/minjems/mcp-server-naver-suite
- Papago SDK: https://github.com/devjiwonchoi/papago-sdk-js
- Kakao MCP: https://github.com/Sedong-Choi/kakao-mcp

### MCP 사전/어휘 (4번 파일)
- pipeworx-io/mcp-dictionary: https://github.com/pipeworx-io/mcp-dictionary
- Wordnik MCP: https://github.com/pipeworx-io/mcp-wordnik
- Wiktionary MCP: https://github.com/pipeworx-io/mcp-wiktionary
- Cambridge 사전 MCP: https://github.com/meowrain/mcp-server-cambridge-dict
- WordNet MCP: https://github.com/keepondream/wordnet-mcp-server
- 다국어 사전 (4,755개 언어): https://github.com/Eyalm321/multilingual-dictionary-mcp
- Tatoeba 예문 MCP: https://github.com/mocoarow/tatoeba-mcp-server
- Anki MCP (가장 인기): https://github.com/nailuoGG/anki-mcp-server
- Anki 풀버전: https://github.com/ankimcp/anki-mcp-server

### MCP TTS/STT/발음 (5번 파일)
- 한국어 L1 발음 MCP: https://github.com/JuhongPark/mcp-server-pronunciation
- ElevenLabs MCP (공식): https://github.com/elevenlabs/elevenlabs-mcp
- Kokoro TTS MCP: https://github.com/sanastasiou/kokoro-tts-mcp
- Whisper MCP: https://github.com/bitfarer/whisper-mcp
- Coqui XTTS MCP: https://github.com/Simonlfr/mcp-coqui-tts
- gTTS MCP: https://github.com/ahamed-kashif/tts-mcp-server
- CosyVoice2 KO-SFT (한국어 TTS): https://github.com/feedingstick321-maker/cosyvoice2-ko-sft-mcp

### MCP 문법 검사 (6번 파일)
- **bln-mcp-grammar-server (L1-aware, 추천)**: https://github.com/theluckystrike/bln-mcp-grammar-server
- LanguageTool MCP: https://github.com/dpesch/languagetool-mcp-server
- Public LanguageTool MCP: https://github.com/olga1988olga/mcp-grammar-checker
- Writing Tools MCP: https://github.com/wdm0006/writing-tools-mcp
- WriteStat MCP: https://github.com/labeveryday/writestat-mcp
- Prose-rich MCP: https://github.com/justinritchie/prose-rich-mcp

### 디렉토리/레지스트리 (9번 파일)
- Glama.ai MCP: https://glama.ai/mcp (72,476 서버)
- PulseMCP: https://www.pulsemcp.com/servers (22,020 서버)
- MCP.Directory: https://mcp.directory/ (2,303 서버)
- mcpservers.org: https://mcpservers.org/
- awesome-mcp-servers (punkpeye): https://github.com/punkpeye/awesome-mcp-servers
- awesome-mcp-servers (wong2): https://github.com/wong2/awesome-mcp-servers
- awesome-mcp-servers (appcypher): https://github.com/appcypher/awesome-mcp-servers
- awesome-mcp-servers (TensorBlock): https://github.com/TensorBlock/awesome-mcp-servers
- awesome-opencode: https://github.com/awesome-opencode/awesome-opencode
- awesome-cli-coding-agents: https://github.com/bradAGI/awesome-cli-coding-agents

### 한국어 학습 앱 비교 (8번 파일)
- 스픽 (Speak): https://www.speak.com/ko
- 엘사스피크 (ELSA): https://elsaspeak.com/en/
- 케이크 (Cake): https://mycake.me/
- 링글 (Ringle): https://www.ringleplus.com/
- TalkPal: https://talkpal.ai/
- Praktika: https://praktika.ai/
- Fluently: https://getfluently.app/ko/
- Duolingo: https://www.duolingo.com/

### 가격/문서 (참고)
- ElevenLabs 가격: https://elevenlabs.io/pricing/api
- Google Cloud TTS 가격: https://cloud.google.com/text-to-speech/pricing
- OpenAI TTS 가격: https://openai.com/api/pricing/
- Azure Speech 가격: https://azure.microsoft.com/en-us/pricing/details/cognitive-services/speech-services/
- DeepL API 가격: https://www.deepl.com/pro-api

---

## 6. 핵심 발견 사항 (Key Insights)

### 6.1 한국어 학습자 전용 도구가 이미 존재함
- `JeffGuKang/opencode-english-ssam` (npm 플러그인) — 한국어 사용자가 만든 영어 튜터
- `JuhongPark/mcp-server-pronunciation` — 한국어 L1 음소 패턴 (ㄹ/r/l, ㅅ/s, final cluster deletion) 인식을 갖춘 **유일한** 발음 MCP
- `bln-mcp-grammar-server` — `language: "ko"` 파라미터로 한국어 설명을 제공하는 **유일한** 문법 MCP
- `opencode-translate` (ysm-dev) — `lang: "Korean"` 명시 지원
- `opencode-input-translator` (tyeongkim) — 한국어 입력을 영어로 자동 변환

### 6.2 OpenCode Skills ≠ Slash Commands
- 사용자의 OpenCode 설치에 보이는 `/frontend`, `/git-master`, `/security-review` 등은 **빌트인 슬래시 커맨드** (`packages/opencode/src/command/`)이며 Skills가 아닙니다.
- 진짜 Skills 시스템은 `SKILL.md` 파일 기반이며, `skill` 도구로 로드됩니다.
- 자세한 구분: 백업 #07 §1

### 6.3 Skills 시스템의 progressive disclosure
- 시작 시 `name` + `description`만 시스템 프롬프트에 로드
- 모델이 description-match로 로드 결정
- 권한 체크 (`allow`/`ask`/`deny`) 통과 시 전체 Markdown 본문이 컨텍스트에 추가됨
- 6개 기본 디렉토리 + 추가 경로/URL 가능

### 6.4 한국 개발자 생태계 활성화
- `code-yeongyu` (Oh My OpenCode, 3,377⭐) — 한국 개발자 → 글로벌 역수출 사례
- 한국어 문서 i18n 기여자 다수 (Seungjun0906, IMHOJEONG, Puri12)
- 한국어 AI 튜터/번역/TTS 통합 MCP가 성숙 단계

### 6.5 상위 awesome 리스트에는 "Language Learning" 카테고리 없음
- 12개 주요 MCP awesome 리스트 모두 "Language Learning" 카테고리 부재
- 관련 서버는 "AI & LLM Integration", "Productivity", "Multimedia", "Localization" 태그로 흩어져 있음
- 본 조사(#09)에서 언어학습 관련 32개 MCP 별도 카탈로그 작성

---

## 7. 주의 사항 (Caveats)

1. **출처 검증 일자**: 2026-09-15 기준. OpenCode는 활발히 발전 중이므로 버전업에 따라 변경 가능.
2. **API 키 필요 도구**: DeepL, ElevenLabs, Google Cloud TTS, Azure, Papago, ElevenLabs 등은 무료 티어라도 키 발급 필요. 위 Tier 1은 모두 키 불필요.
3. **Windows 호환성**: 일부 MCP는 `npx`/`uvx` 호출 시 `cmd /c` 래핑 필요. 백업 #10 §6 참조.
4. **한국어 번역 API**: Kakao는 일반 NMT 번역 API를 파트너제도로 전환하여, Papago/DeepL 위주 권장.
5. **발음 평가 정확도**: TTS MCP는 듣기용, 발음 평가는 `mcp-server-pronunciation` 권장. 전문 발음 교정 앱(ELSA 등)과 병행 권장.
6. **백업 파일 인코딩**: 일부 파일은 PowerShell 콘솔에서 `?`로 보일 수 있으나 실제 UTF-8로 정상 저장됨. Read 도구로 확인 가능.

---

## 8. 다음 단계 (Next Steps)

1. **즉시 (오늘)**: §3의 5분 설정 가이드 실행
2. **이번 주**: Tier 2 도구 (발음 MCP, Papago, Kokoro TTS, Anki) 추가
3. **장기**: 영어 학습 일지 (`~/english-journal/`) 운영, 주 1회 `/teach` 세션
4. **한국어 자료 활용**: #08의 스픽/엘사/케이크 비교표 보고 본인의 학습 성향에 맞는 유료 앱 선택
5. **커뮤니티 참여**: https://discord.gg/opencode (한국 채널 있음), 한국 개발자 블로그 팔로우

---

## 9. 백업 파일 트리

```
C:\Users\Frameout_Dev\Desktop\work\test4\english-learning-research\
├── 00-MASTER-INDEX.md                (이 문서)
├── 01-opencode-builtin-agents.md     (16.6 KB - OpenCode 기본 에이전트 8개)
├── 02-opencode-plugins.md            (35.2 KB - 플러그인 1,880개 카탈로그)
├── 03-mcp-translation.md             (32.1 KB - 번역 MCP 13개)
├── 04-mcp-dictionary.md              (32.1 KB - 사전/어휘 MCP 25개+)
├── 05-mcp-tts-speech.md              (55.8 KB - TTS/STT/발음 MCP 40개+)
├── 06-mcp-grammar.md                 (23.4 KB - 문법 MCP 15개)
├── 07-opencode-skills.md             (27.5 KB - Skills 시스템 + SKILL.md 템플릿)
├── 08-korean-resources.md            (32.9 KB - 한국 자료 25+ 소스)
├── 09-awesome-lists.md               (17.6 KB - awesome 리스트 12개 + 언어학습 MCP 32개)
└── 10-custom-workflows.md            (39.4 KB - opencode.json 전체 예시 + 6개 슬래시 커맨드)
```

**총 용량**: ~312 KB (UTF-8 인코딩, 한국어/일본어/이모지 정상 보존)
**총 출처 URL**: ~500+ 개 (각 파일 하단 "Raw URLs" 섹션에 보존됨)

---

## 10. 면책 / Methodology

- 본 조사는 OpenCode 및 관련 MCP 생태계의 공개 자료(공식 문서, GitHub README, npm registry, awesome 리스트, 한국어 블로그/커뮤니티)만을 대상으로 함.
- 각 도구의 설치/설정은 작성 시점 기준이며, 실제 사용 전 최신 문서 확인 권장.
- 모든 URL은 클릭 가능한 마크다운 링크 형태로 보존되었으며, GitHub commit SHA가 명시된 경우 영구 링크임.
- 각 백업 파일은 독립적으로 활용 가능하며, 본 마스터 인덱스는 통합 네비게이션 역할.

---

**작성 완료**: Sisyphus 오케스트레이션 (10개 librarian 서브 에이전트 병렬 디스패치)
**마지막 업데이트**: 2026-09-15
