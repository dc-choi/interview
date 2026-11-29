---
tags: [business, marketing, seo, naver, html, open-graph, favicon]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Page Metadata", "네이버 페이지 제목과 설명", "네이버 오픈 그래프", "네이버 파비콘", "네이버 SEO 기본 가이드"]
---

# 네이버 검색의 페이지 메타데이터: 제목, 설명, 오픈 그래프와 파비콘

`<head>`의 제목, 설명, 오픈 그래프와 파비콘은 네이버 검색로봇이 페이지 주제를 파악하고 검색 결과의 제목, 스니펫, 섬네일과 아이콘을 고르는 재료다. 검색 결과에 보이는 제목과 설명은 검색엔진이 이 태그와 본문, 앵커 같은 여러 정보 가운데 가장 적절한 것을 자동으로 골라 구성하므로 태그 내용이 그대로 노출된다는 보장은 없다. 검색로봇도 사용자이므로 사람에게 도움이 되는 방향으로 쓴다. 설정한 제목과 설명은 웹마스터도구의 사이트 간단 체크나 페이지 소스 보기로 확인한다.

## 진단 항목으로 보는 기본 마크업

네이버의 SEO 기본 가이드는 다음 항목과 문제가 되는 이유를 설명한다.

| 항목 | 문제가 되는 이유 |
|---|---|
| `<title>` 없음 | 제목은 페이지 주제를 알려 준다. `<head>` 안에 정확하고 고유한 제목을 둔다 |
| `<title>` 2개 이상 | 어느 제목이 주제에 맞는지 로봇이 추가로 분석해야 하고 좋지 못한 페이지로 분류될 수 있다 |
| 여러 페이지의 같은 `<title>` | 어느 페이지를 검색 결과로 보일지 명확하지 않다. 페이지마다 고유한 제목을 쓴다 |
| `<title>` 길이 확인 필요 | 제목을 매우 긴 텍스트로 쓰지 않는다 |
| description 없음 | 요약은 검색 결과의 스니펫으로도 쓰이므로 페이지마다 넣는다 |
| 여러 페이지의 같은 description | 의미 없는 내용이나 중복 문서로 분류돼 노출에 영향을 받을 수 있다 |
| `<H1>` 2개 이상 | H1은 콘텐츠를 나타내는 소제목이라 여러 개면 로봇이 이해하기 어려운 구조가 된다 |
| 이미지 Alt 없음 | 설명이 있어야 로봇이 이미지와 페이지의 주제를 해석한다 |

웹마스터도구의 사이트 최적화 리포트도 제목, 설명과 alt 같은 항목을 진단한다([[Naver-Site-Quality-Checks#사이트 최적화 리포트|사이트 최적화 리포트]]).

## 페이지 제목

```html
<head>
<title>페이지 제목</title>
</head>
```

- 메인 페이지 제목은 사이트 성격을 잘 나타내는 브랜드명으로 쓴다. 개설 목적에 맞는 브랜드 키워드와 상호명, 서비스명, 제품명 같은 고유명사가 좋다.
- 개별 페이지 제목은 그 페이지의 주제를 분명히 설명하는 문구로 쓴다. 모든 페이지를 같은 제목으로 두지 않아야 사용자가 콘텐츠를 찾을 가능성이 높아진다.
- 검색 노출만을 위해 제목을 자주 바꾸거나, 지나치게 길어 사용자가 사이트를 알아보기 어렵거나, 같은 키워드를 2회 이상 반복하거나, 스팸성 키워드나 콘텐츠와 무관한 키워드, 홍보 문구를 늘어놓으면 노출에 불이익을 받을 수 있다.
- 브랜드와 무관한 인기 검색어나 화제의 키워드를 넣으면 품질 평가에서 불이익을 받을 수 있고, 같은 단어를 반복하면 어뷰징 의심 대상이 될 수 있다. 단어를 많이 넣는다고 상위 노출이 보장되지 않는다.

## 페이지 설명

```html
<head>
<meta name="description" content="페이지 설명">
</head>
```

- 콘텐츠를 간략히 설명하는 1~2문장의 짧은 단락으로 쓴다. SEO 기본 가이드는 요약을 여러 문장으로 구성하라고 적어 표현이 조금 다르지만, 두 안내 모두 페이지마다 고유한 요약을 요구한다.
- 페이지 전체 내용을 복사해 붙이거나, 제목과 같거나, 사이트의 모든 페이지가 같거나, 키워드만 나열하면 불이익을 받을 수 있다. 같은 키워드의 2회 이상 반복, 스팸성 키워드, 사이트와 무관한 키워드도 마찬가지다.
- 메인 페이지 설명을 노출만을 위해 자주 바꾸거나 지나치게 길게 쓰는 것도 불이익 대상이다.
- 설명에 넣은 키워드가 모두 검색 결과에 반영되지는 않는다. 사이트와 키워드, 키워드끼리의 연관성을 함께 보며 연관성이 낮은 키워드는 빠질 수 있다. 연관성이 떨어지는 단어를 과도하게 넣으면 장기적으로 신뢰도와 활성도 면에서 불리할 수 있다.

### 길이 기준

현재 콘텐츠 마크업 안내는 제목에 별도 글자 수 제한이 없다며 검색 결과에서 표현 가능한 수준으로 줄이라고 한다. 현재 사이트 간단 체크 안내는 제목 40자, 설명 80자 이내를 권장하고([[Naver-Site-Quality-Checks#사이트 간단 체크|사이트 간단 체크]]), 옛 웹마스터도구 주소를 쓰는 교육 자료 PDF는 제목 15자, 설명 45자 이내를 권장했다. 자료마다 수치가 다르므로 특정 수치를 고정 규칙으로 쓰지 않고, 실제 검색 결과에서 잘리지 않고 한눈에 읽히는지 확인한다.

## 오픈 그래프

오픈 그래프는 사이트가 소셜 미디어로 공유될 때 먼저 쓰이는 정보지만 네이버 검색로봇도 페이지 분석과 노출에 함께 쓰는 경우가 있어 같이 넣는 것을 권장한다. 제목, 설명과 대표 이미지를 담을 수 있다.

```html
<head>
<meta property="og:type" content="website">
<meta property="og:title" content="페이지 제목">
<meta property="og:description" content="페이지 설명">
<meta property="og:image" content="http://www.mysite.com/myimage.jpg">
<meta property="og:url" content="http://www.mysite.com">
</head>
```

Open Graph 프로토콜은 `og:title`, `og:type`, `og:image`, `og:url`을 모든 페이지의 필수 속성으로, `og:description`을 선택 속성(1~2문장 설명)으로 정한다.

`og:image`는 네이버 검색 결과에서 사이트나 페이지를 대표하는 섬네일로 쓰일 수 있다. 다음을 확인한다.

- 이미지 크기가 150x150보다 크다.
- 파일 크기가 5,000byte 이상이다.
- 가로:세로 비율이 3:1을 넘지 않는다.
- 문서마다 그 문서를 대표하는 고유 이미지다. 여러 페이지에 중복으로 나오는 이미지, 사이트 전체에 반복되는 로고, 홍보 배너는 개별 페이지를 대표하지 못하거나 사용자를 혼란스럽게 할 수 있어 검색엔진이 쓰지 않을 수 있다.

## 소셜 미디어 태그

공유될 콘텐츠의 정보를 운영자가 직접 정해 두면 소셜 미디어에서의 방문을 늘릴 수 있다. 네이버 안내는 오픈 그래프와 함께 다음 태그를 예로 든다.

```html
<meta property="og:url" content="http://www.mysite.com/article/article1.html">
<meta name="twitter:card" content="summary">
<meta name="twitter:title" content="페이지 제목">
<meta name="twitter:description" content="페이지 설명">
<meta name="twitter:image" content="http://www.mysite.com/article/article1_featured_image.jpg">
<meta name="twitter:domain" content="사이트 명">
```

네이버 예시의 `twitter:image` 값은 이미지가 아닌 `article1.html` 주소로 적혀 있어 위에서는 같은 예시의 `og:image` 이미지 주소로 바꿨다. X의 카드 마크업 공식 문서는 2026-11-29 developer.x.com에서 docs.x.com 개요로 이동돼 찾지 못했으므로 `twitter:domain` 같은 속성의 지원 여부는 확인하지 않았다. 네이버의 링크 요약 로봇 Blueno도 Open Graph와 Twitter Cards를 먼저 읽는다([[Naver-Robots-and-Crawler-Access#네이버가 운영하는 로봇|네이버가 운영하는 로봇]]). 메신저의 공유 미리보기 캐시는 검색 색인과 별개다([[SEO-Google-Naver-Operations#공유 미리보기 캐시는 별도로 관리|공유 미리보기 캐시]]).

## 파비콘

파비콘은 브라우저 주소창에 보이는 사이트 대표 아이콘이며, 아래 기준을 지키면 네이버 검색 결과에도 표시될 수 있다.

- **기본 수칙:** 검색로봇이 수집할 수 있어야 한다(robots.txt 허용). 파비콘 URL을 자주 바꾸지 않는다. URL이나 이미지가 바뀌면 갱신이 늦고 검색 결과의 아이콘이 일정하지 않을 수 있으며, 같은 주소에서 이미지만 바꿔도 다시 수집해야 한다. 사이트를 표현하는 고유 이미지를 쓰고 음란하거나 혐오감을 주는 이미지는 쓰지 않는다.
- **크기:** 너비와 높이가 같은 정사각형이고 최소 16px 이상이다(예: 30x30px, 48x48px). 화면에 맞는 크기로 조정해 표시하므로 96x96px 이상을 권장한다.
- **형식:** ICO, PNG, GIF, 움직이는 GIF, JPEG, APNG, SVG를 지원하며 배경을 투명하게 둘 수 있다.

```html
<head>
<link rel="shortcut icon" href="http://www.mysite.com/favicon.ico">
</head>
```

href에는 상대 경로가 아닌 절대 경로를 쓴다. rel은 `shortcut icon`, `icon`, `apple-touch-icon`, `apple-touch-icon-precomposed` 중 하나를 쓴다. 파비콘 마크업이 여럿이면 아래 순서로 검색 노출용 아이콘을 정한다. 같은 rel 값이 여러 개면 반영되지 않는 원인이 될 수 있으므로 rel 값마다 하나만 둔다.

1. `shortcut icon`
2. `icon`
3. 기본 아이콘(호스트 URL + `/favicon.ico`)
4. `apple-touch-icon`
5. `apple-touch-icon-precomposed`

HTML 표준(WHATWG)에서 아이콘 링크 유형은 `icon`이며, `shortcut`은 역사적 이유로 정확히 `shortcut icon` 형태로만 앞에 붙일 수 있다. 아이콘 링크가 없으면 브라우저가 `/favicon.ico`를 가져올 수 있다고 정하며, 네이버의 기본 아이콘 순위도 이 관례를 쓴다.

설정하거나 바꿨는데 반영되지 않으면 위 기준과 robots.txt 같은 수집 제한을 다시 확인한다. 파비콘도 문서와 별도로 로봇이 방문해 수집해야 하고 로봇은 다른 페이지와 리소스도 돌아보므로 시간이 걸린다. 같은 파일 이름으로 바꾸면 캐시 때문에 갱신이 늦을 수 있다.

공지와 고객센터 안내가 덧붙이는 사실은 다음과 같다.

- **표시 시작(2020-07-22 공지):** 웹 검색 결과의 출처 정보에 파비콘을 함께 보여 주는 개편을 2020-07-23 모바일부터 반영한다고 예고했다. 2020-08-21 공지가 웹 결과 상단에 사이트를 대표하는 파비콘을 함께 보여 준 개편 뒤 한 달의 변화를 알려, 시행은 확인된다.
- **권장 크기(2026-10-15 공지):** 검색 결과의 사이트 정보가 커지면서 파비콘도 더 크게 보이게 되어 권장 크기를 32px로 바꾼다고 알렸다. 작은 파비콘은 확대되어 흐리게 보일 수 있으니 32px 이상으로 두라고 했다. 이후 수정된 가이드(2026-11-26 수정본)는 위처럼 최소 16px, 권장 96x96px 이상을 적고 있어 두 기준이 다르다. 96x96px 이상이면 두 기준을 모두 넘는다.
- **고객센터 안내(2026-11-29 확인):** 로봇이 수집할 수 있고 가이드라인을 지키는 등 여러 조건을 채우면 파비콘이 노출된다. 업데이트가 늦어질 수 있고, 수집할 수 없거나 조건을 채우지 못하면 기본 파비콘이 노출될 수 있다.

## 출처

- [네이버 서치어드바이저, SEO 기본 가이드](https://searchadvisor.naver.com/guide/seo-help) — 2026-11-29 확인(2024-12-11 수정본), 항목 8개 전체
- [네이버 서치어드바이저, 콘텐츠 마크업](https://searchadvisor.naver.com/guide/markup-content) — 2026-11-29 확인(2024-05-10 수정본), 제목, 설명, 오픈 그래프, 오픈 그래프 이미지, 소셜 미디어 전체
- [네이버 서치어드바이저, 파비콘 (Favicon)](https://searchadvisor.naver.com/guide/markup-favicon) — 2026-11-29 확인(2026-11-26 수정본), 기본 수칙, 크기, 형식, 마크업, 우선순위와 반영 FAQ 전체
- [네이버 서치어드바이저, 콘텐츠 작성시 권장 사항](https://searchadvisor.naver.com/guide/content-basic) — 2026-11-29 확인, 간결하고 정확한 제목과 설명문 절
- [네이버 서치어드바이저, 네이버 웹 검색의 기초 PDF](https://searchadvisor.naver.com/doc/wmt_guide_ps_websearch.pdf) — 2026-11-29 확인, 제목과 설명 길이 권장, description 키워드 FAQ
- [네이버 서치어드바이저, 사이트 간단 체크](https://searchadvisor.naver.com/guide/diagnose-site) — 2026-11-29 확인, 제목 40자와 설명 80자 이내 권장 문구
- [네이버 검색 고객센터, 웹사이트 파비콘 및 브랜드 안내](https://help.naver.com/service/5626/contents/12151?lang=ko&osType=COMMONOS) — 2026-11-29 확인, 파비콘 절(노출 조건, 업데이트 지연, 기본 파비콘)
- [웹 검색결과의 출처가 강조됩니다 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/222038281073) — 2020-07-22 공지, 출처 정보의 파비콘 표시와 적용 예정일
- [검색결과 내 출처, 창작자가 강조된 한달, 어떤 변화가 있었는지 공유드립니다 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/222066605439) — 2020-08-21 공지, 웹 결과의 파비콘 표시 시행 확인
- [파비콘 및 구조화된 데이터 노출 방식이 일부 변경됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/224442540254) — 2026-10-15 공지, 파비콘 권장 크기 32px
- [The Open Graph protocol](https://ogp.me/) — 2026-11-29 필수 속성 4개와 og:description 확인
- [WHATWG HTML Living Standard, Links](https://html.spec.whatwg.org/multipage/links.html) — 2026-11-29 icon 링크 유형, shortcut 접두어와 /favicon.ico 대체 동작 확인

## 관련 문서

- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — 제목과 설명의 공통 기준, 공유 미리보기 캐시
- [[NextJS-App-Metadata-Images|아이콘, OG image와 ImageResponse]] — Next.js에서 아이콘과 OG 이미지 만들기
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — 로봇 메타 태그와 파비콘 수집 허용
- [[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL, 리다이렉트와 사이트 이전]] — 선호 URL과 모바일 viewport
- [[Naver-Content-Quality-Guidelines|네이버 검색의 콘텐츠 품질 기준]] — 브랜드 이름과 본문 작성 원칙
- [[Naver-Search-Display-and-Removal#표시되는 제목, 설명, URL, 이미지|검색 결과에 표시되는 정보]] — 실제 표시되는 제목, 설명, URL과 이미지
- [[Naver-Web-Search-Basics|네이버 웹 검색의 동작과 사이트 점검 순서]] — 사이트 간단 체크와 자가 점검표
