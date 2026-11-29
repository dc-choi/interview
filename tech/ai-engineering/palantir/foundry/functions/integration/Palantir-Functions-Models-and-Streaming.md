---
tags: [palantir, functions, ontology]
status: done
verified_at: 2026-11-29
category: "AI엔지니어링(AIEngineering)"
---

# 모델 호출과 streaming 함수

## 모델 배포를 함수에서 사용

2026년 2월 이후 새로 만드는 model function은 모두 Ontology에 묶인다(그 전 함수는 모델의 space에 묶였다). TypeScript v2/Python은 Ontology-bound model function만 쓰고 v1의 기존 space-bound 호출과 구분한다. space migration 뒤 기존 게시 v1 함수의 호환성과 새 preview/tag에서 필요한 import 갱신은 다르다. API name으로 호출하는 Platform SDK query는 migration 즉시 깨진다.

Row-wise 호출은 tabular input/output이 각각 정확히 하나인 계약을 확인한다. 추가 입출력이 있으면 같은 방식으로 사용할 수 없다. 모델 네트워크 입력/출력 50MB와 함수 시간 한도는 함께 적용되며 Ontology Action edit 한도는 또 별개다.

구형 한국어 `model-functions`의 `@ModelFunction`은 primitive 계산을 model graph에서 쓰는 설명이다. 현재 live deployment wrapper나 자유로운 Ontology 조회 함수와 같은 것으로 합치지 않는다.

### import와 호출 경로

2026-11-29 functions-on-models 문서를 다시 대조한 절이다.

Model function은 direct model deployment(모델 페이지)나 Modeling Objective live deployment(배포 상세 페이지)에서 게시하며, 어느 쪽이든 모델과 같은 입출력 API를 가진 함수가 된다. 게시만으로 저장소에서 쓸 수 있는 것은 아니고 저장소마다 import해야 한다. 왼쪽 **Resource Imports**에서 **Add**, **Query Functions**를 고르고 게시할 때 정한 함수 이름으로 찾는다. Python과 TypeScript v2 저장소는 Ontology에 묶인 model function만 import할 수 있다. TypeScript v1은 **Models**로 import해도 Query Functions와 기능이 같다. Modeling Objective의 API Name 카드로 만든 legacy 함수는 **Modeling Objectives** 절에서 아직 import되지만 sunset 중이다(종료일은 문서에 없다).

| 저장소 | 호출 형태 |
|---|---|
| Python | `FoundryClient().ontology.queries.<함수>(df_in=[...])`, 결과는 `df_out` |
| TypeScript v2 | `client(<함수>).executeFunction({ df_in: [...] })` |
| TypeScript v1, Ontology-bound | `@foundry/ontology-api`에서 `Queries`를 import하고 `Queries.<API name>(...)` |
| TypeScript v1, space-bound | Resource imports 사이드바의 import snippet을 복사해 비동기 함수로 호출 |

표의 `df_in`과 `df_out`은 공식 예제 adapter의 입출력 이름이며 실제 이름은 각 모델의 adapter API를 따른다. Tabular input과 output이 하나씩인 모델은 row-wise 처리가 기본으로 켜진다. TypeScript v1 예제에서 row-wise 처리가 켜진 함수는 객체 하나의 속성을 받아 `prediction` 하나를 돌려준다. Row-wise를 끈 함수는 여러 객체를 `df_in` 배열로 보내고 `df_out[i]`를 입력 순서대로 객체에 붙여 `FunctionsMap<Flight, Double>`로 반환한다. 이 index 대응은 모델이 입력 행 순서대로 출력한다는 가정이므로 실제 adapter에서 확인한다(이 문서의 해석). 속성을 일일이 옮기기 싫으면 model API 입력을 Object나 ObjectSet으로 선언할 수 있다.

Space-bound 함수를 UI에서 Ontology-bound로 migration하면 이미 게시된 TypeScript v1 함수 버전은 계속 동작한다. 그러나 옛 import 구문을 인식하지 못해 소비 저장소의 preview와 새 release tag가 막힌다. Resource imports에서 새 model function 버전을 골라 `resources.json`을 갱신하고 코드를 query function 구문으로 바꿔야 한다. Platform SDK의 `Functions.Query`로 API name을 직접 부르는 소비자는 migration 즉시 깨지며, API name이 모든 버전에 걸쳐 한꺼번에 바뀌기 때문이다. 새 API name으로 고친다.

Marketplace는 저장소에 import된 model function을 추적한다. 지원되는 model function은 모델, direct deployment와 함께 패키징하거나 설치 입력으로 둘 수 있으며, 지원되지 않는 경우(objective deployment, 외부 source 등)는 [[Palantir-Model-Marketplace-Packaging]]을 따른다. Import 없이 Platform SDK로 직접 query하는 함수는 추적하지 않으므로 제품 패키지의 의존성 목록에 나타나지 않는다고 본다(이 문서의 해석). 50MB 한도의 모델 입출력 전송 시간도 함수 시간 한도에 포함되며, 시간 한도를 늘리려면 Palantir Support에 문의한다.

## Language model API

v1의 최신 `@foundry/languagemodelservice`는 Result의 ok/value를 처리하는 형태이고 legacy `@foundry/models-api` 예제는 직접 choices를 읽는 형태다. package 교체에는 반환 계약과 정적 분석 의존성 갱신이 필요하다.

v2/Python은 Foundry proxy endpoint, model alias, 주입된 인증 client/fetch를 통해 호환 SDK를 사용한다. 외부 OpenAI URL로 token을 보내는 예제로 해석하지 않는다. 모델 rate limit, 함수 elapsed time, 응답 크기를 함께 확인한다.

Streaming 함수는 Python Iterable/yield, TypeScript async generator/AsyncIterable로 chunk를 반환한다. OSDK streaming 호출은 beta이며 TypeScript unstable helper 또는 Python AllowBetaFeatures가 필요하다. 첫 chunk가 도착한 것과 전체 실행 성공은 다르며, 클라이언트는 중간 실패와 취소를 처리해야 한다.

## 출처

- [Palantir, functions-on-models](https://www.palantir.com/docs/foundry/functions/functions-on-models)
- [Palantir, language-models](https://www.palantir.com/docs/foundry/functions/language-models)
- [Palantir, language-models-legacy](https://www.palantir.com/docs/foundry/functions/language-models-legacy)
- [Palantir, language-models-python-tsv2](https://www.palantir.com/docs/foundry/functions/language-models-python-tsv2)
- [Palantir, model-functions](https://palantir.com/docs/kr/foundry/functions/model-functions/)
- [Palantir, streaming-functions](https://www.palantir.com/docs/foundry/functions/streaming-functions)

## 관련 문서

- [[Palantir-Functions]]

공식 문서를 대조한 내용이며 실제 Foundry 환경에서 실행 검증하지 않았다.
