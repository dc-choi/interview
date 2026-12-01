---
tags: [frontend, android, jetpack-compose, performance, paging]
status: done
verified_at: 2026-12-01
category: "웹&네트워크(Web&Network)"
aliases: ["Jetpack Compose Phases and Custom Carousel", "Compose 단계와 커스텀 캐러셀", "Compose 상태 읽기 지연"]
---

# Jetpack Compose 단계별 상태 읽기와 Lazy 없는 커스텀 캐러셀

Jetpack Compose는 한 프레임을 세 단계로 만들고, 상태를 어느 단계에서 읽느냐에 따라 값이 바뀔 때 다시 실행되는 범위가 달라진다. 드래그처럼 매 프레임 바뀌는 값은 이 규칙을 지키지 않으면 화면은 맞게 나와도 매 프레임 재구성(recomposition)이 쌓인다. 이 문서는 그 규칙과, `LazyRow` 같은 Lazy 컴포넌트가 대신 해 주던 일을 직접 만들어야 하는 겹친 카드 캐러셀에서 생기는 문제(재구성, 터치 판정, 페이징 신호)를 정리한다.

## 세 단계와 상태 읽기 위치

| 단계 | 정하는 것 | 이 단계에서 상태를 읽는 곳 | 값이 바뀌면 |
| --- | --- | --- | --- |
| Composition | 무엇을 보여줄지 | `@Composable` 함수 본문 | 읽은 composable 재실행, 내용이 바뀌었으면 뒤 단계도 |
| Layout | 어디에 얼마나 크게(측정과 배치) | `layout`의 배치 블록, `Modifier.offset { }` 람다 | 재구성 없이 layout부터 |
| Drawing | 어떻게 그릴지 | `Canvas`, `Modifier.drawBehind`, `Modifier.drawWithContent` | draw만 다시 |
| (레이어) | 그린 결과의 이동, 회전, 크기 비율, 투명도 | `Modifier.graphicsLayer { }` 블록 | 그리기 람다 재실행 없이 레이어 속성만 갱신 |

Compose는 snapshot 상태의 `value`를 읽을 때 어느 단계의 어떤 코드가 읽었는지 기록하고, 값이 바뀌면 그 코드(restart scope)만 다시 실행한다. 읽는 것이 곧 구독이므로 비용은 상태를 처음 읽은 단계에서 정해진다.

- 같은 composable 안에서도 실행 단계가 다르다. 함수 본문은 composition에서 돌고, `offset { }`, `layout`, `drawBehind`, `graphicsLayer { }`처럼 단계에 묶인 modifier 람다는 composition 때 등록만 되고 해당 단계에서 실행된다. 모든 modifier 람다가 그런 것은 아니다. `Modifier.composed`의 factory는 composition 중에 돌고, `clickable`의 `onClick` 같은 이벤트 람다는 입력이 들어올 때 돈다.
- `Modifier.offset(x, y)`처럼 값을 받는 버전은 composition에서 값을 읽고, `Modifier.offset { IntOffset(...) }` 람다 버전은 layout에서 읽는다. 결과 화면은 같고 값이 바뀔 때의 비용만 다르다.
- `Modifier.graphicsLayer { }` 블록 안에서 상태를 읽으면 재구성과 재배치 없이 레이어 속성만 갱신된다. 블록은 여러 번 호출될 수 있으므로 안에서 하는 일을 줄인다.
- 바뀌는 이유로 단계를 고른다. 항목 추가나 텍스트 변경은 무엇이 바뀌는 것이라 composition이 맞다. 스크롤 위치나 폭처럼 어디에 얼마나 크게가 바뀌면 layout, 회전, 크기 비율, 투명도처럼 어떻게가 바뀌면 `graphicsLayer { }`나 draw 람다에서 읽는다. 발표자는 대부분의 애니메이션이 뒤의 두 경우라고 정리한다.

### 값 대신 람다(provider)를 넘긴다

부모가 상태를 꺼내 자식에 값으로 넘기면 부모가 읽은 것이므로 값이 바뀔 때마다 부모와 모든 자식이 재구성된다. 카드 10장을 120Hz 화면에서 1초 드래그하면 최대 1,200번이다. 공식 성능 가이드는 성능 문제가 확인되면 상태 읽기를 늦추라고 하며, 자주 바뀌는 상태는 `() -> T` 람다로 넘기고 modifier도 람다 버전을 쓰라고 권한다. 람다 자체에도 비용이 있으므로, 매 프레임 바뀌는 값처럼 재구성 비용이 더 클 때 이득이다.

```kotlin
@Composable
fun CardDeck(state: CarouselState, cards: List<Card>) {
    // 부모는 ratio를 읽지 않고 읽는 방법만 넘긴다
    val ratioProvider = remember(state) { { state.ratio } }
    for ((index, card) in cards.withIndex()) {
        key(card.id) { DeckCard(card, index, ratioProvider) }
    }
}

@Composable
fun DeckCard(card: Card, index: Int, ratio: () -> Float) {
    Box(
        Modifier.graphicsLayer {
            val r = ratio() // 처음 읽는 곳이 graphicsLayer 블록이라 재구성이 없다
            val relative = index - floor(r)
            rotationY = angleFor(relative, r - floor(r))
            translationX = offsetFor(relative, r - floor(r))
        }
    )
}
```

- 파라미터 타입을 `Float` 대신 `() -> Float`로 두면 시그니처가 규칙이 되어 나중에 누가 고쳐도 값으로 넘기기 어렵다.
- 람다도 객체다. strong skipping이 꺼진 환경(Kotlin 2.0.20 미만에서 켜지 않았거나 직접 끈 경우)에서 람다가 캡처한 상태 객체가 unstable이면 부모가 다른 이유로 재실행될 때 람다가 새로 만들어져, 자식이 파라미터 변경으로 보고 건너뛸 수 있던 재구성을 건너뛰지 못할 수 있으므로 `remember`로 고정한다. Kotlin 2.0.20부터 기본인 strong skipping에서는 컴파일러가 composable 안의 람다를 캡처값을 키로 자동 remember하므로 수동 `remember`는 해롭지 않지만 필수도 아니다.
- provider는 값이 아니라 상태 객체를 담아야 한다. 값을 캡처하면 초기값에 고정된다.
- 검증은 Android Studio Layout Inspector의 Component Tree에서 View Options의 Show Recomposition Counts를 켜고 같은 드래그를 반복해 재구성 횟수와 건너뛴 횟수를 비교한다. API 29 이상, Compose 1.2.0 이상이 필요하다.

## Lazy 컴포넌트를 쓰지 않는 경우

`LazyRow`를 쓴다는 것은 세 가지를 받아들이는 일이다(발표의 정리). 항목이 겹치지 않고 일정 간격(`spacedBy`)으로 한 줄에 놓이고, 스크롤하면 모든 항목이 같은 거리만큼 평행 이동하며, 뷰포트에 보이는 항목(과 기본 prefetch가 미리 준비하는 앞쪽 일부)만 compose하고 배치한다. 책등이 3D로 펼쳐지는 책장처럼 항목 하나의 모습만 바뀌는 UI는 이 전제 위에서 만들 수 있다.

겹친 카드 덱은 세 전제를 모두 깬다.

- 포커스 카드와 다음 카드 사이만 넓고 나머지는 좁게 겹치며, 넘기는 동안 넓은 간격이 다음 쌍으로 옮겨간다. 간격 자체가 애니메이션이라 `spacedBy` 하나로 표현할 수 없다.
- 같은 드래그에 카드마다 이동 거리와 기울기가 다르다. 평행 이동이 아니라 카드별 변형이다.
- 좁게 겹쳐 한 화면에 여러 장이 동시에 보여 보이는 것만 만드는 이득이 줄고, Lazy가 정한 자리에서 그래픽 레이어로 옮겨 그리면 Lazy의 가시성 판단과 실제 화면이 어긋난다.

이때는 Lazy 대신 일반 반복문으로 카드를 직접 놓고 그래픽 레이어로 움직인다.

### 상태를 Float 하나로 둔다

- 상태는 픽셀 스크롤 오프셋이 아니라 카드 단위 위치 `ratio` 하나다. 인덱스를 0부터 세면 2.0은 인덱스 2 카드가 정면, 2.3은 인덱스 2에서 3으로 30% 넘어가는 중이다.
- 드래그 픽셀 변화량을 카드 한 장을 넘기는 데 필요한 손가락 이동 거리로 나눠 `ratio`를 바꾸고, 첫 카드와 마지막 카드 사이로 제한한다.
- `floor(ratio)`가 포커스 인덱스, 소수부가 진행도(0~1), 카드 인덱스에서 포커스 인덱스를 뺀 값이 상대 위치다. 상대 위치 0은 포커스, 1은 다음 카드, 2 이상은 뒤 카드, 음수는 지나간 카드다. 각도, 크기와 위치는 상대 위치와 진행도의 함수다.
- 겹치는 순서는 `zIndex`로, 원근은 `graphicsLayer`의 `cameraDistance`로 준다. 거리가 짧을수록 회전할 때 원근 왜곡이 커지고 그리기 결함이 생길 수 있다. 회전과 크기 변환의 기준점은 `transformOrigin`이며 기본값은 중심이다.

### 3D로 기울인 카드의 터치 판정

발표자는 특정 Compose 버전에서 `rotationY`와 `cameraDistance`를 준 레이어의 터치 판정 영역이 화면에 보이는 사다리꼴보다 넓게 잡혔다고 보고했다(미검증). 확인한 `graphicsLayer`와 `GraphicsLayerScope` 문서에는 레이어 변환과 터치 판정의 관계 설명이 없다. 판정 영역이 보이는 모양과 다르면 앞 카드의 넓은 영역이 뒤 카드의 보이는 조각을 가려, 뒤 카드를 눌러도 앞 카드가 열린다.

- 판정 영역을 실제로 그려 보이는 모양과 비교한다. 겉으로는 z 순서나 여백 문제처럼 보여도 원인이 판정 영역의 크기일 수 있다.
- 어긋나면 카드별 클릭을 버리고 컨테이너 하나에 포인터 입력을 달아 탭 좌표로 어느 카드인지 직접 계산한다. 렌더링과 같은 중심, 크기, 각도 함수를 쓰면 화면과 판정이 같은 수식에서 나온다.
- 기준점을 카드 중심에 두면 회전과 크기 변환 뒤에도 중심은 제자리다. Y축 회전의 화면 폭은 대략 `카드 폭 × scale × cos(각도)`이고 높이는 `카드 높이 × scale`이다. 원근 때문에 가장자리는 조금 어긋날 수 있다.
- 앞 카드부터 검사해 처음 맞는 카드를 돌려준다. 이 판정을 Compose에 의존하지 않는 순수 함수로 두면 이 좌표를 누르면 3번 카드, 제목과 카드 사이 여백은 없음 같은 시나리오를 단위 테스트로 지킬 수 있다.

### Lazy 없이 Paging 3를 쓸 때

Paging 3는 스크롤 위치가 아니라 UI가 접근한 인덱스로 다음 페이지를 요청한다.

- `LazyPagingItems.get(index)`는 항목을 돌려주면서 접근을 Paging에 알려 `prefetchDistance`를 채우는 로드를 일으킨다. `peek(index)`는 알리지 않고 돌려준다. `itemSnapshotList`를 읽어도 로드는 일어나지 않는다.
- `PagingConfig.prefetchDistance`는 로드된 끝에서 얼마나 가까운 접근이 추가 로드를 일으키는지 정하며 기본값은 `pageSize`다. 문서는 화면에 보이는 항목 수의 몇 배로 두라고 권한다.
- Lazy 컴포넌트는 보이는 항목과 기본 prefetch(Compose 1.13 문서 기준 `CacheWindow`)가 미리 compose하는 앞쪽 일부만 compose하므로, compose된 항목이 곧 접근한 항목이었고 신호 범위가 보이는 범위 근처로 저절로 맞았다. 직접 그리면 이 등식이 사라진다.
- 모든 카드를 `get`으로 읽으면 끝 카드도 보인다고 알려 다음 페이지가 오고, 새 카드도 `get`으로 읽혀 데이터 끝까지 연쇄 로드된다. 모두 `peek`으로 읽으면 다음 페이지가 오지 않는다.
- 신호 범위와 그리기 범위를 나눈다. 포커스 주변의 실제 보이는 범위만 `get`, 나머지는 `peek`으로 읽는다. 로드에 영향을 주는 쪽은 큰 인덱스 끝이므로 범위를 비대칭(예: 지나간 쪽인 작은 인덱스 3장, 다음 쪽인 큰 인덱스 6~7장)으로 둘 수 있다. 실제 선로딩 양은 이 범위와 `prefetchDistance`가 함께 정한다.
- 그리기는 보일 수 있는 범위에 한 번의 fling으로 이동할 수 있는 장수만큼 여유를 더해 compose하고 그 밖은 만들지 않는다. 발표자는 카드 생성과 제거가 화면 밖 여유분에서만 일어나 깜빡임이 없고, 불러온 카드가 늘어도 그리기 비용이 일정했다고 보고했다.

## AI에게 인터랙션을 맡길 때

아래는 발표자 한 사람의 경험에서 나온 권고다.

- 움직임은 말보다 뼈대 코드로 준다. 눕는다, 일어선다 같은 표현은 코드로 옮기는 방법이 여러 가지라 결과가 매번 달라진다. 상태 모델(`ratio` 하나가 모든 카드 모습을 정한다)과 최소 렌더링 구조를 먼저 만들어 주면 세부 수치와 정리는 AI가 빠르게 채운다.
- 정적 화면은 디자인 도구 연동으로 거의 그대로 옮길 수 있지만, 넘김 거리, fling 민감도 같은 손맛은 값을 바꾸고 직접 만져 보며 정해야 한다.
- 버그는 증상 대신 의심되는 원인이나 재현 조건을 준다. 2번을 눌렀는데 1번이 열린다고만 하면 z 순서와 여백만 고치는 반복이 생긴다. 카드별 터치 영역 전수 점검이나 이 좌표는 3번 카드여야 한다는 재현 테스트를 함께 요청한다.
- 매 프레임 바뀌는 값은 람다로 넘기고 draw 람다 안에서만 읽는다 같은 원칙을 프로젝트 지침에 적어 두면 처음부터 그 방식으로 작성된다.

## 점검 체크리스트

- 매 프레임 바뀌는 상태를 composable 본문에서 읽고 있지 않은가
- 자식 파라미터가 값이 아니라 `() -> T`인가. strong skipping이 꺼져 있으면 provider 람다를 `remember`로 고정했는가
- Layout Inspector의 재구성 횟수가 드래그 중 늘지 않는가
- 3D 변환한 항목의 터치 판정 영역을 그려 보이는 모양과 비교했는가
- Lazy 없이 Paging을 쓸 때 `get`과 `peek`의 범위를 나눴는가

## 출처

- [Jetpack Compose 기반 커스텀 3D 캐러셀 개발기 — NAVER D2](https://www.youtube.com/watch?v=0dY6pODrF2U) — NAVER Engineering Day 10th 발표, 2026-11-19 공개. 로컬 음성 전사로 읽었고 화면의 슬라이드와 코드는 보지 못했다. 위 예시 코드는 발표 설명을 바탕으로 다시 쓴 것이다. 3D 터치 판정은 관찰한 증상만 발표자 보고로 적었고, 발표자가 든 버전 번호와 Compose 소스 분석은 공식 문서나 이슈 트래커로 확인하지 못해 옮기지 않았다
- [Android Developers, Jetpack Compose phases](https://developer.android.com/develop/ui/compose/phases)
- [Android Developers, Follow best practices (Compose performance)](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- [Android Developers, Modifier.graphicsLayer](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/graphicsLayer.modifier)
- [Android Developers, Graphics modifiers](https://developer.android.com/develop/ui/compose/graphics/draw/modifiers)
- [Android Developers, Strong skipping mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [Android Developers, Modifier.composed](https://developer.android.com/reference/kotlin/androidx/compose/ui/composed.modifier)
- [Android Developers, GraphicsLayerScope](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/GraphicsLayerScope)
- [Android Developers, Debug your Compose UI](https://developer.android.com/develop/ui/compose/tooling/debug)
- [Android Developers, Lists and grids](https://developer.android.com/develop/ui/compose/lists)
- [Android Developers, LazyPagingItems](https://developer.android.com/reference/kotlin/androidx/paging/compose/LazyPagingItems)
- [Android Developers, PagingConfig](https://developer.android.com/reference/kotlin/androidx/paging/PagingConfig)

## 관련 문서

- [[Fine-Grained-Reactivity|세밀한 반응성: 시그널 그래프와 비동기]]
- [[Browser-Main-Thread-Offloading|메인 스레드 밖으로 보내기]]
- [[Swiper-Carousel|Swiper 이미지 슬라이드]]
- [[Kotlin-Coroutines-Fundamentals|Kotlin 코루틴의 실행, 취소와 오류 경계]]
