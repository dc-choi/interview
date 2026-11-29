---
tags: [business, marketing, seo, naver, crawling, robots-txt]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Robots and Crawler Access", "네이버 검색로봇 접근", "네이버 robots.txt", "Yeti 확인 방법", "네이버 로봇 메타 태그"]
---

# 네이버 검색로봇 접근: robots.txt, 로봇 메타 태그와 로봇 식별

네이버 웹 검색의 수집 로봇은 Yeti다. 접근은 세 겹으로 제어된다. robots.txt는 경로별 수집 허용을, 로봇 메타 태그는 페이지별 색인과 링크 수집을, 웹 서버와 방화벽은 네트워크 접근을 정한다. 원칙적으로 robots.txt와 로봇 메타 태그가 모두 허용이어야 검색에 노출되고 어느 하나라도 막으면 노출되지 않는다(noindex의 예외는 아래 로봇 메타 태그 절). 다만 robots.txt는 로봇의 추가 접근을 막을 뿐 문서가 사라졌다는 뜻이 아니어서, 이미 색인된 문서는 robots.txt 차단만으로 바로 빠지지 않을 수 있다. 검색에서 빼려면 noindex나 삭제(403, 404 응답)를 먼저 하고, 검색에서 사라진 것을 확인한 뒤 robots.txt를 설정한다([[Naver-Search-Display-and-Removal#내 사이트를 검색에서 빼는 방법|검색에서 빼는 방법]]). 방화벽이 Yeti를 막으면 앞의 두 설정과 관계없이 수집되지 않는다.

## 네이버가 운영하는 로봇

| 이름 | 용도 | robots.txt와의 관계 |
|---|---|---|
| Yeti | 일반 웹 검색을 위한 문서 수집 | 규칙을 따른다 |
| Ads-Naver | 광고 연결 페이지의 품질 측정과 검색어 매칭 | 네이버 광고에 연결 URL로 등록하면 수집을 허용한 것으로 보고 규칙을 참조하지 않는다. `User-agent: *`에 `Disallow: /`여도 공개 콘텐츠를 수집한다 |
| Blueno | 블로그, 카페, 스마트에디터에 링크를 넣을 때 보일 요약 수집 | 사용자 요청으로 동작해 검색로봇과 다르게 동작할 수 있다. Open Graph와 Twitter Cards를 먼저 읽고 없으면 본문을 요약하며, 추출한 요약을 일정 기간 캐시한다 |

수집 조건을 따로 협약했거나 광고, 미리보기처럼 특수한 용도의 로봇은 robots.txt를 참조하지 않거나 완벽하게 따르지 않을 수 있다. 개인정보처럼 노출되면 안 되는 콘텐츠는 로그인 같은 다른 방법으로 보호한다. RFC 9309도 robots.txt 규칙은 접근 인가가 아니며 파일에 적은 경로는 오히려 공개된다고 적는다.

검색 고객센터 안내 두 가지가 이를 보탠다(2026-11-29 확인). 웹문서 요약정보 수집 안내는 User-Agent마다 다른 구조화 정보(Open Graph, Twitter Cards)를 주도록 설정한 사이트라면 Blueno의 User-Agent에도 그 정보를 주도록 설정해 달라고 한다. 웹문서 수집 및 삭제 정책 안내는 공개된 문서라도 모든 수단의 공개, 복제, 이용을 허가한 것은 아니라고 밝힌다. 같은 안내는 robots.txt를 문서를 검색에서 제외하거나 허용하도록 선언하는 표준 규약으로 소개하고, robots.txt 등을 설치한 경우는 사람이 의도를 갖고 하는 수집과 복제뿐 아니라 로봇의 검색을 포함한 어떤 자동 수집도 허락하지 않는다는 명백한 의사 표시로 본다고 적는다. 앞 문장과 함께 읽으면 제외를 선언한 범위에 대한 설명이고, 허용 규칙을 둔 경우까지 전면 불허로 본다는 뜻은 아니다(해석).

```text
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko; compatible; Yeti/1.1; +https://naver.me/spd) Chrome/W.X.Y.Z Safari/537.36
Mozilla/5.0 (compatible; Yeti/1.1; +https://naver.me/spd)
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko; compatible; Ads-Naver/1.1; +https://naver.me/adsn) Chrome/W.X.Y.Z Safari/537.36
facebookexternalhit/1.1 (compatible; Blueno/1.0; +http://naver.me/scrap)
```

세부 버전과 Chrome 버전(W.X.Y.Z)은 예고 없이 바뀐다. Ads-Naver 안내는 방화벽과 보안 솔루션의 허용 규칙을 전체 문자열이나 특정 버전이 아니라 `Ads-Naver` 문자열의 포함 여부로 걸라고 명시한다. Yeti 안내는 세부 버전이 예고 없이 바뀐다고만 적으므로, 같은 이유로 `Yeti` 포함 여부로 거는 편이 안전하다(운영 제안). Yeti는 자바스크립트 같은 보조 리소스를 가져올 때 일반 브라우저 User-Agent에 Yeti 문자열을 더하기도 한다. Yeti User-Agent의 `naver.me/spd`는 네이버 고객센터의 웹문서 수집 및 삭제 정책 안내로 이어진다.

## 요청이 네이버에서 왔는지 확인하기

User-Agent는 위조할 수 있으므로 확실히 확인하려면 IP를 본다.

1. 웹 서버 로그나 방화벽 기록의 접근 IP를 역 DNS 조회해 도메인이 `.naver.com`으로 끝나는지 본다. Blueno는 `naver.com` 또는 `line-apps.com`으로 끝난다.
2. 그 도메인을 다시 DNS 조회해 원래 IP가 나오는지 본다.

```text
$ host 125.209.235.169
169.235.209.125.in-addr.arpa domain name pointer crawl.125-209-235-169.web.naver.com.
$ host crawl.125-209-235-169.web.naver.com
crawl.125-209-235-169.web.naver.com has address 125.209.235.169
```

Windows에서는 `nslookup <IP>`와 `nslookup <도메인>`으로 같은 순서를 밟는다. 위 예시는 2026-11-29에도 같은 결과로 조회됐다.

자동화하려면 공식 IP 범위 목록 `https://searchadvisor.naver.com/doc/naverbot.json`과 대조한다. `creationTime`과 CIDR 형식의 `prefixes[].ipv4Prefix` 배열로 된 JSON이며, 2026-11-29에 받은 파일은 2024-07-12 생성본으로 IPv4 대역 36개만 담고 있었다. 목록은 예고 없이 바뀌므로 대역을 설정에 복사해 두지 않고 주기적으로 다시 받는다.

IndexNow 참여 엔진 목록이 가리키는 네이버 `meta.json`에는 `IPs`와 `notifierIPs` 값으로 `211.249.40.0/27`이 적혀 있다([[Naver-IndexNow#key 만들기와 올려두기|네이버 IndexNow]]). 이 범위는 2026-11-29에 받은 naverbot.json의 36개 대역에 없고, 네이버는 이 값의 용도를 설명하지 않는다. 용도가 확인되지 않았으므로 Yeti를 확인하는 허용 목록에는 넣지 않는다(운영 제안).

## 막지 않을 때와 잠시 줄일 때

- 사이트가 검색에 나오지 않거나 정보가 갱신되지 않으면 방화벽이 User-Agent나 IP로 로봇을 막는지 먼저 확인한다.
- 부득이하게 로봇을 막아야 해도 IP 기반으로 막지 않는다. 검색로봇의 IP 대역은 언제든 바뀐다. 접근 제어는 표준 방식인 robots.txt로 한다.
- 성능이나 내부 정책 때문에 잠시 수집을 줄여야 하면 웹마스터도구 수집 설정의 트래픽 제한량을 최소로 둔다([[Naver-Webmaster-Tool-Setup#수집 설정과 문의 경로|수집 설정]]). robots.txt로 막으면 그동안 사이트 문서가 네이버 검색에서 제외될 수 있다.

## robots.txt의 위치와 응답

robots.txt는 로봇 배제 표준을 따르는 파일로, IETF가 2022년 9월 RFC 9309로 표준화했다. 사이트 루트에 `text/plain` 일반 텍스트로 둔다(예: `http://www.example.com/robots.txt`). 파일이 없으면 Yeti는 사이트의 모든 콘텐츠를 수집 대상으로 보지만, 되도록 파일을 만들어 검색에 노출하지 않을 문서를 Disallow로 지정하는 것을 네이버는 권장한다. 규칙은 같은 호스트, 프로토콜과 포트의 페이지에만 유효해서 `http://www.example.com/robots.txt`는 `http://example.com/`과 `https://example.com/`에 적용되지 않는다. RFC 9309도 위치를 `scheme:[//authority]/robots.txt`로 정하고 UTF-8 인코딩과 `text/plain`을 요구한다(MUST).

| 응답 | 네이버 검색로봇의 해석 | RFC 9309 |
|---|---|---|
| 2xx | 규칙을 해석한다. HTML 문서로 반환되면 유효한 규칙이 있어도 파일이 없는 것(모두 허용)으로 해석될 수 있다 | 받은 파일의 해석 가능한 규칙을 따른다(MUST) |
| 3xx | HTTP 리다이렉트를 5회까지 따라가고, 넘으면 중단하고 모두 허용으로 해석한다. HTML과 자바스크립트 리다이렉트는 해석하지 않는다 | 연속 리다이렉트를 최소 5회 따라가야 하고(SHOULD), 5회를 넘으면 파일이 없는 것으로 볼 수 있다(MAY) |
| 4xx | 모두 허용 | 서버의 모든 자원에 접근해도 된다(MAY) |
| 5xx | 모두 허용하지 않음. 전에 정상 수집한 규칙이 있으면 일시적으로 쓸 수 있다 | 전체 금지로 가정한다(MUST). 받은 파일은 캐시할 수 있고(MAY) 보통 24시간 넘게 쓰지 않지만 파일에 접근할 수 없는 동안은 예외다(2.4절). 오래(예: 30일) 계속되면 파일이 없는 것으로 보거나 캐시본을 계속 쓸 수 있다(MAY) |

3xx, 4xx, 5xx 처리는 RFC 9309가 허용하는 범위 안이다. 2xx 행은 다르다. HTML로 반환된 파일의 유효한 규칙을 무시하고 모두 허용으로 볼 수 있다는 것은, 받은 파일의 해석 가능한 규칙을 따르라는 RFC의 요구(MUST)와 다를 수 있는 네이버 고유 동작이다. 서버가 `text/plain` 요구를 어긴 경우지만 RFC는 그때 규칙을 무시해도 된다고 정하지 않는다. HTML과 자바스크립트 리다이렉트를 해석하지 않는다는 점도 네이버가 따로 밝힌 동작이다. 응답 코드별 Google의 처리와 `/robots.txt`를 차단 규칙에서 빼는 운영 방법은 [[Bot-Traffic-Operations#robots.txt를 쓸 때 확인할 범위|봇 트래픽의 관측과 제한]]에 있다.

## 규칙 예시와 해석

```text
# 네이버 검색로봇만 허용하고 다른 로봇은 막는다
User-agent: *
Disallow: /

User-agent: Yeti
Allow: /
```

```text
# 모든 로봇을 허용하고 사이트맵 위치를 알린다
User-agent: *
Allow: /
Sitemap: http://www.example.com/sitemap.xml
```

```text
# 루트 페이지만 허용한다
User-agent: *
Disallow: /
Allow: /$
```

```text
# 네이버 검색로봇에게 /private-image, /private-video 등의 수집을 막는다(가이드 설명)
User-agent: Yeti
Disallow: /private*/
```

- RFC 9309에서 로봇은 자기 이름과 맞는 그룹만 따르고, 맞는 그룹이 없을 때만 `User-agent: *` 그룹을 따른다. 이 해석이면 Yeti 그룹을 따로 만든 순간 Yeti는 `*` 그룹의 규칙을 적용하지 않는다. 네이버 가이드는 Yeti의 그룹 선택 방식을 따로 밝히지 않으며, 첫 예시는 두 그룹을 합쳐 읽어도 `Disallow: /`와 `Allow: /`의 길이가 같아 허용이 이기므로(RFC 9309) 그 방식의 근거가 되지 못한다. 어느 해석에서도 안전하도록 공통 금지 경로는 Yeti 그룹에도 다시 적는다.
- RFC 9309에서 허용과 금지가 함께 맞으면 일치한 패턴이 더 긴(옥텟 수가 많은) 규칙이 이긴다. `Allow: /$`는 `/`에만 맞아 루트만 허용된다.
- `*`는 0개 이상의 아무 문자, `$`는 경로의 끝이다. RFC 9309 기준으로 `/private*/`는 `/private/`와 `/private-image/1.jpg`처럼 뒤에 슬래시가 오는 경로에 맞고, 슬래시가 없는 `/private-image` 자체에는 맞지 않는다. 가이드는 이 규칙이 `/private-image`, `/private-video` 등을 막는다고 슬래시 없이 설명하며, Yeti가 패턴의 경계를 실제로 어떻게 판정하는지는 밝히지 않는다.
- 관리자 페이지와 개인정보 페이지처럼 방문을 허용하면 안 되는 URL 패턴만 금지한다. `User-agent: *`에 `Disallow: /`로 전부 막으면 어떤 페이지도 검색에 나오지 않으므로 권장하지 않는다.

## 페이지가 쓰는 리소스와 파비콘

Yeti는 수집이 허용된 페이지의 자바스크립트, CSS와 파비콘을 그 페이지의 일부로 본다. 페이지는 허용하고 리소스 경로만 robots.txt로 막은 모순된 설정이면 규칙과 관계없이 리소스 수집을 시도하는 경우가 있다고 네이버는 밝힌다. 반대로 리소스가 robots.txt나 IP 차단으로 막혀 렌더링에 실패하면 페이지가 검색 결과에 다르게 나오거나 빠질 수 있다.

```text
# A(https://www.your-site.com/)는 B(/resource/1)와 C(/temp/c)가 있어야 완성된다
User-agent: *
Allow: /
Disallow: /resource
```

이 설정에서는 로봇이 C만 받아 A를 불완전하게 해석할 수 있다. `Disallow: /resource`를 허용으로 바꾸거나 B 없이도 A가 완성되게 고친다. 리소스 URL에는 그것을 참조하는 페이지와 같은 규칙을 두거나 기본으로 수집을 허용한다.

## 로봇 메타 태그

```html
<head>
<meta name="robots" content="noindex,follow">
</head>
```

- `noindex`: 페이지를 검색 결과에서 제외한다. 공공기관, 교육기관처럼 공공재 성격이거나 사용자 선호도가 높은 사이트의 메인 페이지는 내부 정책에 따라 noindex여도 반영될 수 있다.
- `nofollow`: 페이지 안의 링크를 수집하지 않는다.
- `nosourceinfo`: 그 사이트에 대해 AI로 자동 생성한 출처설명을 제공하지 않는다. 출처설명은 네이버 검색 결과의 더보기 메뉴에서 보이는 AI 출처 정보로, 사이트의 제목과 설명 같은 메타 정보와 위키백과 같은 참조 사이트의 설명으로 만든다. 고객센터는 제외가 반영되기까지 수일이 걸릴 수 있다고 안내한다.
- 조합: `index,nofollow`(색인하고 링크는 수집하지 않음), `noindex,follow`, `noindex,nofollow`. 제약이 없으면 태그를 지우거나 기본값 `index,follow`로 둔다.

다른 URL로 이동시키는 기능만 있는 페이지에서는 메타 태그가 제대로 반영되지 않을 수 있으므로 리다이렉트 대상이 되는 모든 페이지에 같은 설정을 둔다. 설정 상태는 페이지 소스 보기로 확인한다.

## 웹마스터도구의 robots.txt 도구

- **수집 및 검증:** 네이버가 마지막으로 수집한 robots.txt를 보여 준다. 파일을 고친 뒤 수집 요청을 누르면 검색로봇에 빠르게 알릴 수 있고, 현재 규칙에서 특정 URL을 수집할 수 있는지 시험할 수 있다.
- **간단 생성:** 대상 로봇과 전체 허용 또는 전체 비허용을 골라 파일을 만들어 내려받는다. 루트에 올린 뒤 수집 요청을 하면 바로 인식된다.
- **보이는 규칙의 시점:** 서치어드바이저 고객센터는 네이버 검색로봇이 robots.txt를 하루 1회 수집하므로, 파일을 고친 뒤 다시 수집하기 전까지 이 메뉴에 이전 규칙이 보인다고 안내한다(2026-11-29 확인).

로봇이 사이트에 접근하지 못하면 검색 결과에 안내 문구가 붙고 제목, 설명문, 서브링크의 변경이 반영되지 않을 수 있다([[Naver-Search-Display-and-Removal#검색 결과에 붙는 안내 문구|검색 결과에 붙는 안내 문구]]).

## 출처

- [네이버 서치어드바이저, robots.txt 설정하기](https://searchadvisor.naver.com/guide/seo-basic-robots) — 2026-11-29 확인, 위치, 적용 범위, 응답 코드별 해석, 규칙 예시, 파비콘과 리소스, robots.txt 도구 전체
- [네이버 서치어드바이저, 검색로봇 확인 방법](https://searchadvisor.naver.com/guide/seo-basic-firewall) — 2026-11-29 확인, User-Agent, 특수 목적 로봇, 역 DNS 조회와 IP 목록 대조 전체
- [네이버 서치어드바이저, 선호 URL 및 로봇 메타 태그](https://searchadvisor.naver.com/guide/markup-structure) — 2026-11-29 확인, 로봇 메타 태그 절
- [네이버 서치어드바이저, 리소스와 링크 관리](https://searchadvisor.naver.com/guide/resource-and-link) — 2026-11-29 확인, 접근 제한된 리소스 절
- [네이버 서치어드바이저, 자바스크립트 검색 최적화](https://searchadvisor.naver.com/guide/seo-advanced-javascript) — 2026-11-29 확인, 자바스크립트와 CSS 수집 허용, 리소스 수집 때의 User-Agent
- [네이버 서치어드바이저, 검색엔진 최적화의 목적](https://searchadvisor.naver.com/guide/seo-basic-intro) — 2026-11-29 확인, 3항 접근 허용과 IP 차단, 8항 noindex 예외
- [네이버 서치어드바이저, 웹 사이트를 만들 때](https://searchadvisor.naver.com/guide/seo-basic-create) — 2026-11-29 확인, robots.txt 절
- [네이버 서치어드바이저, 웹 페이지의 이동](https://searchadvisor.naver.com/guide/seo-basic-redirect) — 2026-11-29 확인, 트래픽 제한 절
- [네이버 서치어드바이저, 웹 검색 제외](https://searchadvisor.naver.com/guide/faq-serpremove) — 2026-11-29 확인, robots.txt가 삭제를 뜻하지 않는다는 주의와 검색 제외 순서
- [네이버 서치어드바이저, 네이버 웹 검색의 기초 PDF](https://searchadvisor.naver.com/doc/wmt_guide_ps_websearch.pdf) — 2026-11-29 확인, robots.txt와 로봇 메타 태그 조합별 노출
- [네이버 서치어드바이저, naverbot.json](https://searchadvisor.naver.com/doc/naverbot.json) — 2026-11-29 형식과 생성일 확인, 대역은 옮기지 않음
- [네이버 광고 고객센터, 광고용 웹수집 검색로봇 Ads-Naver가 뭔가요?](https://ads.naver.com/help/faq/1974) — 2026-11-29 확인(2026-11-26 수정본), robots.txt 미참조와 User-Agent
- [네이버 검색 고객센터, 웹문서 요약정보 수집 안내](https://help.naver.com/service/5626/contents/19008?lang=ko) — 2026-11-29 확인, Blueno의 동작, User-Agent와 역 DNS 도메인, User-Agent별 구조화 정보 설정 요청
- [네이버 검색 고객센터, 웹문서 수집 및 삭제 정책 안내](https://help.naver.com/service/5626/contents/8026?lang=ko) — 2026-11-29 `naver.me/spd`의 연결 대상으로 확인, 수집 정책의 robots.txt 의사 표시와 공개 문서의 이용 허가 범위
- [네이버 서치어드바이저 고객센터, robots.txt 메뉴에 다른 규칙이 노출되는 경우](https://help.naver.com/service/30010/contents/17711?lang=ko) — 2026-11-29 확인, 하루 1회 수집과 이전 규칙 표시
- [네이버 서치어드바이저 고객센터, robots.txt 소개](https://help.naver.com/service/30010/contents/17638?lang=ko) — 2026-11-29 확인, Yeti 전체 허용 예시가 본문의 첫 예시와 같아 따로 옮기지 않음
- [네이버 서치어드바이저 고객센터, robots.txt 미설정시 검색 반영 여부](https://help.naver.com/service/30010/contents/17643?lang=ko) — 2026-11-29 확인, 파일이 없으면 모든 페이지가 수집 대상이라는 본문 내용과 같음
- [IndexNow 네이버 meta.json](https://searchadvisor.naver.com/indexnow/meta.json) — 2026-11-29 확인, IPs와 notifierIPs 값. naverbot.json 대역과 겹치는지 대조
- [네이버 검색 고객센터, 출처설명 소개](https://help.naver.com/service/5626/contents/24844?lang=ko) — 2026-11-29 확인, AI 출처 정보의 생성 재료와 제외 반영 기간
- [RFC 9309, Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html) — 2026-11-29 대조, 위치와 형식, 응답 코드별 처리, 리다이렉트 5회, 캐시(2.4절), 그룹 선택과 최장 일치, 접근 인가가 아니라는 보안 고려. 그룹 선택과 패턴 경계는 RFC 기준 해석이며 Yeti에서 시험하지 않음

## 관련 문서

- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — 두 검색엔진 공통의 robots.txt, 사이트맵과 소유 확인
- [[Bot-Traffic-Operations|봇 트래픽의 관측과 제한]] — Google과 AI 수집기의 robots.txt 처리, 서버 측 제한
- [[NextJS-App-Crawler-Files|manifest, robots와 sitemap]] — Next.js에서 robots.txt 생성
- [[AI-Search-Visibility|AI 검색 가시성 측정]] — AI 답변의 출처 노출과 측정
- [[Naver-Web-Search-Basics|네이버 웹 검색의 동작과 사이트 점검 순서]] — 수집과 노출 단계, 노출되지 않을 때 점검
- [[Naver-URL-Links-and-JavaScript|네이버 검색로봇이 읽는 URL, 링크와 자바스크립트]] — 렌더링과 링크 수집
- [[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL, 리다이렉트와 사이트 이전]] — 이전 중 robots.txt를 먼저 막지 않는 이유
- [[Naver-Page-Metadata|네이버 검색의 페이지 메타데이터]] — 파비콘과 오픈 그래프
- [[Naver-Search-Display-and-Removal|네이버 웹 검색 미노출, 표시 정보와 검색 제외]] — noindex 외의 검색 제외 방법
- [[Naver-IndexNow|네이버 IndexNow]] — URL 변경을 바로 알리는 프로토콜과 meta.json
