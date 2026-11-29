---
tags: [business, marketing, seo, naver, structured-data]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Structured Data", "네이버 구조화된 데이터", "네이버 구조화 데이터 마크업", "네이버 schema.org 마크업"]
---

# 네이버 구조화된 데이터 개요

구조화된 데이터는 콘텐츠의 정보를 그 유형에 맞는 세부 속성으로 구조화해 웹 페이지에 추가한 데이터다. 네이버 검색로봇은 이 정보를 자동으로 수집해 콘텐츠 특성에 맞게 정보를 구성하고 검색 반영에 활용한다. 네이버 서치어드바이저 웹마스터 가이드의 구조화된 데이터 문서 13편과 사이트 브랜드 FAQ(2026-11-29 확인)를 schema.org 30.1 어휘와 대조해 정리했다.

구현 코드(Next.js에서 JSON-LD를 넣는 방법과 `<` escaping)는 [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]]에서, Google과 네이버에 공통인 설정(robots.txt, 사이트맵, 대표 URL)과 엔진별로 하는 소유 확인은 [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]]에서 다룬다.

## 마크업해도 노출은 보장되지 않는다

노출 조건을 밝힌 범위는 가이드마다 다르다.

| 대상 | 가이드가 밝힌 조건 |
|---|---|
| 구조화된 데이터 전반 | 정상적으로 마크업해도 검색 결과에 반영된다고 보장하지 않는다. 페이지 콘텐츠에 따라 가장 적합하다고 판단한 다른 정보가 노출될 수 있다 |
| 주소, 이동 경로, 캐러셀, 평점, 리뷰, 레시피, 식당, TV 시리즈, 영화, 소프트웨어 | 예시 화면은 실제 검색 결과와 다를 수 있다. 이 정보는 다른 구조화된 마크업처럼 웹 문서 분석 등에 보조적으로 활용될 수 있으며, 해당 내용이나 형식으로 노출된다고 보장하지 않는다 |
| 사이트 연관 채널 | 수집한 정보는 노출을 보장하지 않고, 사용자 편의성이 높다고 엔진이 판단하는 경우 등에 일부 표현된다 |
| 사이트 브랜드 | 마크업 대상이 아니다. 로봇이 자동으로 추출한 이름을 표시하며, 원하는 정보를 직접 노출시키는 방법은 가이드에 없다 |
| 동영상 검색 | 마크업과 별도로 제휴 신청, 검토와 테스트를 거치고 수집 요청 API로 URL을 보낸다. `offers`가 있는 영상은 검색 결과에서 제외한다 |

[웹마스터도구 활용 가이드 PDF](https://searchadvisor.naver.com/doc/wmt_guide_ps_quality.pdf)(파일 생성 2025-02-12)의 3부는 네이버 검색엔진이 구조화 데이터를 해석해 검색 결과의 스니펫으로 활용한다고 설명하고, 주석에서 구조화된 데이터의 검색 반영은 현재 일부 사이트를 대상으로 한 시험 서비스이며 모든 사이트에 노출을 보장하지 않는다고 적는다. 이 자료에는 2020-11-16 종료된 `요청 > 채널 제출` 메뉴가 남아 있어 작성 시점이 파일 생성일보다 이를 수 있고, 시험 서비스라는 상태가 지금도 유효한지는 확인하지 못했다. 지금 가이드는 시험 서비스라는 말 없이 위 표의 조건만 적는다. 같은 PDF의 연관 채널 내용은 [[Naver-Site-Brand-and-Channels#교육 자료 PDF와 종료된 채널 제출|사이트 브랜드와 연관 채널]]에 있다.

마크업 배포, 로봇의 수집, 검색 결과의 표시는 서로 다른 단계다. 마크업을 넣은 것을 노출 완료로 보고하지 않는다.

## 공지로 바뀐 노출 상태

노출 방식의 변화는 가이드 본문보다 네이버 서치어드바이저 공식 블로그 공지로 먼저 알려졌다. 공지와 가이드를 날짜와 함께 적는다.

| 날짜 | 공지 | 노출 상태 |
|---|---|---|
| 2022-07-07 | 리치 결과 시작 | schema.org 구조화된 데이터를 담은 일부 웹페이지에 이미지, 리스트, 별점 같은 리치 결과를 주기 시작했다. 모든 구조화된 데이터가 리치 결과로 나오지 않고, 리치 결과로 노출된다고 순위가 높아지지 않는다고 했다. 2022-11-16 Aurora 공지는 이를 2022년 7월의 전면 확대 적용이라 부르고 당시 부가 요소로 이미지, 리스트, 평점, FAQ를 들었다 |
| 2026-07-09 | FAQ 노출 종료 예정(2026-07-08 공지) | 웹 검색 결과 카드 안에 자주 묻는 질문(FAQ)을 보여 주던 형식을 끝낸다고 알렸다. 시행은 확인하지 못했다. 남은 FAQ 마크업은 순위나 노출에 영향을 주지 않으며 웹 문서 분석 등에 보조로 쓰일 수 있다 |
| 2026-10-15 | 파비콘과 구조화된 데이터 노출 방식 변경 | 결과 템플릿을 통일하면서 사이트 정보를 두 줄로 구성하고 이동 경로를 둘째 줄에 둔다. 주소, 평점, 레시피, 리뷰, 식당, TV 시리즈, 영화, 소프트웨어는 종류별 핵심 항목만 본문 아래에 짧게 요약하고 일부 항목은 더 이상 나오지 않을 수 있다. 하우투(HowTo)의 단계별 전용 결과는 끝나고 일반 결과로 나온다. HowTo 마크업은 수집, 색인과 순위에 영향이 없고 지울 필요도 없지만 노출에는 쓰이지 않는다 |

- 2026-11-29 확인한 가이드의 구조화된 데이터 문서 13편에는 FAQ와 HowTo 타입 문서가 없다. HowTo는 레시피 가이드에서 Recipe를 HowTo 속성 아래 쓰지 말라는 규칙과 조리 단계의 HowToStep으로만 나온다. 종료된 형식을 지원 타입처럼 적는 어긋남은 찾지 못했다.
- 2026-10-15 공지는 캐러셀, 사이트 연관 채널과 동영상 검색을 따로 언급하지 않았다. 연관 채널의 바뀐 노출 방식은 고객센터가 안내한다([[Naver-Site-Brand-and-Channels|사이트 브랜드와 연관 채널]]).
- 동영상 검색과 소개 문서를 뺀 타입 가이드의 예시 이미지는 이미지 주소의 날짜가 모두 2026-10-15다. 개편에 맞춰 바꾼 것으로 보이지만, 이 날짜만으로 지금 실제 화면과 같다고 보지는 않는다.
- 지식스니펫도 2023-11-17부터 schema.org 일부 타입과 속성으로 공식 출처의 정보를 보여 준다([[Naver-AI-Search-Features|네이버 검색의 AI 기능과 출처 표시]]).

## 타입과 속성, 형식

schema.org의 구조화된 데이터는 데이터 타입(type)과 속성(property)으로 이뤄진다.

- 타입은 웹 페이지나 콘텐츠의 특성에 따른 속성의 조합이다. 한 웹 페이지에 2개 이상의 타입을 조합해 넣을 수 있다. 타입 목록은 schema.org vocabulary에 있다.
- 속성은 타입을 이루는 세부 정보다. 예를 들어 오디오 콘텐츠의 재생 시간과 재생 횟수가 속성이다.
- schema.org는 Microdata, RDFa, JSON-LD 등 여러 인코딩으로 쓸 수 있다. 네이버는 널리 쓰는 Microdata나 JSON-LD를 권장하고, 타입 가이드 11편은 두 형식의 예시를 함께 싣는다. 동영상 검색만 JSON-LD로 작성하게 한다.

다음은 소개 가이드의 JSON-LD 예시(음원 파일의 AudioObject)다.

```html
<script type="application/ld+json">
{
  "@context": "http://schema.org",
  "@type": "AudioObject",
  "contentUrl": "http://media.freesound.org/data/0/previews/719__elmomo__12oclock_girona_preview.mp3",
  "description": "Recorded on a terrace of Girona a sunday morning",
  "duration": "PT0M15S",
  "encodingFormat": "audio/mpeg",
  "name": "12oclock_girona.mp3"
}
</script>
```

가이드 예시는 duration을 `T0M15S`, encodingFormat을 `mp3`로 적었다. ISO 8601 기간은 `P`로 시작하고, schema.org는 encodingFormat에 MIME 형식을 쓰라고 하며, schema.org AudioObject 페이지의 같은 예시도 `PT0M15S`와 `audio/mpeg`을 쓴다. 위 예시는 그 값으로 고쳤다.

가이드는 schema.org가 2015년 W3C에 공식 편입돼 웹 표준의 하나가 됐다고 설명하고, 웹마스터도구 활용 가이드 PDF는 schema.org를 글로벌 표준 기구라고 부른다. W3C에는 2015-03-31 Schema.org Community Group이 만들어졌지만, W3C는 Community Group이 W3C 표준을 만들지 않는다고 밝힌다. schema.org는 W3C 권고안(Recommendation)이 아니라 커뮤니티가 관리하는 어휘로 본다.

## 지원 타입 지도

예시 화면 열은 가이드 이미지에서 요약문 주변에 덧붙은 표시이며 실제 검색 결과와 다를 수 있다.

| 검색 결과 요소 | schema.org 타입 | 네이버 필수 속성 | 예시 화면의 표시 | 정리한 문서 |
|---|---|---|---|---|
| 사이트 브랜드 | 없음(자동 추출) | 없음 | URL 줄 위의 사이트 이름 | [[Naver-Site-Brand-and-Channels#사이트 브랜드 영역\|브랜드]] |
| 사이트 연관 채널 | Person 또는 Organization | name, url, sameAs | 사이트 결과 아래의 채널 버튼 | [[Naver-Site-Brand-and-Channels#사이트 연관 채널 마크업\|연관 채널]] |
| 주소 | PostalAddress | streetAddress | 요약문 아래의 주소 줄 | [[Naver-Food-and-Place-Markup#주소 (PostalAddress)\|주소]] |
| 사이트 이동 경로 | BreadcrumbList | name | 도메인 뒤의 경로 | [[Naver-Breadcrumb-and-Carousel-Markup#사이트 이동 경로 (BreadcrumbList)\|이동 경로]] |
| 캐러셀 | ItemList 안의 ListItem | image | 이미지 카드의 가로 목록 | [[Naver-Breadcrumb-and-Carousel-Markup#캐러셀 (ItemList, ListItem)\|캐러셀]] |
| 평점 | AggregateRating | ratingValue, 그리고 ratingCount나 reviewCount 중 하나 | 별점과 평가 수 | [[Naver-Rating-and-Review-Markup#평점 (AggregateRating)\|평점]] |
| 리뷰 | Review | reviewBody | 인용 상자의 리뷰 문장 | [[Naver-Rating-and-Review-Markup#리뷰 (Review)\|리뷰]] |
| 레시피 | Recipe | recipeInstructions | 조리 단계, 분량과 소요 시간 | [[Naver-Food-and-Place-Markup#레시피 (Recipe)\|레시피]] |
| 식당 | Restaurant | name, openingHours | 영업 요일과 시간 | [[Naver-Food-and-Place-Markup#식당 (Restaurant)\|식당]] |
| TV 시리즈 | TVSeries | name, actor | 장르와 출연자 | [[Naver-Movie-TV-Software-Markup#TV 시리즈 (TVSeries)\|TV 시리즈]] |
| 영화 | Movie | name, actor | 별점과 출연자 | [[Naver-Movie-TV-Software-Markup#영화 (Movie)\|영화]] |
| 소프트웨어 | SoftwareApplication | name, applicationCategory | 별점과 카테고리 | [[Naver-Movie-TV-Software-Markup#소프트웨어 (SoftwareApplication)\|소프트웨어]] |
| 동영상 검색 | VideoObject(영상), Person(채널) | 영상 11항목, 채널 7항목(`@type` 포함) | 예시 화면 없음 | [[Naver-Video-Search-Data-Format\|데이터 형식]], [[Naver-Video-Search-Collection\|수집 신청]] |

## 타입 가이드에 공통으로 나오는 작성 규칙

- 여러 값은 하나씩 개별로 넣는다(재료, 조리 단계, 출연자, 연출자, 감독, 영화 장르, 메뉴, 운영체제). 식당의 영업 시간도 여러 개로 나눠 넣을 수 있다. JSON-LD는 배열로, Microdata는 같은 itemprop을 반복해 쓴다.
- 넣을 요소가 많으면 노출하고 싶은 요소를 먼저 넣는다(영화, TV 시리즈).
- URL은 상대 경로나 단축 URL이 아닌 절대 경로로 쓴다(식당, 소프트웨어, 캐러셀).
- 이미지는 ImageObject 또는 URL 형식이다(식당, TV 시리즈, 영화, 소프트웨어 스크린샷, 캐러셀).
- 설명은 너무 길지 않게 내용 중심으로 쓴다(식당, TV 시리즈, 영화, 소프트웨어).
- 이미지는 썸네일이 아닌 원본을 쓰고, 서로 중복되지 않게 하며, 로고, 기본 이미지, 깨진 이미지를 쓰지 않는다(레시피, 캐러셀).
- 한 페이지에 하나만 두는 대상은 리뷰 대상, 여러 평가를 모은 AggregateRating, 동영상 검색의 최상위 VideoObject나 Person이다. 캐러셀 가이드는 1개 페이지에 1개 listItem 사용을 권장하며, 이를 ItemList 1개로 읽는 것은 해석이다.
- 점수에는 음수와 지수 표기를 쓰지 않는다(평점, 리뷰).
- JSON-LD 값을 사용자에게 보이는 페이지 내용과 일치시키라는 조건은 동영상 가이드가 명시한다([[Naver-Video-Search-Collection#수집 신청 전 검증 체크리스트|수집 신청 전 체크리스트]]). 공개 본문과 일치하는 정보만 넣는다는 원칙은 [[SEO-Google-Naver-Operations#공통으로 설정하는 것|Google과 네이버 SEO 운영]]에도 있다.

## 검증

- 소개 가이드는 schema.org의 [Schema Markup Validator](https://validator.schema.org/)로 검증하라고 안내한다. 동영상 가이드는 JSON 문법 검사도 함께 안내한다.
- 이 도구는 schema.org 어휘를 기준으로 검사한다. 네이버 필수 속성, 값 형식(예: 동영상 날짜의 초와 timezone)과 표시 조건은 각 문서의 표로 따로 확인한다. 2026-11-29 동영상 가이드 샘플로 시험했을 때 네이버 확장 속성은 이 도구에서 오류나 경고로 표시됐다([[Naver-Video-Search-Data-Format#schema.org 정의와 다른 점|동영상 데이터 형식]]).
- Google 검색의 지원 여부와 필수 속성은 Google 문서에서 따로 확인한다. 같은 schema.org 타입이라도 엔진마다 요구 사항과 표시가 같다고 가정하지 않는다.
- 가이드 예시를 그대로 복사하지 않는다. 2026-11-29 확인한 예시의 문제는 다음과 같고, 각 문서의 예시는 고친 값으로 적었다.

| 가이드 | 예시의 문제 | 고친 내용 |
|---|---|---|
| 구조화된 데이터 소개 | AudioObject의 duration `T0M15S`, encodingFormat `mp3` | `PT0M15S`, `audio/mpeg` |
| 사이트 연관채널 | Microdata 예시에 필수 속성 name이 없다 | name 한 줄 추가 |
| 평점 | JSON-LD의 reviewCount 뒤 쉼표 누락 | 쉼표 추가 |
| 레시피 | JSON-LD 마지막 HowToStep 뒤의 끝 쉼표, 속성 표의 `recipeInstruction` 표기 | 끝 쉼표 삭제, `recipeInstructions` |
| 소프트웨어 | Microdata 예시의 itemtype이 Movie | SoftwareApplication |

## 출처

- [네이버 서치어드바이저, 구조화된 데이터 소개](https://searchadvisor.naver.com/guide/structured-data-intro) — 2026-11-29 확인, 정의, 노출 비보장, schema.org 타입과 속성, 언어 형식, 예시, 테스트 도구 전부
- [네이버 서치어드바이저, 사이트 브랜드 정보란](https://searchadvisor.naver.com/guide/faq-branding) — 2026-11-29 확인, 지원 타입 지도와 노출 조건에 반영(세부는 사이트 브랜드 문서)
- [네이버 서치어드바이저, 사이트 연관채널](https://searchadvisor.naver.com/guide/structured-data-channel) — 2026-11-29 확인, 같은 범위(세부는 사이트 브랜드 문서)
- [네이버 서치어드바이저, 주소 (Address)](https://searchadvisor.naver.com/guide/structured-data-address) — 2026-11-29 확인, 지원 타입 지도와 공통 규칙에 반영(세부는 식당, 주소와 레시피 문서)
- [네이버 서치어드바이저, 사이트 이동 경로 (BreadcrumbList)](https://searchadvisor.naver.com/guide/structured-data-breadcrumb) — 2026-11-29 확인, 같은 범위(세부는 이동 경로와 캐러셀 문서)
- [네이버 서치어드바이저, 캐러셀 (ListItem)](https://searchadvisor.naver.com/guide/structured-data-carousel) — 2026-11-29 확인, 같은 범위(세부는 이동 경로와 캐러셀 문서)
- [네이버 서치어드바이저, 평점 (AggregateRating)](https://searchadvisor.naver.com/guide/structured-data-rating) — 2026-11-29 확인, 같은 범위(세부는 평점과 리뷰 문서)
- [네이버 서치어드바이저, 리뷰 (Review)](https://searchadvisor.naver.com/guide/structured-data-review) — 2026-11-29 확인, 같은 범위(세부는 평점과 리뷰 문서)
- [네이버 서치어드바이저, 레시피 (Recipe)](https://searchadvisor.naver.com/guide/structured-data-recipe) — 2026-11-29 확인, 같은 범위(세부는 식당, 주소와 레시피 문서)
- [네이버 서치어드바이저, 식당 (Restaurant)](https://searchadvisor.naver.com/guide/structured-data-restaurant) — 2026-11-29 확인, 같은 범위(세부는 식당, 주소와 레시피 문서)
- [네이버 서치어드바이저, TV 시리즈 (TVSeries)](https://searchadvisor.naver.com/guide/structured-data-tvseries) — 2026-11-29 확인, 같은 범위(세부는 영화, TV 시리즈와 소프트웨어 문서)
- [네이버 서치어드바이저, 영화 (Movie)](https://searchadvisor.naver.com/guide/structured-data-movie) — 2026-11-29 확인, 같은 범위(세부는 영화, TV 시리즈와 소프트웨어 문서)
- [네이버 서치어드바이저, 소프트웨어 (Software)](https://searchadvisor.naver.com/guide/structured-data-software) — 2026-11-29 확인, 같은 범위(세부는 영화, TV 시리즈와 소프트웨어 문서)
- [네이버 서치어드바이저, 동영상 검색 (Video Search)](https://searchadvisor.naver.com/guide/structured-data-video) — 2026-11-29 확인, 같은 범위(세부는 동영상 검색 두 문서)
- [네이버 서치어드바이저, 웹마스터도구 활용 가이드 PDF](https://searchadvisor.naver.com/doc/wmt_guide_ps_quality.pdf) — 2026-11-29 확인(파일 생성일 2025-02-12, 종료된 메뉴가 남아 있어 작성 시점은 더 이를 수 있음), 3부의 스니펫 활용 설명, 시험 서비스 주석, schema.org 표현
- [채널 제출 기능이 11/16일 종료됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/222135091030) — 2020-11-04 공지, 2026-11-29 내려받은 사본으로 종료일 확인
- [웹 검색결과의 정보가 더 풍부해집니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/222803573916) — 2022-07-07 공지, 리치 결과 시작, 노출 조건과 순위 무관
- [구조화된 데이터 마크업 중 자주 묻는 질문(FAQ)의 노출이 종료됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224340385532) — 2026-07-08 공지, 2026-07-09 종료 예정과 남은 마크업의 취급
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 이동 경로, 부가 정보 요약, HowTo 종료
- [Aurora 프로젝트, 최적의 웹 검색 결과 제공을 위한 Richness 기술 소개 1 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/222930445562) — 2022-11-16 공지, 2022년 7월 전면 확대와 당시 리치 결과 요소
- [신뢰도 높은 출처가 제공하는 지식스니펫을 만나보세요 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/223267245336) — 2023-11-17 공지, 지식스니펫의 schema.org 활용
- [schema.org, Home](https://schema.org/) — 2026-11-29 지원 인코딩(RDFa, Microdata, JSON-LD)과 현재 버전 30.1 확인
- [schema.org, AudioObject](https://schema.org/AudioObject) — 2026-11-29 같은 음원 예시의 duration과 encodingFormat 값 확인
- [schema.org, encodingFormat](https://schema.org/encodingFormat) — 2026-11-29 schema.org 30.1 어휘 파일로 MIME 형식 정의 확인
- [W3C, Schema.org Community Group](https://www.w3.org/community/schemaorg/) — 2026-11-29 2015-03-31 개설 공지 확인
- [W3C, About W3C Community and Business Groups](https://www.w3.org/community/about/) — 2026-11-29 Community Group은 W3C 표준을 만들지 않는다는 설명 확인

## 관련 문서

- [[Naver-Site-Brand-and-Channels|네이버 사이트 브랜드와 연관 채널]] — 브랜드 영역과 sameAs 연관 채널 마크업
- [[Naver-Breadcrumb-and-Carousel-Markup|네이버 이동 경로와 캐러셀 마크업]] — BreadcrumbList와 ItemList
- [[Naver-Rating-and-Review-Markup|네이버 평점과 리뷰 마크업]] — AggregateRating과 Review
- [[Naver-Food-and-Place-Markup|네이버 식당, 주소와 레시피 마크업]] — Restaurant, PostalAddress, Recipe
- [[Naver-Movie-TV-Software-Markup|네이버 영화, TV 시리즈와 소프트웨어 마크업]] — Movie, TVSeries, SoftwareApplication
- [[Naver-Video-Search-Collection|네이버 동영상 검색 수집 신청]] — 제휴 신청, 수집 흐름과 노출 조건
- [[Naver-Video-Search-Data-Format|네이버 동영상 검색 데이터 형식]] — VideoObject와 채널 Person 속성 표
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js 구현
- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — 공통 SEO 설정과 단계별 증거
- [[AI-Search-Visibility|AI 검색 가시성 측정]] — 생성 AI 검색에서 구조화 데이터가 하는 역할의 한계
- [[Naver-AI-Search-Features|네이버 검색의 AI 기능과 출처 표시]] — 지식스니펫, AI 브리핑, AI 스니펫
