# Hermes-like agent on Claude Code

**결론: 가능합니다.** Hermes Agent의 네 축(영속 메모리 · 자가 스킬 생성 · 스케줄러 ·
멀티채널 게이트웨이) 중 앞의 세 개는 Claude Code가 이미 제공하는 기능으로 거의 그대로
재현됩니다. 이 리포는 그중 Claude Code에 **없는 한 조각** — 턴마다 자동으로 검색·주입되는
사실 저장소 — 만 채워 넣은 설정입니다.

## Hermes 서브시스템 ↔ Claude Code 대응

| Hermes Agent | Claude Code 대응 | 상태 |
| --- | --- | --- |
| Agent core (`agent/conversation_loop.py`) | Claude Code 에이전트 루프 | 내장 |
| Skills (`skills/`, `optional-skills/`) | `.claude/skills/*/SKILL.md` | 내장 |
| Tool registry (70+ tools, ~28 toolsets) | 내장 툴 + MCP 서버 | 내장 |
| Context compression (`agent/context_compressor.py`) | 자동 컨텍스트 압축 | 내장 |
| Prompt caching (Anthropic cache breakpoints) | 내장 | 내장 |
| Cron (`cron/jobs.py`, `cron/scheduler.py`) | Routines(웹/모바일) 또는 `cron` + `claude -p` | 내장 |
| Sub-agent 위임 | `.claude/agents/*.md` | 내장 |
| Persistent memory (SQLite + FTS5) | `CLAUDE.md`는 **수동 큐레이션**, 자동 검색·주입 없음 | **이 리포가 채움** |
| Gateway (Signal·WeChat·iMessage·Telegram 등 20+) | 웹/모바일/Slack/GitHub | **재현 불가** |
| 로컬 self-host, 무텔레메트리 | 해당 없음 (API 호스팅) | **재현 불가** |

## 이 리포가 추가하는 것

```
bin/hmem                      # SQLite+FTS5 사실 저장소 CLI (stdlib only, 의존성 0)
bin/hboot                     # SessionStart 훅: DB 복구 + 프로필/최근 컨텍스트 주입
.claude/settings.json         # SessionStart / UserPromptSubmit 훅 배선
.claude/skills/memory/        # 무엇을 기억하고 무엇을 버릴지에 대한 규칙
.claude/skills/skill-forge/   # 어렵게 푼 절차 → 재사용 스킬로 승격
.claude/agents/archivist.md   # 메모리 중복·모순·노후 감사 서브에이전트
memory/facts.md               # 영속 사본 (git 추적) ← 실제 "기억"은 여기
```

핵심 설계 두 가지:

**1. 턴마다 자동 회수.** `UserPromptSubmit` 훅이 입력 프롬프트로 FTS 검색을 돌려
관련 사실만 `<hermes-memory>` 블록으로 주입합니다. Hermes의 context engine과 같은
동작이고, `CLAUDE.md`에 전부 적어두는 방식과 달리 컨텍스트를 잡아먹지 않습니다.

**2. DB는 버리고 Markdown을 남깁니다.** `memory/hermes.db`는 `.gitignore` 대상이고,
`memory/facts.md`가 커밋됩니다. 컨테이너가 날아가도 `bin/hboot`가 세션 시작 시
재구성합니다. 부수 효과로 기억이 **diff로 리뷰 가능**해집니다 — Hermes의 SQLite
단일 저장소보다 나은 지점입니다.

한국어 조사 처리는 trigram 토크나이저 + 접두 축약으로 해결했습니다
(`"마케팅을 어떻게"` 질의가 `"마케팅"`으로 저장된 사실에 매칭됩니다).

## 사용

```bash
bin/hmem add "국내 저널은 광고학연구 우선" --kind fact --tags research
bin/hmem add "인용 스타일은 APA 7판" --kind pref --tags writing   # 매 세션 주입
bin/hmem search "저널 투고"
bin/hmem stats
bin/hmem forget 3            # 틀린 사실 정정: forget 후 다시 add
```

`--kind pref`는 **모든** 세션에 주입되므로 항상 참인 것만 넣으세요. 남발하면
프롬프트 매칭 회수 결과를 밀어냅니다.

훅이 붙었는지 확인: 새 세션을 열고 `/hooks` 또는 `claude --debug`로 SessionStart
출력에 `<hermes-memory>` 블록이 보이는지 보면 됩니다.

## 재현되지 않는 것 (솔직하게)

1. **멀티채널 게이트웨이.** Hermes는 Signal·WeChat·iMessage·QQ·WhatsApp 등
   `gateway/platforms/`에 내장 어댑터를, `plugins/platforms/`에 Telegram·Discord·
   Matrix 등 16개 이상을 더 얹습니다. Claude Code는 웹·모바일·Slack·GitHub이 전부입니다.
   카카오톡/텔레그램에서 대화하고 싶다면 이 설정으로는 안 됩니다.
2. **로컬 self-host.** Hermes의 핵심 판매 포인트인 "데이터가 기기를 떠나지 않음"은
   구조적으로 재현 불가입니다.
3. **완전 자율 스킬 생성.** Hermes 공식 아키텍처 문서는 번들 스킬과 슬래시 커맨드
   연동만 기술하고, "복잡한 작업 후 자동으로 스킬을 생성한다"는 부분은 2차 소개글에서만
   반복됩니다 — 1차 문서로 확인되지 않는 주장입니다. 이 리포의 `skill-forge`는 자율이
   아니라 **에이전트가 판단해 제안하는** 방식입니다.
4. **실행 백엔드 다양성.** Hermes 터미널 툴은 local·Docker·SSH·Daytona·Modal·
   Singularity·Vercel Sandbox 7종을 지원합니다. Claude Code는 실행 환경이 하나입니다.

## 세 가지 경로 비교

| | 작업량 | 얻는 것 | 잃는 것 |
| --- | --- | --- | --- |
| **A. 이 리포 (Claude Code 네이티브)** | 완료 | 메모리·스킬·스케줄·서브에이전트 | 멀티채널, self-host |
| **B. Claude Agent SDK로 직접 구현** | 수 주 | 게이트웨이 포함 전부 통제 | 실제 엔지니어링 비용 |
| **C. Hermes 본체 + Claude 백엔드** | 반나절 | Hermes 기능 100% | 별도 런타임 운영 |

**C가 의외로 현실적입니다.** Hermes는 Anthropic을 정식 프로바이더로 지원합니다 —
Anthropic API 직접, `hermes auth add anthropic` OAuth, 또는 OpenRouter 경유.
단 OAuth 경로는 Claude Max 플랜 + 추가 사용량 크레딧이 필요하고, Pro 구독자는
`ANTHROPIC_API_KEY`로 종량 과금됩니다. "Hermes를 쓰되 모델만 Claude"가 목적이라면
A/B보다 C가 빠릅니다.

반대로 이미 Claude Code로 작업 중이고 원하는 게 "세션 간 기억 + 반복 절차 축적"이라면
A로 충분합니다. Hermes를 새로 배우고 운영할 이유가 없습니다.

## 출처

- [Hermes Agent — Nous Research (GitHub)](https://github.com/nousresearch/hermes-agent)
- [아키텍처 문서 (architecture.md)](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/developer-guide/architecture.md)
- [프로바이더 문서 (providers.md)](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/integrations/providers.md)
- [Hermes Agent 공식 사이트](https://hermes-agent.org/)
- [패스트캠퍼스 — 헤르메스 에이전트란?](https://fastcampus.co.kr/story_article_hermes)
