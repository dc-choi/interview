---
tags: [security, crypto, message-authentication-code, hmac, cmac, gmac, integrity, authentication]
status: done
verified_at: 2026-11-30
category: "Security - 암호"
aliases: ["Message Authentication Code", "MAC", "메시지 인증 코드", "HMAC", "CMAC", "GMAC"]
---

# 메시지 인증 코드 (MAC)

## 정의

메시지 인증 코드(MAC)는 송신자와 수신자가 공유한 비밀키로 메시지에 짧은 태그를 붙여, 메시지가 중간에 바뀌지 않았고(무결성) 키를 가진 쪽이 만들었는지(출처 인증)를 확인하는 대칭키 인증 기법이다. 키가 없는 제3자가 바꾼 메시지에 맞는 유효한 태그를 만드는 일은 계산상 어렵다. 다만 `t`비트 태그를 무작위로 맞힐 확률은 약 `2^-t`이므로 태그 길이가 위조 저항의 하한이 된다.

한 줄 요약: **MAC은 키 없는 해시가 못 잡는 변조를 탐지하지만, 양쪽이 같은 키를 가지므로 둘 중 누가 만들었는지는 제3자에게 증명하지 못한다. 그 증명(부인 방지)이 필요하면 전자서명이다.**

## 태그 생성과 검증 절차

1. 송신자는 키 `K`와 메시지 `m`으로 태그 `T = MAC(K, m)`을 계산한다.
2. 메시지와 태그를 함께 보낸다(`m || T`).
3. 수신자는 받은 메시지 `m'`과 같은 키로 `T' = MAC(K, m')`을 다시 계산한다.
4. 받은 `T`와 `T'`이 같으면 받아들이고, 다르면 버린다.

검증의 비교는 상수 시간으로 한다. 앞에서부터 다른 바이트를 만나면 바로 끝나는 비교는 응답 시간 차이로 태그를 한 바이트씩 맞혀 가는 공격의 단서가 된다. Node.js의 `crypto.timingSafeEqual()`이 이런 비교를 제공하며, 실제 구현 예는 [[Checksum-and-Hash#실무에서 만나는 곳|웹훅 서명 검증]]에 있다.

MAC 자체는 같은 메시지와 태그를 다시 보내는 재전송을 막지 못한다. 재전송이 문제인 곳에서는 타임스탬프, 순번이나 nonce를 메시지에 넣어 함께 인증하고, 수신자가 신선도를 검사해야 한다. 허용 시간 범위를 벗어난 타임스탬프, 이미 본 nonce, 뒤로 간 순번을 거부해야 재전송이 막힌다.

## 메시지 인증 방식 비교

| 방식 | 키 | 무엇을 확인하나 | 한계 |
|---|---|---|---|
| 해시(MDC) | 없음 | 해시값을 믿을 수 있는 경로로 받았을 때만 변조 탐지 | 공격자가 메시지와 해시를 함께 바꾸면 못 막는다 |
| 메시지 암호화 | 대칭키나 공개키 | 기밀성 | 암호화만으로는 변조를 탐지한다고 보장하지 않는다. 무결성까지 필요하면 AES-GCM 같은 AEAD를 쓴다 |
| MAC | 공유 비밀키 | 무결성과 출처 인증 | 부인 방지 불가, 키 분배 필요 |
| 전자서명 | 개인키 서명, 공개키 검증 | 무결성, 출처 인증, 부인 방지 | 공개키를 믿을 근거(PKI 등)가 필요하고 MAC보다 연산이 무겁다 |

키 없는 해시가 인증을 못 하는 이유와 체크섬, CRC와의 차이는 [[Checksum-and-Hash|체크섬과 해시]]에서 다룬다.

## MAC의 종류

### HMAC: 해시 기반

RFC 2104가 정의한 HMAC은 해시 함수 `H`와 키 `K`로 다음을 계산한다.

```text
HMAC(K, text) = H((K' XOR opad) || H((K' XOR ipad) || text))
```

- `B`는 해시 함수의 내부 블록 길이(바이트)다. RFC 2104의 예시 해시(MD5, SHA-1)는 `B = 64`다.
- 키가 `B`보다 길면 먼저 `H`로 해시하고, 짧으면 뒤에 0을 채워 `B` 바이트로 만든다(`K'`).
- `ipad`는 바이트 `0x36`을, `opad`는 바이트 `0x5C`를 `B`번 반복한 값이다.
- 안쪽 해시가 키와 메시지를 섞고, 바깥 해시가 그 결과를 다시 키로 감싼다. 해시에 키를 단순히 이어 붙이는 즉석 구성 대신 이 검증된 구성을 쓴다.

RFC 2104는 키 길이를 해시 출력 길이 `L` 바이트 이상으로 권하고, 그보다 짧은 키를 강하게 말린다. 태그를 `t`비트로 잘라 쓸 때는 `t`를 해시 출력의 절반 이상(생일 공격 한계)이면서 80비트 이상으로 권한다. HMAC의 강도는 바탕 해시 함수의 성질에 달려 있으며, 해시를 SHA-256 등으로 바꿔 끼우기 쉽다.

### CMAC: 블록 암호 기반

CMAC은 AES 같은 대칭 블록 암호로 만드는 MAC이며 NIST SP 800-38B가 정의한다. RFC 4493은 128비트 AES로 만든 AES-CMAC을 명세한다. 해시 함수 없이 블록 암호만 있는 환경(하드웨어 AES 가속기 등)에서 쓸 수 있다. NIST는 2025-04-10 계획 공지에서 SP 800-38B를 개정하기로 했다고 밝혔다.

### GMAC: GCM의 인증 전용 형태

NIST SP 800-38D는 인증 암호화 모드인 GCM과, 암호화하지 않는 데이터에 MAC을 만드는 그 특수형 GMAC을 함께 정의한다. 기밀성 없이 인증만 필요할 때 GCM 구현을 그대로 쓸 수 있다. NIST는 2024-03-06 계획 공지에서 SP 800-38D 개정을 결정했다.

## 쓰이는 곳

- **웹훅과 결제 콜백 서명**: 공유 secret과 원문 body로 HMAC-SHA256을 계산해 헤더 값과 비교한다([[Checksum-and-Hash#실무에서 만나는 곳|웹훅 서명]], [[Payment-System-Principles|결제 시스템 원칙]]).
- **JWT HS256**: RFC 7518은 HMAC SHA-256을 쓰는 `HS256`을 정의하고, 해시 출력과 같은 크기 이상의 키를 쓰도록 요구한다. 발급자와 검증자가 같은 키를 가지므로 검증하는 서비스도 토큰을 만들 수 있다. 검증만 하는 쪽이 여럿이면 비대칭 서명(RS256, ES256)을 검토한다([[JWT|JWT]]).
- **키 유도**: RFC 5869의 HKDF는 HMAC으로 추출과 확장 단계를 만든 키 유도 함수다.
- **일회용 비밀번호(HOTP, TOTP)**: RFC 4226의 HOTP는 공유 비밀과 카운터로 계산한 HMAC-SHA-1 값을 잘라 최소 6자리 숫자로 만들고, RFC 6238의 TOTP는 카운터 자리에 시간 step(기본 30초, X)을 넣는다. MAC처럼 키를 가진 쪽은 누구나 같은 코드를 만들 수 있어 증명자끼리 키를 나누면 서로를 구분할 수 없으므로, RFC 6238은 증명자마다 고유한 비밀 키를 요구한다(R5). 이 요구를 일부러 벗어나 가족이 한 비밀 키를 나눠 서로 확인하는 응용과 그 한계는 [[Targeted-Social-Engineering#가족과 지인 사칭: 공유 TOTP로 서로 확인한다|공유 TOTP]]에 있다.

## 트레이드오프

- MAC은 서명보다 빠르고 태그가 짧지만, 검증하는 모든 쪽이 비밀키를 가져야 한다. 검증자가 많을수록 키가 새는 지점과 위조할 수 있는 주체가 함께 늘어난다.
- 분쟁에서 송신자를 증명해야 하는 거래 기록, 소프트웨어 배포처럼 불특정 다수가 검증하는 경우는 서명이 맞다.

## 면접 체크포인트

- MAC이 무결성과 출처 인증은 주지만 부인 방지는 못 하는 이유
- 키 없는 해시로는 변조를 못 막는 이유와 MAC이 그 공백을 채우는 방식
- HMAC의 ipad와 opad 이중 해시 구조, 키 길이와 태그 절단 권고
- HMAC, CMAC, GMAC이 각각 바탕으로 삼는 기본 요소(해시, 블록 암호, GCM)
- 태그 비교를 상수 시간으로 하는 이유와 재전송을 따로 막아야 하는 이유
- JWT HS256과 RS256의 선택 기준

## 출처

- [IETF, RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104.html)
- [NIST, SP 800-38B: Recommendation for Block Cipher Modes of Operation: the CMAC Mode for Authentication](https://csrc.nist.gov/pubs/sp/800/38/b/upd1/final)
- [IETF, RFC 4493: The AES-CMAC Algorithm](https://www.rfc-editor.org/rfc/rfc4493.html)
- [NIST, SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [IETF, RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518.html)
- [IETF, RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869.html)
- [IETF, RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226.html) — 2026-12-01 절단과 최소 자릿수 대조
- [IETF, RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238.html) — 2026-12-01 시간 step 기본값과 증명자별 고유 키 요구 대조
- [Node.js Documentation, Crypto: crypto.timingSafeEqual(a, b)](https://nodejs.org/api/crypto.html)
- [정보관리기술사 필기 토픽 메시지 인증 코드 (MAC, HMAC) 1교시 답안 — 길리랩](https://www.youtube.com/watch?v=A9WpI81CvSU)

## 관련 문서

- [[Checksum-and-Hash|체크섬과 해시 (키 없는 요약값의 한계, 웹훅 HMAC 검증 코드)]]
- [[Public-Key-Cryptography|공개키 암호와 디지털 서명]]
- [[JWT|JWT]]
- [[TLS-Config|TLS 설정 (AEAD 스위트)]]
- [[암호(Crypto)|암호 인덱스]]
