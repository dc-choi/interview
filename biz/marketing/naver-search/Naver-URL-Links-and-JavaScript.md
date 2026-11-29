---
tags: [business, marketing, seo, naver, url, javascript, spa]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver URL Links and JavaScript", "네이버 검색 친화적인 URL", "네이버 자바스크립트 검색 최적화", "네이버 SPA 수집", "네이버 링크 수집"]
---

# 네이버 검색로봇이 읽는 URL, 링크와 자바스크립트

네이버 검색로봇은 페이지 안의 링크에서 다음에 수집할 URL 후보를 얻고, 페이지를 브라우저처럼 렌더링해 내용을 해석한다. 그래서 URL은 콘텐츠마다 독립적이고 읽기 쉬워야 하며, 링크는 표준 `<a href>`로, 주요 내용은 HTML로 제공해야 한다. 검색 친화적인 URL은 사이트를 처음 만들 때 정한다.

## URL 구조

`https://search.naver.com/search.naver?query=naver&page=2&where=web#section`을 나눈 구성 요소다. 일반 정의는 [[URI-URL-URN|URI, URL, URN]]에 있다.

| 요소 | 예 | 권장 |
|---|---|---|
| 프로토콜 | `https` | 보안이 강화된 https를 쓴다 |
| 호스트 | `search.naver.com` | 사이트 성격에 맞고 읽기 쉬운 단어를 고른다 |
| 도메인 | `naver.com` | 콘텐츠 성격과 맞는 이름의 독립 도메인을 소유한다 |
| 경로와 파일명 | `/search.naver` | 서버에 따라 대소문자를 구분하므로 보통 소문자로 쓴다 |
| 매개변수 | `query=naver&page=2` | 키와 값은 `=`로, 매개변수끼리는 `&`로 잇는다. 최소화한다 |
| 부분 식별자 | `#section` | 같은 페이지 안의 위치를 가리킨다. 검색엔진은 해석하지 않는다 |

콘텐츠 분류에 맞춰 이해하기 쉬운 구조를 만든다. 아래에서 (O) 쪽이 사용자와 검색로봇 모두 해석하기 쉽다.

```text
https://www.mysite.com/1001125/1079/action.do?tab=guide&method=selectPage&menu_id=EMWPCnslWebInqL   (X)
https://www.mysite.com/guide/creator                                                               (O)
https://www.mysite.com/guide.php?page=seo-basic-intro&sort=default                                (X)
https://www.mysite.com/guide/seo-basic-intro                                                       (O)
```

- 사용자에게 친숙한 최상위 도메인(`.com`, `.net`, `.co.kr`, `.kr`, `.io` 등)을 쓴다.
- 웹 호스팅이 기본으로 주는 `mysite.web-hosting.com`보다 사이트 성격에 맞는 고유 도메인 `www.mysite.com`을 쓴다.

### 부분 식별자와 해시뱅

네이버 검색로봇은 수집 대상 URL을 해석할 때 부분 식별자(fragment)를 지운다. `https://www.mysite.com/page#subsection-1`과 `#subsection-2`는 모두 `https://www.mysite.com/page`로 수집된다. 해시뱅(`#!`)도 해석하지 않아 `https://www.mysite.com/path/to/#!/some-ajax-state`는 `https://www.mysite.com/path/to/`까지만 인식한다. 성격이 다른 콘텐츠는 `/?tab=guide#start`와 `/?tab=guide#diagnose` 대신 `/start`, `/diagnose`처럼 독립 URL로 만든다.

SPA가 `#`이나 `#!` 경로로 화면을 나누고 각 URL이 독립된 콘텐츠라면 퍼머링크로 바꾼다.

```text
https://www.mysite.com/#home              ->  https://www.mysite.com/home
https://www.mysite.com/#product           ->  https://www.mysite.com/product
https://www.mysite.com/path/to/#!/faq-1   ->  https://www.mysite.com/path/to/faq-1
```

### 호스트 이름 표준

호스트와 도메인 이름에는 알파벳, 숫자, 하이픈(-)만 쓴다. 하이픈은 맨 앞이나 뒤에 올 수 없고, 한글 도메인 같은 국제화 도메인에서도 밑줄(_)은 쓸 수 없다. 표준이 아닌 이름은 규정을 느슨하게 적용한 브라우저에서는 동작해도 다른 곳에서 오동작하고 SNS에서 링크가 잘못 활성화될 수 있다. `fancy-art.site.com`은 되지만 `fancy-.site.com`, `fancy_.site.com`, `fancy_art.site.com`은 안 된다.

표준과 대조하면, RFC 952는 이름의 첫 글자를 알파벳으로, 마지막 글자를 하이픈이나 마침표가 아닌 것으로 정했고 RFC 1123이 첫 글자에 숫자도 허용했다. RFC 5890은 호스트 이름에 쓰는 LDH 레이블을 ASCII 알파벳, 숫자, 하이픈으로 이루어지고 하이픈으로 시작하거나 끝나지 않는 63옥텟 이하의 문자열로 정의한다. SRV 레코드처럼 밑줄로 시작하는 DNS 레이블은 따로 있지만 호스트 이름이 아니며 IDNA 부호화와도 맞지 않는다.

## 링크

검색로봇은 `<a>` 요소의 `href`로 사이트 안의 다른 페이지를 발견하고 수집을 넓혀 간다. 링크를 자바스크립트로만 처리하면 URL을 정확히 알 수 없어 그 뒤의 좋은 정보를 찾아가지 못하고 사이트 수집량이 줄 수 있다.

```html
<!-- 좋은 예: 어떤 URL인지 정확히 알 수 있다 -->
<a href="https://www.your-site.com/news/1">클릭</a>

<!-- 나쁜 예: href에 자바스크립트 호출을 넣었다 -->
<a href="createLink(1, news)">클릭</a>

<!-- 나쁜 예: 링크가 자바스크립트 함수로만 표현됐다 -->
<span onClick="javascript:goto(A)">Link</span>
```

- 세션이나 쿠키에 따라 링크 URL이 바뀌거나, 페이지에 직접 들어올 때와 다른 페이지를 거쳐 들어올 때 링크 URL이 달라지면 해석하기 어렵다. 링크는 정적으로 마크업한다.
- HTTPS 사이트에서 같은 호스트지만 프로토콜이 다른 링크를 넣지 않는다(반대도 같다). `http://www.your-site.com/resource/1`은 `https://www.your-site.com/resource/1`로 바꾼다.
- 페이지에 `nofollow` 로봇 메타 태그가 있으면 그 페이지 안의 링크를 수집하지 않는다.
- 제출한 사이트맵과 RSS 안의 링크가 상대 경로이거나 링크의 호스트가 등록한 사이트와 다르면 수집하지 않는다([[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]]).
- 사이트 메인 페이지나 중요한 콘텐츠를 HTML `frame`으로 감싸지 않고 일반 HTML 태그로 제공한다.

## 자바스크립트와 SPA

네이버 웹 검색은 Angular, React, Vue.js 같은 프레임워크로 만든 SPA의 수집과 색인을 지원한다. 다만 SPA는 자바스크립트가 페이지 구조를 주도해서, 그 영향을 측정하고 해석하는 데 전통적인 HTML보다 몇 배 이상의 리소스가 든다. 그래서 네이버는 SPA라도 HTML의 주요 영역은 서버 렌더링(SSR)으로 만들 것을 권장한다. 페이지의 모든 콘텐츠를 자바스크립트로 불러오는 구조는 콘텐츠가 검색에 반영되지 않을 때 먼저 확인할 원인이다.

### 렌더링 처리 순서

1. 자바스크립트로 HTML을 동적으로 만드는 페이지를 발견하면 그 페이지의 자바스크립트 리소스가 수집돼 있는지 확인한다.
2. 수집돼 있지 않으면 정적 HTML을 먼저 수집, 분석해 색인한다.
3. HTML이 참조하는 자바스크립트는 별도 수집을 거쳐 렌더링 서버에 일정 기간 저장된다.
4. 페이지를 다시 방문할 때 확보한 자바스크립트가 있으면 함께 렌더링해 내용을 더 정확히 분석한다.
5. 렌더링 결과에서 주요 콘텐츠가 바뀌었는지 보고 색인 갱신 여부를 정한다.

이 순서라면 첫 색인은 정적 HTML 기준일 수 있고, 자바스크립트로만 생기는 내용은 재방문 뒤에야 반영되거나 반영되지 않을 수 있다(순서에서 끌어낸 해석이다).

렌더링 엔진은 네이버 검색 공식 블로그의 2022-12-08 Aurora 공지가 설명한다. Internet Explorer부터 써 온 브라우저 기술을 Chromium으로 옮겼고, Chrome DevTools Protocol(CDP)로 브라우저를 직접 제어하는 구조로 바꿔 최신 브라우저로 쉽게 교체할 수 있게 했으며, 2022년 초부터 모든 웹문서를 이 렌더링 시스템으로 렌더링한다고 했다. 같은 공지는 CSS에 접근하지 못한 페이지의 렌더링 결과가 깨지는 예를 들며 웹문서를 구성하는 외부 리소스도 로봇이 받을 수 있게 하라고 했다. 발표 시점의 설명이며 지금 쓰는 브라우저 버전은 공개되지 않았다.

자바스크립트 URL에 timestamp나 hash 값을 넣어 리소스를 강제로 갱신하는 방식은 수집 과정에서 콘텐츠 해석에 문제를 일으킬 수 있어 네이버가 권장하지 않는다. 빌드 도구가 배포마다 파일 이름에 해시를 붙이는 방식과 부딪칠 수 있으므로, 검색에 필요한 주요 내용은 SSR로 정적 HTML에 담아 렌더링 서버가 가진 자바스크립트와 무관하게 해석되게 하는 편이 안전하다(운영 제안).

자바스크립트와 CSS의 robots.txt 허용과 리소스를 가져올 때의 User-Agent는 [[Naver-Robots-and-Crawler-Access#페이지가 쓰는 리소스와 파비콘|네이버 검색로봇 접근]]에서, HTML 없이 자바스크립트만으로 이동하는 페이지가 색인에서 빠지는 문제는 [[Naver-HTTP-Status-and-Error-Pages#색인에서 빠지는 불용문서|불용문서]]에서 다룬다.

### SPA라서 검색에 안 나오는가

네이버 검색로봇은 수많은 페이지를 효율적으로 수집하려고 페이지별 수집 우선순위를 정한다. 할당되는 수집 리소스가 제한적이라 알고리즘상 중요하다고 본 URL부터 수집한다. 색인 규모에도 물리적 한계가 있어 수집된 문서도 색인과 노출이 보장되지 않는다. 그러므로 SPA 기반이라는 이유만으로 노출되지 않는다고 판단하지 않는다.

## 출처

- [네이버 서치어드바이저, 검색 친화적인 URL 구축하기](https://searchadvisor.naver.com/guide/seo-advanced-url) — 2026-11-29 확인, URL 구조, 검색 친화적인 URL, 검색 친화적인 링크 전체
- [네이버 서치어드바이저, 자바스크립트 검색 최적화](https://searchadvisor.naver.com/guide/seo-advanced-javascript) — 2026-11-29 확인(2025-02-10 수정본), SSR 권장, 부분 식별자와 퍼머링크, 렌더링 순서, 수집 우선순위 FAQ(자바스크립트와 CSS 수집 허용은 로봇 접근 문서)
- [네이버 서치어드바이저, 리소스와 링크 관리](https://searchadvisor.naver.com/guide/resource-and-link) — 2026-11-29 확인, href의 자바스크립트 호출, 프로토콜이 다른 내부 링크 절
- [네이버 서치어드바이저, 웹 사이트를 만들 때](https://searchadvisor.naver.com/guide/seo-basic-create) — 2026-11-29 확인, 호스트 명 표준 절과 그림
- [네이버 서치어드바이저, 검색엔진 최적화의 목적](https://searchadvisor.naver.com/guide/seo-basic-intro) — 2026-11-29 확인, 8~10항의 frame, 자바스크립트 콘텐츠, 사이트맵과 RSS 링크, nofollow와 자바스크립트 링크
- [Aurora 프로젝트, 웹문서를 정확히 해석하고 이해하기 위한 노력, 렌더링 시스템 소개 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/222949710360) — 2022-12-08 공지, Chromium과 CDP 기반 렌더링, 외부 리소스 접근
- [RFC 952, DoD Internet Host Table Specification](https://www.rfc-editor.org/rfc/rfc952.html) — 2026-11-29 호스트 이름의 문자와 첫, 마지막 글자 규칙 확인
- [RFC 1123, Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1123.html) — 2026-11-29 첫 글자 숫자 허용 확인
- [RFC 5890, IDNA: Definitions and Document Framework](https://www.rfc-editor.org/rfc/rfc5890.html) — 2026-11-29 LDH 레이블 정의와 밑줄 레이블 확인
- [RFC 5891, IDNA: Protocol](https://www.rfc-editor.org/rfc/rfc5891.html) — 2026-11-29 밑줄 레이블과 IDNA 부호화의 비호환 확인

## 관련 문서

- [[URI-URL-URN|URI, URL, URN]] — URI 구성 요소와 percent-encoding
- [[NextJS-SPA-to-App-Migration|CRA와 Vite SPA를 Next로 옮기는 단계]] — SPA에 서버 렌더링을 들이는 단계
- [[Pagination-Patterns|페이지네이션 UX 패턴]] — 목록 페이지의 URL 구조와 SEO
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — 리소스 수집 허용과 nofollow
- [[Naver-HTTP-Status-and-Error-Pages|네이버 검색과 HTTP 응답 코드, 오류 페이지]] — 불용문서와 소프트 404
- [[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL, 리다이렉트와 사이트 이전]] — 대표 URL과 자바스크립트 리다이렉트
- [[Naver-Web-Search-Basics|네이버 웹 검색의 동작과 사이트 점검 순서]] — 반영 문서 수가 적을 때 점검
