---
tags: [web, network]
status: index
category: "Web - 네트워크"
aliases: ["Network"]
---

# 네트워크(Network)

OSI 7계층과 캡슐화, IP 헤더, 스위치와 라우팅, TLS, 패킷 캡처, Wi-Fi 센싱, 브라우저 URL 입력부터 렌더링까지.

## 목차
- [x] [[Mobile-Network-Continuity|이동 환경의 통신 연속성]] — IPv6 주소, Mobile IPv6, LDPC와 멀티홉 중계의 역할 및 한계
- [x] [[Wireless-Multiple-Access|무선 다중접속과 공간 다중화]] — OFDMA 자원 배분, MIMO 기법과 링크 적응, 혼잡 시 성능 검증
- [x] [[Self-Organizing-Network|SON과 무선 자원 관리]] — SON 범주와 기능(ANR, MRO, MLB, CCO, 에너지 절감), 중앙형과 분산형 구조, 수락 제어와 핸드오버, SDR 정의, 핸드오버와 IP 유지 구분
- [x] [[Private-5G-Network|5G 특화망 (이음5G)]] — 3GPP 비공중망(SNPN, PNI-NPN)과 TSN 통합, 공장 무선 요구와 Wi-Fi 비교, 코어와 UPF 배치, 산업단지 코어 공유 모델, 할당과 지정 절차, 도입 절차
- [x] [[Network-Lab-Practice|네트워크 실습]] — 두 서브넷 연결, 게이트웨이와 ARP, 상태/왕복/서비스 분리, 장애 진단과 열 단계 실습 후보
- [x] [[Satellite-Direct-to-Device|위성 직접 연결]] — 기존 LTE와 NTN, 지연과 도플러, 단말과 서비스 조건
- [x] [[Delay-Tolerant-Networking|지연과 단절을 견디는 네트워킹(DTN)]] — 종단 간 경로 가정의 완화, 화성 통신의 지연과 합에 의한 단절, Bundle Protocol 7의 store-carry-forward와 CLA, 번들 수명, 연결 유형, BPv7 기본 명세에서 BIBE로 옮겨진 custody transfer, TCP 핸드셰이크가 맞지 않는 이유
- [x] [[Cellular-Device-to-Device|셀룰러 단말 간 직접 통신(D2D, ProSe와 사이드링크)]] — PC5와 사이드링크, 사업자 권한과 자원 할당 방식, Rel-12 통신의 공공 안전 한정, LTE Direct, V2X와 NR 사이드링크 진화, Wi-Fi Direct와 구분
- [x] [[Network-Functions-Virtualization|네트워크 기능 가상화(NFV)]] — 전용 장비를 범용 서버의 소프트웨어로, 2012 백서의 이점과 과제, SDN과의 관계, VNF, NFVI, MANO 기능 블록과 참조점
- [x] [[Software-Defined-Networking|소프트웨어 정의 네트워킹(SDN)]] — 제어 평면과 데이터 평면 분리, OpenFlow 스위치의 flow table과 기본 action, Google B4의 중앙 TE와 링크 사용률, 트레이드오프
- [x] [[Intelligent-Network|지능망과 SSP, SCP]] — 교환과 서비스 로직의 분리, 기능 엔티티와 물리 엔티티, 호 처리 흐름, Freephone 예시
- [x] [[SS7-Signaling|SS7 공통선 신호방식]] — 회선별 신호(R2)와 공통선 신호, 신호점과 STP, 신호 전달 방식, MTP, SCCP, TC(TCAP) 기능 블록, 로밍과 문자 메시지의 MAP
- [x] [[PCM-Voice-Coding|전화 음성의 PCM 부호화와 G.711]] — 표본화, 양자화, 부호화와 64 kbit/s, A-law와 μ-law, 국가 간 경로 규칙, TDM과 RTP의 PCMU/PCMA, DPCM과 ADPCM
- [x] [[HTTPS-TLS|HTTPS / TLS Handshake]]
- [x] [[OSI-7-Layer|OSI 7계층 (osi-layers/ 서브폴더) — 계층별 상세 (L1/L2 MAC과 프레임, L2 스위칭, L3 IP와 라우팅, ARP, ICMP, L4 TCP/UDP, 소켓 식별과 역다중화, 메시지 경계와 프레이밍, L5/6/7), TCP/IP 4계층 대응과 역사, Internet vs Ethernet, 오류 증상으로 장애 계층 좁히기]]
- [x] [[Network-Encapsulation|캡슐화와 데이터 단위 (프로토콜과 계층, 라우터 홉의 재캡슐화, 소켓 스트림, 세그먼트, 패킷, 프레임, MTU/MSS, 단편화, DPI)]]
- [x] [[Network-Layer|IP 주소의 범위 (공인, 사설, 루프백), CIDR와 라우팅]]
- [x] [[IPv4-Subnetting|서브넷팅과 주소 관리 (비트 계산, 게이트웨이, /31 예외, VLAN과 브로드캐스트)]]
- [x] [[IPv4-Header|IPv4 헤더 구조와 패킷 읽기 (필드별 의미, TTL과 traceroute, 단편화 필드, 체크섬, IPv6 대비, Wireshark 필터)]]
- [x] [[ICMP|ICMP (오류 보고와 진단 메시지, type과 code, ping 해석, ICMPv6와 Neighbor Discovery, 방화벽 필터링 기준)]]
- [x] [[Unicast-Broadcast-Multicast|유니캐스트, 브로드캐스트, 멀티캐스트 (수신 대상 범위, limited/directed broadcast, 브로드캐스트 비용, IGMP와 MAC 매핑, IPv6의 애니캐스트)]]
- [x] [[LAN-vs-WAN|LAN과 WAN (브로드캐스트 범위와 MAC vs IP 라우팅으로 구분, 물리와 논리 네트워크, 노드, 호스트, 라우터, 링크 용어)]]
- [x] [[Switch-Hierarchy-and-Uplink|스위치 계층과 업링크 (토폴로지 유형과 장애 범위, 물리와 논리 토폴로지, 링 보호 절체, 엔드포인트, 액세스/디스트리뷰션/코어, collapsed core, 링크 업/다운, 포트 용량 설계)]]
- [x] [[Network-Quality-Metrics|네트워크 품질 지표 (용량과 처리량의 구분, 단방향 지연과 RTT, Tmax로 갈리는 지연과 손실, IPDV와 PDV, RTP interarrival jitter, DiffServ 서비스 클래스)]]
- [x] [[TCP|TCP (tcp/ 서브폴더) — 헤더 구조, 핸드셰이크, 흐름/오류 제어, SACK, 혼잡 제어, Nagle과 Delayed ACK]]
- [x] [[Routing-Protocols|정적 라우팅과 RIP, OSPF, BGP (RIP 타이머와 수렴, LSA와 SPF 비용, AS 분리와 IGP/BGP 결합)]]
- [x] [[Routing-Table-and-Interface-Selection|호스트 라우팅 테이블과 인터페이스 선택 (longest prefix match, 메트릭, OS별 확인 명령)]]
- [x] [[IPv4-NAT-and-Traversal|공유기의 NAT/NAPT 매핑, 정적/동적 NAT와 PAT 비교, 방화벽과의 차이, Cone 분류 해석, STUN/TURN/ICE 통과 전략, 공개 키로 상대를 지정하는 QUIC 연결 iroh]] — 컴퓨터가 DHCP와 NAT를 맡는 연결 공유, Bluetooth PAN의 NAP와 PANU 방향과 구형 휴대폰 사례
- [x] [[Application-Layer-Protocols|DHCP, DNS, SSH, FTP, SMTP, POP3, IMAP 프로토콜 지도 (DORA 주소 지정, SSH 공개키 서명 인증과 양자 내성 알고리즘, 화면 원격의 페어링, 메일 포트와 TLS, SMTP 수락과 배달 실패)]]
- [x] [[Loopback-And-Localhost|Loopback, Localhost 동작 원리 (127.0.0.1, ::1, loopback NIC, 커널 내 처리, 디버깅, 로컬 서비스 공유 터널)]]
- [x] [[Browser-URL-Flow|브라우저 URL 입력 프로세스 (DNS→ARP→TCP/TLS→HTTP→렌더링, Core Web Vitals)]]
- [x] [[Network-Failure-Cases|네트워크 장애 사례로 보는 기본 원리]] — 주소, 포트, TCP와 UDP, DNS의 네 그림, 2021년 Meta 장애와 2008년 YouTube 경로 탈취, 500마일 이메일의 타임아웃, 로컬 이름 해석의 공격 표면, 물리 계층 사례
- [x] [[SNMP-Network-Management|SNMP와 네트워크 관리 (NMS의 manager와 agent, MIB와 OID 트리, 폴링과 trap/inform, UDP 161/162, v1/v2c community와 SNMPv3 USM, FCAPS 다섯 관리 영역, 경보 기준과 담당자)]]
- [x] [[Packet-Capture-and-Wireshark|패킷 캡처와 Wireshark (libpcap/Npcap, dumpcap, dissector, promiscuous 모드, 캡처 필터와 디스플레이 필터, TCP 스트림 재조립, SPAN/TAP, TLS 복호화, 법적 범위)]]
- [x] [[WiFi-Generations|Wi-Fi 세대와 연결 구간 진단 (변조와 QAM, CSMA/CA, Wi-Fi 5/6/6E/7/8과 802.11ac/ax/be/bn, 인증과 승인일 구분, ping과 traceroute 구간 진단, captive portal RFC, 개발 서버 사설 IP 접속)]]
- [x] [[WiFi-Direct|Wi-Fi Direct (AP 없는 기기 간 연결, 탐색, provision discovery, 그룹 오너 intent 협상과 초대, WPS 프로비저닝, WPA2와 R2의 WPA3, Android P2P API 권한)]]
- [x] [[Wireless-Mesh-Network|무선 메시 네트워크 (다중 홉 중계, IEEE 802.11s의 MAC 주소 전달과 mesh gate, HWMP와 airtime 메트릭, SAE와 AMPE, MANET과 AODV/OLSR, 백본/클라이언트/하이브리드 구조, EasyMesh와 802.11s 구분, 홉당 처리량 비용)]]
- [x] [[WPAN-and-6LoWPAN|WPAN과 6LoWPAN (Bluetooth Classic과 LE, Zigbee, IEEE 802.15.4의 127바이트 프레임과 주소, 단편화와 헤더 압축, 인터페이스 식별자, 6LBR과 Neighbor Discovery 최적화)]]
- [x] [[WiFi-Sensing|Wi-Fi 센싱 (CSI, 카메라를 교사로 쓰는 학습, 교차 환경 정확도, IEEE 802.11bf, 벽 너머 감지와 프라이버시)]]

## 관련 문서

- [[VPN-and-Private-Network|VPN과 사설 네트워크 (원격 접속, 사이트 간 연결, 경로와 권한)]]

- [[Inline-vs-Out-of-Path|인라인과 아웃오브패스 배치 (fail-open과 fail-closed, 포트 미러링과 SPAN, TAP, IDS와 IPS, GWLB와 Traffic Mirroring)]] — 보안 카테고리의 [[네트워크보안(NetworkSecurity)|네트워크 보안]] 하위
- [[Proxy-Internals|프락시 동작 구조 (패킷 vs 소켓 스트림, 두 연결 종단)]] — 인프라 카테고리의 [[인프라네트워크(InfraNetwork)|인프라 네트워크]] 하위
- [[웹&네트워크(Web&Network)|웹&네트워크 인덱스]]
