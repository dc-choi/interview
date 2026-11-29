---
tags: [business, marketing, seo, naver]
status: index
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Search", "네이버 검색 웹마스터 가이드", "네이버 서치어드바이저"]
---

# 네이버 검색 웹마스터 가이드

네이버 서치어드바이저의 웹마스터 가이드 54편과 안내 페이지를 2026-11-29 기준으로 주제별로 정리한 문서 모음이다. 서치어드바이저 고객센터, 네이버 검색 고객센터, 두 공식 블로그의 공지와 교육 자료에서 가져온 내용은 문서마다 날짜와 출처를 따로 적는다. Google과 공통인 설정과 엔진별 차이는 [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]]에서 시작한다.

## 검색 동작과 사이트 기본

- [x] [[Naver-Web-Search-Basics|네이버 웹 검색의 동작과 사이트 점검 순서]] — 발견, 수집, 색인과 노출 단계, 웹마스터도구 등록과 소유 확인, 첫 반영 순서와 기간, 노출되지 않을 때의 점검표
- [x] [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — Yeti, Ads-Naver, Blueno와 역 DNS, IP 목록 확인, robots.txt 응답 코드별 해석(RFC 9309 대조)과 규칙 예시, 리소스와 파비콘, 로봇 메타 태그(noindex, nofollow, nosourceinfo)
- [x] [[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL, 리다이렉트와 사이트 이전]] — 단일 호스트와 선호 URL, 모바일 사이트, 301, 302와 meta refresh, 연속 리다이렉트, Apache 예시 교정, 사이트 이전 5단계와 운영 종료
- [x] [[Naver-HTTP-Status-and-Error-Pages|네이버 검색과 HTTP 응답 코드, 오류 페이지]] — 상황별 응답 코드, 오류 페이지 작성, 불용문서와 소프트 404, 네이버 HTTP 표의 RFC 9110 대조
- [x] [[Naver-URL-Links-and-JavaScript|네이버 검색로봇이 읽는 URL, 링크와 자바스크립트]] — 검색 친화적인 URL, 부분 식별자와 해시뱅, 호스트 이름 표준, 링크 마크업, SPA 렌더링 순서와 SSR 권장
- [x] [[Naver-Page-Metadata|네이버 검색의 페이지 메타데이터]] — 제목, 설명과 진단 항목, 오픈 그래프와 og:image 기준, 소셜 미디어 태그, 파비콘 크기, 형식과 우선순위

## 콘텐츠 품질과 스팸

- [x] [[Naver-Content-Quality-Guidelines|네이버 검색의 콘텐츠 품질 기준]] — 사이트 기본 설정, 콘텐츠 작성 5원칙과 점검 질문, 신뢰도와 활성도, 채널 운영
- [x] [[Naver-Web-Spam-Policy|네이버 웹 콘텐츠 스팸 기준]] — 18개 스팸 유형의 기준별 정리, 해킹된 사이트 점검(검색 피싱 사례)과 노출 정상화 요청

## 랭킹 이력과 AI 검색

- [x] [[Naver-Search-Ranking-History|네이버 웹 검색 랭킹의 기준과 업데이트 이력]] — 고객센터가 밝힌 순위 요소, 2014~2026 랭킹 업데이트 연표, Aurora 공지의 운영 신호, 2019 적합도 5단계, 사용자마다 다른 맞춤형 결과
- [x] [[Naver-AI-Search-Features|네이버 검색의 AI 기능과 출처 표시]] — 지식스니펫, AI 브리핑, 출처설명, AI 스니펫, AI탭, 관련질문의 시작 시점, 출처 표시, 인용 기준과 운영자가 할 수 있는 것

## 구조화된 데이터와 동영상

- [x] [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 노출 비보장 조건, schema.org 타입과 형식, 지원 타입 지도, 타입 공통 작성 규칙, 검증과 가이드 예시의 오류
- [x] [[Naver-Site-Brand-and-Channels|네이버 사이트 브랜드와 연관 채널]] — 자동 추출되는 브랜드 영역과 오류 제보, sameAs 연관 채널 마크업과 지원 채널 목록
- [x] [[Naver-Breadcrumb-and-Carousel-Markup|네이버 이동 경로와 캐러셀 마크업]] — BreadcrumbList와 ItemList 캐러셀의 필수 속성, 이미지 가이드라인과 예시
- [x] [[Naver-Rating-and-Review-Markup|네이버 평점과 리뷰 마크업]] — AggregateRating 표시 조건, Review 작성 규칙과 schema.org 정의와의 차이
- [x] [[Naver-Food-and-Place-Markup|네이버 식당, 주소와 레시피 마크업]] — Restaurant, PostalAddress, Recipe의 필수 속성과 schema.org 형식 차이
- [x] [[Naver-Movie-TV-Software-Markup|네이버 영화, TV 시리즈와 소프트웨어 마크업]] — Movie, TVSeries, SoftwareApplication의 필수 속성과 예시
- [x] [[Naver-Video-Search-Collection|네이버 동영상 검색 수집 신청]] — 제휴 신청, 수집 흐름, URL 일치, 유료와 로그인 영상 조건, 수집 전 체크리스트
- [x] [[Naver-Video-Search-Data-Format|네이버 동영상 검색 데이터 형식]] — VideoObject와 채널 Person 속성 표, 샘플, 자주 하는 실수, 확장 속성의 검증 결과

## 웹마스터도구와 수집 요청

- [x] [[Naver-Webmaster-Tool-Setup|네이버 웹마스터도구 등록과 소유 확인]] — 서치어드바이저 구성, 사이트 추가 조건(계정당 100개, scheme과 www와 port 구분), 소유 확인 두 방법과 실패 조건, 1년 주기 연장, 이용약관, 수집 설정과 문의 경로
- [x] [[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]] — URL 알림 경로 다섯 가지 비교, 수집 요청의 동작과 처리 결과, RSS와 사이트맵 제출 검증 조건(10MB, 50,000개), sitemaps.org와 Google 대조
- [x] [[Naver-IndexNow|네이버 IndexNow 연동]] — 프로토콜 공통 규칙과 네이버 조건의 차이, key 파일, GET과 POST 요청, 응답 코드, 재제출 간격
- [x] [[Naver-Crawl-Request-API|네이버 수집요청 API]] — 신디케이션 후속 제휴 API의 제휴 기준, 호출 조건(소유 확인, TLS 1.2), submit과 verify, 응답 코드, 제휴 API 현황 리포트

## 리포트, 진단과 검색 결과 표시

- [x] [[Naver-Search-Reports|네이버 웹마스터도구 리포트 읽기]] — 리포트별 갱신 주기와 기간, 콘텐츠 노출 및 클릭, 사이트 진단, 수집 현황 오류, 사이트 상태
- [x] [[Naver-Site-Quality-Checks|네이버 사이트 간단 체크, URL 검사와 사이트 최적화]] — 등록 전 간단 체크, URL 검사의 색인과 Meta와 SEO, 사이트 최적화 등급의 네 영역, 콘텐츠 확산, 활용 가이드 PDF
- [x] [[Naver-Search-Display-and-Removal|네이버 웹 검색 미노출, 표시 정보와 검색 제외]] — site: 확인과 미노출 원인, 제목과 설명과 URL과 이미지가 정해지는 방식, 검색 제외 방침과 절차, 서브링크 제어

## 관련 문서

- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]]
- [[AI-Search-Visibility|AI 검색 가시성 측정]]
- [[마케팅(Marketing)|마케팅]]
