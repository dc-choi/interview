---
tags: [business, marketing, seo, naver, structured-data, video]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Video Search Collection", "네이버 동영상 검색 수집 신청", "네이버 동영상 제휴", "네이버 동영상 검색 노출 조건"]
---

# 네이버 동영상 검색 수집 신청

네이버 동영상 검색은 네이버 동영상 서비스의 영상뿐 아니라 수집한 외부 서비스의 영상도 검색 결과로 보여 준다. 외부 사이트의 영상을 노출하려면 영상과 채널 페이지에 JSON-LD를 작성하고, 제휴 제안을 신청하고, 수집 요청 API로 URL을 보낸다. 네이버 서치어드바이저 동영상 검색 가이드(2026-11-29 확인)를 기준으로 정리했다. 속성 표와 샘플은 [[Naver-Video-Search-Data-Format|네이버 동영상 검색 데이터 형식]]에, 다른 타입과 공통인 조건은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

## 다른 구조화된 데이터와 다른 점

| 구분 | 동영상 검색 | 다른 타입 가이드 |
|---|---|---|
| 형식 | JSON-LD만 | Microdata나 JSON-LD 권장, 예시는 둘 다 제공 |
| 한 페이지의 타입 | 최상위 VideoObject 또는 Person 1개. 같은 페이지의 다른 타입 JSON-LD(TVSeries, BreadcrumbList 등)는 수집에 쓰지 않는다 | 2개 이상의 타입을 조합할 수 있다 |
| 반영 경로 | 제휴 제안 신청, 검토와 테스트, 수집 요청 API로 URL Push | 검색로봇이 자동으로 수집 |
| 속성 | schema.org 속성에 네이버 확장 속성(`cid` 등)을 더한다 | 속성 표가 schema.org 속성으로만 이뤄진다 |

## 데이터와 페이지 구성

- 데이터는 Video와 Channel 두 유형이다. Video는 개별 영상 상세 페이지이고 최상위 `@type`이 VideoObject, Channel은 채널 페이지이고 최상위 `@type`이 Person이다.
- Video 문서의 채널 정보는 `creator`(Person) 안에 쓴다. `creator.name`은 채널 이름, `creator.url`은 채널 페이지 URL이며 Channel 문서의 `name`, `url`과 같은 값이다. 채널 ID `cid`도 두 문서에서 같은 값을 쓴다.
- 채널은 항상 Person으로 쓴다. 네이버 동영상 검색에서 채널은 영상을 올리는 단위를 뜻하며 방송 프로그램, 기관, 브랜드 채널도 TVSeries, Organization, ProfilePage가 아닌 Person이다.

```text
VideoObject (영상 상세 페이지)
├─ name    : 영상 제목
├─ url     : 영상 상세 페이지
├─ cid     : 채널 ID (Channel 문서의 cid와 같은 값)
└─ creator (Person)
   ├─ name : 채널 이름
   └─ url  : 채널 페이지 URL
Person (채널 페이지)
├─ name : 위 creator.name과 같은 값
├─ url  : 위 creator.url과 같은 값
└─ cid  : 위 VideoObject.cid와 같은 값
```

- 영상 상세 페이지에는 최상위 VideoObject 1개, 채널 페이지에는 최상위 Person 1개를 쓴다.
- 한 페이지에 VideoObject를 여러 개 쓰지 않는다. 재생목록과 목록 페이지는 수집 대상이 아니다.
- `@graph`로 묶지 않고 단일 객체로 쓴다.

## 수집 신청 방법

- 데이터를 작성한 뒤 [네이버 제휴제안](https://www.navercorp.com/company/partnerApply)으로 신청한다. 제휴 희망 영역은 서비스 콘텐츠 제휴, 세부 영역은 동영상콘텐츠 제휴다.
- [수집요청 API 명세 및 연동](https://searchadvisor.naver.com/guide/crawl-request-api) 가이드의 API 명세를 참고해 신청한다. 수집 요청 API를 쓰려면 서치어드바이저에서 [사이트 소유 확인](https://searchadvisor.naver.com/guide/faq-start-register)을 먼저 마쳐야 한다.
- 수집 대상 URL을 Push하면 네이버 수집 로봇이 콘텐츠 데이터를 Pull하는 방식이다.
- 제휴 신청과 schema.org 마크업 개발을 마치고 신청하면 네이버가 제휴 검토와 테스트를 지원한다.
- 데이터 갱신 주기는 빠를수록 좋지만 전체 문서 규모와 운영 상황에 맞춰 조절한다.

아래 정보는 JSON-LD에 쓰지 않고 제휴 신청 때 출처 단위 고정값으로 따로 전달한다.

| 항목 | 형식 | 설명 | 예시 |
|---|---|---|---|
| 제공처 이름 | 문자열 | 검색 결과의 출처에 노출 | NAVER |
| 제공처 URL | 문자열 URL | 검색 결과의 출처에 노출 | https://www.naver.com |
| 공식 채널 여부 | 예 또는 아니오 | 제공처의 채널이 모두 공식(방송사나 기관 운영) 채널인지. 제공처 단위로 일괄 지정하고 문서별로 구분하지 않는다 | 예 |

수집 신청 흐름은 다음 순서다.

1. 영상 상세 페이지와 채널 페이지를 준비하고 수집 로봇이 접근할 수 있는지 확인한다.
2. 각 페이지에 schema.org 규격의 JSON-LD를 작성한다.
3. 검색 결과 노출 URL, 브라우저 렌더링 URL, 구조화 데이터의 URL을 같게 맞춘다.
4. 사이트 소유 확인 뒤 수집 요청 API로 대상 URL을 Push한다.
5. 수집 뒤 구조화 데이터가 정상적으로 파싱되는지, 실제 페이지 내용과 일치하는지 검증한다.

## URL 일치와 로봇 전용 응답

- 제출 URL은 검색 결과에 노출되는 URL, 브라우저로 렌더링되는 URL, 구조화 데이터(schema.org)가 포함된 URL 세 가지가 같아야 한다. `url`은 https인데 og:url이나 canonical은 http로 섞어 쓰는 것이 가이드가 드는 실수다. 대표 URL을 정하는 일반 원칙은 [[SEO-Google-Naver-Operations#www, 기본 주소와 마지막 슬래시|Google과 네이버 SEO 운영]]에 있다.
- 구조화 데이터를 모든 사용자에게 노출하고 싶지 않으면 네이버 수집 로봇의 User-Agent로 접근할 때만 포함해 반환하도록 설정할 수 있다. 네이버 로봇을 구분하는 방법은 [검색로봇 확인 방법](https://searchadvisor.naver.com/guide/seo-basic-firewall) 가이드가 다룬다.
- [웹 콘텐츠 스팸사례](https://searchadvisor.naver.com/guide/content-abusing) 가이드는 검색 사용자에게 보여 주는 내용과 검색엔진에 전달하는 내용을 의도적으로 다르게 구성하는 경우를 클로킹으로 정의하고, 레퍼러나 브라우저의 에이전트명 등을 기준으로 특정 경로나 기기에서만 전혀 다른 내용을 보여 주는 경우도 여기에 넣는다([[Naver-Web-Spam-Policy|네이버 웹 콘텐츠 스팸 기준]]). 로봇에만 구조화 데이터를 돌려주는 응답이 이 정의와 어떻게 조정되는지는 두 가이드 모두 밝히지 않는다.
- 적용 제안: 로봇 전용 응답을 쓰더라도 동영상 가이드 체크리스트(11번)대로 JSON-LD 값을 사용자에게 보이는 페이지 내용과 일치시킨다. 이렇게 하면 클로킹으로 판정되지 않는다는 근거는 가이드에 없다.

## 수집 전환 시 고려사항

- [robots.txt 설정하기](https://searchadvisor.naver.com/guide/seo-basic-robots) 가이드를 참고해 관련 문서와 썸네일 같은 부속 페이지의 네이버 로봇 수집을 허용한다.
- 유료 영상: `offers`가 있는 영상은 유료로 보고 검색 결과에서 제외한다. 가격 값과 상관없이 `offers`가 있는지만으로 판단하므로 무료 영상에는 `offers`를 쓰지 않는다.
- 로그인이 필요한 영상: 색인이 필요하면 사전에 협의한다.
- 검색 비허용: 검색 노출이 필요 없는 문서는 [선호 URL 및 로봇 메타 태그](https://searchadvisor.naver.com/guide/markup-structure) 가이드에 따라 meta 태그에 noindex를 적용하고 재수집 Push를 요청한다.

## 수집 신청 전 검증 체크리스트

작성한 마크업은 JSON 문법 검사(가이드는 jsonformatter.curiousconcept.com을 안내)와 schema.org 검증([Schema Markup Validator](https://validator.schema.org/))으로 확인할 수 있다. 가이드는 schema.org 검증에서 네이버 확장 속성에 대한 경고는 정상이라고 한다. 2026-11-29 가이드 샘플로 시험했을 때는 확장 속성 가운데 `cid`, `mobileChannelUrl`, `adultYn`이 경고가 아닌 오류로 표시됐고, 확장 표시가 없는 채널의 `keywords`도 경고를 받았다([[Naver-Video-Search-Data-Format#schema.org 정의와 다른 점|데이터 형식의 검증 결과]]).

1. JSON 문법이 유효하고 `@context`가 `https://schema.org/`인지 확인한다.
2. 페이지마다 최상위 VideoObject(영상 상세 페이지) 또는 Person(채널 페이지)이 1개인지 확인한다.
3. 영상 제목은 `VideoObject.name`, 채널 이름은 `creator.name`에 썼는지 확인한다.
4. `creator`가 객체이고 `creator.@type`이 Person인지 확인한다.
5. `channelName`, `channelUrl`, `creatorName` 등 표에 없는 속성을 임의로 더하지 않았는지 확인한다.
6. `creator.name`, `creator.url`과 별도 Channel 문서의 `name`, `url`이 일치하는지 확인한다.
7. `cid`가 Video 문서와 Channel 문서에서 같은 값인지 확인한다.
8. 날짜가 초와 timezone까지 포함한 ISO 8601(예: `2026-07-02T09:00:00+09:00`)인지 확인한다.
9. 무료 영상에 `offers`가 없는지 확인한다.
10. 채널 페이지에 og:image가 있는지 확인한다.
11. JSON-LD의 값이 실제 페이지에서 사용자에게 보이는 내용과 일치하는지 확인한다.
12. 검색 결과 노출 URL, 브라우저 렌더링 URL, 구조화 데이터의 URL이 같은지 확인한다.
13. 수집을 원하지 않는 문서의 noindex와 로봇 접근 정책을 확인한다.
14. 수집 요청 뒤 구조화 데이터가 정상적으로 파싱되는지 확인한다.

## 고객센터와 2018 SEO 도움말이 밝힌 노출 기준

검색 고객센터의 동영상 검색 안내(2026-11-29 확인)와 그 안내에서 내려받는 2018-07 검색 가능성 최적화(SEO) 도움말 PDF가 영상이 결과에 놓이는 방식을 설명한다. PDF는 발표 시점의 설명이다.

- **노출 경로:** 네이버 동영상 서비스, 블로그, 카페에 검색 허용으로 올린 영상이 노출되고, 외부 동영상 서비스의 문서는 수집이나 제휴로 노출된다.
- **순위:** 제목, 설명, 태그 같은 문자 정보로 검색어와의 일치를 분석하고 사용자 참여와 반응을 함께 보며, 조회수 순서로 나열하지 않는다. PDF는 채널이나 동영상 서비스 같은 출처의 신뢰도도 고려하며 인기만으로 신뢰도를 판단하지 않는다고 적는다.
- **공식 채널과 주요 장면:** 검색어와 관련된 공식 채널이 있으면 채널 이름과 최신 영상을 보여 주며, 공식 여부는 당사자나 권리자가 준 자료와 공식 홈페이지, 언론 보도 같은 공개 자료로 정한다. 창작자가 등록한 챕터나 네이버 AI가 추출한 주요 장면을 보여 주고, 창작자는 증빙을 붙여 제외를 요청할 수 있으며 반영에 최대 2일이 걸린다.
- **2018 SEO 도움말의 작성 기준(발표 시점 기준):** 썸네일은 영상의 핵심 장면으로 만들고 선정적인 이미지는 피한다. 제목은 50자 이하로 중요한 키워드를 앞에 두고(당시 결과 화면의 제목 표시는 PC 9자, 모바일 16자), 외국어 제목에는 한글을 함께 쓰며 채널명을 제목에 붙이지 않는다. 설명에는 제목에 넣지 못한 정보와 관련 키워드만 쓰고, 태그는 핵심 키워드를 앞에 두어 10개 안팎으로 겹치지 않게 넣는다. 채널명은 8자 안팎으로 짓고 축약어, 음차 표기, 창작자명은 채널 키워드에 넣는다. 실시간 급상승 검색어로 비슷한 영상을 양산하거나, 지나치게 짧거나, 썸네일이나 제목과 내용이 다르거나, 제품 이미지와 전화번호만 담은 광고 영상은 어뷰징이나 저품질로 본다고 했다. 2016-05~06 네이버 검색 블로그의 동영상 연재(제목, 썸네일, 설명, 크리에이터 팁)도 같은 취지다.

## 출처

- [네이버 서치어드바이저, 동영상 검색 (Video Search)](https://searchadvisor.naver.com/guide/structured-data-video) — 2026-11-29 확인, 동영상 데이터 개요, Video와 Channel의 관계, 페이지 구성, 문서 수집 신청 방법과 흐름, 수집 전환 시 고려사항, 제휴 신청 시 제출 정보, 검증 체크리스트
- [네이버 서치어드바이저, 웹 콘텐츠 스팸사례](https://searchadvisor.naver.com/guide/content-abusing) — 2026-11-29 확인, 클로킹 정의만 대조
- [네이버 검색 고객센터, 동영상 검색 가능성 최적화 방법](https://help.naver.com/service/5626/contents/10139?lang=ko) — 2026-11-29 확인, 순위 요소와 SEO 도움말 PDF 링크. 동영상 검색 소개(10136), 노출 방법(10137), 공식채널 노출 기준(14633), 주요 장면 소개와 제외 요청(20537, 20538)도 확인
- [네이버 동영상 검색 검색 가능성 최적화(SEO) 도움말 PDF](https://csmail.naver.com/naver/download.help?seq=44582) — 2018-07 작성(파일 생성 2018-07-16), 2026-11-29 내려받아 9쪽 전체 확인
- [프롤로그, 네이버가 알려주는 동영상 검색 — 네이버 검색 공식 블로그](https://blog.naver.com/naver_search/220723124389) — 2016-05-30 공지, 연재 소개. 제목(220730059586), 썸네일(220735074096), 설명(220741919209), 크리에이터 입문자 팁(220747506352) 글도 확인
- [네이버 제휴제안](https://www.navercorp.com/company/partnerApply) — 2026-11-29 링크가 열리는지만 확인, 신청 양식의 내용은 확인하지 않음

## 관련 문서

- [[Naver-Video-Search-Data-Format|네이버 동영상 검색 데이터 형식]] — VideoObject와 채널 Person의 속성 표와 샘플
- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 다른 타입과 공통인 노출 조건과 검증
- [[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]] — robots.txt 허용, 로봇 식별과 noindex 메타 태그
- [[SEO-Google-Naver-Operations|Google과 네이버 SEO 운영]] — 소유 확인, 대표 URL, 수집과 색인 단계의 증거 구분
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
