---
tags: [business, marketing, seo, naver, structured-data]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Breadcrumb and Carousel Markup", "네이버 사이트 이동 경로 마크업", "네이버 캐러셀 마크업", "BreadcrumbList", "ItemList 캐러셀"]
---

# 네이버 이동 경로와 캐러셀 마크업

두 마크업은 모두 schema.org ItemList 계열 타입의 `itemListElement`에 ListItem을 나열한다. 사이트 이동 경로(BreadcrumbList)는 현재 페이지가 사이트 계층의 어디에 있는지를, 캐러셀(ItemList)은 페이지에 담긴 목록형 데이터를 보여 준다. 네이버 서치어드바이저 가이드(2026-11-29 확인)를 schema.org 30.1 어휘와 대조했다. 예시 화면 설명은 가이드 이미지 기준이며 실제 검색 결과와 다를 수 있다. 마크업이 노출을 보장하지 않는다는 조건과 타입 공통 규칙은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

2026-10-15 공지 이후 검색 결과의 사이트 정보는 두 줄로 구성되고 이동 경로는 둘째 줄에 표시된다. 캐러셀은 같은 공지에 언급되지 않았다([[Naver-Structured-Data-Overview#공지로 바뀐 노출 상태|공지로 바뀐 노출 상태]]).

## 사이트 이동 경로 (BreadcrumbList)

검색 결과에 사이트 이동 경로를 나타내 검색 사용자가 웹페이지의 위치를 이해하도록 돕는다. 예시 화면에서는 결과 위쪽 도메인 뒤의 `도메인 › 경로` 자리가 강조돼 있다.

- 해당 페이지의 계층 구조를 키워드로 작성한다.
- 너무 긴 텍스트, 숫자나 특수 문자로만 된 이름은 피한다.
- 넓은 범위에서 시작해 점점 구체적인 순서로 넣는다. 예: `뉴스 > 스포츠 > 축구`, `국내도서 > 소설 > 한국소설`, `회사소개 > 회사개요 > 핵심가치`

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 | `top`, `홈` 같은 일반 단어가 아니라 페이지를 잘 설명하는 텍스트 |
| position | 필수 아님 | 계층 구조의 번호 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "item": { "@id": "https://example.com/news.html", "name": "뉴스" }
    },
    {
      "@type": "ListItem",
      "position": 2,
      "item": { "@id": "https://example.com/news/sports.html", "name": "스포츠" }
    }
  ]
}
</script>
```

```html
<ol itemscope itemtype="https://schema.org/BreadcrumbList">
  <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
    <a itemprop="item" href="https://example.com/news.html">
    <span itemprop="name">뉴스</span></a>
    <meta itemprop="position" content="1" />
  </li>
  <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
    <a itemprop="item" href="https://example.com/news/sports.html">
    <span itemprop="name">스포츠</span></a>
    <meta itemprop="position" content="2" />
  </li>
</ol>
```

schema.org와 대조한 점은 다음과 같다.

- BreadcrumbList는 ItemList의 하위 타입이다. schema.org 정의는 position으로 이동 경로의 순서를 재구성하고, 앞쪽 항목이 경로의 시작(top)이며 보통 현재 페이지로 끝난다고 설명한다. 네이버에서 position은 필수가 아니지만 가이드의 두 예시 모두 position을 넣는다.
- JSON-LD 예시는 name을 `item` 객체 안에 두고, Microdata 예시는 `item`을 URL 값으로 두고 name을 ListItem에 둔다. name은 schema.org Thing의 속성이라 두 위치 모두 유효하다.

## 캐러셀 (ItemList, ListItem)

목록형 데이터를 캐러셀 형태로 표기한다. 예시 화면에서는 결과 아래에 이미지와 이름으로 된 카드가 가로로 이어진다.

기본 가이드라인은 다음과 같다.

- 예제 1처럼 `item` 요소 아래에 name, image, url을 쓰거나, 예제 2처럼 `item` 없이 ListItem에 바로 쓸 수 있다.
- 1개 페이지에는 1개 listItem 사용을 권장한다. 가이드 예시가 ItemList 하나에 ListItem 6개를 넣으므로 캐러셀 목록(ItemList) 1개로 읽었지만 이는 해석이다.
- 개수가 적은 listItem은 쓰지 않는다. 최소 개수는 가이드에 없고 예시는 6개 항목이다.
- 요소 사이에 중복이 생기지 않게 한다.

이미지 가이드라인은 다음과 같다.

- 썸네일이 아닌 원본 이미지를 쓴다.
- 이미지끼리 중복되지 않게 한다.
- 해당 item을 잘 나타내는 이미지를 쓴다. 로고, 기본 이미지, 깨진 이미지는 쓰지 않는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 아님 | 각 item의 이름 |
| image | 필수 | item을 나타내는 이미지. ImageObject 또는 URL 형식 |
| url | 필수 아님 | item의 관련 URL. 상대 경로나 단축 URL이 아닌 절대 경로 |
| item | 필수 아님 | item 요소를 쓰면 그 안의 image는 필수, 나머지는 선택. Thing 아래의 모든 타입으로 쓸 수 있다 |
| position | 필수 아님 | 목록 번호. Integer 형식 |

가이드 예시는 6개 항목을 같은 형식으로 나열한다. 아래는 예제 1(`item` 사용)의 앞 2개 항목이다.

```html
<script type="application/ld+json">
{
  "@context": "http://schema.org",
  "@type": "ItemList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "item": {
        "@type": "Organization",
        "name": "라인",
        "image": "https://example.com/photos/listitem-1.jpg",
        "url": "https://example.com/listitem-url-1"
      },
      "position": "1"
    },
    {
      "@type": "ListItem",
      "item": {
        "@type": "Organization",
        "name": "네이버 랩스",
        "image": "https://example.com/photos/listitem-2.jpg",
        "url": "https://example.com/listitem-url-2"
      },
      "position": "2"
    }
  ]
}
</script>
```

예제 2는 `item` 없이 ListItem에 바로 값을 넣는다. Microdata 예시도 두 형태로 제공되며, 아래는 예제 2의 Microdata 앞 2개 항목이다.

```html
<ol itemscope itemtype="https://schema.org/ItemList">
  <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
    <span itemprop="name">라인</span>
    <img itemprop="image" src="https://example.com/photos/listitem-1.jpg"/>
    <link itemprop="url" href="https://example.com/listitem-url-1" />
    <meta itemprop="position" content="1" />
  </li>
  <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
    <span itemprop="name">네이버 랩스</span>
    <img itemprop="image" src="https://example.com/photos/listitem-2.jpg"/>
    <link itemprop="url" href="https://example.com/listitem-url-2" />
    <meta itemprop="position" content="2" />
  </li>
</ol>
```

schema.org와 대조한 점은 다음과 같다.

- 가이드 제목과 표는 ListItem을 내세우지만 바깥 타입은 ItemList이고 각 항목이 ListItem이다.
- ListItem은 `item`(Thing)과 `position`(Integer 또는 Text)을 갖고, name, image, url은 Thing에서 물려받는다. `item` 없이 ListItem에 바로 쓰는 예제 2도 이 때문에 유효하다.
- 표는 position을 Integer 형식으로 쓰라고 하지만 JSON-LD 예시는 문자열 `"1"`을 쓴다. schema.org 범위로는 둘 다 허용된다. 표를 따르려면 숫자 `1`로 쓴다.

## 출처

- [네이버 서치어드바이저, 사이트 이동 경로 (BreadcrumbList)](https://searchadvisor.naver.com/guide/structured-data-breadcrumb) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시, 예시 화면 전부
- [네이버 서치어드바이저, 캐러셀 (ListItem)](https://searchadvisor.naver.com/guide/structured-data-carousel) — 2026-11-29 확인, 기본과 이미지 가이드라인, 속성 표, JSON-LD 예제 1과 2, Microdata 예제 1과 2(6개 항목 중 2개씩 옮김), 예시 화면
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 이동 경로 표시 위치
- [schema.org, BreadcrumbList](https://schema.org/BreadcrumbList) — 2026-11-29 schema.org 30.1 어휘 파일로 정의와 position의 역할 대조
- [schema.org, ListItem](https://schema.org/ListItem) — 같은 날 item, position과 상속 속성의 적용 타입과 값 범위 대조

## 관련 문서

- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 노출 조건, 지원 타입 지도와 검증
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
