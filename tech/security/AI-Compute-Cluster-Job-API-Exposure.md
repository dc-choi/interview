---
tags: [security, gpu, ray, cryptojacking, rootkit, linux, ai-infrastructure]
status: done
verified_at: 2026-11-30
category: "보안(Security)"
aliases: ["AI Compute Cluster Job API Exposure", "GPU 크립토재킹", "Ray 작업 API 노출", "GPU 모니터링 위조"]
---

# AI 연산 클러스터의 작업 API 노출과 GPU 크립토재킹

> 상위 문서: [[보안(Security)|보안 (Security)]]

분산 학습과 추론 프레임워크의 작업 제출 API는 클러스터에서 임의 코드를 실행하는 창구다. 인증 없이 외부에 열려 있으면 공격자는 작업을 제출하는 것만으로 Ray 프로세스 권한의 임의 코드를 실행하고 GPU를 쓸 수 있다. root 권한은 그 뒤 별도 단계로 얻는다. 장악한 GPU로 채굴하면 정상 작업의 연산 용량을 빼앗고 운영 비용을 늘린다.

## 작업 API는 원격 코드 실행 기능이다

Ray 보안 문서는 Ray가 안전한 네트워크와 신뢰하는 코드를 전제로 동작한다고 밝힌다. Ray dashboard, Ray Jobs, Ray Client를 노출하면 해당 포트에 닿는 누구나 클러스터에서 임의 코드를 실행할 수 있고, 이 서비스들은 클러스터와 그 아래 연산 자원 전체에 대한 접근을 준다. 따라서 작업 API 노출은 설정 실수 수준이 아니라 원격 코드 실행 경로로 다룬다.

- 한 화면만 막는 것으로는 부족하다. 아래 사례는 dashboard를 loopback에만 열어 두었지만, 작업을 받는 job agent가 인터넷에서 닿는 상태였다.
- Ray는 같은 클러스터를 쓰는 개발자 사이의 접근 제어를 구현하지 않는다. 사용자나 팀을 격리하려면 클러스터를 나눈다.

## 사례: REF3364(2026-11 Elastic Security Labs 공개)

2026-11-12 Elastic Security Labs 보고서 기준이다. 공격 흐름은 다음과 같다.

1. 2026-10-22 Ray 로그에 외부 탐색이 나타났다. Job agent는 인증 없이 작업 제출을 받았다.
2. 10-24 제출된 작업이 `nvidia-smi`를 실행해 GPU 목록을 외부로 보냈다. 10-25 Python 리버스 셸 작업이 외부 리스너에 접속했다.
3. 셸은 Ray 세션을 소유한 로컬 계정 권한으로 돌았고, 공격자는 그 계정의 `authorized_keys`에 SSH 키를 더했다. 이후 root를 얻어 도구 묶음을 설치했다(root 획득 방법은 보고서에 없다).
4. 도구 묶음(CPU 채굴기 XMRig 포함)을 GPU 서버 세 대에 배포했고, GPU 채굴기(SRBMiner-MULTI)는 뒤에 그중 두 대에 들어왔다. 보고서는 CPU 채굴기의 실제 실행 여부를 밝히지 않는다.

이 사례가 일반 채굴 악성코드와 다른 점은 GPU 사용률 급증이라는 가장 쉬운 탐지 신호를 지운 데 있다.

| 은폐 계층 | 방법 |
| --- | --- |
| GPU 지표 | NVML 라이브러리 `libnvidia-ml.so.1`을 래퍼로 바꿔 진짜 라이브러리를 호출한 뒤 결과를 고친다. 사용률은 0%, 온도는 36~46도, 전력은 100~200W 사이의 임의 값으로 보고한다 |
| 프로세스와 파일 | ftrace 기반 커널 모듈이 `getdents64`, `openat`, `kill`과 소켓 목록 루틴을 가로채 지정한 이름의 프로세스와 그 스레드를 숨기고, `hide_prefix`를 설정하면(기본은 비어 있음) 그 접두사가 붙은 파일도 숨긴다. 숨긴 `/proc/<pid>` 경로는 `ENOENT`를 돌려준다 |
| 지속성 | 커널 모듈을 DKMS로 빌드하고 initramfs 로더를 더해 재부팅 뒤에도 다시 올라온다. 보조 백도어는 systemd 서비스로 등록한다 |
| 명령 채널 | 주 도구는 Tor로 명령을 받는다. 보조 백도어는 Ethereum 스마트 컨트랙트를 `eth_call`로 조회해 접속할 IPv4 주소를 얻는다. 주소를 코드에 넣지 않으므로 서버가 막혀도 컨트랙트 값을 바꿔 옮겨 갈 수 있다는 것이 영상의 설명이다(보고서는 갱신을 다루지 않는다) |

`nvidia-smi`처럼 바뀐 시스템 `libnvidia-ml.so.1`을 불러오는 모니터링 도구는 같은 거짓 값을 본다. NVML 사본을 따로 싣는 도구는 영향이 다를 수 있다. 대시보드가 유휴 GPU를 보여도 그 숫자가 감염된 호스트 안에서 나온 것이면 증거가 되지 않는다.

## 방어 순서

1. 작업 제출 경로를 신뢰하는 사람만 닿게 한다. Ray 문서는 통제된 네트워크에 배치하고, 추가 서비스는 엄격한 네트워크 통제나 외부 인증, 인가 프록시 뒤에 두라고 권한다. 원격 접근은 SSH 터널(`ray dashboard`, `kubectl port-forward`), TLS 종료 프록시, VPN이나 오버레이 네트워크로 한다.
2. 토큰 인증을 켠다. Ray 2.52.0부터 내장 토큰 인증을 지원하며 클러스터 시작 전에 `RAY_AUTH_MODE=token`을 설정한다. 2026-11-30 문서는 2.59부터 로컬 클러스터, 2.61부터 원격과 다중 노드 클러스터까지 기본으로 켠다고 적는다. 같은 날 PyPI의 최신 릴리스는 2.60.1이라 2.61은 아직 나오지 않았다. 실제 동작은 운영 중인 버전의 릴리스 노트로 확인한다. 토큰은 만료되지 않고 기본 경로 `~/.ray/auth_token`에 평문으로 저장되므로 파일 권한과 교체 절차를 관리한다. Ray는 토큰 인증을 네트워크 격리를 대신하지 않는 심층 방어로 규정하고, 암호화 없이 인터넷에 직접 노출하지 말라고 한다.
3. 신뢰하는 코드만 실행한다. 작업 API가 열려 있지 않아도 클러스터에 들어가는 코드 자체가 실행 권한을 갖는다.
4. GPU 모니터링 라이브러리의 변조를 확인한다. Elastic은 누가 작업을 제출할 수 있는지와 함께 이 점을 점검하라고 권한다. 드라이버 설치 기준선의 해시와 비교하는 방법은 [[Linux-Host-Security-Checks|Linux 호스트 보안 점검]]의 무결성 기준선을 따른다.
5. 알 수 없는 DKMS 모듈, initramfs 변경과 systemd 서비스를 점검한다(DKMS와 systemd 점검은 영상의 권고, initramfs는 이 사례의 지속성 경로에서 더한 것이며 Elastic의 권고 문구는 아니다). 숨김 루트킷이 올라온 호스트에서는 `ps`, `ls` 결과를 믿을 수 없으므로 의심되면 호스트 밖에서 검사하거나 재구축한다.
6. 호스트 밖의 신호와 대조한다. 전력 분배 장치나 BMC의 실측 전력, 전기 요금이 `nvidia-smi`의 보고와 맞지 않으면 강한 이상 신호다(적용 제안).

## 체크포인트

- 작업 제출, dashboard, client 포트 각각이 어느 네트워크에서 닿는지 따로 확인했는가. 한 포트를 막았다는 사실이 나머지를 막지 않는다.
- GPU 사용률 경보만으로 채굴을 탐지한다고 가정하지 않았는가. 지표의 출처가 침해 범위 안에 있는지 본다.
- 침해가 확인된 호스트를 재부팅만으로 정리했다고 보지 않았는가. DKMS와 initramfs로 재적재되는 모듈은 재부팅을 견딘다.

## 출처

- [0% GPU utilization: How SANSAR hides Linux cryptomining — Elastic Security Labs, Salim Bitam](https://www.elastic.co/security-labs/threat-command/sansar-linux-cryptomining-malware) — 2026-11-12 공개
- [Ray, Security](https://docs.ray.io/en/latest/ray-security/index.html)
- [Ray, Token authentication](https://docs.ray.io/en/latest/ray-security/token-auth.html)
- [ray — PyPI](https://pypi.org/project/ray/) — 2026-11-30 최신 릴리스 확인
- [This Malware Hides on Your GPU and Mines Crypto for Hackers — YouTube, Better Stack](https://www.youtube.com/watch?v=FUNjQg9zz2M) — 2026-11-18 업로드. 사례를 접한 계기다. 사례 사실은 Elastic 보고서와 Ray 문서로 확인했고, 방어 순서의 라이브러리 해시 비교, DKMS와 systemd 점검, 호스트 밖 전력 대조와 컨트랙트 갱신 설명은 영상의 권고를 적용 제안으로 옮겼다

## 관련 문서

- [[Linux-Host-Security-Checks|Linux 호스트 보안 점검]]
- [[Actuator-Exposure|Actuator 노출 (Security Misconfiguration)]]
- [[GPU-Server-Infrastructure|GPU 서버 인프라]]
- [[Agent-Execution-Isolation|에이전트 실행 격리]]
