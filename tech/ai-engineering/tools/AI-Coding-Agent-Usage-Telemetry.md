---
tags: [ai, coding-agent, telemetry, token-usage, privacy]
status: done
verified_at: 2026-08-04
category: "AI엔지니어링(AIEngineering)"
aliases: ["AI Coding Agent Usage Telemetry", "AI 코딩 에이전트 사용량 측정", "토큰 사용량 텔레메트리"]
---

# AI 코딩 에이전트 사용량 텔레메트리

여러 코딩 에이전트의 로컬 세션 기록을 공통 지표로 모으면 도구별 활동량과 추세를 볼 수 있다. 그러나 토큰 수는 **활동량**이지 생산성, 코드 품질이나 비용이 아니다. 측정 시스템은 수집 파이프라인과 함께 지표의 의미, 중복 제거, 개인정보 경계와 보존 정책을 계약으로 가져야 한다.

## 목적과 비목적

| 질문 | 필요한 데이터 | 토큰 집계만으로 답할 수 있나 |
|---|---|---|
| 언제 어떤 도구와 모델을 많이 썼나 | 날짜, 공급자, 모델, 토큰 종류 | 가능 |
| 비용이 얼마인가 | 위 데이터 + 시점별 단가와 과금 규칙 | 불가능 |
| 작업이 빨라졌나 | 작업 유형, 소요 시간, 승인과 재작업 | 불가능 |
| 코드 품질이 좋아졌나 | 테스트, 리뷰, 결함과 롤백 | 불가능 |

공개 배지나 순위는 참여 동기를 만들 수 있지만 Goodhart's Law의 대상이 되기 쉽다. 총 토큰을 목표로 삼지 않고 비용, 완료 시간, 검증 통과율과 재작업률을 별도 축으로 본다.

## 수집 파이프라인

```text
로컬 transcript
  -> 공급자별 parser와 중복 제거
  -> 공통 토큰 스키마
  -> 날짜와 모델별 집계
  -> 인증된 동기화
  -> 멱등 upsert
  -> 대시보드 또는 공개 배지
```

### 공급자 어댑터가 보존할 의미

공통 레코드는 최소한 `date`, `provider`, `model`, `input`, `output`, `cache_read`, `cache_create`를 구분한다. 공급자마다 누적값과 증분값, reasoning token 포함 여부, 캐시 토큰의 과금 의미가 다르므로 파서에서 성급히 하나의 total로 뭉치지 않는다.

- 스트리밍 응답은 같은 응답의 누적 snapshot이 반복될 수 있다.
- 재개한 세션과 fork된 자식은 부모 기록을 replay할 수 있다.
- 같은 날짜를 다시 읽더라도 결과가 늘어나지 않게 안정적인 중복 키가 필요하다.
- 알 수 없는 모델이나 손상된 레코드를 건너뛰면 누락 횟수와 원인을 관측해야 한다.
- transcript는 제품의 내부 저장 형식이므로 fixture와 schema drift 경고를 둔다.

파서가 출력하는 정규화 레코드와 화면에서 보여 줄 파생 지표를 분리한다. 그래야 캐시율이나 총량의 정의가 바뀌어도 원래 집계를 다시 해석할 수 있다.

## 동기화와 멱등성

클라이언트가 날짜와 모델별 최신 집계값을 보내고 서버가 `(account, device, date, model)` 같은 키로 교체하면 재시도에 강한 멱등 동기화가 된다. 매번 증가량을 더하는 API는 응답 유실 뒤 재시도에서 이중 집계되기 쉽다.

운영 시 다음 경계를 확인한다.

- cursor가 마지막 파일 위치인지 날짜인지에 따라 늦게 복구된 과거 기록의 처리 방식이 달라진다.
- 설정 삭제로 device ID가 바뀌면 같은 전체 이력이 새 장치 사용량으로 다시 올라갈 수 있다.
- 여러 장치가 같은 transcript를 읽으면 계정 합계가 중복될 수 있다.
- 클라이언트 날짜와 서버 시간대가 다르면 일별 heatmap과 streak 경계가 달라진다.
- 부분 실패 뒤에는 전체 재처리보다 마지막 확정 checkpoint부터 재개한다.

## 최소 전송과 실제 신뢰 경계

업로드 payload에 토큰 집계만 있다는 사실과 로컬 파일을 읽지 않는다는 주장은 다르다. 파서는 토큰 필드를 찾기 위해 프롬프트, 도구 출력과 경로가 함께 들어 있을 수 있는 transcript 파일을 열고 JSON 레코드를 해석한다. 따라서 다음 네 경계를 따로 검토한다.

1. **로컬 접근**: 어떤 파일을 읽으며 하위 프로세스나 로그에 원문을 남기는가
2. **네트워크 전송**: payload, header와 오류 보고에 어떤 필드가 포함되는가
3. **서버 보존**: 집계 외에 계정, IP, User-Agent와 감사 로그를 얼마나 보존하는가
4. **공개 노출**: 사용자명만 알면 배지나 통계를 조회할 수 있는가

device UUID는 계정과 연결되면 익명값이 아니라 가명 식별자다. 인증 토큰은 파일 권한뿐 아니라 만료, 개별 폐기와 secret 회전 범위를 확인한다. Reset이라는 이름도 사용량 행만 지우는지 계정과 감사 로그까지 지우는지 구현으로 확인한다.

## 보존 기간의 역설

집계 누락을 줄이려고 transcript 보존 기간을 크게 늘리면 측정 완전성은 좋아지지만 프롬프트, 코드, 경로와 도구 출력의 로컬 노출 기간과 디스크 사용량도 늘어난다. 텔레메트리의 요구가 원본 보존 정책을 역으로 지배하게 두지 않는다.

- 원본과 집계 데이터의 보존 기간을 분리한다.
- 필요한 경우 집계 후 원본을 정리하거나 일회성 실행 모드를 쓴다.
- 삭제, archive와 Reset의 의미를 각각 문서화한다.
- 백업과 진단 자료에도 같은 민감도 규칙을 적용한다.

## TokenPhage 구현에서 배우는 점

TokenPhage는 Claude Code, Codex와 opencode의 로컬 기록을 공급자별로 파싱해 날짜와 모델별 사용량을 동기화하고 GitHub용 공개 SVG 배지로 표현한다. 전송 레코드는 토큰 집계 중심으로 최소화되어 있지만, 구현 검토에서는 다음 경계도 드러난다.

- 공급자별 streaming, 누적값과 fork replay를 서로 다른 방식으로 중복 제거한다.
- 사용량 upsert는 같은 장치와 날짜, 모델의 최신 집계로 교체한다.
- 공개 배지는 활동량을 보여 주며 비용과 품질을 계산하지 않는다.
- 서버 감사 로그와 Reset 범위는 배지 설명과 별도로 확인해야 한다.
- 매우 긴 로컬 transcript 보존 제안은 집계 완전성과 개인정보 보호의 tradeoff다.

이 사례의 재사용 포인트는 배지 자체보다 **공급자별 원본 의미 보존, replay-safe 집계, 최소 전송과 검증 가능한 삭제 경계**다.

## 대화 기록에 없는 보조 호출도 센다

로컬 세션 로그만 집계하면 UI 상태 요약, 비동기 보조 요청이나 기록하지 않는 호출을 놓칠 수 있다. 활동 기록의 완전성과 청구 또는 구독 한도 소모의 완전성은 별도로 검증한다. 호출 목적, 입력, 캐시 읽기, 출력과 추정 비용을 API 이벤트와 비교한다.

2026-11-02 대조한 Flamerix AI의 직접 측정 보고는 Claude Code의 `agent_summary`가 백그라운드 에이전트별로 약 30초마다 전체 전사를 해당 모델에 보내 짧은 상태 문구를 만든다고 설명한다. 한 주의 OpenTelemetry 자료에서 요청 19.7%, 추정 지출 16.4%였고, `cost_usd`는 실제 청구서가 아닌 추정값이라고 명시한다. 모든 사용자에게 고정된 15~20% 토큰 손실이 있다는 뜻은 아니다.

보고된 Bun preload는 요약 타이머를 가로채는 비공식 변경이다. 앱의 지원 설정이나 검증된 표준 절감책으로 채택하지 않는다. 업데이트, 운영체제와 실행 경로에 따라 효과가 달라질 수 있으며 이번에는 설치하지 않았다. 자기 환경의 같은 작업을 비교하고, 실제 작업 요청과 보조 요청의 변화부터 확인한다.

## 한도 차감률은 공급자가 정하고 바꾼다

구독 요금제의 사용 한도는 공급자가 작업을 한도 단위로 바꾸는 환산에 달려 있다. 이 환산은 공개되지 않고 출시 뒤에 바뀔 수 있다. 2026-11-26 OpenAI에서 Codex와 ChatGPT를 맡은 직원은 X 게시물에서 GPT-6.2 출시 때의 과금 실수로 대부분 사용자의 GPT-6.2 Astra와 Sol 사용량이 잘못 할인돼 왔고, 이를 고쳐 같은 작업이 요금제 한도를 더 많이 쓰게 됐다고 밝혔다. 지난주와 비교해 Astra는 40%, Sol은 25% 빨리 한도에 닿지만 GPT-6 Astra와 GPT-6.1 Sol보다는 여전히 많이 쓸 수 있고, 다른 모델은 영향이 없으며 과거 사용분의 차액은 청구하지 않는다. 사과로 Go, Plus, Pro, Business 이용자 모두에게 적립형 초기화(banked reset)를 1회 준다. 게시물 원문은 열지 못해 이를 인용한 보도로 확인했고, 보도는 구독 한도만 다루며 API 과금에 영향이 있는지는 말하지 않는다.

OpenAI 도움말 기준 적립형 초기화는 받는 순간 사용량을 채우지 않는다. 덮는 한도 하나 이상이 80% 미만 남았을 때 Usage 설정에서 쓸 수 있고, 요금제에 따라 채우는 한도(Go는 월 한도, Plus와 Business Standard는 5시간과 주간 한도, Pro는 주간 한도)와 다음 초기화 일정이 바뀐다. 만료된 초기화는 다시 주지 않는다.

측정에 옮기면(운영 제안) 로컬에서 센 토큰과 공급자 화면의 한도 소모율을 대표 작업마다 함께 기록한다. 토큰 수가 그대로인데 소모율이 달라졌다면 계측이나 정책이 바뀐 것이다. 새 모델 출시 직후 요금제가 넉넉해 보였다면 그 관찰에 이런 오류가 섞였을 수 있으므로 정정 공지가 나오면 같은 작업으로 다시 잰다. 같은 시기 제3자 측정에서 GPT-6.2가 작업당 추론 토큰을 덜 쓴 관찰은 [[Benchmark-Coverage-and-Workplace-Performance#새 버전이 낮게 나온 제3자 점수는 설정과 표본부터 본다|새 버전의 제3자 측정]]에 있다.

## 도입 체크리스트

- [ ] 지표를 활동량, 비용, 속도와 품질로 분리했는가
- [ ] 공급자별 토큰 의미와 중복 키를 문서화했는가
- [ ] 재전송과 재개, fork를 포함한 fixture test가 있는가
- [ ] payload와 서버 metadata를 실제 코드 또는 네트워크로 확인했는가
- [ ] 원본, 집계, 감사 로그의 보존과 삭제 범위가 다른가
- [ ] device 교체와 다중 장치의 이중 집계 복구 절차가 있는가
- [ ] 공개 통계가 조직과 개인에게 미칠 노출을 검토했는가
- [ ] 로컬 토큰과 공급자의 한도 소모율을 함께 기록해 환산이 바뀐 것을 알아챌 수 있는가

## 출처

- [TOKENPHAGE 조직 프로필](https://github.com/TOKENPHAGE)
- [TokenPhage CLI parser와 공급자 adapter](https://github.com/TOKENPHAGE/tokenphage-cli/tree/main/src/parsers)
- [TokenPhage 동기화 payload](https://github.com/TOKENPHAGE/tokenphage-cli/blob/main/src/sync.js)
- [TokenPhage API 저장소](https://github.com/TOKENPHAGE/tokenphage-api)
- [Claude Code가 로컬에 저장하는 데이터](https://code.claude.com/docs/en/claude-directory)

- [Claude Code burns ~15-20% of your tokens on a 3-word status line — Flamerix AI](https://gist.github.com/flamerix-ai/c3905705cc4205e5de3011fa2e74efce) — 2026-11-02 직접 측정의 분모, 추정 지출과 비공식 타이머 변경 설명 대조.
- [OpenAI warns GPT-6.2 Astra will hit usage limits 40% faster because it fixed a bug — BleepingComputer, Mayank Parmar](https://www.bleepingcomputer.com/news/artificial-intelligence/openai-warns-gpt-62-astra-will-hit-usage-limits-40-percent-faster-because-it-fixed-a-bug/) — 2026-11-26 게시, 2026-11-29 Tibo Sottiaux의 X 게시물 인용(오류 내용, 40%와 25%, 적립형 초기화 대상)과 만료 안내 대조. 게시물 원문은 X가 자동 열람을 막아(HTTP 402) 직접 보지 못함
- [OpenAI fixes a GPT-6.2 billing mistake, and users hit limits 40% faster — The Next Web, Ana Maria Constantin](https://thenextweb.com/news/openai-billing-mistake-gpt-6-2-usage-limits) — 2026-11-26 게시, 2026-11-29 이전 모델 대비 사용량, 다른 모델 무영향과 과거분 미청구 서술 대조. 이 부분은 인용이 아닌 요약이다
- [OpenAI Help Center, How banked Codex resets work](https://help.openai.com/en/articles/20001498-how-banked-codex-resets-work) — 2026-11-29 사용 조건(80% 미만), 요금제별로 채우는 한도, 일정 변경과 만료 처리 대조. 페이지의 갱신 표시는 지난달로만 나온다
- [OpenAI, GPT-6.2 과금 오류 수정으로 실사용량 축소 — GeekNews](https://news.hada.io/topic?id=37885) — 2026-11-26 게시, 학습 계기

## 관련 문서

- [[Codex-CLI#세션 저장소 운영|Codex 세션 저장소 운영]]
- [[Claude-Code-Operations|Claude Code 운영과 진단]]
- [[LLM-Cost-Optimization|LLM 비용 최적화와 호출 단위 가시성]]
- [[관측가능성(Observability)|관측가능성]]
- [[Agent-Skills|에이전트 스킬 (수명주기 감사 — 세션 로그 집계로 죽은 스킬 식별)]]
