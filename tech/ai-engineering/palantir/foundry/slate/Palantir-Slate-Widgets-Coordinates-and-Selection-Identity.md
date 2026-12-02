---
tags: [palantir, foundry, operations]
status: done
verified_at: 2026-12-02
category: "AI엔지니어링(AIEngineering)"
aliases: ["Slate 시각화 좌표와 선택 식별자"]
---

# Slate 시각화 좌표와 선택 식별자

## 테이블과 배열 위치

Table은 columnData의 평행 배열과 selectionIdentityColumnId의 고유 키로 선택을 추적한다. 숨겨진 식별 열도 선택에 사용할 수 있다. columnOrder를 비우면 열 순서가 결정적이지 않을 수 있다. 클라이언트 sort/page는 이미 로드한 부분집합만 다룬다. Server 옵션을 켜는 것만으로 SQL이 바뀌지 않으며 query가 정렬과 page size/offset을 반영해야 한다.

currentOffset 표는 0기반 현재 페이지라고 설명하지만 SQL 예제는 OFFSET에 직접 넣는다. 페이지 번호인지 행 offset인지 실제 출력을 확인한 뒤 SQL 계약과 맞춘다. totalServerItems도 현재 필터와 일치해야 한다. selectionRequired는 초기 선택이 없을 때 선택을 강제로 만들지 않고 첫 선택 뒤 마지막 해제를 막는다.

클라이언트 sort/page(serverEnabled 기본값 false)는 query가 돌려준 행을 미리 모두 받아 두는 방식이라 서버 호출이 적고 빠르지만 그만큼 브라우저 메모리를 쓴다. 여기서 모두는 query 결과 전체이며, query에 LIMIT이 있으면 정렬과 페이지도 그 부분집합 안에서만 일어난다. 문서는 브라우저 메모리에 5~10k행 정도를 안정적으로 올릴 수 있다고 하면서도 사용자 브라우저 탭의 자원에 따라 제한된다고 덧붙이고, 대부분은 server paging/sorting을 권장한다. 이 수치는 상한 보장이 아니라 설계 휴리스틱이다. Server paging에서는 전체 결과 수(totalServerItems)를 넣어야 페이지 수와 전체 건수 표시가 맞는다. 튜토리얼은 별도 COUNT query를 만들어 그 값을 Server Total 입력에 Handlebars로 연결한다.

## 차트와 시간

X/Y/series/radius 등 같은 index의 배열을 일치시킨다. Gantt는 start/end/y와 선택적 label의 길이가 같고 timeseries X/category Y가 필요하다. 일반 timeseries 축은 epoch milliseconds를 요구하지만 Gantt 예제는 날짜 문자열을 사용하므로 입력을 임의 혼합하지 않는다. Scatter radius는 예제상 픽셀 반지름에 직접 대응해 원본 count의 크기와 시각 면적을 구분한다.

Data selection, area selection과 pan/zoom은 상호 제약이 있다. Category 축, 다중 축에서 area selection이 제한된다. Pan/zoom scale은 저장에 영속되지 않는다. Tree map의 size는 면적, density는 색 농도, category는 그룹이므로 서로 다른 의미의 수치를 같은 값처럼 제시하지 않는다.

SQL의 날짜는 Slate에 문자열로 들어오는 경우가 많아 시간 차트가 동작하지 않으면 query에서 epoch milliseconds 정수 열을 만들고 xValues를 그 열로 바꾼다. 문서 예시는 MySQL `UNIX_TIMESTAMP(date_column)*1000`, Postgres `EXTRACT(epoch FROM date_column)*1000`이다. `zeroBoundYAxisEnabled`는 0을 지나지 않는 데이터에서도 Y축을 0에 묶는다. 문서는 이 옵션을 끄면 시각적으로 오해를 부르는 차트가 될 수 있다고 경고한다. 0이 아닌 하한은 작은 차이를 크게 보이게 할 수 있으므로 축 하한은 데이터 해석 문제로 다룬다(해석).

Hover 값을 다른 widget이나 tooltipText에서 참조하려면 먼저 `"hover": { "xValue": null, "yValue": null }`처럼 선언해야 한다. stackedArea에서는 hover가 동작하지 않는다. tooltipText를 비우면 horizontal bar는 xValue를, 나머지 차트는 yValue를 표시한다. 공통 차트 속성의 static label(labelsEnabled)은 bar 차트에서만 쓸 수 있고, Heat grid와 Pie는 각자의 labelsEnabled로 cell과 slice에 라벨을 붙인다.

Dataset의 `name`은 series 값이 없을 때 범례 라벨이 되고 그래프 요소의 CSS class로도 쓰인다. Pie slice는 index나 정리된 라벨 이름 class로 CSS를 고를 수 있으므로 dataset이나 key 이름을 바꾸면 전역 stylesheet의 선택자도 함께 확인한다. Heat grid의 colorScale은 두 색 이상의 선형 그라데이션이고, Pie의 innerPadding은 반지름 비율만큼 구멍을 내 도넛으로 만든다. Tree map의 cell 배치는 d3의 tiling 전략(Binary, Dice, Resquarify, Slice, Slice Dice, Squarify) 중에서 고른다.

Calendar의 all-day 표시/선택은 경계를 자정으로 조정할 수 있다. List view와 Timeline은 제공 순서대로 표시하므로 날짜 정렬을 자동 가정하지 않는다. Date picker의 표시 format과 value format은 별개이며 기본 min/max는 현재 연도에 상대적이다.

## 텍스트 계열 위젯

Image, Card, List, HTML 위젯은 기본 코드가 들어 있는 Text 위젯이다. Text 위젯은 Markdown과 HTML 모드를 지원하고 Handlebars로 query나 다른 widget의 선택값을 표시한다. Foundry에 올린 이미지는 `https://<FOUNDRY_URL>/blobster/api/salt/<RID>` 주소를 `img`의 `src`로 쓴다.

Card는 `#each`로 collection을 순회해 카드를 만들고 끝의 `/each` 주석을 풀어야 한다. 카드를 선택 가능하게 하려면 item key를 `this`로 두고, 다른 query 열은 `lookup`과 `@index`로 같은 위치의 값을 읽는다. 따라서 collection과 lookup 대상 배열의 순서와 길이가 같아야 한다. List도 같은 구조에서 div class만 `lists`로 다르다. 선택 모드(selectionType)는 none, single, multiple이며 선택한 item key는 selectedValues에 담긴다. selectionRequired의 의미는 Table과 같다.

Tooltip은 tooltipsEnabled를 켠 뒤 내용 안의 `sl-tooltip` 요소에 hover할 때 나타난다. tooltipText는 HTML을 받으며, 태그의 hover 속성 값과 태그 안 텍스트는 ITextHover의 hoverValue와 textContent로 노출된다. clickEvents 속성은 설명상 click event 이름 목록이지만 문서 표의 타입 칸은 boolean이므로 실제 편집기에서 형식을 확인한다.

## 알림과 계층 위젯

Toast는 message, intent, timeout과 선택적 action 버튼(hasAction, actionText)을 갖는다. timeout은 자동으로 닫히기까지의 밀리초이며 0 이하로 두면 자동 닫힘이 꺼진다. 다른 이벤트에서 open, close action으로 열고 닫으며, 다 열렸을 때 didOpen, 다 닫혔을 때 didClose, action 버튼을 누르면 click 이벤트가 난다. 이 이벤트 목록을 적용하면, 저장 성공 알림처럼 후속 동작을 묶을 때 버튼 click과 닫힘 이벤트를 구분해 연결할 수 있다(해석).

Tree는 Blueprint의 `ITreeNode` 구조로 계층(contents의 id, label, iconName, childNodes)을 받고, selectionType(none, single, multiple)과 선택한 node ID를 갖는다. 표의 속성 이름은 selected지만 기본값 예제는 selectedNodes를 쓰므로 Handlebars로 참조하기 전에 실제 widget 상태의 키를 확인한다.

## 지도 좌표와 공간 규모

Slate Map은 Leaflet 기반으로 location/heat/shape/vector/choropleth 등을 구분한다. Lat/longitude 필드와 지도 CRS(EPSG3395/3857/4326), GeoJSON 좌표 계약은 구분해서 맞춘다. Circle selection radius는 미터지만 heatmap radius는 zoom scaling 여부에 따라 map scale 또는 픽셀이다. 같은 radius라는 이름만으로 단위를 통일하지 않는다.

GeoJSON shape는 초기에 모두 로드되고 vector tile은 보이는 구간을 동적으로 읽는다. 약 1,000 shape, 5,000~10,000 location point의 느려짐은 성능 휴리스틱이다. Vector tile feature ID는 고유해야 하고 choropleth 값/선택 ID는 도형의 ID와 대응해야 한다. Vector whitelist는 표시 필터이며 원본 접근 권한의 대체가 아니다.

Graph의 node ID와 edge endpoint가 같은 식별 체계를 써야 한다. 표의 숫자 endpoint 타입과 문자열 예제는 일치하지 않는다. Manual layout만 드래그 위치를 저장한다. 스타일의 축약 스키마와 오래된 예제를 완전한 현재 validator로 간주하지 않는다.

## 출처

- [Palantir slate, slate](https://www.palantir.com/docs/foundry/slate)
- [Palantir slate, applications-create](https://www.palantir.com/docs/foundry/slate/applications-create)
- [Palantir slate, applications-debug-problems](https://www.palantir.com/docs/foundry/slate/applications-debug-problems)
- [Palantir slate, applications-dependencies](https://www.palantir.com/docs/foundry/slate/applications-dependencies)
- [Palantir slate, applications-import-export](https://www.palantir.com/docs/foundry/slate/applications-import-export)
- [Palantir slate, applications-merging](https://www.palantir.com/docs/foundry/slate/applications-merging)
- [Palantir slate, applications-pages](https://www.palantir.com/docs/foundry/slate/applications-pages)
- [Palantir slate, applications-style-text](https://www.palantir.com/docs/foundry/slate/applications-style-text)
- [Palantir slate, applications-types](https://www.palantir.com/docs/foundry/slate/applications-types)
- [Palantir slate, applications-versioning](https://www.palantir.com/docs/foundry/slate/applications-versioning)
- [Palantir slate, applications-writeback](https://www.palantir.com/docs/foundry/slate/applications-writeback)
- [Palantir slate, best-practices-app-functionality](https://www.palantir.com/docs/foundry/slate/best-practices-app-functionality)
- [Palantir slate, best-practices-complex-layouts](https://www.palantir.com/docs/foundry/slate/best-practices-complex-layouts)
- [Palantir slate, best-practices-user-interaction](https://www.palantir.com/docs/foundry/slate/best-practices-user-interaction)
- [Palantir slate, concepts-events](https://www.palantir.com/docs/foundry/slate/concepts-events)
- [Palantir slate, concepts-events-and-actions-index](https://www.palantir.com/docs/foundry/slate/concepts-events-and-actions-index)
- [Palantir slate, concepts-foundry-functions](https://www.palantir.com/docs/foundry/slate/concepts-foundry-functions)
- [Palantir slate, concepts-functions](https://www.palantir.com/docs/foundry/slate/concepts-functions)
- [Palantir slate, concepts-handlebars](https://www.palantir.com/docs/foundry/slate/concepts-handlebars)
- [Palantir slate, concepts-object-context](https://www.palantir.com/docs/foundry/slate/concepts-object-context)
- [Palantir slate, concepts-object-sets](https://www.palantir.com/docs/foundry/slate/concepts-object-sets)
- [Palantir slate, concepts-osdk](https://www.palantir.com/docs/foundry/slate/concepts-osdk)
- [Palantir slate, concepts-queries](https://www.palantir.com/docs/foundry/slate/concepts-queries)
- [Palantir slate, concepts-styles](https://www.palantir.com/docs/foundry/slate/concepts-styles)
- [Palantir slate, concepts-variables](https://www.palantir.com/docs/foundry/slate/concepts-variables)
- [Palantir slate, faq](https://www.palantir.com/docs/foundry/slate/faq)
- [Palantir slate, logic-overview](https://www.palantir.com/docs/foundry/slate/logic-overview)
- [Palantir slate, marketplace-slate](https://www.palantir.com/docs/foundry/slate/marketplace-slate)
- [Palantir slate, navigation](https://www.palantir.com/docs/foundry/slate/navigation)
- [Palantir slate, overview](https://www.palantir.com/docs/foundry/slate/overview)
- [Palantir slate, public-applications-data-upload](https://www.palantir.com/docs/foundry/slate/public-applications-data-upload)
- [Palantir slate, read-write-overview](https://www.palantir.com/docs/foundry/slate/read-write-overview)
- [Palantir slate, references-convert-rows-columns](https://www.palantir.com/docs/foundry/slate/references-convert-rows-columns)
- [Palantir slate, references-helpers](https://www.palantir.com/docs/foundry/slate/references-helpers)
- [Palantir slate, references-indexes](https://www.palantir.com/docs/foundry/slate/references-indexes)
- [Palantir slate, references-query-perf](https://www.palantir.com/docs/foundry/slate/references-query-perf)
- [Palantir slate, references-writeback](https://www.palantir.com/docs/foundry/slate/references-writeback)
- [Palantir slate, style-overview](https://www.palantir.com/docs/foundry/slate/style-overview)
- [Palantir slate, styles-global-stylesheet](https://www.palantir.com/docs/foundry/slate/styles-global-stylesheet)
- [Palantir slate, widgets-advanced](https://www.palantir.com/docs/foundry/slate/widgets-advanced)
- [Palantir slate, widgets-chart](https://www.palantir.com/docs/foundry/slate/widgets-chart)
- [Palantir slate, widgets-container](https://www.palantir.com/docs/foundry/slate/widgets-container)
- [Palantir slate, widgets-control](https://www.palantir.com/docs/foundry/slate/widgets-control)
- [Palantir slate, widgets-platform](https://www.palantir.com/docs/foundry/slate/widgets-platform)
- [Palantir slate, widgets-text](https://www.palantir.com/docs/foundry/slate/widgets-text)
- [Palantir slate, widgets-time](https://www.palantir.com/docs/foundry/slate/widgets-time)
- [Palantir slate, widgets-visualization](https://www.palantir.com/docs/foundry/slate/widgets-visualization)

## 관련 문서

- [[Palantir-Slate]]
