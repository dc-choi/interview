---
tags: [ai, codex, cli, skills, agents-md, mcp, product-form]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Codex CLI", "코덱스 CLI", "Codex 슬래시 명령", "AGENTS.md", "Codex 제품 형태의 변화"]
---

# Codex CLI — 슬래시 명령, 스킬, AGENTS.md

Codex CLI는 터미널에서 동작하는 OpenAI의 AI 코딩 에이전트다. macOS와 Linux용 공식 스탠드얼론 설치 스크립트는 `curl -fsSL https://chatgpt.com/codex/install.sh | sh`이며, npm(`npm i -g @openai/codex`)과 Homebrew 설치도 사용할 수 있다(공식 문서 확인 2026-07-15). 실행은 `codex`. 인증은 ChatGPT 계정 또는 OpenAI API 키를 사용한다. 제어 표면은 세 축으로 나뉜다 — 세션 안에서 즉시 쓰는 슬래시 명령, 반복 작업을 캡슐화하는 스킬, 프로젝트 규칙을 고정하는 AGENTS.md.

## 슬래시 명령

### 작업 평가 (개발 루프의 핵심)

- **/plan** — 수정 전에 접근법과 변경 전략을 먼저 세운다. 구조 변경, 리팩터링에 유용
- **/review** — 현재 워크트리의 품질 문제와 예기치 않은 부작용을 점검
- **/diff** — Git 기반 변경 표시 (staged, unstaged, untracked)

### 제어, 설정

- **/permissions** — 승인 정책 조정 (작업 민감도에 맞춰)
- **/agent** — 에이전트 스레드, 서브에이전트 관리
- **/model** — 모델 전환, **/fast** — 속도 우선 모드 토글, **/personality** — 응답 스타일(friendly, pragmatic, none)
- **/status** — 활성 모델, 승인 정책, 쓰기 가능 루트, 토큰 사용량
- **/debug-config** — 실제 적용된 설정 진단, **/experimental** — 실험 기능
- **/mcp** — 현재 세션의 MCP 도구, **/apps** — 연결된 앱, 커넥터 (`$app-slug`로 접근)

### 세션 관리

- **/new** (CLI 유지한 채 새 대화), **/clear** (터미널, 히스토리 클리어), **/compact** (긴 대화 요약으로 컨텍스트 축소)
- **/archive** (현재 세션 transcript를 보존한 채 archive하고 종료), **/delete** (현재 transcript와 하위 세션을 영구 삭제하고 종료)
- **/ps** — 백그라운드 터미널 상태와 최근 출력, **/statusline** — 하단 상태바 커스터마이즈
- **/mention** — 특정 파일, 디렉토리를 컨텍스트에 명시 추가
- **/fork** — 대안 접근을 위해 현재 대화 분기, **/resume** — 이전 대화 복원
- **/copy** (최근 출력 클립보드 복사), **/logout**, **/feedback**, **/quit** 또는 **/exit**

## 스킬 시스템

스킬은 재사용 가능한 작업 단위(SKILL.md 폴더)다. 포맷과 동작 원리는 [[Agent-Skills]]. Codex 고유 사항만 정리하면.

- **발견 경로**: `.agents/skills`(레포, 여러 레벨), `$HOME/.agents/skills`(유저), `/etc/codex/skills`(admin), 번들 시스템 스킬
- **호출**: 명시는 `/skills` 또는 `$스킬이름`, 암묵은 description 매칭 자동 트리거
- **시스템 스킬**: openai-docs(공식 문서 참조), skill-creator(자체 스킬 스캐폴딩), skill-installer(선별된 스킬 설치). 개인용은 `$HOME/.agents/skills`, 팀 공유용은 레포의 `.agents/skills`에 두고 널리 배포할 때는 plugin으로 패키징한다
- **추천 스킬**: figma, figma-implement-design, playwright, playwright-interactive, gh-address-comments, gh-fix-ci, linear, pdf, vercel-deploy

## AGENTS.md

공통 작성법은 [[Agent-Repository-Instructions|AGENTS.md 작성과 운영]], 초기 발견 경로와 호스트 차이는 [[Agent-Repository-Instructions-Hosts|호스트별 적용]]에서 다룬다.

프로젝트 지침 파일. 전역, 프로젝트, 디렉토리별로 **계층 적용**되어 대상에 가까운 파일 규칙이 우선한다. 담을 내용은 레포 구조, 빌드와 테스트 절차, PR 기대사항, 금지 행위, 완료 기준. `/init`으로 초기 생성한다.

Claude Code의 CLAUDE.md에 대응하며, 성격은 강제가 아닌 **권장(advisory) 계층**이다 — 반드시 실행돼야 하는 동작은 권한 정책이나 훅으로 강제한다. 권장과 강제의 분리는 [[Context-Engineering]] 참조.

## 고급 기능

- **셸, 에디터**: `!명령`(셸 직접 실행), Ctrl+G(외부 에디터로 프롬프트 작성), Ctrl+L(화면 클리어, 대화 보존), Ctrl+C(현재 작업 중단)
- **비대화형 모드**: `codex exec`로 스크립트 자동화 — CI, 파이프라인에서 무인 실행. rust-v0.169.0(2026-11-13 릴리스 노트, 버그 수정 분류)부터 `codex exec`는 신뢰하지 않은 디렉터리에서 `--sandbox workspace-write`를 줘도 프로젝트 설정과 MCP 서버를 끈 채 돈다. 프로젝트 신뢰는 `codex exec`나 `codex review`에 `--trust`를 줘 명시적으로 저장한다. 샌드박스 쓰기 권한과 프로젝트 신뢰는 별개 설정이므로, CI에서 프로젝트 설정이나 MCP가 빠지면 신뢰 상태를 먼저 보고, `--trust`는 신뢰할 저장소인지 판단한 뒤에만 붙인다(운영 제안). 같은 릴리스는 공유 app server가 보고하지 않은 MCP 서버를 터미널이 계속 기다리던 문제도 고쳤다. 신뢰를 저장하는 위치와 이전 버전의 동작은 릴리스 노트에 없다
- **MCP**: 외부 도구와 컨텍스트를 연결하는 계층. 외부 리소스를 소비하는 것과 Codex 자신을 다른 MCP 클라이언트의 도구로 노출하는 것 양방향. 상세는 [[MCP]]
- **클라우드 환경의 사설망 연결**: Codex cloud task를 Tailscale로 사설 서비스에 연결할 때의 키 설정과 노출 범위는 [[VPN-and-Private-Network#클라우드 코딩 에이전트를 tailnet에 붙일 때|VPN과 사설 네트워크]]에서 다룬다.

## 세션 저장소 운영

`CODEX_HOME`은 Codex 로컬 상태의 루트이며 기본 경로는 `~/.codex`다. 세션 transcript는 `$CODEX_HOME/sessions`, archive된 세션은 `$CODEX_HOME/archived_sessions`에 저장된다. transcript에는 대화, 도구 입출력, 경로처럼 민감할 수 있는 정보가 들어갈 수 있으므로 운영 데이터로 취급한다.

### 보존, 정리와 일회성 실행

- `codex archive SESSION`은 세션 선택기에서 숨기되 transcript를 보존한다. `codex delete SESSION`은 저장된 transcript와 하위 세션을 영구 제거한다. 두 동작을 같은 정리 수단으로 취급하지 않는다.
- 일회성 자동화에서 transcript 보존이 필요 없으면 `codex exec --ephemeral "작업"`을 사용한다. 이 옵션은 session rollout 파일을 디스크에 저장하지 않는다.
- 파일 시스템에서 JSONL을 직접 지우는 절차를 일반 운영책으로 두지 않는다. 저장된 세션은 재개와 조사에 필요할 수 있고, 실행 중인 writer가 있을 수 있다.

### Subagent 컨텍스트 범위

- subagent가 부모 대화 전체를 필요로 하지 않으면 `fork_turns: "none"`으로 시작한다. 최근 제약만 필요하면 `fork_turns: "3"`처럼 필요한 턴 수로 제한한다.
- `fork_turns`를 생략하면 전체 부모 이력이 전달될 수 있다. 긴 resume 세션에서 반복 subagent를 만들 때는 전달 범위를 명시해 child의 초기 컨텍스트와 저장 상태를 불필요하게 키우지 않는다.
- 이 제한은 상태와 입력 범위를 줄이는 완화책이다. 특정 session-store 결함의 원인이나 수정 여부를 증명하지는 않는다.

### 공개 이슈의 관측과 불확실성

2026-07-24에 확인한 `openai/codex#34061`은 Open 상태였다. 이슈 작성자는 하나의 resume된 부모 세션이 2,393개 child session 파일과 약 731.5 GiB의 논리 크기를 만들었다고 보고했다. 이는 공개 사례의 관측 근거이며 모든 환경에서 재현되는 수치가 아니다.

- **관측된 현상**: 원 보고와 독립 재현에서는 legacy history의 전체 이력 fork가 child 파일 앞부분에 물리적으로 복제됐다. 한 재현에서는 child 고유 작업 전 prefix가 파일 레코드와 바이트의 99.72%를 차지했다. 큰 `compacted`, tool output과 인라인 이미지의 반복 저장도 사례별 증폭 요인으로 관측됐다.
- **확인 경계**: 현재 V2 스키마에서 `fork_turns` 생략은 `"all"`이며 공개 소스 경로 분석도 전체 이력 materialization을 뒷받침한다. 다만 이슈가 Open 상태인 동안에는 OpenAI 유지보수자가 확정한 전체 RCA, 영향 버전과 수정 완료 여부로 확대하지 않는다.

### 개인정보를 보존하는 진단

- 전체 세션 디렉터리의 용량과 파일 수, 날짜별 증가량처럼 내용 없는 집계부터 확인한다.
- 필요할 때도 첫 `session_meta`의 CLI 버전, originator, source, history mode처럼 최소 metadata만 추출하고 사용자명과 경로는 가린다.
- 전체 JSONL, 프롬프트, 도구 인자와 결과를 외부 이슈에 첨부하지 않는다. 공유 전에는 민감 정보와 재개에 필요한 이력을 분리해 검토한다.

## Codex SDK와 구독 인증

`@openai/codex-sdk`(TypeScript, Node.js 18 이상, 서버 측 사용)는 애플리케이션에서 로컬 Codex 스레드를 시작하고 이어 가거나 재개하게 해 준다. Python SDK(`openai-codex`)는 로컬 app-server를 JSON-RPC로 제어한다. SDK는 파일에 저장된 Codex 로그인을 재사용할 수 있어서, `codex login`으로 ChatGPT 계정에 로그인해 두면 API 키 없이 플랜 한도 안에서 호출하는 구성이 가능하다. API 키 인증은 표준 API 요금으로 과금된다(공식 문서 확인 2026-09-29).

앱 백엔드의 LLM 호출을 이 방식으로 바꿔 종량제 비용을 없앴다는 사례가 있지만, 다음 이유로 서비스 백엔드에는 권장하지 않는다.

- **공식 권장과 다르다**: 공식 문서는 자동화와 CI의 기본 인증을 API 키로 두고, ChatGPT 계정 인증은 그 계정으로 돌아야 하는 신뢰된 러너에 한정한 고급 경로로 안내한다. 신뢰할 수 없거나 공개된 환경에 Codex 실행을 노출하지 말라고도 한다
- **자격 증명 관리 부담**: `~/.codex/auth.json`(또는 OS 자격 증명 저장소)은 access token이 든 비밀번호급 정보다. 사용 중에는 Codex가 토큰을 자동 갱신하지만, 갱신된 파일을 보존하지 못하거나 로그인이 끊기면 401과 재로그인이 필요해질 수 있다(사용자 보고)
- **약관 적합성 미확인**: 개인 구독을 여러 사용자의 요청을 처리하는 서비스 백엔드에 연결해도 된다는 근거를 공식 문서에서 찾지 못했다. OpenAI가 이 사용을 허용했다는 주장은 확인되지 않았고, 정책이 바뀌면 차단될 수 있다. 서비스 트래픽에는 API 키를, ChatGPT Enterprise 워크스페이스의 신뢰된 자동화에는 관리자가 허용한 Codex access token처럼 문서화된 방식을 쓴다

## 구독 요금과 속도 모드의 사용량

이 절은 2026-10-06 공식 Pricing과 Speed 문서를 대조했고, 2026-11-17 GPT-6.2 출시로 바뀐 배수와 속도를 2026-11-21 같은 문서로 다시 대조했다. 다른 절의 검증 날짜를 갱신하거나 개인 계정의 적용 상태를 확인한 것은 아니다.

- Pro는 월 $100, $200, $500 요금제를 제공한다. GPT-6 Astra와 GPT-6.1 Sol의 Ultrafast는 Pro $500과 조건을 충족하는 Enterprise, Edu에서 사용할 수 있다. GPT-6.2의 Ultrafast는 Pro $200에서 Sol만, Pro $500에서 Astra와 Sol 모두 쓸 수 있고, Enterprise와 Edu는 소유자가 켜야 한다.
- ChatGPT Work와 Codex는 사용량을 공유한다. API 키 인증은 별도 API 토큰 요금을 사용하므로 구독 크레딧 배수를 적용하지 않는다.
- 같은 모델의 Standard를 기준으로 포함 사용량과 구매 크레딧의 차감 배수는 다르다.

| 속도 모드 | 구독 포함 사용량 차감 | 구매 크레딧과 Enterprise 종량제 차감 |
|---|---|---|
| Fast(GPT-6.2 Astra, Sol) | 2배 | 2배 |
| Fast(GPT-6.1, GPT-6 계열) | 2.5배 | 2배 |
| Ultrafast(GPT-6.2 Astra, Sol) | 6배 | 3배(2027-02-28까지), 2027-03-01부터 6배 |
| Ultrafast(GPT-6 Astra, GPT-6.1 Sol) | 8배 | 6배 |

이 배수는 과금 기준이며 작업 완료 속도의 배수가 아니다. 문서의 속도 주장은 Standard 대비 토큰 생성 속도 비교로, GPT-6 Astra Ultrafast는 Codex에서 최대 8배, GPT-6.2 Astra와 Sol의 Ultrafast는 최대 4.5배, GPT-6.2 Astra의 Fast는 약 1.5배다. Pro $500에서는 포함 사용량을 먼저 쓰고 소진 뒤 사용 가능한 크레딧을 쓴다. 다른 셀프서비스 플랜은 추가 크레딧 구매만으로 Ultrafast 접근 권한을 얻지 못한다. Enterprise는 관리자 허용이 필요하며 미국 밖 추론 상주를 요구하는 워크스페이스는 대상이 아니다.

계정별 남은 한도와 초기화 시각은 사용량 대시보드나 CLI의 `/status`로 확인한다. 월 가격이나 토큰 단가만으로 실행 가능한 작업 수를 환산하지 않는다.

### 한도 변경 공지는 적용일과 계정 상태를 따로 확인한다

2026-11-02 공식 Pricing 문서는 모델, 문맥, 추론, 도구, 검색과 캐시가 사용량에 영향을 준다고 설명한다. 로컬 메시지와 클라우드 채팅은 플랜 사용량을 공유하며 주간 한도도 적용될 수 있다. 실제 잔량과 초기화는 사용량 대시보드에서 확인한다. 메시지 수를 고정 토큰 예산이나 API 크레딧으로 환산하지 않는다.

확인 후보로 남기는 제공 자료는 두 가지다. 2026-10-30 GeekNews 알림은 Pro 100/200/500과 Business Premium의 한도 2배 확대, Pro 200 축소 철회와 dot 한도 분리 유지를 전한다. 2026-11-02 알림은 12월부터 Plus/Pro/Business의 ChatGPT와 Codex 통합, Instant 제외와 Settings > Usage 확인을 전한다. 이번 공식 문서 조회만으로 두 공지의 정확한 발표 원문, 적용일과 모든 예외를 확인하지 못했다. 확정 정책이나 이 계정의 증액 완료로 사용하지 않는다.

후속 확인은 날짜가 있는 공식 공지와 플랜별 범위를 확보하고, 현재 Pricing의 공유 범위와 12월 변경 대상을 비교하는 것이다. 기존 Work/Codex 공유와 새로 예고된 ChatGPT 전체 통합을 같은 사건으로 합치지 않는다.

## App vs CLI

- **ChatGPT 데스크톱 앱의 Codex**(2026-07-09 이전 Codex 앱): 병렬 작업 관리와 시각적 Git 워크플로우 조율에 강함
- **Codex CLI**: 명령 수준 정밀 제어와 스킬 기반 작업에 강함
- **휴대폰 원격 연결**: 2026-10-12 공식 문서 기준, ChatGPT 데스크톱 앱(macOS, Windows)의 Settings > Connections > Control this Mac or PC에서 QR 코드로 휴대폰을 짝지으면 휴대폰의 ChatGPT 앱에서 그 호스트의 Codex 채팅을 시작하거나 이어 가고, 명령 승인과 diff 검토를 할 수 있다. 파일, 셸 명령, MCP 서버와 스킬은 호스트의 것을 쓰므로 호스트가 잠들거나 네트워크가 끊기거나 앱을 닫으면 원격 접근도 멈춘다. 설정은 데스크톱 앱에서 시작하며 CLI나 IDE 확장에서는 할 수 없고(2026-11-21 같은 문서 재확인), 워크스페이스에서는 관리자가 Remote Control 접근을 켜야 할 수 있다. 반면 같은 날 CLI 명령 문서는 `codex remote-control start`로 원격 제어를 켠 로컬 app-server 데몬을 띄우고 `codex remote-control pair`로 짧게 유효한 수동 페어링 코드를 만든다고 적는다. 릴리스 노트상 이 명령은 0.130.0(2026-05-08), `pair`는 0.143.0(2026-07-08), 기기 페어링 코드를 보여 주는 TUI의 `/rc`와 `/remote`는 0.171.0(2026-11-20)에 들어왔고, 2026-11-17 발표도 데스크톱 앱 없이 CLI로 하네스를 띄워 휴대폰으로 붙는 경로를 소개했다. 휴대폰 앱과 CLI로 띄운 호스트를 짝짓는 전체 흐름을 한 문서가 설명하지는 않으므로, 두 문서가 다르다는 점을 두고 설치한 버전과 계정에서 확인한다. Claude Code의 대응 방식은 [[Claude-Code-Customization#원격 제어 — 실행 위치 분리|원격 제어]]를 본다

## 제품 형태의 변화 — 클라우드 비동기 에이전트에서 로컬 엔진과 데스크톱 앱으로

모델이 한 번에 감당하는 작업 길이가 늘 때마다 맞는 인터페이스가 달라진다. 한 줄 완성에는 자동 완성, 수십 초의 추론에는 편집기 옆 대화가 맞고, 한 시간짜리 작업은 여러 에이전트에 일을 맡기고 결과를 검토하는 형태를 요구한다(개발 팀 인터뷰 기반 보도의 해석).

- **클라우드 비동기 에이전트의 마찰:** 2025-05-16 출시한 클라우드 에이전트는 코드베이스를 격리된 클라우드 환경에 복사해 수정, 테스트와 린트를 실행한 뒤 요약, 변경 내역과 PR 생성 버튼을 돌려줬다. 외부 사용자는 인증 정보, 권한, 설정과 패키지를 클라우드에 다시 꾸려야 했고, 작업 중 방향을 바꿀 수 없었으며 후속 요청도 새 클라우드 컴퓨터에서 시작했다. 표준화된 사내 개발 환경이 이 마찰을 가려 내부 성공이 외부 제품 적합성으로 이어지지 않았다(보도 기준). 사내에서 잘 쓰인다는 신호와 외부 사용자의 환경 준비 비용은 따로 측정한다(운영 제안).
- **엔진과 인터페이스의 분리:** 2025-05-30 공식 GitHub 공지는 TypeScript CLI를 Rust로 다시 쓰는 이유로 Node 없이 설치, 리눅스 샌드박스 같은 네이티브 보안 바인딩, 가비지 컬렉션 없는 메모리 사용과 다른 언어에서 에이전트를 확장할 wire protocol을 들었다. 파일 읽기와 명령 실행을 맡는 에이전트 핵심을 터미널 UI와 떼어 놓으면 같은 엔진을 편집기 확장, 데스크톱과 클라우드에 다시 쓸 수 있다.
- **코드 편집기 없는 데스크톱 앱:** Codex 앱은 2026-02-02 macOS로 출시돼 병렬 프로젝트 채팅, Git 검토, worktree, 스킬과 예약 작업을 묶었고, 2026-07-09 ChatGPT 데스크톱 앱(macOS, Windows)에 합쳐졌다(공식 What's new 기준). 첫 설계는 내장 코드 편집기를 일부러 빼고 수정을 에이전트에게 요청하거나 인라인 코멘트로 남기게 했다(보도 기준). 합쳐진 뒤의 공식 안내는 diff 안의 인라인 편집을 기능으로 든다.

## 실전 패턴

- 큰 수정 전에 /plan으로 작업 단위를 정리한다
- 구현 직후 /review로 품질을 검증하고, /review와 /diff를 함께 써 변경 전체를 평가한다
- 반복 작업은 프롬프트 재입력 대신 스킬로 캡슐화한다
- AGENTS.md로 일관된 프로젝트 동작을 확립한다
- 작업 민감도에 맞춰 /permissions를 설정한다
- 긴 세션에선 /status로 토큰 사용량을 주기적으로 확인한다

## 면접 체크포인트

- 작업 평가 3종(/plan, /review, /diff)의 역할과 개발 루프 안의 배치
- 반복 작업을 스킬로 캡슐화하는 이유, 시스템 스킬(skill-installer로 공식 스킬 확장)
- AGENTS.md의 계층 적용과 CLAUDE.md 대응 관계 (권장 계층, 강제는 권한/훅)
- 비대화형 `codex exec`로 CI 자동화가 가능한 점
- Codex SDK를 서비스 백엔드에 붙일 때 ChatGPT 구독 인증 대신 API 키를 기본으로 두는 이유
- App vs CLI 선택 기준 (병렬, 시각 vs 명령 정밀, 스킬)
- 클라우드 비동기 에이전트가 외부 사용자에게 마찰이 컸던 이유와 에이전트 엔진을 UI에서 분리하는 이점

## 출처

- [Codex Pricing — OpenAI](https://learn.chatgpt.com/docs/pricing)
- [What's new — OpenAI](https://learn.chatgpt.com/docs/whats-new) — 2026-02-02 Codex 앱 macOS 출시와 2026-07-09 ChatGPT 데스크톱 앱 통합, 통합 뒤의 diff 인라인 편집을 2026-10-27 대조. 2026-10-28 통합 안내와 App vs CLI 명칭을 부분 재대조
- [Codex CLI is Going Native — GitHub Discussions, openai/codex](https://github.com/openai/codex/discussions/1174) — 2025-05-30, Rust 재작성의 이유를 2026-10-27 대조
- [How Codex Happened — Every, Dan Shipper](https://every.to/p/how-codex-happened) — 2026-10, 개발 팀 6명 인터뷰 기반 보도. 클라우드 에이전트의 마찰, 편집기 없는 앱 설계와 제품 형태의 해석을 2026-10-27 원문 대조. 사용자 수는 공식 자료로 확인하지 못해 쓰지 않음
- [Codex는 어떻게 탄생했나 — GeekNews](https://news.hada.io/topic?id=36004) — 학습 계기
- [Codex Speed — OpenAI](https://learn.chatgpt.com/docs/agent-configuration/speed) — 2026-11-21 GPT-6.2와 GPT-6 Astra의 속도 배수, Pricing의 차감 배수와 [GPT-6.2 출시 안내](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol)의 플랜별 Ultrafast 대상 대조
- [Remote connections — OpenAI](https://learn.chatgpt.com/docs/remote-connections) — 2026-10-12 휴대폰 연결 설정, 호스트가 제공하는 실행 환경과 연결이 끊기는 조건을 대조했다. 2026-11-21 CLI와 IDE 확장에서 설정할 수 없다는 문구를 다시 확인
- [Developer commands — OpenAI](https://learn.chatgpt.com/docs/developer-commands) — 2026-11-21 `codex remote-control`의 start, stop, pair 설명 대조. 도입 버전은 [openai/codex 릴리스](https://github.com/openai/codex/releases)의 rust-v0.130.0, 0.143.0, 0.171.0 항목으로 확인
- [rust-v0.169.0 — GitHub Releases, openai/codex](https://github.com/openai/codex/releases/tag/rust-v0.169.0) — 2026-11-13, 비신뢰 디렉터리의 `codex exec`, `--trust`와 MCP 대기 수정을 2026-12-01 대조
- [Codex 환경 변수와 스탠드얼론 설치 스크립트 — OpenAI](https://learn.chatgpt.com/docs/config-file/environment-variables.md)
- [스킬 빌드하기 — OpenAI](https://learn.chatgpt.com/ko-KR/docs/build-skills)
- [OpenAI Skills — 추천 스킬 목록 변경](https://github.com/openai/skills/commit/fdf90d652aea00d3fa57803a348744b1d7670fcb)
- [Codex Manual — OpenAI](https://developers.openai.com/codex/codex-manual.md)
- [Insane Codex Disk Usage from Subagents, Issue #34061 — openai/codex](https://github.com/openai/codex/issues/34061)
- [Codex CLI의 Subagent 세션 로그가 수백 GB까지 증가해 디스크를 소진하는 문제 — GeekNews](https://news.hada.io/topic?id=31618)
- [코덱스 Codex CLI 커맨드 스킬 완벽가이드 — Litmers](https://litmers.com/blog/%EC%BD%94%EB%8D%B1%EC%8A%A4-codex-cli-%EC%BB%A4%EB%A7%A8%EB%93%9C-%EC%8A%A4%ED%82%AC-%EC%99%84%EB%B2%BD%EA%B0%80%EC%9D%B4%EB%93%9C)
- [Codex Docs — OpenAI](https://developers.openai.com/codex)
- [Codex SDK — OpenAI](https://learn.chatgpt.com/docs/codex-sdk)
- [Codex Authentication — OpenAI](https://learn.chatgpt.com/docs/auth)
- [Codex Non-interactive mode, Use API key auth — OpenAI](https://learn.chatgpt.com/docs/non-interactive-mode#use-api-key-auth)
- [Codex SDK로 구독 인증 연결 사례 — Threads, ssssssssoka](https://www.threads.com/@ssssssssoka/post/DYFceHHmF91)

- [OpenAI, Pricing: What are the usage limits for my plan?](https://learn.chatgpt.com/docs/pricing#what-are-the-usage-limits-for-my-plan) — 2026-11-02 사용량 영향 요인과 현재 공유 범위 부분 대조.
- 사용자 제공 GeekNews 알림(2026-10-30 12:09, 2026-11-02 09:50) — 한도 확대와 12월 통합의 발표 원문 및 계정 적용 상태 미확인.

## 관련 문서

- [[Agent-Skills|에이전트 스킬 (SKILL.md 포맷, Claude vs Codex 비교, 스킬 vs 훅)]]
- [[MCP|MCP (외부 경계 확장)]]
- [[Claude-Code-Fundamentals|Claude Code 기초 (CLAUDE.md, 권한 모드 — 대응 개념)]]
- [[Context-Engineering|컨텍스트 엔지니어링 (AGENTS.md = 권장 계층)]]
- [[Claude-Code-Config-Permissions|Claude Code 설정과 권한 (승인 정책 대응)]]
- [[AI-Coding-Agent-Usage-Telemetry|AI 코딩 에이전트 사용량 텔레메트리 (세션 기록 집계와 개인정보 경계)]]
