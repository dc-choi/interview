---
tags: [ai, llm, cost, model-selection]
status: done
verified_at: 2026-11-25
category: "AI엔지니어링(AIEngineering)"
aliases: ["LLM Model Tiers", "모델 티어 선택", "모델 라우팅", "Model Routing"]
---

# LLM 모델 티어 선택 (Model Tiers & Routing)

같은 모델 패밀리가 성능과 단가가 다른 여러 티어로 나뉘어 출시되는 구조, 그리고 작업마다 어느 티어로 보낼지 고르는 엔지니어링 결정. LLM으로 프로덕션을 만들 때 비용의 대부분이 여기서 갈린다. 가장 비싼 모델을 모든 호출에 쓰는 것은 거의 항상 과지출이다.

## 티어가 수렴하는 기본 3단 구조

주요 벤더의 모델 라인업은 대체로 세 층을 기본형으로 수렴하고 그 위에 최상위 티어가 얹히는 벤더도 있다.

| 티어 | 성격 | 쓰는 곳 |
|---|---|---|
| 플래그십 | 가장 강한 추론, 장기 계획, 에이전트 | 어려운 추론, 멀티스텝 에이전트, 정확도가 비용보다 중요한 경로 |
| 균형형 | 일상 업무용, 플래그십 대비 큰 폭 저렴 | 대부분의 프로덕션 트래픽, 일반 생성, 요약 |
| 저비용형 | 가장 빠르고 가장 싼 | 분류, 추출, 라우팅, 단순 변환, 대량 배치 |

벤더별 매핑 예: 2026-09-29 Codex 모델 문서 기준 OpenAI는 GPT-6 Astra를 가장 강한 모델로, GPT-6 Sol(복잡한 코딩과 에이전트 작업)과 GPT-6 Luna(범위가 분명한 대량 반복 작업)를 권장 모델로 안내한다. 이전 세대 GPT-5.6 Sol, Terra, Luna는 롤아웃 기간 동안 유지된다. Anthropic은 Opus, Sonnet, Haiku에 더해 2026년부터 Opus 위에 Fable/Mythos 최상위 티어가 생겨 4층이 됐다 ([[Claude-Fable-5-Mythos-5|Fable 5, Mythos 5]]). [[Claude-Opus-5|Opus 5]]가 Fable 5의 절반 단가로 근접 성능을 내는 것은 한 티어 아래가 윗 티어를 따라잡는 단가 패턴의 실측 사례다. 2026-10-12 공식 모델 개요 기준 현재 모델은 Fable 5.1(100만 토큰당 입력 $10, 출력 $50), Opus 5.5($4, $20), Sonnet 5.5($2, $10), Haiku 5.5(프롬프트 10만 토큰 이하 $0.10, $0.50)이고 네 모델 모두 컨텍스트 1M, 최대 출력 128K다. 2026-10-07 출시된 Haiku 5.5가 저비용형 자리를 이었고 Haiku 4.5($1, $5, 컨텍스트 200K)는 2026-10-12 기준 레거시 목록에 남아 아직 쓸 수 있다. 공식 안내는 대부분의 작업을 Opus 5.5로 시작하고, 어려운 추론과 장기 에이전트 작업이나 Opus 5.5를 높은 effort로 돌려도 eval이 모자랄 때 Fable 5.1을 쓰라는 것이다. 대부분의 작업에서 Opus 5.5가 Fable 5.1 수준이라는 벤더 발표도 같은 패턴을 잇는다. 2026-11-25 공식 모델 개요의 최신 모델은 Fable 5.2($8, $40)이고 어려운 추론 안내의 대상도 Fable 5.2로 바뀌었다. Google은 Gemini Pro, Flash 계열을 써 왔고, Gemini 4 세대는 Carbon과 Argon 아래에 빠른 실행용 Hydrogen을 둔다([[Gemini-4-Argon#Gemini 4 계열의 Carbon과 Hydrogen|Gemini 4 계열]]). 이름은 달라도 capability/cost 축에서 같은 자리를 차지한다.

## 티어 간 트레이드오프

- **단가**: 상위 티어보다 하위 티어가 저렴하지만 가격 차이는 벤더와 세대마다 다르다. 티어 이름만 보고 절반이라고 가정하지 말고, 선택 시점의 공식 단가와 eval 결과를 함께 비교한다. 2026-10-06 공식 가격 기준으로 OpenAI GPT-6 계열의 출력 단가는 Astra $50, GPT-6.1 Sol $10, Luna $0.50(100만 토큰당, 입력 272K 이하)으로 같은 벤더 안에서도 100배 차이 난다. 출력 단가는 Anthropic 현재 모델과 GPT-6 계열이 입력의 5배, Gemini 3.1 Pro Preview가 6배다(긴 컨텍스트 구간 제외). 같은 가격표에도 Gemini 3.5 Flash-Lite 약 8배, Gemini 2.5 Pro 8배처럼 배율이 다른 모델이 있다. 그래서 출력과 사고 토큰이 많은 작업은 비용이 출력 쪽에 몰린다. 간결한 응답이 필요하면 프롬프트로 원하는 길이를 지시한다.
- **과업당 비용**: 하위 티어의 단가가 절반이어도 토큰을 더 쓰면 과업당 비용은 절반보다 훨씬 클 수 있다. 2026-10-18 Artificial Analysis(Intelligence Index v4.3.2, Max 설정) 기준 Sonnet 5.5는 지수 평가에서 4억 2천만 토큰을 생성해 Opus 5.5(2억 6천만)보다 많았고, 과업당 비용은 $5.46으로 Opus 5.5($5.98)보다 약 9% 낮은 데 그쳤다. effort나 자기 업무의 출력 길이가 다르면 차이도 달라지므로 같은 과업의 토큰 수와 비용으로 비교한다([[AI-Capability-and-Cost-Trends#모델 비교에서 속도와 비용의 측정 단위를 분리한다|단가와 과업당 비용]]).
- **지연**: 작은 티어일수록 빠르다. 사용자 대면 실시간 경로(자동완성, 채팅 첫 토큰)는 지연이 품질만큼 중요하다.
- **능력 게이팅**: 최상위 추론 강도(max reasoning effort)나 특수 모드는 플래그십에서만 열리는 경우가 있다. 즉 일부 능력은 돈을 더 낸다고 아무 티어에서나 살 수 없고, 티어 자체를 올려야 한다.
- **재작업 비용**: 호출 단가만 보면 하위 티어가 싸지만, 복잡한 작업에서는 근거 없는 내용을 사실처럼 쓰거나 스스로 점검하지 못하고 중간에 멈춰 사람이 뒷수습하는 비용이 붙는다. 반대로 스펙이 확정된 단순 반복 구현(CRUD, 정해진 양식의 보고서)에 상위 티어를 쓰면 비용만 늘고 결과가 더 좋지도 않다. 초기 오류를 막는 일이 중요하고 디버깅이 비싼 작업은 상위 티어와 높은 effort를, 스펙이 분명하고 속도가 중요한 작업은 하위 티어를 먼저 고른다. 경험칙이므로 같은 과업의 품질, 시간, 비용으로 확인한다.
- **effort는 두 번째 손잡이**: 같은 모델 안에서도 effort가 사고뿐 아니라 텍스트와 도구 호출을 포함한 출력 토큰 전체의 성향을 바꾼다. 적응형 사고(adaptive thinking)는 모델이 요청마다 생각할지와 얼마나 생각할지를 스스로 정하는 방식이고 effort가 그 성향을 조절한다. 공식 문서는 낮은 effort를 서브에이전트처럼 단순하고 빠른 작업에 권하고, effort를 엄격한 예산이 아닌 행동 신호로 설명한다. 티어를 내리기 전에 effort를 먼저 조정해 볼 수 있다.

### Claude 모델과 effort를 함께 고르는 기준

2026-11-09 Claude 블로그의 모델 선택 가이드(2026-11-25 확인)는 모델과 effort를 한 쌍으로 고른다. 수치는 Anthropic 자체 측정이고 일부는 내부 벤치마크다.

- **출발점과 배정**: 모르면 Opus 5.5 `medium`(Claude Code 기본값)에서 시작한다. Sonnet 5.5는 범위가 분명한 코딩(`medium`, 어려우면 `high`), 반복 에이전트 작업(`medium`), 대화(`low`나 `medium`)에, Haiku 5.5는 분류, 라우팅, 대량 추출에 둔다. 파일 탐색, 로그 읽기, 요약 서브에이전트는 Haiku 5.5나 Sonnet 5.5의 기본 effort로 돌린다. Fable 5.2는 대규모 리팩터링과 마이그레이션, 아키텍처 계획, 여러 서브에이전트 지휘, 깊은 조사와 정량 분석에 `medium`부터 쓴다. API 기본 effort는 Fable 5.2와 Sonnet 5.5가 `high`라 `medium`부터 쓰려면 명시해야 한다(Claude Code에서는 둘 다 기본 `medium`). 같은 글의 API 단가는 100만 토큰당 Opus 5.5 $4/$20, Fable 5.2 $8/$40이다.
- **effort의 한계**: effort를 올리면 더 오래 생각하고 도구를 더 부르고 자기 결과를 더 점검하지만 없는 지식이나 능력은 생기지 않는다. 그때는 모델을 올린다. SWE-bench Pro 일부 과제(아래 재실행 실험과 같은 비공개 구성으로 읽힌다)의 Opus 5.5는 `high` 대비 `medium`이 약 2.5점 낮고 비용 약 70%, `low`가 약 8점 낮고 약 3분의 1, `xhigh`가 약 1.4점 높고 2.5배였다. FrontierCode 2.0에서 Fable 5.2 `high`(45.3%)는 Opus 5.5 `max`(45.5%)와 비슷한 점수를 과업당 비용 약 절반으로 냈다. `high`를 넘기고 싶으면 윗 모델의 낮은 effort를 먼저 재 본다.
- **결과가 모자랄 때의 순서**: 테스트, 빌드나 검사 스크립트로 모델이 자기 결과를 확인하게 하고, effort를 한 단계만 올리고, 그래도 모자라면 윗 모델을 아래 모델보다 낮은 effort로 시작한다. 결과를 자동으로 판정할 수 있으면 모두 `low`로 먼저 돌리고 실패만 `high`로 다시 돌리는 방식이, Opus 5.5로 잰 SWE-bench Pro 일부 과제(구성은 공개되지 않아 공개 점수와 비교하지 않는다)에서 전부 `high`(95.3%, 과업당 $0.29)보다 나았다(약 97%, 약 $0.17). 아래 모델 라우팅 절의 에스컬레이션을 같은 모델의 effort에 적용한 사례로 볼 수 있다(적용 해석).
- **분담 실험의 크기**: Opus 5.5가 이끌고 Sonnet 5.5 일꾼을 동시에 최대 25개 돌린 결함 탐색(소스 약 2,200만 토큰)은 Opus 5.5 단독(기본 effort)보다 비용이 약 3분의 1 적고 점수는 비슷했다. Opus 5.5 `high` 실행자에 Fable 5.1 advisor를 붙인 구성은 1.7점 올랐지만 비용이 약 2.1배였고, 글은 이 차이를 실행 간 잡음의 경계로 본다.
- **Claude Code 적용**: 서브에이전트 정의의 `model: haiku`로 싼 모델을 배정한다. 이 별칭은 Anthropic API에서 Haiku 5.5(Claude Code v2.1.293 이상)를 가리키지만 Bedrock, Google Cloud 등 일부 플랫폼에서는 아직 Haiku 4.5를 가리킨다. 내장 Explore 서브에이전트는 현재 세션 모델로 돌고(세션이 Fable이면 구독, Console 계정, LLM gateway에서는 Opus로, Bedrock 등에서는 Fable로 돈다), 같은 이름 `Explore`의 서브에이전트를 `model: haiku`로 정의하면 내장 것을 덮어 탐색을 싸게 한다. 모델을 바꾼 첫 턴은 대화 전체의 캐시 쓰기 비용을 다시 내므로 바꾸기 전에 `/compact`로 대화를 줄이거나, 짧은 계획서를 들고 새 세션을 연다. 아래 티어로 내리면 앞 모델의 사고 블록도 넘어가지 않는다. 자기 과업은 결과 판정 기준을 정하고 후보 모델마다 effort 2~3개를 캐시가 섞이지 않게 따로 돌려 점수와 비용을 한 그래프에 찍은 뒤, 혼합 구성이 모든 단일 모델보다 나을 때만 섞는다.

### 저비용형으로 내릴 때 확인할 조건

Haiku 5.5 사례를 2026-10-12 공식 발표, 가격표와 모델 문서에 대조한 내용이다. 티어 이름만 보고 이전 세대의 저비용형과 같은 조건이라고 가정하지 않는다.

- **프롬프트 길이에 따른 단가 구간**: Haiku 5.5는 프롬프트가 10만 토큰 이하면 입력 $0.10, 출력 $0.50, 넘으면 $0.50, $2.50이다(100만 토큰당). 프롬프트 길이에는 캐시 읽기와 쓰기 토큰도 들어가고, 높은 단가는 넘은 부분이 아니라 그 요청 전체에 붙는다. 가격표는 Claude 4.6 이후 모델 가운데 Haiku 5.5만 예외로 두고 나머지는 1M 컨텍스트 전체를 같은 단가로 받는다고 적는다. 긴 문서를 통째로 넣는 경로와 대화가 길어지는 에이전트는 몇 번째 요청부터 구간을 넘는지 계산한다. 다른 공급사의 저비용형은 갈린다. Meta의 Muse Ember는 프롬프트가 20만 토큰을 넘으면 입력, 캐시 입력, 출력 단가가 모두 3배가 되고(2026-11-09 발표), Gemini 4 Hydrogen은 2026-11-16 가격표에 길이 구간을 두지 않는다.
- **평균 절감률의 조건**: 공식 발표는 Haiku 4.5 대비 단가가 10만 토큰 이하 요청에서 90%, 넘는 요청에서 50% 낮다고 하면서 평균 실행 비용 절감은 약 75%로 적는다. 이 평균에는 Haiku 4.5 요청의 약 90%가 10만 토큰 이하였다는 요청 구성과, 같은 텍스트가 약 30% 많은 토큰으로 세어지는 새 토크나이저(증가 폭은 내용에 따라 다름)가 함께 반영됐다. 이전 턴의 사고 블록을 컨텍스트에 남기므로 다턴 대화의 입력 토큰은 토크나이저 차이보다 더 늘 수 있다. 단가 인하율을 비용 절감률로 그대로 쓰지 않고 같은 과업의 토큰 수와 요청 길이 분포로 비교한다.
- **안전 분류기 거절**: Haiku 5.5는 안전 분류기가 요청을 거절할 수 있고(HTTP 200의 `stop_reason: "refusal"`), Haiku 4.5에서 옮기면 새로 생기는 응답이다. 서버 측 폴백과 폴백 크레딧이 없어 클라이언트가 직접 처리한다([[LLM-Failure-Handling-Recovery#폴백과 기능 저하|LLM 실패 처리]]). 사이버 보안 세이프가드는 Haiku 4.5보다 엄격하고 다른 최신 모델보다는 다소 완화돼 Sonnet 5.5보다 넓은 방어 작업을 허용하지만 침투 테스트 같은 공격 쪽 기법은 막는다. 보안 업무 경로라면 거절률을 eval에 넣고, 해당되면 Cyber Verification Program을 검토한다.
- **맡길 일**: 공식 안내는 분류, 추출, 라우팅 같은 대량, 지연 민감 작업과 코딩 작업의 서브에이전트를 쓰임으로 들고, 복잡한 에이전트 코딩은 Sonnet 5.5와 Opus 5.5가 낫다고 적는다. effort를 지원하는 첫 Haiku이며 Claude API의 기본값은 `medium`이다.

### 호출 시각별 단가와 최신판을 따라가는 이름

DeepSeek 사례를 2026-10-26 공식 가격표, 변경 이력과 모델 카드에 대조한 내용이다. 저비용 모델은 단가표의 숫자와 함께 호출 시각에 따른 단가와 모델 이름이 가리키는 판을 확인한다.

- **두 이름과 한도**: API 모델 이름은 `deepseek-flash`(DeepSeek-V4.1-Flash-1017)와 `deepseek-v4-pro`(DeepSeek-V4-Pro-0813) 둘이다. 둘 다 컨텍스트 1M, 최대 출력 384K이고, 가격표의 동시성 한도는 Flash 2,500, Pro 500이며 이미지 입력은 Flash만 지원한다.
- **호출 시각에 따라 단가가 두 배 차이 난다**: `deepseek-flash`의 100만 토큰당 단가는 할인 시간에 입력 캐시 적중 $0.003, 캐시 미적중 $0.15, 출력 $0.60이고 피크 시간에는 그 두 배다. 피크는 월~금(중국 공휴일 제외) UTC 01:00~04:00와 06:00~10:00으로, 한국 시간 10~13시와 15~19시다. 실행 시각을 옮길 수 있는 배치는 피크를 피해 예약하고, 비용 추정에는 실제 호출 시각 분포를 넣는다(적용 제안). Search와 Fetch API는 각각 성공 요청 1,000건당 $0.75다. 가격표는 2026-10-26 확인 당시 DeepSeek Harness, Claude Code, Codex로 DeepSeek API를 쓸 때 서버 측 도구가 부르는 Search와 Fetch를 무료로 표시했고, 2026-11-01 00:00(베이징 시간, 한국 시간 01:00)부터 요청 단위로 과금한다고 안내했다(시행 뒤의 가격표는 다시 확인하지 않았다). 가격표는 가격이 조정될 수 있다고 적는다.
- **이름이 가리키는 판이 바뀐다**: 2026-10-17 변경 이력은 V4.1-Flash를 V4.1-Flash-1017로 올리면서 호출 방식과 가격은 그대로이고 같은 `deepseek-flash`로 최신 모델을 쓰라고 안내한다. 2026-09-10에는 V4.1-Flash를 내면서 호출 이름을 `deepseek-flash`로 바꾸고 V4 Flash와 V4 Flash Vision Exp를 은퇴시켰다. 이전 이름 `deepseek-v4-flash`와 `deepseek-v4-flash-vision-exp`는 호환을 위해 임시로 받아 주며, 지금은 1017 판으로 처리돼 Flash 가격으로 과금된다. 확인한 가격표와 변경 이력에는 이전 Flash 판을 고르는 날짜 붙은 ID가 없다. 코드를 바꾸지 않아도 품질과 출력 길이가 바뀔 수 있으므로 판 교체는 [[Eval-Model-Drift-Monitoring|서빙 모델 드리프트 감시]]의 카나리 세트로 잡는다. 판 고정이 필요한 경로는 MIT 라이선스로 공개된 가중치를 직접 서빙하는 방안과 비용을 비교한다(적용 제안). 모델 카드 본문은 총 파라미터 수를 밝히지 않고 Hugging Face 저장소의 safetensors 표시는 약 763B이며, V4.1-Flash 기술 보고서는 백본 552B, 토큰당 활성 파라미터를 디코드 16B, 프리필 8B로 적는다. 서빙 메모리는 활성 수가 아니라 실제 가중치 파일과 KV 캐시로 계산한다([[Model-Release-Claims#파라미터 수는 무엇을 셌는지 확인한다|파라미터 집계 범위]]).
- **자체 보고 점수의 조건**: 모델 카드는 1017 판을 소규모 갱신으로 설명하고, DeepSWE v1.1(Mini-SWE-V2 하네스) 77.0을 직전 판 74.2, Claude Opus 5 74.0, GPT-5.6 Sol 73.0과 함께 보고한다. 같은 표의 Terminal-Bench 4.0(Claude Code 하네스)은 42.3으로 Opus 5의 51.8보다 낮다. 벤치마크와 하네스에 따라 순위가 갈리므로 한 점수로 코딩 에이전트의 우열을 정하지 않는다. 변경 이력은 직전 판보다 작업 시간과 출력 길이가 줄었다고 적고 DeepSeek Harness를 0.2.1-rc.1 이상으로 올리라고 권한다. 단가가 같아도 과업당 비용과 하네스 조건이 달라지므로 자기 과업으로 다시 잰다. 제3자 지수의 속도와 단가가 측정일과 시간대에 따라 달라지는 사례는 [[Model-Release-Claims#속도와 지연은 측정 위치와 날짜를 붙인다|모델 발표 수치 읽기]]에 있다.

## 모델 라우팅 (티어 선택 패턴)

엔지니어링 결정에서는 작업 난이도에 따라 티어를 분기하는 데 초점을 둔다.

- **난이도 기반 라우팅**: 쉬운 작업(분류, 추출, 포맷 변환)은 저비용형, 일반 작업은 균형형, 어려운 추론, 장기 계획, 도구 다수를 쓰는 에이전트만 플래그십.
- **단계 내 혼합**: 한 파이프라인 안에서도 단계마다 티어를 다르게. 예를 들어 라우터, 의도 분류는 저비용형으로 거르고, 최종 답변 생성만 상위 티어로. **같은 역할 이름도 판정 기준에 따라 티어가 다르다.** 같은 출력 가드레일이라도 연속된 코드 줄 수처럼 객관적이고 모호하지 않은 규칙을 보는 검사는 저비용형으로 충분할 수 있다. 반면 답에 붙은 인용이 실제 규정 문서를 가리키고 그 내용을 뒷받침하는지 판정하는 검사는 생성 단계와 같은 수준의 해석이 필요하다. 역할 이름이 아니라 판정이 해석을 얼마나 요구하는지로 티어를 정하고 단계마다 합격선을 따로 잰다(강의 사례를 옮긴 적용 제안). 인용의 지지 여부를 검사하는 방법은 [[LLM-Hallucination-Verification|LLM 환각 유형과 검증]]에 있다.
- **재생성 반복은 생성과 출력 검사의 지연을 곱한다**: 입력 검사, 생성, 출력 검사가 이어지고 출력 검사가 반려하면 생성으로 되돌아가는 구조에서 입력 검사는 한 번만 돌고 반복되는 것은 생성과 출력 검사다. 종단 지연은 입력 검사 지연에 (생성 지연 + 출력 검사 지연) × 시도 횟수를 더한 값이 된다. 강의 사례는 출력 검사의 반려로 생성이 여러 번 반복되는 경우가 있었다고 보고한다. 단계당 조금 느린 큰 모델도 반려가 이어지면 사용자 대기에 그 배수로 쌓이므로, 반려율과 반복 횟수의 분포를 함께 재고 반복 상한과 상한 도달 시의 처리를 둔다(해석).
- **에스컬레이션**: 저비용형으로 먼저 시도하고 신뢰도, 검증 실패 시에만 상위 티어로 재시도. 평균 비용은 싼 티어에 수렴하고 어려운 경우만 비싸게 푼다.
- **폴백**: 상위 티어가 가용성, 레이트리밋에 걸리면 하위 티어로 강등해 가용성을 지킨다.
- **결정 모델 라우터**: 라우터와 의도 분류 단계는 텍스트를 생성하지 않고 미리 정한 선택지마다 확률을 돌려주는 결정 모델에 맡길 수 있다. confidence가 낮은 요청만 상위 티어나 사람에게 넘기면 위의 에스컬레이션과 바로 이어진다([[LLM-Decision-Models-Use-Cases#예시: 어디에 쓰는가|결정 모델]]). 이때 하위 모델은 단독 정확도보다 오답이 낮은 확신 구간에 모이는지가 중요하다. 틀린 사례에도 높은 확신을 내면 넘김 구간이 오답을 잡지 못한다([[LLM-Decision-Models-Calibration-Cases#애매한 구간만 상위 모델로 넘기는 구성은 보정에 달려 있다|보정과 넘김 구간 사례]]).

라우팅의 전제는 측정이다. "플래그십이 항상 낫다"를 가정하지 말고, 우리 과업의 [[LLM-Eval-Strategy|eval]]로 하위 티어가 합격선을 넘는지 확인한 뒤 가장 싼 합격 티어로 내린다. 능력이 남는 티어를 쓰는 것은 [[Productivity-Business-Ceiling|영양과다 비타민]]과 같은 낭비다.

### 제품 사례: GitHub Copilot Fusion

2026-10-28 게시된 GitHub Changelog, GitHub Docs와 Artificial Analysis 글을 2026-11-01에 확인한 기준이다. Copilot Fusion은 GA이며 프롬프트마다 실행 패턴을 고른다. Single은 한 모델이 작업을 끝낸다. Cascade는 효율적인 모델이 초안을 쓰고 judge가 그 초안을 받아들일지, 더 강한 모델로 넘길지 정한다. Critique는 한 모델의 초안을 여러 모델이 독립적으로 병렬 비평하고, 모은 의견으로 원래 모델이 고친다. Cascade는 위의 에스컬레이션에, Critique는 아래의 교차 검토에 대응한다고 볼 수 있다. 다만 문서는 Critique가 승인할 때까지 반복하는지 밝히지 않는다. Cascade의 평균 비용을 셈할 때는 초안과 상위 모델뿐 아니라 judge 단계에 쓰인 모델 비용도 넣는다(적용 제안).

- **사용자가 고르는 것**: 사용자는 패턴이 아니라 Fusion의 effort 단계(Standard, High, Max)를 고른다. 문서는 이 단계와 모델 API의 effort 매개변수의 관계를 설명하지 않으므로 같은 손잡이로 보지 않는다. Standard 단계는 모든 Copilot 요금제에서, High와 Max 단계는 Copilot Pro+, Max, Business, Enterprise 요금제에서만 쓸 수 있다. 지원 클라이언트는 VS Code, GitHub Copilot 앱, Copilot CLI와 JetBrains IDE다.
- **과금과 정책**: Fusion이 쓴 모델마다 그 모델의 표준 단가로 과금하고 Fusion 자체의 별도 요금은 없다. High와 Max 단계는 Standard보다 AI credit을 더 쓸 수 있다. 2026-11-30까지는 유료 요금제 사용자가 Fusion을 쓸 때 모델 비용을 30% 할인한다. 후보는 엔터프라이즈와 조직의 모델 정책에서 켠 모델이고, 요금제에 없는 모델과 데이터 상주나 FedRAMP 준수 모델로 제한한 환경에서 허용되지 않는 모델은 빠진다.
- **한계**: 서브에이전트와 별개로 동작하며 서브에이전트를 시작하지 않는다. 버린 초안이 만든 파일 편집은 자동으로 되돌리지 않는다. 패턴과 모델 후보는 바뀔 수 있다고 문서가 밝힌다.
- **성능 주장**: GitHub은 Fusion Max 단계가 Artificial Analysis Coding Agent Index에서 Claude Code의 Opus 5.5 Max와 2점 이내이면서 과업당 평균 API 비용은 약 절반이라고 발표했다. Artificial Analysis의 같은 날 글은 Coding Agent Index v2.0에서 Copilot CLI의 Fusion max 설정 결과만 싣는다. 그 결과는 Claude Code의 Opus 5.5(max)보다 2점 낮고, 과업당 비용은 Fusion Max $5.59, Claude Code의 Opus 5.5(max) $11.42다. 하네스와 모델을 묶은 비교이고, 다른 단계의 결과는 없으며 패턴별 효과를 나눈 측정도 아니다. 지수와 하네스가 다르므로 위 과업당 비용 항목의 Opus 5.5 수치(Intelligence Index 기준 $5.98)와 직접 비교하지 않는다. 과업당 시간 약 40% 단축은 GitHub 발표에 있고 Artificial Analysis 글에는 시간 수치가 없다.

## 프런티어 모델의 단계적 출시

최상위(프런티어) 모델은 전체 공개 전에 제한적으로 먼저 푸는 패턴이 자리 잡았다.

- **한정 프리뷰**: 출시 초기에는 API, 코딩 도구를 통해 소수의 신뢰 파트너, 조직(수십 곳 규모)에만 먼저 개방하고 수 주 뒤 일반 공개.
- **정부 협력**: 능력과 출시 계획을 사전 공유하고 그 요청에 따라 제한 프리뷰로 시작하기도 한다. 사이버 보안, 에이전트 능력이 오를수록 오남용 리스크 관리가 출시 절차에 들어온다.
- **출시 전 안전 평가**: 인적 레드팀과 대규모 자동 보안 테스트(수십만 시간 규모)를 출시 전에 돌리고 그 수치를 공개해 신뢰를 확보한다.
- **다층 안전장치와 이중 용도 오탐**: 모델 학습 안전장치 + 실시간 오용 분류기(고위험 시 생성 일시 중단 후 상위 모델 검토) + 계정 수준 검토 + 차등화된 액세스를 겹쳐 운영한다. 부작용으로 프리뷰 기간에는 **정당한 방어 목적 보안 작업(코드 검토, 취약점 연구, 패치 개발)도 간헐적으로 차단되거나 응답이 지연될 수 있다** — 공격과 방어가 처음엔 비슷해 보이는 이중 용도 영역의 구조적 한계.

엔지니어 관점의 함의: 최신 플래그십은 발표 직후 곧바로 프로덕션에 못 쓸 수 있다(프리뷰 게이팅). 모델 가용성, 접근 등급을 의존성으로 보고, 미가용 시 직전 세대나 하위 티어로 돌아갈 폴백 경로를 미리 둔다. 보안 도메인 워크로드는 안전장치 오탐에 의한 차단과 지연도 가용성 변수로 계산에 넣는다.

## 티어별 역할 분리와 상호 검토

코딩 에이전트에서는 라우팅이 호출 단위가 아니라 역할 단위로 나타난다. 상위 티어가 요구사항 해석, 계획, 최종 리뷰와 통합을 맡고, 하위 티어가 코드 탐색, 구현, 테스트와 자료 조사처럼 범위가 좁고 반복적인 일을 맡는다. 질문이 어떤 모델이 가장 좋은가에서 어떤 일을 어떤 모델에 맡기는가로 바뀐다.

- **구성 수단(Codex 기준)**: 커스텀 에이전트는 `~/.codex/agents/`(개인)나 `.codex/agents/`(프로젝트)에 TOML 파일 하나당 하나씩 정의하고, 파일 안에 `model`, `model_reasoning_effort`, `sandbox_mode`를 둘 수 있다. 전역 기본값은 `config.toml`의 `[agents]`(`default_subagent_model`, `default_subagent_reasoning_effort`)이고, 아무것도 지정하지 않으면 서브에이전트는 부모의 모델과 추론 수준을 상속한다. 언제 위임할지는 AGENTS.md나 SKILL.md에 적어 두면 Codex가 따른다. 공식 예시도 읽기 전용 탐색 에이전트에 `gpt-6-luna`, 리뷰 에이전트에 `gpt-6-sol`을 배정하며, 같은 문서는 GPT-6 Sol과 GPT-6 Luna를 기본 선택지로 안내하고 GPT-5.6 계열은 롤아웃 기간 동안 유지한다고 밝힌다(2026-09-29 공식 문서 확인)
- **구성 수단(Claude Code 기준)**: `opusplan` 별칭은 plan 모드에서 Opus, 실행에서 Sonnet으로 자동 전환해 계획과 구현의 모델을 나눈다. 공식 도움말은 Opus가 턴당 Sonnet의 몇 배를 쓰고 Sonnet은 Haiku보다 많이 쓴다며 계획은 Opus, 실행은 Sonnet을 권한다. 2026-09-30 API 단가로는 Opus 5.5가 Sonnet 5.5의 2배, Fable 5.1이 Opus 5.5의 2.5배이고(2026-11-09 이후의 5.2 단가와 역할 안내는 [[Claude-Fable-5-Mythos-5#5.2 세대의 변경점 (2026-11-16 확인)|5.2 세대의 변경점]] 참고), 실제 소비는 effort와 사고 토큰에 따라 달라진다. 서브에이전트는 정의 파일의 `model` 필드로 따로 고른다([[Claude-Code-Extension-Reference|확장 메커니즘]])
- **상위 지휘, 하위 실행**: 공개된 오케스트레이터 사례는 탐색, 구현, 조사, 테스트를 하위 티어 에이전트가 차례로 맡고, 독립 리뷰와 최종 통합을 상위 티어가 맡는 순서를 쓴다. 역할 파일, AGENTS.md와 호출용 스킬을 한 묶음으로 배포하는 형태다
- **서로 다른 모델의 교차 검토**: 한 모델이 계획을 쓰면 다른 벤더 모델이 승인할 때까지 계획을 검토하고, 저가 모델이 구현한 뒤 계획 작성 모델이 변경분 전체를 읽고 고친다. 마지막에 검토 모델이 계획 대비 코드를 승인할 때까지 다시 본다. 프레임워크나 MCP 없이 CLI를 부르는 셸 스크립트 하나로 만든 사례가 있고, 효과의 원천은 도구 개수보다 서로 검토하게 만드는 구성이라는 주장이다. 구현과 리뷰를 서로 다른 에이전트 제품에 나눠 맡기는 경험칙도 같은 계열이다
- **반대 방향 조합**: 최상위 모델의 사용량이 제한될 때 한 단계 아래 모델로 스펙, 구현 계획, 테스트 계획 문서까지 만들고, 그 문서를 상위 모델에 넣어 구현만 맡긴다. 비싼 토큰을 문서로 확정한 결정의 실행에만 쓰는 방식이다
- **대량 분류의 분담 사례**: 한 공개 개인 프로젝트는 상위 모델(Opus 5.5, 기본 추론 강도 medium)이 Hacker News 댓글 전체를 내려받아 거르고, 워크플로로 묶은 하위 모델(Sonnet)을 돌린 뒤 스팸을 지웠다(작성자 글이 적은 순서). 영상을 추천한 댓글 약 4만 건에서 150개 주제의 YouTube 영상 6,454개를 뽑았고, 작성자는 약 2시간이 걸렸다고 적었다. 작성자는 코드를 읽거나 쓰지 않고 터미널 명령도 직접 실행하지 않았으며, API 키 발급, 서버 생성과 도메인 구입은 손으로 했다. 사이트 데이터의 내보내기 파일을 제공해 각자 자기 에이전트로 변형을 만들게 했고, 앱 코드는 글에 연결하지 않았다. 결과만 확인하는 운영은 개인용 도구라서 성립하며 제품에는 [[Developer-Role-AI-Era#개인용 도구와 제품의 성공 기준|다른 성공 기준]]이 적용된다. 비용, 분류 정확도와 단일 모델 대비 비교는 공개되지 않았다
- **한 작업 안의 양방향 전환**: Google Antigravity의 Orchestrator(2026-11-12)는 첫 프롬프트로 모델 하나를 고르는 정적 라우터와 달리, 한 작업 안에서 Carbon이 계획과 재계획을, Hydrogen이 편집과 테스트 실행을 맡고 Hydrogen이 막히면 Carbon으로 되돌린다고 소개된다. 에스컬레이션을 세션 안에서 자동화한 형태이며, 할당량과 속도 수치의 벤치마크 판은 발표마다 다르게 적혀 있다([[Gemini-4-Argon#Antigravity Orchestrator: 한 작업 안에서 모델을 오간다|Antigravity Orchestrator]]). Meta도 Muse Ember 발표에서 가장 어려운 문제는 Muse Wonder가 계획하고 Ember가 물량을 처리하는 조합을 권한다

한계와 반론:

- 서브에이전트는 각자 모델과 도구를 돌리므로 같은 작업의 단일 에이전트 실행보다 토큰을 더 쓴다(공식 문서). 병렬 쓰기 작업은 충돌과 조정 비용이 커서 공식 문서도 탐색, 테스트, 요약 같은 읽기 위주 작업부터 병렬화하도록 권한다
- 캐시는 모델마다 따로 있어 같은 대화를 다른 모델로 이어 가면 캐시를 읽지 못하고 대화 전체를 다시 처리한다. `opusplan`도 plan 모드를 드나들 때마다 모델이 바뀌어 캐시를 새로 만든다(2026-10-05 Claude Code 문서 확인, [[LLM-Prompt-Caching#세션 분기로 공통 맥락 재사용|세션 분기의 캐시 조건]]). 하위 티어 결과를 상위 티어가 다시 정리하는 부담까지 더해 단일 모델을 중간 추론 수준으로 쓰는 편이 실제로 빠르고 효율적이었다는 사용자 경험도 많다
- 위 효과는 모두 개별 사례의 주장이고 측정 조건이 공개되지 않았다. 도입 전에 같은 과업에서 단일 모델 대비 품질, 시간과 비용을 [[LLM-Eval-Strategy|eval]]로 비교한다

역할과 검토 루프를 모델 밖의 구조로 고정하는 관점은 [[Harness-Engineering|하네스 엔지니어링]], 서브에이전트가 도구 호출 루프 위에서 도는 방식은 [[Codex-Agent-Execution-Model|Codex 동작 원리]]에서 다룬다.

## 체크포인트

- 모든 호출을 플래그십으로 보내고 있지 않은가. 작업 난이도별로 티어를 나눴는가.
- 하위 티어가 우리 eval 합격선을 넘는지 측정했는가, 아니면 막연히 비싼 걸 쓰는가.
- 사용자 대면 실시간 경로에서 지연 예산을 티어 선택에 반영했는가.
- 상위 티어 미가용, 레이트리밋 시 강등, 폴백 경로가 있는가.
- 쓰려는 최신 모델이 일반 공개됐는가, 아직 한정 프리뷰인가.
- 역할별로 티어를 나눴다면 단일 모델 대비 이득을 같은 과업으로 측정했는가, 캐시 손실과 결과 정리 비용까지 셈했는가.

## 사례

2026년 6월 OpenAI는 GPT-5.6 세대를 Sol(플래그십), Terra(균형형, 직전 세대 수준 성능을 약 2배 싸게), Luna(저비용형)의 3티어로 공개했다. 출시 초기에는 미국 정부와 계획을 공유한 뒤 약 20곳의 신뢰 파트너에게만 API, 코딩 도구로 한정 개방하고, 출시 전 70만 A100 시간 이상의 자동 레드팀 테스트를 거쳤다고 밝혔다. 3단 티어 구조와 프런티어 단계적 출시가 함께 나타난 사례다. 세 모델 모두 `none`부터 `max`까지 같은 추론 수준을 지원하므로 Sol을 구분하는 것은 추론 강도 게이팅이 아니라 성능과 단가다. `ultra`는 GPT-5.6 API 기능이 아니라 Codex 실행 모드다.

- **명명 체계 명시화**: 숫자 = 모델 세대, Sol/Terra/Luna = 독립 개발 주기를 갖는 지속적 성능 등급 — 티어 구조가 브랜드 규칙으로 고정됨
- **출시 당시 가격 (2026-06, 1M 토큰)**: Sol 입력 $5 / 출력 $30, Terra $2.50 / $15, Luna $1 / $6. 이후 가격은 바뀔 수 있는 출시 스냅샷이다.
- **현재 공식 가격 (2026-09-04 확인, 1M 토큰)**: Sol 입력 $4 / 출력 $20, Terra $2 / $12, Luna $0.20 / $1.20. Luna처럼 티어 간 차이가 절반보다 훨씬 큰 경우도 있으므로 공식 가격을 다시 확인한다.
- **추론과 실행 모드**: `max` 추론과 Responses API의 Multi-agent 베타는 Sol, Terra와 Luna 모두 지원한다. 품질 우선의 별도 API 실행 모드는 `reasoning.mode: "pro"`이고 Codex의 `ultra`와 구분한다
- **캐싱 요금 구조 변화**: 명시적 캐시 중단 지점 + 최소 30분 유지, **캐시 쓰기가 기본 입력의 1.25배 과금**(읽기는 90% 할인 유지) — 캐시를 쓸수록 무조건 이득이 아니라 재사용률이 손익분기를 정하는 구조로
- **서드파티 고속 서빙**: 전용 하드웨어 사업자(Cerebras)를 통한 초당 750토큰 제공 — 서빙 속도가 별도 경쟁 축으로 분리

2026-11-04 확인한 OpenAI API 변경 이력과 모델 페이지는 2026-10-26 나온 GPT-6.1 Terra를 시각 추론, 정밀한 컴퓨터 사용, 명확하고 자연스러운 글쓰기를 위한 빠르고 효율적인 모델로 소개하고, 모델 페이지는 제품 사진과 카탈로그 항목 대조, 기술 도면 해석, 애플리케이션 화면 조작, 글 초안 작성과 수정을 쓰임으로 들며 도구 목록에 `computer_use`를 둔다. 모델 선택 가이드는 제공한 자료에 근거한 간결한 글쓰기, 목표 결과가 분명한 컴퓨터 사용 작업과 범위를 한정한 코드 수정에 써 보라고 권하면서, 같은 입력과 reasoning effort로 GPT-6.1 Sol과 비교하고 컴퓨터 사용 작업은 저장된 결과와 완료 보고의 정확성을 확인하라고 안내한다. 같은 날 가격표의 단가는 100만 토큰당 입력 $1, 출력 $5(입력 272K 이하)로 GPT-6.1 Sol의 절반이다. Terra라는 이름은 이어지지만 GPT-6 가이드의 라인업은 균형(Balanced speed, cost, and intelligence)을 GPT-6.1 Sol에 붙이고 GPT-6.1 Terra는 빠르고 효율적인(Fast and efficient) 모델로 두며, GPT-5.6 Terra에서 옮길 때는 대표 이미지와 워크플로에서 같은 reasoning effort로 두 모델을 비교하라고 안내한다. 그래서 GPT-5.6 세대의 균형형 설명을 그대로 옮기지 않고, 공식 문서가 내세운 쓰임에 맞는 자기 과업의 [[LLM-Eval-Strategy|eval]]로 다시 잰다(적용 제안).

## 관련 문서

- [[LLM-Eval-Strategy|LLM Eval 전략]] — 어느 티어가 합격선을 넘는지 측정
- [[LLM-Workflow-Patterns|LLM 워크플로우 패턴]] — 단계별 모델 분기, 데이터 vs 모델
- [[LLM-Decision-Models-Use-Cases|결정 모델]] — 라우터와 분류 단계를 선택지별 확률로 분기
- [[Production-Agent-Architecture|프로덕션 에이전트 아키텍처]] — Lazy Load, 고가용성, 폴백
- [[LLM-Market-Landscape|생성형 AI 시장 경쟁 구도]] — 벤더 구도, 가격 경쟁
- [[Harness-Engineering|하네스 엔지니어링]] — 역할 분리와 검토 루프의 구조화
- [[Codex-Agent-Execution-Model|Codex 동작 원리]] — 서브에이전트와 도구 호출 루프
- [[Model-Release-Claims|모델 발표 수치 읽기]] — 자체 보고 점수, 비용 절감률과 속도 수치의 조건

## 출처

- [HackerTube — Andrej Karpathy](https://karpathy.bearblog.dev/hacker-tube/) — 2026-10-31 글. 2026-11-16 본문에서 모델과 추론 강도, 처리 순서, 영상과 댓글 수, 소요 시간, 데이터 내보내기를 대조
- [세계 최고 AI 엔지니어 카파시가 실제로 AI를 쓰는 법 — YouTube, Tech Bridge](https://www.youtube.com/watch?v=lcp0_GnT54o) — 2026-11-07 공개, 2026-11-16 음성 인식 전사 전체 확인. 제3자가 정리한 영상이며 작성자 글로 확인된 내용만 반영
- [오픈AI, 차세대 AI 'GPT-5.6' 공개, 정부 승인 파트너만 우선 사용 — 리드경제](https://www.leadeconomy.co.kr/news/articleView.html?idxno=8339)
- [Previewing GPT-5.6 Sol: a next-generation model — OpenAI](https://openai.com/index/previewing-gpt-5-6-sol/)
- [차세대 모델 GPT-5.6 Sol 미리 살펴보기 (한국어판) — OpenAI](https://openai.com/ko-KR/index/previewing-gpt-5-6-sol/)
- [OpenAI API, Compare models](https://developers.openai.com/api/docs/models/compare) (2026-09-04 가격 확인)
- [OpenAI API, Models](https://developers.openai.com/api/docs/models) (2026-09-04 플래그십 확인)
- [OpenAI API, GPT-5.6 모델 가이드](https://developers.openai.com/api/docs/guides/latest-model) (같은 주소가 2026-11-04에는 Using GPT-6 페이지를 연다. 이날 GPT-6 라인업의 모델별 설명과 GPT-5.6 Terra에서 옮길 때의 비교 안내 확인)
- [OpenAI API, GPT-5.6 Luna](https://developers.openai.com/api/docs/models/gpt-5.6-luna)
- [OpenAI API, Pricing](https://developers.openai.com/api/docs/pricing) (2026-10-06 GPT-6 계열과 GPT-5.6 가격 확인, 2026-11-04 GPT-6.1 Terra 단가 확인)
- [OpenAI API, GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra) (2026-11-04 소개 문구, 쓰임 예시와 `computer_use` 도구 지원 확인)
- [OpenAI API, Model selection](https://developers.openai.com/api/docs/guides/model-selection) (2026-11-04 GPT-6.1 Terra 권장 쓰임, GPT-6.1 Sol 비교와 컴퓨터 사용 결과 확인 안내 확인)
- [OpenAI API, Changelog](https://developers.openai.com/api/docs/changelog) (2026-11-04 확인, 2026-10-26 GPT-6.1 Terra 출시 항목)
- [Gemini API, Pricing](https://ai.google.dev/gemini-api/docs/pricing) (2026-10-06 Gemini 3.1 Pro Preview 가격 확인, 2026-11-16 aistudio.google.com/docs/pricing으로 옮겨진 주소에서 Gemini 4 Hydrogen의 단가와 길이 구간 없음 확인)
- [Introducing Our Smallest, Most Efficient Model: Muse Ember — Meta AI Research](https://research.meta.ai/blog/muse-ember) (2026-11-09 게시, 긴 프롬프트의 단가 구간과 Muse Wonder와의 조합 권장 확인)
- [Gemini 4 Hydrogen and Orchestrator — Google Antigravity](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/) (2026-11-12 게시, Orchestrator의 전환 흐름과 수치의 벤치마크 판 표기 확인)
- [DeepSeek API Docs, Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/) (2026-10-26 모델 판, 한도, 시간대별 단가, Search와 Fetch 과금, 이전 이름의 처리 확인)
- [DeepSeek API Docs, Change Log](https://api-docs.deepseek.com/updates/) (2026-09-10 이름 변경, 2026-10-17 판 교체와 하네스 권고 항목)
- [Hugging Face, deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) (2026-10-26 벤치마크 표의 하네스 조건, 라이선스와 safetensors 파라미터 표시 확인)
- [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression — arXiv, DeepSeek-AI](https://arxiv.org/abs/2609.19969) (2026-10-27 백본과 단계별 활성 파라미터 확인)
- [Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku — Claude Blog, Addy Osmani](https://claude.dev/blog/which-claude-model-should-you-build-with) (2026-11-09 게시, 2026-11-25 작업별 모델과 effort 표, effort 단계별 비용과 점수, 에스컬레이션 순서, 분담과 advisor 실험, 서브에이전트와 캐시 안내, 단가 확인)
- [Claude Code Docs, Subagents](https://code.claude.com/docs/en/sub-agents) (2026-11-25 내장 Explore의 모델과 같은 이름 서브에이전트의 우선 확인)
- [AI Costs: Tokens, Energy, Model Choice & API Keys (Stanford CS193T Lecture 7) — YouTube, Stanford Online](https://www.youtube.com/watch?v=l07K2cdLofM) — 2026-11-19 업로드, Cynthia Bailey 강의의 음성 인식 전사 전체 확인. AI 튜터의 가드레일 단계와 규정 질의응답 챗봇 사례를 판정 기준별 티어와 반복 지연 항목에 반영했다. 강의가 비교한 OpenAI 모델 표는 슬라이드에만 있어 옮기지 않음
- [클로드 비용 40% 줄이고 결과는 더 좋게, 앤트로픽이 공개한 모델 고르는 법 — YouTube, 투더제이 TTJ](https://www.youtube.com/watch?v=H1-mQl-SY40) — 2026-11-15, 모델 선택 가이드의 학습 계기이며 수치는 원문 블로그로 대조
- [Anthropic Platform Docs, Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) (Anthropic 라인업, 티어별 가격, 2026-09-30 현재 모델 확인, 2026-10-06 재확인, 2026-10-12 Haiku 5.5 반영, 2026-11-25 Fable 5.2 단가와 API 기본 effort 확인)
- [Introducing Claude Haiku 5.5 — Anthropic](https://www.anthropic.com/claude-haiku-5-5)
- [Anthropic Platform Docs, What's new in Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5)
- [Anthropic Platform Docs, Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview)
- [Anthropic Platform Docs, Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)
- [Anthropic Platform Docs, Pricing](https://platform.claude.com/docs/en/about-claude/pricing) (2026-10-12 Haiku 5.5 단가 구간 확인)
- [Anthropic Platform Docs, Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Anthropic Platform Docs, Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Anthropic Platform Docs, Steering thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)
- [Introducing Claude Opus 5.5 — Anthropic](https://www.anthropic.com/claude-opus-5-5)
- [Claude Sonnet 5.5 (Max, Default Fallback) Intelligence, Performance & Price Analysis — Artificial Analysis](https://artificialanalysis.ai/models/claude-sonnet-5-5) (2026-10-18 과업당 비용과 생성 토큰 확인)
- [Claude Opus 5.5 (Max, Default Fallback) Intelligence, Performance & Price Analysis — Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-5) (2026-10-18 과업당 비용과 생성 토큰 확인)
- [Route and orchestrate models with GitHub Copilot Fusion — GitHub Changelog](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) (2026-11-01 GA, 실행 패턴, 지원 클라이언트, 과금과 성능 주장 확인)
- [GitHub Docs, About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) (2026-11-01 Critique 동작, 요금제별 effort 단계, 모델 정책과 한계 확인)
- [GitHub Copilot Fusion orchestrates Anthropic and OpenAI models to balance performance and cost — Artificial Analysis](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost) (2026-10-28 게시, 2026-11-01 Fusion max 설정의 Coding Agent Index 결과 확인)
- [Claude Code Docs, Model configuration](https://code.claude.com/docs/en/model-config) (opusplan 확인)
- [Claude Code Docs, How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) (모델별 캐시, opusplan 전환의 캐시 재생성)
- [Claude Help Center, Models, usage, and limits in Claude Code](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)
- [OpenAI Codex, Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) (2026-09-29 커스텀 에이전트 설정 확인)
- [OpenAI Codex, Models](https://learn.chatgpt.com/docs/models) (2026-09-29 GPT-6 Sol, Luna 확인)
- [Codex 역할 분리 오케스트레이터 소개 — Threads, vibe.itji](https://www.threads.com/@vibe.itji/post/Dc-WSSBD9Os)
- [서로 검토하는 멀티 모델 코딩 파이프라인 — Threads, claudical_official](https://www.threads.com/@claudical_official/post/Daw9YLkD3qu)
- [기획은 하위 모델, 구현은 상위 모델 — Threads, dev.inniverse](https://www.threads.com/@dev.inniverse/post/Dac6StsCbgH)
- [인프런, 널널한 개발자, 앤트로픽 AI 모델별 특징](https://www.inflearn.com/courses/lecture?courseId=344484&unitId=498589)
- [이제 AI 괴롭히면 차단, 하이쿠5.5, 클로드 스타트업 지원 프로그램 소식 — YouTube, ZeroCho TV](https://www.youtube.com/watch?v=C3AmewdOnk0)
- [IT뉴스 - 딥시크 미쳤다, Gemini 4, Muse Wonder, Spark Open, 오픈AI 스파이, GPT-Live-1.1, Fish Audio Drama 3, 테슬라 등 — YouTube, 조코딩 JoCoding](https://www.youtube.com/watch?v=xUrRNBz4j1I) — 2026-10-18, DeepSeek 사례의 학습 계기이며 단가, 판과 점수는 공식 문서와 모델 카드로 대조
- [6.1 Terra. Computer Use를 찢어버린 GPT — YouTube, 코드팩토리](https://www.youtube.com/watch?v=UBY1C7n3FZA) — 2026-10-27, GPT-6.1 Terra 포지셔닝의 학습 계기이며 공식 설명은 OpenAI 변경 이력, 모델 페이지와 모델 선택 가이드로 대조. 영상 속 벤치마크 차트의 수치와 비용 비교는 출시 글을 직접 열람하지 못해 채택하지 않았다
