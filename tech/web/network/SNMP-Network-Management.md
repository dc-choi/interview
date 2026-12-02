---
tags: [web, network, snmp, mib, nms, monitoring, fcaps]
status: done
verified_at: 2026-12-02
category: "Web - 네트워크"
aliases: ["SNMP", "Simple Network Management Protocol", "NMS", "네트워크 관리 시스템", "MIB", "FCAPS"]
---

# SNMP와 네트워크 관리(NMS, MIB, FCAPS)

## 정의

네트워크 관리 시스템(NMS)은 라우터, 스위치와 서버 같은 장비의 상태를 한곳에서 모아 장애를 먼저 알아채고, 추세로 용량과 증설 시점을 판단하는 시스템이다. 이를 주고받는 대표적인 표준 프로토콜이 SNMP(Simple Network Management Protocol)다.

SNMPv3 관리 프레임워크(RFC 3410)는 구성 요소를 넷으로 나눈다.

| 구성 요소 | 역할 |
|---|---|
| 관리 대상 노드 | 각 노드의 SNMP 엔티티가 관리 계측값에 원격 접근을 제공한다. 전통적으로 agent라 부른다 |
| 관리 스테이션 | 관리 애플리케이션을 가진 SNMP 엔티티가 하나 이상 있다. 흔히 manager라 부른다 |
| 관리 프로토콜 | 둘 사이에서 관리 정보를 주고받는다 |
| 관리 정보 | MIB(Management Information Base)로 정의한다 |

RFC 3411 아키텍처는 역할을 명령 생성기(command generator), 명령 응답기(command responder), 알림 발신기(notification originator), 알림 수신기(notification receiver) 같은 애플리케이션 단위로 나눈다. 명령 생성기와 알림 수신기를 가진 엔티티를 전통적으로 manager, 명령 응답기와 알림 발신기를 가진 엔티티를 agent라 부른다.

## MIB: 관리 항목을 이름 붙인 트리

MIB는 관리 대상 객체(managed object)의 정의 모음이다. SMIv2(RFC 2578)에서 객체 이름은 OBJECT IDENTIFIER, 즉 음이 아닌 정수의 순서 목록이고, 인터넷 하위 트리는 `1.3.6.1`(`iso.org.dod.internet`)에서 시작한다. `mgmt(2)` 하위가 표준 객체를 식별하며 대표 위치가 `mib-2`(`1.3.6.1.2.1`)다. 제조사 고유 객체는 `private(4).enterprises(1)` 아래에 둔다. 서로 관련된 객체는 MIB 모듈로 묶고, 모듈은 IMPORTS 바로 뒤에 `MODULE-IDENTITY`를 한 번 두며 `OBJECT-TYPE`과 `NOTIFICATION-TYPE`으로 객체와 알림을 정의한다.

OSI 관리 틀(ITU-T X.700)도 관리 대상 객체를 자원의 관리용 추상 뷰로 보고, 한 시스템 안의 관리 대상 객체와 그 속성의 집합을 MIB라 부른다. 장비에 실제로 어떤 값이 있는지는 표준 MIB와 제조사 MIB를 함께 확인해야 하며, 같은 지표라도 장비마다 객체 이름이 다를 수 있다.

## 동작: 폴링과 알림

| PDU | 방향과 용도 |
|---|---|
| GetRequest, GetNextRequest, GetBulkRequest | manager가 값을 읽는다. GetNext와 GetBulk는 OID 순서로 다음 객체를 이어 읽어 테이블을 훑는 데 쓴다 |
| SetRequest | manager가 값을 바꾼다 |
| Response | 요청에 대한 응답 |
| SNMPv2-Trap | agent가 이벤트를 먼저 알린다. 확인 응답이 없다 |
| InformRequest | 수신자가 확인 응답을 보내는 알림 |
| Report | 용도와 정확한 의미는 RFC 3416이 정의하지 않는다 |

RFC 3417은 명령 응답기가 UDP 161, 알림 수신기가 UDP 162에서 받도록 설정하라고 제안한다. 강제 번호가 아니라 관리자 설정의 기본 제안이므로 방화벽 규칙은 실제 설정과 맞춘다.

주기적으로 값을 읽는 폴링은 회선 사용률 같은 추세를 만들고, trap과 inform은 링크 다운 같은 사건을 바로 알린다. Trap은 UDP 위에서 확인 응답이 없어 유실될 수 있으므로 중요한 상태는 폴링으로도 확인하는 구성이 흔하다(운영 관례이며 표준의 요구는 아니다).

## 버전과 보안

| 버전 | 보안 |
|---|---|
| SNMPv1, SNMPv2c | 평문 community 문자열로 접근을 나눈다. RFC 3410은 평문 community 문자열에 기댄 형식적 인증만 있어 근본적으로 안전하지 않다고 보고 SNMPv3 사용을 강하게 권하며, v1과 v2 계열 RFC(1157, 1441, 1901, 1909, 1910)를 Historic으로 옮기라고 권고했다. RFC 3416은 SNMPv2c가 표준 트랙 프로토콜이 아니라고 적는다 |
| SNMPv3 | USM(RFC 3414)이 데이터 무결성, 데이터 출처 인증, 기밀성과 시각 확인에 의한 제한적 재전송 방지를 제공한다 |

USM의 최초 알고리즘은 인증 HMAC-MD5-96(필수)과 HMAC-SHA-96(권장), 암호화 CBC-DES였다. RFC 3414도 이들이 작성 당시 기준으로 충분히 안전하다고만 적는다. 이후 RFC 3826이 CFB128-AES-128 암호화를, RFC 7860이 HMAC-SHA-2 인증(SHA-256 변형 필수 구현)을 더했다. RFC 7860은 기존 알고리즘을 폐기하지 않는다. 장비가 지원하는 알고리즘을 확인해 새 구성에서는 후속 알고리즘을 고르는 편이 낫다(운영 제안). USM은 메시지 삭제나 차단, 서비스 거부와 트래픽 분석은 막지 않는다.

SNMPv3의 핵심 RFC(3411~3418)는 STD 62 인터넷 표준이다. 장비 설정 점검에서는 v1/v2c 활성 여부, 기본 community 문자열, 쓰기(Set) 권한 범위와 접근 허용 주소를 본다.

## 관리 기능 영역(FCAPS)

ITU-T X.700(1992)은 OSI 관리 요구를 다섯 기능 영역으로 나눈다. 앞 글자를 따 FCAPS라고 부른다.

| 영역 | X.700의 기능 예 |
|---|---|
| 장애(Fault) | 오류 로그 유지와 검토, 오류 감지 알림 처리, 장애 추적과 식별, 진단 시험, 장애 수정 |
| 과금(Accounting) | 자원 사용에 요금을 정하고 비용을 식별한다. 사용자에게 비용과 사용량 알림, 한도와 요금표 설정, 여러 자원을 쓴 비용 합산 |
| 구성(Configuration) | 운영 매개변수 설정, 관리 대상 객체 이름 부여, 초기화와 종료, 현재 상태 수집, 변경 통지 수신, 구성 변경 |
| 성능(Performance) | 통계 수집, 상태 이력 로그 유지와 검토, 자연과 인위 조건에서의 성능 판단 |
| 보안(Security) | 보안 서비스와 메커니즘의 생성, 삭제와 제어, 보안 정보 배포, 보안 사건 보고 |

과금 영역은 사용량을 재는 데서 끝나지 않고 비용을 사용 주체에 배분하는 근거가 된다. X.700도 각 영역의 기능 목록이 전부는 아니라고 밝힌다.

## 운영 체크포인트

- 수집보다 대응 설계가 먼저다. 감시할 핵심 장비, 지표별 임계값, 경보를 받을 담당자와 우선순위를 정하지 않으면 알림이 쌓이기만 한다(운영 제안).
- 지점 연결 끊김처럼 한 사건이 여러 장비의 경보를 동시에 만들 수 있다. 경보를 토폴로지와 함께 보면 원인 장비를 좁힐 수 있다. 장비 계층은 [[Switch-Hierarchy-and-Uplink|스위치 계층과 업링크]]를 참고한다.
- 회선 사용률은 순간값보다 추세로 판단해 증설 시점을 잡는다. 사용률과 처리량, 지연의 차이는 [[Network-Quality-Metrics|네트워크 품질 지표]]에서 다룬다.
- 감시 범위를 서버와 애플리케이션으로 넓히면 SNMP 외의 메트릭, 로그, 추적 수집과 함께 설계한다.

## 출처

- [RFC 3410, Introduction and Applicability Statements for Internet Standard Management Framework](https://www.rfc-editor.org/rfc/rfc3410)
- [RFC 3411, An Architecture for Describing Simple Network Management Protocol (SNMP) Management Frameworks](https://www.rfc-editor.org/rfc/rfc3411)
- [RFC 3414, User-based Security Model (USM) for version 3 of the Simple Network Management Protocol (SNMPv3)](https://www.rfc-editor.org/rfc/rfc3414)
- [RFC 3416, Version 2 of the Protocol Operations for the Simple Network Management Protocol (SNMP)](https://www.rfc-editor.org/rfc/rfc3416)
- [RFC 3417, Transport Mappings for the Simple Network Management Protocol (SNMP)](https://www.rfc-editor.org/rfc/rfc3417)
- [RFC 2578, Structure of Management Information Version 2 (SMIv2)](https://www.rfc-editor.org/rfc/rfc2578)
- [RFC 3826, The Advanced Encryption Standard (AES) Cipher Algorithm in the SNMP User-based Security Model](https://www.rfc-editor.org/rfc/rfc3826)
- [RFC 7860, HMAC-SHA-2 Authentication Protocols in User-Based Security Model (USM) for SNMPv3](https://www.rfc-editor.org/rfc/rfc7860)
- [ITU-T, X.700 Management framework for Open Systems Interconnection (OSI) for CCITT applications](https://www.itu.int/rec/T-REC-X.700-199209-I/en)
- [네트워크 장애, 먼저 알아챌 수 있을까? NMS 90초 이해 — 길리랩 - 실전 구현 랩](https://www.youtube.com/watch?v=UwjygFj8eDs)

## 관련 문서

- [[Network-Quality-Metrics|네트워크 품질 지표]]
- [[Switch-Hierarchy-and-Uplink|스위치 계층과 업링크]]
- [[Application-Layer-Protocols|응용 계층 프로토콜]]
- [[네트워크(Network)|네트워크 인덱스]]
