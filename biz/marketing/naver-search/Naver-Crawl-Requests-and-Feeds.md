---
tags: [business, marketing, seo, naver, crawling, sitemap, rss]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Crawl Request and Feed Submission", "네이버 웹페이지 수집 요청", "네이버 사이트맵 제출", "네이버 RSS 제출"]
---

# 네이버 수집 요청과 RSS, 사이트맵 제출

네이버 검색로봇은 링크를 따라 스스로 수집한다. 웹마스터도구 등록이나 사이트맵이 없어도 검색에 반영될 수 있다. 운영자가 URL을 알리는 경로는 아래 다섯 가지이며 어느 것도 색인과 노출을 보장하지 않는다. 접수, 수집, 색인, 노출을 나눠 확인하는 기준은 [[SEO-Google-Naver-Operations#소유 확인부터 실제 성과까지의 증거|Google과 네이버 SEO 운영]]을 따른다.

## 경로 고르기

| 경로 | 조건 | 맞는 경우 | 한도 |
|---|---|---|---|
| 웹 페이지 수집 요청 | 소유 확인한 사이트 | 로봇이 아직 찾지 못한 주요 페이지 몇 개 | 사이트별 제한. 2018-07 공지 기준 하루 50번이며 현재 값은 미확인 |
| RSS 제출 | 소유 확인한 사이트, 본문 전체를 담은 피드 | 새 글이 자주 나오는 뉴스, 블로그 | 10MB 이상 불가 |
| 사이트맵 제출 | 소유 확인한 사이트와 같은 도메인의 URL | 사이트 전체 URL 목록 | 10MB 이상 불가, 한 파일에 50,000개 미만 |
| IndexNow | 사이트에 올린 key 파일. 서치어드바이저 등록은 필요 없다 | 추가, 갱신, 삭제 직후 알림. 다른 참여 검색엔진에도 공유 | 요청당 10,000개 |
| 수집요청 API | 제휴 승인 | 웹문서 3만 건, 하루 5천 건 갱신 이상의 대량 콘텐츠 사이트 | 요청당 1,000개, 제휴별 일일 한도 |

IndexNow는 [[Naver-IndexNow|네이버 IndexNow 연동]]에서, 수집요청 API는 [[Naver-Crawl-Request-API|네이버 수집요청 API]]에서 다룬다. 네이버는 IndexNow가 수집 요청, RSS, 사이트맵 제출을 대체하지 않으니 상황에 맞게 골라 쓰라고 안내한다. RSS나 사이트맵을 등록해 두면 새 페이지마다 수집 요청을 하지 않아도 로봇이 추가, 변경된 페이지를 파악한다(고객센터 도움말). 소유 확인 절차는 [[Naver-Webmaster-Tool-Setup|네이버 웹마스터도구 등록과 소유 확인]]에 있다.

## 웹 페이지 수집 요청

웹마스터도구 요청 메뉴의 웹 페이지 수집은 검색로봇이 미처 방문하지 못한 주요 페이지를 직접 알리는 기능이다. 요청은 수집 시스템에 대상 URL을 전달하는 도우미 역할만 한다.

- 요청한 URL도 알고리즘 수집과 같은 방식으로 우선순위에 따라 처리되며 실시간으로 방문하지 않는다. 수집 시스템에 전달된 뒤 최소 1일에서 몇 주가 걸리므로 같은 URL을 매일 다시 요청할 필요는 없다.
- 결과가 수집보류로 바뀌어도 로봇이 다른 경로로 그 URL을 수집할 수 있다. 이 경우 웹마스터도구의 요청 결과에는 반영되지 않는다.
- 수집 성공도 노출을 보장하지 않는다. 네이버는 사이트 품질을 높이고 다른 사이트에 콘텐츠가 인용되어 로봇이 자연스럽게 찾아오게 하는 쪽을 권장한다.
- 스팸 사이트를 대량 등록해 수집 요청을 악용한 사례가 있어 요청을 모니터링하고, 스팸으로 판단한 사이트의 요청을 제한한다.
- 검색 고객센터는 검색로봇이 제한되어 반영과 갱신이 생각보다 오래 걸릴 수 있으며, 서치어드바이저로 페이지 방문을 먼저 요청하거나 방문 주기를 제안할 수 있지만 요청이 많아 설정한 대로 바로 방문하지 않을 수 있다고 안내한다(2026-11-29 확인).
- 2018-07 공지는 검색엔진 최적화 여부로 요청의 우선순위를 정하고, 새 사이트는 로봇이 방문해 최적화를 판단하기까지 3~4일이 걸린다고 안내했다. 2020-07 공지도 사이트 최적화 지표를 수집 요청 우선순위에 참고한다고 적었다.

처리 결과는 다음과 같이 나뉜다(고객센터 도움말, 2018-07 공지).

| 결과 | 의미 |
|---|---|
| 요청완료 | 수집 시스템이 요청을 인식했다. 이후 수집실패나 수집성공으로 바뀐다 |
| 수집실패: 수집중복 | 최근 요청한 페이지를 수집 시스템이 이미 수집했다 |
| 수집실패: 수집차단 | robots.txt가 네이버 검색로봇의 방문을 막았다 |
| 수집실패: 연결실패 | 도메인 미연동, 방화벽 등으로 로봇이 접근하지 못했다 |
| 수집실패: 서버오류 | 서버가 4xx, 5xx를 돌려주거나, 비표준 HTML이나 과도한 자바스크립트로 해석이 어렵다 |
| 수집실패: 수집보류 | 최적화 여부, 사이트 신뢰도 등으로 수집 여부를 판단하기 어려워 보류했다 |
| 수집성공 | 정상 수집했다 |

- 수집보류가 이어지면 사이트가 인식될 시간을 두고 웹 표준 준수와 사이트 평판을 점검한다. 네이버는 모든 사이트와 하위 문서가 노출되도록 임의로 조치할 수 없다고 밝힌다.
- 게시글이 수집되지 않는 흔한 원인은 비공개나 삭제 상태, 자바스크립트로 구성한 페이지, 이미지로 만든 텍스트, 리다이렉트를 숨긴 페이지다. 공개로 바꾼 뒤 다시 요청하고, 리다이렉트 페이지는 원 URL로 요청한다. 리다이렉트를 숨기는 형태는 스팸 문서에 많아 좋은 페이지도 낮게 평가될 수 있다(고객센터 도움말).
- 이미 노출된 문서를 고쳤다면 재수집한 문서가 검색으로 전송된 뒤 24시간 안에는 이전 내용이 보일 수 있다.
- 노출된 문서를 빼는 요청은 [[Naver-Search-Display-and-Removal#내 사이트를 검색에서 빼는 방법|내 사이트를 검색에서 빼는 방법]]에서 다룬다.

## RSS 제출

RSS는 사이트의 최신 콘텐츠를 본문까지 담아 발행하는 XML 규약이다. 웹마스터도구에 제출한 RSS와 사이트맵은 콘텐츠 피드로 간주되어 로봇이 주기적으로 다시 방문한다. 네이버 검색 결과에 사이트 콘텐츠 노출이 적다면 피드 제출을 권장한다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>사이트 이름</title>
    <link>http://www.example.com/</link>
    <description>사이트 설명</description>
    <item>
      <title>콘텐츠 게시글 1</title>
      <link>http://www.example.com/article-1.html</link>
      <description>글 내용 전체(또는 일부)</description>
      <pubDate>발행시간</pubDate>
      <guid>http://www.example.com/article-1.html</guid>
    </item>
  </channel>
</rss>
```

제출할 때 웹마스터도구가 검증하는 조건이다.

1. 피드 안의 모든 URL은 소유 확인한 사이트와 같은 도메인이어야 한다.
2. item이 1개 이상이어야 한다. 글이 없는 피드는 제출할 수 없고 오류가 난다.
3. 피드 용량이 10MB 이상이면 제출할 수 없다.
4. 피드를 가져올 때 응답이 느리면 제출이 제한될 수 있다.
5. 각 item에는 본문 일부가 아닌 전체를 담는다.

- RSS는 본문을 담아 많은 URL을 넣기 어렵다. 네이버는 RSS보다 사이트맵을 적극 쓰라고 권하며, RSS가 없는 사이트는 사이트맵만 제출해도 된다.
- 2018-08-23부터 RSS 제출과 수집은 소유 확인한 사이트만 할 수 있다. 그 전에는 소유 미확인 사용자도 요청할 수 있었으나 비정상 사용 때문에 막았다. 서치어드바이저 블로그 공유 글은 그날부터라고 적었고, 같은 날 네이버 검색 블로그 원글은 9월부터 적용할 예정이라고 적었다.
- 검색 고객센터는 로봇이 수집한 글 가운데 블로그로 분석된 일부 문서가 외부 블로그(티스토리 등)로 노출될 수 있고, 서치어드바이저로 RSS를 제출하거나 재수집을 요청하면 운영에 도움이 될 수 있다고 안내한다(2026-11-29 확인). 이렇게 수집된 글을 고치면 다시 수집되어야 반영되며, 로봇 운용 상황에 따라 며칠에서 일주일 이상 걸릴 수 있다고 같은 고객센터의 다른 안내가 적는다.
- RSS 2.0 명세에서 channel은 title, link, description이 필수다. item의 하위 요소는 모두 선택이지만 title이나 description 중 하나는 있어야 한다. pubDate는 RFC 822 형식(`Sun, 19 May 2002 15:21:36 GMT`)이므로 예시의 `발행시간` 자리를 이 형식으로 채운다.

## 사이트맵 제출

사이트맵은 수집할 페이지를 검색로봇에게 알리는 표준 규약이다. 본문 없이 URL 정보만 담으므로 사이트의 모든 URL을 넣기를 권장한다. 로봇은 사이트맵의 URL을 추출한 뒤 내부 알고리즘으로 수집 대상을 골라 우선순위대로 수집한다.

| 요소 | 설명 | 필수 |
|---|---|---|
| loc | 수집 대상 URL | 필수 |
| lastmod | 페이지가 수정된 날짜 | 선택 |
| changefreq | 페이지 변경 빈도 | 선택 |
| priority | 사이트 안의 상대 중요도 | 선택 |

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>http://www.example.com/article-1.html</loc>
    <lastmod>2019-08-26T11:16:53+09:00</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

URL이 많아 한 파일에 담기 어려운 사이트는 콘텐츠 유형이나 카테고리별로 사이트맵을 나누고 사이트맵 인덱스로 묶는다. 인덱스의 요소는 loc(사이트맵 URL, 필수)와 lastmod(사이트맵 수정 날짜, 선택)다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>http://www.example.com/sitemap-1.xml</loc>
    <lastmod>2016-02-26T18:41:07+09:00</lastmod>
  </sitemap>
  <sitemap>
    <loc>http://www.example.com/sitemap-2.xml</loc>
    <lastmod>2015-05-14T21:06:14+09:00</lastmod>
  </sitemap>
</sitemapindex>
```

제출할 때는 모든 URL이 소유 확인한 사이트와 같은 도메인인지, 용량이 10MB 이상이 아닌지, 한 사이트맵에 50,000개 이상의 URL이 없는지, 응답이 느리지 않은지를 검증한다. 2026-11-29 sitemaps.org 프로토콜과 Google 문서와 대조했다.

| 항목 | sitemaps.org 프로토콜 | 네이버 제출 조건 | Google |
|---|---|---|---|
| 파일 크기 | 압축 해제 기준 50MB(52,428,800바이트) 이하, gzip 압축 허용 | 10MB 이상이면 제출 불가. 압축 파일 처리는 가이드에 없다 | 압축 해제 기준 50MB |
| URL 수 | 50,000개 이하 | `50,000개 이상의 URL을 포함할 수 없다`. 정확히 50,000개일 때의 처리는 미확인 | 50,000개 |
| changefreq, priority | changefreq는 힌트일 뿐 명령이 아니다. priority는 같은 사이트 URL 사이의 상대적 중요도로 0.0~1.0, 기본 0.5이며 다른 사이트 페이지와의 비교에는 영향이 없다 | 선택 요소로 안내 | 값을 무시한다 |

- URL 범위는 프로토콜이 한 호스트와 사이트맵 파일이 있는 경로 아래로 제한하고, 네이버는 소유 확인한 사이트와 같은 도메인을 요구한다.
- 같은 사이트맵을 Google Search Console과 네이버에 함께 낸다면 더 엄격한 네이버 기준에 맞춰 파일마다 10MB 미만, 50,000개 미만으로 나누고 인덱스로 묶는다(운영 제안). Next.js에서 나누는 방법은 [[NextJS-App-Crawler-Files|manifest, robots와 sitemap]]에 있다.
- 사이트맵이 없어도 검색에는 반영된다. 반영을 돕기 위해 robots.txt에 사이트맵 위치를 적거나 제출 메뉴에서 URL을 제출한다. [[Naver-Search-Reports#사이트 상태|사이트 상태]] 리포트는 robots.txt에서 사이트맵이 확인되면 웹마스터도구에 제출하지 않았어도 정상으로 표시한다.
- 표준에 맞지 않으면 올바르지 않은 사이트맵이 제출되었다는 오류가 난다. 새로고침을 요구하는 오류가 반복되면 구성을 점검한 뒤 고객센터 오류 접수로 문의한다.

## 출처

- [네이버 서치어드바이저, 수집요청 및 검색제외](https://searchadvisor.naver.com/guide/request-crawl) — 2026-11-29 확인, 웹페이지 수집 정책 전체. 검색 제외 절차는 별도 문서에 반영
- [네이버 서치어드바이저, RSS 및 사이트맵 제출](https://searchadvisor.naver.com/guide/request-feed) — 2026-11-29 확인, 콘텐츠 피드, RSS와 사이트맵 예시, 요소 표, 제출 검증 조건 전체
- [네이버 서치어드바이저, IndexNow - FAQ](https://searchadvisor.naver.com/guide/indexnow-faq) — 2026-11-29 확인, IndexNow와 수집 요청, RSS, 사이트맵의 관계
- [네이버 서치어드바이저 고객센터, 요청 분류](https://help.naver.com/service/30010/category/4242?lang=ko) — 2026-11-29 확인, 신규 페이지 수집 요청, 사이트맵 유무, RSS와 사이트맵 제출 방법
- [네이버 서치어드바이저 고객센터, 수집보류 문제해결 방법](https://help.naver.com/service/30010/contents/17696?lang=ko) — 2026-11-29 확인, 수집보류 점검. 같은 상위 분류의 검색 결과 노출이 지연되는 경우(17693, 24시간 반영), 작성한 게시글 수집 오류가 발생한 경우(17707), 올바르지 않은 사이트맵이 제출되었다고 하는 경우(17699), 새로고침 문구가 확인되는 경우(17703), 아무 글도 없는 RSS 오류(17713) 글도 확인
- [네이버 검색 고객센터, 네이버 로봇 색인 주기 및 방문 주기 변경 방법](https://help.naver.com/service/5626/contents/15215?lang=ko) — 2026-11-29 확인, 방문 요청과 주기 제안
- [네이버 검색 고객센터, 수집블로그 노출 안내(티스토리 등 외부 블로그)](https://help.naver.com/service/5626/contents/23841?lang=ko) — 2026-11-29 확인, 외부 블로그로 분석된 문서와 RSS 제출. 수집 게시물 수정 후 반영 주기 안내(22930)도 확인
- [최근 발생했던 수집요청실패에 대해 말씀드립니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/221320610480) — 2018-07-17 공지, 하루 50번 한도, 우선순위 기준, 처리 결과 분류. 한도의 현재 값은 미확인
- [수집부터 노출까지 검색 리포트를 활용하는 방법 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/222038425526) — 2020-07-22 공지, 사이트 최적화 지표의 수집 요청 우선순위 참고
- [블로그 문서의 검색 노출 및 RSS 수집 정책 관련 안내 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/221344460692) — 2018-08-23 공지, RSS 제출을 소유 확인 사이트로 제한. 같은 날 네이버 검색 블로그 원글(221344280586)의 9월 적용 예정 문장도 대조
- [sitemaps.org, Sitemaps XML format](https://www.sitemaps.org/protocol.html) — 2026-11-29 확인, 50MB와 50,000개 한도, gzip, 인덱스 한도, URL 범위, changefreq와 priority
- [Google Search Central, Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) — 2026-11-29 확인, 50MB와 50,000개 한도, priority와 changefreq 무시
- [RSS Advisory Board, RSS 2.0 Specification](https://www.rssboard.org/rss-specification) — 2026-11-29 확인, channel 필수 요소, item 요소 조건, RFC 822 날짜 형식

## 관련 문서

- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — Google과 네이버에 같은 사이트맵을 낼 때의 공통 설정
- [[Naver-Webmaster-Tool-Setup|네이버 웹마스터도구 등록과 소유 확인]] — 요청 기능을 쓰기 위한 소유 확인
- [[Naver-IndexNow|네이버 IndexNow 연동]] — 변경 직후 URL 알림과 다른 검색엔진 공유
- [[Naver-Crawl-Request-API|네이버 수집요청 API]] — 제휴 사이트의 URL 제출
- [[Naver-Search-Reports|네이버 웹마스터도구 리포트 읽기]] — 요청 뒤 수집과 색인 결과 확인
- [[Naver-Search-Display-and-Removal|네이버 웹 검색 미노출, 표시 정보와 검색 제외]] — 검색 제외 요청
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — robots.txt의 Sitemap 줄과 수집 허용
- [[NextJS-App-Crawler-Files|manifest, robots와 sitemap]] — Next.js에서 사이트맵을 만들고 나누는 방법
