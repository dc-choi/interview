---
tags: [business, marketing, seo, naver, structured-data]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Movie TV Series Software Markup", "네이버 영화 마크업", "네이버 TV 시리즈 마크업", "네이버 소프트웨어 마크업", "TVSeries", "SoftwareApplication"]
---

# 네이버 영화, TV 시리즈와 소프트웨어 마크업

영화(Movie), TV 시리즈(TVSeries)와 소프트웨어(SoftwareApplication)는 모두 schema.org CreativeWork의 하위 타입이고, 네이버 기준으로 이름과 대표 속성 하나가 필수다. 여러 값은 하나씩 나눠 넣고, 이미지는 ImageObject나 URL로, 설명은 너무 길지 않게 내용 중심으로 쓴다. 네이버 서치어드바이저 가이드(2026-11-29 확인)를 schema.org 30.1 어휘와 대조했다. 세 가이드 모두 JSON-LD와 Microdata 예시를 함께 제공한다. 예시 화면 설명은 가이드 이미지 기준이며 실제 검색 결과와 다를 수 있다. 마크업이 노출을 보장하지 않는다는 조건과 타입 공통 규칙은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

| 타입 | 네이버 필수 | 예시 화면에서 요약문 아래 줄 |
|---|---|---|
| Movie | name, actor | 별점과 평가 수, 출연자 이름 |
| TVSeries | name, actor | 장르, 출연자 이름 |
| SoftwareApplication | name, applicationCategory | 별점과 평가 수, 카테고리 |

영화와 소프트웨어 예시 화면의 별점은 두 가이드의 속성 표에 없는 항목이다. 평점 마크업은 [[Naver-Rating-and-Review-Markup|네이버 평점과 리뷰 마크업]]에서 다룬다.

2026-10-15 공지 이후 영화, TV 시리즈, 소프트웨어의 부가 정보는 종류별 핵심 항목만 본문 아래에 짧게 요약되고 일부 항목은 노출되지 않을 수 있다([[Naver-Structured-Data-Overview#공지로 바뀐 노출 상태|공지로 바뀐 노출 상태]]).

## 영화 (Movie)

actor, director, genre 등에 넣을 요소가 많으면 노출하고 싶은 요소를 먼저 넣는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 | 영화 이름 |
| actor | 필수 | 출연자 이름. 한 명씩 개별로 |
| director | 필수 아님 | 감독 이름. 한 명씩 개별로 |
| genre | 필수 아님 | 장르. 여러 개면 하나씩 개별로(예: SF, 액션, 로맨스) |
| image | 필수 아님 | 대표 이미지. ImageObject 또는 URL 형식 |
| description | 필수 아님 | 영화 설명. 너무 길지 않게 내용 중심으로 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Movie",
  "name": "네이버 스릴러",
  "actor": [
    {"@type": "Person", "name": "김배우"},
    {"@type": "Person", "name": "최배우"}
  ],
  "director": {"@type": "Person", "name": "김감독"},
  "genre": ["스릴러"],
  "image": {
    "@type": "ImageObject",
    "url": "https://example.com/photos/movie.jpg",
    "width": "700",
    "height": "500"
  },
  "description": "네이버 생활을 그린 영화입니다."
}
</script>
```

## TV 시리즈 (TVSeries)

actor, creator 등에 넣을 요소가 많으면 노출하고 싶은 요소를 먼저 넣는다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 | 프로그램 이름 |
| actor | 필수 | 출연자 이름. 한 명씩 개별로 |
| creator | 필수 아님 | 연출자 이름. 한 명씩 개별로 |
| genre | 필수 아님 | 프로그램 장르(예: 코미디, 호러, 드라마) |
| image | 필수 아님 | 대표 이미지. ImageObject 또는 URL 형식 |
| description | 필수 아님 | 프로그램 설명. 너무 길지 않게 내용 중심으로 |

가이드 예시는 영화 예시와 구조가 같다. `@type`이 `TVSeries`이고, 연출자를 `"creator": {"@type": "Person", "name": "김감독"}`으로 넣고, genre를 배열이 아닌 문자열 `"드라마"`로 넣는 점이 다르다. 이름, 이미지 URL과 설명은 프로그램에 맞는 값이다. Microdata 예시는 출연자마다 `<div itemprop="actor" itemscope itemtype="https://schema.org/Person">`를 반복한다.

## 소프트웨어 (SoftwareApplication)

PC, 모바일, 태블릿 등에서 실행하는 소프트웨어의 정보다.

| 속성 | 필수 여부 | 설명 |
|---|---|---|
| name | 필수 | 소프트웨어 이름 |
| applicationCategory | 필수 | 소프트웨어 카테고리 |
| operatingSystem | 필수 아님 | 지원 운영체제(예: Android, iOS). 하나씩 개별로, 버전 정보가 있으면 함께 |
| url | 필수 아님 | 소프트웨어 웹페이지나 다운로드 URL. 상대 경로나 단축 URL이 아닌 절대 경로 |
| screenshot | 필수 아님 | 스크린샷. ImageObject 또는 URL 형식 |
| description | 필수 아님 | 소프트웨어 설명. 너무 길지 않게 내용 중심으로 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "네이버 유틸리티",
  "applicationCategory": "유틸리티",
  "operatingSystem": ["iOS", "Android"],
  "url": "https://example.com/software_url",
  "screenshot": [
    {"@type": "ImageObject", "url": "https://example.com/photos/software_1.jpg", "width": "700", "height": "500"},
    {"@type": "ImageObject", "url": "https://example.com/photos/software_2.jpg", "width": "700", "height": "500"}
  ],
  "description": "네이버 유틸리티 애플리케이션입니다."
}
</script>
```

가이드의 Microdata 예시는 바깥 요소가 `itemtype="https://schema.org/Movie"`로 적혀 있다. 소프트웨어로 해석되려면 아래처럼 SoftwareApplication으로 고친다.

```html
<div itemscope itemtype="https://schema.org/SoftwareApplication">
 <span itemprop="name">네이버 유틸리티</span>
 <span itemprop="applicationCategory">유틸리티</span>
 <span itemprop="operatingSystem">iOS</span>
 <span itemprop="operatingSystem">Android</span>
 <link itemprop="url" href="https://example.com/software_url" />
 <img itemprop="screenshot" src="https://example.com/photos/software_1.jpg"/>
 <img itemprop="screenshot" src="https://example.com/photos/software_2.jpg"/>
 <span itemprop="description">네이버 유틸리티 애플리케이션입니다.</span>
</div>
```

## schema.org 정의와 네이버 조건의 차이

- actor의 값은 Person 또는 PerformingGroup, director는 Person이다. 가이드 예시의 인물 이름은 예시용 가명이다.
- TVSeries에는 schema.org `director` 속성이 따로 있다. creator의 schema.org 정의는 작품의 작성자(author와 같은 뜻)인데, 네이버 TV 시리즈 가이드는 연출자를 creator로 받는다. 네이버 표에 맞추려면 연출자를 creator에 넣는다.
- applicationCategory의 schema.org 설명은 `Game, Multimedia`, operatingSystem은 `Windows 7, OS X 10.6, Android 1.6`처럼 한 문자열에 여러 값을 쉼표로 나열한 예를 든다. 네이버는 운영체제를 하나씩 개별로 넣으라고 한다.
- screenshot과 image의 값 범위는 ImageObject 또는 URL이고, genre는 Text, URL 또는 DefinedTerm이다.

## 출처

- [네이버 서치어드바이저, 영화 (Movie)](https://searchadvisor.naver.com/guide/structured-data-movie) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시, 예시 화면 전부
- [네이버 서치어드바이저, TV 시리즈 (TVSeries)](https://searchadvisor.naver.com/guide/structured-data-tvseries) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시(영화 예시와 다른 점만 옮김), 예시 화면 전부
- [네이버 서치어드바이저, 소프트웨어 (Software)](https://searchadvisor.naver.com/guide/structured-data-software) — 2026-11-29 확인, 기본 가이드라인, 속성 표, JSON-LD와 Microdata 예시(Microdata의 타입 오류 수정), 예시 화면 전부
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 부가 정보 요약 노출
- [schema.org, Movie](https://schema.org/Movie) — 2026-11-29 schema.org 30.1 어휘 파일로 actor, director, genre의 적용 타입과 값 범위 대조
- [schema.org, TVSeries](https://schema.org/TVSeries) — 같은 날 director와 creator 정의 대조
- [schema.org, SoftwareApplication](https://schema.org/SoftwareApplication) — 같은 날 applicationCategory, operatingSystem, screenshot 대조

## 관련 문서

- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 노출 조건, 지원 타입 지도와 검증
- [[Naver-Rating-and-Review-Markup|네이버 평점과 리뷰 마크업]] — 예시 화면의 별점에 해당하는 평점 표기
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
