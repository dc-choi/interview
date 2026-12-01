---
tags: [palantir, foundry, time-series]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Foundry 시계열 identity, schema와 sync"]
---

# Foundry 시계열 identity, schema와 sync

Foundry 시계열은 관측점, 시계열을 찾는 참조와 Ontology 객체 metadata를 분리한다. Sync가 존재한다는 것만으로 객체의 시계열이 올바르게 연결되거나 모든 최신 관측이 조회된다고 보장하지 않는다. 아래는 2026-10-16 공식 문서 기준이며 조회 오류 진단, TSP formatter 위치와 Measures 전환은 2026-10-26에, TSP 설정 경로, default TSP, primary key 식별자 열 복제, formatter의 property 참조, sync 생성 위치와 기본 schedule 같은 운영 설정, 고급 setup의 object type 구성 단계는 2026-12-01에 확인했다. 실제 sync를 생성하지 않았다.

## 세 가지 데이터 계약

| 구성 | 저장하는 것 |
|---|---|
| Time-series data | series ID, timestamp, value의 관측 행 |
| Sync | dataset/stream을 색인해 series ID로 조회하는 resource |
| Object backing dataset/TSP | object primary key와 series ID 참조, label/unit 등의 metadata |

일반 TSP는 object type의 string property를 시계열 참조로 설정한다. TSP 자체를 primary key나 title로 사용할 수 없다. 업무 ID와 series ID가 같더라도 별도 property로 매핑한다. 시계열이 객체 자신을 추적해 series ID가 primary key와 같으면 backing dataset에 식별자 열을 복제한다. 예를 들어 `tool_id`와 `tool_id_ts`에 같은 값을 채우고 `tool_id`를 primary key, `tool_id_ts`를 별도 string property로 매핑한 뒤 그 property를 TSP로 고른다. 빈 참조나 sync와 다른 series ID는 해당 객체의 series를 불러오지 못한다. 조회 시 `no time series data exists` 오류는 time series dataset/sync와 object backing dataset 사이의 series ID 매핑 불일치에서 올 수 있다. 두 dataset의 series ID 집합은 교집합이 있어야 하고 같은 집합이 이상적이다. Object type의 series ID property 구성도 함께 확인한다.

모든 객체에 같은 종류의 관측이 있으면 root object의 TSP, 일부만 가지거나 sensor 구성이 다양한 경우 linked sensor object가 적합하다. Sensor type은 default TSP 하나, root link와 sensor name이 필요하며 한 root에 연결된 sensor 이름은 고유해야 한다. Primary key와 sensor name, series ID는 서로 다른 책임이다.

## Sync schema와 타입

Series ID는 string, timestamp는 Timestamp 또는 Long, value는 Integer/Float/Double/String이다. Long timestamp는 seconds/milliseconds/microseconds/nanoseconds를 명시한다. String value는 categorical series이며 series별 최대 10,000 variant를 넘으면 해당 series ID가 error 상태로 조회되지 않는다고 명시한다.

Glossary는 정확히 세 열을 설명하지만 sync reference에는 optional streaming ingestion-time Timestamp도 있다. 구성 화면의 지원 schema를 확인하고 공통 최소 세 열과 추가 metadata를 구분한다. 한 sync의 value column에 numeric과 categorical을 혼합할 수 없다.

하나의 series 전체 값은 한 sync에 있어야 한다. 여러 backing dataset을 view로 묶는 최적화는 그 view를 하나의 sync로 조회하는 별도 구성이다. 여러 sync의 qualified ID를 사용한다는 것을 한 series를 여러 독립 sync로 임의 분할해 합친다는 뜻으로 해석하지 않는다.

## Qualified series ID

여러 sync를 받는 TSP는 OSv2가 필요하고 `seriesId`와 `syncRid`를 가진 JSON string 참조를 사용한다. 문서의 형식 계약은 newline/space 없는 JSON이다. Series ID만으로 우연히 다른 sync의 series와 연결되지 않도록 한다. Optimized sync builds는 TSP/qualified-ID 조회만 사용할 때 권장되며 global series-ID uniqueness를 요구하지 않는다.

Sensor TSP가 numeric/categorical sync를 함께 사용하면 sensor별 `Is categorical` Boolean이 필요하다. Sensor object type의 unit/interpolation은 base formatter가 아니라 sensor object type configuration에서 지정한다. 일반 TSP의 unit/interpolation은 TSP별 formatter로 설정하며, Ontology Manager에서 time series object type의 Capabilities 탭 Time Series Properties 절에서 찾거나 다른 value formatter처럼 Properties 탭에서 편집한다. Unit formatter는 주로 axis label 등의 표시 설정이므로 자동 수치 변환이라고 생각하지 않는다. 한 TSP 안의 series마다 unit이나 interpolation이 다르면 formatter가 같은 object type의 다른 string property를 가리키게 해 객체별로 값을 줄 수 있고, 그럴 필요가 없으면 표준 값 목록에서 고른다.

## TSP 설정 경로와 default TSP

TSP는 Ontology Manager에서 object type의 Capabilities 탭에 구성한다. Setup assistant는 `https://<domain>/workspace/ontology/home/overview/time-series-setup`으로 직접 열거나, timestamp 열이 있는 dataset preview의 Analyze data 메뉴에서 Set up time series를 골라 시작한다. 중간에 닫았으면 Ontology Manager에서 object type의 Capabilities 탭으로 가거나, 같은 두 경로로 setup assistant를 다시 열어 이어서 진행한다. TSP 추가 대화상자는 series ID를 담은 string property 선택, sync 선택(여러 sync면 qualified series ID 필요), sensor object type 여부 결정 순서다. 항공 use case 예시는 Capabilities 탭의 Time series property 절에서 + Add를 누르고, 기존 property를 고른 뒤 Set as default time series property를 선택해 Quiver에 자동으로 나타나게 하고, Pipeline Builder에서 만든 sync를 연결한다. 하나의 sync가 필요한 series ID를 모두 담고 있으면 새 TSP에도 같은 sync를 고를 수 있어 TSP마다 sync를 새로 만들 필요가 없다.

항공 sensor use case(2026-12-01 확인)는 sensor object type을 네 단계로 구성한다. 먼저 sensor dataset을 backing으로 `Flight Sensor` object type을 만들고 `unique_sensor_flight_id`를 primary key, `Title` 열을 title로 둔다. 다음으로 Capabilities 탭에서 `Flight Sensor Series Id` property를 TSP로 추가해 default로 지정하고 Pipeline Builder에서 만든 sync를 고른다. 세 번째로 `Flight Sensor`(Many)와 `Flight`(One) 사이에 link type을 만들고 `flight_id`를 foreign key로 둔다. 마지막으로 time series 절에서 sensor object type toggle을 켜고, Sensor link에 이 link를, link name에 `Series Name` 열을 지정한 뒤 Units를 고르고 저장한다. 애플리케이션은 sensor 데이터를 이 series 이름으로 보여 준다. Is categorical과 Internal interpolation은 sensor object type의 property에서 가져올 수 있지만 이 use case에서는 필수가 아니다. Is categorical은 categorical과 numeric 값을 구분해야 할 때만 필요하고, Internal interpolation은 Quiver 같은 앱이 인접한 data point 사이의 값을 추정하게 한다. Primary key, series ID property와 series 이름 열이 서로 다른 열이라는 점이 앞의 책임 분리와 맞는다.

Code Repository로 직접 구성하는 고급 경로에서는 object type backing dataset도 직접 만든다. Time series dataset을 만드는 같은 transform에서 series ID의 distinct 집합을 뽑아 metadata를 붙일 수 있고, incremental pipeline이면 merge and append 패턴을 쓸 수 있다. 문서의 단계 번호는 입력 데이터, sync 생성과 TSP data source 추가, backing dataset, object type 순이며 아래는 각 단계의 요점이다. Object type은 표준 생성 절차나 dataset preview의 All actions, Create object type으로 만들고 이때 TSP로 쓸 property를 지정한다. Sync를 TSP의 data source로 추가한 뒤 Ontology Manager에서 Save해야 하며, 새 object type을 처음 저장했으면 초기 indexing이 끝나기 전까지 TSP를 분석할 수 없다. Index 상태는 그 object type의 Datasources 탭에서 확인한다.

Object type마다 TSP 하나를 default TSP로 지정할 수 있고, 처음 구성한 TSP가 default가 된다. 일부 application은 default TSP를 사용자 조작 없이 표시한다. 예를 들어 Quiver의 object property time series card는 따로 지정하지 않으면 default TSP를 가리킨다. Sensor object type의 유일한 TSP는 default여야 한다. Quiver card처럼 지정이 없으면 default를 쓰는 화면이 있으므로, TSP가 여럿이면 어느 것을 default로 둘지 확인한다(문서의 권고가 아닌 적용 판단).

## Measures에서 sensor object type으로

Measures는 sensor object type 이전에 쓰던 시계열 모델이다. 2026-10-26 확인 기준 deprecation이 진행 중이며 비슷한 workflow에는 sensor object type을 대신 쓸 수 있다고 안내한다. Ontology Manager의 Capabilities 페이지에 문서 그림과 같은 Measure 경고가 보이면 그 object type은 Measure로 구성됐던 것이다. Time Series 절에 Get started 버튼이 보이면 미전환, Sensor object type 부분에 green check와 All complete가 보이면 전환 완료다. 둘 다 아니면 일부만 전환된 상태이므로 화면 안내에 따라 마무리한다.

Backing sync를 확실히 모르면 전환을 권장하지 않으며, 그래도 전환하려면 Palantir Support에 문의하도록 안내한다. 순서는 backing sync 확인, TSP가 아닌 primary key 확보(필요하면 교체), Capabilities 페이지의 Get started 실행이고 마지막에 변경을 Ontology에 저장한다. Sync가 여러 개면 qualified series ID를 구성한다. Series ID가 아닌 열을 primary key로 쓸 수 있으면 추가 작업이 없고, series ID 열을 primary key로 쓰던 Measure는 TSP를 primary key로 쓸 수 없으므로 새 key 열을 만든다. 여러 sync 때문에 series ID 열을 qualified 형식으로 바꿨다면 원래 series ID 열이 고유할 때 primary key로 쓸 수 있다. Sensor의 `Is categorical` Boolean은 Measures 설정에서 `is_enum`이라고 불렀다.

이 전환 절차는 Measure를 참조하던 분석이나 [[Palantir-Rules-Time-Series-and-Custom-Pipelines|시계열 Foundry Rules]]의 measures 기반 workflow를 어떻게 바꾸는지 다루지 않는다. 전환 전에 downstream 소비처를 따로 확인한다.

## Pipeline 설계와 원본 추적

넓은 sensor table은 unpivot하여 measurement name/value로 나누고 object ID와 measurement를 조합해 series ID를 구성한다. Sensor metadata는 관측점과 분리하여 sensor당 한 행을 만든다. Key 구성의 separator 충돌, null 제거와 duplicate timestamp 정책은 명시적으로 정한다.

좌표 시계열은 latitude/longitude TSP를 각각 만들고 track capability에 연결할 수 있다. 위치 history를 scalar numeric series로 처리하는 경우와 geotemporal series를 쓰는 경우는 별도 데이터 모델 선택이다. Timestamp와 object identity가 맞는지 확인한다.

공개 tutorial에는 example ID 불일치와 산술 불일치가 있다. 예를 들어 항공 집계의 33+34가 77로 표시되고 airport ID가 series ID에서 다르게 쓰인 표가 있다. 좌표 tutorial도 backing schema에 ship ID를 남기는 표와 그 열을 drop하라는 문장이 충돌한다. 표의 값을 정답 fixture나 무손실 pipeline recipe로 복사하지 않는다.

Sensor tutorial은 series ID를 primary key로 재사용할 수 있다고 표현하지만 현재 TSP setup은 TSP property를 primary key로 금지한다. 값 자체가 같은 별도 비-TSP key property를 두는 방식과 property 매핑 제약을 구분한다.

## 구성 소유권과 sync 운영 설정

Time Series Catalog에서 sync를 만들 때 저장 위치는 time series dataset을 담거나 reference로 가져온 Project여야 한다. 기본 설정은 input dataset이 갱신되면 sync build를 예약하며 문서도 최신 유지를 위해 이를 권한다. Streaming sync의 Monitors 탭은 기본으로 checkpoint dataset의 metric을 보여 준다. Spark나 Flink compute profile 지정은 가능하지만 필요한 경우가 드물다고 안내한다.

Pipeline Builder에서 만든 sync는 Builder가 관리 가능한 설정을 다음 pipeline 실행 때 덮어쓴다. Catalog에서 mapping을 직접 수정했더라도 영구히 유지된다고 가정하지 않는다. Sync를 저장/빌드한 것과 Ontology mapping을 저장하고 초기 indexing이 끝난 것은 다른 단계다.

기존 sync와 겹치는 ID를 새 sync로 overwrite하는 고급 설정은 기존 sync를 실패하게 만들며 stream input에는 제공되지 않는다. 가역적 화면 편집처럼 취급하지 않는다. 이 문서는 실제 데이터 이동이나 overwrite를 실행하지 않았다.

## 출처

- [Palantir Time series, time-series](https://www.palantir.com/docs/foundry/time-series)
- [Palantir Time series, advanced-setup](https://www.palantir.com/docs/foundry/time-series/advanced-setup)
- [Palantir Time series, create-or-select-ts-ot](https://www.palantir.com/docs/foundry/time-series/create-or-select-ts-ot)
- [Palantir Time series, create-sensor-ot](https://www.palantir.com/docs/foundry/time-series/create-sensor-ot)
- [Palantir Time series, faqs](https://www.palantir.com/docs/foundry/time-series/faqs)
- [Palantir Time series, geospatial-time-series-ontology](https://www.palantir.com/docs/foundry/time-series/geospatial-time-series-ontology)
- [Palantir Time series, geospatial-time-series-pipeline](https://www.palantir.com/docs/foundry/time-series/geospatial-time-series-pipeline)
- [Palantir Time series, geospatial-time-series-use-case](https://www.palantir.com/docs/foundry/time-series/geospatial-time-series-use-case)
- [Palantir Time series, geospatial-time-series-use-case-map](https://www.palantir.com/docs/foundry/time-series/geospatial-time-series-use-case-map)
- [Palantir Time series, sensor-object-end-to-end](https://www.palantir.com/docs/foundry/time-series/sensor-object-end-to-end)
- [Palantir Time series, sensor-object-end-to-end-ontology](https://www.palantir.com/docs/foundry/time-series/sensor-object-end-to-end-ontology)
- [Palantir Time series, sensor-object-end-to-end-operational](https://www.palantir.com/docs/foundry/time-series/sensor-object-end-to-end-operational)
- [Palantir Time series, sensor-object-end-to-end-pipeline](https://www.palantir.com/docs/foundry/time-series/sensor-object-end-to-end-pipeline)
- [Palantir Time series, time-series-concepts-glossary](https://www.palantir.com/docs/foundry/time-series/time-series-concepts-glossary)
- [Palantir Time series, time-series-overview](https://www.palantir.com/docs/foundry/time-series/time-series-overview)
- [Palantir Time series, time-series-properties](https://www.palantir.com/docs/foundry/time-series/time-series-properties)
- [Palantir Time series, time-series-properties-use-case](https://www.palantir.com/docs/foundry/time-series/time-series-properties-use-case)
- [Palantir Time series, time-series-properties-use-case-ontology](https://www.palantir.com/docs/foundry/time-series/time-series-properties-use-case-ontology)
- [Palantir Time series, time-series-properties-use-case-operational](https://www.palantir.com/docs/foundry/time-series/time-series-properties-use-case-operational)
- [Palantir Time series, time-series-properties-use-case-pipeline](https://www.palantir.com/docs/foundry/time-series/time-series-properties-use-case-pipeline)
- [Palantir Time series, time-series-setup](https://www.palantir.com/docs/foundry/time-series/time-series-setup)
- [Palantir Time series, time-series-syncs](https://www.palantir.com/docs/foundry/time-series/time-series-syncs)
- [Palantir Time series, time-series-time-series-catalog](https://www.palantir.com/docs/foundry/time-series/time-series-time-series-catalog)
- [Palantir Time series, time-series-usage](https://www.palantir.com/docs/foundry/time-series/time-series-usage)

## 관련 문서

- [[Palantir-Time-Series]]
- [[Palantir-Quiver-Time-Series-Interpolation-and-Aggregation]]
- [[Palantir-Time-Series-Indexing-Performance-and-Usage|Foundry 시계열 색인, hydration과 사용량]]
- [[Palantir-Time-Series-Derived-Series-and-Access|Foundry derived series, 버전과 접근 권한]]
- [[Palantir-Time-Series-Alerting-State-and-Replay|Foundry 시계열 alerting의 상태, 지연과 재평가]]
- [[Palantir-Time-Series-Functions-and-Calculation-Semantics|Foundry 시계열 함수와 계산 의미]]
