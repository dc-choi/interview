---
tags: [business, marketing, seo, naver, api, crawling]
status: done
verified_at: 2026-11-29
category: "비즈니스&제품(Business&Product)"
aliases: ["Naver Crawl Request API", "네이버 수집요청 API", "서치어드바이저 제휴 API", "네이버 신디케이션 전환"]
---

# 네이버 수집요청 API

수집요청 API는 제휴한 사이트가 수집하거나 지울 URL 목록을 네이버에 보내는 API다. 제목과 본문을 직접 보내던 신디케이션과 달리 URL만 보내고, 검색로봇이 그 페이지를 방문해 수집한다. API로 받은 URL은 네이버 검색로봇이 수집할 전체 URL 가운데 상대적으로 높은 우선순위를 받는다.

- 2020-10 일부 사이트에 시범 운영하던 이 API를 2021-04-30 공지로 신디케이션 제휴 전체의 후속으로 정했다. 신디케이션 신규 제휴는 2021-06에 중단하고 2021-07에 수집요청 API 제휴 신청을 열며, 기존 신디케이션은 2021년까지 운영한 뒤 2022년부터 API 제휴로만 운영한다고 안내했다.
- 서치어드바이저 고객센터의 신규 페이지 수집 요청 도움말은 2026-11-29에도 요건에 맞으면 네이버 신디케이션 API로 더 빠르게 연동할 수 있다고 안내한다. 이 공지와 어긋나며, 신디케이션 종료가 실제로 이행됐는지는 확인하지 못했다.
- 신디케이션은 제목과 본문만 전달해 페이지 구조, 링크의 앵커 텍스트, 본문 이미지, schema.org 구조화 데이터 같은 정보를 쓸 수 없었다. URL만 받고 로봇이 페이지 전체를 읽게 바꾼 이유다.

## 제휴 조건과 신청

제휴는 제안을 검토해 정한다. 2021-04-30 공지와 현재 고객센터 도움말은 아래 항목 4개와 수치가 같다. 1번의 이용약관 조항은 공지에만 있고, 3번의 콘텐츠량 기준 이름은 공지가 네이버 신디케이션 기준, 도움말이 네이버 서치어드바이저 기준이다.

1. 네이버 검색이 판단하는 유해, 스팸, 어뷰징 문서를 만들지 않는 정상 사이트다(공지는 서치어드바이저 이용약관을 위반하지 않을 것을 더한다)
2. 기계적 자동 생성이 아닌 자체 콘텐츠나 이용자 콘텐츠로 운영한다
3. 네이버가 인식한 웹문서가 3만 건 이상이고, 정상적인 자체 제작 또는 이용자 콘텐츠 페이지가 하루 5천 개 수준 이상 생성되거나 수정된다
4. 사이트를 만든 뒤 6개월 이상 정상 운영했다

[네이버 제휴제안](https://www.navercorp.com/naver/proposalRegister)(2026-11-29 현재 `https://www.navercorp.com/company/partnerApply`로 넘어간다)에서 제휴 희망 사이트를 `네이버`, 제휴 구분을 `웹사이트-수집요청 API`로 골라 신청하고 담당자와 협의한다. 가이드의 양식 예시 이미지(2023-03-29 이미지) 기준으로 제휴 희망 사이트, 제휴 구분, 제목, 내용이 필수다. 내용 칸에는 필수 사항을 적지 않으면 검토가 늦어지거나 반려될 수 있다는 안내, 수집요청 API 제휴 기준 공지를 먼저 확인하라는 안내와 `1) 제휴 신청 배경`으로 시작하는 작성 틀이 들어 있다. 특허 출원하지 않은 기술은 핵심 기술의 상세 설명을 빼고 쓰라고 하며, 제안서 파일은 50MB 이하의 PDF, DOC, DOCX, PPT, PPTX, HWP, GUL, GIF, JPG, PNG, ZIP, TXT, MP3만 첨부할 수 있다. 기준에 못 미치는 사이트는 웹마스터도구의 수집 요청과 사이트맵, IndexNow를 쓴다([[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]], [[Naver-IndexNow|네이버 IndexNow 연동]]).

## 호출 전에 맞출 조건

- **소유 확인:** 웹마스터도구에서 소유 확인한 사이트만 처리하며, 소유 미확인 사이트에 대한 요청은 오류다. URL scheme, www 유무, port가 다르면 별개 사이트이므로 소유 확인한 사이트와 요청 URL이 정확히 같아야 한다([[Naver-Webmaster-Tool-Setup|네이버 웹마스터도구 등록과 소유 확인]]).
- **robots.txt:** 요청 URL은 네이버 검색로봇이 수집할 수 있어야 한다([[Naver-Robots-and-Crawler-Access|네이버 검색로봇 접근]]).
- **인증:** 제휴 사용자는 웹마스터도구의 도구 설정(제휴 API)에서 제휴 여부와 accessToken을 본다. 모든 호출의 `Authorization` 헤더에 `Bearer <accessToken>`을 넣는다. 도구 설정 화면의 예시 이미지(2020-09-14 이미지) 기준으로, 제휴 API 메뉴에는 신디케이션 API와 수집요청 API의 제휴 검토 결과가 각각 ON, OFF로 표시되고(담당자가 검토해 제휴가 진행되면 ON), API 인증키 칸 아래에 토큰 타입은 bearer만 지원하며 토큰이 유출되면 개인 정보가 노출될 수 있다는 주의와 재발급 버튼이 있다. 같은 화면은 수집요청 API를 제휴된 일부 사이트에 시범 운영한다고 적어 그 시점의 화면으로 본다.
- **랜딩 페이지 URL:** 사용자가 브라우저에서 보는 URL로 요청한다. 요청 URL이 리다이렉트되거나 보이는 URL과 다르면 수집이 늦거나 실패하고 `업데이트 실패`로 집계된다.
- **대표 URL:** 내용이 같은 URL은 대표 하나만 보낸다. 여러 개를 보내면 중복 문서가 수집되고 원하지 않는 URL이 대표가 될 수 있다. canonical, 리다이렉트나 URL 정리로 하나로 모은다([[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL과 리다이렉트]]).
- **TLS:** TLS 1.2 이상으로 접속한다. 2025-09-29(한국 시간)부터 TLS 1.0, 1.1 호출은 차단된다. 공지 기준으로 Java 6 이하는 TLS 1.2를 지원하지 않고, Java 7은 지원하지만 추가 설정이 필요하며(기본은 TLS 1.0), Java 8 이상은 기본 지원한다. .NET Framework는 Windows와 프레임워크 버전에 따라 TLS 1.0, 1.1로 호출할 수 있고, OpenSSL에 의존하는 환경은 1.0.1 이상이어야 한다.

```text
좋은 요청: 요청 URL http://www.your-site.com/1 → 수집 완료 URL http://www.your-site.com/1
나쁜 요청: 요청 URL http://www.your-site.com/1 → 302 → 수집 완료 URL http://www.redirect-site.com/1

1~4가 같은 문서라면 불필요한 쿼리를 정리한 1번만 요청한다.
1. http://www.your-site.com/dir?id=1
2. http://www.your-site.com/dir?id=1&type=
3. http://www.your-site.com/dir?id=1&type=&sort=
4. http://www.your-site.com/dir?id=1&type=&sort=&key=1
```

## 엔드포인트와 요청 본문

| API | 주소 | 용도 |
|---|---|---|
| url submit | `https://apis.naver.com/searchadvisor/crawl-request/submit.json` | 수집과 삭제 URL 목록 제출 |
| url verify | `https://apis.naver.com/searchadvisor/crawl-request/verify.json` | submit에 보낼 본문의 문법 검증 |

두 API 모두 같은 JSON 본문을 POST로 받는다.

```json
{
  "urls": [
    { "url": "http://www.your-site.com/article-1", "type": "update" },
    { "url": "http://www.your-site.com/article-3", "type": "delete" }
  ]
}
```

- `urls`에는 최대 1,000개를 담고 본문은 최대 2MB다.
- `type`이 `update`면 검색로봇이 방문해 수집한다. `delete`는 네이버 수집 저장소의 URL 정보를 지우며 로봇이 방문하지 않는다.
- 같은 URL이 update와 delete에 모두 있으면 delete가 우선한다. 제휴된 사이트의 URL만 처리한다.
- **일일 한도:** submit 횟수는 제휴처별로 하루 단위로 제한되고 본문의 URL 개수만큼 차감된다. 요청량 초과(1005)를 받은 뒤 요청한 URL은 수집되지 않고 버려진다. 한도 값은 제휴별로 부여되어 가이드에 공개되지 않았다.
- **분산 호출:** 한 번에 많은 URL을 보내면 검색로봇 방문이 일시적으로 늘어 사이트 트래픽에 영향을 준다. URL 수와 호출 시점을 나눈다.

```bash
curl -v -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" \
  -XPOST https://apis.naver.com/searchadvisor/crawl-request/submit.json \
  -d '{"urls":[{"url":"http://www.your-site.com/article-1","type":"update"},{"url":"http://www.your-site.com/article-4","type":"delete"}]}'
```

verify는 주소만 `verify.json`으로 바꿔 같은 본문을 보낸다. 가이드에는 Python(requests), Java(RestTemplate), PHP(curl) 예시도 있다. Python 예시는 Python 2의 `print` 문이라 Python 3에서는 `print(response.status_code)`처럼 고쳐 쓴다.

## 응답 코드

| HTTP | 코드 | 메시지 | 의미 |
|---|---|---|---|
| 200 | 000 | Success | 전송 성공 |
| 400 | 061 | Malformed url | 잘못된 형식의 호출 URL |
| 400 | 063 | Malformed encoding | 잘못된 형식의 인코딩 문자 |
| 400 | 1001 | Invalid parameter exists in header | 요청 파라미터가 유효하지 않음 |
| 400 | 1002 | Invalid payload. It could not be parsed | payload 형식이 유효하지 않음 |
| 401 | 024 | Authentication failed | 인증 실패 |
| 401 | 028 | Authentication header not exists | OAuth 헤더가 없음 |
| 401 | 029 | Auth Authentication failed | Authorization 값을 확인할 수 없음 |
| 401 | 1003 | Unowned site. Verify site owner at searchadvisor.naver.com | 소유 확인이 안 된 사이트 |
| 401 | 1004 | Invalid alliance. Apply for alliance user at searchadvisor.naver.com | 제휴된 사이트가 아님 |
| 402 | 1005 | Exceeding request. The number of requests has been exhausted. | 하루 요청량 초과 |
| 403 | 030 | Https protocol is required | https로 요청해야 함 |
| 403 | 071 | Unsupported return format | 지원하지 않는 리턴 포맷 |
| 404 | 051 | Api not exists | 존재하지 않는 API |
| 404 | 052 | Partner does not exists | 등록된 파트너 없음 |
| 406 | 1000 | Not found requestable URL in payload | 요청 실패 |
| 410 | 1006 | This alliance type is no longer supported. | 더 이상 지원하지 않는 제휴 형태 |
| 413 | 064 | Max post size limit 2MB exceeded. | 최대 POST 크기 2MB 초과 |
| 500 | 1030 | Server error | API 서버 오류 |
| 500 | 1031 | Back-end Server error | 내부 연동 서버 오류 |

하루 한도 초과는 429가 아니라 402로 온다. HTTP 표준(RFC 9110)에서 402는 향후 사용을 위해 예약된 코드다. 402를 재시도 대상으로 다루지 않는 클라이언트가 있을 수 있으니, 응답 본문의 `errorCode` 1005를 한도 소진으로 처리하고 다음 날까지 보내지 않는다(운영 제안).

```text
submit 성공: {"errorCode": 0, "message": "Success", "result": {"totalDeleteCount": 0, "totalUpdateCount": 1, "requestDeleteCount": 0, "requestUpdateCount": 1}}
verify 성공: {"errorCode": 0, "message": "Success", "result": "valid"}
하루 요청량 초과: {"errorCode": 1005, "message": "Exceeding request. The number of requests has been exhausted.", "result": ""}
인증 실패: {"message": "Authentication failed. (인증에 실패했습니다.)", "errorCode": "024"}
제휴 사용자가 아님(verify): {"errorCode": 1004, "message": "Invalid alliance. Apply for alliance user at searchadvisor.naver.com", "result": ""}
```

인증 실패 예시만 `errorCode`가 문자열(`"024"`)이고 나머지는 숫자다. 파서는 두 형식을 모두 받게 만든다(운영 제안).

## 오류를 점검하는 순서

고객센터 도움말이 문의 전에 확인하라고 안내하는 항목이다.

1. 웹마스터도구 > 도구 설정 > 제휴 API에서 발급받은 accessToken으로 요청했는가
2. 소유 확인한 사이트 URL로 요청했는가. URL scheme과 host가 맞고, 요청 URL이 robots.txt에서 수집 허용인가
3. 응답 코드에 맞게 요청을 고쳤는가
4. 페이지의 구조화 데이터가 JSON-LD로 작성됐는가. schema.org 검증 도구로 확인한다

그래도 오류가 이어지면 고객센터의 수집요청API 오류 문의로 접수한다.

## 제휴 API 현황 리포트

제휴 사용자에게는 웹마스터도구에 리포트 > 제휴 API 현황 메뉴가 열린다. `URL 업데이트 수` 그래프에서 submit 결과를 보고, 업데이트 실패 수치가 늘면 URL 이상이나 일시적 사이트 장애로 수집이 실패한 것이다. 이 리포트는 24시간 단위로 갱신되므로 그래프를 보고 요청량과 시점을 나눈다. 다른 리포트는 [[Naver-Search-Reports|네이버 웹마스터도구 리포트 읽기]]에서 다룬다.

## 출처

- [네이버 서치어드바이저, 수집요청 API 명세 및 연동](https://searchadvisor.naver.com/guide/crawl-request-api) — 2026-11-29 확인(문서 수정일 2026-11-04), 제휴 신청, 사전 조건, 엔드포인트, 제약, 본문 형식, 전송 예시, 응답 코드 표와 응답 예시, 제휴 API 현황 전체. 제휴제안 양식(2023-03-29 이미지)과 도구 설정 화면(2020-09-14 이미지)은 예시 이미지 기준으로 항목만 옮기고 화면의 인증키 값은 옮기지 않음
- [네이버 서치어드바이저, 지원 및 커뮤니케이션](https://searchadvisor.naver.com/support) — 2026-11-29 확인, 수집요청 API 제휴 안내와 제휴 신청 경로
- [신디케이션 제휴가 수집 요청 API 제휴로 전환됩니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/222328907036) — 2021-04-30 공지, 전환 일정과 이유, 제휴 기준 4가지
- [제휴 API 현황 리포트를 소개합니다 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/222115472900) — 2020-10-14 공지, 시범 운영 당시의 API 성격과 리포트 도입
- [TLS 1.0 / 1.1 지원 중단 안내 — 네이버 서치어드바이저 공식 블로그](https://blog.naver.com/naver_webmaster/223946559295) — 2025-07-25 공지, 2025-09-29 적용, 실행 환경별 확인 사항
- [네이버 서치어드바이저 고객센터, 수집요청API 소개](https://help.naver.com/service/30010/contents/17714?lang=ko) — 2026-11-29 확인, 제휴 기준 4항목과 수치는 공지와 같음. 이용약관 조항이 없고 3번 기준 이름이 서치어드바이저 기준
- [네이버 서치어드바이저 고객센터, 신규 페이지 수집 요청](https://help.naver.com/service/30010/contents/17620?lang=ko) — 2026-11-29 확인, 신디케이션 API 연동 안내 문장(2021 전환 공지와의 불일치)
- [네이버 서치어드바이저 고객센터, 수집요청API에 오류가 발생한 경우](https://help.naver.com/service/30010/contents/17716?lang=ko) — 2026-11-29 확인, 점검 순서와 토큰 위치
- [RFC 9110, HTTP Semantics, 15.5.3 402 Payment Required](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.3) — 2026-11-29 확인, 402가 예약된 코드임

## 관련 문서

- [[Naver-Crawl-Requests-and-Feeds|네이버 수집 요청과 RSS, 사이트맵 제출]] — 제휴가 아닌 사이트의 URL 알림 경로
- [[Naver-IndexNow|네이버 IndexNow 연동]] — key 파일로 쓰는 공개 알림 프로토콜
- [[Naver-Webmaster-Tool-Setup|네이버 웹마스터도구 등록과 소유 확인]] — API 사용 전의 소유 확인
- [[Naver-Search-Reports|네이버 웹마스터도구 리포트 읽기]] — 수집과 색인 결과 확인
- [[Naver-Redirects-and-Site-Migration|네이버 검색의 대표 URL과 리다이렉트]] — 요청할 대표 URL 고르기
- [[HTTP-Status-Code|HTTP 상태 코드]] — 표준 상태 코드의 의미
