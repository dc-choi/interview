---
tags: [runtime]
status: index
category: "OS&런타임(OS&Runtime)"
aliases: ["OS&런타임(OS&Runtime)", "OS & Runtime"]
---

# OS&런타임(OS&Runtime)

## 목차

- [[BSD-System-Composition|OS 구성과 패키지 출처 정책]] — 커널과 사용자 공간, AlpineBSD 미확인 구성 후보
- [[Terminal-and-Editor-Interfaces|터미널과 편집기]] — Emacs 확장과 공통 명령, 에이전트 시대의 편집기 숙련, atto의 modeless 입력, Kwi의 파서와 GPU 렌더링
- [[Desktop-Window-Management|데스크톱 창 관리]] — 타일링, 스크롤링, 플로팅 배치와 작업 공간별 선택, macOS 창 테두리 도구의 비공개 API와 손쉬운 사용 권한, quarantine을 지우는 cask




- [[tech/os-runtime/os-fundamentals/OS기초(OSFundamentals)|OS 기초 (OS Fundamentals)]] — 동시성과 false sharing, 프로세스와 fork/exec 제약, 스레딩 모델, 스케줄링, 가상 메모리, 파일시스템, NVMe와 EDSFF, RAID 용량과 장애 위치, 배터리 잔량 추정과 시스템 종료, 전원 버튼 강제 종료와 종료 직전 덤프, 프로세스 관찰 도구의 권한 경계
- [[tech/os-runtime/linux/Linux-File-System|Linux]] — 파일 시스템, 디렉토리 구조 (FHS), 실행 비트와 파일 시그니처, 로그와 디스크 진단 명령, 파일 생성과 덮어쓰기, 삭제 확인
- [[tech/os-runtime/runtime/런타임(Runtime)|런타임 (Runtime)]] — Thread vs Event Loop, I/O 동시성과 병목 관측, async/await, Backpressure, Go 동시성, 저지연 오디오 출력
- [[tech/os-runtime/jvm/JVM|JVM]] — 로딩과 초기화 경계, 로더별 타입 동일성, GC pause와 할당 정체, 메모리 누수, 컨테이너 메모리, 첫 장애 진단(GC 로그, heap dump, hs_err)
- [[tech/os-runtime/nodejs/Node.js|Node.js]] — V8, libuv API, Event Loop, Stream, Worker Threads, 네이티브 애드온과 Express 5
- [[V8-Cpp-API|V8 C++ API]] — Isolate와 native 자원 수명, module 실행, 직렬화, cppgc와 Inspector
- [[Deno-Runtime|Deno]] — Node와의 차이, TypeScript 실행, import map, 캐시와 lockfile, Docker 배포, Cloudflare 합류 뒤 유지보수 범위와 커뮤니티 포크
  - [[Deno-Runtime-Permissions|Deno 권한 모델]] — 자원별 flag, NotCapable, sandbox를 벗어나는 flag, task별 권한 분리와 permission set
- [[Python-Flask-Web|Python Flask]] — 라우트와 요청 데이터, Jinja 자동 이스케이프의 빈틈, 서버 검증과 PRG, 서명 쿠키 세션, CSRF 토큰, JSON 응답
- [[tech/os-runtime/nestjs/NestJS|NestJS]] — DI, HTTP, GraphQL, Microservices, 웹훅, durable workflow, 보안과 신뢰성
- [[tech/os-runtime/spring/Spring|Spring]] — Request Lifecycle, @Transactional, JPA 영속성
  - [[Spring-MVC-Manual-Validation|Spring MVC 수동 검증]] — 비동기 아이디 확인, 최종 저장의 유일성과 계정 존재 노출 경계
  - [[JobRunr-Persistent-Background-Jobs|JobRunr 영속 백그라운드 작업]] — 단계 재시도와 멱등성, OSS/Pro 경계, 관측과 버전 이전

- [[Linux-Mobile|리눅스 모바일과 Android 기기]] — Linux 모바일 플랫폼, 모바일 OS 이식, Android 기기 광고 줄이기 (하위 인덱스)
- [[Sovereign-Workplace-Stack|디지털 자율 업무환경]] — DAWO의 OS, 협업과 계정 계층, 파일럿과 운영 전환 검증, NixOS 재구성과 되돌리기의 범위
- [[Linux-Root-Directory-Isolation|루트 디렉터리 격리]] — chroot의 한계, Linux 7.3 fchroot와 failfs, OpenBSD unveil 비교
- [[OpenBSD-Platform|OpenBSD]] — 8.0의 가상화와 arm64 변화, pledge와 unveil, Wine 이식 초안의 보안 제약
- [[Linux-Page-Cache-Contention|Linux 페이지 캐시 경합]] — folio 참조와 공유 카운터, 개발 패치의 확인 경계
- [[Linux-Laptop-GPU-Power-Management|Linux 노트북 GPU 전력 관리]] — CPU와 GPU 전력 배분의 OS별 구성요소, nvidia-powerd 조건, WSL의 호스트 드라이버, 전원 연결과 배터리 비교
- [[Linux-on-Apple-Silicon|Apple Silicon Mac에서 Linux 실행]] — OS별 부트 정책과 recoveryOS 확인, 칩과 기능별 Asahi 지원 범위, Omarchy Mac 설치기의 단계와 문서별 지원 표시 차이, 암호화와 Touch ID 위험
- [[Native-Compilation-Compatibility|네이티브 컴파일과 호환성]] — Bun 패키징과 AOT 실험, TurboPython의 소유권, .NET 11의 CPU 하한과 ReadyToRun 대상
- [[Emulation-and-Compatibility-Layers|에뮬레이션과 호환 계층]] — Wine과 Proton, Rosetta, 셰이더 변환, TBDR과 이식 판단, 브라우저 안 Linux의 에뮬레이션 층 선택(unkernel과 trynix)

## Linux 체크리스트
- [x] [[Linux-System-Boot-Composition|Linux 시스템 구성과 부팅 경로 (커널과 PID 1, 로더와 C 라이브러리, initramfs와 부트 로더, 배포판 커널, VM과 컨테이너와 WSL 2)]]
- [x] [[Container-Memory-Metrics|Page cache와 컨테이너 메모리 지표 (RSS, file cache, working set, reclaim, cgroup 진단)]]
- [x] [[File-Descriptor-Limit|File descriptor limit]] — 기존 보강: [[Storage-and-FileSystem-Files#파일 메타데이터와 파일 디스크립터|파일 디스크립터 구조]], [[libuv-Threading#완료 시점과 오류 분류|libuv 오류 분류]]
- [x] [[Epoll-Kqueue|epoll / kqueue]] — 기존 보강: [[libuv-Architecture#OS 알림과 실행 모델|libuv의 OS별 이벤트 제공자]], 언어 런타임의 polling API(PHP 8.6 `Io\Poll`)
- [x] [[Kernel-Bypass-Networking|커널 우회 네트워킹]] — 연결당 커널 메모리와 프로세스 비용, TUN/TAP, AF_XDP, DPDK의 장치 소유권, 사용자 공간 TCP/IP 스택의 빠진 기능과 관측 공백
- [x] [[Linux-Netfilter-and-iptables|netfilter와 iptables (hook, table, chain, conntrack, 규칙 운영, 컨테이너 경로)]] — 기존 보강: [[Docker-Bridge-Networking#netfilter, iptables와 nftables|Docker의 firewall backend]]
- [x] [[Linux-Kernel-CVE-Patching|리눅스 커널 보안 업데이트]] — Ubuntu CVE 상태 값과 priority, 커널 패키지 종류별 수정 시점, 지원 기간, 완화와 Livepatch의 한계, 적용 확인 순서, 배포판별 수정 도착 시점(NoisyTCP 등 2026-11 사례), 지연 요인으로 제기된 출시 주기와 커널 기반의 설명과 반례, Pro와 Legacy add-on 저장소로만 오는 수정

## Runtime 체크리스트
- [x] [[Debugging-Profiling-Memory#Heap Snapshot|Heap Snapshot (생성, DevTools 로드, Comparison 분석)]]
- [x] [[Debugging-Profiling-Memory#Flame Graph|Flame Graph (0x, Linux perf, 스택 해석)]]
