---
tags: [palantir, foundry, security, governance]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
aliases: ["Foundry identity, 복구와 공동 책임"]
---

# Foundry identity, 복구와 공동 책임

Fully managed Foundry와 self-hosted 설치는 보안 책임이 다르다. 관리형 제품의 보안 기능이 고객 데이터의 목적 적합성, source backup이나 사용자 권한 구성을 대신하지 않는다.

## Identity와 session

고객은 IdP/SSO 계정 lifecycle과 강한 MFA를 관리한다. Named account, 적절한 session lifetime, device posture와 조건부 재인증을 결합하고 IP 위치 하나만으로 신뢰하지 않는다. Service account에는 책임자, 최소 권한, credential 저장/회전과 사용 감시가 필요하다.

공식 가이드는 MFA를 Palantir 제품의 필수 조건으로 두고, IdP에서 자체 MFA를 쓸 때 강한 방식을 요구하라고 권한다. 대략의 선호 순서는 FIDO2 호환 USB 보안 키나 CAC 스마트카드 같은 연결형 하드웨어 토큰, OTP 생성기 같은 비연결형 하드웨어 토큰, 모바일 인증 앱 같은 소프트웨어 토큰(push 알림보다 OTP 생성 방식이 낫다), 지문과 얼굴 인식 같은 생체 인증이다. SMS OTP, 이메일 OTP, 링크 클릭식 2단계 인증과 보안 질문은 강한 방식으로 보지 않는다. IdP에 필수 MFA가 없으면 제품 자체의 MFA 기능을 쓸 수 있다.

Foundry는 IdP 재인증을 강제하려고 최대 session 수명을 비교적 짧게 둔다. 탈취한 session token은 수명 동안 악용될 수 있으므로 IdP가 발급하는 token 수명도 지나치게 길게 두지 않는다. Zero Trust 원칙으로는 software 기반 machine certificate, 단일 요소 인증과 네트워크 위치 같은 약한 신호로 기기와 사용자를 믿지 않고, 필수 통제에서 예외를 두지 않으며, 민감한 resource 접근에는 최근의 강한 MFA를 요구하고, 접근 조건으로 기기 보안 또는 상태 증명을 요구하며, 비정상 로그인과 활동에는 재인증을 요구한다. 구체적인 조건부 접근 기능은 사용하는 IdP 문서에서 확인한다.

Service account는 넓은 권한을 갖는 경우가 많고 일반 계정보다 허술하게 관리되기 쉬워 공격 대상이 된다. 여러 사람이 공유하거나, MFA가 없거나, 퇴사자가 생겨도 credential을 바꾸지 않거나, script와 앱에 credential을 하드코딩하는 경우가 흔한 함정이다. 계정마다 문서와 이름 있는 책임자를 두고 주기적으로 적정성을 검토하며, IdP에서 지정 IP에서만 인증하게 하고, 가능하면 MFA를 요구한다. Credential은 PAM(privileged access management) 솔루션에 두고 꺼낼 때 여러 사람의 승인을 요구하며, 팀 변경과 퇴사에 맞춰 회전하고 로그인과 행동을 감시한다. Audit log는 고객이 직접 수집하고 감시하라고 권한다.

Central Auth는 Palantir 정보보안팀이 관리하는 Microsoft Entra ID 기반 IdP로, 자체 IdP가 없거나 아직 Foundry와 연동하지 못한 고객을 위한 대안이다. 설치에는 SAML Multipass realm으로 붙을 수 있다. Provision/deprovision을 Palantir가 맡더라도 group/marking 등 플랫폼 권한은 고객이 관리한다. 계정에는 강한 비밀번호와 강한 MFA가 필요하고, 의심스러운 로그인이나 행동에는 재인증을 요구할 수 있으며, 30일 넘게 쓰지 않은 계정은 통지 없이 비활성화될 수 있다고 설명한다. 이용 가능 여부는 Palantir 담당자를 통해 확인한다.

Emulation mode(Beta)는 기존 group/marking의 subset으로 session을 제한해 시험한다. Organization과 user attribute는 바꾸지 않으므로 임의의 다른 사용자를 완전히 impersonate하는 기능이 아니다. 빈 group 선택도 가능하며 inherited group/marking이 남을 수 있다.

## Token과 유출

User token은 사용자 문맥의 platform API 권한과 TTL을 갖지만 다른 user token을 만들 수 없다. 생성에는 session token이 필요하다. Session cookie의 기본 TTL 설명은 16시간이며 이것을 모든 정책/환경의 고정값으로 확대하지 않는다.

Data connector deployment archive에도 인증 material이 포함될 수 있고 agent에 source credential이 로컬 저장될 수 있다. Token을 script/명령행 인자/버전 관리에 넣지 않고 storage와 rotation 범위를 정한다. 유출 시 revoke와 incident 대응을 함께 수행한다.

GitHub 공개 repo 유출 감지 서비스는 자동 revoke를 시도하지만 설치가 네트워크에서 닿지 않으면 실패할 수 있고 알림을 보장하지 않는다. 자동 서비스가 있으므로 유출 대응이 완료되었다고 판단하지 않는다.

## HA와 backup

Fully managed cloud는 한 region의 여러 AZ active-active로 single-node/AZ 장애를 견디도록 구성한다. Region 전체 재해, 모든 운영 오삭제와 무중단 성능을 같은 보장으로 확장하지 않는다. 잘못된 삭제/손상도 replica에 전파될 수 있어 HA와 backup이 모두 필요하다.

Rescue backup은 catalog/Ontology metadata, object edits, code/app configuration 등의 platform state를 보호하고 기본 retention은 7일이며 요청으로 변경할 수 있다. 이 DB metadata backup이 object storage의 모든 customer file을 포함하는 것은 아니다. 해당 파일은 cloud-native durability/versioning 등 별도 수단으로 보호하며 고객 source system의 integrity/backup은 고객 책임이다.

Self-hosted는 physical/network isolation, storage encryption, egress allowlist, bastion/MFA, patching, host monitoring과 encrypted/offline backup을 고객 환경에서 검토한다. 공식 가이드의 TLS/patch interval 수치는 2026-10-16 제품 권고 범위이며 별도 일반 보안 표준을 검증한 문서는 아니다. Apollo 연결 여부에 따라 업데이트 책임도 달라진다.

## 파일, dependency와 대응

Foundry upload는 실행 격리 등을 제공하지만 위험 확장자를 blanket 차단하거나 모든 파일이 malware-free라고 보장하지 않는다. 고객 endpoint/network antimalware와 browser 보호를 함께 사용한다.

Palantir가 공통 package의 패치를 제공해도 user-authored dependency version 관리는 고객 책임이다. 극단적 취약점 대응은 breaking upgrade가 사전 통지 없이 적용될 수 있다. Hosted CIRT 모니터링과 고객의 업무 문맥 audit를 함께 운용한다.

진행 중 incident는 담당 지원 경로로 즉시 전달하고, 제품 취약점은 범위/재현 정보를 정리해 공식 disclosure 경로를 사용한다. 실제 token, account, backup 또는 통신을 변경하거나 대응 성공을 검증한 것은 아니다.

## 출처

- [Palantir Security, disaster-recovery](https://www.palantir.com/docs/foundry/security/disaster-recovery)
- [Palantir Security, emulation-mode](https://www.palantir.com/docs/foundry/security/emulation-mode)
- [Palantir Security, monitor-for-vulnerabilities](https://www.palantir.com/docs/foundry/security/monitor-for-vulnerabilities)
- [Palantir Security, protect-data-connector-installation](https://www.palantir.com/docs/foundry/security/protect-data-connector-installation)
- [Palantir Security, protect-foundry-installation](https://www.palantir.com/docs/foundry/security/protect-foundry-installation)
- [Palantir Security, protect-malicious-files](https://www.palantir.com/docs/foundry/security/protect-malicious-files)
- [Palantir Security, protect-phishing](https://www.palantir.com/docs/foundry/security/protect-phishing)
- [Palantir Security, protect-tokens-api-keys](https://www.palantir.com/docs/foundry/security/protect-tokens-api-keys)
- [Palantir Security, report-security-concerns](https://www.palantir.com/docs/foundry/security/report-security-concerns)
- [Palantir Security, shared-security-responsibility-model](https://www.palantir.com/docs/foundry/security/shared-security-responsibility-model)
- [Palantir Security, single-sign-on-security](https://www.palantir.com/docs/foundry/security/single-sign-on-security)

## 관련 문서

- [[Palantir-Security-Governance]]
- [[Palantir-Security-Control-Propagation|Foundry 접근 제어의 전파와 읽기 경계]]
- [[Palantir-Security-Projects-Roles-and-Collaboration|Foundry Project, role과 조직 경계]]
- [[Palantir-Security-Audit-Schema-and-Delivery|Foundry audit schema, 전달과 증거 해석]]
- [[Palantir-Security-Privacy-Downloads-and-Justification|Foundry 데이터 최소화, 다운로드와 정당화]]
- [[Palantir-Security-Code-Scanning-Contracts|Foundry code scanning의 규칙과 검증 범위]]
