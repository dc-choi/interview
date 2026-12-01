---
tags: [palantir, foundry, workshop]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Workshop 시계열과 분석 상태"]
---

# Workshop 시계열과 분석 상태

Time-series property는 단일 값과 달리 timestamped history를 나타낸다. Display용 transform과 summarizer를 구분한다. Transform은 새 series를 만들고 summarizer는 특정 range의 한 값 또는 두 요약의 차이를 만든다.

Time series property는 time series services가 설치된 Foundry 환경에서만 쓸 수 있으므로, 설계 전에 대상 환경의 제공 여부부터 확인한다. Workshop에서는 Chart XY, Map, Metric Card, Object Table이 transform 결과를 포함한 time series를 읽으며, Time series set variable을 만들거나 객체의 property에 직접 접근하는 두 경로가 있다. Summarizer는 aggregation type과 time range로 정의된다. Aggregation type은 Average, Count, Difference, First, Integral, Last, Min, Max, Product, Relative difference, Standard deviation, Sum, Time-weighted average다. 문서는 relative difference에 100을 곱해 백분율 변화율을 만드는 방법의 예로 Formula transform을 든다. Formula transform은 time series 입력에 적용되므로 summarizer가 낸 단일 값을 백분율로 표시하는 방법은 대상 widget에서 따로 확인한다.

Cumulative는 현재 point까지, rolling은 이전 fixed-size window(현재 포함), periodic은 alignment timestamp의 배수로 non-overlapping window를 만든다. Periodic output timestamp가 start인지 end인지도 정한다. Average와 time-weighted average는 irregular sampling에서 다르다. Difference/relative difference는 last-first와 first denominator이며 denominator0/non-finite 처리도 확인한다.

Derivative는 value/time, integral은 value×time unit conversion과 linear/left/right interpolation을 가진다. 수치적 integral을 derivative의 완전한 역함수로 일반화하지 않는다. Formula, shift, range filtering은 time alignment와 interpolation의 의미를 함께 검토한다. Baseline은 static/property/series summarizer로 만들며 측정 사실과 비교 기준은 별개다.

Relative time의 now는 처음 필요할 때 정해져 page reload 전까지 고정된다고 설명한다. 이는 여러 widget이 같은 now로 계산하게 하려는 것이다. Last week라는 label만 보고 wall-clock에 계속 움직이는 range로 가정하지 않는다. Exact range는 절대 timestamp라 바뀌지 않고, relative range는 앱을 연 날짜에 따라 창이 이동한다(12월 15일에 연 2 weeks ago는 12월 1일, 16일에 열면 12월 2일 시작). 문서가 밝힌 relative 창의 크기 단위는 milliseconds, seconds, minutes, hours, days, weeks다. Widget의 refresh, time-window 재평가와 index freshness는 별도다.

## 예시: 선택한 객체의 시계열 대시보드

항공 reference ontology의 지연 예시(2026-12-01 확인)는 선택한 공항의 TSP를 Workshop widget과 embed한 Quiver dashboard로 비슷하게 계산한다. 예시 module과 reference ontology는 enrollment에 따라 없을 수 있다.

- 객체 선택: Filter List widget이 `Airport` object set을 입력으로 받아 airport filter를 출력한다. Object Table은 그 filter를 적용한 object set을 보여 주고 선택한 행을 출력 변수로 낸다. 뒤의 widget은 이 선택 객체의 TSP를 읽는다.
- Workshop 계산: Chart XY에는 plot layer마다 Time series set 변수를 만든다. 예시는 선택 공항의 일별 운항 수, 일별 출발 지연, Rolling Average 1주 transform을 건 주간 평균 출발 지연의 세 layer를 두고 layer마다 axis를 둔다. Metric Card는 숫자 변수를 Time series로 만들어 주간 평균 변수에 Max aggregation과 All time 범위를 적용한다. Transform으로 새 series를 만들고 summarizer로 한 값을 뽑는 조합이다.
- Quiver 계산: 공항 TSP card에서 Rolling aggregate(Average, 1 Week)를 만들고 Numeric aggregation으로 최소와 최대를 낸다. Rolling 결과를 Shift time series로 한 주 shift한 series(문서 표현은 shift back one week)를 만들고, time series formula `$L - $AA`로 원래 주간 평균에서 빼면 주간 변화(week over week)가 된다. Shift card는 앞뒤 두 방향을 모두 지원하므로, 시각 t의 `$AA`가 한 주 전 값을 담는 방향을 골라 화면에서 부호를 확인한다(적용 판단). `$L`, `$AA`는 그 분석에서 카드에 자동으로 붙은 global identifier이므로 다른 분석에서는 실제 카드 ID로 바꾼다.
- 입력 연결: Default Shared Time Axis를 Controlled로 바꾸고 새 date/time range parameter를 연결한 뒤, 그 range를 시작과 종료 date/time parameter로 나눠 지정한다. Object parameter를 시계열 card의 Series Object 입력으로 쓰면 공항을 바꿀 때 downstream 계산이 함께 바뀐다. Dashboard settings의 Inputs에 공항 object parameter와 시작, 종료 parameter를 노출하고 publish한다.
- Embed: Workshop에 date range widget을 두고, Quiver Dashboard widget의 입력에 선택 공항, 시작일과 종료일 변수를 연결한다. Workshop의 선택과 기간이 dashboard에 반영된다.

같은 지표를 Workshop transform과 Quiver card로 따로 만들면 window 정렬, interpolation과 범위 설정이 달라질 수 있다. 두 결과가 같다고 가정하지 말고 기준이 될 계산을 정하거나 차이를 확인한다(문서의 주장이 아닌 적용 판단). 예시 안에서도 Workshop은 Weekly Avg Dep delay를 All time 범위로, Quiver는 Daily Avg Dep Delay에서 출발해 parameter로 정한 범위로 계산한다. 공개 예시에는 Quiver 절 번호가 Part II 다음 Part IV로 건너뛰고, Filter List 입력을 설명문은 `Flight` object set, 단계는 `Airport` object type으로 적는 등 편집 흔적이 있어 화면과 대조한다. 실제 module이나 분석은 만들지 않았다.

## 예시: sensor 객체로 두 객체의 같은 센서 비교

Sensor object type 예시(2026-12-01 확인)는 `Flight` 객체 두 개를 골라 같은 이름의 센서 시계열을 한 차트에 겹쳐 비교한다. Sensor object type 자체의 구성은 [[Palantir-Time-Series-Identity-Schema-and-Sync|시계열 식별과 sync]]에 있다. 핵심은 Workshop이 객체를 고르고, 비교할 값은 문자열 변수로 Quiver dashboard에 넘긴다는 점이다.

- Workshop 선택: Filter List가 sensor가 연결된 `Flight` object set에 `Route Id` filter를 건다. 같은 filter 결과를 입력으로 받는 Object Table 두 개에서 Enable active selection을 켜 각각 선택 객체 변수를 낸다. String Selector에는 `heading`, `vertical_speed`, `speed` 같은 sensor 이름을 선택지로 두고, 선택 값을 series 이름 변수에 담는다.
- 문자열 변수: Variables에서 String 변수를 Object property 방식으로 만들어 각 선택 객체의 `Flight Id`를 꺼낸다. Dashboard로 넘기는 값은 객체가 아니라 flight ID와 sensor 이름 문자열이다.
- Quiver 필터: `Flight Sensor` object set에 flight ID 두 개와 sensor 이름에 해당하는 String parameter 세 개를 만든다. Filter object set card에 flight id가 첫 parameter와 같다는 조건과 series name이 sensor 이름 parameter와 exact match라는 조건을 건다. 두 번째 flight ID도 같은 방식의 filter card를 둔다. 각 filter 결과는 sensor 객체 하나로 좁혀지는 것이 기대값이다.
- Plot: Filter card마다 Grouped time series plot을 만들고 Batch Time Series Options의 Time series column을 Default time series property로 둔다. 그래야 plot이 series ID 열 이름이 아니라 객체 이름으로 표시된다.
- 겹치기: 두 plot에 Relative time series transform을 걸고 한쪽 색을 바꾼 뒤 한 plot을 다른 plot 위로 끌어 합친다. 합친 직후에는 plot이 사라져 보일 수 있어, 절차는 마지막 단계로 Relative Time Options의 Use source extent를 켜고 Relative to를 Start로 둔다. 서로 다른 시각에 운항한 두 비행을 각자의 시작점 기준으로 맞추는 설정으로 볼 수 있다(적용 판단). Quiver 문서는 별도 Relative time card를 sunset 단계로 두고 plot의 toggle을 권하므로([[Palantir-Quiver-Events-Ranges-and-Reference-Profiles|Quiver 이벤트와 기준 구간]]) 새 구성에서는 그 경로를 먼저 확인한다.
- 게시와 embed: Dashboard 설정에서 세 String parameter를 input으로 노출하고 검색하기 쉬운 이름으로 publish한 뒤 Workshop에 Quiver Dashboard widget을 추가해 그 dashboard를 고른다. 위 공항 예시처럼 widget 입력에 Workshop의 문자열 변수를 연결해야 선택이 반영된다는 것은 적용 판단이며, 이 예시 문서는 연결 단계를 따로 적지 않는다.

공개 예시도 이름이 단계마다 어긋난다. Filter 출력 변수를 만들 때와 Object Table에서 고를 때 이름이 다르고(`Flights filtered by route id`와 `Filter by route`), flight ID 변수와 parameter도 `Flight Id`, `Flight Id 1`처럼 섞여 쓰인다. Part III 도입부의 metric card와 dashboard 정리 단계의 object selection card, rolling 10 minute aggregate card도 이 예시에서 만들지 않는 card다. 단계를 따라 할 때는 변수 이름보다 어느 widget의 출력을 어느 입력에 연결하는지로 대조한다. 실제 module이나 분석은 만들지 않았다.

## 저장 분석과 copy

Free-form analysis는 object filters/linked sets/table/pivot/chart/annotation cards를 조합한다. Time Series Analysis는 series/event set과 derived plot을 여러 canvas에 구성한다. Controlled source series는 사용자가 data configuration을 지우거나 바꾸지 못해도 display는 바꿀 수 있다. View-range 통계는 해당 visible range의 min/max/mean이다.

Saved analysis는 resource/RID로 다시 열 수 있고 private/public은 sharing 선택이다. Widget autoload display 설정은 saved analysis 설정을 화면에서 override할 수 있지만 저장할 때 원래 설정을 유지하는 차이가 있다. Don't-clear-on-load는 추가 load 때 기존 view를 보존한다.

Open in Quiver는 duplicate/new analysis를 만들고 이후 Quiver 변경이 Workshop에 돌아오지 않는다. Notepad copy도 saved path 등 조건을 갖는다. Copy를 live shared state sync로 표현하지 않는다. Full-range plot은 대규모 series에서 비용이 커질 수 있다. 실제 series 계산은 수행하지 않았다.

## 출처

- [Palantir Workshop, concepts-widgets](https://www.palantir.com/docs/foundry/workshop/concepts-widgets)
- [Palantir Workshop, time-series-properties](https://www.palantir.com/docs/foundry/workshop/time-series-properties)
- [Palantir Workshop, widget-free-form-analysis](https://www.palantir.com/docs/foundry/workshop/widget-free-form-analysis)
- [Palantir Workshop, widget-time-series-analysis](https://www.palantir.com/docs/foundry/workshop/widget-time-series-analysis)
- [Palantir Time series, time-series-properties-use-case-operational](https://www.palantir.com/docs/foundry/time-series/time-series-properties-use-case-operational)
- [Palantir Time series, sensor-object-end-to-end-operational](https://www.palantir.com/docs/foundry/time-series/sensor-object-end-to-end-operational)
- [Palantir Quiver, analysis-global-identifiers](https://www.palantir.com/docs/foundry/quiver/analysis-global-identifiers)
- [Palantir Quiver, card-shift-time-series](https://www.palantir.com/docs/foundry/quiver/card-shift-time-series)

## 관련 문서

- [[Palantir-Workshop]]
- [[Palantir-Quiver-Dashboards-and-Embedding]]
- [[Palantir-Quiver-Time-Series-Interpolation-and-Aggregation]]
- [[Palantir-Quiver-Formula-and-Value-Contracts]]
