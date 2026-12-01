---
tags: [self-hosting, homelab, podman, systemd, operations]
status: done
category: "인프라&클라우드(Infrastructure&Cloud)"
aliases: ["Small Server Self Hosting", "소형 서버 셀프호스팅", "Self-Hosted Webmail", "셀프호스팅 웹메일"]
---

# 소형 서버 셀프호스팅: 서비스 수보다 운영 범위

셀프호스팅은 사용자가 서비스의 배포, 데이터와 복구를 책임지는 운영 방식이다. 구독 비용과 추천 알고리즘에 대한 통제를 줄일 수 있지만, 장애와 업데이트의 책임도 가져온다.

## 작은 장비에 맞추는 선택

단일 바이너리와 SQLite 기반 애플리케이션은 구성요소 수를 줄이는 출발점이 될 수 있다. 미디어 변환, 카메라 분석과 동시 접속처럼 피크 자원을 쓰는 기능은 가벼운 웹 서비스와 구분한다. 서비스 개수만으로 CPU나 RAM 요구량을 계산하지 않는다.

네이티브 실행과 컨테이너 중 어느 쪽이 더 단순한지는 패키지, 의존성 충돌과 업데이트 방식에 따라 달라진다. 한 호스트의 전체 장애 범위는 컨테이너를 나눠도 공유한다.

## N100 사례와 확인 수준

2026-10-15 GeekNews 입력은 N100, RAM 16GB 미니 PC에서 28개 서비스(네이티브 17개, Podman 11개)를 systemd로 관리한 개인 운영 사례를 소개한다. Jellyfin 전환에서 시작해 사진, 음악과 재무 관리로 확장했고, VPN 외에는 인터넷에 직접 공개하지 않으며 낮은 영상 해상도와 단순한 도구를 선호했다는 내용이다.

원문 제목과 URL은 식별했지만 2026-10-16 본문 접근이 실패했다. 수치와 구체적 운영 방식은 제공 발췌 수준으로 보존하며 재현 가능한 용량 기준으로 쓰지 않는다. 후속으로 원문 전체, 백업 방식과 피크 자원 사용을 확인한다.

## 4G USB 동글 사례: 자원 한도가 정하는 운영 범위

2026-11-07 개인 블로그는 약 10달러짜리 4G USB 동글(OpenStick, RAM 512MB 중 약 450MB 사용 가능, Cortex-A53 4코어 1GHz, eMMC 4GB)에 Debian, systemd와 Podman을 올려 DNS 차단(AdGuard Home 약 40MB), 경량 모니터링 두 종, RSS 리더와 AI 에이전트 harness를 운영한 사례를 소개한다. 외부 접속은 포트를 열지 않고 Cloudflare Tunnel을 쓰며, 그 대가로 NSA가 모든 활동을 들여다볼 수 있을지도 모른다는 단점은 홈랩에서 감수할 만하다고 봤다.

같은 글이 밝힌 한계도 운영 기준이 된다. DNS 차단은 모든 요청을 막지 못하고, AI 에이전트 harness는 사실상 root shell이며, 모니터링 도구 두 종은 기능이 겹쳐 메모리를 10~20MB 더 아껴야 하면 하나를 뺄 후보다. 전력, eMMC 마모와 열 관리는 다루지 않았으므로 장기 운영 근거로 쓰지 않는다.

## SaaS 대체 후보의 운영 계약 확인

같은 기능을 제공하는 후보라도 복구 방식, 지원 주체와 배포 에디션은 다를 수 있다. 다음은 2026-10-21 공식 문서와 프로젝트 저장소로 확인한 사례다. 기능 동등성이나 절약액을 검증한 비교표는 아니다.

| 후보 | 확인한 운영 경계 | 도입 전에 확인할 것 |
|---|---|---|
| Immich | DB 백업에는 사진과 영상이 없으므로 미디어 파일도 함께 백업해야 한다. DB에는 파일 경로와 사용자 메타데이터가 있다 | DB와 미디어를 함께 복원하는 절차, 별도 백업 도구와 보관 위치 |
| Vaultwarden | 공식 Bitwarden 서버와 별개인 호환 구현이다. 문제 보고는 Vaultwarden 채널로 하며 웹 금고는 HTTPS가 필요하다 | 클라이언트 호환성, TLS 구성, 파일과 DB 백업 및 지원 책임 |
| n8n | 자체 호스팅 여부와 기능 에디션은 별도 선택이다. Community와 유료 에디션을 구분하며 저장소의 라이선스에도 Enterprise 파일과 그 외 코드의 구분이 있다 | 필요한 기능의 에디션, 사용할 버전의 라이선스와 운영 담당자 |

자체 호스팅 가능이나 소스 공개만으로 전체 기능, 공급사 지원 또는 모든 이용 방식이 허용된다고 판단하지 않는다. 라이선스 확인 절차는 [[Open-Source-License-Review|오픈소스 라이선스 검토]]로 연결한다. 위 사례의 설치, 데이터 이전과 복원은 직접 실행하지 않았다.

## 기능보다 운영 마찰이 채택을 가른다

전담 시스템 관리자가 없는 작은 조직이 오픈소스 대신 상용 SaaS를 고르는 이유는 기능 부족보다 운영 마찰이라는 관찰이 있다. 비영리 단체와 일하는 한 셀프호스팅 운영자는 2026-11 글에서 소프트웨어 자체는 대개 훌륭하지만 다른 도구 여러 개를 안다고 가정하는 설치 안내, 업그레이드 뒤의 고장, 사용자 몇 명에 4GB 안팎의 메모리를 쓰는 앱, 다음 행동을 알려 주지 않는 오류 메시지가 걸림돌이라고 적었다. 개인정보 보호, 비용 절감과 데이터 소유를 원하는 단체도 파트타임 관리자를 둘 수 없어 SaaS에 비용을 낸다는 것이다. 운영 경험에서 나온 견해이며 조사 자료는 아니다.

후보를 고를 때는 기능표 옆에 다음 마찰을 함께 적는다.

| 마찰 | 확인할 것 |
|---|---|
| 설치 | 로그인 화면까지 필요한 구성요소(DB, 캐시, 백그라운드 워커, 리버스 프록시, 긴 설정 파일)의 수, 명령 하나와 기본값으로 첫 실행이 되는가 |
| 업그레이드 | 버전 사이 마이그레이션 절차, 되돌리기와 내장 백업 |
| 자원 | 실제 사용자 수에서의 메모리와 디스크, 저렴한 서버나 오래된 장비에서도 도는가 |
| 운영 화면과 오류 | 관리 화면, 로그인과 관리자 관리, 오류 메시지가 다음 행동을 알려 주는가 |

같은 관찰은 기여의 우선순위로 이어진다. 많은 사람이 이미 쓰는 도구를 더 빠르게, 설치하기 쉽게, 운영하기 편하게, 가볍게 만드는 일은 새 앱 하나보다 많은 사용자에게 매일 돌아간다는 주장이다. 프로파일링, 큰 변경을 안전하게 만드는 테스트, 설치 시험, 오류 문구와 빠진 문서는 재능보다 인내가 필요한 일이라 AI 보조와 맞는다고 보되, 결과를 한 줄씩 확인할 사람이 있어야 한다는 조건이 붙는다. 코드를 쓰기 전에 메인테이너와 상의하고, 전후 측정치를 붙이고, 작고 시험된 변경으로 내고, AI 사용을 밝히고 깨진 것을 끝까지 고치라는 제출 기준은 [[AI-Slop-Quality-Gate#공유 자원의 관리자에게 넘어가는 검증 비용|공유 자원의 검증 비용]]과 같은 방향이다. 메인테이너가 거절하면 더 나은 설치 스크립트나 설정 안내로 다운스트림 사용자를 돕는 길이 남는다.

## 구성을 저장소에 두고 업데이트를 PR로 받는다

혼자 운영하는 서버의 업데이트 마찰은 새 버전 확인, 변경 기록과 문서 읽기, 서버 접속과 배포를 사람이 반복하는 데서 생긴다. Compose 파일, 스크립트와 OS 구성을 Git 저장소에 두면 이 반복을 저장소의 변경과 검토로 바꿀 수 있고, 구성이 코드이므로 코딩 에이전트가 일반 저장소처럼 고칠 수도 있다. 아래에서 Renovate, Forgejo Actions와 bootc의 동작은 2026-11-29 각 공식 문서로 확인했다. NixOS는 연결한 문서의 NixOS 26.05 매뉴얼 대조(2026-10-27)를 따르고, GitHub Actions의 동작은 이번에 따로 확인하지 않았다. 이 흐름을 직접 구축해 시험하지도 않았다.

- **업데이트 감지(Renovate)**: Dockerfile과 Compose 파일(`docker-compose.yml`, `compose.yml`)의 이미지를 찾아 업데이트 PR을 연다. 태그만 적으면 게시자가 같은 태그의 내용을 바꿔도 알 수 없으므로 문서는 digest 고정을 권하고, 고정하면 같은 태그의 이미지가 갱신될 때마다 digest PR이 온다([[Supply-Chain-Security|공급망 보안]]의 digest 고정과 같은 이유). 기존 태그의 자릿수를 유지하고(`1.1`은 `1.2`로, `1.2.0`으로는 올리지 않음) `-alpine` 같은 접미사는 호환성 표시로 보고 바꾸지 않으며, 기본으로 major 업그레이드도 제안한다. digest 업데이트를 자동 병합하는 프리셋과 PR 없이 기본 브랜치에 바로 커밋하는 프리셋도 있다.
- **빌드와 배포(GitHub Actions, Forgejo Actions)**: 병합이나 push가 워크플로를 실행해 이미지를 빌드하고 서버에 배포한다. Forgejo는 작업을 Forgejo Runner에 맡기며, 문서는 runner가 받은 작업을 실행하는 것이 호스트와 네트워크에 큰 보안 위협이 된다고 경고한다. runner가 서버에 들어가는 경로와 권한은 [[Single-Host-SPA-API-Deployment-SSH-Workflow|GitHub Actions에서 SSH로 단일 서버 배포하기]]를 따른다.
- **OS 계층(NixOS, bootc)**: NixOS는 시스템 상태를 구성 파일로 선언하고 이전 구성으로 부팅해 되돌릴 수 있다([[Sovereign-Workplace-Stack#NixOS가 재구성 점검을 돕는 범위|NixOS의 재구성과 되돌리기]]). bootc는 커널을 포함한 OS를 OCI 컨테이너 이미지로 만들어 그 이미지로 제자리 업데이트한다. 실행 중인 시스템이 컨테이너 안에서 도는 것은 아니다. `bootc upgrade`는 새 이미지를 받아 다음 부팅용으로 대기시킬 뿐 실행 중인 시스템을 바꾸지 않고 `--apply`를 주면 재부팅까지 한다. `bootc rollback`은 부트로더 순서를 이전 배포로 바꾸고, 추적할 이미지를 바꾸는 `bootc switch`는 `/etc`와 `/var`의 상태(호스트 SSH 키, 홈 디렉터리)를 보존한다.

2026-11-26 한 개인 블로그는 이 흐름의 사례를 적는다. 예전에는 노트북에서 버전을 바꿔 push한 뒤 서버에 SSH로 접속해 pull하고 배포했지만, 지금은 Renovate PR을 검토해 병합하면(때로 휴대폰에서) Actions가 빌드와 배포를 맡는다. VPS용 Debian 기반 bootc 이미지는 AI와 함께 반나절에 만들었고 AI 없이는 최소 일주일이 걸렸으리라고 추정한다. 이 도구들은 AI 없이도 쓸 수 있으며 AI는 조각을 맞추는 비용을 줄였다는 관찰이고, 작업 시간은 작성자의 경험과 추정이다. 같은 글은 에이전트가 인프라를 바꿔도 그 변경을 이해할 책임은 운영자에게 남고, 만들기 쉬워진 만큼 서비스가 늘면 유지할 대상도 는다고 경계한다.

운영 제안:

- 자동 병합은 digest와 patch 같은 좁은 범위에 두고 major는 변경 기록을 읽고 올린다([[Version-Upgrade-Difficulty|버전 업그레이드의 어려움]]).
- 집 서버에 닿는 runner는 내가 쓴 워크플로만 실행하게 하고, 외부 기여를 받는 저장소의 작업을 같은 runner에서 돌리지 않는다.
- 병합 전에 되돌릴 경로(이전 digest, NixOS의 이전 구성, `bootc rollback`)와 데이터 마이그레이션의 역방향 가능 여부를 확인한다.

## 전자 도서관의 파일과 동기화 상태

셀프호스팅 독서 서비스는 책 파일뿐 아니라 사용자별 읽은 위치, 하이라이트, 평점과 접근 권한을 관리한다. 파일을 복사하는 것과 여러 기기의 상태를 일치시키는 것은 별개다. 오프라인 기기가 돌아왔을 때 충돌과 삭제가 어떻게 반영되는지, 서버와 기기의 버전 조합을 확인한다.

2026-11-02 BookOrbit 공식 README는 전자책, PDF, 만화와 오디오북의 웹 열람, Kobo와 KOReader 간 양방향 진행/주석 동기화, KOReader에서 검색과 내려받기를 설명한다. iPhone은 오프라인 열람과 오디오 재생을, Apple Watch는 내려받은 오디오 재생과 이후 진행 상태 조정을 지원한다. 해당 README의 요구 조건은 서버 v3.0.0 이상, iOS 26 이상이며 Watch 기능은 watchOS 26 이상이다. 본문과 낭독을 결합한 EPUB3 사용 예도 제공한다.

BookOrbit는 도서, import 폴더, 앱 데이터와 PostgreSQL을 포함한 모든 쓰기 경로에 신뢰할 수 있는 로컬 파일시스템을 요구한다. README는 SMB/NFS, FUSE, 클라우드 마운트와 NAS 구성을 지원하지 않으며, 잠금과 rename 등의 차이로 손상이나 유실이 생길 수 있다고 명시한다. 운영에서는 원본 도서, PostgreSQL 데이터, 애플리케이션 데이터와 비밀 설정을 함께 복구 대상으로 검토한다. 자체 서버라고 외부 통신이 없어지는 것은 아니다. 메타데이터 제공자와 외부 독서 서비스 동기화의 활성화 여부를 확인한다. 실제 설치, 기기 동기화, 백업 복원과 EPUB 문장 강조는 시험하지 않았다.

## 내 클라우드 계정에 배포하는 모델

서버를 직접 두지 않고 오픈소스 앱을 사용자 소유의 관리형 클라우드 계정(서버리스 호스팅, 관리형 DB, 메일 발송, 파일 저장소)에 배포하는 방식도 있다. 데이터는 자기 계정과 고른 리전에 남고 패치할 서버는 없지만, 여러 서비스의 무료 플랜과 약관을 조합하므로 한도와 사용 조건이 운영 범위를 정한다.

2026-11-21 README와 자체 호스팅 문서로 확인한 SignuDoc(MIT, 전자서명 앱)이 예다. Deploy 버튼이 사용자 Vercel 계정에 앱을 올리고 Neon Postgres, Resend 메일과 비공개 Vercel Blob을 만든다. 서명자는 계정 없이 메일 링크로 서명하며 최대 25명의 순서 또는 동시 서명을 지원한다. 운영에서 볼 점은 기능표보다 다음이다.

- **가장 작은 무료 한도가 처리량을 정한다.** SignuDoc 문서는 서명자 2명인 문서 하나가 업로드 7~9회와 메일 5통을 쓴다고 보고, 무료 플랜 조합의 상한을 월 약 250건, 하루 약 20건으로 계산한다(2026-11-21 저장소 문서 기준). 근거가 되는 공식 한도는 같은 날 확인했다. Vercel Blob Hobby는 업로드, 복사와 목록 조회를 함께 세는 고급 작업 월 2,000회와 저장 1GB, Resend Free는 월 3,000통과 하루 100통이다.
- **무료 한도는 과금 대신 멈추고, 풀리는 시점은 한도마다 다르다.** Vercel Blob Hobby는 한도를 넘으면 30일이 지날 때까지 Blob을 쓸 수 없다. Resend의 초과 발송 과금은 유료 플랜에만 있어 Free는 하루 한도나 월 한도에 닿으면 발송이 막힌다.
- **무료 플랜의 사용 조건을 확인한다.** Vercel 이용약관은 Hobby 플랜을 개인 또는 비상업 용도로만 쓰게 하므로 조직의 업무용이면 Pro가 필요하다.
- **설치를 먼저 연 사람이 관리자가 된다.** 주소가 알려지기 전에 설정을 끝내거나 `SETUP_TOKEN`을 둔다. 백업은 기본으로 꺼져 있다.
- **법적 책임은 설치한 조직에 남는다.** 약관과 개인정보 처리방침, 보관 기간과 서명자 데이터 요청 처리를 운영 조직이 맡는다.

## 셀프호스팅 웹메일은 메일 서버가 아니라 계정의 클라이언트다

여러 메일 계정을 한 화면에 모으는 웹메일 앱을 자기 서버에 설치하는 일은 메일 서버를 직접 운영하는 일과 다르다. 메일의 저장과 송수신은 각 계정 제공자의 IMAP과 SMTP 서버가 맡고, 설치한 앱은 그 서버에 로그인해 메일을 가져오고 보내는 클라이언트다. 수신 경로와 발송 평판은 계속 제공자가 맡는 대신, 여러 계정의 자격증명과 메일 사본이 내 서버 한 곳에 모인다(해석).

2026-11-25 MailFlow 저장소의 README와 릴리스 노트(v4.5.1, 2026-11-20 기준)로 확인한 운영 경계는 다음과 같다. 설치, 계정 연결과 복원은 직접 시험하지 않았다.

- **구성:** HTTPS를 맡는 Caddy 프런트엔드 컨테이너 뒤에 Node.js 백엔드가 있고, 백엔드가 PostgreSQL(메시지, 계정, 사용자, 세션)과 메일 서버로 나가는 IMAP 연결을 가진다. 컨테이너 없이 Node.js와 PostgreSQL로 설치하는 방법도 있다.
- **계정 연결:** Gmail과 iCloud는 계정 비밀번호 대신 앱 비밀번호를 넣고(Gmail은 2단계 인증을 먼저 켠다), Outlook.com과 대부분의 Microsoft 365 계정은 Microsoft가 비밀번호 방식(basic auth)을 껐으므로 OAuth2로 연결한다.
- **자격증명과 백업:** IMAP과 SMTP 자격증명은 DB에 저장되고 `ENCRYPTION_KEY`로 암호화된다. 내장 백업 파일에는 비밀번호 해시와 암호화된 계정 자격증명이 들고, 캐시한 메일을 포함하면 모든 메시지가 읽을 수 있는 상태로 들어간다. 새 서버에서 복원하려면 같은 `ENCRYPTION_KEY`가 필요하므로 키는 백업 파일과 따로 보관한다. 캐시한 메일 없이 복원하면 받은편지함의 최신 안 읽은 메일이 새 메일로 다시 들어와 전달을 포함한 받은편지함 규칙이 다시 실행된다.
- **서버가 실행하는 기능:** 받은편지함 규칙(이동, 보관, 삭제), 차단 목록, 스누즈와 예약 발송은 메일 제공자가 아닌 이 앱의 기능이라 앱 서버가 멈추면 함께 멈춘다(해석). 4.1.2 릴리스 노트는 예약 메일을 보내던 중 서버가 재시작되면 발송 여부를 알 수 없어 사용자 판단으로 넘기고 보낸편지함에 사본이 하나 더 남을 수 있었으며, Message-ID로 보낸 메일을 찾도록 고쳤다고 적는다. 외부 효과의 결과를 모를 때 고유 식별자로 대사하는 원리는 [[Payment-Unknown-Outcome-and-Reversal|결제 결과 미확인]]과 같다.
- **제공자의 세션 한도:** 4.5.1 릴리스 노트는 Zoho가 계정당 동시 IMAP 세션을 다른 메일 앱과 합쳐 3개 정도만 허용해 초과 세션이 하루 50번가량 끊겼고, Gmail의 15세션 한도 아래로 머물도록 세션 풀을 줄였다고 적는다. Gmail의 한도는 Google 도움말(계정당 동시에 메일 클라이언트 15개까지)과 맞고, Zoho의 한도는 Zoho Mail의 사용 정책과 IMAP 설정 도움말에서 찾지 못해 릴리스 노트의 관찰로만 남긴다. 같은 계정을 쓰는 다른 메일 앱과 연결 수를 함께 센다(적용 제안).
- **노출 설정:** 처음 가입한 계정이 관리자가 되므로 계정을 만든 뒤 공개 가입을 닫는다. Docker가 게시한 포트는 모든 인터페이스에 열리고 ufw 같은 방화벽이 걸러 내지 않으므로, 리버스 프록시 뒤에 두면 포트를 프록시만 닿는 주소에 묶은 뒤에야 프록시 홉 신뢰 설정(`TRUST_PROXY_HOPS`)을 켠다. 묶지 않고 켜면 직접 접속한 클라이언트가 로그인 속도 제한과 기록에 쓰일 주소를 스스로 고를 수 있다.
- **외부 통신:** AI 비서는 OpenAI 호환 API 제공자나 ChatGPT Codex 구독을 쓰고, 선택 기능인 발신자 도메인 파비콘은 외부 아이콘 서비스(Twenty Icons)를 거쳐 가져와 캐시한다. 관리자는 AI 비서를 쓸 사용자를 정하고, 사용자는 파비콘 조회를 끌 수 있다. 셀프호스팅이어도 이런 기능을 켜면 메일 내용이나 발신 도메인이 밖으로 나간다(해석).
- **라이선스:** AGPL-3.0이라 개인과 기업 모두 자체 호스팅할 수 있고, 수정해 네트워크로 제공하면 변경을 같은 라이선스로 공개해야 한다. 기업에 요청하는 연간 비즈니스 라이선스는 법적 의무가 아니며, 수정본을 공개하지 않으려는 기업을 위한 상용 라이선스가 따로 있다. 판단 절차는 [[Open-Source-License-Review|오픈소스 라이선스 검토]]를 따른다.

## 운영 체크포인트

1. 외부 노출이 필요한 서비스와 VPN 안에 둘 서비스를 정한다.
2. 설정, 데이터와 비밀 값을 구분해 백업한다.
3. 호스트 장애를 감지할 수 있는 외부 관측 경로를 둔다.
4. OS와 애플리케이션 갱신, 데이터 마이그레이션 및 복원을 연습한다.
5. 관리 시간, 전력과 교체 장비까지 비용에 포함한다. 디스크처럼 교체 주기가 있는 부품은 구매 시점에 따라 같은 용량의 가격이 두 배 넘게 달라질 수 있다([[Memory-Semiconductor-Cycle#HDD도 물량, 단가와 고객 구성으로 나눈다|HDD 가격과 공급 구조]]).

이 절차는 사례에서 도출한 운영 제안이다. 28개 배포나 성능 재현은 수행하지 않았다.

## 출처

- [What I run on my $10 USD OpenStick homelab — Bosscher](https://blog.bosscher.ch/posts/openstick/) — 2026-11-07 개인 블로그. 수치는 작성자 측정
- [We don't need more apps. We need better open source. — Jordan Krueger](https://jordankrueger.com/blog/better-open-source-not-more-apps/) — 2026-11-17 개인 블로그, 2026-11-18 본문 대조. 운영 마찰 사례와 기여 제안은 작성자 경험
- GeekNews, 2026-11-18 제공 요약: 더 많은 앱이 아니라 더 나은 오픈소스가 필요하다 (토픽 번호 미확인, 원문 식별에 사용)
- [BookOrbit — GitHub, bookorbit/bookorbit](https://github.com/bookorbit/bookorbit) — 2026-11-02 기능과 버전 조건, 데이터 경로를 확인.
- [BookOrbit, What is BookOrbit?](https://bookorbit.app/what-is-bookorbit) — 자체 호스팅과 외부 연동의 경계.
- [SignuDoc — GitHub, NYLLON-SOFTWARE/SignuDoc](https://github.com/NYLLON-SOFTWARE/SignuDoc) — 2026-11-21 README와 docs/self-hosting.md로 배포 구성, 무료 한도 계산, 설치 선점과 운영 책임을 확인. 문서당 건수 상한은 저장소의 계산
- [Vercel Docs, Vercel Blob Usage and Pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing) — Hobby 포함량(고급 작업 2,000회, 저장 1GB)과 초과 시 30일 정지, 2026-11-21 확인
- [Resend, Pricing](https://resend.com/pricing) — Free 플랜 월 3,000통과 하루 100통, 초과 과금은 유료 플랜만, 2026-11-21 확인
- [Vercel, Terms of Service](https://vercel.com/legal/terms) — Hobby 플랜의 개인 또는 비상업 용도 조항, 2026-11-21 확인
- [SignuDoc - 내 계정에 배포해 운영하는 오픈소스 전자서명 앱 — GeekNews](https://news.hada.io/topic?id=37551) — 학습 계기
- [MailFlow — GitHub, maathimself/mailflow](https://github.com/maathimself/mailflow) — 2026-11-25 README로 구성, 계정 연결, 자격증명 암호화와 백업 복원, 보안 메모, 외부 연동과 라이선스를 확인. v4.5.1(2026-11-20) 기준
- [MailFlow v4.5.1 — GitHub, maathimself/mailflow](https://github.com/maathimself/mailflow/releases/tag/v4.5.1) — 2026-11-20 릴리스 노트. Zoho와 Gmail의 세션 한도 대응
- [MailFlow v4.1.2 — GitHub, maathimself/mailflow](https://github.com/maathimself/mailflow/releases/tag/v4.1.2) — 재시작으로 결과를 모르게 된 예약 발송의 처리
- GeekNews, 2026-11-25 제공 요약: MailFlow - 여러 이메일 계정을 한곳에서 관리하는 셀프호스팅 웹메일 (토픽 번호 미확인, 원문 식별에 사용)
- [AI made self-hosting fun again — Jan-Lukas Else](https://janlukas.blog/posts/ai-self-hosting) — 2026-11-26 개인 블로그, 2026-11-29 본문 대조. 배포 흐름의 전후와 소요 시간은 작성자의 경험과 추정
- [AI 덕분에 셀프 호스팅이 다시 즐거워졌다 — GeekNews](https://news.hada.io/topic?id=37928) — 학습 계기. 토픽 번호는 2026-11-29 목록 페이지로 식별했고, 토픽 본문은 브라우저 확인 화면이라 읽지 못해 제공 발췌만 썼다(미대조)
- [Renovate Docs, Docker](https://docs.renovatebot.com/docker/) — 2026-11-29 지원 파일, digest 고정과 갱신, 자동 병합 프리셋, 태그 자릿수와 접미사, major 기본값 확인
- [Forgejo Docs, Forgejo Actions administrator guide](https://forgejo.org/docs/latest/admin/actions/) — 2026-11-29 runner의 작업 실행 구조와 보안 경고 확인
- [bootc, Introduction](https://bootc.dev/bootc/) — 2026-11-29 OCI 이미지 기반 제자리 업데이트, 이미지 안의 커널, 실행 시스템의 형태 확인
- [bootc, bootc-upgrades(7)](https://bootc.dev/bootc/bootc-upgrades.7.html) — 2026-11-29 upgrade의 대기와 `--apply`, rollback의 부트 순서 교체, switch의 `/etc`와 `/var` 보존 확인

- [Immich, Backup and Restore](https://docs.immich.app/administration/backup-and-restore/)
- [Vaultwarden README — Vaultwarden](https://github.com/dani-garcia/vaultwarden)
- [n8n, Choose how to use n8n](https://docs.n8n.io/choose-how-to-use-n8n/)
- [n8n LICENSE.md — n8n](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)
- [What I Self-Host — viceconsole.fyi](https://viceconsole.fyi/blog/2026/10/10/what-i-self-host) — URL 식별, 2026-10-16 본문 접근 실패
- GeekNews, 2026-10-15 제공 발췌: 내가 셀프호스팅하는 것들 - N100 미니 PC로 서비스 28개 운영하기
- [Google, Gmail Help, Add Gmail to another email client](https://support.google.com/mail/answer/7126229) — 2026-11-25 동시 연결 한도(메일 클라이언트 15개) 확인

## 관련 문서

- [[Backup-Restore|백업과 복구]]
- [[AI-Slop-Quality-Gate|AI 슬롭과 판단 관문]] — 오픈소스 기여의 검증 비용과 제출 기준
- [[Linux-File-System|Linux 파일과 운영 경로]]
- [[컨테이너(Container)|컨테이너]]
- [[Single-Host-SPA-API-Deployment-SSH-Workflow|GitHub Actions에서 SSH로 단일 서버 배포하기]] — runner의 서버 접근 경계
- [[Dependency-Release-Cooldown|의존성 릴리스 쿨다운]] — 업데이트 PR을 여는 시점 늦추기
- [[Self-Hosted-Agent-Dev-Environment|자체 호스팅 에이전트 개발 환경]] — 홈 서버의 프로젝트별 VM, VLAN과 비밀정보 프록시
