---
tags: [web, frontend, performance, browser, compositor, web-worker]
status: done
verified_at: 2026-11-25
category: "웹&네트워크(Web&Network)"
aliases: ["Browser Main Thread Offloading", "메인 스레드 밖으로 보내기", "FLIP", "Layout Thrashing", "레이아웃 스래싱", "List Virtualization", "DOM Recycling", "가상 스크롤", "OffscreenCanvas", "iOS Safari 120Hz"]
---

# 메인 스레드 밖으로 보내기와 일 없애기

[[Browser-Main-Thread|브라우저 메인 스레드]]를 아껴 쓰는 [[Browser-Main-Thread-Scheduling|스케줄링]]으로 해결되지 않는 일은 메인 스레드에서 하지 않거나 아예 하지 않는다. 다만 메인 스레드 밖의 스레드를 마음대로 쓸 수는 없어서, 밖에서도 할 수 있는 형태의 일만 골라 보낸다.

## 브라우저의 스레드 분담

| 스레드 | 하는 일 | 개발자가 쓸 수 있는 방법 |
|---|---|---|
| 메인 스레드 | JavaScript 실행, DOM, 스타일 계산, 레이아웃, 페인트 명령 생성, 이벤트 처리 | 직접 사용 |
| 컴포지터 스레드 | 이미 그려진 레이어를 합성하고, 스크롤과 일부 애니메이션을 처리 | 직접 명령할 수 없다. 합성만으로 표현되는 속성을 골라 간접적으로 맡긴다 |
| 래스터 스레드 | 페인트 명령을 픽셀로 변환 | 직접 명령할 수 없다 |
| 워커 스레드 | 명시적으로 만든 별도 JavaScript 실행 공간 | 직접 만들지만 DOM에 접근할 수 없다 |

메인 스레드를 막아도 CSS `transform` 애니메이션이 계속 도는 이유가 이 분담이다.

## 컴포지터에 올리기

`transform`과 `opacity`는 요소의 기하를 바꾸지 않고 이미 그려진 레이어를 옮기거나 투명도만 바꾸므로, 요소가 자체 레이어로 합성되면 레이아웃과 페인트 없이 컴포지터에서 처리된다. 반면 `top`, `left`, `width`, `height`로 움직이면 매 프레임 레이아웃이 다시 돌아 메인 스레드가 바쁠 때 함께 버벅인다. 위치 이동은 `transform: translate`, 크기 변화는 `transform: scale`로 표현한다. 속성별 비용은 [[Browser-Main-Thread#렌더링 차단과 변경 비용|렌더링 차단과 변경 비용]]에 있다.

### FLIP

목록에서 항목이 삭제되거나 순위가 바뀌어 다른 항목이 실제로 자리를 옮기는 애니메이션은 장식이 아니라 레이아웃 변경이다. `top`을 애니메이션하면 매 프레임이 레이아웃이 된다. FLIP은 레이아웃 변경을 한 번만 일으키고 움직이는 과정은 `transform`에 맡긴다.

1. First: 변경 전 위치를 잰다.
2. Last: 레이아웃을 실제로 바꾸고 새 위치를 잰다. 레이아웃은 여기서 한 번 일어난다.
3. Invert: 새 위치의 요소에 `transform`을 걸어 이전 위치에 있는 것처럼 되돌린다.
4. Play: 그 `transform`을 풀어내는 애니메이션을 돌린다. 이 구간은 컴포지터의 몫이다.

```ts
/**
 * 요소를 목록 맨 앞으로 옮기고 이전 위치에서 미끄러져 오는 것처럼 보이게 한다.
 * @param list 요소를 담은 목록
 * @param element 옮길 요소
 */
const moveToFrontWithFlip = (list: HTMLElement, element: HTMLElement): void => {
  const first = element.getBoundingClientRect(); // First
  list.prepend(element); // 레이아웃 변경은 한 번
  const last = element.getBoundingClientRect(); // Last
  const dx = first.left - last.left;
  const dy = first.top - last.top;
  element.animate(
    [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: 'none' }], // Invert, Play
    { duration: 300, easing: 'ease-in-out' },
  );
};
```

사용자에게는 옛 자리에서 새 자리로 이동하는 것처럼 보이지만, 요소는 이미 새 자리에 있고 `transform`으로 잠시 되돌아갔다 풀려나는 것이다. 애니메이션 동안 매 프레임 일어나는 일은 `transform` 보간뿐이라 메인 스레드 부하와 무관하게 부드럽다. 목록 재정렬 애니메이션의 일반적인 구현 방식이며, Vue `TransitionGroup`과 Framer Motion의 layout 애니메이션도 이 원리를 쓴다.

### will-change

`will-change: transform`은 곧 변할 요소를 미리 레이어로 준비하라는 힌트라 애니메이션 시작을 매끄럽게 만들 수 있다. 그러나 이미 있는 성능 문제에 대한 마지막 수단이다. 많은 요소에 걸면 메모리를 과하게 쓰고 렌더링이 복잡해져 오히려 느려진다. 스타일시트에 상시로 두기보다 변경 직전에 스크립트로 켜고 끝나면 `auto`로 되돌린다.

### 레이아웃 스래싱

스타일을 바꾼 직후 `offsetWidth`, `getBoundingClientRect()` 같은 레이아웃 값을 읽으면, 브라우저는 최신 값을 주기 위해 그 자리에서 레이아웃을 계산한다. 이를 강제 동기 레이아웃이라 하고, 반복문 안에서 읽기와 쓰기가 번갈아 일어나 이것이 연달아 반복되는 상황을 레이아웃 스래싱이라 한다. 읽기를 먼저 모두 끝내고(이전 프레임의 레이아웃 값을 그대로 쓸 수 있다) 쓰기를 모아서 한다.

```ts
// 나쁜 예: 반복마다 쓰기 뒤 읽기가 레이아웃을 강제한다
for (const element of elements) {
  element.style.width = `${element.offsetWidth + 10}px`;
}

// 좋은 예: 읽기를 모은 뒤 쓰기를 모은다
const widths = elements.map((element) => element.offsetWidth);
for (const [index, element] of elements.entries()) {
  element.style.width = `${widths[index] + 10}px`;
}
```

## 워커로 보내기

대용량 파싱, 이미지 처리, 복잡한 계산처럼 DOM과 무관한 순수 계산은 Web Worker로 보낸다. 워커는 메인 스레드와 분리된 스레드에서 JavaScript를 실행하므로 그동안 메인 스레드는 입력 반응과 화면 갱신에만 쓰인다. 사진의 폭을 줄이며 중요한 피사체를 지키는 seam carving처럼 수억 번의 연산이 드는 이미지 처리도, 메인 스레드에서 돌리면 계산이 끝날 때까지 화면 전체가 얼지만 워커에서 돌리면 화면이 반응하는 동안 중간 결과를 계속 보여줄 수 있다.

- 워커는 DOM에 접근할 수 없어 계산만 하고 결과를 메인 스레드로 돌려보낸다.
- `postMessage`는 기본적으로 데이터를 구조화 복제로 복사하므로 크기에 비례한 비용이 든다. 짧고 가벼운 작업을 보내면 통신 비용이 계산 비용보다 커져 손해다. 통신 비용을 상쇄할 만큼 무겁고 DOM과 무관한 작업이 대상이다.
- `ArrayBuffer` 같은 transferable 객체는 전송 목록에 넣으면 복사 대신 소유권이 옮겨진다. 보낸 쪽 버퍼는 분리(detached)되어 `byteLength`가 0이 되고 이후 읽기와 쓰기는 예외를 던진다. typed array 자체는 transferable이 아니고 그 밑의 `ArrayBuffer`를 넘긴다.

```ts
// 픽셀 버퍼를 복사 없이 넘긴다. 넘긴 뒤에는 이쪽에서 쓸 수 없다.
worker.postMessage({ buffer: pixels.buffer, width, height }, [pixels.buffer]);
```

바이너리 데이터와 워커의 언어 수준 동작은 [[JavaScript-Binary-Data-and-Workers]], Node.js의 대응 개념은 [[Worker-Threads-Core]]에 있다.

### 입력은 컴포지터 스크롤로, 그리기는 워커의 OffscreenCanvas로: iOS Safari 사례

iOS Safari는 120Hz 화면에서도 기본으로 `requestAnimationFrame`을 60Hz로 묶고 일반 페이지의 touch와 pointer 이벤트도 같은 빈도로 보낸다. 개발자 설정의 기능 플래그 `Prefer Page Rendering Updates near 60fps`를 끄면 풀리지만 사용자에게 요구할 수는 없다. 두 문장은 아래 글의 작성자 측정과 WebKit 버그 트래커의 사용자 보고 기준이며 Apple 공식 문서로는 확인하지 못했다. 2026-11-20 한 개발자 글이 설정 변경 없이 이 제한을 넘는 방법을 보였지만, 구현 세부에 기대므로 앱 전체를 이렇게 만들 방법은 아니다(작성자도 같은 결론이다).

- **입력: 스크롤 영역을 컨트롤러로.** 스크롤은 컴포지터가 JavaScript 왕복 없이 처리하므로, 스크롤 컨테이너의 위치를 화면 주사율에 맞춰 읽으면 네이티브 관성, 바운스와 스냅을 그대로 얻는 입력 장치가 된다. 작성자 측정에서 관성 스크롤 중 `scroll` 이벤트는 초당 5~26회뿐이라 `scrollTop`을 직접 읽었고, `MessageChannel`과 `setTimeout`으로 읽는 시점을 rAF 타임스탬프에 맞춰도 초당 서로 다른 위치는 80개, 빈 rAF 루프를 더해 90개였다. 남은 제한은 ProMotion이 90Hz로 충분하다고 고른 것이어서, 보이지 않는 작은 스크롤러를 예상되는 상호작용 동안만 움직여 디스플레이를 120Hz로 올린다. `scrollTop`이 정수로 반올림되는 손실은 스크롤 면을 기기 픽셀 비율만큼 키우고 컨테이너를 그 역수로 줄여 보정한다.
- **그리기: 워커의 OffscreenCanvas.** 입력을 120Hz로 받아도 DOM 갱신은 60Hz에 묶인다. `<canvas>`의 `transferControlToOffscreen()`으로 워커에 넘긴 OffscreenCanvas는 WebKit에서 페이지의 다음 렌더링을 기다리지 않고 프레임을 내보낸다. HTML 표준은 placeholder canvas를 화면에 반영할 때 window 이벤트 루프의 그래픽 갱신 단계를 건너뛰는 지름길을 구현에 권하며(encouraged), 워커가 그리고 메인 스레드가 바쁠 때 표시 지연을 크게 줄일 수 있다고 설명한다. 요구가 아닌 권장이므로 메인 스레드의 렌더링을 기다리도록 바뀌어도 표준 위반이 아니다.
- **측정과 위험(작성자 측정):** iPhone 18 Pro를 240fps로 촬영해 3초 드래그를 비교하니 컨트롤러 방식이 평균 118fps, pointer 이벤트가 60fps였고, 보통 30fps로 묶이는 저전력 모드에서도 60fps가 나왔다. 이 경로는 WebKit의 현재 구현에 기대며, 작성자는 Apple이 비슷한 우회 기법(`web-haptics`)을 공개 직후 막은 전례를 든다(확인하지 못했다).

일반 원칙으로 보면 위 스레드 분담을 그대로 쓴 것이다. 입력의 물리는 컴포지터에, 그리기는 워커에 두고 메인 스레드는 상태 계산만 맡는다. 구현 세부에 기댄 우회는 기능 감지와 일반 DOM 갱신 경로를 함께 두고, 디스플레이를 120Hz로 붙잡아 두는 전력 비용도 따진다(적용 제안).

## 일 자체를 없애기

유입이 최대 처리량을 넘으면 아무리 모아도 밀린 일은 쌓이고, 브라우저가 서버에 천천히 보내라고 요청할 수단도 마땅치 않다. 받은 일을 전부 하겠다는 전제를 버린다.

- **버리기**: 실시간 로그처럼 흘러가면 그만인 데이터는 처리가 밀리기 시작하면 오래된 것부터 버린다. 최신을 따라가는 것이 전부를 보여주는 것보다 중요하다.
- **합치기**: 순위나 시세처럼 최신값만 의미 있는 데이터는 밀린 업데이트를 병합해 마지막 값만 반영한다. 유입이 빨라져도 일의 양은 화면이 소화할 수 있는 만큼으로 고정된다.
- **생략하기**: 같은 입력에 같은 결과가 나오는 계산은 결과를 기억해 두고 재사용하는 메모이제이션으로 두 번째부터 생략한다.

디바운스는 입력 중의 실행을, 화면 밖 렌더링 지연은 보이지 않는 항목의 렌더링을 생략한 것이므로 이 역시 일을 없애는 방법이다. 작업을 더 빠르게 만들기 전에 그 일이 지금, 여기서, 꼭 일어나야 하는지를 먼저 묻는다.

### 긴 목록과 그리드의 가상화와 DOM 재사용

DOM 노드 하나는 싸지만 공짜가 아니다. 노드마다 메모리, 레이아웃, 스타일, 페인트 비용이 붙고, DOM이 클수록 클래스 하나를 바꿀 때의 스타일 재계산과 레이아웃도 비싸진다. 수만 행을 표로 다 그리거나 무한 스크롤로 행을 계속 붙이면 저사양 기기부터 느려진다.

- **가상화(windowing)**: 사용자에게 보이는 범위만 렌더링하고 스크롤에 따라 그 창을 옮긴다. 렌더링하는 노드 수가 데이터 건수가 아니라 창의 크기에 묶인다.
- **DOM 재사용(recycling)**: 창 밖으로 나간 요소를 지우고 새로 만드는 대신, 이미 만든 요소에 새 데이터를 채워 창 반대편에 다시 놓는다. 수십 개의 행 요소를 풀로 돌려 10만 건을 보여 주는 식이다.
- **배치는 직접 계산한다**: 요소를 재사용할 때마다 흐름 배치를 다시 하면 목록 전체가 재배치된다. 요소를 절대 위치로 두고 `transform`으로 옮기며, 계산한 위치는 캐시해 위로 되돌아갈 때 바로 쓴다. Chrome 글의 구현은 추가 선택으로 각 항목과 목록 컨테이너에 `contain: layout`을 준다.
- **스크롤 길이 확보**: 실제 행이 없어도 스크롤바가 전체 길이를 나타내도록 컨테이너 높이를 따로 만든다. 1px 요소를 `transform`으로 끝 위치에 두어 높이를 늘리는 방식이 있다.
- **overscan**: 빠르게 스크롤하면 새 행이 그려지기 전에 빈 공간이 번쩍일 수 있어 창 밖에 몇 개를 더 그려 둔다. 너무 많이 그리면 가상화의 이점을 깎으므로 최소로 둔다. 기본값은 라이브러리와 버전마다 다르다(react-window는 1.8 소스가 2, 2026-11-25 기준 v2.5.4의 List와 Grid가 3).
- **늦게 오는 데이터와 높이 변화**: 데이터가 오기 전에는 자리표시 요소(tombstone)를 두고, 실제 항목의 높이가 다르면 픽셀 대신 화면 맨 위 항목과 그 안의 오프셋을 기준으로 스크롤 위치를 보정한다(scroll anchoring).

그리드는 행과 열 두 축을 함께 가상화할 수 있다. 한 데이터 그리드 구현 사례는 두 축의 표시 범위를 이진 탐색으로 찾고, 셀 편집기 하나를 공유해 띄우는 방식을 쓴다고 소개한다. 행 높이나 열 너비가 제각각이면 누적 오프셋 배열에서 스크롤 위치의 첫 표시 행과 열을 찾을 수 있고, 편집기를 공유하면 재사용 풀의 행 구조를 바꾸지 않아도 된다(설계 해석). SI 화면에서는 엑셀 내려받기를 위해 전체 행을 숨긴 DOM에 따로 그려 두는 관행도 소개되는데, 이렇게 하면 가상화로 줄인 노드 수가 되살아나므로, 내보내기는 화면 DOM이 아니라 데이터에서 만든다(설계 해석).

한계도 있다. 화면에 없는 행은 DOM에 없으므로 그 행에 기대는 기능은 데이터 기준으로 다시 만들어야 한다(설계 해석). Chrome 글의 구현처럼 뷰포트를 지나가는 요소를 모두 붙이면, 매우 빠르게 스크롤할 때 레이아웃과 페인트가 따라가지 못해 잠깐 배경만 보일 수 있다. 가상화를 넣기 전에 DevTools로(web.dev 글은 FPS meter를 예로 든다) 렌더링과 스크롤 성능이 실제로 문제인지 먼저 잰다.

## 체크포인트

- 메인 스레드를 막아도 `transform` 애니메이션이 도는 이유와 `left` 애니메이션과의 차이
- FLIP이 레이아웃 변경을 한 번으로 줄이는 방법
- `will-change`를 상시로 두면 안 되는 이유
- 강제 동기 레이아웃과 레이아웃 스래싱, 읽기와 쓰기를 모으는 해법
- 워커가 유리한 작업과 손해인 작업, 구조화 복제와 transferable 전송의 차이
- 스크롤 컨테이너를 입력 장치로, 워커의 OffscreenCanvas를 출력으로 쓰면 iOS Safari의 60Hz 제한을 넘는 이유와 구현 세부에 기댄 우회의 위험
- 배압 상황에서 버리기, 합치기, 생략하기를 고르는 기준
- 10만 행 목록에서 렌더링 노드 수를 데이터 건수와 떼어 놓는 방법과 overscan을 크게 잡으면 안 되는 이유

## 출처

- [브라우저의 메인 스레드는 비싸다 — kciter.so, kciter](https://kciter.so/posts/the-expensive-main-thread/)
- [Avoid large, complex layouts and layout thrashing — web.dev](https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing)
- [MDN, Transferable objects](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects)
- [MDN, will-change](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change)
- [FLIP Your Animations — aerotwist.com, Paul Lewis](https://aerotwist.com/blog/flip-your-animations/)
- [Complexities of an infinite scroller — Chrome for Developers, Surma, Robert Flack](https://developer.chrome.com/blog/infinite-scroller)
- [Virtualize large lists with react-window — web.dev](https://web.dev/articles/virtualize-long-lists-react-window)
- [react-window — GitHub, Brian Vaughn](https://github.com/bvaughn/react-window)
- [DOM 풀링 방식의 데이터 그리드와 웹 컴포넌트 제작기 — 하찮은오후](https://www.youtube.com/watch?v=ZOJVdVnAH1M)
- [Bypassing iOS Safari's 60 FPS Limit to Build Web Applications That Feel Native — rida.dev, Rida F'kih](https://rida.dev/blog/bypassing-ios-safari-60-fps-limit) — 2026-11-20 게시. 스크롤 컨트롤러, 읽기 빈도, ProMotion, OffscreenCanvas 경로와 240fps 촬영 측정. 측정은 작성자 기기 기준이고 `web-haptics` 전례는 확인하지 못했다
- [HTML Standard, The canvas element](https://html.spec.whatwg.org/multipage/canvas.html) — 2026-11-29 placeholder canvas 갱신의 지름길이 권장(encouraged)이라는 문장 대조
- [WebKit Bugzilla, Bug 272226](https://bugs.webkit.org/show_bug.cgi?id=272226) — `Prefer Page Rendering Updates near 60fps` 플래그가 iPhone과 iPad에서 기본으로 켜져 있다는 사용자 보고(2024-04-09 댓글). WebKit의 공식 설명은 아니다
- [iOS Safari의 60 FPS 제한을 우회해 네이티브처럼 느껴지는 웹 애플리케이션 만들기 — GeekNews](https://news.hada.io/topic?id=37832)

## 관련 문서

- [[Browser-Main-Thread|브라우저 메인 스레드]]
- [[Browser-Main-Thread-Scheduling|메인 스레드 스케줄링]]
- [[Browser-CSS-Animation-and-Compatibility|브라우저 CSS 애니메이션과 호환성]]
- [[JavaScript-Binary-Data-and-Workers|JavaScript 바이너리 데이터와 워커]]
- [[Backpressure|배압]]
