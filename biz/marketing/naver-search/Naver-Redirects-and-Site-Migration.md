---
tags: [business, marketing, seo, naver, redirect, site-migration]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Redirects and Site Migration", "네이버 리다이렉트", "네이버 사이트 이전", "네이버 선호 URL", "웹 사이트 종료"]
---

# 네이버 검색의 대표 URL, 리다이렉트와 사이트 이전

같은 콘텐츠를 여러 주소로 제공하면 네이버 검색로봇은 중복으로 판정한다. 주소를 하나로 모으는 수단은 서버의 HTTP 리다이렉트가 먼저이고, 리다이렉트가 어려울 때 선호 URL(canonical)을 쓴다. 주소를 바꾸거나 사이트를 옮기면 검색 정보가 새 주소로 넘어가는 데 시간이 걸리므로 옛 주소를 바로 끊지 않는다.

## 같은 콘텐츠는 한 주소로 모은다

- 같은 내용을 여러 호스트 이름이나 URL로 만들지 않는다. 호스트를 늘려도 노출 가능성은 높아지지 않고 같은 내용은 중복 판정을 받는다. 웹 캐시에 같은 내용이 중복돼 불필요한 트래픽이 생기고 수집도 방해한다. 노출을 늘리려고 같은 콘텐츠로 여러 사이트를 열면 불이익을 받을 수 있다.
- 구 서비스 유지나 호환성 때문에 여러 주소를 꼭 써야 하면 대표 주소로 301 리다이렉트한다. 대표 주소는 사람들에게 알리려는 주소이며 호스팅 업체나 플랫폼이 바뀌어도 바뀌지 않는 고유 주소다. www가 있는 주소와 없는 주소도 선호하는 한쪽으로 보낸다. 예를 들어 `mysite.com`, `blog.mysite.com`, `mysite.blog24.com`이 같은 내용을 보여 주면 모두 대표 주소 `www.mysite.com`으로 301 리다이렉트한다.
- 리다이렉트는 `document.location = 새 URL;` 같은 자바스크립트가 아니라 HTTP 리다이렉트로 한다.
- 301이 어려우면 `<head>`의 `<link rel="canonical">`로 대표 주소를 지정하고 상대 경로가 아닌 절대 경로를 쓴다. 지정하면 검색 결과에 중복 없이 대표 URL로 노출될 가능성이 커진다.

```html
<!-- 아래 세 URL이 같은 페이지를 보여 줄 때 대표 URL을 지정한다 -->
<!-- http://www.mysite.com/article/article1.html -->
<!-- http://www.mysite.com/article/article1.html?type=1&code=a -->
<!-- http://www.mysite.com/article/article1.html?type=2&code=b -->
<head>
<link rel="canonical" href="http://www.mysite.com/article/article1.html">
</head>
```

사이트 메인 페이지는 link 태그보다 HTTP 리다이렉트로 통합해 방문자가 혼동하지 않게 한다. www와 마지막 슬래시를 다루는 공통 기준은 [[SEO-Google-Naver-Operations#www, 기본 주소와 마지막 슬래시|Google과 네이버 SEO 운영]]에 있다.

### 모바일 사이트

네이버는 기기 화면에 맞춰 가로폭을 조절하는 반응형 웹을 권장한다. 데스크톱과 모바일이 같은 URL을 쓰고 사용자가 확대나 축소 없이 콘텐츠를 본다.

```html
<meta name="viewport" content="width=device-width">
```

데스크톱 사이트(www)와 별도 모바일 사이트(m.)가 같은 콘텐츠를 제공하면 다음을 지킨다.

- 모바일 페이지마다 1:1로 대응하는 데스크톱 URL을 canonical로 지정해 중복 처리를 막는다. `http://m.mysite.com/`은 `http://www.mysite.com/`을, `http://m.mysite.com/article/article1.html`은 `http://www.mysite.com/article/article1.html`을 가리킨다.
- 두 사이트를 모두 웹마스터도구에 등록해 모바일 사이트의 존재를 알린다.
- 브라우저 User-Agent로 환경을 구분해 모바일 기기가 데스크톱 주소로 오면 모바일 주소로, 데스크톱이 모바일 주소로 오면 데스크톱 주소로 보낸다.
- 이 전환도 HTTP 리다이렉트로 한다. 네이버 검색로봇은 HTTP 리다이렉트는 감지하지만 자바스크립트 리다이렉트는 감지하지 못하는 경우가 있다. 기술적으로 자바스크립트를 써야 하면 HTML 본문을 비워 둔다. 다만 HTML 마크업 없이 순수 자바스크립트로만 이동하는 페이지는 내용이 없는 문서로 처리돼 색인에서 빠질 수 있다([[Naver-HTTP-Status-and-Error-Pages#색인에서 빠지는 불용문서|불용문서]]).

## 리다이렉트 방식 고르기

| 상황 | 방식 | 이유 |
|---|---|---|
| 사이트나 페이지의 URL을 영구히 바꿈 | 301 | 옛 URL을 함께 알려야 기존 검색 정보와 이용자 선호도 정보를 이어 쓴다. 없으면 새 정보로 오판하고 중복 처리에서 기존 정보를 쓰지 못할 수 있다 |
| 일시적 장애나 잠시 다른 페이지로 바꿈 | 302 | 응답을 못 받거나 바뀐 내용을 보면 삭제나 변경으로 오판해 기존 정보를 지울 수 있다 |
| 이동을 방문자에게 알리고 싶음 | meta refresh | 네이버 검색로봇은 인식한다. 그래도 HTTP 리다이렉트를 우선한다 |
| 자바스크립트로 이동 | 쓰지 않는다 | 이동 대상을 파악하기 어렵고, 이동을 숨기는 형태는 스팸 문서에 많아 좋은 페이지도 중요도를 낮게 평가받을 수 있다 |

```html
<!-- meta refresh: 10초 뒤 이동 -->
<meta http-equiv="refresh" content="10;url=http://new.site.com">
```

```javascript
// 피할 예: 타이머와 location.href로 이동
var timerId = setTimeout("move()", 500);
function move() {
  location.href = "http://new.site.com/";
  timerId = 0;
}
```

HTML 4.01 명세도 meta refresh로 사용자를 다른 페이지로 보내면 일부 사용자가 그 페이지에 접근할 수 없으므로 서버 측 리다이렉트를 쓰라고 적는다. meta refresh는 수집에서 인식되지만, 메인 페이지가 자바스크립트나 meta refresh로 이동하면 웹마스터도구 소유 확인이 지원되지 않는다. 307과 308을 포함한 상태 코드의 의미와 메서드 처리 차이는 [[HTTP-Status-Code#3xx와 Redirect|HTTP 상태 코드]]에 있다.

### 연속 리다이렉트와 최종 URL

- 연속 리다이렉트는 최소화하고 5회를 넘기지 않는다. 검색로봇에 설정된 횟수를 넘거나 자기 자신으로 끝없이 돌아오면 수집하지 않는다. 브라우저에서 눈으로 확인하기 어려우므로 개발자 도구로 본다.
- 이동 과정의 모든 주소와 최종 랜딩 URL이 수집 가능한 정상 페이지여야 한다. 처음과 끝이 수집 가능해도 중간 URL이 robots.txt 설정 착오로 막히면 수집되지 않을 수 있다. 최종 URL이 없는 페이지이거나 로봇 접근을 막은 경우도 있으므로 개편 전후 URL의 연결을 확인한다.
- 검색로봇은 문서를 하나씩 수집한 뒤 별도 과정에서 모은 정보를 종합해 리다이렉트와 사이트 구조를 갱신한다. 반영에 시간이 걸리므로 개편 뒤에도 한동안 기존에 노출되던 URL의 리다이렉트를 유지해 검색 갱신과 관계없이 서비스되게 한다.

명령줄에서는 `curl -sIL <옛 URL>`로 거쳐 간 응답 코드와 `Location`을 모두 볼 수 있다([[HTTP-Status-Code#상태 코드와 헤더 확인|상태 코드와 헤더 확인]], 운영 제안).

### Apache 예시를 옮길 때

네이버 안내의 Apache 예시는 2026-11-29 Apache 2.4 공식 문서와 대조하면 그대로 쓰기 어렵다.

- `Redirect`는 URL-path로 시작하는 모든 요청을 보내면서 일치한 부분 뒤의 경로를 대상 URL 뒤에 붙인다. 그래서 `Redirect 301 / http://new.site.com`은 옛 호스트 전체를 새 호스트의 첫 페이지로 보내는 것이 아니라 경로를 보존하고, 대상 끝에 `/`가 없어 `/foo`가 `http://new.site.comfoo`처럼 이어진다. 경로 보존 자체는 사이트 이전의 1:1 대응에 맞는다.
- URL-path를 생략한 `Redirect permanent http://new.site.com`은 Apache 문서상 `<Location>` 안에서 쓰는 표현식 문법(2.4.19 이상)이다.
- `Redirect / /under_const.html`은 상태를 생략해 302로 응답하지만, 대상 경로도 `/`로 시작해 다시 일치하므로 이동이 반복된다.
- `RewriteCond %{HTTP_HOST} example.com`은 앵커가 없어 `www.example.com`에도 맞고, `RewriteRule ^([^/]*})$`에는 불필요한 `}`가 있어 일반 경로와 맞지 않는다.

Apache 문서가 대표 호스트를 강제하는 가장 좋은 방법으로 드는 것은 대표가 아닌 호스트의 가상 호스트에 `Redirect`를 두는 방식이다. 영구 이동이면 `permanent`(301)를 붙인다.

```apache
<VirtualHost *:80>
  ServerName example.com
  Redirect permanent "/" "http://www.example.com/"
</VirtualHost>
```

## 사이트 이전 절차

도메인이나 호스트 이름을 바꾸면 대표 주소가 바뀌어 한동안 검색 결과가 변한다. A 사이트가 받은 품질 지수가 B로 전파되는 데 시간이 걸리고, 그동안 검색로봇이 바뀐 URL을 모두 인식하고 품질을 평가한다. 대표 주소를 자주 바꾸면 품질 평가 지수에 영향이 있으므로 브랜드 변경처럼 꼭 필요할 때만 옮긴다. URL 수에 따라 한 번에 옮길지 카테고리별로 옮길지 정하며 중소 규모 사이트는 모든 URL을 동시에 옮기는 것을 권장한다.

1. 구 사이트의 콘텐츠를 신규 사이트로 옮긴다. 콘텐츠에 포함된 이미지와 파일도 옮겨졌는지 확인한다.
2. 신규 사이트에 도메인을 할당한다. 검색로봇이 바뀐 도메인을 인식하는 데 최소 2~3일이 걸릴 수 있다. 도메인 업체의 DNS 설정을 확인하고, 웹마스터도구 사이트 간단 체크에 새 주소를 넣어 HTTP 접속이 정상인지 본다.
3. 신규 사이트의 robots.txt를 모두 허용하고 구 사이트 URL을 신규 사이트로 301 리다이렉트한다. 리다이렉트는 URL 기준 1:1로 대응시킨다. 신규 사이트의 모든 페이지에 선호 URL을 지정해 검색 노출 URL이 구 도메인으로 잡히는 것을 막는다.
4. 웹마스터도구에 신규 사이트를 등록하고 사이트맵을 제출한다. 소유 확인 뒤 수집과 색인 현황을 확인한다. 주요 콘텐츠를 수집하는 데 시간이 필요하며 품질 평가는 시간이 지나면 구 사이트 수준까지 올라갈 수 있다.
5. 구 사이트를 종료한다. 검색 결과에 구 사이트 콘텐츠가 남아 있으면 웹 페이지 수집 요청으로 신규 URL을 알린다. 구 사이트로 들어오는 사용자가 없으면 서버를 내리고 웹마스터도구에서 구 사이트를 삭제한다.

절차에 쓰는 도구는 [[Naver-Site-Quality-Checks#사이트 간단 체크|사이트 간단 체크]]와 [[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]]에 있다.

이전이 끝날 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버 네트워크를 먼저 멈추거나 막지 않는다. robots.txt는 로봇의 추가 접근을 막는 설정일 뿐 문서가 바뀌었거나 사라졌다는 뜻이 아니어서, 이동을 확인하러 오는 접근까지 막는다. 네트워크를 끊으면 로봇은 서버가 계속 운영 중인지 일시 오류인지 알 수 없다. 주요 페이지가 모두 바뀌었거나 노출되지 않는 것을 확인한 다음에 robots.txt 등을 설정한다.

## 사이트 운영을 그만둘 때

- 운영만 멈춘다면 관리자를 뺀 모든 사용자의 쓰기 권한을 회수한다. 관리를 포기한 게시판은 스팸으로 가득 차기 쉽다.
- 서비스를 끝낸다면 최소 1개월 이상 종료 공지를 낸다. 방문했던 사용자는 사이트 이름과 브랜드를 기억한다.
- 도메인이 만료되면 연결이 끊기는 대신 도메인 판매업자에게 넘어가, 기존 방문자를 성인, 불법, P2P, 쇼핑몰 같은 불쾌감을 주는 저품질 페이지로 보낼 수 있다. 만료 도메인이 불법, 음란, 도박, 스팸 사이트로 직접 바뀌기도 한다. 만료 도메인의 기존 신뢰도를 이용하는 행위는 네이버 스팸 유형이다([[Naver-Web-Spam-Policy#검색 신호를 인위적으로 만든다|만료 도메인 악용]]).

## 출처

- [네이버 서치어드바이저, 웹 페이지의 이동](https://searchadvisor.naver.com/guide/seo-basic-redirect) — 2026-11-29 확인, 자바스크립트와 meta refresh, 301, 302, 연속 리다이렉트, 최종 URL, 반영 시간 절(트래픽 제한 절은 로봇 접근 문서)
- [네이버 서치어드바이저, 웹 사이트 이전](https://searchadvisor.naver.com/guide/seo-basic-migration) — 2026-11-29 확인, 고려 사항, 5단계 절차, 주의 사항 전체
- [네이버 서치어드바이저, 웹 사이트 운영을 그만둘 때](https://searchadvisor.naver.com/guide/seo-basic-close) — 2026-11-29 확인, 전체
- [네이버 서치어드바이저, 웹 사이트를 만들 때](https://searchadvisor.naver.com/guide/seo-basic-create) — 2026-11-29 확인, 단일 호스트와 대표 주소, 모바일 사이트 절
- [네이버 서치어드바이저, 선호 URL 및 로봇 메타 태그](https://searchadvisor.naver.com/guide/markup-structure) — 2026-11-29 확인, 선호 URL 절
- [네이버 서치어드바이저, 모바일 사용성](https://searchadvisor.naver.com/guide/markup-mobile) — 2026-11-29 확인, 반응형 웹, 별도 모바일 URL, 환경별 리다이렉트 전체
- [네이버 서치어드바이저, 검색엔진 최적화의 목적](https://searchadvisor.naver.com/guide/seo-basic-intro) — 2026-11-29 확인, 2항 소유 확인과 리다이렉트, 4항 중복 콘텐츠
- [W3C, HTML 4.01 Specification, Global structure of an HTML document](https://www.w3.org/TR/html401/struct/global.html) — 2026-11-29 meta refresh 대신 서버 측 리다이렉트를 쓰라는 주석 확인
- [Apache HTTP Server 2.4, mod_alias](https://httpd.apache.org/docs/2.4/mod/mod_alias.html) — 2026-11-29 Redirect의 경로 덧붙임, 기본 302, URL-path 생략 조건 확인
- [Apache HTTP Server 2.4, Redirecting and Remapping with mod_rewrite](https://httpd.apache.org/docs/2.4/rewrite/remapping.html) — 2026-11-29 대표 호스트 강제 방법 확인

## 관련 문서

- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — www와 슬래시, 리디렉션 적용 확인
- [[HTTP-Status-Code|HTTP 상태 코드]] — 301, 302, 303, 307, 308의 의미와 메서드 처리
- [[Third-Party-Script-Compromise#공급자를 침해하지 않아도 되는 경로: 만료, 주소 변경, 오타|서드파티 스크립트 침해]] — 만료 도메인이 남의 손에 넘어갈 때의 위험
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — robots.txt 리다이렉트 해석과 트래픽 제한
- [[Naver-HTTP-Status-and-Error-Pages|네이버 검색과 HTTP 응답 코드, 오류 페이지]] — 점검과 운영 종료의 응답 코드
- [[Naver-URL-Links-and-JavaScript|네이버 검색로봇이 읽는 URL, 링크와 자바스크립트]] — 퍼머링크와 호스트 이름 표준
- [[Naver-Web-Search-Basics|네이버 웹 검색의 동작과 사이트 점검 순서]] — 등록과 소유 확인
