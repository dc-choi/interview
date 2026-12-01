---
tags: [palantir, foundry, workshop]
status: done
verified_at: 2026-10-16
category: "AI엔지니어링(AIEngineering)"
aliases: ["Workshop chart와 aggregation 반환 계약"]
---

# Workshop chart와 aggregation 반환 계약

Chart 선택은 raw object, grouped aggregate, time series와 function-return shape를 구분한다. Null line의 gap/ignored/zero는 서로 다른 해석을 만들어 visual truth를 바꿀 수 있다. Display rounding은 underlying value를 바꾸지 않는다. Selection filter는 object-backed layer 등 지원되는 source에 한정한다.

## Visualization widget 범주

2026-11-14 개요 문서를 대조한 절이다. Visualization widgets 개요 본문은 chart(Pie, XY, Vega, Waterfall), Map, Free-form Analysis, Time Series Analysis, Gantt Chart, Timeline, Pivot Table, Metric Card, Markdown, Media Preview, PDF Viewer, Image Annotation, Resource List, Linked Compass Resources, Status Tracker, Action Log Timeline을 나열한다. 같은 이름의 사이드바 그룹은 Spreadsheet Display, Video Display, Audio and Transcription Display, Data Freshness, Edit History 등을 더 담고 Status Tracker와 Waterfall은 빠져 있어 두 목록이 일치하지 않는다. Stepper는 2026-10 하순 수집본의 개요 본문 목록에 있었으나 2026-11-14에는 빠졌고, Tabs, Button Group과 함께 Event-trigger & navigational widgets에 속한다. Widget 선택 근거는 범주 목록보다 각 widget 문서의 입력 shape와 event 계약으로 확인한다(설계 제안). 다만 Status Tracker와 Waterfall은 2026-11-14 기준 개요에서 연결된 문서가 없어 Workshop에서 직접 확인해야 한다.

같은 URL의 XY chart 문서는 2026-10 하순 수집본에서 widget 이름을 Chart XY로, 2026-12-01 수집본에서 XY Chart로 적고, 새 수집본은 widget selector에 Chart: XY로 표시된다고 밝힌다. 개명 공지는 원문에 없고 두 수집본을 비교해 확인한 차이다. 옛 문서, 사내 가이드나 검색어가 Chart XY를 쓰더라도 같은 widget으로 보고, 편집 화면에서 찾을 때는 selector 표기인 Chart: XY를 쓴다(설계 제안).

## Function aggregation 언어 차이

TSv1 2D는 {buckets:[{key,value}]},3D inner는 value array다. TSv2는 bare bucket array,3D inner는 groups다. Python은 SingleBucket/NestedBucket과 wrapper를 사용한다. Declared return type의 serialization은 호환돼도 TSv1 literal을 TSv2 함수에 남기면 type error다.

TSv2 aggregate는 flat group rows이며 row.$group.<key>와 nullable metric을 읽어 원하는 chart shape로 재구성한다. $duration은 bucket start scalar라 end를 직접 구성해야 한다. 원문의1day는 fixed24h 코드로 되어 있어 임의 calendar/DST window와 같다고 일반화하지 않는다.

별도 unordered numerator/denominator는 row position이 아닌 group key로 join한다. TSv1 예제의 index 기반 division과 zero division/누락 bucket 처리를 검증 없이 이식하지 않는다. Multi-key groupBy는 flatten된 조합이며 ordering이 안 된다. Exact bucket count 기본이 TSv1 topValues1,000→TSv2 exact10,000으로 달라지고 cardinality를 넘으면 object가 빠져 approximate가 될 수 있다. TS OSDK가 accuracy flag를 노출하지 않는 한계도 있다.

## Pivot totals와 null

Object pivot은 single type, 최대7row group/1column group이다. Total은 raw objects에 같은 aggregation을 다시 적용한 결과이며 화면 subtotal의 단순 합으로 보장하지 않는다. Function pivot은 struct array의 values field와 grouping fields로 표현한다.

Grouping field omission은 total, explicit undefined는 null bucket, empty string은 subtotal처럼 해석될 수 있다고 원문이 구분한다. JSON 직렬화가 undefined key를 제거할 수 있으므로 custom type/runtime serialization을 검증해야 한다. 예제의 세미콜론 object literal과 합계 불일치를 실행 보장으로 복사하지 않는다. Function pivot selection은 struct output, object pivot selection은 object-set filter다.

## Pivot 구성, 선택과 표시

2026-12-01 Pivot Table 문서를 대조한 절이다.

- Object pivot의 aggregation metric은 count, cardinality, average, max, min, sum이다. Date와 timestamp grouping은 exact date/time, week, month 같은 time interval로 bucket을 나눈다. Aggregation은 기본적으로 column에 놓이고 Aggregation placement로 row에 둘 수 있다.
- Row grouping 7개 상한을 넘겨야 하면 hidden grouping을 구성해 사용자가 UI에서 grouping을 바꿔 끼우게 하라고 문서가 권한다. 문서는 이를 성능을 유지하며 상한보다 많은 grouping을 다루는 방법으로 설명하며, 한 화면에 동시에 표시되는 grouping 수가 7개를 넘는다는 설명은 없다.
- 사용자는 셀 하나, 셀 묶음, row나 column 전체를 선택할 수 있고 Selected filter가 그 grouping 조건을 하류 widget과 object set에 넘긴다. 선택한 셀은 `Cmd+C`/`Ctrl+C`로 tab-separated values로 복사되며, 선택 범위에 따라 row grouping, aggregation 값 또는 둘 다 들어간다. `Shift+Left`/`Shift+Right`는 선택을 전체 row, row grouping만, aggregation 값만으로 좁히거나 바꾼다. 복사 결과는 화면의 집계 값이므로 원본 object export를 대신하지 않는다(운영 제안).
- Function pivot은 group-by field, value field와 expandable row를 따로 고른다. 문서 예시는 펼침 수준마다 region만, region과 productType, 세 field를 모두 채운 row를 따로 보여 준다. 함수가 수준별 row를 한 번에 함께 반환해야 하는지와 비운 field가 위 totals의 omission 규칙과 겹치는지는 실제 렌더링에서 확인한다(미검증). TSv1은 class method의 `@Function()`과 `@foundry/functions-api`의 `Integer`를, TSv2는 파일의 default export와 `@osdk/functions`의 `Integer`를 쓴다.
- Layout의 Stacked는 모든 row grouping을 한 column으로 합치고, 최상위 grouping 값을 한 번만 보여 준 뒤 하위 grouping을 들여 쓴다. Tabular가 기본이다. Table style은 Basic, Outlined, Banded rows이고, Color는 header 색을 Minimal(연한 색)이나 Prominent(선택한 색 그대로)로 칠한다. Fill Width를 켜면 부모 container 크기에 맞춰 늘어난다.

## Vega와 temporal display

Vega는 JSON spec과 named data를 사용하며 Vega-Lite selection은 widget parameter 이름과 spec params를 모두 설정해야 한다. 자동 주입되지 않는다. Object/group source로 filter translation이 안 되면 JSON string output을 사용한다. Source 기준 Vega-Lite5.18은 해당 snapshot의 version이지 무기한 최신 보장이 아니다.

TSv2 Long은 string이라 quantitative chart에 바로 넣으면 달라질 수 있다. Numeric axis에는 Double/Integer/Float를 검토하고 Python은 functions.api Long alias와 bare int의 등록 type 차이를 확인한다. Full spec preview에는 실제 data가 주입되므로 외부 Vega editor에 복사하기 전에 공개 가능 여부를 확인한다.

Gantt range의 no-end는 exclude/point/fallback timestamp 중 선택한다. Timeline layer는 single type이고 range/instant event와 timezone을 구분한다. Chart의 grouping, axis scale/log, totals, unit과 selected range는 데이터 정확성에 영향을 주는 계약이며 실제 render는 수행하지 않았다.

## Metric Card의 값 계약과 선택 표시

2026-11-14 Metric Card 문서를 대조한 절이다. 그때 빠뜨린 metric 복사와 layout별 배치 옵션은 2026-12-01 문서로 보강했으며, 두 항목은 11-14 문서에도 있던 기능이다. 2026-12-01 문서의 서식 링크는 formatting 페이지 대신 concepts-widgets의 Value formatting과 Conditional formatting 절을 가리킨다. 다른 절의 검증 날짜는 frontmatter 기준을 유지한다.

Metric Card는 Workshop variable 값을 카드 형태로 보여 주는 widget이다. 각 metric은 value type을 String이나 Number로 정하고 같은 type의 variable을 연결해야 하므로, 표시할 숫자는 먼저 numeric variable로 만들어 둔다. Numeric formatting의 최대 fraction digits는 표시를 반올림할 뿐이고(최대 2면 3.14159를 3.14로 표시), conditional formatting은 규칙에 따라 표시 서식(예: 색)을 바꾼다. 두 설정 모두 underlying 값을 바꾸지 않으므로 하류 계산은 variable 값을 기준으로 검증한다.

- Widget 단위로 label, metric 목록과 순서, layout style(Card, Tag, List), metric size(Compact, Regular, Large), conditional visibility를 정한다. Conditional visibility 조건이 false면 widget 전체가 숨는다.
- Metric은 Add Metric으로 새로 만들거나 Duplicate metric으로 기존 설정을 복사해 만들고, 위아래 화살표로 표시 순서를 바꾼다. 비슷한 지표를 여러 개 둘 때는 복사한 뒤 variable만 바꾸면 type과 서식 설정을 다시 맞추지 않아도 된다(설계 제안).
- Layout별 배치 옵션이 다르다. Card는 방향(horizontal, vertical)과 카드 안 template(stacked, side-by-side)를 모두 고르고, Tag는 방향만, List는 template만 고른다.
- Metric마다 label, 정적이거나 variable에 연결한 description(정보 아이콘 hover로 표시), secondary metric을 둘 수 있다. Secondary metric도 primary와 같은 형식의 value type 설정을 따로 갖는다.
- Sparkline은 Card layout에서만 지원한다. Time series set variable, time range(All time, Last hour, Last day, Last week 또는 Exact, Relative custom range), 선택적 baseline으로 구성하고, 위치는 값 옆(Side-by-side)이나 아래(Stacked)로 둔다.
- Interactive metric은 기본값이 No interaction이며 command, action 또는 event를 연결할 수 있다. Action을 연결하면 카드 클릭이 Ontology를 바꾸는 경로가 되므로 표시용 metric과 구분한다(설계 제안).

선택 표시는 사용자가 누른 metric이 아니라 현재 tab이나 page를 따른다. Interactive metric이 Event이고 그 event 중 하나 이상이 no layout state change event인 Switch to {tab name}이나 Switch to {page name}이면 해당 tab이 선택됐거나 page가 열려 있는 동안 metric이 선택 상태로 강조된다. Set variable value 같은 다른 event는 선택 표시를 만들지 않는다. Metric마다 따로 판정하므로 여러 metric이 동시에 선택으로 보일 수 있고, Tabs나 Stepper와 달리 Active color 설정이 없다. 카드 강조는 Set variable value로 바꾼 필터 상태를 나타내지 않으므로, 필터 상태는 variable 값을 별도 widget이나 label로 드러낸다(설계 제안).

## 출처

- [Palantir Workshop, concepts-widgets](https://www.palantir.com/docs/foundry/workshop/concepts-widgets)
- [Palantir Workshop, widgets-chart](https://www.palantir.com/docs/foundry/workshop/widgets-chart)
- [Palantir Workshop, widgets-event-navigational](https://www.palantir.com/docs/foundry/workshop/widgets-event-navigational)
- [Palantir Workshop, widgets-gantt-chart](https://www.palantir.com/docs/foundry/workshop/widgets-gantt-chart)
- [Palantir Workshop, widgets-metric-card](https://www.palantir.com/docs/foundry/workshop/widgets-metric-card)
- [Palantir Workshop, widgets-pie-chart](https://www.palantir.com/docs/foundry/workshop/widgets-pie-chart)
- [Palantir Workshop, widgets-pivot-table](https://www.palantir.com/docs/foundry/workshop/widgets-pivot-table)
- [Palantir Workshop, widgets-timeline](https://www.palantir.com/docs/foundry/workshop/widgets-timeline)
- [Palantir Workshop, widgets-vega-chart](https://www.palantir.com/docs/foundry/workshop/widgets-vega-chart)
- [Palantir Workshop, widgets-visualization](https://www.palantir.com/docs/foundry/workshop/widgets-visualization)

## 관련 문서

- [[Palantir-Workshop]]
