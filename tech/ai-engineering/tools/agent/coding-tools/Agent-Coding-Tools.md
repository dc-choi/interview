---
tags: [ai, agent, coding-agent, index]
status: index
category: "AI엔지니어링(AIEngineering)"
aliases: ["Agent Coding Tools", "코딩 에이전트 작업 도구"]
---

# 코딩 에이전트 작업 도구

코딩 에이전트가 저장소에서 일할 때 쓰는 도구 — 코드 탐색의 증거 수준과 팀이 반복 질의할 코드베이스 지식 지도, 재사용 작업 단위인 스킬, 여러 에이전트의 터미널과 작업 공간 분리, IDE의 에이전트 실행과 도구 노출, 에이전트를 상시 실행하는 호스트 운영. 지시 설계는 [[Agent-Instruction-Design|에이전트 지시 설계]]에 있다. 상위: [[agent|에이전트 심화]].

## 목차

- [[Agent-Oriented-Programming-Languages|에이전트용 프로그래밍 언어]]: Zerolang의 그래프 편집과 텍스트 검토, Mog의 호스트 capability와 보안 검증 경계, Exact와 Text.js가 런타임에서 제공하는 관찰과 조작 명령
- [[Agent-Diagram-Evidence|에이전트 다이어그램의 근거와 검증]]: Archify의 독립 HTML, 커밋 근거, 자동 검사와 의미 검증, 버전별 라이선스
- [[Agent-Code-Search|에이전트 코드 인텔리전스]]: rg 전수 검색, Semble 후보 발견, Serena 심볼 검증/수정, Graphify 구조 경로, index freshness
- [[Codebase-Knowledge-Map|대규모 코드베이스 지식 지도]]: 규모 측정과 공통 식별자, 결정론적 파서와 호출 관계 보강, 확인, 추론과 미해결의 구분, 템플릿과 재구축 동일성 검사, 그래프 순회 상한, 상시 벡터 DB 없는 exact 비교
- [[Agent-Skills|에이전트 스킬]]: 재사용 작업 단위 = 온디맨드 플레이북, SKILL.md 폴더+description 자동 로드, 점진적 공개, Claude vs Codex 같은 포맷 다른 관례, 스킬 vs 훅, 수명주기 감사, 표면별 설치와 외부 스킬 신뢰
- [[Agent-Platform-Knowledge-Skills|플랫폼 지식 스킬]]: 학습 뒤에 바뀐 플랫폼 기능을 검색형 지침으로 넣기, 저장소 지침의 Baseline 호환성 목표와 기본값, 보정된 검사와 대조군 평가, 정적 현대화 스캔과 실행 확인(Modern Web Guidance 1.0), 저장소 밖 업무 맥락을 플러그인 연결로 공급하는 방식(발표와 공식 문서 대조)
- [[Agent-Skills-Kiro|Kiro Steering, 훅, 스킬, MCP와 Powers]]: Steering 포함 모드와 AGENTS.md, Hooks 형식과 차단 경계, 스킬 범위와 이식 점검, MCP 설정 병합과 도구 승인, workspace 신뢰, Powers 키워드 활성화, plugin.json과 스킬, API 명세 조회와 생성 코드 검증, SageMaker Unified Studio 원격 작업 경계
- [[Agent-Terminal-Workspaces|에이전트 터미널과 작업 공간]] — 화면과 상태, worktree 분리, Herdr app/core와 TUI 구분, Prospero 원격 호스트, DreamCoder의 브라우저 타일 배치와 작업 공간 미니맵, 서로 의존하는 병렬 작업의 동료 서브에이전트와 독립 스레드(발표 기준, 공식 문서에 없음), CLI 원격 제어와 휴대폰 연결 문서의 차이
- [[Agent-Terminal-Workspaces-Human-Bottleneck|사람이 병목이 될 때의 위임 계층과 판단 대기열]]: 오케스트레이터와 PM 계층의 사례, Orca orchestration의 Run, Task, Dispatch와 Decision gate, 한 사람이 돌리는 병렬 세션의 비용과 저장소에 두는 판단 대기열
- [[JetBrains-IDE-Agent-Integration|JetBrains IDE의 코딩 에이전트 통합]]: Air in IDEs의 실행 화면과 세션 diff, ACP registry, 구독 인증 경로, 내장 MCP 서버의 도구 노출과 Brave mode, 로그포인트와 에이전트 디버깅, 스킬 설치 위치, ThinkRail의 pi 호스트와 worktree, SPEC.md 그래프와 승인
- [[Agent-Always-On-Mac-Host|상시 실행 Mac 에이전트 호스트]]: 잠자기 방지와 정전 뒤 시동, FileVault와 자동 로그인의 재시작 절충, Remote Login과 Tailscale SSH, 세션 유지 방식의 재부팅 한계, Corgi의 화면/대화 복원과 에이전트 훅, 플러그인과 업데이트 소유
- [[Self-Hosted-Agent-Dev-Environment|자체 호스팅 에이전트 개발 환경]]: 프로젝트별 VM과 구성의 코드화, 용도별 VLAN과 남는 횡이동 위험, VM 밖 비밀 프록시, 에이전트가 고칠 수 있는 CI 밖으로 옮긴 배포 키, 이슈 라벨 작업과 이슈 ID로 재개하는 세션, 신뢰하지 않는 입력을 받는 정기 작업의 권한 축소와 출력 중개, VM보다 오래 남는 저장소 지식
- [[Agent-Session-History|에이전트 세션 기록의 보존, 검색과 이어받기]]: 제품별 transcript 보존 기간, Atuin Threads의 수집 범위와 가림, 다른 에이전트로 넘길 때 빠지는 추론, DeltaDB와 Entire 체크포인트처럼 Git 밖에 남는 기록

- [[Agent-Reverse-Engineering|에이전트 역공학과 실행 하네스]]: Markdown 분석 기록과 CSV 가설 루프로 맴돌기를 막는 작업 방식, REA의 연결 도구와 공식 배포 경로, 하드웨어 버스 기록 비교(hw-harness), 문서 없는 MP3 플레이어의 Rockbox 이식에서 기기 밖에 만든 관찰 채널과 양방향 개발 셸, 매칭 디컴파일과 정적 재컴파일의 동등성 구분, 게임 상태 재현, 브라우저 이식의 검증, Xbox Labs 발표, Ruby 생태계 보강과 국내 저작권법의 프로그램코드역분석 요건

- [[Independent-Agent-Code-Review|독립 에이전트 코드 리뷰]]: 정적 검사, 발견과 검증 분리, 인용 실재와 리뷰 전달 범위, OpenQodex 사례, 앱 안 PR 리뷰 탭에서 새 대화로 시작하는 리뷰(발표와 공식 문서 대조), 리뷰 깊이와 토큰 예산(제품 의도를 모르는 리뷰의 과적합, 강제를 코드베이스로 옮기는 투자 순서, 발표 기준), 같은 작성자의 두 녹화가 다르게 센 PR 수와 팀의 되돌림 비율

- [[Agent-Language-Port|에이전트로 하는 대규모 언어 이전]]: Bun의 Zig에서 Rust로의 일괄 포팅, 언어 중립 테스트 오라클, 구현과 적대적 리뷰 분리, 같아 보이지만 다르게 동작하는 코드의 회귀, 병합과 출시 분리, 점진 교체와 비교

## 함께 볼 문서

- [[agent|에이전트 심화]]
