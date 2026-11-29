---
tags: [infrastructure, cloud, migration, modernization, rehost, replatform, refactor, twelve-factor]
status: done
category: "인프라&클라우드(Infrastructure&Cloud)"
aliases: ["Cloud Migration Strategies", "클라우드 전환 전략", "클라우드 마이그레이션 전략", "7 Rs", "Rehost Replatform Refactor"]
verified_at: 2026-09-30
---

# 클라우드 전환 전략

클라우드 전환은 마이크로서비스 전환과 같은 말이 아니다. workload마다 어디로 옮기고 애플리케이션을 어디까지 바꿀지를 정하는 일이며, 모놀리스도 VM 이전, container화, managed service와 CI/CD 도입만으로 배포 속도와 탄력성을 상당히 얻을 수 있다. 서비스 분해는 그중 일부 workload에만 고르는 선택지다.

| 질문 | 다루는 문서 |
|---|---|
| workload를 어디로, 어느 수준까지 바꿔 옮길까 | 이 문서 |
| 옮기는 동안 기존 기능을 어떤 순서로 끊고 교체할까 | [[Legacy-Modernization-Strategies]] |
| 서비스로 나눌 준비가 됐는가 | [[Microservice-Readiness-and-Maturity]] |
| 옮긴 뒤 누가 무엇을 관리하나 | [[Cloud-Service-Models]] |
| 전환할 사람의 동의와 역량을 어떻게 만들까 | [[Cloud-Migration-People-Change]] |

## 전환 유형: 같은 이름이 벤더마다 다른 범위를 가리킨다

2026-09-30 기준 AWS Prescriptive Guidance는 7 Rs, Microsoft Cloud Adoption Framework(CAF)는 8개 전략으로 나눈다.

| 하는 일 | AWS | Microsoft CAF | 바뀌는 범위 |
|---|---|---|---|
| 가치가 없는 workload 종료 | Retire | Retire | 없음 |
| 원래 환경에 유지 | Retain | Retain | 없음 |
| 서버를 그대로 옮김(lift and shift) | Rehost | Rehost | 코드 변경 거의 없음 |
| 가상화 platform째 클라우드의 같은 platform으로 옮기거나 다른 VPC, Region, account로 이동 | Relocate | 별도 항목 없음 | 구조 변경 없음 |
| 다른 제품이나 SaaS로 교체 | Repurchase(drop and shop) | Replace | 제품 교체 |
| managed service나 container로 옮기며 일부 최적화(lift, tinker and shift) | Replatform | Replatform | 코드 변경 적음 |
| 외부 동작은 유지하고 기술 부채를 줄이거나 클라우드에 맞게 코드 수정 | 별도 항목 없음. 변경 정도에 따라 Replatform이나 Refactor or re-architect | Refactor | 코드 |
| cloud-native 기능을 쓰도록 구조를 바꾸고 서비스를 분해 | Refactor or re-architect | Rearchitect | 구조 |
| cloud-native로 새로 개발 | 별도 항목 없음. Refactor or re-architect에 가까움 | Rebuild | 전면 재개발 |

- 강의를 비롯한 일부 자료는 container화, CI/CD와 수평 확장 준비를 Refactor라 부른다. 현재 AWS는 코드 변경 없이 VM을 container로 옮기는 일을 Replatform 사례로 들고, Microsoft CAF도 앱 container화를 Replatform 지표로 둔다. 계획서에는 전략 이름과 함께 바뀌는 범위(코드, 구조, 실행 platform)를 적어 견적과 책임 범위의 오해를 막는다.
- AWS 대규모 이전 가이드는 이전 중 현대화를 함께 하는 Refactor가 가장 복잡하다며 large migration에서는 권하지 않는다. rehost, relocate, replatform으로 먼저 옮기고 이전이 끝난 뒤 현대화하라고 권한다.
- 강사의 현장 경험으로는 대부분의 전환이 Rehost와 강의 기준 Refactor, Rearchitect 수준에서 끝나고 마이크로서비스 재개발(Rebuild)까지 가는 경우는 20% 정도다. 출처가 없는 경험치이므로 판단 근거로는 자체 portfolio 분석을 쓴다.

## 애플리케이션의 클라우드 성숙 단계

강의는 Pivotal 자료로 아래 4단계를 소개했다. 원 자료의 판정 기준은 확인하지 못했으므로 단계 이름보다 다음 절의 판정 질문으로 상태를 확인한다.

| 단계 | 강의 설명 | 강의가 짝지은 전환 | 현재 벤더 용어로 가까운 것(추정) |
|---|---|---|---|
| Cloud Ready | 레거시를 거의 바꾸지 않고 IaaS VM에 올림 | Rehost | Rehost |
| Cloud Friendly | 12 Factor에 맞춰 하드웨어 의존을 줄이고 수평 확장 가능 | Refactor | Replatform, 일부 Refactor |
| Cloud Resilient | 중앙 모니터링, tracing, managed DB 같은 플랫폼 서비스를 쓰고 front와 back을 REST API로 분리 | Rearchitect | Replatform에서 Rearchitect 사이 |
| Cloud Native | 마이크로서비스 | Rebuild | Rearchitect, Rebuild |

container와 Kubernetes 도입만으로도 확장성, 배포 용이성과 탄력성을 어느 정도 얻으므로 모든 애플리케이션이 마지막 단계까지 갈 필요는 없다. 한 번에 이상적인 구조로 가지 않고 조직 성숙도에 맞춰 중간 단계를 거친다.

## 수평 확장이 가능한가: 판정 질문

Rehost한 앱을 여러 instance로 늘리면 로컬 상태가 바로 장애가 된다. 12 Factor 원문에서 자주 걸리는 항목을 판정 질문으로 쓴다.

- **설정**: 환경마다 달라지는 값을 code 상수가 아니라 외부 설정으로 분리했는가(III. Config, code와 설정의 엄격한 분리).
- **상태**: process가 stateless, share-nothing인가. 12 Factor는 sticky session을 위반으로 보고 session을 만료 기능이 있는 저장소(Redis, Memcached)에 두라고 한다. process의 메모리와 filesystem은 짧은 단일 transaction cache로만 쓰고 지속할 데이터와 업로드 파일은 backing service에 둔다(VI. Processes, [[Scale-Up-vs-Out]]).
- **로그**: log file을 앱이 직접 관리하지 않고 event stream으로 내보내 수집 계층이 모으게 했는가(XI. Logs).
- **서드파티 제품**: license가 host나 고정 IP에 묶이거나 clustering을 지원하지 않는 제품이 수평 확장을 막지 않는가.

## 전환 절차

1. **목록화와 Assessment**: workload마다 비즈니스 영향도, 기술 난이도와 조직 역량을 보고 전략 후보를 제안한다. Microsoft CAF는 workload별 business driver를 먼저 정하고 compliance, 보안, 운영 제약과 충돌하는 선택지를 지운 뒤 business와 기술 이해관계자가 함께 확정하라고 한다.
2. **결정**: 최종 선택은 회사가 한다. 서비스 분해(Rearchitect, Rebuild)로 정한 대상만 DDD와 서비스 경계 설계 같은 추가 학습이 필요하고, 나머지는 container, CI/CD와 관측 같은 platform 수준 패턴으로 충분한 경우가 많다.
3. **레퍼런스 아키텍처**: 클라우드 벤더가 전략별로 제공하는 레퍼런스 아키텍처(모놀리스 구성, Kubernetes 활용, 모니터링 연동)를 출발점으로 쓰되 비용과 보안 경계는 자체 조건으로 다시 검증한다.
4. **단계 이동**: 대규모 이전에서는 서비스 재설계까지 한 번에 묶기보다 이전 뒤 재평가하는 방식을 우선 검토한다. 이전 중 제한적인 플랫폼 최적화는 Replatform에 포함될 수 있으므로 바꾸는 범위를 따로 적는다. 기능 단위 교체 전술은 [[Legacy-Modernization-Strategies]], 반복 가능한 환경 구성은 [[IaC]]가 받친다.

### 전략 이름을 구성요소별 변경과 완료 조건으로 풀어 쓴다

애플리케이션에 붙인 전략 이름만으로 DB, 웹 서버와 네트워크가 모두 같은 폭으로 바뀐다고 판단하지 않는다. 예를 들어 웹 계층의 코드는 유지하고 DB만 관리형 서비스로 옮기려면 계층별 변경, 연결 호환성, 검증과 복구 조건을 명시한다. AWS의 7 Rs 가이드도 Replatform의 예로 DB의 RDS 이전을 들며, 대규모 이전 중 복잡한 재설계는 별도로 미루도록 권한다(2026-11-04 부분 대조).

실행 점검 제안: 원본과 대상의 프로세스 목록 비교는 기동 누락을 찾는 보조 검사로 사용하고, 업무 인수 테스트를 대신하지 않는다. 자동 runbook 생성도 입력 정보의 정확성, 실행 권한과 예외 처리 검증을 따로 요구한다. 인터뷰에서 보고한 생성 시간이나 높은 자동화율을 전체 이전 시간과 업무 성공률로 바꾸지 않는다. 기존 제품 정책 전체를 다시 대조하지 않아 `verified_at`은 유지한다.

### 도입 준비도와 실행 책임을 연결한다

부분 검증(2026-10-16): AWS CAF는 Business, People, Governance, Platform, Security, Operations의 여섯 관점으로 준비 역량을 나눈다. 이는 이 문서 앞의 Microsoft CAF 전환 전략 분류와 별개다.

기술 이전에 적용할 점검 제안: 네트워크와 권한 구성이 가능한지만 보지 말고, 변경 승인, 애플리케이션 검증, 보안 설정, 백업과 장애 대응을 누가 맡는지 정한다. 각 미해결 항목에 담당자와 확인할 산출물을 연결한다. 랜딩 존 구축 완료만으로 이 책임과 애플리케이션 운영 준비가 모두 해결됐다고 판단하지 않는다. 이 절은 기업 전략이나 조직 개편의 처방이 아니라 이전의 기술 운영 준비를 확인하는 기준이다.

### 반복할 패턴부터 절차서로 검증한다

부분 검증(2026-10-16): AWS 대규모 이전 playbook은 초기화 단계에서 패턴별 runbook을 작성, 시험, 개선하고 수동 작업을 자동화한 뒤, 실행 단계에서 그 runbook으로 이전하도록 구분한다. 애플리케이션 소유자와 테스트를 조율하고 cutover 이후 집중 모니터링(hypercare)까지 맡는 작업 범위도 정의한다.

반복 횟수가 많은 패턴에는 상세 절차서를, 단순하거나 한 번만 수행할 이전에는 짧은 작업 목록을 쓸 수 있다. 어느 형식이든 실행 순서가 드러나야 한다. 적용 제안으로, 첫 이전에서 확인한 전제와 예외, 중단 조건과 검증 결과를 다음 작업에 반영한다. 예제 템플릿을 복사한 사실이나 서버 이동 건수를 절차 검증 완료로 세지 않는다. 위 두 절만 추가 대조했으므로 기존 문서의 검증일은 유지한다.

### 파일럿 선정과 본 이전의 순서를 구분한다

부분 검증(2026-10-28): AWS의 초기 우선순위 가이드는 위험과 복잡도가 낮고 의존성이 적은 비운영 앱으로 경험을 쌓도록 권한다. 이 기준은 파일럿과 초기 wave의 출발점이며, 본 이전 계획에서는 업무 목표와 의존성에 맞춰 반복 조정한다. 쉬운 앱부터 옮겼다는 사실만으로 핵심 시스템의 전환 위험이 해소되지는 않는다.

의존성은 함께 통신하는지뿐 아니라 분리 가능한지로 판단한다. 위치가 달라도 동작하는 soft dependency와, 낮은 지연이나 공통 유지보수 창 때문에 함께 옮겨야 하는 hard dependency를 나눈다. 네트워크 수집 정보만으로 허용 지연과 드문 배치를 모두 알 수 없으므로 애플리케이션 담당자와 대조한다. [Wave 계획](https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/wave-planning.html)

설계 점검 제안: 핵심 시스템을 뒤로 미룰 때 임시 연동과 재작업이 얼마나 필요한지, 먼저 옮길 때 장애 영향과 복구 준비가 충분한지를 비교한다. 핵심 시스템 우선도, 낮은 복잡도 우선도 모든 wave에 적용하는 절대 순서로 두지 않는다. 기존 환경과 클라우드가 공존하는 동안 각 연동의 목적지, 전환 조건과 임시 연결 제거 조건을 기록한다. 이 절은 순서 결정의 검토 기준이며 특정 ERP 구조나 이전 기간을 재현한 결과가 아니다. 기존 제품별 정책 전체를 재검증하지 않아 `verified_at`은 유지한다.

### 의존성 목록은 연결 관측과 업무 흐름을 대조한다

부분 검증(2026-11-04): AWS 평가 자료는 인벤토리와 우선순위 결정, 상세 검토에 필요한 데이터 항목과 정밀도를 구분한다. Wave 계획은 통신 도구만으로 모든 의존성을 알 수 없으며, 드문 배치와 허용 지연을 애플리케이션 담당자와 확인하도록 안내한다. 초기 후보를 고를 정보와 실제 cutover를 승인할 정보를 같은 수준으로 취급하지 않는다.

적용 질문: 두 애플리케이션이 직접 연결되지 않아도 같은 파일 저장소를 생산자와 소비자로 사용할 수 있다. 파일을 쓰는 작업, 읽는 작업과 실행 주기를 함께 기록하고, 이전 중 두 작업이 서로 다른 저장소를 가리키지 않는지 시험한다. 공유 서비스를 wave 묶음 계산에서 따로 다루더라도 인증, 이름 해석과 파일 접근의 검증 대상에서 지우지는 않는다.

VM 이전 시험에서는 새 IP로 기동되는지만 보지 않고 애플리케이션 설정의 고정 주소, 이름 해석 경로와 로컬 hosts 설정, 공유 파일의 경로와 권한을 확인한다(실행 점검 제안). 인벤토리에 빠진 의존성을 발견하면 범위 정본과 관련 wave를 함께 고친다. 다른 시스템의 성공 사례에서 복구 없이 진행했다는 경험을 자체 rollback 생략 근거로 사용하지 않는다. 기존 제품 정책 전체를 재검증한 것은 아니므로 `verified_at`은 유지한다.

## 컨테이너화와 기능 분리는 별도 작업이다

2026-10-09 AWS 공식 문서 대조 기준. 컨테이너 이미지 생성은 실행 환경을 옮기는 단계이며, 도메인 경계와 데이터 소유권까지 분리했다는 증거는 아니다.

| 단계 | 도구가 맡는 범위 | 별도로 검증할 것 |
|---|---|---|
| App2Container를 통한 컨테이너화 | 지원 애플리케이션의 실행 의존성 분석, 아티팩트 추출, Dockerfile과 이미지 및 배포 구성 생성 | 누락된 외부 의존성, 로컬 상태, 생성된 네트워크와 권한, 핵심 업무 회귀 |
| Refactor Spaces를 통한 점진 전환 | 기존 서비스와 신규 서비스가 공존할 네트워크와 프록시, 트래픽 라우팅 구성 | 새 기능의 구현, 인증과 데이터 정합성, 전환 및 복구 조건 |

App2Container는 애플리케이션 소스 코드 없이 실행 중인 지원 앱의 아티팩트를 컨테이너화할 수 있다. 이를 코드 리팩터링이나 마이크로서비스 자동 분해로 해석하지 않는다. Refactor Spaces도 신규 업무 로직을 대신 작성하는 도구가 아니다. 라우팅 인프라를 갖춘 뒤 기능 단위로 구현과 데이터 변경을 검증하는 절차는 [[Legacy-Modernization-Strategies|점진적 현대화 전략]]을 따른다. 표의 검증 항목은 도구의 성공 메시지와 업무 성공을 구분하기 위한 설계 점검이다.

**신규 도입 제한:** App2Container와 Migration Hub Refactor Spaces는 2025-11-07부터 신규 고객을 받지 않는다. 기존 고객은 진행 중인 프로젝트를 계속 수행할 수 있으므로 이를 기존 서비스의 즉시 종료로 해석하지 않는다. 과거 실습 절차를 새 계정에 그대로 적용하기 전에 이용 자격을 확인한다. AWS가 대안으로 안내하는 AWS Transform도 대상 언어, 지원 작업과 전환 결과를 별도로 검토해야 하며 기존 도구의 명령과 런타임 구성을 그대로 대체한다고 가정하지 않는다.

## AI가 만든 이전 계획의 검증 경계

2026-10-07 AWS Transform 공식 문서 확인 기준. 자동화는 인벤토리 분석, 애플리케이션 묶음과 이전 순서 제안을 돕지만, 계획 생성과 실제 전환 성공은 다른 결과다.

- **Move group**은 의존성 때문에 함께 옮겨야 할 애플리케이션 묶음이다. 공유 DB나 메시지 큐뿐 아니라 업무 중요도, RPO/RTO와 운영 책임도 입력한다.
- **Wave**는 하나 이상의 move group을 묶은 실행 단위다. 일정과 위험에 따라 순서를 정하고, 새 의존성이 발견되면 계획을 다시 검토한다.
- 서버 이전은 인벤토리 확인, 복제, 테스트 인스턴스 검증과 최종 cutover를 나눈다. EC2 타입, 네트워크와 라이선스 설정의 추천값도 검토 대상이다.
- 승인 대상 배포는 AWS Transform의 승인 절차를 거친다. 생성된 계획이나 채팅 응답만으로 운영 환경이 바뀌었거나 검증을 통과했다고 판단하지 않는다.

다음은 이 절차를 적용한 검증 질문이다. 인벤토리에 없는 배치와 외부 연동은 없는가. 테스트 인스턴스에서 핵심 업무와 데이터 정합성이 유지되는가. 전환 실패 때 기존 환경으로 돌아갈 조건을 정했는가. 자동화율과 소요 시간만으로 이 질문의 답을 대신하지 않는다.

### 코드 변환과 기능 동등성 검증을 나눈다

2026-10-10 AWS Transform의 메인프레임 테스트 자료 대조 기준. 테스트 계획, 데이터 수집 스크립트와 테스트 실행 스크립트의 생성은 구분한다. 데이터 수집용 JCL을 생성해도 메인프레임의 작업 제출과 데이터 전송까지 수행하는 것은 아니며, 담당자가 검토하고 실행한다.

기존 동작을 유지하는 전환에서는 기존 시스템의 입력과 기대 출력을 확보하고, 초기 상태 구성, 변환된 애플리케이션 실행, 출력 비교를 반복할 수 있게 한다. 생성된 테스트도 업무 흐름과 의존성을 빠뜨릴 수 있으므로 담당자가 범위를 검토한다. 기능 동등성 확인과 성능, 가용성, 재해복구 및 외부 연동 검증은 별도다.

적용 시에는 금액, 날짜 경계와 배치 순서처럼 중요한 조건을 비교 항목으로 정하고, 의도된 동작 변경은 보존할 동작과 나눠 승인한다(설계 제안). 자동 변환율이나 고객 사례의 이전 기간을 자체 시스템의 검증 통과 기준으로 쓰지 않는다.

### .NET 런타임 갱신과 Linux 실행 가능성을 따로 확인한다

부분 검증(2026-11-04): .NET Framework 코드를 현대 .NET으로 옮겼다는 사실만으로 Linux에서 실행할 수 있는 것은 아니다. Microsoft의 Windows Compatibility Pack은 Windows 전용 API도 제공한다. Linux 이전에서는 Platform compatibility analyzer로 사용 위치를 찾고, 해당 호출을 제거하거나 대체하거나 운영체제 검사로 실행 경로를 나눈다. Registry와 WMI 같은 의존성은 런타임 버전만 바꿔 해결하지 않는다.

AWS Transform의 .NET agent도 변환 범위를 .NET 간 코드 변환으로 한정하며, 호환 라이브러리가 없는 Win32 DLL은 변환 대상에서 제외한다. 변환 뒤 로컬 빌드와 단위 테스트를 실행하는 기능이 있어도, 누락된 패키지 제공과 변환 코드의 검토 및 수락에는 사람이 관여한다. 과거 발표의 지원 버전과 프로젝트 유형 목록을 현재 도구의 고정 한계로 쓰지 않는다.

이전 점검 제안: 런타임 변경, 운영체제 변경과 배포 방식 변경을 나눠 적는다. 대상 Linux 환경에서 핵심 업무와 외부 라이브러리 호출을 실행해 확인하고, 플랫폼 검사로 건너뛴 Windows 기능에 필요한 대체 동작이 있는지 검증한다. 컴파일 통과나 예외 회피만으로 기능 동등성을 완료 처리하지 않는다. 이 절만 추가 대조했으므로 기존 `verified_at`은 유지한다.

## 가상화 플랫폼 유지와 재해복구 설계

2026-10-07 Nutanix NC2와 AWS 재해복구 공식 자료 대조 기준. 애플리케이션 재작성 범위를 줄이는 선택과 복구 목표를 충족하는 선택은 따로 검증한다.

Nutanix Cloud Clusters(NC2)는 AWS의 bare-metal 인스턴스에서 Nutanix 소프트웨어를 실행하는 배포 모델이다. 기존 가상화 플랫폼을 유지하며 이동하는 선택지로 검토할 수 있다. 애플리케이션 리팩터링을 줄일 수 있어도 대상 워크로드의 호환성, 네트워크 연결과 보안 정책을 검증하는 절차가 사라지지는 않는다.

| 복구 구성 | 평상시 유지할 것 | 복구 때 확인할 것 |
|---|---|---|
| 작은 pilot-light 클러스터 | 복구용 데이터와 최소 클러스터 | 필요한 노드 용량 확보, 확장과 애플리케이션 기동 |
| 원격 저장소 기반 복구 | 스냅샷과 복원에 필요한 구성 | 클러스터 생성, 데이터 복원과 애플리케이션 기동 |

NC2는 작은 클러스터 또는 원격 EBS/S3 저장소를 활용하는 복구 선택지를 제공한다. 구체적인 지원 구성은 제품 버전에 맞춰 확인한다. AWS의 일반적인 DR 분류에서도 backup/restore, pilot light와 warm standby는 평상시 실행 자원과 복구 시 추가 작업이 다르다. 제품의 구성을 이름만으로 특정 RTO에 대응시키지 않는다.

설계 검토에서는 허용 데이터 손실인 RPO와 복구 시간인 RTO를 먼저 정한다. 데이터 복제 지연뿐 아니라 자원 확보, 복원, 의존 서비스, 트래픽 전환과 업무 검증까지 훈련에 포함한다. 컴퓨팅 대기를 줄여도 저장소와 복제 비용은 남으며, 발표 사례의 절감률이나 복구 시간을 다른 환경의 보장값으로 쓰지 않는다.

## VMware 유지와 운영 책임

2026-10-09 Amazon EVS 공식 문서 대조 기준. Amazon Elastic VMware Service(EVS)는 사용자의 VPC 안에서 EC2 bare-metal 인스턴스에 VMware Cloud Foundation(VCF)을 실행하는 선택지다. 기존 VMware 워크로드를 유지하는 이전과 애플리케이션을 다른 플랫폼으로 바꾸는 현대화를 분리할 수 있다.

EVS는 환경 배포를 자동화하지만 VCF 운영 전체를 AWS가 대신 맡는다는 뜻은 아니다. 직접 관리하거나 AWS 파트너의 관리 서비스를 선택할 수 있다. 특히 Self-deployed 모드에서는 고객이 VCF 설치, 패치와 업그레이드, 인증과 접근 제어, 보안 모니터링을 맡는다.

이전 설계에는 VCF 운영 담당자, 라이선스, 네트워크 연결, 백업과 복구의 책임을 함께 적는다. 파트너에게 맡기는 경우에도 계약한 범위와 고객에게 남는 작업을 구분한다. 이는 운영 책임을 구체화하기 위한 점검 기준이며, 특정 파트너의 제공 범위를 보장하는 목록은 아니다.

## VMware에서 EC2로 옮길 때 복제 방식을 고른다

2026-10-09 MGN 공식 문서 대조 기준. VM마다 AWS Replication Agent를 설치하는 방식과 vCenter의 스냅샷을 전송하는 agentless 방식은 원본에 접근하는 방법과 최종 동기화 조건이 다르다.

| 방식 | 동작과 전제 | 전환 전에 확인할 것 |
|---|---|---|
| Agent-based | 소스 서버의 에이전트가 데이터를 지속 복제한다. AWS의 기본 권장 방식이다 | 에이전트 설치 정책, 지원 OS와 실제 복제 지연 |
| Agentless | 별도 VM의 MGN vCenter Client가 스냅샷을 만들고, 초기 전체 동기화 후 CBT로 변경된 디스크 데이터를 전송한다 | vCenter 지원 버전, client VM과 스냅샷 처리 자원, 최신 스냅샷 전송 완료 |

Agentless는 개별 소스 VM에 에이전트를 설치하지 않는다는 뜻이며, 원본 데이터센터에 설치할 구성요소가 없다는 뜻은 아니다. 에이전트 설치가 정책상 금지되거나 지원 OS 조건이 맞지 않을 때 대안으로 검토한다. Cutover에는 최신 스냅샷을 기다려야 할 수 있어 지속 복제보다 전환 창이 길어질 수 있다.

다음은 이전 계획의 검증 기준이다. 발표에서 제시한 복제 주기나 짧은 전환 시간을 RPO/RTO 보장으로 옮기지 않는다. 실제 변경량, 전송 속도, 마지막 동기화와 애플리케이션 검증 시간을 리허설로 확인하고 허용 중단 시간 안에 끝나는지 판단한다.

## 서비스 개시 전 운영 준비를 검증한다

인프라 이전 완료와 사용자를 받는 준비 완료는 다르다. 2026-10-09 AWS Countdown Premium 안내는 아키텍처 검토, 준비도 평가, 실행 절차서와 예정된 이벤트 지원을 설명하며, 이전 계획부터 리허설, cutover와 사후 분석까지 다룬다. 지원 상품 이용 자체가 애플리케이션의 성능이나 복구 성공을 증명하지는 않는다.

다음은 이를 적용한 운영 준비 점검 예시다.

- 개시 전에 예상 동시 요청과 핵심 업무 흐름으로 부하를 재현하고, 용량 한계와 외부 의존성 병목을 확인한다.
- 오류율, 응답 시간과 데이터 정합성의 통과 기준, 전환 중단 조건과 복구 담당자를 정한다.
- 장애 알림이 실제 담당자에게 도달하는지, 실행 절차서대로 우회하거나 복구할 수 있는지 연습한다.
- 개시 중에는 기술 지표와 업무 성공 지표를 함께 보고, 종료 후 예상과 실제 차이를 다음 절차에 반영한다.

과거 발표의 지원 플랜 포함 여부나 고객 사례의 처리량을 현재 계약 조건과 자체 시스템의 보장값으로 옮기지 않는다.

### 운영 인수 조건을 전환 완료 조건에 포함한다

부분 검증(2026-11-04): AWS 대규모 이전 지침은 정책, runbook과 지식 전달 절차를 프로젝트 초기에 준비하도록 권한다. Cutover 뒤에는 이전 팀이 hypercare 동안 애플리케이션을 관리하고 관찰하며, 종료 시 운영 팀과 인수 체크리스트를 검토하고 지원 책임을 넘긴다. 서버 기동이나 cutover 완료만으로 운영 인수까지 끝났다고 처리하지 않는다.

적용 점검 제안: 이전 팀과 운영 팀이 다르면 실제 운영 담당자가 알림 수신, 로그 조사와 복구 절차를 실행해 볼 기회를 전환 전에 마련한다. 인수 시점에는 구성 정보, runbook, 해결한 문제와 남은 제약, 지원 연락 경로를 함께 확인한다. 외주 여부보다 누가 변경 결과를 운영하고 어떤 증거로 인수하는지가 중요하다. 교육 수강과 문서 전달만으로 실행 역량을 확인했다고 보지 않는다. 이 절차만 대조했으므로 기존 `verified_at`은 유지한다.

### 사고 대응 권한은 전환 전에 실제 접근까지 시험한다

부분 검증(2026-11-04): AWS 보안 지침은 사고 대응자의 접근 권한을 미리 준비하도록 권한다. 일반적인 대응에는 임시 자격 증명과 승인 기반 권한 상승을 사용하고, IdP 장애나 연동 오류로 평소 인증이 막히는 상황에는 별도의 비상 접근 경로를 준비한다. 사전 준비를 모든 대응자에게 상시 관리자 권한을 주는 것으로 해석하지 않는다.

전환 리허설에 적용할 점검 제안: 대응자가 대상 계정의 로그를 조회하고 필요한 격리와 복구 작업을 실행할 수 있는지 시험한다. 평소 인증 경로가 끊긴 경우도 포함하고, 비상 경로의 최소 권한, MFA, 사용 감사와 대응 종료 후 추가 권한 회수를 확인한다. 역할을 생성했다는 사실이나 보안 도구를 설치했다는 사실만으로 대응 준비를 완료 처리하지 않는다. 이 절의 접근 준비 지침만 대조했으므로 기존 `verified_at`은 유지한다.

### 첫 실서비스 검증과 최대 수요 검증을 나눈다

전환 뒤 첫 운영 이벤트는 실제 사용자, 트래픽과 외부 연동을 확인할 기회다. 다만 그 이벤트의 성공을 이후 모든 지역과 최대 수요에서의 성공으로 확대하지 않는다. 검증 창의 부하 범위와 다음 단계에 남은 조건을 기록한다(운영 설계 제안).

2026-10-28 대조한 AWS의 NBA 이전 사례는 서비스와 데이터 흐름을 미리 정리하고, 기존 컨테이너 구성을 EKS에서의 수요 변화에 맞춰 조정한 뒤 Summer League의 실제 트래픽으로 정규 시즌 전 운영을 확인한 사례다. 이전 기간이나 성능 개선율은 해당 사례의 보고값이며 다른 시스템의 보장값이 아니다.

적용 시에는 경기나 행사 수, 지역과 배포 파트너별 수요를 구분해 필요한 서비스의 확장과 축소를 확인한다. 피크 시간 지연, API 오류율, 비디오 전사 처리 시간과 실시간 통계 계산 시간도 각각 비교한다. 통계 계산이 빨라졌다는 결과를 영상 전송 지연의 감소로 바꾸지 않는다. 실제 측정 로그나 배포를 재현한 것은 아니며 기존 제품 정책의 검증일은 유지한다.

## 전환 창과 새 쓰기 이후의 복구를 따로 검증한다

부분 검증(2026-10-16): AWS cutover 가이드는 입력 동결, 최종 백업과 동기화, 라우팅 변경, 동작 검증을 구분한다. 서버 주소를 바꾼 시간만을 전체 중단 시간으로 계산하지 않는다. 사전 계획에는 기능, 성능과 의존 시스템 연결 시험뿐 아니라 실패 시 복구에 필요한 시간도 포함한다.

- **사전 확인:** 소스와 대상 사이의 실제 연결 경로, 접근 정책, 데이터 변환과 최종 동기화 방법을 시험한다. 서버 통합이나 스키마 변경이 있으면 단순한 1:1 복제 가정을 다시 확인한다.
- **단계 이전의 경계:** 일부 사용자 데이터부터 옮기는 설계라면 아직 옮기지 않은 사용자가 돌아왔을 때의 조회 경로와 갱신 충돌을 정한다. 우선 이전량을 줄였다는 사실을 전체 데이터 이전 완료로 세지 않는다.
- **복구 경계:** 대상에서 새 쓰기를 받기 전과 받은 뒤의 되돌리기는 다르다. 새 데이터가 생긴 뒤에는 DNS만 원상복구해도 원본 DB가 최신 상태가 되지 않는다. 변경 데이터의 복원이나 재동기화 방법, 실행 시간과 판단 담당자를 정한다.

앞의 두 항목은 IDC 이전 사례와 공식 가이드를 적용한 점검 질문이다. 과거 발표의 네트워크 제한과 이전 소요 시간을 현재 AWS의 보편적 제약이나 보장값으로 옮기지 않는다. 기존 서비스별 지원 정책을 전부 재검증한 것은 아니므로 문서의 `verified_at`은 유지한다.

### 데이터 적재 완료와 대사 완료를 구분한다

부분 검증(2026-10-29): AWS DMS의 데이터 검증을 활성화하면 테이블 전체 적재 뒤 원본과 대상의 대응 행을 비교하고, CDC 작업에서는 이후 변경도 비교한다. 검증은 추가 쿼리, 네트워크 자원과 시간을 사용하므로 적재 시간만으로 전환 창을 계산하지 않는다.

- `ValidationPending`은 적재됐지만 아직 검증되지 않은 행 수다. `ValidationFailed`가 0이어도 검증 완료를 뜻하지 않는다.
- `ValidationSuspended`는 비교할 수 없는 행 수다. 원본 행이 계속 갱신되는 경우도 포함되므로 불일치와 검증 불가를 나눈다.
- 테이블에 primary key 또는 unique index가 있어야 하며 엔진과 키 자료형 등 추가 제약도 확인한다. `Validated` 상태도 테이블이 갱신되면 바뀔 수 있다.

전환 점검 제안: 적재, 변경분 반영, 검증 대기와 검증 불가를 나눠 보고, 자동 검증이 제외한 범위는 별도 대사 대상으로 남긴다. 스키마를 변환했다면 원천과 대상 사이의 대응 규칙 및 업무 합계를 별도로 검증한다. 행 비교 통과만으로 주문, 과금 등 업무 흐름까지 동일하다고 판정하지 않는다. 이 절만 대조했으므로 기존 `verified_at`은 유지한다.

## 사례의 예상 절감과 실현 성과를 구분한다

AWS가 2026-03-25 공개한 IDEMIA Civil Identity 고객 인터뷰는 .NET 3.5에서 .NET 8로의 현대화, 컨테이너화와 GovCloud 이전을 설명한다. 인터뷰의 40% 이상 비용 절감은 앞으로 기대하는 수치이며, 완료된 절감 실적으로 제시하지 않는다. 기존 방식이라면 3년 이상 걸렸을 것이라는 발언도 비교 추정이지 실제로 측정한 두 프로젝트의 기간 비교가 아니다.

이 사례를 검토할 때는 수행한 변경, 측정한 결과, 앞으로의 예상치를 따로 기록한다(적용 제안). 런타임 갱신과 컨테이너화가 함께 있었다는 사실만으로 서비스 분해 완료나 비용 감소의 단일 원인을 확정하지 않는다. 2026-10-22 공개 영상의 사람이 작성한 자막을 대조한 범위이며, 실제 배포와 비용 장부는 확인하지 않았다. 기존 제품 정책의 검증일은 유지한다.

### 자원 최적화와 이전 지원금을 따로 계산한다

이전 견적에서는 기존 용량을 그대로 옮기는 경우와 사용량에 맞게 줄이는 경우를 나누고, 비운영 자원의 가동 시간과 라이선스 조건도 각각 계산한다. 예를 들어 비운영 서버를 업무 시간에만 켜서 줄인 비용은 클라우드로 위치만 옮긴 효과와 다르다. 이전 지원금은 전환 비용을 낮출 수 있지만 지원 종료 뒤의 반복 운영비와는 분리한다(견적 검토 제안).

2026-10-23 확인한 AWS의 Fanatics 사례는 실제 사용량과 라이선스 평가, rightsizing, 비운영 워크로드의 가동 시간 조정을 절감 요인으로 들고 MAP의 이전 비용 지원을 별도로 설명한다. 최대 48% 인프라 비용 절감은 예상 결과이며, 글에 제시된 2026년 12월 이전 완료도 목표다. 이 수치를 이미 실현한 절감률이나 모든 고객에게 제공되는 지원 조건으로 사용하지 않는다. 기존 제품별 지원 정책 전체를 다시 대조한 것은 아니므로 기존 검증일은 유지한다.

## 흔한 실수

- 전략 이름만 합의하고 바뀌는 범위를 적지 않아 견적, 일정과 책임이 어긋난다.
- Rehost 뒤 local session과 local file 의존이 남아 auto scaling이나 다중 instance에서 로그인 풀림과 파일 유실이 난다.
- 이전과 서비스 분해를 동시에 시작해 원인을 분리하기 어려운 장애와 일정 지연을 만든다.
- lift and shift를 끝으로 보고 right-sizing과 managed service 전환 같은 후속 최적화를 미룬다.

## 면접 체크포인트

- 클라우드 전환과 마이크로서비스 전환을 구분하는 이유
- Rehost, Replatform, Refactor, Rearchitect의 범위 차이와 벤더별 용어 차이
- 대규모 이전에서 이전과 현대화를 분리하는 이유
- 수평 확장 전에 확인할 12 Factor 항목(설정, stateless, 로그)

## 출처

- [AWS Prescriptive Guidance, Preparing the organization for a large migration](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-intro-governance/preparing-organization.html) — 2026-11-04 초기 지식 전달 준비, hypercare와 운영 인수 체크리스트 범위를 대조.
- [Microsoft Learn, Use the Windows Compatibility Pack to port code to .NET](https://learn.microsoft.com/en-us/dotnet/core/porting/windows-compat-pack) — 2026-11-04 Windows 전용 API와 플랫폼 검사 경계를 대조
- [AWS Transform User Guide, Modernizing .NET with AWS Transform](https://docs.aws.amazon.com/transform/latest/userguide/dotnet.html) — 2026-11-04 변환 범위, Win32 DLL 제약, 빌드와 단위 테스트 및 사람의 검토 범위를 대조
- [AWS Well-Architected Security Pillar, SEC10-BP05 Pre-provision access](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_incident_response_pre_provision_access.html) — 2026-11-04 임시 권한 상승과 인증 장애 시 비상 접근의 구분을 대조
- [Rethinking the 7 Rs for speed and simplicity — Amazon Web Services](https://www.youtube.com/watch?v=r4wn1T0URZs) — 05:12~06:13의 계층별 변경과 23:26~24:27의 프로세스 대조를 점검 질문으로 반영. 자동화 성과 수치와 미래 계획은 일반화하지 않았다.
- [AWS Prescriptive Guidance, Understanding complete assessment data requirements](https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/understanding-complete-assessment-data-requirements.html) — 인벤토리와 상세 검토의 데이터 요구를 2026-11-04 대조
- [From why to how: accelerating your cloud journey — Amazon Web Services](https://www.youtube.com/watch?v=UKkDDYeHPaU) — 11:54~23:53의 단계별 조사와 파일 기반 의존성을 기술 점검 질문으로 반영
- [Breaking the migration deadlock: What to do with your VMware workloads — Amazon Web Services](https://www.youtube.com/watch?v=X3Hohq8DJdU) — 누락된 파일 서버, 고정 주소와 이름 해석의 이전 시험을 기술 점검 질문으로 반영
- [AWS DMS User Guide, AWS DMS data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html) — 적재 후 검증, CDC 검증, 대기와 검증 불가 통계 및 키 제약을 2026-10-29 대조했다. 실제 데이터 이관이나 성능 측정은 수행하지 않았다.
- [How the NBA future-proofed its digital infrastructure in 6 months — AWS](https://aws.amazon.com/blogs/media/how-the-nba-future-proofed-its-digital-infrastructure-in-6-months/) — 2026-10-25 공개. 실제 이벤트 검증과 서비스별 성능 지표의 범위를 대조했다.
- [The NBA's move to AWS: How the NBA migrated to AWS in time for tip-off — Amazon Web Services](https://www.youtube.com/watch?v=S8G-S5vxJeg) — 전사문에서 얻은 이전과 검증 주제를 위 공식 글로 확인했다.
- [AWS Prescriptive Guidance, Prioritization and migration strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/prioritization-and-migration-strategy.html)
- [AWS Prescriptive Guidance, Wave planning](https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/wave-planning.html)
- [Migration의 비밀 레시피: AMOREPACIFIC의 All Cloud Journey — Amazon Web Services Korea](https://www.youtube.com/watch?v=vyAi0oKjJLg) — 2024년 발표 20:52~26:55의 파일럿, 핵심 시스템 우선과 과도기 연동 사례를 검토 질문의 계기로 사용. 제품 동작과 보편적 순서는 위 공식 문서로 대조
- [Migration at Scale: The Fanatics Commerce AWS Journey — AWS](https://aws.amazon.com/blogs/migration-and-modernization/migration-at-scale-the-fanatics-commerce-aws-journey/) — 2026-10-23 OLA의 비교 조건, MAP의 지원 범위와 예상 성과 구분 확인
- [Modernizing Identity Systems with AWS Transform — Amazon Web Services](https://www.youtube.com/watch?v=dB-B7nJlEsM) — 고객 인터뷰의 변경 범위와 예상 절감 발언만 참조

- [AWS Prescriptive Guidance, Pre-cutover stage](https://docs.aws.amazon.com/prescriptive-guidance/latest/best-practices-migration-cutover/pre-cutover-stage.html)
- [AWS Prescriptive Guidance, Cutover stage](https://docs.aws.amazon.com/prescriptive-guidance/latest/best-practices-migration-cutover/cutover-stage.html) — 2026-10-16 전환 단계와 새 데이터 발생 후 rollback 조건 대조
- [AWS를 이용한 게임사 고객 사례 발표 - IDC 마이그레이션 여정기, MMORPG ABUSER DETECTION WITH SAGEMAKER — Amazon Web Services Korea](https://www.youtube.com/watch?v=n6VKNyPUdvA) — 2019년 발표 07:28~15:44 중 IDC 이전 사례만 참조
- [AWS Cloud Adoption Framework, Foundational capabilities](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/foundational-capabilities.html)
- [AWS Prescriptive Guidance, Migration playbook for AWS large migrations](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-migration-playbook/introduction.html)
- [Accelerating mainframe modernization testing with AWS Transform — AWS](https://aws.amazon.com/blogs/migration-and-modernization/accelerating-mainframe-modernization-testing-with-aws-transform/) — 2026-10-10 테스트 생성, 수집 실행 책임과 기능 동등성 검증 범위를 대조했다. 기존 전환 전략 전체의 재검증은 아니다.
- [AWS, Agentless replication related FAQs](https://docs.aws.amazon.com/mgn/latest/ug/Agentless-Replication-Related-FAQ.html)
- [AWS, Agentless replication overview](https://docs.aws.amazon.com/mgn/latest/ug/installing-vcenter-overview-mgn.html) — 2026-10-09 MGN 복제 방식과 cutover 대기 조건을 대조했다. 기존 전환 전략 전체의 재검증은 아니다.
- [AWS, What is AWS App2Container?](https://docs.aws.amazon.com/app2container/latest/UserGuide/what-is-a2c.html)
- [AWS, What is AWS Migration Hub Refactor Spaces?](https://docs.aws.amazon.com/migrationhub-refactor-spaces/latest/userguide/what-is-mhub-refactor-spaces.html)
- [AWS, AWS .NET Modernization Tools availability change](https://docs.aws.amazon.com/app2container/latest/UserGuide/dotnet-modernization-tools-availability-change.html)
- [AWS, AWS Migration Hub Refactor Spaces availability change](https://docs.aws.amazon.com/migrationhub-refactor-spaces/latest/userguide/migrationhub-availability-change.html) — 위 네 자료는 2026-10-09 컨테이너화와 기능 분리, 신규 고객 제한을 대조했다. 기존 전환 전략 전체의 재검증은 아니다.
- [AWS, What is Amazon Elastic VMware Service?](https://docs.aws.amazon.com/evs/latest/userguide/what-is-evs.html)
- [AWS, Getting started with Amazon Elastic VMware Service](https://docs.aws.amazon.com/evs/latest/userguide/getting-started.html) — 2026-10-09 EVS 배포와 Self-deployed 모드의 운영 책임을 대조했다.
- [AWS Countdown Premium — AWS](https://aws.amazon.com/premiumsupport/aws-countdown/) — 2026-10-09 운영 준비 지원 범위를 대조했다. 점검 목록은 적용 예시이며 기존 전환 전략 전체를 재검증한 기록은 아니다.
- [Nutanix Cloud Clusters (NC2) on AWS — Nutanix](https://www.nutanix.com/library/datasheets/nc2-on-aws)
- [Nutanix Cloud Platform for AWS — Nutanix](https://www.nutanix.com/en_gb/products/nutanix-cloud-clusters/aws)
- [AWS, Disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [AWS, Build migration plan](https://docs.aws.amazon.com/transform/latest/userguide/transform-vmware-review-groupings-and-waves.html)
- [AWS, Migrate servers](https://docs.aws.amazon.com/transform/latest/userguide/transform-vmware-migrate-servers.html)
- [비즈니스 혁신 가속화를 위한 AI기반 클라우드 마이그레이션과 현대화 — Amazon Web Services Korea](https://www.youtube.com/watch?v=U09lkoLDMsE)
- [AWS Prescriptive Guidance, About the migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)
- [Microsoft Learn, Select your cloud migration strategies](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/plan/select-cloud-migration-strategy)
- [The Twelve-Factor App, III. Config](https://12factor.net/config)
- [The Twelve-Factor App, VI. Processes](https://12factor.net/processes)
- [The Twelve-Factor App, XI. Logs](https://12factor.net/logs)
- [인프런, han jeong heon, Application Modernization유형과 클라우드 전환 프로세스](https://www.inflearn.com/courses/lecture?courseId=328412&unitId=104443)
- [인프런, han jeong heon, 마이크로서비스 성숙도](https://www.inflearn.com/courses/lecture?courseId=328412&unitId=104438)

## 관련 문서

- [[Legacy-Modernization-Strategies|레거시 시스템 현대화 전략]]
- [[Microservice-Readiness-and-Maturity|마이크로서비스 준비도와 성숙도]]
- [[Cloud-Service-Models|클라우드 서비스 모델]]
- [[Scale-Up-vs-Out|Scale Up vs Scale Out]]
- [[IaC|IaC]]
- [[AWS-SAA-C03-Pitfalls-Management|AWS 이전 서비스 함정 (MGN, DMS)]]
