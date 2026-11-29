---
tags: [business, marketing, seo, naver, structured-data]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Restaurant Address Recipe Markup", "네이버 식당 마크업", "네이버 주소 마크업", "네이버 레시피 마크업", "PostalAddress", "Restaurant 구조화 데이터", "Recipe 구조화 데이터"]
---

# 네이버 식당, 주소와 레시피 마크업

식당(Restaurant), 주소(PostalAddress)와 레시피(Recipe)는 맛집, 장소와 요리 정보를 다루는 페이지에서 쓰는 타입이다. 네이버 서치어드바이저 가이드(2026-11-29 확인)를 schema.org 30.1 어휘와 대조했다. 세 가이드 모두 JSON-LD와 Microdata 예시를 함께 제공한다. 예시 화면 설명은 가이드 이미지 기준이며 실제 검색 결과와 다를 수 있다. 마크업이 노출을 보장하지 않는다는 조건과 타입 공통 규칙은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

2026-10-15 공지 이후 식당, 주소, 레시피의 부가 정보는 종류별 핵심 항목만 본문 아래에 짧게 요약되고 일부 항목은 노출되지 않을 수 있다. 같은 공지로 하우투(HowTo)의 단계별 전용 결과가 끝났고, Recipe를 HowTo 속성 아래 쓰지 말라는 레시피 가이드의 규칙은 2026-11-29에도 그대로다([[Naver-Structured-Data-Overview#공지로 바뀐 노출 상태|공지로 바뀐 노출 상태]]).

## 식당 (Restaurant)

식당 정보를 표기한다. 예시 화면에서는 요약문 아래에 영업 요일과 시간(예: `화,수,목,금,토 18:00-22:30`)이 한 줄로 표시된다. 기본 가이드라인은 설명 글 대신 숫자 위주로 간결하게 넣으라는 것이다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 | 식당 이름 |
| openingHours | 필수 | 요일, 시간 등 영업 시간 정보. 여러 개로 나누어 넣을 수 있다 |
| telephone | 필수 아님 | 지역 번호를 포함한 전체 전화번호 |
| image | 필수 아님 | 대표 이미지. ImageObject 또는 URL 형식 |
| url | 필수 아님 | 식당 웹 페이지 주소. 상대 경로나 단축 URL이 아닌 절대 경로 |
| servesCuisine | 필수 아님 | 식당의 메뉴. 여러 개면 하나씩 개별로 |
| priceRange | 필수 아님 | 가격대. 원, 달러 같은 통화 정보가 있으면 함께 |
| description | 필수 아님 | 식당 설명. 너무 길지 않게 내용 중심으로 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "네이버 식당",
  "openingHours": ["평일 11:00am - 19:00pm", "주말 12:00pm - 19:00pm"],
  "telephone": "(031) 000-0000",
  "image": {
    "@type": "ImageObject",
    "url": "https://example.com/photos/restaurant.jpg",
    "width": "700",
    "height": "500"
  },
  "url": "https://www.navercorp.com",
  "servesCuisine": ["김치찌개", "된장찌개", "고등어 구이"],
  "priceRange": "6,000원 ~ 8,000원",
  "description": "한식 전문점입니다."
}
</script>
```

전화번호는 자리표시값으로 바꿨다. Microdata 예시는 같은 값을 `meta itemprop="openingHours"` 두 줄, `span itemprop="servesCuisine"` 세 줄처럼 값마다 요소를 반복해 넣는다.

schema.org와 대조한 점은 다음과 같다.

- Restaurant는 FoodEstablishment, LocalBusiness를 거쳐 Organization과 Place의 하위 타입이다.
- servesCuisine의 schema.org 정의는 식당의 요리 종류(cuisine)다. 메뉴 항목을 넣으라는 것은 네이버의 사용법이며, schema.org에서 메뉴를 나타내는 속성은 `hasMenu`다.
- openingHours의 schema.org 형식은 두 글자 요일(`Mo`, `Tu`, `We`, `Th`, `Fr`, `Sa`, `Su`)과 24시간 표기다. 여러 요일은 쉼표로, 범위는 하이픈으로 잇는다(예: `Tu,Th 16:00-20:00`, `Mo-Su`). 가이드 예시는 `평일 11:00am - 19:00pm` 같은 자유 텍스트이고, 네이버가 어떤 형식을 해석하는지는 가이드에 없다.
- 식당 표에는 주소가 없다. Restaurant는 Place와 Organization의 `address`를 물려받으므로 아래 PostalAddress를 함께 넣을 수 있다. 네이버가 이를 식당 정보와 함께 표시하는지는 가이드에 없다.

## 주소 (PostalAddress)

검색 결과에 표시되는 주소 정보다. 예시 화면은 장소 소개 페이지의 결과이고, 요약문 아래 `주소` 줄에 그 장소의 도로명 주소가 표시된다.

- 사이트 공통 주소를 여러 페이지에 똑같이 쓰지 않게 주의한다.
- 요소마다 맞는 내용을 중복 없이 넣는다.
- 최대한 자세하고 명확하게 넣는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| postalCode | 필수 아님 | 숫자 또는 하이픈(-)으로 된 우편번호 |
| addressRegion | 필수 아님 | 주소 중 가장 큰 지역명 |
| addressLocality | 필수 아님 | addressRegion의 하위 지역 |
| streetAddress | 필수 | 도로명을 포함한 상세 주소 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "NAVER 1784",
  "address": {
    "@type": "PostalAddress",
    "postalCode": "13561",
    "addressRegion": "경기",
    "addressLocality": "성남시 분당구",
    "streetAddress": "정자일로 95"
  }
}
</script>
```

Microdata 예시도 Organization 범위 안에 `itemprop="address"`인 PostalAddress 범위를 두는 같은 구조다. schema.org 정의에서 addressRegion은 1단계 행정 구역(예: California), addressLocality는 그 안의 지역(예: Mountain View), streetAddress는 거리 주소(예: 1600 Amphitheatre Pkwy)이며, 가이드 예시의 경기, 성남시 분당구, 정자일로 95 배치와 맞는다.

## 레시피 (Recipe)

레시피 정보를 표기한다. 예시 화면에서는 번호 붙은 조리 단계 몇 개, 분량과 소요 시간(예: `5인분`, `30분 소요`), 완성 요리 이미지가 표시된다.

- HowTo 속성 아래에 작성하지 않는다. schema.org에서 Recipe는 HowTo의 하위 타입이다.
- 이미지는 완성된 요리처럼 레시피를 잘 나타내는 것을 쓴다. 썸네일이 아닌 원본을 쓰고, 이미지끼리 중복되지 않게 하며, 로고, 기본 이미지, 깨진 이미지를 쓰지 않는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 아님 | 레시피 제목 |
| image | 필수 아님 | 레시피 이미지 |
| recipeYield | 필수 아님 | 요리의 양. 숫자 또는 숫자와 단위(예: 인분, serving) |
| totalTime | 필수 아님 | 총 조리 시간. ISO 8601 기간 형식(예: `PT30M`) |
| recipeIngredient | 필수 아님 | 재료. 하나씩 개별로 넣고 순서 정보 같은 메타데이터는 넣지 않는다 |
| recipeInstructions | 필수 | 단계별 설명. 하나씩 개별로 넣고 순서 정보 같은 메타데이터는 넣지 않는다 |

가이드 표에는 필수 속성이 `recipeInstruction`(단수)으로 적혀 있지만 schema.org 속성과 가이드 예시는 `recipeInstructions`다. 단수형은 schema.org에 없는 속성이다.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Recipe",
  "name": "김치찌개 레시피",
  "image": "https://example.com/photos/recipe_sample.jpg",
  "recipeYield": "2 servings",
  "totalTime": "PT30M",
  "recipeIngredient": ["신김치 1그릇", "식용유 2스푼", "참치 1캔"],
  "recipeInstructions": [
    {"@type": "HowToStep", "text": "냄비에 김치를 넣는다."},
    {"@type": "HowToStep", "text": "김치 위에 식용유를 뿌리고 약불에서 볶는다."},
    {"@type": "HowToStep", "text": "볶은 김치에 참치를 넣고 함께 볶는다."}
  ]
}
</script>
```

가이드 예시는 재료와 단계를 6개씩 넣고, 마지막 HowToStep 뒤에 쉼표가 남아 JSON으로 해석되지 않는다. 위 예시는 단계는 앞 3개를, 재료는 그 단계에 쓰이는 3개(원문의 1, 2, 4번째인 신김치, 식용유, 참치)를 옮기고 끝 쉼표를 없앴다. 원문의 나머지 재료는 대파 1뿌리, 물 500ml, 고추가루 1스푼이다. Microdata 예시는 단계마다 `<span itemprop="recipeInstructions">냄비에 김치를 넣는다.</span>`처럼 텍스트 값을 반복한다.

schema.org에서 recipeInstructions의 값 범위는 CreativeWork, ItemList, Text이고, HowToStep은 ListItem과 CreativeWork의 하위 타입이라 JSON-LD의 단계 객체와 Microdata의 텍스트가 모두 유효하다. recipeYield는 QuantitativeValue나 Text, totalTime은 ISO 8601 기간(Duration)이다.

## 출처

- [네이버 서치어드바이저, 식당 (Restaurant)](https://searchadvisor.naver.com/guide/structured-data-restaurant) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시(전화번호는 자리표시값으로 바꿈), 예시 화면 전부
- [네이버 서치어드바이저, 주소 (Address)](https://searchadvisor.naver.com/guide/structured-data-address) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시, 예시 화면 전부
- [네이버 서치어드바이저, 레시피 (Recipe)](https://searchadvisor.naver.com/guide/structured-data-recipe) — 2026-11-29 확인, 기본과 이미지 가이드라인, 속성 표, JSON-LD와 Microdata 예시(재료와 단계는 일부만 옮김), 예시 화면 전부
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 부가 정보 요약 노출과 HowTo 결과 종료
- [schema.org, Restaurant](https://schema.org/Restaurant) — 2026-11-29 schema.org 30.1 어휘 파일로 타입 계층, openingHours 형식, servesCuisine과 hasMenu 정의 대조
- [schema.org, PostalAddress](https://schema.org/PostalAddress) — 같은 날 네 속성의 정의와 예 대조
- [schema.org, Recipe](https://schema.org/Recipe) — 같은 날 HowTo 상속, recipeInstructions와 recipeYield, totalTime의 값 범위 대조

## 관련 문서

- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 노출 조건, 지원 타입 지도와 검증
- [[Naver-Rating-and-Review-Markup|네이버 평점과 리뷰 마크업]] — 식당과 레시피 페이지의 평점, 리뷰 표기
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
