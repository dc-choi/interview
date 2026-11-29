---
tags: [business, marketing, seo, naver, structured-data, review]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Rating and Review Markup", "네이버 평점 마크업", "네이버 리뷰 마크업", "AggregateRating 마크업", "Review 구조화 데이터"]
---

# 네이버 평점과 리뷰 마크업

평점(AggregateRating)은 여러 평가를 모은 점수와 개수를, 리뷰(Review)는 개별 리뷰의 글과 점수를 표기한다. 둘 다 Product 같은 리뷰 대상 타입의 속성(`aggregateRating`, `review`)으로 넣는다. 네이버 서치어드바이저 가이드(2026-11-29 확인)를 schema.org 30.1 어휘와 대조했다. 예시 화면 설명은 가이드 이미지 기준이며 실제 검색 결과와 다를 수 있다. 마크업이 노출을 보장하지 않는다는 조건과 타입 공통 규칙은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

2026-10-15 공지 이후 평점과 리뷰를 비롯한 부가 정보는 종류별 핵심 항목만 본문 아래에 짧게 요약되고, 일부 항목은 더 이상 노출되지 않을 수 있다([[Naver-Structured-Data-Overview#공지로 바뀐 노출 상태|공지로 바뀐 노출 상태]]).

## 평점 (AggregateRating)

평가 점수와 평가 또는 리뷰 개수를 표기한다. 예시 화면에서는 요약문 아래에 별 아이콘, 점수와 괄호 안의 평가 수(예: `4.3 (11만)`)가 한 줄로 붙는다.

- 평가가 여러 개인 페이지는 AggregateRating 1개에 최종 점수를 넣는다.
- 값은 0 이상의 정수나 소수만 허용한다. 음수, 지수 표기, 텍스트는 쓸 수 없다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| ratingValue | 필수 | 평점 점수 |
| bestRating | 선택 | 평가 체계의 최고값. ratingValue보다 크거나 같아야 한다 |
| ratingCount | 조건부 | 평점을 이룬 개별 평점의 총개수 |
| reviewCount | 조건부 | 평점과 함께 또는 평점 없이 입력된 리뷰의 개수 |

평점을 표시하려면 ratingCount와 reviewCount 중 하나가 반드시 있어야 한다. 둘 다 있으면 ratingCount 값을 우선 표시한다.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "bestRating": "5",
    "reviewCount": "10",
    "ratingCount": "10"
  }
}
</script>
```

가이드의 JSON-LD 예시는 `"reviewCount": "10"` 뒤의 쉼표가 빠져 JSON으로 해석되지 않는다. 위 예시는 쉼표를 보탠 것이다. 가이드의 Microdata 예시는 바깥 itemscope 없이 `itemprop="aggregateRating"`인 조각만 싣고 어디에 넣는지 밝히지 않는다. JSON-LD 예시를 따르면 Product 같은 리뷰 대상의 범위 안에 넣는 조각으로 읽히지만 이는 해석이다.

```html
<div itemprop="aggregateRating" itemscope itemtype="https://schema.org/AggregateRating">
  <span itemprop="ratingValue">4.5</span>
  <span itemprop="bestRating">5</span>
  <span itemprop="reviewCount">11</span>
  <span itemprop="ratingCount">11</span>
</div>
```

## 리뷰 (Review)

개별 리뷰를 텍스트와 점수로 표기한다. 예시 화면에서는 요약문 아래 인용 상자에 리뷰 문장이 표시된다.

- 리뷰 대상(Product 등)의 속성 아래에 개별 리뷰를 `review`로 넣는다.
- 한 페이지의 리뷰 대상은 1개로 한다.
- ratingValue와 bestRating에는 음수나 지수 표기를 쓰지 않는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| reviewBody | 필수 | 리뷰 내용. 숫자나 특수 문자로만 된 의미 없는 문구는 넣지 않는다 |
| ratingValue | 필수 아님 | 평가 점수. 0~5가 기본 범위다 |
| bestRating | 필수 아님 | 평가 체계의 최고값. 없으면 5를 기본값으로 쓴다. ratingValue보다 큰 값이어야 한다 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "review": [
    {
      "@type": "Review",
      "reviewBody": "마음에 드는 제품입니다.",
      "reviewRating": { "@type": "Rating", "bestRating": "5", "ratingValue": "4" }
    },
    {
      "@type": "Review",
      "reviewBody": "판매자분이 매우 친절합니다.",
      "reviewRating": { "@type": "Rating", "bestRating": "5", "ratingValue": "5" }
    }
  ]
}
</script>
```

가이드 예시는 같은 형식의 리뷰 3개를 넣는다. Microdata 예시도 같은 구조(Product 안의 `review`, 그 안의 `reviewRating`)다.

```html
<div itemscope itemtype="https://schema.org/Product">
  <div itemprop="review" itemscope itemtype="https://schema.org/Review">
    <span itemprop="reviewBody">마음에 드는 제품입니다.</span>
    <div itemprop="reviewRating" itemscope itemtype="https://schema.org/Rating">
      <span itemprop="bestRating">5</span>
      <span itemprop="ratingValue">4</span>
    </div>
  </div>
</div>
```

## schema.org 정의와 네이버 조건의 차이

- 리뷰 표의 ratingValue와 bestRating은 Review가 아니라 Rating의 속성이다. 리뷰에서는 예시처럼 `reviewRating`(Rating) 객체 안에 쓴다. AggregateRating은 Rating의 하위 타입이라 두 속성을 직접 갖고, Integer 값인 ratingCount와 reviewCount를 더 갖는다.
- schema.org의 ratingValue 사용 지침은 ASCII 숫자 0~9를 쓰고 소수점은 `,`가 아닌 `.`로 쓰라고 한다. 0 이상만 허용하는 것, ratingCount와 reviewCount 중 하나를 요구하고 ratingCount를 우선 표시하는 것은 네이버 조건이다.
- 현재(30.1) schema.org의 bestRating 정의는 평가 체계의 최고값이라는 설명뿐이고 기본값을 정하지 않는다. 이전 판의 정의는 확인하지 않았다. 값이 없을 때 5로 보는 것은 네이버 리뷰 가이드의 처리 규칙이다.
- bestRating과 ratingValue의 관계는 두 가이드의 표현이 다르다. 평점 가이드는 bestRating이 ratingValue 이상이면 되고, 리뷰 가이드는 더 커야 한다고 적는다. 그런데 리뷰 예시에도 5점 만점에 5점인 리뷰가 있다. 어느 쪽이 실제 처리 기준인지는 가이드로 확인할 수 없다.
- 두 가이드 예시의 리뷰 대상은 모두 Product이고, 이름 같은 다른 속성 없이 평점이나 리뷰만 넣었다. 리뷰 대상에 따로 요구하는 속성은 가이드에 없다.

## 적용할 때 확인할 것

- 평점과 리뷰는 공개 본문과 일치하는 정보만 넣는다는 공통 원칙([[SEO-Google-Naver-Operations#공통으로 설정하는 것|Google과 네이버 SEO 운영]])을 따른다. 상품 리뷰 데이터를 어떻게 모으고 보여 줄지는 [[Commerce-Product#상품평과 Q&A|커머스 상품의 상품평과 Q&A]]에서 다룬다.
- 한 Product에 aggregateRating과 review를 함께 넣는 구조는 schema.org상 유효하다. 네이버가 둘을 함께 표시하는지는 가이드에 없다.
- 영화와 소프트웨어의 예시 화면에도 별점이 보이지만 그 두 가이드의 속성 표에는 평점 항목이 없다.

## 출처

- [네이버 서치어드바이저, 평점 (AggregateRating)](https://searchadvisor.naver.com/guide/structured-data-rating) — 2026-11-29 확인, 기본 가이드라인, 속성 표와 주1(표시 조건), JSON-LD와 Microdata 예시, 예시 화면 전부
- [네이버 서치어드바이저, 리뷰 (Review)](https://searchadvisor.naver.com/guide/structured-data-review) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시, 예시 화면 전부
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 부가 정보 요약 노출
- [schema.org, AggregateRating](https://schema.org/AggregateRating) — 2026-11-29 schema.org 30.1 어휘 파일로 타입 계층, 속성의 적용 타입과 값 범위 대조
- [schema.org, Rating](https://schema.org/Rating) — 같은 날 ratingValue 사용 지침과 bestRating 정의 대조
- [schema.org, Review](https://schema.org/Review) — 같은 날 reviewBody와 reviewRating 대조

## 관련 문서

- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 노출 조건, 지원 타입 지도와 검증
- [[Naver-Movie-TV-Software-Markup|네이버 영화, TV 시리즈와 소프트웨어 마크업]] — 예시 화면에 별점이 함께 보이는 타입
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
- [[Commerce-Product|커머스 상품(Product) 도메인]] — 상품평 데이터의 설계
