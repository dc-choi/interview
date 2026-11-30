---
tags: [infrastructure, cloud, hosting, vercel, cloudflare, r2, s3, egress, dns, email, oci, coolify, self-hosting]
status: done
verified_at: 2026-11-16
category: "인프라&클라우드(Infrastructure&Cloud)"
aliases: ["Cloudflare vs Vercel Hosting", "1인 제품 호스팅 플랫폼 선택", "Vercel과 Cloudflare"]
---

# 1인 제품 호스팅 플랫폼 선택: Vercel과 Cloudflare

1인 개발자나 작은 팀이 웹 제품을 올릴 때 호스팅 플랫폼은 배포 편의만으로 고르면 나중에 약관, 도메인 운영과 트래픽 비용에서 다시 옮기게 된다. Vercel은 프런트엔드 프레임워크 배포 경험에 강하고, Cloudflare는 DNS, CDN, 보안, 엣지 실행과 스토리지를 한 계정에서 묶는 쪽에 강하다. 선택은 제품의 수익화 여부, 도메인과 이메일 운영, 정적 파일 트래픽, 백엔드와 DB 연동이라는 네 축으로 판단한다. 관리형 플랫폼 대신 무료 VM에 자체 호스팅 PaaS를 올리는 대안은 운영 책임을 함께 비교하고, 플랫폼이 문을 닫을 때의 이전 경로도 미리 본다.

이 문서의 가격, 한도와 약관은 2026-09-29 공식 페이지 기준이며, Vercel cron 한도는 2026-10-12에, OCI Always Free와 Coolify는 2026-11-13에, Val Town 종료 일정과 Deno 런타임 지원 기간은 2026-11-16에 대조했다. 요금제는 자주 바뀌므로 결정 시점에 다시 확인한다.

## 판단 축

### 1. 무료 플랜의 상업 이용 조건

- **Vercel Hobby**: Fair Use Guidelines가 Hobby 팀을 비상업 개인 용도로 제한하고, 상업 이용에는 Pro 또는 Enterprise가 필요하다고 명시한다. 방문자 결제 처리, 제품이나 서비스 판매 광고, 사이트 제작이나 호스팅 대가 수령, 광고 게재가 상업 이용의 예이고, 기부 요청은 상업 이용에 해당하지 않는다.
- **Cloudflare**: Self-Serve Subscription Agreement에서 무료 플랜을 비상업으로 한정하는 조항은 확인하지 못했다. 다만 과도한 부하를 금지하고, 비엔터프라이즈 고객이 CDN으로 동영상이나 대용량 파일 비중이 큰 트래픽을 서빙하면 접근을 제한할 수 있다는 조항이 있다. 상업 이용 가능 여부는 약관 원문으로 직접 확인한다.
- **Cloudflare Workers Free**: 하루 100,000 요청과 호출당 CPU 10ms 한도가 있고, 정적 자산 요청은 무료이며 한도가 없다. 유료 플랜은 계정당 월 최소 5달러부터다.

광고나 결제가 붙는 순간 Vercel은 유료 전환이 전제가 된다. 수익화 전 실험 단계인지, 처음부터 판매할 제품인지로 첫 분기를 가른다.

### 2. DNS, 배포, CDN과 보안의 통합 관리

Cloudflare에 도메인 DNS를 두면 DNS 레코드, 프록시 CDN, TLS 인증서, 기본 보안 설정과 Pages, Workers 배포를 한 대시보드에서 관리할 수 있다. Vercel도 도메인과 CDN을 제공하지만, DNS와 보안 정책을 다른 곳에서 관리하면 설정 지점이 둘로 나뉜다. 대신 Cloudflare는 기능 표면이 넓어 처음 쓰는 사람에게 인터페이스가 복잡하게 느껴질 수 있다. DNS와 CDN 기본 개념은 [[DNS|DNS]], [[CDN|CDN]]을 참고한다.

### 3. 도메인 이메일

Cloudflare Email Routing은 커스텀 도메인 주소로 들어오는 메일을 검증된 목적지 주소나 Worker로 전달하는 **수신 전용** 기능이다. 공식 한도는 도메인당 라우팅 규칙 200개, 계정 전체 검증 목적지 주소 200개, 수신 메시지 25MiB다.

같은 도메인 주소로 메일을 **보내려면** 별도 발신 수단이 필요하다. Cloudflare의 Email Sending, Google Workspace 같은 메일 서비스, 트랜잭션 메일 서비스 중 하나를 고르고 SPF, DKIM, DMARC를 맞춘다. 개인 Gmail로 받는 것까지만 되고 그 주소로 답장이 안 되는 문제가 여기서 생긴다.

### 4. 오브젝트 스토리지와 egress

| 항목 | Cloudflare R2 Standard | Amazon S3 Standard (us-east-1) |
|---|---|---|
| 인터넷으로 나가는 전송 | 과금 없음 | 월 100GB(전 서비스, 전 리전 합산) 무료 뒤 첫 10TB는 GB당 0.09달러, 이후 구간별로 단가 하락 |
| 같은 리전 AWS 서비스로 전송 | 해당 없음 | 과금 없음 |
| 저장 | GB-월 0.015달러, 월 10GB 무료 | 별도 요금표 확인 |
| 요청 | Class A 백만 건당 4.50달러, Class B 백만 건당 0.36달러, 무료 할당 있음 | 요청 유형별 요금 |

R2의 이점은 사용자에게 파일을 인터넷으로 직접 내려주는 트래픽이 클 때 가장 크다. 반대로 데이터를 같은 리전의 EC2, Lambda 같은 AWS 서비스에서만 읽는다면 S3의 리전 내 전송은 과금되지 않으므로 egress 차이가 사라진다. 프라이빗 서브넷에서 S3에 접근할 때는 NAT Gateway 처리 요금을 피하도록 Gateway Endpoint를 둔다. 또 S3 앞에 CloudFront를 두면 S3에서 CloudFront로 가는 전송은 과금되지 않지만 CloudFront 자체의 전송 요금이 붙는다. 비용 구조는 [[Egress-Cost|데이터 전송 비용]]을 참고한다.

S3 대비 최대 90% 절감 같은 수치는 인터넷 전송 비중이 큰 특정 사용 패턴의 결과다. 자기 트래픽의 전송 경로별 용량으로 다시 계산한다.

### 5. 관리형 플랫폼 대신 무료 VM과 자체 호스팅 PaaS

Vercel 같은 관리형 플랫폼의 요금 대신 무료 VM에 자체 호스팅 PaaS를 올리는 선택지도 있다. 한 예가 Oracle Cloud Infrastructure(OCI) Always Free의 Arm VM에 Coolify를 설치하는 구성이다. 아래는 2026-11-13 공식 문서 기준이다.

- **OCI Always Free 자원**: `VM.Standard.A1.Flex`(Ampere A1)는 월 1,500 OCPU 시간과 9,000 GB 시간이 무료이며 Always Free 테넌시 기준 2 OCPU와 메모리 12GB에 해당한다. 한 대에 몰거나 두 대로 나눌 수 있다. 블록 볼륨은 부트 볼륨과 합쳐 200GB, 인터넷으로 나가는 전송은 월 10TB까지 무료다.
- **OCI의 조건**: Always Free 컴퓨트와 볼륨은 테넌시의 홈 리전에만 만들 수 있고, A1 인스턴스는 South Korea North(춘천)에서 만들 수 없다. 7일 동안 CPU 95번째 백분위 사용률, 네트워크 사용률과 메모리 사용률(A1만 해당)이 모두 20% 미만이면 유휴 인스턴스로 보고 회수할 수 있다. 트래픽이 적은 실험용 서버일수록 이 조건에 걸리기 쉽다.
- **Coolify의 역할**: Git 웹훅이나 배포 버튼으로 커밋을 받아 Nixpacks, Dockerfile, Docker Compose 등으로 빌드하고, 기본 프록시인 Traefik이 `https://` 도메인의 TLS 인증서를 자동으로 발급한다. PostgreSQL, MySQL, MongoDB, Redis 같은 DB를 단일 컨테이너로 띄울 수 있다. 최소 사양은 2코어, RAM 2GB, 디스크 10GB이고 amd64와 arm64를 지원한다. 자체 호스팅은 라이선스 비용이 없고 인프라 비용만 든다. A1의 1 OCPU는 코어 1개이므로 무료 할당만으로 Coolify를 돌리려면 2 OCPU를 한 인스턴스에 모은다.
- **운영 책임이 옮겨 온다**: OS 갱신, SSH와 방화벽, DNS, Coolify 자체의 갱신과 복구는 사용자의 몫이다. 원클릭 DB는 복제와 장애 조치가 없는 단일 컨테이너다. 백업은 `pg_dump` 같은 엔진별 덤프이고 PITR이 아니며, 기본으로는 같은 서버의 `/data/coolify/backups`에 남는다. 서버를 잃으면 백업도 함께 잃으므로 백업 일정마다 S3 호환 스토리지를 켜서 서버 밖에 사본을 둔다. Redis는 백업 화면이 없다. Coolify와 같은 서버에서 빌드를 돌리면 자원 사용이 커져 서버가 응답하지 않을 수 있어 별도 빌드 서버를 둘 수 있다.
- **설치 직후 노출 위험**: 설치 뒤 `http://<서버 IP>:8000`의 등록 화면에 먼저 들어온 사람이 관리자 계정이 되어 서버의 root 권한을 얻을 수 있으므로 설치 직후 바로 관리자 계정을 만든다. 복구에 필요한 `APP_KEY`가 든 `/data/coolify/source/.env`도 따로 백업한다.

월 서버비가 0원이라는 말은 이 조건 안에서만 성립한다. 서버 한 대에 여러 제품을 모으면 그 서버의 장애, 회수와 계정 정지가 모든 제품에 동시에 미친다. 고객과 계약한 서비스라면 백업 복원 연습과 외부 관측 경로를 먼저 갖추고, 운영 시간을 비용에 넣어 관리형 플랫폼 요금과 비교한다([[Self-Hosting-Small-Server|소형 서버 셀프호스팅]]).

### 6. 플랫폼의 존속과 이전 경로

작은 관리형 플랫폼은 요금이나 약관을 바꾸는 데서 그치지 않고 서비스를 닫을 수 있다. Val Town은 2026-11-10 클라우드 컴퓨팅 시장에서 사업적으로 경쟁하지 못했다며 단계적 종료를 발표했다. 당일 신규 가입, 요금제 업그레이드와 과금을 멈추고 기존 구독은 무료로 유지하고 연간 선결제 고객에게는 일부를 환불한다고 했다. 2026-12-10 코드를 읽기 전용으로 바꾸되 SQLite와 Blob 스토리지는 이 전환에서 뺐고, 앱은 2027-01-10 호스팅 종료까지 실행되며, 2027-02-01 소스를 공개할 계획이다. 이전 안내는 Cloudflare, Vercel, Netlify, Render와 GitHub별 가이드와 AI 에이전트용 이전 프롬프트를 제공하고, 이전한 앱을 검증해 데이터를 동기화한 뒤 기존 `*.val.run` URL을 새 주소로 리디렉션하며 외부 서비스에 등록한 webhook URL은 각 제공자에서 직접 바꾸라고 한다.

플랫폼이 기대는 런타임도 이전 범위에 들어간다. Val Town은 [[Deno-Runtime|Deno]] 런타임 위에서 돌았고, Deno는 2026-10-09 팀 전체가 Cloudflare에 합류하며 런타임을 1년 더 월간 버그 수정과 보안 업데이트로 지원하고 Deno Deploy는 6개월 뒤 닫는다고 발표했다. 그래서 Val Town 이전 안내는 Node, Bun이나 Cloudflare Workers, Vercel Functions 같은 제공자 런타임으로 옮기라고 권한다. 플랫폼을 고를 때는 코드와 데이터를 꺼내는 방법, 공개 URL과 webhook을 옮기는 방법, 플랫폼 밖에서도 그대로 도는 런타임인지를 함께 본다(적용 제안).

## 예시

- **광고가 붙은 개인 블로그**: 광고 게재가 상업 이용이므로 Vercel이면 Pro가 필요하다. Cloudflare Pages로 정적 배포하고 DNS와 이메일 수신 전달을 함께 두는 구성은 Cloudflare 약관과 한도를 확인한다는 전제에서 무료 범위에 들어올 수 있다.
- **이미지와 다운로드 파일이 많은 서비스**: 인터넷 전송량이 비용을 좌우하므로 R2 같은 egress 무과금 스토리지를 우선 비교한다. 동영상 위주라면 CDN 약관 제한과 전용 스트리밍 상품을 먼저 확인한다.
- **백엔드가 AWS에 있는 서비스**: 파일을 주로 서버가 처리한다면 같은 리전의 S3가 더 단순할 수 있다. 호스팅만 옮겨도 DB 연결 방식은 그대로 남는다.

## 트레이드오프와 한계

- 프레임워크 기능 지원 범위가 다르다. 특정 프레임워크의 서버 렌더링이나 이미지 최적화 기능이 엣지 런타임에서 동일하게 동작하는지 옮기기 전에 확인한다.
- DB 연동은 별도 검증 영역이다. 엣지 런타임에서 TCP 연결, 커넥션 풀과 지역 간 지연이 어떻게 되는지는 선택한 DB와 드라이버 기준으로 따로 확인해야 하며 이 문서는 다루지 않는다.
- 한 벤더에 DNS, CDN, 배포, 스토리지를 모으면 관리가 쉬워지는 대신 계정 장애나 정책 변경의 영향 범위도 커진다.
- 무료 한도와 가격은 공지로 바뀐다. 약관 위반 시 계정 정지 위험이 비용 절감보다 크다.
- 무료 플랜은 비용과 약관뿐 아니라 설계 값도 제한한다. Vercel Hobby의 cron은 프로젝트당 100개까지 둘 수 있지만 최소 간격이 하루 1회이고, 1시로 지정하면 1시 정각부터 1시 59분 사이 어느 때든 실행된다. 하루 1회보다 자주 도는 표현식은 배포 단계에서 실패한다. 메일 발송 예약이나 정산처럼 더 자주 돌아야 하는 작업은 Pro 플랜이나 다른 스케줄러를 전제로 한다. 배포를 통과시키려고 에이전트가 주기를 낮췄다면 업무 동작이 바뀐 것이므로 결정 기록과 대조한다.

## 적용 점검

- 광고, 결제, 판매 링크처럼 상업 이용에 해당하는 요소가 있는가, 그렇다면 무료 플랜 약관이 허용하는가
- 도메인 메일을 받기만 하면 되는가, 그 주소로 보내기도 해야 하는가
- 월간 인터넷 전송량과 파일 크기 분포는 얼마인가, 전송이 AWS 리전 안에서 끝나는가
- DNS와 보안 정책을 어디에서 관리하고, 벤더를 옮길 때 무엇을 다시 설정해야 하는가
- 서버 렌더링, 이미지 최적화, DB 연결처럼 런타임 의존 기능을 이전 전에 검증했는가
- 메일 발송 예약, 정산 같은 주기 작업의 빈도와 실행 시각 정밀도가 쓰려는 플랜의 cron 한도 안에 드는가
- 무료 VM에 자체 호스팅한다면 홈 리전, 유휴 회수 조건, 단일 서버 장애 범위와 DB 백업 복원을 누가 어떻게 맡는가
- 플랫폼이 종료되면 코드, 데이터, 공개 URL과 webhook을 어디로 옮기고, 그 플랫폼이 기대는 런타임은 언제까지 지원되는가

## 출처

- [Vercel Docs, Fair Use Guidelines](https://vercel.com/docs/limits/fair-use-guidelines)
- [Vercel Docs, Usage & Pricing for Cron Jobs](https://vercel.com/docs/cron-jobs/usage-and-pricing) — 2026-07-15 갱신본을 2026-10-12에 대조
- [Cloudflare, Self-Serve Subscription Agreement](https://www.cloudflare.com/terms/)
- [Cloudflare Docs, Workers Pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Cloudflare Docs, Email Routing](https://developers.cloudflare.com/email-routing/)
- [Cloudflare Docs, Email Routing Limits](https://developers.cloudflare.com/email-routing/limits/)
- [Cloudflare Docs, R2 Pricing](https://developers.cloudflare.com/r2/pricing/)
- [AWS, Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Oracle Cloud Infrastructure Documentation, Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- [Oracle Cloud Infrastructure Documentation, Compute Shapes](https://docs.oracle.com/iaas/Content/Compute/References/computeshapes.htm)
- [Coolify Docs, Start with Self-hosted](https://coolify.io/docs/start-with-self-hosted)
- [Coolify Docs, Self Hosted vs Coolify Cloud](https://coolify.io/docs/core/selfhosted-cloud-comparison)
- [Coolify Docs, Build and Deployment Model](https://coolify.io/docs/core/build-deployment-model)
- [Coolify Docs, Networking in Coolify](https://coolify.io/docs/core/networking-in-coolify)
- [Coolify Docs, Databases](https://coolify.io/docs/databases)
- [Val Town Docs, Migration guide](https://docs.val.town/migration) — 2026-11-16 읽기 전용 전환, 이전 절차와 권장 런타임 대조
- [Val Town is winding down — Val Town Blog, Steve Krouse](https://blog.val.town/winding-down) — 2026-11-10 게시
- [Deno is joining Cloudflare — Deno Blog](https://deno.com/blog/cloudflare) — 2026-10-09 게시. 런타임 지원 기간과 Deno Deploy 종료 예정을 2026-11-16 대조
- [Val Town, 단계적으로 서비스 종료 — GeekNews](https://news.hada.io/topic?id=36961)
- [Vercel에서 Cloudflare로 이전 후기 — Threads, chamyworks](https://www.threads.com/@chamyworks/post/DcNn-dQkvM-)
- [스토리지는 Cloudflare R2 — Threads, catlovessubakba](https://www.threads.com/@catlovessubakba/post/DW-aobrElRk)
- [YouTube, 양실장의 바이브코딩대학, 3시간 순삭) 55개 기술 의사결정, 소스코드 해설까지! 현존 바이브코딩 기본 강의 중 가장 실전적인 강의](https://www.youtube.com/watch?v=K6Rsy-pHBi0) — 2026-08-18, 2:49:38에 Hobby 배포를 위해 에이전트가 메일 예약 작업을 하루 1회로 낮춘 시연 사례

## 관련 문서

- [[Cloud-Service-Models|IaaS/PaaS/FaaS/SaaS]]
- [[Egress-Cost|데이터 전송 비용]]
- [[CDN|CDN]]
- [[DNS|DNS]]
- [[S3-Security-Cost|S3 보안과 비용]]
- [[Self-Hosting-Small-Server|소형 서버 셀프호스팅]] — 자체 호스팅으로 옮겨 오는 운영 범위
- [[Fullstack-BaaS-Boundaries|풀스택 프레임워크와 BaaS의 경계]] — Supabase 무료 플랜 조건과 종속 범위
- [[Deno-Runtime|Deno 런타임]] — Cloudflare 합류 뒤 런타임과 Deno Deploy의 유지 계획
- [[Platform-Exit-Design|플랫폼 종속과 이탈 설계]] — 종속의 네 층, 어댑터 경계와 데이터 출구, 종료 공지 뒤의 이전 순서
