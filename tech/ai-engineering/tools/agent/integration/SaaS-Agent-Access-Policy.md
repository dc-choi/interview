---
tags: [ai, agent, mcp, oauth, google-workspace, data-retention, policy]
status: done
verified_at: 2026-11-29
category: "AI엔지니어링(AIEngineering)"
aliases: ["SaaS Agent Access Policy", "SaaS 플랫폼의 에이전트 접근 정책", "Google Workspace MCP 의무화", "Workspace AI Tools Addendum", "Gmail MCP", "Google Workspace MCP"]
---

# SaaS 플랫폼의 에이전트 접근 정책 — Google Workspace의 MCP 의무화

데이터를 가진 SaaS 플랫폼은 AI 에이전트의 접근을 일반 API 클라이언트와 나눠, 정해진 통로(공식 MCP 서버나 CLI), 스스로 신고한 클라이언트, 별도 할당량과 파생 데이터의 보관 제한 아래 둘 수 있다. 에이전트를 만드는 쪽에서는 같은 OAuth 범위를 받아도 쓸 수 있는 동작, 비용과 저장해 둘 수 있는 것이 플랫폼 정책으로 다시 정해진다는 뜻이다. 아래는 2026-11-24 마지막 수정된 Google Workspace 약관 부속서와 Google 개발자 문서를 2026-11-29 대조한 기준이다. 날짜, 할당량과 도구 목록은 바뀔 수 있으므로 적용 전에 원문을 다시 확인한다.

## 무엇이 에이전트로 분류되나

- **약관:** Workspace AI Tools Addendum(2026-11-24 마지막 수정)은 Google APIs Terms of Service의 부속이다. Workspace 데이터에 접근하는 도구(GWS Access Tool)가 AI 에이전트, AI 하네스나 AI 모델이거나 그것으로 움직이면 Google MCP를 써야 하고, 분류를 피하려고 도구를 숨기거나 이 요구를 우회하는 것도 금지한다. 조항은 접근 도구를 쓰거나 승인하면 적용된다는 문장으로 시작하지만 약관 자체가 API 이용 약관의 부속이라, API를 직접 쓰지 않고 제3자 커넥터만 승인한 최종 사용자에게 어떻게 적용되는지는 문언만으로 확정하지 못했다(이 문서의 판단).
- **시행일:** 개발자 문서는 이 부속서가 2027-02-01 시행된다고 적는다. 그날부터 AI 에이전트와 비슷한 접근 도구는 Google Workspace MCP 서버나 Google Workspace CLI를 써야 하고, REST API를 직접 부르는 에이전트는 어떤 등급을 골라도 Standard 등급 할당량으로 제한된다. CLI는 공식 문서 표기로 `gwscli`이며 MCP 서버를 부르는 터미널 클라이언트다. GitHub의 커뮤니티 도구 `gws`와는 다른 도구라고 CLI 안내가 밝힌다. 약관 본문에는 시행일과 CLI가 나오지 않는다.
- **자기 신고:** 사용자 위임 OAuth 클라이언트는 Google Auth Platform의 클라이언트 설정에서 Use this client for an AI-powered agent를 골라야 MCP 서버를 부를 수 있다. 표시가 없으면 요청이 일반적인 `invalid token` 오류로 거절된다(문서가 알려진 문제로 표시). 기존 클라이언트를 바꿀 수 없거나 에이전트가 아닌 기능도 함께 쓰는 클라이언트라면 에이전트용을 새로 만든다. 거절이 2026-11-11부터라는 날짜는 제3자 기사에만 있고 공식 문서에서 확인하지 못했다.
- **서비스 계정과 Apps Script:** 서비스 계정은 이 표시를 쓸 수 없고 관리자가 정한 domain-wide delegation을 따르며, 사용자를 대신하는(impersonation) 호출에도 민감한 동작에는 사람 확인 요청이 뜬다. Apps Script의 기본 OAuth 클라이언트도 표시할 수 없어 자체 클라이언트를 만들고 그 접근 토큰을 보낸다.
- **에이전트가 아닌 연동:** 야간 백업, CRM 동기화와 결정론적 스크립트는 자기 OAuth 클라이언트를 쓰는 한 영향이 없다는 것이 제3자 기사의 해석이다. 약관이 AI 사용 여부로 나누므로, 연동에 모델을 붙이면 다시 분류된다고 보고 클라이언트를 나눈다(적용 제안).

## 데이터를 어디까지 쓰고 얼마나 보관하나

약관 2항 기준이다.

| 대상 | 허용 | 금지 |
|---|---|---|
| 사용자 데이터 | 진행 중이고 사용자가 승인한 작업의 수행 | API 정책이 금지하는 저장, 다른 목적의 처리, 접근 도구를 끊거나 권한을 회수한 뒤의 보관 |
| Google Technical Information: 접근 과정에서 만든 벡터 임베딩, 메모리 인덱스, 사용자 프로필, 조직 그래프와 분석 결과(사용자 데이터 자체는 제외) | 같은 작업의 수행 | 30일을 넘는 저장, 다른 목적의 처리, 연결 해제 뒤의 보관 |
| 둘 다 | 위 두 행의 허용 범위만 | 모델 학습, 미세조정, 평가 데이터셋 구축과 증류, Workspace 서비스와 비슷한 제품 개발, 승인된 작업에 필요한 범위를 넘는 수집과 탐색 |

Google이 위반을 합리적으로 의심하면 해당 도구의 접근을 바로 제한하거나 없애고, 계정의 접근을 정지하거나 종료할 수 있다. 제3자 접근 도구가 데이터를 학습에 쓰거나 무단 접근, 자격 증명 유출을 일으키는 위험은 이용자가 진다고도 적는다.

에이전트 설계에 옮기면(적용 제안) 다음을 둔다.

- 메일과 문서에서 만든 임베딩, 요약 기억과 사용자 프로필에 생성 날짜를 붙이고 30일이 지나면 지운다. 사용자 데이터 자체의 보관 기간은 약관이 숫자로 정하지 않으므로 API 정책을 따로 확인한다.
- 연결 해제와 권한 회수 이벤트에 원본과 파생 데이터의 삭제를 묶는다.
- 대화 기록이나 평가 세트에 Workspace 데이터를 넣어 모델 학습이나 평가에 쓰지 않는다.

## 할당량과 과금

Standard 등급은 결제 계정 없이 무료이고, Scaled 등급은 결제 계정을 연결한다. 개발자 문서는 날짜별로 다음을 적는다.

| 시점 | 바뀌는 것 |
|---|---|
| 2026-05-01 | 첫 발표. 새 Cloud 프로젝트는 기본 할당량을 받고, 2025-11~2026-04에 활동한 기존 프로젝트는 이전 할당량을 유지했다 |
| 2026-11-24 | 두 등급과 할당량 대시보드 출시. Standard 등급의 GA MCP 서버 한도는 프로젝트별, 제품별 하루 5,000 요청이고 MCP 할당량을 더 받으려면 Scaled에 등록한다. 더 높은 한도를 받던 프로젝트는 계속 돌지만 Scaled 등록이나 사내 전용 예외 없이는 할당량을 더 요청할 수 없다 |
| 2027-02-01 | 약관 부속서 시행. 에이전트는 MCP 서버나 `gwscli`를 써야 하고, REST를 직접 부르는 에이전트는 등급과 관계없이 Standard 할당량으로 제한된다 |
| 2027-04-01 | Standard 한도를 모든 Cloud 프로젝트에 집행하고 Scaled 과금을 시작한다. 등록하지 않은 높은 한도의 프로젝트는 Standard로 돌아가고 초과 요청은 제한된다. Scaled의 Gmail, Calendar, Drive MCP 사용량은 무료 구간 없이 첫 요청부터, REST는 하루 무료 구간을 넘은 뒤 과금된다. 요청당 가격은 확인한 문서에 없다 |

Gmail 할당량 문서는 하루 5,000 요청에 닿으면 태평양 시간 자정 초기화를 기다리거나 Scaled에 등록한 뒤 증액을 요청하라고 안내하므로 MCP 한도는 지금도 걸리는 것으로 읽힌다(이 문서의 해석). 같은 문서의 머리말은 Standard 한도와 Scaled 과금이 2027-04-01에 모든 프로젝트에 적용된다고 적어 반대로도 읽힌다. REST API의 Standard 한도는 분당 값(프로젝트 1,200,000, 사용자 6,000 quota unit)만 공개돼 있고 하루 상한은 확인한 문서에 없다. 2026-11-24 전부터 높은 한도를 받던 프로젝트의 유예가 MCP 서버에도 해당하는지는 문서가 나눠 적지 않아 확인하지 못했다. 자기 프로젝트에 걸린 값은 Cloud 콘솔의 할당량 화면(Gmail MCP API의 Quotas & System Limits)에서 본다.

- **한도의 단위:** 하루 상한은 프로젝트 단위라 그 프로젝트의 모든 사용자가 나눠 쓰고, 분당 한도가 따로 있다.
- **Gmail 요청 세기:** 도구 호출 하나는 보통 1 요청이지만 `search_threads`와 `list_drafts`는 여러 API를 불러 10 요청으로 센다. 분당 한도에는 요청 수가 아니라 도구별 query cost를 쓰며(2026-11-29 기준 프로젝트 1,200,000, 사용자 15,000 단위, `list_drafts`는 600), 할당량 문서는 이 정적 query cost가 항목 수와 메시지 형식에 따른 동적 차감으로 바뀔 수 있다고 적는다. 하루 요청 수 계산이 함께 바뀌는지는 문서에 없다. 실패한 `tools/call`(HTTP 200에 `isError: true`)은 Scaled 과금에는 들어가지 않지만 분당 제한과 Standard 하루 상한에는 들어가므로, 인자 오류, 권한 거부와 사용자의 확인 거절은 지수 백오프로 재시도하지 않는다.
- **사내 전용 예외:** 대상 프로젝트는 REST 할당량을 더 받을 수 있지만 MCP 할당량은 늘릴 수 없다.

계산 예(이 문서의 계산): Standard 한도가 걸리는 프로젝트에서 Gmail MCP로 검색만 하면 프로젝트 전체에서 하루 500번이다. 사용자가 여럿인 제품은 사용자별 예산을 나눠 둔다.

## 공개 MCP 서버로 할 수 있는 일

- **서버:** 2026-11-29 설정 문서 기준 GA는 Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, Tasks와 People API이고, Classroom과 Universal Search는 Developer Preview 회원용이다. Gmail 할당량 문서는 GA 서버를 여덟 개로 센다.
- **Gmail의 발송 도구:** 공개 범위가 날짜마다 다르게 보고됐다. 2026-11-26 기사들은 Gmail 할당량 문서의 별표 주석을 인용해 `create_filter`, `delete_label`, `forward`, `list_filters`, `reply`, `send_message`, `update_draft`, `update_label` 여덟 도구가 파트너 접근이 필요하고 일반 제공이 아니라고 적었다. 같은 날 한 개발자는 공개 엔드포인트의 `tools/list`에서 발송 도구가 없는 23개만 받았고, 목록에 없던 여덟 도구의 메타데이터 주소는 HTTP 200으로 응답했지만 지어낸 도구 이름은 404였다며 도구가 서버에 있되 목록에서 가려진다고 봤다. 2026-11-27 다른 제3자는 할당량 문서에서 그 주석을 찾지 못했다고 적었다. 2026-11-29 Gmail 설정 문서, 할당량 문서와 MCP 레퍼런스는 `/mcp/v1`의 일반 제공 도구 30개에 발송, 답장, 전달과 초안 수정을 넣고 파트너 표시를 두지 않는다. 이 30개는 그 개발자가 받은 23개와 같은 도구에 여덟 개 중 `delete_label`을 뺀 일곱 개를 더한 목록이다(이 문서의 대조, 23 + 8이 31인 이유). 문서가 바뀐 것인지, 목록에서 가리거나 호출할 때 권한을 따로 검사하는지는 확인하지 못했고, 2026-11-29 확인한 도구 안전 문서와 할당량 문서에는 파트너 접근이라는 말이 나오지 않아 자격 기준도 찾지 못했다. 자기 OAuth 클라이언트로 `tools/list`와 실제 호출을 시험한 뒤 설계한다.
- **사람 확인:** 메일 발송, 공유 일정 변경, 파일 수정과 휴지통 이동 같은 민감한 동작은 MCP의 form elicitation으로 사용자 승인을 받는다. 이를 지원하지 않는 호스트용 `/mcp/v1self`는 늘 대화형 승인이 필요한 도구를 빼고 25개만 내놓는다(발송, 답장, 전달과 민감 라벨 도구 두 개가 빠진다). 저장한 승인은 90일 뒤 만료되고 사용자가 직접 보거나 취소할 수 없으며, 사용자 승인은 관리자나 플랫폼 정책의 차단을 넘지 못한다.
- **관리자 통제:** OAuth 앱 접근 설정, 외부 에이전트의 사용자 검토 정책, 에이전트 귀속, DLP와 감사 로그를 Admin 도움말로 안내한다. 기사가 적은 Admin console 메뉴 경로는 공식 문서에서 확인하지 못했다.
- **Gmail 범위:** `gmail.readonly`, `gmail.compose`, `gmail.modify`가 필요하고 필터를 만들 때만 `gmail.settings.basic`을 더한다. 초안 범위만으로 발송까지 열린다는 점과 승인 설계는 [[Agent-Email-Interface#Gmail 초안 저장과 발송 승인을 분리한다|이메일 에이전트의 초안과 발송 분리]]를 본다. 메일 본문 안의 지시로 송장을 전달하게 만드는 프롬프트 주입은 [[LLM-Application-Security|LLM 애플리케이션 보안]]의 범위다.
- **Claude에서 쓸 때:** 설정 문서는 Claude.ai와 Claude Desktop에서 Google의 MCP 서버를 쓰려면 Claude Enterprise, Pro, Max나 Team 요금제가 필요하다고 적는다. 제3자 기사는 Anthropic의 Google Workspace 커넥터가 발송, 답장, 전달과 Drive 파일 이동을 지원한다고 비교하지만, 그 커넥터가 어느 경로로 Google에 붙는지와 2027-02-01 이후의 동작은 확인하지 않았다.

## 플랫폼마다 나누는 기준이 다르다

Slack은 2025-05-29 Marketplace 밖에서 상업적으로 배포되는 앱(unlisted)의 `conversations.history`와 `conversations.replies`를 분당 1회, 요청당 15개로 낮췄다. 그날 이후 만든 앱과 기존 앱의 새 설치에는 바로 적용했다. 이미 설치된 곳은 그 공지 페이지가 영향이 없다고 적지만, Slack 변경 기록(deprecations)의 같은 항목은 2026-03-03부터 기존 설치에도 적용한다고 적어 두 공식 페이지가 엇갈린다(2026-11-29 확인). 고객이 직접 만든 내부 앱과 Marketplace 앱은 영향이 없다. 검증되지 않은 앱의 대량 반출을 막으려는 조치라고 밝혔다.

Slack은 배포 경로로, Google은 AI 사용 여부로 나눈다. 배포 경로는 플랫폼이 직접 확인할 수 있지만 AI 사용은 자기 신고와 위장 금지 조항에 기대므로 판정과 집행이 더 어렵다(이 문서의 해석). 어느 쪽이든 에이전트 제품은 플랫폼 정책 하나로 동작, 비용과 기억 설계가 바뀔 수 있다는 위험을 계획에 넣는다. 공급자 쪽에서 에이전트용 표면을 설계하는 관점은 [[Agent-Ready-API-Design|에이전트 친화 API 설계]], 에이전트 신원을 IAM에 붙이는 방법은 [[Agent-Identity-and-Execution-Authority|에이전트 신원과 실행 권한]]이 다룬다.

## 운영 체크포인트

- 에이전트가 쓰는 OAuth 클라이언트를 에이전트 전용으로 만들고 AI-powered agent 표시를 켰는가. 서비스 계정과 Apps Script 경로는 따로 확인했는가.
- 필요한 동작이 자기 클라이언트의 `tools/list`에 있고 실제 호출이 통과하는지 확인했는가. `tools/list`에 없거나 호출이 거절되는 동작의 대체 경로를 정했는가.
- 자기 프로젝트에 Standard 한도가 언제부터 걸리는지 확인했고, 하루 5,000 요청과 10 요청으로 세는 도구를 사용자 수로 나눈 예산이 있으며, 실패한 호출의 재시도가 할당량을 태우지 않는가.
- 파생 데이터(임베딩, 기억, 프로필)의 30일 삭제와 연결 해제 시 삭제가 자동화돼 있고, 학습과 평가로 흘러가는 경로가 없는가.
- 2027-02-01 MCP 요구와 2027-04-01 과금 시작 전후의 동작과 비용 차이를 계산했는가.

## 출처

- [Google Workspace, Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools) — 2026-11-24 마지막 수정, 2026-11-29 정의, MCP 사용 의무와 위장 금지, 데이터 처리와 30일 보관 제한, 집행과 위험 귀속 조항 대조. 약관 본문에 시행일과 CLI는 없음
- [Google Workspace for Developers, Usage tiers and quotas for Google Workspace APIs and MCP servers](https://developers.google.com/workspace/tools-safety) — 2026-11-29 등급 구분, 2026-05-01과 2026-11-24의 변경, 2027-02-01 부속서 시행과 MCP 요구, REST 직접 호출의 Standard 제한, 2027-04-01 한도 집행과 과금 시작, 사내 전용 예외, CLI 표기(`gwscli`) 대조. 페이지에 갱신 날짜와 현재 집행 상태의 서술은 없음
- [Gmail API, Gmail API and MCP server quotas](https://developers.google.com/workspace/gmail/api/guides/quotas) — 2026-11-29 도구별 요청 수, 실패 호출의 계산과 재시도 금지, 분당 한도와 초기화 시각, 2026-11-24 이후 높은 한도 프로젝트의 처리와 2027-04-01 복귀, 한도 확인 화면 대조. 이날 판의 도구 표에는 파트너 표시가 없음
- [Gmail API, Configure the Gmail MCP server](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server) — 2026-11-29 도구 30개, OAuth 범위, 설정 순서, `/mcp/v1self`와 form elicitation 대조. 갱신 날짜 표시는 없음
- [Gmail API, MCP Reference: gmailmcp.googleapis.com](https://developers.google.com/workspace/gmail/api/reference/mcp) — 2026-11-29 `/mcp/v1` 30개와 `/mcp/v1self` 25개의 도구 목록, 빠지는 다섯 도구 대조. 파트너나 프리뷰 표시는 없음
- [Google Workspace for Developers, Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) — 2026-11-29 서버 목록과 제공 단계, 에이전트 표시, 서비스 계정과 Apps Script, 승인의 90일 만료와 취소 불가, 관리자 통제, Claude 요금제 조건 대조
- [Google Workspace for Developers, Use the Google Workspace command-line interface (CLI)](https://developers.google.com/workspace/guides/workspace-cli) — 2026-11-29 공식 명령 이름 `gwscli`, MCP 동반 서비스 요구, 커뮤니티 도구 `gws`와 구분하는 안내 대조
- [Rate limit changes for non-Marketplace apps — Slack Developer Docs](https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps) — 2025-05-29 변경 범위, 적용 시점과 예외 대조. 2026-11-29 판도 기존 설치에는 영향이 없다고 적는다. LLM 학습 관련 약관 변경은 이 페이지에 없어 쓰지 않음
- [Slack Developer changelog, Deprecations](https://api.slack.com/changelog/deprecations) — 2026-11-29 2025년 5월 항목의 기존 설치 적용일(2026-03-03) 문장 대조. 위 공지 페이지와 엇갈리며 실제 적용 여부는 확인하지 않음
- [Google Will Make AI Agents Use Its Workspace MCP Servers. The Gmail One Can't Send Email — Tech Stackups, Al Smith](https://techstackups.com/articles/google-workspace-ai-agents-mcp/) — 2026-11-26 게시. 파트너 전용 도구 주장, 2026-11-11 날짜, 에이전트가 아닌 연동의 해석은 이 글의 주장이고 앞의 둘은 공식 문서로 확인하지 못함. 작성자 소개는 에이전트가 조사와 초안을 맡고 사람이 편집한다고 밝힘
- [Google is requiring AI agents to use its Workspace MCP servers — Flavio Copes](https://flaviocopes.com/google-workspace-mcp/) — 2026-11-26 게시, `tools/list` 23개 측정과 미노출 도구 여덟 개의 메타데이터 응답 확인 보고. 2026-11-29 두 도구 목록을 Google 문서의 30개와 이름 단위로 대조
- [Google bans AI agents from Gmail APIs that ordinary apps can still use — MACCUS](https://maccus.fr/en/google-ai-agents-mcp/) — 2026-11-27 게시, 2026-11-27 할당량 문서에서 파트너 주석을 찾지 못했다는 확인과 엇갈린 보고의 정리
- [Google, AI 에이전트의 Workspace 접근에 자사 MCP 의무화… 공개 Gmail MCP로는 메일 발송 불가 — GeekNews](https://news.hada.io/topic?id=37919) — 2026-11-27 게시, 학습 계기

## 관련 문서

- [[Agent-Email-Interface|이메일 에이전트 인터페이스 (초안과 발송 승인의 분리)]]
- [[MCP|MCP (Model Context Protocol)]]
- [[MCP-Security-Boundaries|MCP 보안 경계 (게이트웨이와 자격 증명)]]
- [[Agent-Identity-and-Execution-Authority|에이전트 신원과 실행 권한]]
- [[Agent-Ready-API-Design|에이전트 친화 API 설계 (공급 측 표면)]]
- [[LLM-Provider-Usage-Policy|LLM 제공자 이용 정책과 제품 설계]]
- [[Agent-Integration|에이전트와 업무 시스템 연결]]
