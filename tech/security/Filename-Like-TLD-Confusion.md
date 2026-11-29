---
tags: [security, dns, tld, phishing, url-parsing]
status: done
verified_at: 2026-11-29
category: "보안(Security)"
aliases: ["Filename-Like TLD Confusion", "파일 확장자형 최상위 도메인", "DNS와 파일 이름 혼동", ".zip 도메인", ".php 최상위 도메인"]
---

# 파일 이름과 겹치는 최상위 도메인의 혼동

DNS 이름 공간과 파일 이름 공간은 처음부터 겹쳤다. DNS 명세(RFC 882, 883)는 1983-11에 나왔고 `.com`을 포함한 첫 최상위 도메인은 RFC 920(1984-10)이 정했으며, 아래 측정 연구는 두 이름 공간의 중첩을 1985년부터로 적는다. `.com`은 DOS와 CP/M의 실행 파일 확장자이기도 했다. 2023년 Google Registry가 연 `.zip`, `.mov`처럼 흔한 파일 확장자와 같은 최상위 도메인(TLD)이 생기면서, 파일 이름으로 적은 문자열을 소프트웨어가 도메인으로 해석하는 혼동이 보안 쟁점이 됐다. 2026년 새 gTLD 신청 라운드에서는 `.php` 신청에 같은 우려가 제기됐다. TLD, 레지스트리와 위임의 기본 구조는 [[DNS]]에 있다.

## 위험은 주로 파일 이름이 도메인으로 해석될 때 생긴다

2026-04 arXiv에 공개된 측정 연구는 혼동의 피해가 주로 파일 이름을 DNS 이름으로 잘못 해석할 때 생기고, 반대 방향의 영향은 제한적이라고 정리한다. 앞 방향의 위협 범주로는 정보 유출, 드라이브 바이 다운로드, 브라우저 익스플로잇과 사회공학을 든다(1절, 2.1절, 표 1).

- **정보 유출**: 문서, 로그와 채팅에 적은 파일 이름이 DNS 질의나 HTTP 요청으로 나가면 그 이름이 도메인 소유자와 DNS 관측자에게 보인다. 같은 연구가 북미 한 ISP의 2024-01~10 수동 DNS 자료에서 존재하지 않는 `.zip` 이름의 질의를 살펴보니, 서명된 펌웨어 OTA 파일 이름처럼 보이는 한 이름이 약 1,592만 번 조회됐다(3.2절, 표 2).
- **사회공학과 다운로드**: 파일처럼 보이는 링크가 실제로는 외부 사이트로 이어지면 사용자는 파일을 받는다고 생각하고 다른 사람이 등록한 페이지를 연다.

## 자동 링크와 미리보기가 이름을 주소로 바꾼다

같은 연구는 2025-02~09에 `.zip` 도메인 여섯 개와 대조용 도메인 두 개로 허니팟을 운영했다. 스캐너와 자동화 트래픽을 걸러 내고 남은 HTTP 요청은 29,379건이었고 대부분은 출처를 특정하지 못했다(5.1절, 5.3절). 출처를 특정한 요청은 메신저와 검색, 미리보기 기능에서 나왔다(5.2~5.3절, 표 4).

| 출처 | 관찰 |
| --- | --- |
| Telegram | 클릭 2,391건, 미리보기 16건 |
| Messenger, Instagram | 미리보기 373건과 244건, 클릭 71건과 34건 |
| Android 검색 위젯 | 한 도메인에 1,804건 |
| Skype 미리보기 서비스 | 85건, 모두 Microsoft 네트워크에서 |
| Outlook, Gmail | 허니팟 도메인으로 온 HTTP 요청 없음 |

클라이언트 시험(4.2절)에서 시험한 앱은 모두 유효한 TLD만 자동 링크했고, 파일 확장자형 TLD를 거르는 방식은 업체마다 달랐다. `https://box[.]com@file[.]zip` 형태에서 Messenger와 Instagram은 링크를 `file.zip`으로 걸면서 미리보기는 `box.com`으로 보여 줬고, 연구진의 보고 뒤 Meta가 고쳤다.

URL의 authority는 `[ userinfo "@" ] host [ ":" port ]`이므로 `@` 앞은 사용자 정보이고 실제 호스트는 그 뒤다. RFC 3986 7.6절은 드물게 쓰이고 호스트 앞에 오는 userinfo가 믿을 만한 이름을 가리키는 것처럼 보이게 하면서 다른 호스트로 보내는 데 쓰일 수 있다고 경고한다. HTTP 명세인 RFC 9110 4.2.4절(`http`, `https` URI의 userinfo 폐기)은 규범 수준을 둘로 나눈다. 보내는 쪽은 메시지 안에서 target URI나 필드 값으로 `http`, `https` URI 참조를 만들 때 userinfo와 `@` 구분자를 생성하면 안 된다(MUST NOT). 받는 쪽은 신뢰할 수 없는 출처에서 받은 참조를 쓰기 전에 userinfo가 있는지 파싱해 그 존재를 오류로 다루는 것이 권고된다(SHOULD). 명세는 그런 userinfo가 피싱을 위해 authority를 가리는 데 쓰일 가능성이 크다고 적는다([[URI-URL-URN#URI 구성 요소|URI 구성 요소]]). 파일 확장자형 TLD는 그 뒤쪽 호스트까지 파일 이름처럼 보이게 만든다(해석).

연구는 혼동이 실제로 악용되고 있는지 판단할 자료는 없었다고 밝힌다(6.1절). 출처는 User-Agent 같은 HTTP 헤더로 추정해 위조될 수 있고, `.py`, `.md` 같은 다른 확장자형 TLD로 결과가 일반화되지 않을 수 있다.

## 사례: 2026 라운드의 .php 신청

- **신청 경과**: Automattic(WordPress.com 운영사)의 자회사가 2026 새 gTLD 라운드에서 경쟁 신청이 있던 `.vibe`를 신청했다가 대체 문자열로 적어 둔 `.php`로 바꿨다. 도메인 업계 블로그는 ICANN 기록에서 `.vibe` 신청이 2026-11-17 비활성, `.php` 신청이 활성으로 바뀌었고 `.php`에는 경쟁 신청자가 없다고 전한다.
- **제기된 반대 의견**: 같은 블로그는 2026-11-26 기준 ICANN 신청 의견 게시판(Application Comment Forum)에 반대 의견 다섯 건이 올라왔다고 전한다. 요지는 `wp-login.php`, `index.php`처럼 익숙한 파일 경로가 등록 가능한 도메인이 되어 무관한 사이트로 이어지는 기술적 충돌, 피싱과 사칭, 그리고 그 언어를 운영하지 않는 한 회사가 독립 오픈소스 생태계의 이름을 통제하는 거버넌스 문제다. 게시판이 스크립트로 렌더링돼 의견 원문은 직접 대조하지 못했다.
- **ICANN 절차(2026 신청자 안내서 4모듈)**: 누구나 신청에 의견을 낼 수 있다. ICANN이 String Confirmation Day에 의견 기간의 시작을 알리고, 그 뒤 104일 동안 받은 의견만 평가 패널이 검토한다(4.1.2.1절). 평가 기준과 관련된 의견이 평가에 영향을 줄 수 있으면 신청자에게 해명 질문을 보낸다(4.1.3절). 이의 제기는 문자열 혼동, 법적 권리, 제한적 공익, 공동체의 네 사유로만 낼 수 있고 사유마다 자격이 정해져 있으며(4.5.1절, 4.5.2절), 모든 사유의 이의 제기 기간은 String Confirmation Day 발표 뒤 104일이다(4.5.8.1절). 독립 이의제기자는 제한적 공익과 공동체 사유만 쓸 수 있고, 반대 의견이 적어도 하나 공개된 신청에만 이의를 낼 수 있다(4.5.4절, 4.1.4절).

위 측정 연구는 혼동이 널리 퍼진 것으로 확인되면 TLD 승인 절차와 기존 중첩 TLD를 다시 검토하라고 조건부로 제안할 뿐, 현재 특정 TLD의 승인 거부를 권고하지는 않는다(6절).

## 개발자와 운영자가 확인할 것

운영 제안이며 연구의 권고는 따로 표시했다.

- **자동 링크 규칙**: 채팅, 이슈 트래커와 문서 도구가 맨 이름(`report.zip`)을 링크로 바꾸는지 확인한다. 연구는 앱마다 다른 필터 대신 기본값이 안전한 표준 링크 동작과, 단기적으로 공통 TLD 차단 목록을 권한다(6절).
- **미리보기와 링크 대상의 일치**: 미리보기를 만드는 코드와 클릭 대상을 정하는 코드가 같은 URL 파서를 쓰게 하고, userinfo가 든 URL은 실제 호스트를 보여 주거나 경고한다.
- **파일 이름은 코드 서식으로**: 로그, 문서와 채팅에서 파일 이름과 경로는 코드 서식이나 상대 경로로 적어 자동 링크를 피한다.
- **이름이 바깥으로 나가는 경로**: 내부 도구가 입력 문자열을 검색이나 DNS 질의로 보내는지 확인한다. 파일 이름이 외부 DNS 질의로 새는 것도 정보 유출이다.
- **조직 단위 차단은 대가와 함께**: 보안 게이트웨이에서 파일 확장자형 TLD를 막거나 경고하면 그 TLD의 정상 사이트도 막힌다. 연구가 권한 조치는 아니며 조직이 위험과 업무 영향을 보고 정한다.
- **생태계 이름의 신청 감시**: 프로젝트나 회사 이름과 같은 TLD가 신청되면 의견 기간 안에 공식 의견을 남긴다. 공개된 반대 의견이 하나도 없으면 독립 이의제기자가 제한적 공익과 공동체 사유로 이의를 낼 수 없다(해석).

## 점검 질문

- 파일 이름이 도메인으로 해석될 때 생기는 위험 범주를 들 수 있는가?
- `https://trusted[.]example@file[.]zip`(점을 괄호로 무력화한 표기)에서 실제로 접속하는 호스트는 어디이며, 미리보기와 링크가 서로 다른 곳을 가리킬 수 있는 이유는 무엇인가?
- 허니팟 요청 대부분의 출처를 특정하지 못했다는 결과는 무엇을 말하고 무엇을 말하지 않는가?

## 출처

- [Unpacking .zip: A First Look at Domain and File Name Confusion — arXiv, Despotovic 외](https://arxiv.org/abs/2604.04805) — 2026-04-06 v1, 2026-04-07 v2. 2026-11-29 v2 HTML로 위협 범주, 수동 DNS, 허니팟과 출처별 요청, 클라이언트 시험, 한계와 권고(1~6절, 표 1~4) 대조
- [RFC 3986, Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — 2026-11-29 3.2절 authority 문법과 7.6절 Semantic Attacks 대조
- [RFC 9110, HTTP Semantics, Deprecation of userinfo in http(s) URIs](https://www.rfc-editor.org/rfc/rfc9110.html#name-deprecation-of-userinfo-in-) — 2026-11-29 4.2.4절의 송신 금지(MUST NOT, 메시지 안에서 target URI나 필드 값으로 생성할 때)와 수신 측 오류 처리 권고(SHOULD, 신뢰할 수 없는 출처에서 받은 참조) 대조
- [RFC 882, Domain Names: Concepts and Facilities](https://www.rfc-editor.org/info/rfc882) — 1983-11 발행 확인
- [RFC 920, Domain Requirements](https://www.rfc-editor.org/rfc/rfc920) — 1984-10, 첫 최상위 도메인(ARPA, GOV, EDU, COM, MIL, ORG) 목록 확인
- [ICANN, 2026 Round Applicant Guidebook, Module 4: Community Input, Objections and Appeals](https://newgtldprogram-2026-agb.icann.org/en/8-module-4-community-input-objections-and-appeals.html) — 2026-11-29 4.1절(의견의 제출, 4.1.2.1절의 기간 시작과 104일, 4.1.3절의 해명 질문)과 4.5절(이의 제기 사유, 자격, 4.5.8.1절의 기간, 4.5.4절의 독립 이의제기자) 대조
- [Objections to .php application being published on ICANN site — pub.roddie.digital](https://pub.roddie.digital/3n3aavxi6hc2g) — 2026-11-26 도메인 업계 블로그. 반대 의견 다섯 건의 요지. 의견 원문은 대조하지 못했다
- [WordPress decides the vibes are off with .vibe as it switches to .php — pub.roddie.digital](https://pub.roddie.digital/3n2mxi3upxs2o) — 2026-11-19. 신청 전환 시점과 경쟁 여부. ICANN 신청 기록 원문은 대조하지 못했다
- [Automattic의 .php 최상위 도메인 신청에 반대 의견 잇따라 — GeekNews](https://news.hada.io/topic?id=37989) — 학습 계기. 토픽 번호는 2026-11-29 목록 페이지로 식별했고, 토픽 본문은 브라우저 확인 화면이라 읽지 못해 제공 발췌만 썼다(미대조)

## 관련 문서

- [[DNS]] — TLD, 레지스트리와 레지스트라, 위임
- [[Browser-URL-Flow]] — URL 입력 뒤 이름 해석의 경로
- [[URI-URL-URN|URI, URL, URN]] — authority와 userinfo, HTTP(S) URI의 userinfo deprecated
- [[Targeted-Social-Engineering|표적형 사회공학]] — 정상 플랫폼과 링크를 거친 피싱
- [[Third-Party-Script-Compromise|서드파티 스크립트 침해]] — 오타 도메인과 만료 도메인 등록으로 공급자를 사칭하는 경로
