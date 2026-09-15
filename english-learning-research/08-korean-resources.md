# 한국어 오픈코드 리소스 및 영어 학습 도구 조사 보고서

> 본 문서는 한국어 사용자가 OpenCode(AI 코딩 에이전트 CLI)를 활용하여 영어를 학습하는 데 유용한 한국어 자료, 한국 개발자 커뮤니티, 한국어 AI 영어 학습 도구, 한국어 번역 API 및 TTS 서비스를 정리한 보고서입니다. (조사 시점: 2026년 9월)

---

## 1. Korean Opencode Tutorials (한국어 오픈코드 튜토리얼)

### 1.1 공식 한국어 문서

| 자료 | URL | 설명 |
|------|-----|------|
| OpenCode 공식 한국어 문서 (메인) | https://opencode.ai/docs/ko/ | OpenCode 프로젝트의 공식 한국어 문서. 설치, 초기화, 사용법, 커스터마이징을 한국어로 제공 |
| OpenCode 공식 한국어 문서 (dev 미러) | https://dev.opencode.ai/docs/ko/ | 위 문서의 개발 미러 |
| OpenCode 공식 한국어 CLI 문서 | https://dev.opencode.ai/docs/ko/cli/ | CLI 명령어, 플래그, 환경변수 한국어 번역 |
| OpenCode 시작하기 (한국어) | https://open-code.ai/ko/docs | 30초 만에 설치하는 한국어 가이드 |
| GitHub README.ko.md | https://github.com/anomalyco/opencode/blob/dev/README.ko.md | 프로젝트 루트의 공식 한국어 README (영어, 일본어, 중국어 등 22개 언어 중 하나로 한국어 포함) |

**주요 내용 (출처: 공식 한국어 문서):**
- 설치 스크립트: `curl -fsSL https://opencode.ai/install | bash`
- Windows 설치: `npm i -g opencode-ai@latest` (WSL 강력 권장)
- 핵심 개념: `plan` 모드(Tab 키로 전환, 읽기 전용 분석) ↔ `build` 모드(기본, 파일 수정 가능)
- `/init` 명령으로 프로젝트 `AGENTS.md` 자동 생성
- `/undo`, `/redo` 명령으로 변경 취소/재실행
- `/connect` 명령으로 LLM 프로바이더 연결

### 1.2 한국어 종합 가이드 / 비교 리뷰

| 자료 | URL | 저자 | 핵심 내용 |
|------|-----|------|-----------|
| **Kanaries - OpenCode 사용법 가이드** | https://docs.kanaries.net/ko/topics/AICoding/opencode-how-to-use | Kanaries | 2026년 3월 게재. OpenCode 단독 vs Oh My OpenCode 비교, 실전 팁 7가지, "먼저 OpenCode 단독으로 안정화한 후 Oh My OpenCode를 붙이라"는 단계별 접근 권장 |
| **NxCode - OpenCode 튜토리얼 2026** | https://www.nxcode.io/ko/resources/news/opencode-tutorial-2026 | NxCode | 2026년 1월 업데이트. Anthropic 차단 이후 OpenCode 설치·설정·구성 완벽 가이드, Plan/Build 모드, AGENTS.md, GitHub 연동 |
| **OpenCode Asia (한국어 학습 허브)** | https://www.opencode.asia/ko/ | 한국어 전용 | 4단계 학습 경로 (5분부터 팀 배포까지), 12개 레시피 (Playwright 자동화, 슬라이드 생성 등) |
| OpenCode 학습 경로 | https://www.opencode.asia/ko/learning-path/ | OpenCode Asia | 깊이순 정렬된 한국어 학습 콘텐츠 모음 |

### 1.3 한국 개발자 Tistory 블로그 후기

| 자료 | URL | 저자 | 핵심 내용 |
|------|-----|------|-----------|
| **cell-devlog - OpenCode 완전 가이드** | https://cell-devlog.tistory.com/160 | cell-devlog | Claude Code 대신 쓸 수 있는 오픈소스 터미널 에이전트로 소개. BYOK, Plan/Build 모드, 멀티 에이전트, LSP, MCP, Ollama 로컬 실행, OpenCode Zen까지 실전 8가지 시나리오 |
| **cell-devlog - OpenCode 실전 가이드 (Claude Code 대체 가능성)** | https://cell-devlog.tistory.com/455 | cell-devlog | 2026년 6월 게재. 2026.01.09 Anthropic OAuth 차단 사건, 비용 비교표 (Claude Code $200 vs OpenCode+DeepSeek 월 $3~8), 라이선스/속도/LSP/멀티세션 비교표 |
| **wins007 - OpenCode 사용 후기 (npm 설치)** | https://wins007.tistory.com/116 | wins007 | npm 설치 방법, 장점(터미널 네이티브, 멀티 프로바이더, 세션 공유, 프라이버시)과 단점 3가지 정리 |
| **wins007 - OpenCode 리뷰 (개발자들이 핫한 이유)** | https://wins007.tistory.com/120 | wins007 | "모델 종속 없음", "터미널 기반 TUI", "GitHub 워크플로우 연동", "Oh My OpenCode 같은 플러그인 생태계" |
| **wins007 - OpenCode 워크플로우 (리팩토링·디버깅·PR 리뷰)** | https://wins007.tistory.com/121 | wins007 | 리팩토링·디버깅·PR 리뷰 3가지 추천 워크플로우, GitHub Actions `/opencode` `/oc` 멘션 연동 |
| **wewegh - OpenCode로 간단한 웹 게임 개발 후기** | https://wewegh.tistory.com/153 | weweGH | Plan 모드 → Build 모드 흐름, OpenCode Zen 모델, Vercel 배포 실전 사례 ([반응속도 테스트 게임](https://reaction-game-omega.vercel.app/)) |
| **successwiki - OpenCode 리뷰** | https://successwiki.io/newsletter/opencode-review | 성공지식백과 | WSL 환경 실전 리뷰. 장점 9가지, 단점 6가지, Claude Code 비교, Zen($20) vs Go($10/월) 요금제 |
| **moony01 - Cursor 구독 끊으세요 (OpenCode가 더 강력)** | https://moony01.com/ai/2026/03/21/opencode-free-cursor-killer.html | Moony01 Studio | Cursor vs OpenCode 직접 비교. JWT 미들웨어 작업 결과, 멀티 에이전트 비교, 프라이버시, 추천/비추천 대상 |

### 1.4 Velog / GeekNews / GitHub Discussions

| 자료 | URL | 저자 | 핵심 내용 |
|------|-----|------|-----------|
| **Velog - OpenCode 도입 후기 (ulw 실험)** | https://velog.io/@evan_kang/OpenCode-%EB%8F%84%EC%9E%85-%ED%9B%84%EA%B8%B0-%EC%84%A4%EC%B9%98%EB%B6%80%ED%84%B0-ulw-%EC%8B%A4%ED%97%98%EA%B9%8C%EC%A7%80 | @evan_kang | 4일 사용 후기. z.ai GLM-4.7 + Google OAuth Gemini 3 Flash 연결, oh-my-opencode 설치 (Sisy/Oracle/Librarian/Frontend 에이전트), ulw 모드로 서버 모니터링 대시보드 27분 55초 구현 |
| **GPTers - Opencode 사용후기 및 사용방법 정리** | https://www.gpters.org/dev/post/summary-opencode-usage-reviews-w25e8CqBmoVnv7K | GPTers | 1주일 사용 후기. "Claude Code 잔버그(스크롤 깜빡임)로 피로감이 컸는데, 드디어 오래 정착할 수 있겠다 싶은 도구". Oh my opencode 만족도 높음 |
| **GeekNews - OpenCode의 성가시고 불안한 문제들** | https://news.hada.io/topic?id=31641 | Hacker News | 로컬 Qwen3.6-27B로 시험. AGENTS.md 재로딩, 캐시 무효화(10분 응답), 컨텍스트 유실, Bash AST 권한 필터 우회 가능성 등 비판적 분석. 댓글로 제작진이 V2 개선 사례 공유 |
| **jaeyeonling/opencode-tutorial** | https://github.com/jaeyeonling/opencode-tutorial | jaeyeonling | 한국 개발자가 만든 GitHub 학습 프로젝트. 3단계(개념 이해 → 기본 도구 → 커스터마이징), 01-introduction.md, 02-capabilities.md, 슬래시 명령어/스킬/MCP 서버 예제 포함 |

### 1.5 한국어 YouTube 튜토리얼

| 자료 | URL | 채널명 | 핵심 내용 |
|------|-----|--------|-----------|
| **깃허브 1위 OpenCode와 한국산 OMO** | https://www.youtube.com/watch?v=r-BuvI2HucM | 바이브빌더 | 2026년 5월 업로드 (7:20, 조회수 5.7K). 한국 개발자 code-yeongyu가 만든 Oh My OpenCode(OMC), 8시간 작업을 60분에 끝낸 사례, 한국 커뮤니티가 열광하는 3가지 이유(한국어 문서, 한국 개발자 → 글로벌 역수출) |
| Dave Ying - OpenCode Tutorial for Beginners | https://www.youtube.com/watch?v=3POcXtKkMtw | Dave Ying | 영어 자막(yt:cc=on) 있는 입문 튜토리얼. 설치, TUI, VS Code, Desktop 앱 4가지 진입 방법 |
| Dave Ying - OpenCode Full Course | https://www.youtube.com/watch?v=Pg_3OfAs4N8 | Dave Ying | 본격 풀코스 (OpenCode 스킬 추가 방법 포함) |

---

## 2. Korean AI Language Learning Tools (한국어 AI 영어 학습 도구)

### 2.1 유료 AI 영어 회화 앱 (한국 시장에서 인기)

| 앱 | URL | 핵심 강점 | 가격 (2026년 기준) | 추천 대상 |
|----|-----|----------|------------------|----------|
| **스픽 (Speak)** | https://www.speak.com/ko | OpenAI 기반 실시간 프리토킹, Learn→Practice→Apply 3단계, 20분 학습 시 약 100문장 발화, 여행/비즈니스 롤플레이 | 체험만 무료 / 연 12만 원대 / 평생 45만 원 | 체계적 회화 훈련이 필요 중급자, 한국어 강의 |
| **엘사스피크 (ELSA Speak)** | https://elsaspeak.com/en/ | 400+ 음성 특징 분석, 한국인 취약 발음(R/L, P/F) 정밀 교정, 음소 단위 피드백, Speech Analyzer | 무료+Pro 월 11달러대~ / 연 7.9만 원~ | 발음 교정 우선, 오픽/토스 시험 준비 |
| **케이크 (Cake)** | https://mycake.me/ | 유튜브/미드/드라마 영상 기반 표현 학습, 숏폼 반복, 무료 콘텐츠 풍부, 패밀리 플랜(최대 6명) | 연 8.5만 원 / 패밀리 13.9만 원 | 영상으로 자연스럽게 노출, 표현 학습 |
| **톡팔 (TalkPal)** | https://talkpal.ai/ | ChatGPT 기반 상황별 실전 대화 시뮬레이션, 다국어 지원 | 체험 후 구독 | 다양한 상황 연습, 직장인/유학준비생 |
| **Praktika** | https://praktika.ai/ | 애니메이션 AI 아바타 롤플레이, 미국식·영국식 억양 선택 | 무료+유료 | 말이 안 나오는 완전 초보 |

### 2.2 무료 / 저비용 옵션

| 도구 | URL | 특징 |
|------|-----|------|
| **ChatGPT 음성 (Advanced Voice Mode)** | https://chatgpt.com/ | 무료 음성 대화, 페르소나 부여 자유, 역할극 만능 |
| **Gemini 음성** | https://gemini.google.com/ | 실시간 자연스러운 대화, 무료 범위 내 사용 가능 |
| **듀오링고 / Duolingo Max** | https://www.duolingo.com/ | 무료 어휘 습관 형성, Max 티어에 AI 대화 기능 |
| **Fluently** | https://getfluently.app/ | 회의/면접/발표 업무 영어 특화, 4분 스피킹 진단 무료 |

### 2.3 한국 개발자/블로거들의 비교 리뷰

| 자료 | URL | 핵심 비교 |
|------|-----|---------|
| **HowToAI - AI 영어회화 앱 5종 비교 2026** | https://www.how-toai.com/blog/ai-english-conversation-apps-comparison-2026 | 스픽/엘사/톡팔/ChatGPT/제미나이 비교표. "발음=엘사, 프리토킹=스픽, 무료=ChatGPT/Gemini" 자가진단 |
| **mamusefilm - 2026 AI 영어회화 앱 TOP 3** | https://mamusefilm.tistory.com/84 | 스픽 vs 엘사 vs ChatGPT 음성. 가격대별 가성비 조합 추천 |
| **riverbend - Cake vs Speak 비교** | https://riverbend.tistory.com/2 | 직접 1주일 무료 체험 비교. 스픽(스피킹 강조, 학원 느낌) vs 케이크(영상 다양, 리스닝 강화) |
| **onlineklass - 스픽과 케이크 비교** | https://onlineklass.com/%ec%8a%a4%ed%94%bd%ea%b3%bc-%ec%bc%80%ec%9d%b4%ed%81%ac-%ec%95%b1-%eb%b9%84%ea%b5%90-%ec%82%ac%ec%9a%a9-%ed%9b%84%ea%b8%b0/ | 78% 발음 개선 통계, 사용자 만족도 4.7/5 vs 4.5/5 |
| **kyun0218 - AI 영어회화 2.0 완전 가이드** | https://kyun0218.tistory.com/386 | 스픽/엘사/케이크/링글/ChatGPT 비교표 + 하루 10분 쪼개기 시스템 |
| **foxyoon36 - ChatGPT vs Elsa vs Speak** | https://foxyoon36.tistory.com/41 | 3종 조합 사용 추천 |
| **neolee7788 - AI 영어 회화 5종 비교** | https://neolee7788.tistory.com/158 | ELSA·Cake·Speak·Duolingo·TalkPal 비교 |
| **nomadlee - 스픽/말해보카/케이크 비교** | https://nomadlee.com/%ec%8a%a4%ed%94%bd-%eb%a7%90%ed%95%b4%eb%b3%b4%ec%99%80-%ec%bc%80%ec%9d%b4%ed%81%ac-%eb%b9%85%EA%B5%AC/ | 학습 방식(말하기/퀴즈/영상)별 최적 조합. 메인 1 + 보조 1 권장 |
| **getfluently - 2026 영어 학습 앱 비교** | https://getfluently.app/ko/blog/best-ai-apps-to-learn-english | Fluently/ELSA/스픽/Praktika/TalkPal/듀오링고/ChatGPT 상세 비교. "단일 우승자는 없다" |

---

## 3. Korean Translation APIs (한국어 번역 API)

### 3.1 네이버 파파고 (Naver Papago) — 한국어 ↔ 영어 NMT 번역

| API/SDK | URL | 설명 |
|---------|-----|------|
| **Naver Cloud Papago Translation 공식 문서** | https://api.ncloud-docs.com/docs/en/ai-naver-papagonmt | Text/Doc/Website/Language Detection/Glossary 5개 REST API, 29개 언어쌍, 5,000자/요청 |
| **Naver Developers 콘솔** | https://developers.naver.com/apps/ | Client ID/Secret 발급 |
| **mcp-server-naver-suite (Papago MCP 서버)** | https://github.com/minjems/mcp-server-naver-suite | ⭐ 모든 네이버 API (검색+Papago+지도)를 하나로 묶은 MCP 서버. `papago-translate`, `papago-detect-language` 13개 언어 지원. Claude Desktop/Cursor/Cline 등 즉시 연결 가능 |
| **content-research-mcp (Papago 통합 콘텐츠 리서치)** | https://github.com/wjddusrb03/content-research-mcp | ⭐ 네이버 데이터랩 트렌드 + 블로그/뉴스 + **Papago 번역** + Unsplash 이미지 통합 MCP. 콘텐츠 크리에이터 전용, `translate_text`, `research_topic` |
| **academic-research-mcp (Papago 학술 번역)** | https://github.com/wjddusrb03/academic-research-mcp | ⭐ arXiv + Semantic Scholar + CrossRef + Papago 학술 리서치 MCP. `translate_abstract`, BibTeX 생성, API 키 불필요(Papago만 선택) |
| **papago-sdk-js (Node.js SDK)** | https://github.com/devjiwonchoi/papago-sdk-js | Node.js 환경에서 Papago 번역·언어감지 사용 |
| **papago-proxy (API 키 없는 프록시)** | https://github.com/9oelM/papago-proxy | 키 없이 Papago 테스트 가능 (상용 목적 비추천, Vercel 무료 플랜 10초 제한) |
| **api-evangelist/papago (APIs.json 프로필)** | https://github.com/api-evangelist/papago | Papago REST API의 OpenAPI 명세 |

**Papago MCP 빠른 설정 예시 (출처: mcp-server-naver-suite README):**
```json
{
  "mcpServers": {
    "naver": {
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

### 3.2 카카오 KoGPT / 카카오 번역 API

| 자료 | URL | 설명 |
|------|-----|------|
| **카카오 KoGPT REST API 공지** | https://devtalk.kakao.com/t/kogpt-api-notice-kakao-brain-kogpt-api-is-released/125385 | 카카오브레인 KoGPT API 오픈 안내 (2022년 10월) |
| **카카오 KoGPT REST API 레퍼런스** | https://developers.kakao.com/docs/latest/ko/kogpt/rest-api | 다음 문장 만들기, 문장 분류, 뉴스 한 줄 요약, 질문 답변, 말투 바꾸기, 채팅 등 8개 엔드포인트 |
| **카카오 디벨로퍼스 시작하기** | https://developers.kakao.com/docs/ko/rest-api/getting-started | REST API 키 발급, 인증, IP 제한 설정 |
| **PyKakao 라이브러리 (Python)** | https://wooiljeong.github.io/python/pykakao-kogpt/ | `from PyKakao import KoGPT` 한 줄로 KoGPT 사용. 정우일 개발 |
| **asterisco - KoGPT API 사용법** | https://asterisco.tistory.com/792 | REST API 호출 코드 예제 (Python) |
| **redinfo - PHP KoGPT 사용** | https://www.redinfo.co.kr/post/view/183 | PHP CURL 기반 KoGPT 호출 예제 |
| **lucas-owner - 카카오 번역기 SpringBoot 연동** | https://lucas-owner.tistory.com/54 | Spring Boot RestTemplate으로 `https://dapi.kakao.com/v2/translation/translate` 호출 |
| **카카오브레인 KoGPT 공개 (회사 공지)** | https://www.kakaocorp.com/page/detail/9600 | 60억 매개변수, 2000억 토큰 한국어 데이터로 학습한 GPT-3 기반 모델 |
| **kakaobrain/kogpt GitHub** | https://github.com/kakaobrain/kogpt | KoGPT 오픈소스 저장소 |

**KoGPT API Python 호출 예제 (출처: asterisco.tistory.com/792):**
```python
def kogpt_api(prompt, max_tokens=32, temperature=1.0, top_p=1.0, n=1):
    r = requests.post(
        'https://api.kakaobrain.com/v1/inference/kogpt/generation',
        json={'prompt': prompt, 'max_tokens': max_tokens,
              'temperature': temperature, 'top_p': top_p, 'n': n},
        headers={'Authorization': f'KakaoAK {REST_API_KEY}',
                 'Content-Type': 'application/json'}
    )
    return json.loads(r.content)
```

### 3.3 Naver Papago vs Kakao 번역 비교 (참고)

| 항목 | Naver Papago | Kakao Translate |
|------|--------------|-----------------|
| 종류 | NMT (Neural Machine Translation) | 통계/신경망 혼합 (구버전 REST API) |
| 언어쌍 | 29개, 한국어↔영어 특화 | 한국어/영어/일본어/중국어/베트남어/인도네시아어/태국어 등 |
| 문서 번역 | DOCX/PPTX/XLSX/PDF/HWP (100MB) | 미지원 |
| 가격 | 무료 10,000자/일, 유료 종량제 | 종량제 (deprecated 경향, [lucas-owner.tistory.com/54](https://lucas-owner.tistory.com/54) 참조) |
| 공식 활성 상태 | 2026년 현재 활발 | REST API는 deprecation 가능성, KoGPT는 권장 |

---

## 4. Korean TTS (Text-to-Speech) APIs (한국어 TTS 음성 합성 API)

### 4.1 Naver CLOVA Voice (클로바 보이스)

| 자료 | URL | 설명 |
|------|-----|------|
| **Naver CLOVA Speech Synthesis 공식 페이지** | https://developers.naver.com/products/clova/tts/ | "국내에서 가장 자연스러운 합성음", 한국어/영어/일본어/중국어 지원 |
| **CLOVA Voice Premium API 문서** | https://api.ncloud-docs.com/docs/ai-naver-clovavoice-ttspremium | 음색(speaker), 속도(speed -5~10), 감정(emotion 0~3), 음색(alpha -5~5) 등 정밀 제어. 감정 파라미터: 중립/슬픔/기쁨/분노 |
| **CLOVA Voice 기본 API 문서** | https://api.ncloud-docs.com/docs/ko/ai-naver-clovavoice | TTS Premium endpoint: `https://naveropenapi.apigw.ntruss.com/tts-premium/v1/tts` |
| **CLOVA Voice 가격/요금 페이지** | https://www.ncloud.com/api-cms/service-product/static/clovaVoice | 총 100가지 음성, NeuVis 엔진. 1회 호출 2,000자 제한 |

**한국어 음성 목록 (대표, 출처: CLOVA Premium API 문서):**
- 여성: `nara`(아라), `vara`(아라 Pro), `vmikyung`(미경), `vgoeun`(고은), `vdain`(다인), `vyuna`(유나), `nes_c_hyeri`(혜리), `nmeow`(야옹이 - 아동), `dara-danna`(아라&안나 - 한영 혼합)
- 남성: `jinho`(진호), `njinho`(진호), `vdaeseong`(대성 Pro), `nwoosik`(우식), `ntaejin`(태진), `nmovie`(최무비), `nreview`(박리뷰)
- 아동: `nhajun`(하준), `ngaram`(가람), `nwoof`(멍멍이)
- 감정 지원 음성: `nara`, `vara`, `vmikyung`, `vdain`, `vyuna`, `vgoeun`, `vdaeseong` (감정 0~3)

**TTS Premium curl 예제:**
```bash
curl -X POST 'https://naveropenapi.apigw.ntruss.com/tts-premium/v1/tts' \
  -H 'X-NCP-APIGW-API-KEY-ID: {Client ID}' \
  -H 'X-NCP-APIGW-API-KEY: {Client Secret}' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'speaker=nara' \
  --data-urlencode 'text=안녕하세요' \
  --data-urlencode 'volume=0' \
  --data-urlencode 'speed=-1' \
  --data-urlencode 'pitch=1' \
  --data-urlencode 'emotion=2' \
  --data-urlencode 'format=mp3'
```

### 4.2 Google Cloud Text-to-Speech (한국어 지원)

| 자료 | URL | 설명 |
|------|-----|------|
| **Cloud TTS API 레퍼런스 (한국어)** | https://docs.cloud.google.com/text-to-speech/docs/apis?hl=ko | REST API + RPC API + SSML 지원 음성 |
| **지원 음성/언어 목록** | https://cloud.google.com/text-to-speech/docs/voices?hl=ko | Chirp 3 HD, Studio, Neural2, WaveNet, Standard 음성 |
| **명령줄 빠른 시작** | https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-command-line?hl=ko | `POST https://texttospeech.googleapis.com/v1/text:synthesize` |

**한국어 TTS 사용 코드 (출처: Google Cloud 문서):**
```json
{
  "input": {"text": "안녕하세요"},
  "voice": {"languageCode": "ko-KR", "name": "ko-KR-Neural2-A"},
  "audioConfig": {"audioEncoding": "MP3"}
}
```

### 4.3 영어 학습용 TTS 활용 시나리오

| 용도 | 추천 음성 |
|------|----------|
| 원어민 발음 예문 (영어) | Google Cloud TTS `en-US-Neural2-A/J` 또는 `en-GB-Neural2-A` |
| 한국어 발음 교정 (한국어) | Naver CLOVA Voice `nara`(여성) 또는 `jinho`(남성), 감정=중립 |
| 한국어 TTS로 학습 자료 듣기 | CLOVA Voice Premium (`emotion-strength=2`로 강조 가능) |
| 한영 혼합 문장 | CLOVA `dara-danna` (한영 자연스러운 전환) |

---

## 5. Korean Opencode Community (한국어 오픈코드 커뮤니티)

### 5.1 공식 커뮤니티 채널

| 채널 | URL | 설명 |
|------|-----|------|
| **OpenCode 공식 Discord** | https://discord.gg/opencode | 전 세계 개발자 대상 메인 커뮤니티 (한국 채널 별도 확인 필요) |
| **OpenCode 공식 X (구 Twitter)** | https://x.com/opencode | 릴리스/업데이트 공지 |
| **OpenCode 공식 GitHub Discussions** | https://github.com/anomalyco/opencode/discussions | 이슈/PR/기능 제안 |

### 5.2 한국 개발자가 만든 관련 프로젝트

| 프로젝트 | URL | 기여자 | 내용 |
|----------|-----|--------|------|
| **Oh My OpenCode (code-yeongyu)** | https://github.com/code-yeongyu | **김연규** (Seoul, @sionic-ai) | ⭐ 3,377 스타. OpenCode 위 멀티에이전트 orchestration 플러그인. 본인 돈 $24,000(₩3,000만) 토큰으로 검증. Sisy/Oracle/Librarian/Frontend 등 역할별 모델 자동 라우팅, `ultrawork`/`ulw` 명령 |
| **Oh My OpenCode 브랜드 사이트** | https://ohmyopencode.com/ | code-yeongyu | 한국 개발자가 글로벌 OSS 위에 얹은 플러그인 레이어 |
| **jaeyeonling/opencode-tutorial** | https://github.com/jaeyeonling/opencode-tutorial | jaeyeonling | ⭐ 한국어 OpenCode 학습 프로젝트 (3단계: 개념→기본도구→커스터마이징, 슬래시 명령어/스킬/MCP 예제) |
| **Puri12/opencode-discord-presence** | https://github.com/Puri12/opencode-discord-presence | Puri12 | Discord Rich Presence 플러그인 (4스타). **한국어 조사 처리 (을/를, 은/는 받침 기반)** 기능 포함 ([커밋 f9195db](https://github.com/Puri12/opencode-discord-presence/commit/f9195dbbc470751834e72d5781c59aaa8db8f9c2)) |
| **zakky8/tldr 한국어 번역** | https://github.com/zakky8/tldr/commit/fe370d441065d5fd70ddd39e9ad74682725866a2 | IMHOJEONG | tldr-pages에 `opencode-*` 13개 명령어 한국어 번역 기여 (2026년 4월) |
| **Seungjun0906 한국어 문서 PR** | https://github.com/anomalyco/opencode/issues/13092 | Seungjun0906 | 공식 한국어 문서(소개, CLI, commands) 자연스러운 한국어 표현으로 개선 (2026년 2월, merged) |

### 5.3 한국어 중심 블로그·유튜브 채널

| 채널/저자 | URL | 성격 |
|----------|-----|------|
| **바이브빌더 YouTube** | https://www.youtube.com/watch?v=r-BuvI2HucM | "한국 개발자가 만든 글로벌 오픈소스 프로젝트" OMO 소개 영상 (조회수 5.7K, 좋아요 155) |
| **velog OpenCode 태그** | https://velog.io/tags/opencode | 한국 개발자 후기 다수 (예: @evan_kang 외) |
| **Tistory OpenCode 검색** | https://www.tistory.com/search/opencode | cell-devlog, wins007, wewegh 등 한국 개발자 후기 다수 |
| **Naver 블로그 OpenCode 검색** | https://search.naver.com/search.naver?query=opencode | 일반 사용자/개발자 후기 |
| **GPTers.dev (한국 개발자 AI 커뮤니티)** | https://www.gpters.org/ | Oh my opencode 사용 후기 등 활발 |
| **GeekNews (해외 기술 뉴스 한국어 큐레이션)** | https://news.hada.io/ | Hacker News 한국어 번역, OpenCode 비판적 분석 토론 활발 |

### 5.4 한국어 문서 기여 현황

- OpenCode는 **공식 한국어 README**를 제공합니다 ([README.ko.md](https://github.com/anomalyco/opencode/blob/dev/README.ko.md))
- **22개 언어**로 README가 번역되어 있으며 한국어가 그 중 하나입니다 (영어, 중국어 간체/번체, 일본어, 독일어, 스페인어, 프랑스어, 이탈리아어, 덴마크어, 폴란드어, 러시아어, 보스니아어, 아랍어, 노르웨이어, 포르투갈어(브라질), 태국어, 터키어, 우크라이나어, 벵골어, 그리스어, 베트남어)
- 공식 한국어 문서 번역본은 [opencode.ai/docs/ko/](https://opencode.ai/docs/ko/)에서 호스팅되며, GitHub 이슈 #13092 등 한국어 자연스러움 개선 PR이 활발히 진행 중입니다

---

## 6. Recommendations for Korean English Learner (한국어 영어 학습자 추천 사항)

### 6.1 단계별 추천 조합

#### 🥉 입문자 (영어 왕초보)
1. **OpenCode 설치**: [공식 한국어 문서](https://opencode.ai/docs/ko/)로 시작 (`curl -fsSL https.opencode.ai/install | bash`)
2. **첫 대화는 한국어로**: OpenCode에게 "이 영어 문장 분석해줘: ..." 형태로 프롬프트 작성 → 한국어 응답 + 영어 원문 보존
3. **케이크(Cake)** 매일 5분: 무료 영상 보면서 한국어 자막 함께 노출 ([mycake.me](https://mycake.me/))
4. **듀오링고** 무료로 어휘 습관 형성
5. **ChatGPT 음성** 무료로 프리토킹 연습

#### 🥈 중급자 (회화 자신감 부족)
1. **OpenCode + Papago MCP**: [mcp-server-naver-suite](https://github.com/minjems/mcp-server-naver-suite) 설치 후 영어 문서를 한국어로 즉시 번역하며 읽기
2. **스픽(Speak)** 메인: 체계적 3단계 커리큘럼 ([speak.com/ko](https://www.speak.com/ko))
3. **ChatGPT Advanced Voice** 보조: 즉석 롤플레이 ("너는 미국 호텔 프런트 직원이야")
4. **CLOVA Voice TTS** (`nara` 음성)로 한국어 발음 비교, 영어는 Google TTS `en-US-Neural2-A`

#### 🥇 고급자 (자유 회화·비즈니스)
1. **OpenCode + Oh My OpenCode** (code-yeongyu): [ohmyopencode.com](https://ohmyopencode.com/) — `ulw` 모드로 영어 문서 자동 정리
2. **KoGPT API** 또는 **Papago API** MCP로 비즈니스 이메일/문서 즉시 번역
3. **링글(Ringle)** 1:1 원어민 튜터 + AI 스크립트 분석
4. **Naver Papago Document Translation** (DOCX/PDF 100MB 지원)로 장문 영어 보고서 처리

### 6.2 실전 워크플로우 예시: OpenCode + AI 영어 학습

```bash
# 1) OpenCode 설치
curl -fsSL https://opencode.ai/install | bash

# 2) Papago MCP 추가 (opencode.json)
{
  "mcp": {
    "servers": {
      "papago": {
        "command": "npx",
        "args": ["-y", "mcp-server-naver-suite"],
        "env": {
          "NAVER_CLIENT_ID": "발급받은_ID",
          "NAVER_CLIENT_SECRET": "발급받은_SECRET"
        }
      }
    }
  }
}

# 3) 프로젝트에서 영어 학습용 AGENTS.md 생성
opencode   # TUI 실행 → /init
```

**활용 시나리오:**
- "이 GitHub README를 한국어로 번역하고, 모르는 단어는 별도로 정리해줘"
- "이 영어 기술 문서에서 중요 문장 10개 뽑아서 한국어 뜻 + 발음기호 + 예문 만들어줘"
- "오픽(OPIc) 답변 예시를 스픽 앱에서 연습할 수 있게 롤플레이 시나리오 만들어줘"
- "내 영어 일기를 첨삭해서 자연스러운 표현 5개 추천해줘"

### 6.3 비용 효율 가이드 (2026년 9월 기준)

| 시나리오 | 월 예상 비용 | 도구 조합 |
|----------|------------|----------|
| 무료로 시작 | ₩0 | 듀오링고(무료) + ChatGPT 음성(무료) + 케이크 무료 콘텐츠 + OpenCode(자체 API 키 없을 시 무료 모델) |
| 저비용 (월 1만 원대) | ₩10,000~15,000 | 케이크(연 8.5만 원 ÷ 12) + ChatGPT 무료 음성 + OpenCode + DeepSeek API ($0.27/1M 토큰) |
| 중비용 (월 5만 원대) | ₩50,000~70,000 | 스픽(연 12만 원 ÷ 12) + ELSA Pro(월 11달러) + Papago Pro 종량제 + OpenCode + Claude API |
| 프리미엄 (월 15만 원+) | ₩150,000+ | 링글(회당 1.5만 원 × 4회) + 스픽 평생 45만 원 일시불 + KoGPT API + Oh My OpenCode + Claude Opus |

### 6.4 학습 팁

1. **OpenCode의 `/undo` `/redo`를 영어 학습에도 활용**: 잘못 번역한 부분을 즉시 되돌리고 다른 표현 시도
2. **AGENTS.md에 학습 규칙 저장**: "답변은 항상 한국어 설명 + 영어 원문 + 발음기호 3가지를 포함할 것" 같은 지시
3. **커스텀 슬래시 명령어 만들기**: `/vocab` (단어장), `/grammar` (문법 설명), `/pronounce` (발음 교정) 등을 `.opencode/commands/`에 정의
4. **세션 공유 기능**: 모르는 표현을 OpenCode 세션 링크로 스터디 그룹원과 공유
5. **멀티 세션 병렬**: 한 세션에서 회화 연습, 다른 세션에서 문법 정리, 또 다른 세션에서 작문 첨삭
6. **CLOVA Voice로 청각 비교 학습**: 원어민 영어 TTS와 내 발음을 비교할 때 한국어 TTS를 기준선으로 활용
7. **실수 패턴 분석**: 한 달간 OpenCode 세션을 누적한 뒤 "내가 자주 틀리는 영어 표현 패턴" 분석 요청

---

## 7. Raw URLs List (전체 URL 목록)

### 7.1 공식 한국어 문서
- https://opencode.ai/docs/ko/
- https://dev.opencode.ai/docs/ko/
- https://dev.opencode.ai/docs/ko/cli/
- https://open-code.ai/ko/docs
- https://github.com/anomalyco/opencode/blob/dev/README.ko.md
- https://www.opencode.asia/ko/
- https://www.opencode.asia/ko/learning-path/

### 7.2 한국어 가이드/리뷰
- https://docs.kanaries.net/ko/topics/AICoding/opencode-how-to-use
- https://www.nxcode.io/ko/resources/news/opencode-tutorial-2026
- https://cell-devlog.tistory.com/160
- https://cell-devlog.tistory.com/455
- https://wins007.tistory.com/116
- https://wins007.tistory.com/120
- https://wins007.tistory.com/121
- https://wewegh.tistory.com/153
- https://successwiki.io/newsletter/opencode-review
- https://moony01.com/ai/2026/03/21/opencode-free-cursor-killer.html
- https://velog.io/@evan_kang/OpenCode-%EB%8F%84%EC%9E%85-%ED%9B%84%EA%B8%B0-%EC%84%A4%EC%B9%98%EB%B6%80%ED%84%B0-ulw-%EC%8B%A4%ED%97%98%EA%B9%8C%EC%A7%80
- https://www.gpters.org/dev/post/summary-opencode-usage-reviews-w25e8CqBmoVnv7K
- https://news.hada.io/topic?id=31641

### 7.3 한국어 YouTube
- https://www.youtube.com/watch?v=r-BuvI2HucM
- https://www.youtube.com/watch?v=3POcXtKkMtw
- https://www.youtube.com/watch?v=Pg_3OfAs4N8

### 7.4 한국 개발자 GitHub 프로젝트
- https://github.com/code-yeongyu
- https://github.com/code-yeongyu/lazycodex
- https://github.com/jaeyeonling/opencode-tutorial
- https://github.com/Puri12/opencode-discord-presence
- https://github.com/Puri12/opencode-discord-presence/commit/f9195dbbc470751834e72d5781c59aaa8db8f9c2
- https://github.com/zakky8/tldr/commit/fe370d441065d5fd70ddd39e9ad74682725866a2
- https://github.com/anomalyco/opencode/issues/13092
- https://github.com/anomalyco/opencode/issues/13094
- https://ohmyopencode.com/

### 7.5 AI 영어 학습 앱
- https://www.speak.com/ko
- https://elsaspeak.com/en/
- https://mycake.me/
- https://talkpal.ai/
- https://praktika.ai/
- https://www.duolingo.com/
- https://getfluently.app/ko/blog/best-ai-apps-to-learn-english
- https://www.how-toai.com/blog/ai-english-conversation-apps-comparison-2026
- https://mamusefilm.tistory.com/84
- https://riverbend.tistory.com/2
- https://onlineklass.com/%ec%8a%a4%ed%94%bd%ea%b3%bc-%ec%bc%80%ec%9d%b4%ed%81%ac-%ec%95%b1-%eb%b9%84%ea%b5%90-%ec%82%ac%ec%9a%a9-%ed%9b%84%ea%b8%b0/
- https://kyun0218.tistory.com/386
- https://foxyoon36.tistory.com/41
- https://neolee7788.tistory.com/158
- https://nomadlee.com/%ec%8a%a4%ed%94%bd-%eb%a7%90%ed%95%b4%eb%b3%b4%ec%9d%80-%ec%bc%80%ec%9d%b4%ed%81%ac-%eb%b9%85%EA%B5%AC/

### 7.6 Papago / Naver API
- https://api.ncloud-docs.com/docs/en/ai-naver-papagonmt
- https://developers.naver.com/apps/
- https://www.ncloud.com/v2/product/aiService/papagoTranslation
- https://guide.ncloud-docs.com/docs/en/papagotranslation-overview
- https://github.com/minjems/mcp-server-naver-suite
- https://github.com/wjddusrb03/content-research-mcp
- https://github.com/wjddusrb03/academic-research-mcp
- https://github.com/devjiwonchoi/papago-sdk-js
- https://github.com/9oelM/papago-proxy
- https://github.com/api-evangelist/papago

### 7.7 Kakao API
- https://devtalk.kakao.com/t/kogpt-api-notice-kakao-brain-kogpt-api-is-released/125385
- https://developers.kakao.com/docs/latest/ko/kogpt/rest-api
- https://developers.kakao.com/docs/ko/rest-api/getting-started
- https://developers.kakao.com/docs/ko/rest-api/reference
- https://wooiljeong.github.io/python/pykakao-kogpt/
- https://asterisco.tistory.com/792
- https://www.redinfo.co.kr/post/view/183
- https://lucas-owner.tistory.com/54
- https://www.kakaocorp.com/page/detail/9600
- https://github.com/kakaobrain/kogpt

### 7.8 TTS API
- https://developers.naver.com/products/clova/tts/
- https://api.ncloud-docs.com/docs/ai-naver-clovavoice-ttspremium
- https://api.ncloud-docs.com/docs/ko/ai-naver-clovavoice
- https://www.ncloud.com/api-cms/service-product/static/clovaVoice
- https://docs.cloud.google.com/text-to-speech/docs/apis?hl=ko
- https://docs.cloud.google.com/text-to-speech/docs/voices?hl=ko
- https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-command-line?hl=ko

### 7.9 OpenCode 공식 채널
- https://discord.gg/opencode
- https://x.com/opencode
- https://github.com/anomalyco/opencode
- https://github.com/anomalyco/opencode/discussions

---

**작성일**: 2026-09-15  
**조사 범위**: 한국어 오픈코드 자료, 한국 AI 영어 학습 도구, 한국어 번역 API, 한국어 TTS, 한국 오픈코드 커뮤니티  
**대상 독자**: OpenCode를 활용한 영어 학습을 원하는 한국어 사용자
