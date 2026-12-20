# opencode-english-learning

한국 개발자가 OpenCode(AI 코딩 에이전트 CLI)를 활용해 영어를 학습하기 위한 생태계 조사 문서 모음입니다.

Last updated: 2026-12-20

## 주요 내용

`english-learning-research/` 아래에 11개 Markdown 문서(00 인덱스 + 01~10 주제별 문서)가 있으며, 각 문서는 공식 문서·GitHub README·awesome 리스트 등을 조사해 출처 URL과 함께 정리되어 있습니다.

- **기본 에이전트** (`01-opencode-builtin-agents.md`): OpenCode 기본 제공 에이전트 8개(`build`, `plan`, `general`, `explore`, `scout`, `compaction`, `title`, `summary`)와 역할
- **플러그인** (`02-opencode-plugins.md`): 플러그인 시스템, 알려진 플러그인, 언어 학습 플러그인(`@JeffGuKang/opencode-english-ssam` 등), 커스텀 개발
- **번역 MCP** (`03-mcp-translation.md`): DeepL, Papago, Lara, LibreTranslate 등 한국어↔영어 번역 MCP 13개
- **사전/어휘 MCP** (`04-mcp-dictionary.md`): 사전 API, 동의어/어원, Anki·간격 반복(SRS) 연동
- **TTS/STT/발음 MCP** (`05-mcp-tts-speech.md`): 클라우드·로컬 TTS, Whisper STT, 한국어 L1 발음 교정 MCP
- **문법 검사 MCP** (`06-mcp-grammar.md`): 문법·교정 MCP 15개와 한국어 L1 친화 도구(`bln-mcp-grammar-server` 등)
- **Skills** (`07-opencode-skills.md`): OpenCode Skills 시스템 설명과 한국어 학습용 `SKILL.md` 템플릿
- **한국어 자료** (`08-korean-resources.md`): 한국어 튜토리얼, 한국 개발자 플러그인/리소스, 국내외 영어 학습 앱 비교
- **Awesome 리스트** (`09-awesome-lists.md`): MCP/OpenCode 관련 awesome 리스트와 언어 학습 MCP 카탈로그
- **커스텀 워크플로** (`10-custom-workflows.md`): `opencode.json` 설정 예시, 슬래시 커맨드, 커스텀 에이전트 예시

## 사용법

이 저장소는 실행 코드가 아니라 조사 문서 모음입니다. 별도의 설치나 빌드는 필요 없으며, 아래 순서로 읽으면 됩니다.

1. [`english-learning-research/00-MASTER-INDEX.md`](english-learning-research/00-MASTER-INDEX.md) — 한 줄 요약(TL;DR), 3-Tier 추천 스택, 5분 설정 가이드, 목적별 도구 선택, 통합 출처 URL 인덱스, 주의사항
2. 관심 주제에 해당하는 `01`~`10` 문서를 선택해 읽고, 문서에 안내된 외부 도구는 각 도구의 공식 문서를 따라 설정

문서에 포함된 설정 예시(예: `opencode.json`, `AGENTS.md`, 커스텀 에이전트 정의, `npx skills add ...` 명령)는 조사 시점 기준의 예시이므로 실제 적용 전 최신 공식 문서를 확인하세요.

## 저장소 구조

```text
.
├── .gitignore
└── english-learning-research/
    ├── 00-MASTER-INDEX.md
    ├── 01-opencode-builtin-agents.md
    ├── 02-opencode-plugins.md
    ├── 03-mcp-translation.md
    ├── 04-mcp-dictionary.md
    ├── 05-mcp-tts-speech.md
    ├── 06-mcp-grammar.md
    ├── 07-opencode-skills.md
    ├── 08-korean-resources.md
    ├── 09-awesome-lists.md
    └── 10-custom-workflows.md
```

## 요구사항 및 주의사항

- 이 저장소에는 실행 코드, 빌드 시스템, 패키지 매니페스트가 없습니다. 문서 열람만으로 사용할 수 있습니다.
- 문서의 조사 시점은 2026-09-15입니다. OpenCode와 MCP 생태계는 변경될 수 있으므로 실제 도구 설치·설정 전에 최신 문서를 확인해야 합니다.
- 문서에서 소개하는 외부 플러그인·MCP·스킬의 설치는 이 저장소가 아니라 각 도구의 공식 문서를 따릅니다. 일부 도구는 무료 티어라도 API 키가 필요합니다.
- 일부 MCP는 Windows에서 `npx`/`uvx` 호출 시 `cmd /c` 래핑이 필요할 수 있습니다(`00-MASTER-INDEX.md` §7 참조).
- 일부 문서는 PowerShell 콘솔에서 특정 문자가 `?`로 보일 수 있으나 파일 자체는 UTF-8로 저장되어 있습니다.
