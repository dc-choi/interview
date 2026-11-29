---
tags: [business, marketing, seo, naver, indexnow, crawling]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver IndexNow", "네이버 IndexNow", "IndexNow 프로토콜", "IndexNow key"]
---

# 네이버 IndexNow 연동

IndexNow는 사이트 운영자가 페이지의 추가, 갱신, 삭제를 검색엔진에 직접 알리는 프로토콜이다. 검색로봇의 다음 방문을 기다리지 않고 바뀐 URL을 알릴 수 있고, 참여 검색엔진 한 곳에 보낸 URL은 다른 참여 엔진에도 공유된다. 네이버는 2023-07-25부터 `https://searchadvisor.naver.com/indexnow`로 이 알림을 받는다.

알림은 수집할 URL을 빨리 알리는 수단일 뿐이다. 네이버와 IndexNow 문서 모두 색인을 보장하지 않는다고 밝힌다. 200 응답은 URL을 받았다는 뜻이며 색인이나 노출의 증거가 아니다([[SEO-Google-Naver-Operations#소유 확인부터 실제 성과까지의 증거|단계별 증거]]).

## 서치어드바이저와의 관계

- 서치어드바이저에 사이트를 등록하지 않아도 key만 만들면 쓸 수 있다(2023-07-25 네이버 공지). 사이트 소유는 웹마스터도구의 소유 확인이 아니라 사이트에 올린 key 파일로 증명한다.
- 웹마스터도구의 수집 요청, RSS, 사이트맵 제출을 대체하지 않는다. 바뀐 URL을 빨리 알리고 다른 검색엔진에 함께 알리는 용도로 쓰고, 전체 URL 목록은 사이트맵으로 준다([[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]]).
- 알림 뒤의 수집과 색인 기준은 그대로다. 네이버 공지는 콘텐츠 가이드라인에 맞는 콘텐츠 관리를 함께 요구한다.

## 프로토콜 공통 규칙과 네이버 조건

2026-11-29 indexnow.org 문서와 네이버 가이드를 대조한 결과다.

| 항목 | IndexNow 프로토콜 | 네이버 가이드 |
|---|---|---|
| 엔드포인트 | `https://<검색엔진>/indexnow`. 공통 엔드포인트 `https://api.indexnow.org/indexnow`도 있다 | `https://searchadvisor.naver.com/indexnow` |
| key 문자 | 8~128자. 본문은 16진수라고 쓰면서 허용 문자를 a-z, A-Z, 0-9, `-`로 적는다 | 16진수에 쓰는 문자만: a-f, A-F, 0-9, `-` |
| key 파일 | UTF-8 `{key}.txt`를 루트에 두는 방식을 강하게 권장. 다른 위치는 `keyLocation`을 적는다 | 같다 |
| POST 한 번의 URL 수 | 최대 10,000개. 넘기면 실패하거나 422가 올 수 있다 | 최대 10,000개 |
| 응답 코드 | 200, 202, 400, 403, 422, 429 | 같은 코드에 500 추가 |
| 요청 수 한도 | 공개하지 않으며 엔진마다 사이트별로 정한다 | 총 요청 수 제한은 없고, 한 번에 많은 요청이 몰리면 제한한다 |
| 과거 변경 | 시작 전 변경은 소급해 보내지 않고 `lastmod`가 정확한 사이트맵으로 알린다 | 사용을 시작한 뒤 추가된 URL만 보낸다 |

key를 0-9와 a-f(또는 A-F), `-`만으로 만들면 두 규칙을 모두 만족한다. UUID 형식의 문자열이 그 예다(운영 제안).

## key 만들기와 올려두기

1. 8~128자 key를 만든다. 예: `fc1e3ad82010475381daf9846e627fdd`, `eda4094d82454ab0ad8601e3b7405a69`
2. key 값만 담은 UTF-8 텍스트 파일을 `<key>.txt`로 저장해 사이트 루트에 올린다(권장).

```text
https://www.example.com/aa2451c6c6c64105be9aeb2ae7e541b8.txt
파일 내용: aa2451c6c6c64105be9aeb2ae7e541b8
```

- **다른 디렉터리에 둘 때:** 요청마다 `keyLocation`에 파일 위치를 적는다. 그 디렉터리 아래 URL만 알릴 수 있다. `http://example.com/catalog/key12457EDd.txt`는 `http://example.com/catalog/`로 시작하는 URL에만 유효하고 다른 디렉터리의 URL 요청은 무효다. 프로토콜 예시처럼 이때는 파일 이름이 key와 달라도 된다.
- **도메인이 여럿일 때:** 도메인마다 key를 따로 쓴다. IndexNow FAQ는 하위 도메인도 별개 호스트로 보고 각각의 루트에 key 파일을 두라고 안내한다.
- **접근 조건:** 검색엔진이 key 파일을 가져와 소유를 확인하므로 로그인, 방화벽, IP 제한 없이 열려야 한다. 첫 요청은 key 확인 전이라 202가 올 수 있다(IndexNow FAQ).
- **key 교체:** 새 key 파일로 바꾸고 새 key로 제출하면 다음 제출 때 다시 확인한다(IndexNow FAQ).

indexnow.org의 참여 엔진 목록이 가리키는 네이버 `meta.json`에는 `IPs`와 `notifierIPs` 값으로 `211.249.40.0/27`이 적혀 있다. 네이버 가이드는 이 값의 용도를 설명하지 않으므로 방화벽 허용 목록을 정할 때는 [[Naver-Robots-and-Crawler-Access#요청이 네이버에서 왔는지 확인하기|네이버 검색로봇 확인 방법]]을 함께 본다.

## 갱신 요청 보내기

URL 하나는 GET으로 보낸다. `url`(필수)은 RFC 3986에 맞는 URL이어야 하며 쿼리 값으로 넣을 때는 URL 인코딩한다. `key`는 필수, `keyLocation`은 key 파일이 루트에 없을 때만 넣는다.

```http
GET https://searchadvisor.naver.com/indexnow?url=문자열&key=문자열&[keyLocation=문자열]
```

```bash
curl -i "https://searchadvisor.naver.com/indexnow?url=https%3A%2F%2Fwww.example.com%2Fproduct.html&key=aa2451c6c6c64105be9aeb2ae7e541b8"
```

여러 URL은 JSON POST로 보낸다. `host`에는 사이트 도메인을, `urlList`에는 한 번에 최대 10,000개를 담는다. `keyLocation`은 선택이다.

```http
POST /indexnow HTTP/1.1
Content-Type: application/json; charset=utf-8
Host: searchadvisor.naver.com

{
  "host": "www.example.com",
  "key": "0f26d5e892544f74b806ec5c5522e6a1",
  "keyLocation": "https://www.example.com/myIndexNowKey63638.txt",
  "urlList": [
    "https://www.example.com/url1",
    "https://www.example.com/folder/url2",
    "https://www.example.com/url3"
  ]
}
```

| 코드 | 네이버 설명 | 점검할 것 |
|---|---|---|
| 200 Success | 전송 성공 | 색인 확인은 별도로 한다 |
| 202 Accepted | URL은 받았고 key를 확인 중 | 다음 요청에서 200으로 바뀌는지 본다 |
| 400 Bad request | 잘못된 형식 | 파라미터 이름, JSON 형식, URL 인코딩 |
| 403 Forbidden | key가 유효하지 않음 | key 파일이 없거나 파일 내용이 key와 다른지 |
| 422 Unprocessable Entity | URL이 key 정보와 맞지 않음 | host에 속하지 않는 URL, 프로토콜 형식에 맞지 않는 key |
| 429 Too Many Requests | 과도하게 많은 요청 | 간격을 늘리고 `Retry-After`가 있으면 따른다 |
| 500 Server error | 서버 오류 | 잠시 뒤 다시 보낸다 |

점검할 것 열은 indexnow.org의 응답 설명과 운영 제안이다. 429 처리 방식은 [[Rate-Limiting|Rate Limit 정책 설계]]의 응답 설계와 같다.

## 언제, 얼마나 보내는가

네이버 FAQ의 답이다.

- 404, 301, 302를 돌려주게 바뀐 페이지도 알릴 수 있다. IndexNow FAQ는 410과 meta refresh 이동도 제출 대상으로 든다.
- IndexNow를 쓰기 전에 바뀐 URL은 보내지 않는다.
- 요청이 정상 수신되면 200을 돌려주지만 그 문서들의 색인을 보장하지는 않는다.

IndexNow FAQ의 권장이다. 네이버 가이드에는 없는 내용이다.

- 같은 URL은 의미 있는 변경이 있을 때만, 최소 5분 간격을 두고 다시 보낸다. 429를 받았다면 같은 URL은 최소 10분 기다린다.
- 제출한 URL은 그 사이트의 크롤링 할당량을 쓴다. 레이아웃만 바뀐 페이지는 보내지 않는다.
- 사용자 생성 콘텐츠는 단계적으로 알린다. 리뷰 20개까지는 하나마다, 100개까지는 5개마다, 1,000개까지는 10개마다 보내는 예를 든다.
- 이전이나 개편으로 사이트 전체가 바뀐 때는 전체 URL 제출도 받아들인다. 평소의 전체 목록은 사이트맵이 맡는다.
- 제출 시각, URL, 응답 코드, 재시도 여부를 기록해 반복 오류를 찾는다.

## 출처

- [네이버 서치어드바이저, IndexNow 소개](https://searchadvisor.naver.com/guide/indexnow-about) — 2026-11-29 확인, 지원 범위, 색인 비보장, 다른 검색사 공유, HTTP와 JSON API 사용
- [네이버 서치어드바이저, API Key 생성하기](https://searchadvisor.naver.com/guide/indexnow-api-key) — 2026-11-29 확인, key 생성 규칙과 예시, 루트와 다른 디렉터리 배치, 도메인별 key
- [네이버 서치어드바이저, 페이지 갱신 요청하기](https://searchadvisor.naver.com/guide/indexnow-request) — 2026-11-29 확인, GET과 POST 형식, 파라미터, 10,000개 한도, 응답 코드 표 전체
- [네이버 서치어드바이저, IndexNow - FAQ](https://searchadvisor.naver.com/guide/indexnow-faq) — 2026-11-29 확인, 요청 수 제한, 200의 의미, 다른 제출 경로와의 관계, 404, 301, 302 알림, 소급 제출
- [네이버 검색에서 IndexNow 프로토콜을 지원합니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/223165612654) — 2023-07-25 공지, 지원 시작, 서치어드바이저 등록 없이 사용, 콘텐츠 가이드라인 관리
- [IndexNow.org, Documentation](https://www.indexnow.org/documentation) — 2026-11-29 확인, key 문자 규칙, keyLocation 범위, 10,000개, 응답 코드, 참여 엔진 간 공유
- [IndexNow.org, FAQ](https://www.indexnow.org/faq) — 2026-11-29 확인, 202, 재제출 간격, 429 처리, 하위 도메인, 크롤링 할당량, 사용자 생성 콘텐츠, 엔드포인트 목록. 네이버가 연결한 한국어판(`https://www.indexnow.org/ko_kr/faq`)도 같은 내용
- [IndexNow.org, searchengines.json](https://www.indexnow.org/searchengines.json) — 2026-11-29 확인, 참여 엔진 목록과 네이버 meta.json 위치. meta.json의 IP 값 용도는 미확인

## 관련 문서

- [[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]] — 다른 알림 경로와 고르는 기준
- [[Naver-Crawl-Request-API|네이버 수집요청 API]] — 제휴 사이트용 URL 제출 API
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — key 파일과 페이지에 대한 로봇 접근
- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — 요청 접수와 색인의 구분
- [[Rate-Limiting|Rate Limit 정책 설계]] — 429와 Retry-After 처리
