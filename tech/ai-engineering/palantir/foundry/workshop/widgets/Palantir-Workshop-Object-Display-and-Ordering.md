---
tags: [palantir, foundry, workshop]
status: done
verified_at: 2026-11-14
category: "AI엔지니어링(AIEngineering)"
aliases: ["Workshop object 표시, selection과 ordering"]
---

# Workshop object 표시, selection과 ordering

Object Table/List는 object set을 표시하지만 Active object(singleton/highlight)와 Selected objects(multiselect)는 다른 output이다. 첫 row auto-selection이 기본일 수 있고 hidden widget도 eager/never-unmount에서 선택을 바꿀 수 있다. Multi-object input을 single-object view/property list에 주면 first object만 쓰는 계약인지 확인한다.

## Table과 linked value

Column display name은 추가 시 property name을 복사한 text여서 Ontology rename에 자동 동기화되지 않는다. Multiple type combine은 display name과 ID가 모두 같을 때 column을 합치며 inline edit를 켜면 쓸 수 없다. Visibility/order array가 empty이면 configured column 전체를 보여 주므로 empty를 hide-all로 쓰지 않는다.

Function-backed column input은 ObjectSet을 권하고 object array는 덜 효율적이다. Output은 TSv1 FunctionsMap<object,value>, TSv2 Record<ObjectSpecifier,value>, Python dict[object,value]다. Runtime input은 현재 displayed object만, variable input은 전체 set일 수 있다. 여러 값은 custom type 하나로 묶어 function 반복 비용을 줄인다.

Function sort는 모든 대상 계산을 기다리고 base-property sort와 결합할 수 없다.10,000초과이면 end-user sort 미지원, default sort는 loaded page별로만 적용한다. 전체 ranking이라고 표시하지 않는다. Module-defined derived property sort는200row 한도이며 linked aggregation은 native property만, column math는 다른 column-math를 참조할 수 없다. Workshop traversal은1hop이다.

## 사용자 설정, 표시, export와 비교

View mode 사용자는 column header 메뉴의 Configure columns로 보이는 column과 순서를 바꿀 수 있고, Hide column configuration은 header 메뉴에서 Configure columns 항목을 숨긴다. 이 구성을 저장 대상에 넣으려면 module의 state saving을 켜고, Variable-backed visibility and order를 새 static string array variable(비어 있어도 됨)로 켠 뒤, 그 variable에 external ID를 주고 state saving 사용을 켠다. 자동 유지가 아니라 사용자가 state를 명시적으로 저장해야 남으며, 저장과 복원은 [[Palantir-Workshop-Routing-and-Saved-State]]의 state saving 계약을 따른다.

Excel export의 Use custom column names in export를 켜면 table에 구성된 column 표시 이름이, 끄면 property API name이 header가 된다. 내려받은 파일을 header로 읽는 후속 처리가 있으면 이 설정을 그 처리와 함께 관리한다(운영 제안).

Accessibility label에 비어 있지 않은 static text나 string variable을 주면 screen reader가 table을 식별하고, table의 내부 구현도 접근성을 강화한 구현으로 바뀐다. 문서는 두 구현의 기능 차이를 밝히지 않으므로 라벨을 넣은 뒤 기존 설정의 동작을 다시 확인한다(운영 제안).

Scenario to load data from은 값뿐 아니라 표시되는 object와 순서에도 영향을 준다. Compare against Scenarios는 scenario array variable의 값을 수정된 column에 나란히 보여 준다. 이미지 URL을 담은 property에 type class `hubble:icon`을 붙이면 object type icon 대신 그 이미지를 보여 준다. 이 절의 위 내용은 2026-11-14 Object Table 문서 기준이다.

## 표시 옵션, 편집 제출과 right-click 메뉴

2026-12-01 Object Table 문서를 대조한 절이다. 아래 기능은 2026-11-14 수집본에도 있던 내용이며, 두 수집본을 대조한 범위에서 아래 기능 설명의 의미 있는 변경은 찾지 못했다. 페이지 전체로는 Time series 서식 링크가 formatting 페이지 대신 concepts-widgets의 formatting 절을 가리키도록 바뀌었다.

- Enable value wrapping은 셀 안 텍스트 줄바꿈을 켜고 struct property와 struct array도 감싼다. 다 보이지 않는 struct 값은 말줄임표로 자르고 hover tooltip에 전체 값을 보여 준다. Enable narrow headers는 header 높이를 50px에서 30px로 줄인다.
- Show security markings는 property security marking을 회색 pill로 압축해 보여 주고 선택하면 펼친다. Empty state message는 backing object set이 비었을 때의 아이콘과 문구(기본은 No objects found)를, Custom No value display는 값이 없는 셀의 기본 문구 No value를 바꾼다. 빈 결과와 값 없음은 서로 다른 설정이다.
- Inline edit를 켜면 사용자는 footer의 Edit table 버튼(Custom button text로 문구 변경)으로 편집 모드에 들어가고, Enable edit mode by default를 켜면 항상 편집 모드다. Submit은 기본적으로 확인 dialog를 한 번 더 거치며, One-click submit을 켜면 그 확인 없이 바로 제출된다. 여러 row를 한꺼번에 writeback하는 화면에서는 확인 단계를 없애기 전에 되돌리기 경로를 먼저 정한다(운영 제안). Stage 한도와 Action 조건은 [[Palantir-Workshop-Actions-and-Export-Contracts]]에 있다.
- Customize right-click menu를 켜면 우클릭한 object를 출력하는 right-clicked object variable을 만들라는 안내가 나오고, Add item으로 만든 메뉴 항목마다 On click에서 Action이나 Event를 고른다. 그 Action과 Event에는 right-clicked object를 넘길 수 있다. Active object나 Selected objects와는 다른 output이므로, 우클릭 대상과 선택 대상을 같은 variable로 가정하지 않는다(설계 제안).

## 큰 property와 view

Geoshape/vector는 generally non-performant로 기본 unload지만 Table/List/Property List에서 user demand로 load할 수 있고 Map geoshape는 자동 load한다. Derived property는 native large type과 다른 query-time 계산이다. Runtime-derived는 module 내부 정의여서 Ontology에 저장되지 않으며 saved state object set에서 미지원이다.

Full Object View는 first object, panel은 instance/adaptive/object-set mode를 구분한다. Adaptive의0개와복수는 set view다. Standard/configured/legacy view 및 interface mapping의 지원 범위도 다르다. Links traversal/hover와 Linked Compass Resource link/upload는 서로 다른 관계다.

## List reorder와 resource list

Object List reorder는 single widget/list layout에서만 지원하고500objects까지만 보여 준다. PK array가 정렬 순서를 나타내며 filtered-out key도 유지한다. Array update는 session 값이므로 persistence가 필요하면 Action을 구성한다. Reorder마다 Action 실행과 나중에 저장하기는 별개 선택이다.

Resource List는 user permissions에 맞춘 resource/type/object-set navigation이다. Static display metadata override나 item visibility는 access grant가 아니다. Marketplace dependency 자동탐지가 Compass resource references에 안 되므로 manual dependency 확인이 필요하다. 실제 table/order/export는 실행하지 않았다.

## 출처

- [Palantir Workshop, derived-properties](https://www.palantir.com/docs/foundry/workshop/derived-properties)
- [Palantir Workshop, unsupported-object-properties](https://www.palantir.com/docs/foundry/workshop/unsupported-object-properties)
- [Palantir Workshop, widgets-core-display](https://www.palantir.com/docs/foundry/workshop/widgets-core-display)
- [Palantir Workshop, widgets-linked-compass-resources](https://www.palantir.com/docs/foundry/workshop/widgets-linked-compass-resources)
- [Palantir Workshop, widgets-links](https://www.palantir.com/docs/foundry/workshop/widgets-links)
- [Palantir Workshop, widgets-object-dropdown](https://www.palantir.com/docs/foundry/workshop/widgets-object-dropdown)
- [Palantir Workshop, widgets-object-list](https://www.palantir.com/docs/foundry/workshop/widgets-object-list)
- [Palantir Workshop, widgets-object-set-title](https://www.palantir.com/docs/foundry/workshop/widgets-object-set-title)
- [Palantir Workshop, widgets-object-table](https://www.palantir.com/docs/foundry/workshop/widgets-object-table)
- [Palantir Workshop, widgets-object-view](https://www.palantir.com/docs/foundry/workshop/widgets-object-view)
- [Palantir Workshop, widgets-property-list](https://www.palantir.com/docs/foundry/workshop/widgets-property-list)
- [Palantir Workshop, widgets-resource-list](https://www.palantir.com/docs/foundry/workshop/widgets-resource-list)

## 관련 문서

- [[Palantir-Workshop]]
