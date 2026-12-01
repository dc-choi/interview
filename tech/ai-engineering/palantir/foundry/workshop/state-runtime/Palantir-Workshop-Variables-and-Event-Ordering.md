---
tags: [palantir, foundry, workshop]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Workshop 변수와 이벤트의 실행 순서"]
---

# Workshop 변수와 이벤트의 실행 순서

Workshop 변수는 widget 입력/출력과 계산 의존성을 연결한다. Static 값, computed definition과 widget이 쓴 현재 값은 별개다.

## 변수 패널과 정의 유형

이름은 module 안에서 case-insensitive unique다. 겹치는 이름을 입력하면 Workshop이 숫자 suffix를 붙이고, 이름을 비우면 이전 이름으로 되돌린다. 관련 변수는 Variables 패널 header의 folder 아이콘으로 만든 variable folder에 넣거나 `$page_Dashboard_filterState`처럼 page/tab prefix를 붙여 정렬로 묶는다. 패널 목록은 widget을 선택하면 그 widget이 쓰는 변수, 선택하지 않으면 현재 page가 쓰는 변수를 별도 partition으로 보여준다.

정의 유형은 변수 타입에 따라 달라지며 Static, Function, Object set aggregation, Object property, Object set definition, Variable transformation, SQL query 등이 있다. Widget이나 downstream 변수가 쓰지 않는 변수는 삭제할 수 있다. Object set 변수의 New variable from current는 현재 object set을 입력으로 참조하는 새 변수를 만들어 source 변수와의 연결을 유지한 채 조건을 덧붙일 때 쓴다. 변수별 settings에서 external ID를 설정하고 module interface, routing, state saving 사용 여부를 켠다.

View/edit mode의 lazy loading은 보이는 widget, layout이나 필요한 다른 변수가 값을 요구할 때까지 계산을 미룰 수 있으며 embedded module 안의 변수에도 적용된다. 숨긴 tab에만 쓰이는 변수는 그 tab이 열릴 때 계산될 수 있지만 layout visibility 제어처럼 숨긴 상태에서도 계산되는 용도가 있다. 의존 관계와 계산 시각은 variable lineage graph에서 추적한다.

## 이벤트와 recompute

Event 목록은 설정 순서대로 실행을 시작한다. Set variable은 source의 현재 값을 즉시 target에 복사해 다음 event가 그 target을 읽을 수 있지만, target에 의존한 계산 완료는 기다리지 않는다. Recompute 다음 Set variable을 붙여도 새 결과 대신 이전 값/loading state를 복사할 수 있다. Downstream 완료를 기다리는 강제 barrier는 지원하지 않아 사용자 단계나 계산 구조를 나눈다.

Recompute는 Automatic, event-only, module-load+event 세 mode다. 마지막 mode의 초기 계산도 lazy loading에 따라 처음 필요할 때 실행될 수 있다. Event-only input이 stale하면 downstream recompute가 input까지 강제로 갱신하지 않는다. Widget/Set variable이 computed 값을 바꿔도 다음 recompute는 definition 결과로 덮어쓴다. User input은 static 별도 변수에 두는 선택을 검토한다.

Event 종류는 widget마다 다르며 Button Group, Object Table row 선택, String Dropdown 선택/해제, Tabs 등에서 걸 수 있다. 2026-12-01 concepts-events 문서 기준 목록이다.

- **Layers/Layout:** overlay(drawer, modal) Open/Close, page 전환, collapsible section의 Expand/Collapse/Toggle, tab 전환.
- **Variables:** Set variable value의 동작은 위 실행 순서를 따른다. Reset은 static 변수를 definition의 기본값으로 되돌린다. Recompute는 non-static 변수에 제공된다. Stream LLM response into variable은 string 변수에 응답을 실시간으로 흘려 넣고 prompt(string 변수나 string 반환 함수), 모델, temperature(0~1), 갱신 간격(ms)을 받는다. 원문이 적은 모델 선택지는 GPT-3, GPT-4, GPT-4 32K뿐이라 실제 환경의 선택지를 확인한다.
- **AIP Assist:** Send to AIP Assist는 static text나 string 변수 prompt를 보내 sidebar를 열고 바로 실행한다. 기본 agent는 선택 사항이고 사용자가 sidebar에서 다른 agent를 고를 수 있다. 변수 prompt는 event 시점에 최신인지 먼저 확인한다.
- **Applications:** Workshop module, Quiver analysis, Object view, Object Explorer, Notepad(읽기 전용), Vertex exploration을 새 browser tab(Carbon workspace에서는 새 Carbon tab)으로 연다. Open Workshop module은 현재 변수를 대상의 module interface 변수에 mapping한다.
- **Module:** Refresh data in module은 module 전체 data를 다시 load한다. Auto-refresh update의 enable/disable과 light/dark mode toggle도 event다.

Object-set definition 자체에는 recompute setting이 없고 입력 filter/함수 등의 동작으로 제어한다. Object set을 반환하는 함수의 recompute를 멈추어도 widget이 보여주는 object data가 freeze되지는 않는다. 숨긴 section의 visibility 계산도 필요하면 계속 실행된다.

## Layout 상태

Page selection String은 Page ID와, collapse Boolean true는 collapsed와 연결된다. Page-switch/collapse event는 backing variable을 갱신하지 않으므로 동기화가 필요하면 Set variable을 사용한다. Tab selection과 overlay-open event는 backing variable도 갱신한다. Hidden section과 collapsed section은 같지 않으며 Boolean hide 기본true의 의미도 확인한다.

## Browser 변환과 입력 계약

Primitive variable transforms는 browser에서 실행되어 backend round trip이 필요하지 않다. Object set 조회/aggregation은 별도 data operation과 구분한다. Timestamp↔Date cast에는 timezone이 관여하고 Date→Timestamp는 해당 timezone의 start-of-day다. String geopoint는 lat,long, GeoJSON shape는 longitude,latitude coordinate array라 순서를 혼동하지 않는다.

Loading state의 Has failed transform은 입력 변수나 앞선 transform이 load에 실패했는지 Boolean으로 돌려준다. Function-backed 변수가 오류를 던진 경우가 대표적이다. 입력이 다시 load되는 동안과 load에 성공한 뒤에는 false다. 따라서 이 transform만으로는 reload 중과 성공을 구분하지 못한다. If/else와 묶으면 실패했을 때만 fallback 값을 내보낼 수 있다.

Numeric input의 percent suffix는 entered value/100을 출력하고 min/max는 clamp한다. Decimal은 최대10자리다. Date-time picker는 millisecond/second/minute precision과 IANA timezone을 사용하며 GMT offset code와 다르다. String selector single은 string, multi는 array이며 default는 output variable에서 정한다. User-created option은 storage/action persistence와 별개다.

Text input Enter event는 single-line에서만 지원한다. Markdown mode는 Markdown string을 저장하고 image syntax가 rich-text load error를 낼 수 있다. User Select는 선택한 사용자의 ID를 출력하며, 이름 표시용 문자열이 아니라 식별자로 다뤄야 한다(group 필터가 Multipass group ID를 받으므로 Multipass 사용자 ID로 해석한다). Single은 user ID string, Multiple은 ID string array이며 선택 해제(Allow clear) 토글은 Single에만 있다. Multipass group ID string array로 후보를 거를 때는 보는 사람의 권한에 따라 결과가 갈린다. Group을 discover할 수 없으면 그 group은 목록에 사용자를 보태지 않고(원문은 이 경우 오류를 적지 않는다), discover는 되지만 membership을 볼 수 없으면 permission error가 난다. 두 권한이 모두 있어도 보는 사람이 discover할 수 있는 사용자만 목록에 나온다. 따라서 module 작성자 화면의 목록을 다른 viewer도 똑같이 본다고 가정하지 않는다.

원문의 Does not contain 설명이 Contains와 동일한 문장이고 array Is null은 variable reference에서 empty로 표시된다는 제한이 있다. Null/empty/undefined와 실제 runtime 결과를 검증 없이 동일시하지 않는다. 실제 module event는 실행하지 않았다.

## 출처

- [Palantir Workshop, concepts-events](https://www.palantir.com/docs/foundry/workshop/concepts-events)
- [Palantir Workshop, concepts-variables](https://www.palantir.com/docs/foundry/workshop/concepts-variables)
- [Palantir Workshop, variable-backed-layouts](https://www.palantir.com/docs/foundry/workshop/variable-backed-layouts)
- [Palantir Workshop, variable-recompute](https://www.palantir.com/docs/foundry/workshop/variable-recompute)
- [Palantir Workshop, variable-transformations](https://www.palantir.com/docs/foundry/workshop/variable-transformations)
- [Palantir Workshop, widgets-date-time-picker](https://www.palantir.com/docs/foundry/workshop/widgets-date-time-picker)
- [Palantir Workshop, widgets-numeric-input](https://www.palantir.com/docs/foundry/workshop/widgets-numeric-input)
- [Palantir Workshop, widgets-string-selector](https://www.palantir.com/docs/foundry/workshop/widgets-string-selector)
- [Palantir Workshop, widgets-text-input](https://www.palantir.com/docs/foundry/workshop/widgets-text-input)
- [Palantir Workshop, widgets-user-select](https://www.palantir.com/docs/foundry/workshop/widgets-user-select)

## 관련 문서

- [[Palantir-Workshop]]
