---
tags: [security, web-attacks, business-logic, race-condition, payment]
status: done
verified_at: 2026-11-29
category: "Security - 웹 공격"
aliases: ["Business Logic Vulnerabilities", "비즈니스 로직 취약점", "Logic Flaws", "업무 로직 취약점"]
---

# 비즈니스 로직 취약점 (Business Logic Vulnerabilities)

비즈니스 로직 취약점은 애플리케이션의 설계와 구현에 있는 결함으로, 공격자가 의도하지 않은 동작을 끌어낼 수 있게 만든다. 주입처럼 특정 문법을 노리는 공격이 아니라, 정상 요청 형식을 그대로 쓰면서 개발자가 암묵적으로 가정한 업무 규칙을 깨는 공격이다. 그래서 자동 스캐너로 찾기 어렵다. AI 코딩 도구로 기능을 만들 때도 업무 규칙은 요구사항으로 명시해 확인하는 편이 안전하다는 것이 이 vault의 작업 관찰이다([[Application-Security#AI에 보안 요구사항을 체크리스트로 주입한다|AI에 보안 요구사항 주입]]).

## 깨지는 가정의 유형

| 가정 | 깨지는 방식 | 예시 |
|---|---|---|
| 사용자는 제공한 화면으로만 요청한다 | 브라우저가 보낸 뒤의 요청을 프록시로 고친다. 화면의 입력 제한과 숨긴 필드는 통제가 아니다 | 장바구니 요청의 가격을 낮춰 보내기, 가입 요청에 `role` 필드를 더하기 |
| 입력은 상식적인 범위다 | 숫자 타입이 음수를 받아들이면 차감과 가산이 뒤집힌다 | 송금액 -1000은 항상 잔액보다 작아 승인되고 방향이 거꾸로 처리될 수 있다. 수량 -1로 총액을 깎기 |
| 조건은 한 번 확인하면 계속 유지된다 | 할인 조건을 충족한 뒤 상태를 바꾼다 | 할인 기준 금액까지 상품을 담아 할인을 받은 뒤 필요 없는 상품을 빼고 주문하기 |
| 확인과 기록 사이에는 아무 일도 없다 | 확인하고 기록하기 전의 짧은 틈에 같은 요청을 동시에 보낸다(limit overrun) | 1회용 할인 코드나 기프트 카드를 여러 번 적용하기 |
| 브라우저로 돌아온 결과가 곧 결제 결과다 | 성공 리다이렉트 주소의 금액이나 성공 표시만 믿고 주문을 확정한다 | 금액을 바꾼 결제를 성공 처리하기 |

마지막 행은 결제 연동 문서의 요구로 확인할 수 있다. 토스페이먼츠 결제위젯 연동 가이드(v2)는 결제 요청 전에 `orderId`와 `amount`를 서버에 임시로 저장하고, `successUrl`로 돌아오면 쿼리 파라미터의 `amount`가 결제 요청에 쓴 금액과 같은지 반드시 확인하며 다르면 결제를 취소하고 구매자에게 알리라고 한다. 결제는 서버가 `successUrl`로 전달된 정보를 검증하고 결제 승인 API를 호출해야 완료된다. 성공 리다이렉트 도착은 승인 완료가 아니다.

## 방어 원칙

- **서버가 원장에서 다시 계산한다.** 가격, 할인, 배송비와 총액은 클라이언트 값이 아니라 서버의 상품과 쿠폰 정보로 계산하고, 클라이언트가 보낸 값은 비교 대상으로만 쓴다. 결제 금액 대조와 정수 금액 저장은 [[Payment-System-Principles|결제 시스템 원칙]]을 따른다.
- **바인딩할 필드를 허용 목록으로 정한다.** 가입과 수정 요청에서 사용자가 바꿀 수 있는 필드만 받는다. `role`, `isAdmin`, 포인트 잔액 같은 필드는 요청 본문에 있어도 무시한다. OWASP API Security Top 10의 API3(객체 속성 수준 인가 실패)에 해당한다.
- **도메인 범위를 타입과 규칙으로 막는다.** 수량은 1 이상, 금액은 0 이상과 상한, 쿠폰은 대상 상품과 최소 주문액을 서버에서 검사한다. 숫자 타입이라는 사실만으로 범위가 보장되지 않는다.
- **조건 확인과 소진을 원자적으로 묶는다.** 쿠폰 사용, 재고 차감과 1회 혜택은 확인 후 기록 사이에 틈이 없게 조건부 갱신, 유일 제약이나 락으로 처리한다. 구현 선택지는 [[Race-Condition-Patterns|경쟁 상태 패턴]]에 있다. [[Idempotency-Key|멱등 키]]는 같은 클라이언트의 재시도 중복을 없앨 뿐이며, 공격자가 서로 다른 키로 동시에 보내는 요청은 막지 못한다.
- **주문 확정은 결제사 서버 확인 뒤에 한다.** 금액 대조, 승인 API 성공, 웹훅이나 조회로 받은 상태를 근거로 주문 상태를 바꾼다.
- **업무 흐름 전체를 문서로 남긴다.** 모든 거래와 흐름의 설계 문서와 데이터 흐름을 유지하고, 각 단계가 앞 단계의 어떤 결과를 전제하는지 적는다. 개발자와 테스터가 서비스의 업무 도메인을 이해하고 사용자 행동과 다른 구성 요소의 동작을 암묵적으로 가정하지 않는 것이 핵심이다.

## 배포 전 점검 질문

1인 개발이나 외주로 만든 웹앱을 공개하기 전에 아래 요청을 직접 보내 본다. 자기 서비스나 승인받은 범위에서만 시험한다([[Application-Security#해커라는 명칭과 보안 연구의 승인 범위|승인 범위]]).

- 주문 요청의 가격, 수량(0, 음수, 매우 큰 값)과 쿠폰 코드를 바꿔 보내면 서버가 거부하는가.
- 같은 쿠폰 적용이나 포인트 사용 요청을 동시에 여러 번 보내면 한 번만 반영되는가.
- 결제창을 거치지 않고 성공 리다이렉트 주소를 직접 열거나 금액을 바꿔 열면 주문이 확정되는가.
- 가입이나 정보 수정 요청에 권한 필드를 더하면 반영되는가.
- URL의 주문 번호나 회원 번호를 바꾸면 남의 자원이 보이는가([[IDOR]]).
- 인증번호 입력을 계속 틀리면 시도 횟수가 제한되는가([[Rate-Limiting|Rate Limit]]).
- 관리자 경로가 인증 없이 열리는가, 빌드 결과나 저장소에 비밀 키가 들어 있는가([[API-Key-Exposure|API 키 노출]], [[Secret-Management|시크릿 관리]]).
- 이미지 업로드에 실행 가능한 파일을 올리면 거부되는가([[File-Upload-Security|파일 업로드 보안]]).

이 목록은 흔한 실패를 빠르게 찾는 출발점이다. 서비스마다 업무 규칙이 다르므로 목록 통과가 로직 결함이 없다는 증거는 아니다.

## 출처

- [PortSwigger Web Security Academy, Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws)
- [PortSwigger Web Security Academy, Examples of business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws/examples)
- [PortSwigger Web Security Academy, Lab: High-level logic vulnerability](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level) — 음수 수량으로 장바구니 총액을 낮추는 풀이
- [PortSwigger Web Security Academy, Race conditions](https://portswigger.net/web-security/race-conditions)
- [토스페이먼츠 개발자센터, 결제위젯 연동하기](https://docs.tosspayments.com/guides/v2/payment-widget/integration)
- [OWASP, API Security Top 10 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/)

## 관련 문서

- [[Application-Security|애플리케이션 보안과 시큐어코딩]]
- [[Payment-System-Principles|결제 시스템 원칙]]
- [[IDOR|IDOR / Broken Access Control]]
- [[Race-Condition-Patterns|경쟁 상태 패턴]]
- [[Rate-Limiting|Rate Limit 정책 설계]]
- [[File-Upload-Security|파일 업로드 보안]]
