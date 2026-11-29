---
tags: [infrastructure, network, dns]
status: done
category: "Infrastructure & Cloud"
aliases: ["DNS", "DNS 구조", "도메인 네임 시스템"]
verified_at: 2026-10-07
---

# DNS (Domain Name System)

도메인 이름을 IP 주소를 비롯한 리소스 레코드로 해석하는 인터넷의 분산 디렉터리. 단순 변환기가 아니라 전 세계 수억 개의 도메인을 한 서버에 몰지 않고 루트 → TLD → 권한 네임서버로 이어지는 계층 구조로 나눠 관리하는 시스템이다. 사람은 `google.com`을 기억하고, DNS는 그 이름에 해당하는 `142.250.207.46` 같은 주소를 찾아 준다. AWS의 구현(호스팅 영역, 라우팅 정책, Alias)은 [[Route53]] 참고.

## hosts 파일에서 DNS로

초기 ARPANET에서는 NIC가 관리하는 단일 파일 `HOSTS.TXT`에 호스트 이름과 주소를 적고 모든 호스트가 FTP로 받아 갔다. RFC 1034는 이 방식의 한계를 셋으로 든다. 새 버전을 배포하는 데 드는 전체 네트워크 대역폭이 호스트 수의 제곱에 비례했고, 각 조직은 자기 이름과 주소를 바꾸고도 NIC가 파일을 고칠 때까지 기다려야 했으며, 조직 안의 구조를 이름에 담고 싶어 했다. 그래서 점(.)으로 계층을 나누고 계층마다 관리를 위임하는 분산 데이터베이스가 나왔다.

로컬 `hosts` 파일은 지금도 남아 있다. IP와 이름을 한 줄에 적으면 그 단말에서만 이름이 그 IP로 해석되므로 DNS 전환 전 새 서버 확인이나 스테이징 검증에 쓴다. 단말 하나의 설정이라 운영 해법이 아니고, 변조되면 피싱 사이트로 유도하는 공격 경로가 된다(아래 DNS 보안 절). hosts와 DNS 중 무엇을 먼저 보는지는 아래 캐싱 절처럼 OS와 설정에 따라 다르다.

## 도메인 이름 구조

`lecture.awsclass.kr.`을 오른쪽에서 왼쪽으로 읽으면 계층이 드러난다.

- `.` (맨 끝, 보통 생략) — 루트. 생략되지 않은 완전한 형태를 FQDN(Fully Qualified Domain Name)이라 한다.
- `kr` — TLD(최상위 도메인)
- `awsclass.kr` — 등록된 도메인(레지스트런트가 소유하는 단위)
- `lecture` — 서브도메인(레이블)

용어 정리:

- **에이펙스 도메인**(zone apex, 루트 도메인) — 한 존의 최상위 이름. `example.com`뿐 아니라 별도 위임된 `dev.example.com`도 자기 존의 에이펙스가 될 수 있음
- **서브도메인** — `www.example.com`, `mail.example.com`처럼 앞에 레이블이 붙은 형태
- **호스트명과 도메인명** — `www.naver.com`의 `www`를 호스트명, `naver.com`을 도메인명이라 부르는 것은 FQDN의 첫 레이블을 호스트명으로 부르는 관용이다. RFC 9499는 호스트명이 핵심 DNS RFC에서 정의되지 않았고, 레이블이 문자, 숫자와 하이픈 규칙을 따르는 도메인 이름 전체나 기계를 가리키는 이름에도 쓰인다고 정리한다. DNS에서 도메인은 그 이름과 그 아래 이름 공간 전체이므로(RFC 1034) `naver.com` 도메인은 `www.naver.com`을 포함한다
- **.kr의 중간 단계** — KISA는 `example.kr`처럼 `.kr` 바로 아래에 등록하는 형태를 2단계 .kr 도메인, `kisa.or.kr`처럼 co, or, go 같은 속성 구분(KISA 용어로 2단계 공공도메인) 아래에 등록하는 형태를 3단계 .kr 도메인이라 부른다. 속성 구분마다 등록 자격이 다르다(2026-09-30 KRNIC 기준 예: co는 법인 또는 개인, or는 비영리 법인과 단체, go는 행정기관과 입법기관, 사법기관, ac는 대학과 대학원). 이런 계층 덕분에 국제 관리 기구와 국가별 관리 기관이 역할을 나눈다
- `example.com`, `example.org`은 RFC 2606에서 문서/예제용으로 예약된 도메인이라 실제 서비스에 쓰지 않는다

## DNS 레코드

레코드는 도메인이 어떤 정보와 연결되는지를 정의하는 한 줄짜리 규칙이다. 한 도메인이 여러 레코드를 가질 수 있다(`example.com`은 웹 서버 A 레코드, `mail.example.com`은 MX 레코드 식).

| 타입 | 연결 대상 |
|------|-----------|
| A | 도메인 → IPv4 주소 |
| AAAA | 도메인 → IPv6 주소 |
| CNAME | 도메인 → 다른 도메인(별칭). 같은 이름에 다른 레코드와 공존할 수 없고, 에이펙스는 SOA와 NS가 필요하므로 표준 CNAME을 둘 수 없음 |
| MX | 도메인 → 메일 서버 |
| NS | 도메인 → 그 존을 관리하는 권한 네임서버 (위임의 핵심) |
| SOA | 존의 시작 레코드(관리 정보, 시리얼, 갱신 주기) |
| TXT | 임의 텍스트(SPF, DKIM, 도메인 소유 검증) |
| PTR | 역방향 DNS 이름 → 도메인 이름. IP 주소의 역방향 조회 등에 사용 |

라우팅 정책별 레코드와 AWS 전용 Alias 레코드는 [[Route53]]에 상세히 정리.

## 존(Zone)과 존 파일

- **도메인 존** — 한 도메인에 속한 DNS 레코드들의 집합. `example.com`의 A, MX, `www` 레코드가 모두 한 존이다.
- **존 파일** — 그 존 정보를 담은 텍스트 데이터. 권한 네임서버는 이 존 파일을 근거로 질의에 답한다.

위임이 일어나면 한 도메인이 여러 존으로 쪼개질 수 있다(상위 존이 NS 레코드로 하위 존을 다른 네임서버에 위임).

## 계층 구조: 루트 → TLD → 권한 네임서버

모든 도메인 정보를 한 서버에 두면 성능, 장애, 관리가 모두 한계에 부딪힌다. 그래서 DNS는 책임을 계층으로 나눈다.

- **루트 서버** — 탐색의 시작점. 일반적인 웹 도메인 조회에서는 `.kr`을 어느 TLD 서버에 물어야 하는지 위임 정보를 알려 준다. 논리적으로 13개(`a`~`m.root-servers.net`)이며, 초기 IPv4 DNS의 UDP 512바이트 패킷 제한 안에 모든 루트 주소를 담으려는 제약에서 비롯됐다. 실제로는 애니캐스트로 전 세계 여러 물리 인스턴스에 분산돼 안정성과 응답속도를 확보한다. 리졸버는 루트 서버 목록(**루트 힌트 파일**)을 미리 내장한다.
- **TLD 서버** — `.com`, `.kr` 같은 최상위 도메인을 담당. 개별 도메인의 IP가 아니라 그 도메인을 관리하는 권한 네임서버가 누구인지(NS 레코드)를 알려 준다. `.com`/`.net`은 Verisign, `.kr`은 한국인터넷진흥원(KISA) 계열이 운영한다.
- **권한 네임서버**(authoritative name server) — 도메인의 실제 레코드를 보유한 최종 응답자. `awsclass.kr`의 권한 네임서버가 Route 53이면 `lecture.awsclass.kr`, `www.awsclass.kr` 레코드가 그 안에 있다.

루트와 TLD도 각각 자기 존의 권한 서버다. 일반적인 웹 도메인 탐색에서는 위임 경로를 안내하고, 대상 존의 권한 서버가 요청한 레코드를 답한다.

루트 서버 장애가 곧 모든 인터넷 통신의 즉시 중단을 뜻하지는 않는다. 리졸버에 캐시된 응답과 위임 정보를 재사용할 수 있고, 이미 연결된 IP 통신은 매번 DNS를 다시 조회하지 않는다. 장애가 길어지고 캐시가 만료되면 새 이름 해석의 실패가 확산될 수 있다. 2002년 루트 서버 대상 DDoS는 실제 사건이지만 전 세계 인터넷이 일제히 멈춘 사례로 설명해서는 안 된다.

## DNS 리졸버와 조회 흐름

클라이언트가 직접 전 세계 서버를 뒤지지 않는다. 대신 **리졸버**(recursive resolver)가 대신 찾아온다. 보통 ISP가 운영하며, 공용 리졸버로 Google `8.8.8.8`, Cloudflare `1.1.1.1`이 있다.

질의에는 두 종류가 있다.

- **재귀 질의**(recursive) — 클라이언트의 스텁 리졸버가 리졸버에게 "끝까지 찾아서 답만 달라"고 요청
- **반복 질의**(iterative) — 리졸버가 루트 → TLD → 권한 서버를 순회. 각 서버는 답을 모르면 "저기 물어봐"라는 referral로 응답

관련 응답과 위임 캐시가 없는 경우의 `lecture.awsclass.kr` 조회 흐름:

1. 클라이언트 → 리졸버: "이 주소의 IP 줘" (재귀)
2. 리졸버 → 루트: 루트가 "`.kr`은 이 TLD 서버에" 응답
3. 리졸버 → `.kr` TLD: "`awsclass.kr`은 이 네임서버가 관리" 응답
4. 리졸버 → 권한 네임서버: "`lecture.awsclass.kr`은 이 IP" 최종 응답
5. 리졸버 → 클라이언트로 결과 전달, 브라우저가 그 IP로 접속

전통적인 DNS는 UDP/TCP 53번 포트를 사용한다. EDNS가 없는 UDP 응답의 크기 한도는 512바이트이고, EDNS에서는 요청자가 수용할 UDP 크기를 알린다. 응답이 잘려 TC 비트가 설정되면 TCP로 다시 조회할 수 있다. 512바이트를 넘는 모든 응답이 자동으로 같은 전송 경로를 따르는 것은 아니다.

### UDP와 TCP의 선택

UDP는 작은 질의와 응답을 새 연결의 핸드셰이크 없이 교환할 수 있다. 다만 512바이트는 EDNS가 없는 DNS 메시지의 제한이지 UDP 자체의 최대 크기가 아니다. EDNS로 더 큰 UDP 응답을 허용해도 경로 MTU와 IP 단편화에 따른 손실 가능성은 남는다.

RFC 7766은 범용 DNS 구현에 UDP와 TCP 지원을 모두 요구한다. TCP를 UDP 실패 뒤에만 쓰는 것도 아니다. 처음부터 TCP를 선택하거나 기존 연결을 재사용하고 여러 질의를 파이프라이닝할 수 있다. 방화벽에서 UDP 53만 허용하면 작은 응답은 성공해도 TCP가 필요한 조회는 실패할 수 있다.

암호화와 TCP 사용도 같은 조건이 아니다. DoT는 TLS/TCP를 사용하지만, DoH를 HTTP/3로 전송하면 QUIC/UDP를 사용한다. 별도 규격인 DoQ도 QUIC를 사용하며 기본 포트는 UDP 853이다. DNS가 보안 때문에 모두 TCP로 전환한다고 일반화하지 않는다. 이 절은 2026-10-07에 RFC 6891, 7766, 7858, 8484, 9114와 9250을 대조했다.

## 캐싱과 TTL

같은 질의를 매번 루트부터 반복하지 않도록 브라우저, OS와 재귀 리졸버 등이 결과를 캐싱한다. `hosts` 파일과 캐시의 조회 순서는 OS, 애플리케이션과 설정에 따라 다르며, 브라우저가 자체 DNS/DoH 경로를 사용할 수도 있다. DNS 응답 캐시의 유효 기간은 레코드의 **TTL**(Time To Live, 초)을 기준으로 한다.

- TTL이 길면 — 질의 부하/비용 절감, 변경 반영은 느림
- TTL이 짧으면 — 새 응답을 받은 캐시의 만료가 빨라지지만, 이미 저장한 이전 응답을 즉시 무효화하지는 않음. 질의 부하는 증가
- 레코드 변경(서버 이전, 페일오버)을 앞두면 기존 TTL보다 충분히 먼저 TTL을 낮추고, 이전 캐시가 만료된 뒤 변경해 전파 지연을 줄인다

### JVM 이름 해석 캐시는 별도로 확인한다

`dig`가 새 IP를 반환해도 실행 중인 애플리케이션이 같은 주소를 쓰는지는 별도 확인해야 한다. Java의 `InetAddress`는 성공한 조회와 실패한 조회를 자체 캐시하며, 이 수명은 DNS 레코드의 TTL 설정과 구분한다.

- Java SE 8과 21 명세에서 Security Manager가 설치된 경우 성공 조회의 기본 캐시는 무기한이다. 설치되지 않았다면 유한한 구현별 기본값을 사용하므로 모든 JVM이 영구 캐싱한다고 일반화하지 않는다.
- `networkaddress.cache.ttl`은 성공 조회의 캐시 시간(초)이며 `-1`은 무기한, `0`은 캐시하지 않음을 뜻한다. `networkaddress.cache.negative.ttl`은 실패 조회의 수명이고 문서상 기본값은 10초다.
- 이 값은 Java 보안 속성이다. 같은 이름의 `-D` 옵션이나 `System.setProperty()`로 설정했다고 적용된 것으로 판단하지 않는다.
- 진단할 때 권한 서버와 재귀 리졸버의 응답, 해당 JVM의 이름 해석 결과, 실제 연결 대상 IP를 나눠 비교한다. 새 프로세스의 조회 성공만으로 기존 프로세스의 캐시가 갱신됐다고 판단하지 않는다.

위 동작은 2026-10-07에 Java SE 8/21 공식 문서와 대조했다. 다른 JDK 버전이나 자체 resolver를 쓰는 클라이언트에는 해당 구현의 정책을 확인한다.

## DNS 보안: 응답 검증과 전송 보호

캐시 오염은 리졸버 등에 위조 응답을 저장시켜 잘못된 목적지로 연결하게 한다. 공유기의 DNS 설정이나 단말의 `hosts` 파일 변조는 이름 해석 경로 자체를 바꾸는 별도 공격이다. 올바른 도메인을 입력했다는 사실만으로 올바른 서버에 도달했다고 판단하지 않는다.

| 수단 | 보호하는 것 | 한계 |
|---|---|---|
| DNSSEC | 신뢰 사슬과 서명을 검증해 DNS 데이터의 출처와 무결성 확인 | 질의 내용을 암호화하지 않으며, 서명과 검증이 구성돼야 함 |
| DoT/DoH | TLS/HTTPS로 클라이언트와 선택한 DNS 서버 사이의 전송 보호 | 리졸버 자체의 정직성이나 웹사이트의 안전성을 보장하지 않음 |
| HTTPS 인증서 검증 | 웹 연결 상대가 요청한 도메인에 대해 유효한 인증서를 제시하는지 확인 | DNSSEC와 별개이며 인증서 경고를 무시하면 보호가 약해짐 |

공개 DNS 주소를 `8.8.8.8`이나 `1.1.1.1`로 바꾸는 것만으로 질의가 암호화되지는 않는다. 공용 Wi-Fi에서는 인증된 암호화 DNS 연결과 HTTPS를 사용하고, 공유기 관리 권한과 설정도 보호한다. 회사 VPN이나 내부 도메인은 조직의 DNS 정책을 따라야 하므로 공개 DNS로 무조건 바꾸지 않는다.

### DNSSEC 신뢰 앵커와 키 전환

DNSSEC 검증은 리졸버가 미리 신뢰하는 공개키 또는 그 해시인 신뢰 앵커에서 시작한다. DNSKEY와 상위 존의 DS를 따라 서명된 데이터의 신뢰 사슬을 확인한다. KSK는 DNSKEY 레코드 집합을 서명하는 역할이고, ZSK는 일반적으로 존의 다른 데이터를 서명한다. 루트 KSK는 웹 트래픽을 복호화하는 공통 비밀번호가 아니다.

2026-10-23 확인한 IANA의 루트 키 상태는 다음과 같다.

- KSK-2024의 key tag는 `38696`이며 2026-10-11부터 서명에 사용된다. 생성, 루트 존에 공개, 서명 시작은 서로 다른 시점이다.
- KSK-2017(`20326`)은 서명을 멈췄지만 아직 유효한 신뢰 앵커로 남아 있다. 폐기는 2027-01-11, 루트 존에서 제거는 2027-03-22로 예정돼 있으며 완료된 사건으로 쓰지 않는다.
- 검증 리졸버는 새 신뢰 앵커를 반영해야 한다. RFC 5011 방식의 자동 갱신은 기존 키로 서명된 새 키를 일정 기간 관찰해 신뢰하고, 벤더의 소프트웨어 배포로 갱신하는 경로도 있다. 운영자는 해당 구현의 갱신 절차를 따른다.

전환 무렵의 접속 장애를 키 문제로 곧바로 단정하지 않는다. 실제로 사용하는 검증 리졸버, 신뢰 앵커 갱신 상태와 검증 오류를 확인해야 한다. 루트 키의 정상화만으로 서명되지 않은 도메인의 응답까지 DNSSEC로 보호되지는 않는다.

키의 수학적 검증과 키를 다루는 운영 절차도 구분한다. 루트 KSK의 생성과 서명 의식에는 인터넷 기술 커뮤니티의 대표가 참여하며 PTI, ICANN, VeriSign과 직접 관련된 사람은 이 대표가 될 수 없다. KSK-2024는 2024-04-26 생성됐고, 해당 의식의 공개 기록에는 주석이 붙은 실행 절차, 감사 영상, 키 생성 로그와 서명 컴퓨터 감사 로그가 포함된다. 운영 절차의 확인 근거는 이런 기록이며, 공개된 key tag `38696`을 비밀키 값으로 해석하지 않는다. 생성일과 실제 서명 시작일도 혼동하지 않는다.

2026-10-24에는 IANA의 대표 참여 기준, KSK-2024 생성 의식의 자료 목록과 키 상태를 대조했다. 감사 영상과 실행 로그의 전체 내용을 재감사한 것은 아니다.

위조 응답 방어도 질의 ID 하나의 추측 문제로 단순화하지 않는다. RFC 5452는 주소, 포트, 질의 ID, 이름, 클래스와 타입의 일치를 확인하고 예측하기 어려운 출발지 포트와 ID를 사용하도록 요구한다. 16비트 ID 공간만으로 실제 공격의 성공 확률이나 필요한 패킷 수를 계산하지 않는다. 이 절만 공식 자료와 대조했으므로 기존 `verified_at`은 유지한다.

## 도메인 등록과 위임

도메인을 쓰려면 **레지스트라**(등록 대행: 가비아, 카페24, GoDaddy, Route 53)를 통해 등록한다. 등록의 본질은 "이 도메인의 DNS는 어느 네임서버가 관리하는가"를 TLD에 NS 레코드로 등록하는 것, 즉 **위임**이다.

- **레지스트리**(Registry) — TLD 존을 운영하는 주체(`.com` = Verisign, `.kr` = KISA)
- **레지스트라**(Registrar) — 레지스트리와 사용자 사이에서 도메인을 판매/등록 대행
- **레지스트런트**(Registrant) — 도메인 소유자

`mydomain.com`을 사고 카페24 네임서버로 등록하면 `.com` TLD는 그 요청을 카페24로 안내한다. 도메인은 다른 곳에서 사고 DNS 관리만 Route 53에서 하려면, 레지스트라 설정 화면에서 Route 53 호스팅 영역이 제공한 네임서버 주소를 NS로 등록하면 된다. 네임서버가 자기 도메인 하위에 있을 때(`ns1.mydomain.com`이 `mydomain.com`의 네임서버)는 순환 참조를 막기 위해 상위 TLD에 그 IP를 **글루 레코드**로 함께 등록한다.

## 트러블슈팅

도메인 연결이 안 되면 보통 세 곳을 본다.

1. 레지스트라에 권한 네임서버(예: Route 53 NS)가 제대로 등록됐는가 — `dig NS example.com`으로 위임 확인
2. 권한 네임서버(호스팅 영역)에 필요한 레코드(A, CNAME, MX)가 정확히 있는가
3. DNS 캐시 — 변경이 즉시 반영되지 않는다. TTL만큼 기다리거나 미리 낮춰 둔다

`dig +trace example.com`은 루트부터 권한 서버까지 위임 경로 전체를 추적해 어느 단계가 끊겼는지 짚어 준다.

### 변경한 설정과 캐시를 나눠 진단한다

2026-10-28에 RFC 1034, 2308과 2132의 해당 절을 대조했다. 아래는 진단 기준이며 실제 서버 이전이나 단말 설정을 시험한 기록은 아니다. 기존 본문 전체의 검증 날짜는 유지한다.

- A/AAAA 변경과 권한 네임서버 이전을 구분한다. 전자는 주소 레코드, 후자는 상위 존의 NS 위임과 필요한 glue까지 확인한다. 서로 다른 레코드의 TTL을 하나의 전파 시간으로 묶어 모든 변경이 48시간 안에 끝난다고 약속하지 않는다.
- 새 이름이나 레코드를 만들었어도 이전의 NXDOMAIN/NODATA 응답이 캐시에 남을 수 있다. RFC 2308의 부정 캐시 TTL은 응답에 실린 SOA의 TTL과 SOA.MINIMUM 중 작은 값으로 정한다. 새 A 레코드의 TTL만 낮추는 것으로 기존 부정 캐시를 없앨 수는 없다.
- 단말이 질의할 DNS 서버 주소와 도메인의 권한 레코드는 다른 설정이다. DHCPv4의 option 6은 단말이 사용할 DNS 서버 목록을 전달하며, 그 설정 자체가 도메인의 A/AAAA나 NS 레코드를 바꾸지는 않는다. 특정 네트워크의 단말에서만 실패하면 실제 사용 중인 DNS 서버와 그 응답을 먼저 비교한다(진단 제안).

Windows CMD/PowerShell에서 현재 설정된 DNS 서버의 응답은 다음과 같이 확인한다.

```text
nslookup naver.com
nslookup -type=AAAA naver.com
```

출력의 서버 정보는 질의에 사용한 DNS 서버이고, 응답의 주소는 조회 결과다. 별칭은 CNAME이 있는 경우에 나타날 수 있다. `nslookup`은 DNS 서버에 직접 질의하는 도구이므로 브라우저 캐시, `hosts` 파일과 애플리케이션의 전체 이름 해석 경로를 재현하지 않는다.

## 면접 체크포인트

- 브라우저 URL 입력 시의 이름 해석 경로, 캐시 적중과 DoH 설정에 따른 차이 ([[Browser-URL-Flow]])
- 재귀 질의(클라이언트↔리졸버) vs 반복 질의(리졸버↔각 권한 서버)의 차이
- 루트가 13개인 이유(UDP 512바이트 제약) + 실제는 애니캐스트 분산
- 레지스트리/레지스트라/레지스트런트 구분과 NS 위임의 의미
- 에이펙스 도메인에 CNAME을 못 거는 이유 → AWS는 Alias로 우회([[Route53]])
- TTL과 변경 전파 지연 — 마이그레이션 전 TTL을 낮추는 운영 패턴

## 출처

- [RFC 2308, Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308) — 3절과 5절의 부정 응답과 캐시 TTL
- [RFC 2132, DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — 3.8절의 DNS 서버 옵션
- [Oracle Java SE 8, InetAddress](https://docs.oracle.com/javase/8/docs/api/java/net/InetAddress.html)
- [Oracle Java SE 21, InetAddress](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/InetAddress.html)
- [Oracle Java SE 21, Networking Properties](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/doc-files/net-properties.html)

이번 참고 영상은 제공된 메모를 바탕으로 반영했으며 영상 본문과 자막은 직접 확인하지 못했다. 보완한 기술 설명은 아래 공식 자료와 대조했다.

- [RFC 4033, DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033.html)
- [IANA, DNSSEC Trust Anchors and Rollovers](https://www.iana.org/dnssec/files) — 2026-10-23 키 상태와 전환 일정 확인
- [IANA, Trusted Community Representatives](https://www.iana.org/dnssec/tcrs)
- [Root KSK Ceremony 53 Day 2 — IANA](https://www.iana.org/dnssec/ceremonies/53-2)
- [RFC 5452, Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452.html)
- [RFC 7858, Specification for DNS over Transport Layer Security](https://www.rfc-editor.org/rfc/rfc7858.html)
- [RFC 8484, DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484.html)
- [RFC 6891, Extension Mechanisms for DNS](https://www.rfc-editor.org/rfc/rfc6891.html)
- [RFC 7766, DNS Transport over TCP](https://www.rfc-editor.org/rfc/rfc7766.html)
- [RFC 9114, HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [RFC 9250, DNS over Dedicated QUIC Connections](https://www.rfc-editor.org/rfc/rfc9250.html)
- [Root Server Operators, Root Server System](https://root-servers.org/)
- [Nameserver DoS Attack October 2002 — CAIDA](https://www.caida.org/projects/dns/oct02dos/)
- [Microsoft Learn, nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)
- [DNS의 구조와 보안 — YouTube, 제공 메모의 참고 영상](https://www.youtube.com/watch?v=XXzxetbAIfA&list=PLXvgR_grOs1BFH-TuqFsfHqbh-gpMbFoy&index=30)

- [RFC 2181, Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181)
- [RFC 9499, DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499)
- [RFC 1034, Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [KRNIC, .kr 도메인](https://krnic.kisa.or.kr/jsp/resources/domainInfo/krDomainInfo.jsp)
- [AWS Route 53 이해를 위한 DNS 기초 — YouTube](https://www.youtube.com/watch?v=pEtbC6dYaiA&list=PLfth0bK2MgIYuFahPhXTpTomkwVx5Fl-v&index=5)
- [인프런, 감자, DNS](https://www.inflearn.com/courses/lecture?courseId=331036&unitId=160829)

## 관련 문서

- [[Route53]]
- [[CDN]]
- [[Load-Balancer]]
- [[Browser-URL-Flow]]
- [[Filename-Like-TLD-Confusion|파일 이름과 겹치는 최상위 도메인의 혼동]] — .zip, .php처럼 파일 확장자와 같은 TLD의 위험과 새 gTLD 의견 절차
