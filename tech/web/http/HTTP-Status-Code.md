---
tags: [web, http, status-code, api, error-handling]
status: done
verified_at: 2026-10-01
category: "Web - HTTP"
aliases: ["HTTP 상태 코드", "HTTP Status Code", "401 vs 403", "502 vs 504"]
---

# HTTP 상태 코드

상태 코드는 서버가 요청을 해석하고 처리한 결과를 세 자리 숫자로 전달하는 HTTP 의미의 일부다. 첫 숫자로 부류를 이해하며 알 수 없는 유효 코드는 같은 부류의 x00처럼 처리한다. 예를 들어 471은 의미를 몰라도 400처럼 다룬다.

| 부류 | 의미 |
|---|---|
| 1xx | 최종 응답 전의 정보 |
| 2xx | 요청을 성공적으로 수신, 이해하고 처리 |
| 3xx | 요청 완료를 위한 추가 동작 |
| 4xx | 요청에 Client 오류가 있다고 보임 |
| 5xx | Server가 오류를 인지했거나 처리 불가 |

애플리케이션 실패를 200과 `{ "success": false }`만으로 숨기면 Cache, Proxy, 모니터링과 Client 라이브러리가 표준 의미를 활용할 수 없다. 상태 코드는 큰 부류를 나타내고 구체적인 문제는 RFC 9457 Problem Details 같은 응답 content로 보완한다.

## 2xx 성공

- `200 OK`: Method에 따른 일반 성공이다.
- `201 Created`: 하나 이상의 Resource가 생성됐다. 주 Resource의 URI를 `Location`으로 보낼 수 있다.
- `202 Accepted`: 처리를 접수했지만 아직 완료하지 않았다. 처리 상태를 조회할 Monitor URI나 결과 확인 방법을 표현에 제공한다([[Async-Job-API|비동기 작업 API]]).
- `204 No Content`: 성공했으며 응답 content가 없다. 204 응답에 content를 넣지 않는다.
- `206 Partial Content`: Range 요청의 일부 Representation을 반환한다.

### HTTP 성공과 업무 완료를 구분한다

HTTP는 응용 계층 프로토콜이다. `200 OK`는 해당 요청의 성공을 뜻하며, TCP 전송 성공만 나타내는 코드가 아니다. 다만 **상태 조회 요청의 성공과 조회한 작업의 완료는 다르다**. 결제 조회가 정상 응답했어도 결제 객체는 처리 중이거나 실패한 상태일 수 있다.

외부 API는 HTTP 상태와 문서화된 응답 계약을 함께 읽는다. 예를 들어 Stripe PaymentIntent의 `status`는 `succeeded`, `processing`, `requires_action`, `requires_payment_method` 등을 구분한다. 주문 이행은 클라이언트 화면의 성공 표시만 믿지 않고 서버에서 `payment_intent.succeeded` 웹훅을 받아 처리하는 방식이 권장된다. 이 동작은 2026-10-06 Stripe 공식 문서에서 확인했다.

- 상태 조회의 200을 결제 승인 완료로 해석하지 않는다.
- 200 안에 오류 코드를 담는 API를 연동한다면 그 계약에 따라 분기한다. 이를 모든 API가 업무 실패를 200으로 반환해야 한다는 설계 규칙으로 확대하지 않는다.
- 타임아웃으로 결과를 못 받으면 실패 확정과 구분한다. 재시도 전에 [[Idempotency|멱등성]]과 결과 조회 경로를 확인한다.

## 3xx와 Redirect

| 코드 | 지속성 | 자동 Redirect의 Method |
|---|---|---|
| `301 Moved Permanently` | 영구 | 역사적 호환 때문에 POST를 GET으로 바꿀 수 있음 |
| `302 Found` | 일시 | 역사적 호환 때문에 POST를 GET으로 바꿀 수 있음 |
| `303 See Other` | 일시 | 결과를 GET 또는 HEAD로 조회하도록 유도 |
| `307 Temporary Redirect` | 일시 | Method와 content를 바꾸면 안 됨 |
| `308 Permanent Redirect` | 영구 | Method와 content를 바꾸면 안 됨 |

POST 처리 후 303으로 결과 페이지를 GET하게 하는 PRG는 새로고침에 의한 폼 재제출을 줄인다. 중복 처리 자체는 Server의 멱등성, 제약 조건과 중복 방지 토큰으로도 막아야 한다.

`304 Not Modified`는 3xx 부류지만 다른 URI로 이동시키는 Redirect가 아니다. 조건부 GET이나 HEAD의 Representation이 바뀌지 않았음을 알리고 저장된 content 재사용을 허용하며 응답 content를 포함하지 않는다.

### Redirect 코드 고르기

브라우저는 3xx 응답의 `Location`으로 자동 재요청한다. `GET /event`가 `301`과 `Location: /new-event`를 받으면 곧바로 `GET /new-event`를 보내므로 사용자는 거의 알아채지 못한다.

- 영구(301, 308)와 일시(302, 303, 307)는 옛 URL을 대체할지를 가른다. Google 검색은 영구 redirect를 대상 URL을 대표로 삼는 신호로 쓰고 결과에 새 URL을 보이며, 일시 redirect는 그런 신호로 쓰지 않고 원래 페이지를 보인다.
- 301과 308은 heuristically cacheable이라 명시적 캐시 지시어가 없어도 브라우저가 저장해 재사용할 수 있다. 잘못 배포한 영구 redirect는 되돌리기 어려우므로 일시적 이동에 301을 쓰지 않는다.
- Fetch 표준 기준 브라우저는 301, 302를 받은 POST를 GET으로 바꾸고 본문을 버린다. 303은 GET과 HEAD 외의 Method를 GET으로 바꾸고, 307과 308은 Method와 본문을 유지한다. POST 등록 중 301을 받으면 입력이 사라지는 이유다.
- POST 처리 뒤 결과 화면으로 보내는 것처럼 GET 전환이 목적이면 303을, Method와 본문을 유지해야 하면 307(영구 이동이면 308)을 명시한다. URL 자체가 바뀌는 상황에서 POST 본문을 유지할 일은 드물어 308의 쓰임은 적다.
- 프레임워크 기본값은 대개 302다. Express `res.redirect()`, NestJS `@Redirect()`([[Controller-Response|NestJS 응답]]), Spring MVC `redirect:` 접두어가 만드는 RedirectView(`redirectHttp10Compatible`을 끄면 303)가 모두 302를 보낸다. 브라우저가 302 POST를 GET으로 바꿔 동작은 303과 비슷하지만 의도가 코드에 드러나도록 303이나 307을 명시하는 편이 낫다.

## 4xx Client 오류

- `400 Bad Request`: 잘못된 구문, framing이나 deceptive routing 등 Client 오류로 요청을 처리하지 않는다.
- `401 Unauthorized`: 대상 Resource에 유효한 인증 자격증명이 없다. 서버는 `WWW-Authenticate` challenge를 하나 이상 보내야 한다.
- `402 Payment Required`: RFC 9110에서는 향후 사용을 위해 예약한 코드다. 개별 API가 사용한다면 그 API의 계약을 확인하며, 이름만으로 표준화된 결제 실패 처리라고 가정하지 않는다.
- `403 Forbidden`: 요청을 이해했지만 수행을 거부한다. 인증된 사용자 권한 부족이 흔한 사례지만 정의가 그것으로 제한되지는 않는다. Resource 존재를 숨기려면 404를 사용할 수 있다.
- `404 Not Found`: 현재 Representation을 찾지 못했거나 존재 공개를 원하지 않는다. 영구 소멸을 안다면 410을 검토한다.
- `405 Method Not Allowed`: Method는 알려져 있지만 대상 Resource가 지원하지 않는다. 현재 허용 Method를 `Allow`에 넣어야 한다.
- `406 Not Acceptable`: proactive negotiation 조건을 만족하는 Representation이 없고 기본값도 보내지 않는다.
- `408 Request Timeout`: Server가 기다리던 완전한 요청을 받지 못해 연결을 닫으려 한다.
- `409 Conflict`: 현재 Resource 상태와 요청이 충돌한다.
- `415 Unsupported Media Type`: 요청 content 형식이나 coding을 지원하지 않는다.
- `418 (Unused)`: 1998-04-01 만우절 RFC 2324가 HTTP 남용을 풍자하며 정의한 코드가 농담으로 자주 배포되자, RFC 9110은 이 코드를 다른 용도로 할당하지 못하게 IANA 레지스트리에 예약해 두었다. 4xx 코드가 고갈되면 재할당될 수 있는 예약 상태라 표준 의미가 없으므로 API 응답 계약에 쓰지 않는다.
- `421 Misdirected Request`: 대상 URI에 권위 있는 응답을 제공할 수 없거나 제공하지 않으려는 서버로 요청이 향했다. 잔액 부족을 뜻하는 코드가 아니다.
- `422 Unprocessable Content`: 형식과 구문은 이해했지만 포함된 지시를 처리할 수 없다.
- `429 Too Many Requests`: 요청량 제한을 초과했다. 별도 RFC 6585가 정의하며 `Retry-After`를 함께 보낼 수 있다.

### 상태 코드와 공격 판단의 경계

상태 코드는 응답의 의미를 전달하지만 요청자의 의도나 방어 체계 전체를 증명하지는 않는다. 2026-10-28 RFC 9110의 402, 405 정의와 RFC 6585의 429 보안 고려사항을 대조했다. 아래 점검 순서는 이를 적용한 운영 제안이다.

- **405는 공격 확정이 아니다:** 해당 Resource가 요청 Method를 지원하지 않는다는 뜻이다. Client의 잘못된 Method 선택이나 배포 전후 API 불일치도 원인 후보로 둔다. 반복 빈도, 대상 경로와 배포 변경을 함께 확인하며, 코드 하나로 공격자나 정상 사용자를 확정하지 않는다.
- **429 부재는 제한 부재의 증거가 아니다:** RFC 6585는 대량 요청에 매번 429를 생성하는 비용 때문에 연결 종료 등 다른 조치가 적절할 수 있다고 설명한다. 실제 제한 여부는 적용 계층의 설정과 로그, 허가된 범위의 시험으로 확인한다.
- **면접과 운영 모두 조건을 묻는다:** 어떤 요청에서 어느 계층이 응답했는지, 허용 Method와 요청량 제한을 어떻게 정했는지, Client가 어떻게 처리해야 하는지를 설명한다. 특정 코드의 사용 경험만으로 조직의 품질이나 개인의 전체 역량을 단정하지 않는다.

## 5xx Server 오류

- `500 Internal Server Error`: 예기치 않은 조건으로 요청을 처리하지 못했다.
- `501 Not Implemented`: 요청에 필요한 기능을 지원하지 않는다. 모든 Resource에서 알 수 없는 Method에 적합하다.
- `502 Bad Gateway`: Gateway나 Proxy가 Upstream에서 유효하지 않은 응답을 받았다. Upstream이 죽었다고 단정할 수 없다.
- `503 Service Unavailable`: 일시적 과부하나 점검으로 현재 처리할 수 없다. `Retry-After`로 대기 시간을 제안할 수 있다.
- `504 Gateway Timeout`: Gateway나 Proxy가 필요한 Upstream 응답을 제때 받지 못했다.

5xx라는 이유만으로 자동 재시도하지 않는다. Method의 멱등성, 전체 시간 제한, backoff, jitter와 Server가 제시한 `Retry-After`를 함께 판단한다.

## 상태 코드와 헤더 확인

2026-11-18 RFC 9110, 로컬 curl 8.7.1 매뉴얼과 Chrome DevTools 문서로 대조한 내용이다.

- `curl -I URL`은 HEAD 요청을 보내 상태 줄과 헤더만 출력한다. RFC 9110은 HEAD 응답에도 GET과 같은 헤더를 보내라고 권하지만(SHOULD) `Content-Length`, `Vary`처럼 본문을 만들며 정해지는 헤더는 빠질 수 있다고 허용하므로(MAY), GET 응답 그대로를 봐야 하면 `curl -i URL`로 헤더와 본문을 함께 받는다.
- curl은 `-L`이 없으면 redirect를 따라가지 않아 첫 응답을 그대로 보여 준다. `http://`로 요청해 `301`과 `Location: https://...`가 오는지 보면 HTTPS 전환 redirect를 확인할 수 있고, `-L`을 `-i`나 `-I`와 함께 주면 거쳐 간 모든 응답의 헤더가 출력된다.
- 브라우저 개발자 도구의 Network 패널은 요청마다 Method와 Status를 보여 준다. 페이지 이동과 redirect 뒤에도 앞 요청을 남기려면 Preserve log를, 첫 방문처럼 캐시 없이 받으려면 Disable cache를 켠다. 화면에 오류 안내가 보이는 페이지도 Status 열에서 실제 코드가 404인지 200인지 확인한다.

## 출처

- 김영한 강사, [HTTP 상태코드 소개](https://www.inflearn.com/courses/lecture?courseId=326277&unitId=61370)
- 김영한 강사, [2xx 성공](https://www.inflearn.com/courses/lecture?courseId=326277&unitId=61371)
- 김영한 강사, [3xx 리다이렉션 1](https://www.inflearn.com/courses/lecture?courseId=326277&unitId=61372)
- 김영한 강사, [3xx 리다이렉션 2](https://www.inflearn.com/courses/lecture?courseId=326277&unitId=61780)
- 김영한 강사, [4xx 클라이언트 오류, 5xx 서버 오류](https://www.inflearn.com/courses/lecture?courseId=326277&unitId=61373)
- David J. Malan 강사, [Harvard CS50 (2026), HTML, CSS, JavaScript](https://www.youtube.com/watch?v=gmuTjeQUbTM&t=67927s) — YouTube freeCodeCamp.org 채널, 2026-02-05 공개, 18:52:07부터. 418과 curl, 개발자 도구 확인 절의 계기이며 사실은 아래 RFC와 문서로 대조했다.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 2324, Hyper Text Coffee Pot Control Protocol (HTCPCP/1.0)](https://www.rfc-editor.org/rfc/rfc2324.html)
- [curl, curl man page](https://curl.se/docs/manpage.html) — 2026-11-18 로컬 curl 8.7.1의 `-I`, `-i`, `-L` 설명 대조
- [Chrome for Developers, Network features reference](https://developer.chrome.com/docs/devtools/network/reference)
- [RFC 6585, Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [Stripe, Payment status updates](https://docs.stripe.com/payments/payment-intents/verifying-status)
- [WHATWG Fetch, HTTP-redirect fetch](https://fetch.spec.whatwg.org/#http-redirect-fetch)
- [Express 5.x API, Response (res.redirect)](https://expressjs.com/en/5x/api/response/)
- [Spring Framework API, UrlBasedViewResolver (setRedirectHttp10Compatible)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/view/UrlBasedViewResolver.html)
- [Google Search Central, Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)

## 관련 문서

- [[HTTP-Caching|HTTP 캐싱과 304]]
- [[Idempotency|HTTP 멱등성과 재시도]]
- [[Rate-Limiting|Rate Limiting과 429]]
- [[Auth-Method-Selection|인증 방식 선택]]
- [[Naver-HTTP-Status-and-Error-Pages|네이버 검색과 HTTP 응답 코드, 오류 페이지]]
