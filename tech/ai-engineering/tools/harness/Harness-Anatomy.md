---
tags: [ai, harness, architecture]
status: done
verified_at: 2026-09-16
category: "AI엔지니어링(AIEngineering)"
aliases: ["Harness Anatomy", "하네스 구성도", "에이전트 = 모델 + 하네스", "ClawDOS"]
---

# 하네스 구성도 (Harness Anatomy)

코딩 에이전트는 모델 하나가 아니라 모델과 그것을 감싸는 코드의 합이다. 이 문서는 그 감싸는 코드가 어떤 블록으로 이뤄지고 각 블록이 런타임의 어디에 앉는지를 지도로 둔다. 무엇을 점검할지의 프레임은 [[Harness-Engineering]]의 5축, 어디에 게이트를 걸지는 [[Harness-Gate-Placement]], 얼마나 쌓을지는 [[Harness-Adoption-Ladder]]가 맡는다.

## 모델은 엔진, 하네스는 나머지 차량 전부

| 자동차 부품 | 대응하는 하네스 요소 |
|---|---|
| 엔진 | 모델 - 지능과 동력 |
| 핸들 | 방향 - 프롬프트, 계획, 제약 |
| 브레이크 | 안전 - 권한, 차단 훅, 가드레일 |
| 변속기 | 실행 - 도구 호출과 오케스트레이션 |
| 계기판 | 관찰 - 로그, 상태, 피드백 |

엔진이 좋아도 핸들과 브레이크와 바퀴가 없으면 도로에 나갈 수 없다. 하네스 엔지니어링은 엔진을 개조하는 일이 아니라 차량을 설계하는 일이다.

같은 구분을 두뇌와 외골격으로 비유하기도 한다. OpenAI의 최고인사책임자는 2026-11 한 투자사 행사에서 모델을 두뇌로, Codex나 Claude Code 같은 하네스를 스킬, 도구와 여러 에이전트에 걸쳐 맥락을 유지하는 런타임을 갖춘 외골격으로 보고, 그 위에 비서와 전문 에이전트 같은 구현체를 두는 그림을 그렸다(진행자의 정리 글 기준). 같은 자리의 조직 변화 발언은 [[AI-Anxiety-and-FOMO#초보 상태를 견디는 것도 연습 대상이다|모두가 주니어라는 주장]]에 있다.

## 다섯 개의 손잡이

에이전트를 쓸 때 이미 매번 만나는 다섯 가지가 곧 하네스다. 새로 만드는 게 아니라 의도적으로 조정하는 대상이다.

| 요소 | 의미 | Claude Code에서의 접점 |
|---|---|---|
| Tools | 파일 읽기와 명령 실행 | Read, Bash 같은 도구 집합 |
| Knowledge | 규칙과 도메인 지식 | CLAUDE.md, 스킬 |
| Observation | 결과 관찰 | 테스트 출력, 로그 |
| Action | 코드 변경 | Edit, 커밋 |
| Permissions | 안전 경계 | 권한 설정, 훅 |

## 런타임 블록 지도

아래는 발표에서 제시한 구성도를 정리한 것이다. 블록 이름은 이 지도의 표기이고 기계적 근거가 있는 것은 각 행의 접점 열에 적었다.

| 블록 | 하는 일 | 접점 |
|---|---|---|
| 인터페이스 계층 | 사용자와 CI가 하네스와 만나는 면 | 대화형과 헤드리스가 같은 코어를 쓴다 |
| 컨텍스트 조립 | 이번 턴에 모델이 볼 것을 고른다 | 시스템 프롬프트, CLAUDE.md, 스킬 로딩 |
| 제너레이터 | 모델을 호출해 다음 행동을 만든다 | 하네스에서 유일하게 모델을 부르는 지점 |
| 사전 훅 | 실행 전 검사, 위반이면 차단 | `PreToolUse` |
| 권한 게이트 | 허용, 확인, 금지 판정 | `permissions`와 권한 모드 |
| 도구 실행 | 의도를 실제 행동으로 바꾼다 | 파일시스템, 셸, Git |
| 사후 훅 | 실행 후 포맷과 린트 검사 | `PostToolUse` |
| 이밸류에이터 | 결과가 맞는지 판정하고 실패를 피드백 | 테스트, 채점 스크립트, 검증 서브에이전트 |
| 관찰 기록 | 결과를 다음 턴의 입력으로 되돌린다 | 도구 결과가 대화에 붙는 지점 |

루프 전체를 가로지르는 층이 셋 더 있다.

- **루프 가드**: 최대 턴, 토큰 예산, 같은 도구 호출의 반복 감지, 컴팩션 트리거. 모델의 판단과 별개로 종료를 강제한다. Claude Code의 `--max-turns`는 에이전트 턴 수를 제한하고 한도에 닿으면 오류로 종료하며 공식 문서 기준 print 모드에서만 적용된다. 루프 설계 자체는 [[Agent-Loop-Engineering]].
- **확장 계층**: MCP 서버, 스킬과 커맨드, 서브에이전트, 플러그인을 꽂는 자리. 문법과 예산은 [[Claude-Code-Extension-Reference]].
- **세션, 상태, 관측성**: resume, 체크포인트와 롤백, 도구 호출 트레이스, 토큰 회계, 감사 로그. 모든 턴을 기록하고 되돌리는 지점.

### 상태 복구와 외부 작업의 중복 방지는 별도다

2026-10-09 LangGraph와 Temporal 공식 문서로 대조한 실행 경계다. 체크포인트가 있어도 외부 시스템의 변경이 정확히 한 번만 발생한다고 보장되지는 않는다.

- **저장 위치:** LangGraph의 `InMemorySaver`는 프로세스 재시작 시 상태를 잃는다. 재시작을 견뎌야 하는 작업에는 영속 checkpointer를 사용한다.
- **재개 지점:** LangGraph Functional API는 멈춘 코드 줄에서 이어지는 방식이 아니다. `entrypoint`부터 다시 실행하면서 완료되어 저장된 task 결과를 복원한다. API 호출과 파일 쓰기 같은 부수효과는 task로 분리한다.
- **미완료 작업:** 시작했지만 완료되지 않은 task는 재개 시 다시 실행될 수 있다. 외부 변경이 끝난 직후 결과 기록 전에 실패하는 경우도 고려해, 같은 논리 작업의 멱등성 키나 기존 결과 조회로 중복을 막는다.
- **완료 기록과 실제 실행:** Temporal도 재시도를 허용한 Activity의 완료 관측은 한 번이어도 실제 실행과 부분 실행은 여러 번 발생할 수 있다고 설명한다. 워크플로우 엔진 채택만으로 결제와 발송의 중복 방지가 완성되지는 않는다.

복구 시험에서는 외부 작업 직후, 완료 기록 직전에 프로세스를 중단하는 경우를 포함한다. 재개 성공뿐 아니라 외부 변경 횟수를 확인한다. 이는 위 실행 경계를 확인하기 위한 시험 제안이며 실제 장애 시험 결과는 아니다.

## 하네스 경계 밖에 있는 것

구성도에서 점선으로 그려지는 세 상자는 하네스가 빌려 쓰거나 하네스를 바깥에서 검증하는 대상이다.

| 바깥 상자 | 관계 |
|---|---|
| 모델 | 제너레이터가 호출하는 대상. Claude API, 다른 벤더 API, 로컬 추론 서버 |
| 실행 환경 | 도구 실행이 닿는 대상. 파일시스템, 셸, Git, 샌드박스 안의 네트워크 |
| 평가 하네스 | 런타임 밖에서 하네스 자체를 회귀 검증. 골든셋과 채점 스크립트 |

모델과 독립적으로 관리하는 도구, 권한, 업무 맥락과 평가 기준은 하네스에 남길 수 있다. 다만 모델 교체가 제너레이터 한 곳의 변경만으로 끝난다는 보장은 없다. 교체 경계를 설계하고 품질 변화를 [[Evaluation-Driven-Development|평가 하네스]]에서 확인한다.

### 모델, 하네스와 업무 맥락의 분리

2026-03-04 공개 대담에서 제시된 설계 방향은 하네스뿐 아니라 컨텍스트 계층도 특정 모델에 결합하지 않는 것이다(2026-10-22 Microsoft 공식 대담록 확인). 이는 분리를 지향하는 설계 원칙이며 모델 간 자동 호환 보장이 아니다.

적용 제안: 업무 자료와 상태, 도구 실행 권한, 모델 호출 어댑터를 나누고, 모델을 바꾼 뒤 도구 인자, 결과 처리와 업무 합격 조건을 다시 확인한다. 같은 평가 과제로 성공률과 비용을 비교하는 방법은 [[Harness-Component-Evaluation|하네스 구성요소 평가]]를 따른다. 고객 관계와 업무 데이터가 사업 가치로 남는 조건은 [[AI-Commoditization-Differentiation|AI 범용화와 사업 차별화]]에서 다룬다.

## 겉모습은 넷, 코어는 하나

터미널 TUI, IDE 확장, 헤드리스 실행, SDK와 앱서버는 입구가 다를 뿐 같은 코어로 수렴한다. 코어는 컨텍스트 조립, 에이전트 루프, 평가와 제어 셋이다. 입구와 바깥(모델 API, 샌드박스와 셸, MCP 서버)은 갈아 끼우는 부분이고 가운데가 팀이 만드는 부분이다. 그래서 한 도구에서 익힌 구조는 도구를 바꿔도 대부분 옮겨간다.

## 가장 작은 하네스로 본 코어: ClawDOS

코어가 무엇인지는 하네스를 극단적으로 작은 장비에 올린 사례에서 드러난다. 2026-11-25 확인한 공개 저장소 README 기준, ClawDOS는 4.77MHz 8088, 640KB RAM과 CGA를 갖춘 IBM PC XT에서 도는 Claude 코딩 에이전트다(GPL-3.0 이상, 저장소 코드 전부를 Claude가 썼다고 적는다).

- **코어는 장비 안에 있다:** 176KB의 `HARNESS.EXE`가 Messages API 요청을 쓰고, 스트리밍 응답(SSE와 JSON)을 해석하고, 도구 18개를 실행하고, 대화를 API의 메시지 형식 그대로 디스크에 남긴다. 도구는 파일 조회와 변경, DOS 프로그램 실행(한 번에 명령 12개까지, 요청하면 화면 캡처), 메모리와 I/O 포트 읽기 쓰기, 스피커와 텍스트 아트, 기억 관리로 나뉜다. 매 왕복의 첫 토큰 시간, 업로드 크기, 토큰 수와 캐시 읽기는 로그 파일에 남는다.
- **암호화와 키는 밖으로 뺄 수 있다:** 8088이 감당하지 못하는 TLS는 다른 컴퓨터의 중계(tunnel)가 맡고 PC는 평문 HTTP로 중계에 붙는다. 중계가 API 키를 쥐면 키가 PC 디스크에 남지 않는다. 에이전트 밖 프록시가 자격 증명을 끼우는 [[Always-On-Agent-Architecture#권한|상시 실행 에이전트의 권한 구성]]과 같은 배치다. 대신 PC와 중계 사이는 암호화되지 않으므로 같은 신뢰 구역 안에 둔다(적용 제안).
- **상태를 남기면 하네스가 자리를 비킬 수 있다:** 컴파일할 때는 상태를 저장하고 메모리에서 빠져 Turbo C가 약 450KB를 쓰게 한 뒤 프로그램 출력을 들고 같은 대화로 돌아온다(하네스가 남아 있으면 프로그램 몫은 약 200KB). 전원 스위치로 끊긴 대화도 다시 연다. 위 세션, 상태 층이 재개의 전제라는 점을 보여 준다.
- **첫 요청 뒤에는 새 내용만 올린다:** README는 시스템 프롬프트와 도구 정의를 API가 캐시한다는 것과, 대화의 첫 요청 뒤에는 새 내용만 올려 도구 결과 하나가 약 500바이트로 올라간다는 것을 나란히 적는다. 프롬프트 캐싱만으로는 매 턴의 업로드가 줄지 않는다([[LLM-Prompt-Caching|프롬프트 캐싱]]). 업로드를 줄이는 것은 별도 설정인 message threads이며, 저장소의 API 문서는 이 설정(`threads 1`, 베타)을 켜면 이후 요청이 새 내용만 보낸다고 적는다. 설정이 없으면 꺼져 있고 배포된 설정 파일의 Anthropic 항목이 이를 켠다. 끊긴 연결과 과부하 응답은 재시도하고 턴을 이어 간다.
- **기억과 스킬은 평문 파일이다:** 기억(`C:\MEMORY`)과 함께 배포되는 스킬 안내서 모두 매 대화의 시스템 프롬프트에 목록만 들어가고 과업에 맞을 때 읽는다. [[Agent-Skills|에이전트 스킬]]의 점진적 공개와 같은 방식이다.
- **권한 게이트:** 기본으로 켜진 safe mode가 파일, 메모리, 포트를 바꾸기 전에 `Allow ...? (y/n)`으로 묻는다.

시연에서 100 미만의 소수를 출력하는 C 프로그램을 쓰고 컴파일해 실행한 요청은 64초(그중 26초가 컴파일, 링크와 실행)가 걸렸고, 시연 화면은 86Box로 에뮬레이션한 PC XT에서 녹화했다고 적는다. README에서 컨텍스트 창 크기와 대화 압축 방식은 찾지 못했다. 설치와 실기 실행은 시험하지 않았다.

## 제약과 검증이 끼어드는 지점

에이전트 루프 한 바퀴의 흐름:

1. 모델이 다음 행동을 결정한다.
2. 도구가 필요 없으면 응답하고 루프를 끝낸다.
3. 도구가 필요하면 하네스가 사전 훅, 권한 판정, 실행, 사후 훅 순으로 도구를 실행한다. 순서가 이렇게 되는 이유는 `PreToolUse` 훅이 권한 결정 자체를 돌려줄 수 있기 때문이다.
4. 결과를 모델에 전달하고 1로 돌아간다.

도구를 쓰는 턴에서 제약과 검증이 끼어드는 주된 자리는 3번이다. 다만 3번 하나만 있는 것은 아니다. 도구 호출 없이 끝나는 2번에는 `Stop` 훅이 붙어 완료 선언 자체를 막을 수 있고(→ [[Eval-Rubric-and-Score-Gate]]), 턴 경계에는 위의 루프 가드가 따로 걸린다. 같은 규칙이라도 CLAUDE.md에 문장으로 두면 모델이 기억해야 하는 대상이지만, 3번의 훅에 두면 루프가 돌 때마다 코드가 검사한다. 이 차이가 요청과 강제를 가른다. 어느 규칙을 어느 층에 둘지의 판별 기준은 [[Harness-Gate-Placement]]가 정본이고, 배경 논의는 [[AI-Native-System]]의 부탁 대 강제와 [[Context-Engineering]]의 Advisory와 강제 검증에 있다.

## 가이드와 센서

하네스의 통제 장치는 행동 전과 후로 나뉜다.

| 구분 | 역할 | 예 |
|---|---|---|
| 가이드(피드포워드) | 에이전트가 행동하기 전에 방향을 잡는다 | AGENTS.md와 CLAUDE.md의 규칙, 스킬, 아키텍처 문서, 타입 정의와 LSP, 구조 테스트 |
| 센서(피드백) | 행동한 뒤 결과를 관찰해 스스로 고치게 한다 | 린터, 타입 검사, 테스트, 리뷰 에이전트, 의존성 스캐너 |

가이드만 있으면 규칙은 알지만 제대로 했는지 확인할 수 없고, 센서만 있으면 같은 실수를 반복하며 매번 고쳐야 한다. 둘은 실행 방식으로도 나뉜다. 계산형 통제(린터, 타입 검사, 테스트)는 빠르고 결정적이라 개발 초기에 자주 돌리고, 추론형 통제(AI 리뷰, 의미 분석)는 느리고 비결정적이라 통합 단계처럼 판단이 필요한 곳에 둔다. 완료 기준을 못 채우면 같은 프롬프트를 다시 넣어 반복하는 ralph 루프는 센서를 루프 종료 조건으로 삼은 하나의 반복 전략이지 하네스 전체가 아니다. [[Agent-Loop-Engineering]]

## 세 기둥

| 기둥 | 묻는 질문 | 수단 |
|---|---|---|
| 제약(Constraints) | 무엇을 못 하게 할까 | CLAUDE.md 규칙, 도구 권한 제한, 린터와 구조 테스트 |
| 피드백 루프(Feedback) | 실수를 어떻게 잡을까 | 자기 리뷰(약), 독립 리뷰어(중), 자동 검증(강) |
| 상태 관리(State) | 맥락을 어떻게 유지할까 | 파일 핸드오프, 컨텍스트 리셋, 서브에이전트 격리 |

제약은 사고를 일어나기 전에 막고, 피드백 루프는 이미 저지른 실수를 배포 전에 잡고, 상태 관리는 세션이 끊겨도 맥락이 이어지게 한다. 피드백은 약에서 강으로 갈수록 믿을 수 있는데, 자기가 만든 코드의 빈틈은 만든 쪽 눈에 잘 안 보이기 때문이다.

여기서 분리의 축은 모델이 아니라 컨텍스트라는 점이 중요하다. 같은 모델이라도 컨텍스트가 다르면 서로의 버그를 찾아낸다. 그래서 검사하는 쪽은 별도 컨텍스트에서 돌리고 수정 권한을 주지 않는다. 이 분리의 근거와 역효과 사례는 [[Agent-Test-Verification-Behavior]].

## 면접 체크포인트

- 에이전트를 모델과 하네스의 합으로 분해하고 하네스 안쪽 블록과 바깥 상자를 구분할 수 있는가
- 모델과 분리해 유지할 자산은 무엇이며, 교체 뒤 호환성과 품질을 무엇으로 확인하는지
- 제약과 검증이 루프의 어느 단계에 끼어드는지, 그래서 왜 문장보다 훅이 센지
- 루프 가드가 모델 판단과 별개로 존재해야 하는 이유
- 세 기둥 중 자기 팀에 비어 있는 기둥을 지목할 수 있는가
- ClawDOS가 장비 밖으로 뺀 것(TLS, API 키)과 안에 남긴 것(루프, 도구 실행, 상태 저장)을 나누고, 루프와 상태를 원격에 두는 다른 배치와 견줄 수 있는가

## 출처

- [Morgan Stanley Technology, Media & Telecom Conference — Microsoft, Satya Nadella](https://www.microsoft.com/en-us/investor/events/fy-2026/morgan-stanley-tmt-conference) — 2026-03-04 대담, 2026-10-22 하네스와 컨텍스트 계층의 모델 결합 분리 방향 확인. 호환성 시험 결과는 아님.
- [LangGraph, Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph, Functional API overview](https://docs.langchain.com/oss/python/langgraph/functional-api)
- [Temporal, Activity Definition](https://docs.temporal.io/activity-definition)
- [Harness engineering for coding agent users — martinfowler.com, Birgitta Böckeler](https://martinfowler.com/articles/harness-engineering.html)
- [Level 9 하네스 엔지니어링과 Evaluator 제어 — 클로드 코드 마스터 활용편 발표 자료(한빛미디어), 빌런 (2026-09)](https://run-ai.kr/learn/carve-harness)
- [코딩 에이전트 아키텍처 다이어그램 — claude-code-expert](https://claude-code-expert.github.io/diagrams/coding-agent-architecture.html)
- [carve-harness — GitHub, claude-code-expert](https://github.com/claude-code-expert/carve-harness)
- [Anthropic, Hooks](https://code.claude.com/docs/en/hooks)
- [Anthropic, CLI reference](https://code.claude.com/docs/en/cli-reference)
- [ClawDOS — GitHub, Ricapar](https://github.com/Ricapar/ClawDOS) — 2026-11-25 README의 하드웨어, 하네스 구성과 도구, TLS 중계와 키 보관, 메모리 배분, 캐시와 재시도, 기억과 스킬, safe mode와 시연 시간 대조
- [ClawDOS, API](https://github.com/Ricapar/ClawDOS/blob/main/docs/API.md) — 2026-11-25 캐시와 message threads 설정 대조
- [ClawDOS - DOS용 AI 코딩 에이전트 — GeekNews](https://news.hada.io/topic?id=37604) — 2026-11-23 게시, 학습 계기
- [We Are All Junior Talent Now — Tomasz Tunguz](https://tomtunguz.com/we-are-all-junior-talent-now/) — 2026-11-10, 2026-11-25 두뇌와 외골격 비유 대조. 행사 발언 원본은 확인하지 못함

## 관련 문서

- [[Harness-Engineering|하네스 엔지니어링 (Constrain, Inform, Verify, Correct, HITL 점검 5축)]]
- [[Harness-Gate-Placement|게이트 배치 (어디에 걸고 어디에 걸지 않을 것인가)]]
- [[Harness-Adoption-Ladder|하네스 도입 계단 (Lv.0에서 Lv.5까지, 얹는 순서)]]
- [[Claude-Code-Extension-Reference|Claude Code 확장 메커니즘 (훅 문법과 exit code, 서브에이전트, 스킬 예산)]]
- [[Claude-Code-Config-Permissions|Claude Code 설정과 권한 (평가 순서, 권한 모드 6종)]]
- [[Claude-Code-Internals|Claude Code 내부 구조 (쿼리 루프 턴당 5단계)]]
- [[Agent-Loop-Engineering|루프 엔지니어링 (정지 조건, 3종 가드)]]
- [[Production-Agent-Architecture|프로덕션 에이전트 아키텍처 (분업, Defense in Depth, 루프 가드레일)]]
- [[AI-Native-System|AI 네이티브 시스템 (부탁 대 강제, 결정론적 제어 4계층)]]
- [[Evaluation-Driven-Development|평가 주도 개발 (Generator와 Evaluator 두 축)]]
- [[Harness-Design-Comparison|하네스 설계 비교 (같은 루프 위의 문맥 압축, 세션 저장, 세션 간 기억)]]
