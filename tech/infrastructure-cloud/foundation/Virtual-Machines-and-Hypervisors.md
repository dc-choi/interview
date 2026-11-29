---
tags: [infrastructure, virtualization, vm, hypervisor]
status: done
verified_at: 2026-11-30
category: "Infrastructure - 클라우드 기초"
aliases: ["Virtual Machines and Hypervisors", "가상 머신과 하이퍼바이저", "서버 가상화 기초", "SDDC", "소프트웨어 정의 데이터센터"]
---

# 가상 머신과 하이퍼바이저

서버 가상화는 물리 호스트의 자원을 여러 가상 머신(VM)에 나누어 제공한다. 각 VM에는 게스트 운영체제와 애플리케이션이 있고, 하이퍼바이저는 자원 할당과 실행 격리를 담당한다. 서버 통합으로 자원 활용도를 높일 수 있지만 물리 용량과 공통 장애 지점은 남는다.

## 가상 자원과 물리 자원은 다르다

게스트에는 가상 CPU, 메모리와 장치가 보인다. 실제 CPU, 메모리와 I/O 자원으로 이어지는 경로는 하이퍼바이저와 가상화 스택이 관리한다. 예를 들어 Hyper-V의 자식 파티션은 가상 장치 요청을 VMBus나 하이퍼바이저를 통해 부모 파티션의 장치로 전달한다.

vCPU 수는 물리 코어의 추가 생산량이 아니다. CPU overcommit은 여러 게스트가 물리 CPU 시간을 나눠 쓰게 하지만, 동시에 부하가 높아지면 필요한 CPU 시간을 얻지 못한다. RHEL 7 Virtualization Deployment and Administration Guide는 부하가 100%에 가까워지면 요청 유실이나 쓸 수 없는 수준의 응답 지연이 생길 수 있고, overcommit 비율이 워크로드에 달려 있으므로 충분한 시험 없이 운영 환경에서 overcommit하지 말라고 안내한다. 그 문서의 특정 비율을 다른 버전과 워크로드의 안전한 기본값으로 옮기지 않는다.

운영 제안: 평균 CPU 사용률뿐 아니라 동시 피크, 메모리 여유와 저장장치 부하를 함께 측정한다. VM 수와 할당 vCPU 합계만으로 수용량을 판정하지 않는다. 호스트 경합은 하이퍼바이저 계층의 CPU Ready([[VDI-Performance-Diagnosis|VDI 성능 진단]])와 게스트 OS가 보고하는 steal 시간([[Metric-Layer-Mismatch|메트릭 측정 레이어의 함정]])을 구분해 함께 본다. CPU Ready는 VM의 CPU 제한으로도 높아지므로 제한 설정도 함께 확인한다.

## Type 1과 Type 2는 실행 계층으로 구분한다

| 구분 | 하드웨어와의 관계 | 공식 설명의 특성 |
|---|---|---|
| Type 1, bare-metal | 하이퍼바이저가 하드웨어 자원을 직접 관리 | 효율, 확장성과 유연성 때문에 기업용 클라우드 데이터센터에서 쓰이지만 설치와 관리가 복잡하다 |
| Type 2, hosted | 호스트 OS 위의 프로그램으로 실행 | 데스크톱 프로그램처럼 설치가 쉽지만 호스트 OS를 거치는 지연이 더해지고 호스트 OS의 안정성에 영향을 받는다 |

Windows 관리 화면이 보인다는 이유만으로 Hyper-V를 Type 2라고 판정하지 않는다. Hyper-V에서는 하이퍼바이저가 프로세서, 인터럽트와 파티션 격리를 맡고, 물리 메모리와 장치에 직접 접근하는 파티션은 관리 스택이 있는 부모 파티션이다. 화면보다 실제 실행 구조를 확인한다.

분류만으로 제품별 성능과 안전성의 우열을 확정하지 않는다. AWS는 KVM을 Type 1에 가까운 하이브리드 하이퍼바이저로 설명한다. 커널과 가상화 기능이 결합한 구현은 단순한 두 계층 그림만으로 설명하기 어렵다.

## 실행 격리와 가용성을 나눈다

게스트를 별도 실행 환경으로 두어도 같은 물리 호스트나 하이퍼바이저의 문제는 여러 VM에 영향을 줄 수 있다. VM별 격리를 물리 장애의 독립성으로 해석하지 않는다.

| 기능 | 목적 | 남는 확인 |
|---|---|---|
| 라이브 마이그레이션 | 실행 중 VM을 다른 호스트로 옮겨 계획된 점검을 돕는다 | 대상 호스트와 네트워크 등 구성 조건, 애플리케이션에서 관측한 영향 |
| 장애 조치 클러스터 | 노드 장애 때 다른 노드가 역할을 인계한다 | 장애 감지, VM 재시작과 애플리케이션 복구에 필요한 시간 |
| 백업과 복원 | 손실된 데이터와 환경을 복구한다 | 복구 시점, 데이터 일관성과 실제 복원 가능성 |

Hyper-V 라이브 마이그레이션은 실행 중 VM의 호스트 이동 기능이며, Failover Clustering 없이 구성하는 경로도 있다. 이 경로에서는 호스트가 같은 Active Directory 도메인 또는 서로 신뢰하는 도메인에 속해야 하고, 인증 방식으로 Kerberos 제한 위임이나 CredSSP를 정해야 한다. Windows Server 2025부터는 요건을 충족하고 Credential Guard를 미리 끄지 않은 도메인 가입 서버(도메인 컨트롤러 제외)에서 Credential Guard가 기본으로 켜진다. 원본 호스트에서 Credential Guard가 켜진 채 CredSSP 위임을 쓰면 이동이 실패하므로 Kerberos 제한 위임을 쓴다. 이동 트래픽은 암호화되지 않으므로 신뢰하는 네트워크로 분리한다. 호스트가 이미 고장난 뒤 VM을 다시 시작하는 복구와 같지 않다. 설정 문서는 중단을 최소화한다고, 개요 문서는 체감되는 중단 없이 옮긴다고 설명한다. 둘 다 애플리케이션이 겪는 영향을 수치로 보장하지 않으므로 중단 여부와 시간은 실제 서비스에서 검증한다는 운영 기준을 둔다.

## VMware 스냅샷은 독립 백업이 아니다

2026-11-04 확인한 Broadcom의 vSphere ESXi 8.x/ESX 9.x 및 vCenter Server 8.x/9.x 안내에서 스냅샷 파일은 원본 가상 디스크의 변경 기록이며, 스냅샷을 만든 뒤의 변경을 delta 디스크에 저장한다. 원본 디스크가 삭제되면 스냅샷 파일만으로 VM을 복구할 수 없다.

같은 안내는 단일 스냅샷을 72시간 넘게 유지하지 말라고 권고한다. 오래 남길수록 변경 파일이 커져 공간과 성능에 영향을 줄 수 있기 때문이다. 이 시간을 모든 클라우드 스냅샷의 공통 제한으로 일반화하지 않는다. 백업 도구가 만든 스냅샷도 백업 완료 후 정리 여부를 확인한다. 스냅샷 종류별로 백업으로 볼 수 있는지는 [[Backup-Restore|백업과 복원]]의 구분을 따른다.

## SDDC는 세 가상화를 한 운영 계층으로 묶는다

소프트웨어 정의 데이터센터(SDDC, Software-Defined Data Center)는 서버 가상화에 [[Storage-Access-Models#소프트웨어 정의 스토리지|소프트웨어 정의 스토리지]]와 [[Software-Defined-Networking|소프트웨어 정의 네트워킹]]을 더하고, 세 자원의 배포와 설정을 하나의 관리 계층에서 자동화하는 구성을 부르는 업계 용어다. 이 일반 정의는 입문 영상의 설명이며, 대조한 VCF 5.2와 9.0 문서에는 SDDC를 직접 정의한 문장이 없었다. VMware Cloud on AWS 문서처럼 SDDC를 자기 제품의 배포 단위로 정의하는 경우도 있으므로, 제품마다 무엇을 소프트웨어가 맡는지 구성 요소 단위로 확인한다.

VMware Cloud Foundation(VCF)이 한 예다. Broadcom의 VCF 5.2 소개 문서는 VCF가 컴퓨트, 스토리지, 네트워크, 컨테이너와 클라우드 관리를 위한 소프트웨어 정의 서비스 묶음을 제공하고 SDDC의 배포와 수명주기 관리를 자동화한다고 설명한다. 같은 버전의 설계 문서는 SDDC Manager가 배포, 구성, 패치와 업그레이드 같은 전체 수명주기 작업을 맡는다고 설명한다. management domain에 배치한 SDDC Manager가 workload domain 생성, ESXi 호스트 추가와 제거, 가상 인프라 구성 요소의 수명주기 관리를 하며, 소프트웨어 번들로 새 domain을 배포하고 기존 domain을 패치한다. VCF 9.0 문서에서는 갱신 바이너리를 VCF Operations로 관리하고, 유지보수 릴리스에서 fleet 수준의 관리 구성 요소를 먼저 갱신한다(VCF Operations fleet management appliance, 이어서 VCF Operations 인스턴스, 나머지는 원하는 순서). 그 뒤 핵심 구성 요소를 SDDC Manager, NSX, vCenter, ESX 호스트, vSAN 순서로 갱신하라고 안내한다. 5.2의 설계 그림은 SDDC Manager가 NSX, vCenter Server, ESXi와 Aria Suite Lifecycle의 수명주기를 관리한다고 표시하므로, 갱신을 실행하는 도구가 버전에 따라 다르다. 운영 중인 버전의 문서로 다시 확인한다.

**판단 기준:**

- **자동화는 수작업을 없애지 않고 옮긴다.** 하나의 관리 콘솔이 배선과 장비별 설정을 대신하더라도 물리 서버, 케이블, 전원과 용량 계획은 남는다. 관리 계층 자체가 갱신 순서와 호환 버전 묶음을 지켜야 하는 운영 대상이 된다.
- **공통 관리 계층은 공통 장애 지점이 될 수 있다.** 위 [[#실행 격리와 가용성을 나눈다|실행 격리와 가용성]]의 원칙처럼 관리 계층의 장애나 잘못된 갱신이 여러 domain에 영향을 줄 수 있는지 확인한다.
- **퍼블릭 클라우드와 같다고 보지 않는다.** 클라우드도 자원을 소프트웨어로 제공하지만 사업자마다 가상화 기술과 책임 경계가 다르다. 특정 사업자가 VMware 제품 위에서 운영된다고 가정하지 않는다. 서비스 모델별 책임은 [[Cloud-Service-Models|클라우드 서비스 모델과 운영 책임]]에서 본다.
- 배포 기간이 몇 주에서 몇 분으로 줄어든다는 식의 효과 수치는 환경과 자동화 범위에 달린 주장이므로 도입 근거로 쓰기 전에 자기 환경에서 측정한다.

## 지원 종료는 게스트 OS와 하이퍼바이저를 따로 센다

가상화 환경에는 게스트 OS와 하이퍼바이저라는 두 수명주기가 겹친다. 둘의 지원 종료가 같은 해에 오면 OS 이전과 하이퍼바이저의 버전 업그레이드나 교체를 함께 계획할지 검토한다. 2027년이 그런 해다(2026-11-30 공식 문서 기준). 두 종료일은 약 9개월 떨어져 있고, 하이퍼바이저 쪽 선택지에는 같은 제품군의 새 버전(VCF 9나 VVF 9)으로 올리는 길도 있다.

| 대상 | 종료 시점 | 종료 뒤 |
|---|---|---|
| Windows Server 2016 | 연장 지원 종료 2027-01-12(Fixed Lifecycle Policy, mainstream 지원은 2022년 1월에 이미 종료) | ESU로 최대 3년(2030-01-08까지) 보안 업데이트를 받을 수 있다. Standard와 Datacenter 에디션이 대상이다. Commercial Licensing과 Azure Arc 중 구매 경로에 따라 과금 방식이 다르다 |
| vSphere 7(ESXi, vCenter) | 일반 지원 종료 2025-10-02 | 이미 지난 날짜다 |
| vSphere 8(ESXi, vCenter, vSAN 8.x) | 일반 지원 종료 2027-10-11 | Broadcom은 이후 기술 지원과 새 패치가 없다고 안내하고 VCF 9나 VVF 9 채택을 권한다. 2025-08 VMware 블로그는 별도 구매하는 2년 Extended Support를 언급하지만 이 KB에는 그 언급이 없으므로, 계획에 넣기 전에 제공 여부와 조건을 Broadcom에 확인한다 |

- **ESU는 라이선스 조건이 붙는다.** 온프레미스 ESU는 유효한 Software Assurance, 구독 라이선스(CSP 포함) 또는 SPLA 파트너의 License-Included 서비스 중 하나가 있어야 산다. 이 자격 조건에 OEM 라이선스만 가진 경우는 들어 있지 않다. Windows Server 2016 절은 ESU 대상 서버에 접속하는 CAL과 External Connector License에도 유효한 Software Assurance나 그에 준하는 구독 라이선스를 요구한다. Windows Server 2016 ESU는 Azure에서도 무료가 아닌 유료 제공이다.
- **지원 종료는 정지가 아니다.** 서버는 계속 동작하지만 새 취약점에 대한 공식 패치가 끊긴다. 제3자 유지보수는 공식 패치를 대신하지 않는다는 점을 위험으로 적어 둔다.
- **이전 대상의 운영 방식도 확인한다.** Windows Server 2025는 Azure Arc에 연결하면 재시작 없이 보안 업데이트를 적용하는 Hotpatch를 쓸 수 있다. 다만 3개월마다 누적 업데이트 기준선(baseline)을 적용할 때, 제로데이 대응처럼 예고 없이 나오는 비계획 기준선, Hotpatch 대상이 아닌 업데이트(드라이버, 펌웨어, .NET 등)에는 여전히 재시작이 필요하다. 자동 롤백을 지원하지 않아 문제가 된 업데이트를 되돌릴 때도 재시작이 든다.
- **일정은 이전 기간을 거꾸로 계산한다.** 검토, 시험 구축, 이전과 안정화에 걸리는 시간을 종료일에서 빼서 시작일을 정한다. 중요 업무는 기존 환경에 두고 옮기기 쉬운 워크로드부터 옮기는 단계적 전환도 선택지로 검토한다.

새 서버 버전에 맞는 CAL 버전 규칙과 하이퍼바이저 대체 제품의 에디션, 클러스터 한도와 이전 도구는 판매 경로와 계약에 따라 다르므로 견적 시점의 공급사 문서로 다시 확인한다. 위 표의 날짜는 공급사가 바꿀 수 있으므로 계획 전에 원문을 다시 본다.

## 이해 확인과 검증 범위

- VM 네 대에 각각 vCPU를 늘려도 물리 호스트의 처리 능력이 그대로인 이유는 무엇인가?
- OEM 라이선스로만 Windows Server 2016을 쓰는 고객이 2027년 이후에도 보안 업데이트를 받으려면 무엇이 필요한가?
- 실행 중 이동, 장애 후 재시작과 백업 복원을 어떤 실패 상황에서 각각 사용하는가?
- VMware의 변경 스냅샷만 남겼을 때 원본 디스크 손실을 복구할 수 없는 이유는 무엇인가?
- SDDC의 관리 계층이 자동화한 뒤에도 사람이 계속 확인해야 하는 것은 무엇인가?

공식 개념 설명과 제품 운영 문서를 대조했다. 실제 VM 생성, 장애 조치와 복원 시험은 수행하지 않았다. 지원 종료 절은 2026-11-30 Microsoft 수명주기 페이지와 ESU FAQ, Hotpatch 문서, Broadcom KB와 VMware 블로그만 대조했다. 새 서버 버전에 접속하는 CAL의 버전 규칙은 공식 문서로 확인하지 못해 단정하지 않았다. SDDC 절은 2026-11-14 Broadcom의 VCF 5.2 소개와 설계 문서, 9.0 수명주기 문서만 대조했고 VCF를 직접 구축하지 않았다.

## 출처

- [What is a Hypervisor? — AWS](https://aws.amazon.com/what-is/hypervisor/) — 자원 할당, Type 1/2와 KVM 분류, 공유 하이퍼바이저의 영향 범위.
- [Microsoft Learn, Hyper-V Architecture](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/architecture) — 파티션, 물리 장치 접근과 가상 장치 경로.
- [Red Hat Enterprise Linux 7, Overcommitting Virtualized CPUs](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/virtualization_deployment_and_administration_guide/sect-overcommitting_with_kvm-overcommitting_virtualized_cpus) — CPU 시간 공유, 높은 부하의 영향과 운영 전 시험. 과거 버전의 비율 권고는 일반화하지 않았다.
- [Microsoft Learn, Live Migration Overview](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/manage/live-migration-overview)
- [Microsoft Learn, Set up hosts for live migration without Failover Clustering](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/deploy/set-up-hosts-for-live-migration-without-failover-clustering) — 도메인과 인증 조건, Windows Server 2025의 CredSSP 제한, 이동 네트워크.
- [Microsoft Learn, Credential Guard considerations and known issues](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues) — 원본 호스트의 Credential Guard와 CredSSP 위임에 따른 라이브 마이그레이션 실패 조건.
- [Microsoft Learn, Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — Windows Server 2025의 기본 활성화 조건.
- [Microsoft Learn, Failover Clustering](https://learn.microsoft.com/en-us/windows-server/failover-clustering/failover-clustering-overview)
- [Broadcom, Best practices for using VMware snapshots in the vSphere environment](https://knowledge.broadcom.com/external/article/318825/best-practices-for-using-vmware-snapshots.html)
- [YouTube, 동국시스템즈 IT 채널, 가상화란? 서버 한 대가 여러 대가 되는 원리](https://www.youtube.com/watch?v=A6dsy9CTvII) — 2026-10-27 공개(전사 메타데이터 기준) 강의로 이 문서의 계기다. 서버 사용률, 서버 통합 비율과 이동 정지 시간 수치는 일반 기준값으로 채택하지 않았다.
- [Broadcom TechDocs, VMware Cloud Foundation Overview (VCF 5.2)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-5-2-and-earlier/5-2/getting-started-with-vcf-5-2/natively-integrated-stack.html) — 2026-11-14 컴퓨트, 스토리지, 네트워크의 소프트웨어 정의 서비스와 SDDC 배포 자동화 설명 대조.
- [Broadcom TechDocs, About Software-Defined Data Centers (VMware Cloud on AWS)](https://techdocs.broadcom.com/us/en/vmware-cis/cloud/vmware-cloud-on-aws/SaaS/operations-guide/about-software-defined-data-centers.html) — 제품 범위의 SDDC 정의가 있음을 확인한 검증 단계의 출처.
- [Broadcom TechDocs, SDDC Manager Design for VMware Cloud Foundation (VCF 5.2)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-5-2-and-earlier/5-2/vcf-design-5-2/vcf-sddc-manager-design.html) — 2026-11-14 SDDC Manager의 배포와 수명주기 관리 범위 대조.
- [Broadcom TechDocs, Lifecycle Management of VCF Core Components (VCF 9.0)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-0/lifecycle-management/lifecycle-management-of-vcf-core-components.html) — 2026-11-14 핵심 구성 요소의 갱신 순서 대조.
- [Microsoft Learn, Windows Server 2016 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2016) — 2026-11-30 Fixed Lifecycle Policy와 ESU 1~3년 차 기간 대조. 이 페이지는 연장 지원 종료를 1/13/2027 06:59:59로 표시하며, 본문의 2027-01-12는 ESU FAQ 표의 날짜를 따랐다.
- [Microsoft Learn, Extended Security Updates FAQ](https://learn.microsoft.com/en-us/lifecycle/faq/extended-security-updates) — 2026-11-30 Windows Server 2016 ESU 대상 에디션, SA와 구독 라이선스 자격 조건, CAL의 SA 요구, Commercial Licensing과 Azure Arc 구매 경로, Azure 유료 제공 대조. FAQ 일부 문장의 2026년 종료 표기는 수명주기 페이지와 ESU 표에 맞지 않아 따르지 않았다.
- [Microsoft Learn, Hotpatch for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/hotpatch) — 2026-11-30 Azure Arc 연결 조건, 계획 및 비계획 기준선의 재시작, 대상이 아닌 업데이트와 롤백 미지원 대조.
- [Broadcom, End of General Support for vSphere 8.0](https://knowledge.broadcom.com/external/article/459135/end-of-general-support-for-vsphere-80.html) — 2026-11-30 ESXi, vCenter, vSAN 8.x의 일반 지원 종료일 대조.
- [Broadcom, Upcoming End of Service for vSphere 8, vSAN 8, Aria 8, NSX 4 and VCF 5 product suite](https://knowledge.broadcom.com/external/article/456708/upcoming-end-of-service-for-vsphere-8-vs.html) — 2026-11-30 종료 뒤 기술 지원과 패치 중단, VCF 9와 VVF 9 권고 대조.
- [SAP Customers Running on VMware vSphere 7 — VMware Cloud Foundation Blog](https://blogs.vmware.com/cloud-foundation/2025/08/01/sap-customers-running-on-vmware-vsphere-7-call-to-action/) — 2025-08-01. vSphere 7 일반 지원 종료일과 vSphere 8의 선택적 2년 Extended Support 언급 대조.
- [YouTube, 동국시스템즈 IT 채널, 2027년, 고객 서버실에 알람이 두 번 울린다](https://www.youtube.com/watch?v=3a81eJqk-YY) — 2026-11-17 공개 파트너 브리핑으로 지원 종료 절의 계기다. 특정 대체 제품의 구성, 세대별 전환 조건과 이전 도구 일정은 공식 문서로 대조하지 않아 채택하지 않았다.
- [YouTube, 길리랩, #NW 0021 - 데이터센터가 소프트웨어가 된다?! SDDC 90초 완벽 정리](https://www.youtube.com/watch?v=VBC27TIshIE) — 2026-11-01 공개 입문 영상으로 SDDC 절의 계기다. 퍼블릭 클라우드가 SDDC 기술 위에서 운영된다는 설명과 배포 기간 단축 수치는 공식 출처로 대조하지 못해 채택하지 않았다.

## 관련 문서

- [[Cloud-Service-Models|클라우드 서비스 모델과 운영 책임]]
- [[EC2-Compute|EC2 컴퓨트와 Nitro]]
- [[DR-Strategy|재해복구 전략]]
- [[Backup-Restore|백업과 복원]]
- [[VM-Guest-to-Host-Escape|VM 격리와 게스트 탈출]]
- [[VDI-Performance-Diagnosis|VDI 성능 진단]]
