---
tags: [business, marketing, seo, naver, structured-data, video]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Video Search Data Format", "네이버 동영상 검색 데이터 형식", "네이버 VideoObject", "네이버 동영상 채널 Person 마크업"]
---

# 네이버 동영상 검색 데이터 형식

네이버 동영상 검색에 외부 영상을 노출하려면 영상 상세 페이지에 VideoObject를, 채널 페이지에 Person을 JSON-LD로 작성한다. 네이버 서치어드바이저 동영상 검색 가이드(2026-11-29 확인)의 속성 표를 옮기고 schema.org 30.1 어휘, Schema Markup Validator 시험 결과와 대조했다. 제휴 신청, 수집 흐름과 노출 조건은 [[Naver-Video-Search-Collection|네이버 동영상 검색 수집 신청]]에, 다른 타입과 공통인 조건은 [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]]에 있다.

## 작성 원칙

- 표의 JSON-LD 위치 열에 적힌 이름 그대로 쓴다. 표에 없는 속성(예: `channelName`, `channelUrl`)을 만들어 넣지 않는다.
- `[네이버 확장]` 속성(`cid`, `mobileUrl`, `mobileChannelUrl`, 채널의 `adultYn`)은 schema.org 표준이 아니다. 이름을 바꾸거나 `identifier`, `additionalProperty` 같은 다른 속성으로 옮기지 말고 표의 위치에 그대로 쓴다.
- 채널 이름과 URL은 `creator`(Person) 객체 안에 쓴다. 바깥 `name`은 영상 제목이다.
- 반대로 `cid`, `mobileUrl`, `mobileChannelUrl`은 VideoObject 최상위에 쓰는 확장 속성이라 `creator` 안에 넣지 않는다.
- 필수 구분은 필수, 조건부(설명의 조건에 해당하면 필수), 선택이다.
- 검수에서는 `creator`가 객체인지, `creator.@type`이 Person인지, 채널 이름과 URL이 각각 `creator.name`, `creator.url`에 있는지 확인한다.

## Video (VideoObject)

| JSON-LD 위치 | 항목 | 필수 | 형식과 조건 |
|---|---|---|---|
| `@type` | 문서 타입 | 필수 | 고정값 `VideoObject`. 영상 상세 페이지를 나타낸다 |
| `name` | 영상 제목 | 필수 | 영상 제목만 쓰고 사이트명, 서비스명 접미사(예: `\| NAVER`)는 붙이지 않는다. 회차가 제목의 일부면 포함할 수 있다. 검색 결과 제목으로 노출 |
| `description` | 영상 설명 | 필수 | 영상 페이지에서 사용자가 볼 수 있는 설명과 일치해야 한다 |
| `url` | 영상 URL(PC) | 필수 | 검색 노출 URL, 브라우저 렌더링 URL, 구조화 데이터 URL과 같아야 한다 |
| `thumbnailUrl` | 대표 썸네일 | 필수 | 문자열 URL을 권장하고 배열이면 첫 번째 값을 쓴다. 값이 없으면 페이지의 og:image를 대신 쓴다 |
| `uploadDate` | 업로드 일시 | 필수 | 초와 timezone을 포함한 ISO 8601(`YYYY-MM-DDThh:mm:ss+09:00` 또는 `Z`로 끝나는 형식). 사이트에 영상이 게시된 시각이며 검색 결과에 노출 |
| `duration` | 재생 시간 | 필수 | ISO 8601 기간. 전체 재생 시간이며 시간 단위 `H`를 포함할 수 있다 |
| `cid` [네이버 확장] | 채널 ID | 필수 | 제공처 안에서 채널마다 고유하고 바뀌지 않는 ID(채널 URL 경로의 ID 권장). Channel 문서의 `cid`와 같은 값 |
| `creator.@type` | 채널 정보 타입 | 필수 | 고정값 `Person`. 방송사와 기관 채널도 Organization이 아닌 Person |
| `creator.name` | 채널 이름 | 필수 | 채널(프로그램) 이름만. Channel 문서의 `name`과 같은 값이며 검색 결과에 채널로 노출 |
| `creator.url` | 채널 URL(PC) | 필수 | 채널을 보여 주는 별도 페이지 URL. Channel 문서의 `url`과 같은 값 |
| `contentRating` | 시청 등급 | 조건부 | `"12+"`, `"15+"`, `"18+"`만 허용. 시청 연령 제한이 있으면 필수이고 생략하면 전체관람가로 처리. `"18+"`는 성인 콘텐츠로 처리하며 국내 청소년관람불가 등급도 `"18+"`로 쓴다. `0`, `1` 같은 flag 값이나 다른 표기는 쓰지 않는다 |
| `offers` | 유료 정보 | 조건부 | Offer(`price`, `priceCurrency`, `availability`) 객체 또는 배열. 유료 영상에만 쓴다. 있으면 유료로 보고 검색 결과에서 제외하며, 가격과 availability 값과 상관없이 있는지만으로 판단하므로 무료 영상에는 0원 offer도 쓰지 않는다. 단건과 이용권처럼 여러 개면 배열 |
| `mobileUrl` [네이버 확장] | 모바일 영상 URL | 선택 | 별도 모바일 페이지가 있을 때 쓴다. 생략하면 PC URL로 처리 |
| `mobileChannelUrl` [네이버 확장] | 모바일 채널 URL | 선택 | 별도 모바일 채널 페이지가 있을 때 쓴다. 생략하면 PC URL로 처리 |
| `keywords` | 키워드 | 선택 | 쉼표로 구분한 문자열 또는 문자열 배열. 영상을 잘 설명하는 키워드를 중요도 순으로 |
| `width`, `height` | 영상 가로, 세로 크기 | 선택 | 숫자(px). 세로형 영상 구분용이며 필요 없으면 생략 |
| `additionalType` | 카테고리 | 선택 | 정해진 코드가 없는 자유 문자열. 채널 문서의 카테고리와 같은 체계 권장 |
| `interactionStatistic[].userInteractionCount` | 조회수, 좋아요 수, 댓글 수 | 선택 | 숫자. `interactionType.@type`을 각각 `http://schema.org/WatchAction`, `LikeAction`, `CommentAction`으로 쓰고 `interactionType`은 반드시 객체(`{"@type": ...}`)로 쓴다. 문자열 IRI 형태는 쓰지 않는다. 랭킹 참고용 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "VideoObject",
  "name": "여름 캠핑 브이로그 1화",
  "description": "첫 캠핑지에 도착해 텐트를 치는 과정을 담았습니다.",
  "url": "https://example.com/videos/1001",
  "mobileUrl": "https://m.example.com/videos/1001",
  "thumbnailUrl": "https://example.com/thumb/1001.jpg",
  "uploadDate": "2026-07-02T09:00:00+09:00",
  "duration": "PT29M5S",
  "contentRating": "15+",
  "cid": "minsu",
  "mobileChannelUrl": "https://m.example.com/channels/minsu",
  "creator": {
    "@type": "Person",
    "name": "캠핑하는 민수",
    "url": "https://example.com/channels/minsu"
  },
  "keywords": "캠핑, 브이로그, 텐트",
  "width": 1920,
  "height": 1080,
  "additionalType": "travel",
  "interactionStatistic": [
    { "@type": "InteractionCounter", "interactionType": { "@type": "http://schema.org/WatchAction" }, "userInteractionCount": 1000 },
    { "@type": "InteractionCounter", "interactionType": { "@type": "http://schema.org/LikeAction" }, "userInteractionCount": 100 },
    { "@type": "InteractionCounter", "interactionType": { "@type": "http://schema.org/CommentAction" }, "userInteractionCount": 10 }
  ]
}
</script>
```

위 샘플에 아래 `offers`만 더하면 유료 영상이 되어 검색 결과에서 제외된다.

```json
{
  "offers": [
    { "@type": "Offer", "price": "2200", "priceCurrency": "KRW", "availability": "https://schema.org/InStock" },
    { "@type": "Offer", "price": "9900", "priceCurrency": "KRW", "availability": "https://schema.org/InStock" }
  ]
}
```

## Channel (Person)

채널 페이지에는 JSON-LD와 함께 `<meta property="og:image" content="...">`도 작성한다.

| JSON-LD 위치 | 항목 | 필수 | 형식과 조건 |
|---|---|---|---|
| `@type` | 문서 타입 | 필수 | 고정값 `Person`. 방송 프로그램, 기관, 브랜드 채널도 반드시 Person(TVSeries, Organization, ProfilePage 아님) |
| `name` | 채널 이름 | 필수 | 채널 이름만 쓰고 사이트명, 서비스명 접미사는 붙이지 않는다. Video의 `creator.name`과 같은 값 |
| `url` | 채널 URL(PC) | 필수 | 채널 페이지 URL. Video의 `creator.url`과 같은 값 |
| `cid` [네이버 확장] | 채널 ID | 필수 | 제공처 안에서 채널마다 고유하고 바뀌지 않는 ID. Video의 `cid`와 같은 값 |
| `description` | 채널 설명 | 필수 | 채널 소개 |
| `mainEntityOfPage.dateCreated` | 채널 생성일 | 필수 | `mainEntityOfPage.@type`은 `CreativeWork`. 초와 timezone을 포함한 ISO 8601이며 하나라도 빠지면 날짜가 인식되지 않는다 |
| `mainEntityOfPage.dateModified` | 채널 정보 수정일 | 필수 | 형식 조건은 생성일과 같다 |
| `adultYn` [네이버 확장] | 성인 채널 여부 | 조건부 | 최상위에 문자열 `"1"`(성인) 또는 `"0"`(비성인). 성인 채널은 `"1"` 필수이고 생략하면 비성인으로 처리. `identifier`(PropertyValue) 안에 쓰면 인식되지 않는다 |
| `keywords` | 키워드 | 선택 | 쉼표로 구분한 문자열 또는 문자열 배열. 중요도 순 |
| `additionalType` | 카테고리 | 선택 | 자유 문자열. 검색 결과의 채널 장르로 쓰인다 |
| `interactionStatistic[].userInteractionCount` | 구독자 수 | 선택 | 숫자. `interactionType.@type`은 `http://schema.org/FollowAction`이고 `interactionType`은 객체로 쓴다 |

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Person",
  "name": "캠핑하는 민수",
  "url": "https://example.com/channels/minsu",
  "cid": "minsu",
  "description": "주말마다 전국 캠핑장을 다니는 캠핑 채널입니다.",
  "mainEntityOfPage": {
    "@type": "CreativeWork",
    "dateCreated": "2025-11-20T15:30:00+09:00",
    "dateModified": "2026-07-06T10:55:00+09:00"
  },
  "adultYn": "0",
  "keywords": "캠핑, 브이로그, 여행",
  "additionalType": "travel",
  "interactionStatistic": [
    { "@type": "InteractionCounter", "interactionType": { "@type": "http://schema.org/FollowAction" }, "userInteractionCount": 1000 }
  ]
}
</script>
```

## 자주 하는 실수

| 잘못된 작성 | 올바른 작성 |
|---|---|
| `creator`를 Organization(방송사)으로 작성 | `creator`는 채널을 뜻하므로 Person과 채널(프로그램) 이름, URL. 방송사 정보는 `publisher`에 쓴다 |
| `url`은 https, og:url과 canonical은 http로 섞어 씀 | 노출, 렌더링, 구조화 데이터 URL을 하나로 통일 |
| VideoObject 최상위에 `channelName`, `channelUrl` | `"creator": { "@type": "Person", "name": ..., "url": ... }` |
| 채널 `name`에 `캠핑하는 민수 \| 네이버TV` | 채널 이름만 `캠핑하는 민수` |
| 채널 문서의 `@type`이 `TVSeries` | `"@type": "Person"` |
| 채널 문서 최상위에 `createDate`, `modifyDate`를 `2025-11-20 15:30` 형식으로 씀 | `mainEntityOfPage.dateCreated`, `dateModified`를 `2025-11-20T15:30:00+09:00`처럼 초와 timezone까지 |

## schema.org 정의와 다른 점

2026-11-29 위 두 샘플을 Schema Markup Validator에 넣었다. schema.org에 없는 `cid`, `mobileChannelUrl`, `adultYn`은 오류(INVALID_PREDICATE)로, 다른 타입에만 정의된 VideoObject의 `mobileUrl`과 Person의 `keywords`는 경고(UNKNOWN_FIELD)로 표시됐고 그 밖의 지적은 없었다. 가이드는 확장 속성에 대한 경고가 정상이라고만 하는데, 시험한 검증 도구는 확장 속성 가운데 셋을 오류로 판정했다. 채널의 `keywords`는 가이드가 확장으로 표시하지 않은 속성이라 이 경고를 어떻게 볼지도 가이드에 없다. 적용 제안: 다섯 항목은 가이드 표대로 쓴 결과이므로 그대로 두고, 그 밖의 지적을 고친다.

- `mobileUrl`은 schema.org pending 영역의 속성이며 Product와 Offer에만 정의돼 있다.
- `keywords`는 CreativeWork, Event, Organization, Place, Product의 속성이고 Person에는 없다. 네이버 표는 채널의 `keywords`를 확장 속성으로 표시하지 않는다.
- `creator`의 schema.org 정의는 작품의 작성자(author와 같은 뜻)이고 값은 Organization 또는 Person이다. 네이버는 채널을 뜻하는 Person만 받는다.
- `contentRating`은 schema.org에서 Rating이나 Text(예: `MPAA PG-13`)를 받는다. 네이버는 `12+`, `15+`, `18+` 세 값만 허용한다.
- `uploadDate`는 schema.org에서 Date와 DateTime을 모두 받지만 네이버는 초와 timezone까지 있는 일시를 요구한다.
- `additionalType`의 schema.org 정의는 외부 어휘의 더 구체적인 타입을 가리키는 속성이고 값은 보통 URI이며 텍스트는 드물게 쓰라고 한다. 네이버는 자유 문자열 카테고리로 쓴다.
- `width`, `height`의 schema.org 값 범위는 Distance나 QuantitativeValue이고 네이버는 px 숫자를 쓴다. 시험한 검증 도구는 숫자 값을 지적하지 않았다.
- Person의 `mainEntityOfPage`(Thing의 속성)에 CreativeWork를 두고 `dateCreated`, `dateModified`(CreativeWork의 속성)를 쓰는 구조와 Action 하위 타입(WatchAction, LikeAction, CommentAction, FollowAction)을 객체로 넣는 `interactionType`은 schema.org상 유효하다.

## 출처

- [네이버 서치어드바이저, 동영상 검색 (Video Search)](https://searchadvisor.naver.com/guide/structured-data-video) — 2026-11-29 확인, 작성 시 유의사항, 데이터 포맷과 표 읽는 법, Video와 Channel 속성 표, 샘플, 유료 영상 예시, 자주 하는 실수, 검증 도구 안내
- [schema.org, VideoObject](https://schema.org/VideoObject) — 2026-11-29 schema.org 30.1 어휘 파일로 표의 속성마다 적용 타입과 값 범위 대조
- [schema.org, Person](https://schema.org/Person) — 같은 날 keywords, mainEntityOfPage, interactionStatistic의 적용 여부 대조
- [schema.org, mobileUrl](https://schema.org/mobileUrl) — 같은 날 pending 영역과 적용 타입(Product, Offer) 확인
- [Schema.org, Schema Markup Validator](https://validator.schema.org/) — 2026-11-29 가이드의 Video와 Channel 샘플을 넣어 오류와 경고 항목 확인

## 관련 문서

- [[Naver-Video-Search-Collection|네이버 동영상 검색 수집 신청]] — 제휴 신청, 수집 흐름, 노출 조건과 검증 체크리스트
- [[Naver-Structured-Data-Overview|네이버 구조화된 데이터 개요]] — 다른 타입과 공통인 노출 조건과 검증
- [[NextJS-Structured-Data|JSON-LD의 직렬화와 검색 구조]] — Next.js에서 JSON-LD를 넣는 방법과 escaping
- [[NextJS-App-Metadata-Images|아이콘, OG image와 ImageResponse]] — 채널 페이지의 og:image와 썸네일 대체값을 Next.js에서 만드는 방법
