---
tags: [security, privacy, forensics, windows, endpoint, data-lifecycle]
status: done
verified_at: 2026-12-01
category: "보안(Security)"
aliases: ["Windows Usage Artifacts", "Windows 사용 흔적", "Windows 포렌식 아티팩트", "thumbcache", "썸네일 캐시", "Prefetch", "USBSTOR", "클립보드 기록"]
---

# Windows 사용 흔적: 썸네일 캐시, 실행 기록, USB 이력과 클립보드

운영체제는 화면을 빨리 그리고 다음 작업을 돕기 위해 사용자의 행동에서 파생 기록을 만든다. 썸네일, 실행 기록, 최근 항목과 장치 연결 이력이 그렇다. 이 기록은 원본 파일이나 앱과 따로 저장되므로 원본을 지워도 함께 사라진다고 가정할 수 없다. 포렌식에서는 행위를 재구성하는 단서가 되고, 사용자에게는 지운 줄 안 정보가 남는 프라이버시 문제가 된다. 원본 삭제가 파생 데이터까지 전파되는지 확인하라는 원칙은 [[Personal-Knowledge-Graph-Privacy|기기 안 개인 지식 그래프]]와 같다.

## 흔적별 위치와 남는 내용

2026-12-01 Microsoft 문서와 포렌식 위키로 대조했다. 근거의 수준이 다르므로 열을 나눠 적는다.

| 흔적 | 위치 | 남는 내용 | 근거와 단서 |
|---|---|---|---|
| 썸네일 캐시 | `%LOCALAPPDATA%\Microsoft\Windows\Explorer`의 `thumbcache_32.db`, `thumbcache_256.db` 같은 크기별 파일과 색인 `thumbcache_idx.db` | 탐색기가 만든 미리보기 이미지 | 위치와 파일 구성은 포렌식 위키(Vista 기준 설명이며 크기별 파일 종류는 버전마다 다를 수 있다). 원본 삭제 뒤의 잔존과 보존 기간을 밝힌 Microsoft 문서는 찾지 못했다 |
| Prefetch | `%SystemRoot%\Prefetch`의 `.pf` 파일 | 실행 파일 이름, 실행 횟수, 최근 실행 시각, 시작 중 참조한 파일과 볼륨 정보 | 포렌식 위키. 보관하는 실행 시각 수와 파일 수는 형식 버전마다 다르다 |
| USB 저장장치 | 레지스트리 `HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR` | 장치 클래스 키 이름에 든 제조사, 제품과 리비전, 하위 키 이름의 일련번호 | 포렌식 위키. 일련번호가 없는 장치는 Windows가 만든 ID를 쓰며 두 번째 문자가 `&`면 시스템이 생성한 값이다 |
| 최근 항목 | `%APPDATA%\Microsoft\Windows\Recent` | 최근 연 파일의 바로 가기 | Microsoft KNOWNFOLDERID 문서의 Recent Items 기본 경로 |
| Wi-Fi 프로필 | `netsh wlan show profiles` | 저장한 무선 프로필 목록과 보안 키 | Microsoft Learn. `export profile`에 `key=clear`를 주면 호출자가 로컬 관리자일 때만 키를 평문으로 쓰고 아니면 암호화한다. `show wlanreport`는 최근 무선 세션 보고서를 만든다 |
| 클립보드 기록 | 켜 두었을 때 `Win + V` | 최근 복사한 항목 최대 25개(항목당 4MB) | Microsoft 지원 문서. 재시작하면 고정하지 않은 항목은 지워지고, 기기 간 동기화를 켜면 같은 계정의 다른 기기에도 간다 |

Prefetch 파일은 앱 설치 폴더와 다른 위치에 있으므로 앱을 지워도 함께 지워진다고 가정하지 않는다(해석). 썸네일 캐시도 원본과 별개 파일이라 원본을 지운 뒤에도 미리보기가 남을 수 있다는 것이 포렌식에서 이 캐시를 보는 이유지만, 언제까지 남는지는 확인하지 못했다.

## 지우기와 그 한계

- **썸네일:** 디스크 정리(`cleanmgr`)를 Windows가 설치된 드라이브에 실행하고 미리 보기(Thumbnails) 항목을 지운다. Windows 10 지원 문서는 이 항목을 기본 선택 항목으로 적는다. 폴더를 다시 열면 탐색기가 미리보기를 다시 만든다.
- **최근 항목:** Recent 폴더의 바로 가기를 지운다. Windows 11 파일 탐색기 옵션의 개인 정보 보호에서 탐색기 기록을 지우고 홈에 최근 파일과 자주 쓰는 폴더를 표시하는 옵션을 끄는 방법도 알려져 있지만 Microsoft 문서로 대조하지는 못했다.
- **클립보드:** `Win + V`의 모두 지우기는 고정하지 않은 항목을 지운다. 설정의 시스템 > 클립보드에서도 기록을 지울 수 있다.

다음은 이 문서의 해석이다.

- 위 표는 대표 예일 뿐 전체 목록이 아니다. 같은 행동이 다른 기록이나 볼륨 섀도 복사본에도 남을 수 있어, 눈에 보이는 흔적을 지웠다고 행동의 기록이 사라졌다고 보지 않는다.
- 정리 도구를 돌린 사실과 기록의 공백도 조사에서는 단서가 된다.
- 기기를 반납하거나 폐기할 때는 흔적을 하나씩 지우는 대신 디스크 전체 암호화와 키 폐기, 초기화로 처리한다([[Crypto-Shredding|crypto-shredding]], [[Encrypted-Storage-Authentication|암호화 저장장치의 인증 경계]]).

## 관점에 따라 다른 쓰임

- **사고 조사:** 실행 기록과 장치 연결 이력은 침해 경로와 유출 경로를 재구성하는 근거다. 정리하기 전에 먼저 보존한다([[Security-Incident-Response#대응 중 남길 근거|대응 중 남길 근거]]). Linux에서 비슷한 역할을 하는 로그인 기록과 process accounting은 [[Linux-Host-Security-Checks|Linux 호스트 보안 점검]]에 있다.
- **공용 PC와 공유 기기:** 다음 사용자가 썸네일, 최근 항목과 클립보드를 볼 수 있다. 로컬 관리자는 저장된 Wi-Fi 키를 평문으로 볼 수 있으므로 공용 기기에서 관리자 권한을 나눠 주지 않는다(해석).
- **개인 사용자:** 민감한 사진이나 문서를 지웠다면 미리보기와 바로 가기가 남는 위치도 함께 정리하고, 클립보드 기록과 기기 간 동기화가 켜져 있는지 확인한다.

## 점검 질문

- 지운 파일의 미리보기, 바로 가기와 클립보드 항목이 어디에 남는지 아는가?
- 공용 기기에서 클립보드 기록과 기기 간 동기화가 켜져 있는가? 사용자에게 로컬 관리자 권한이 있는가?
- 사고 조사 때 정리 도구를 돌리기 전에 흔적을 먼저 보존하는 절차가 있는가?

## 출처

- [Windows Thumbcache — Forensics Wiki](https://forensics.wiki/windows_thumbcache/) — 2026-12-01 위치와 파일 구성 확인. 원본 삭제 뒤의 잔존은 이 페이지에 적혀 있지 않다
- [Prefetch — Forensics Wiki](https://forensics.wiki/prefetch/) — 2026-12-01 위치와 담기는 정보 확인
- [USB History Viewing — Forensics Wiki](https://forensics.wiki/usb_history_viewing/) — 2026-12-01 USBSTOR 키와 일련번호 해석 확인
- [Microsoft Learn, KNOWNFOLDERID](https://learn.microsoft.com/en-us/windows/win32/shell/knownfolderid) — FOLDERID_Recent의 기본 경로
- [Microsoft Learn, netsh wlan](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan) — 2025-10-08판. show profiles, export의 key=clear와 관리자 조건, wlanreport
- [Microsoft Learn, cleanmgr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cleanmgr) — 디스크 정리 도구와 Windows 설치 드라이브의 항목 범위
- [Microsoft Support, Free up drive space in Windows](https://support.microsoft.com/en-us/windows/disk-cleanup-in-windows-8a96ff42-5751-39ad-23d6-434b4d5b9a68) — Windows 10 절의 기본 선택 항목(Thumbnails 포함)
- [Microsoft Support, Using the clipboard](https://support.microsoft.com/en-us/windows/apps/using-the-clipboard) — 25개와 4MB 제한, 재시작과 고정 항목, 모두 지우기와 동기화
- [Windows는 지금까지 삭제한 모든 사진의 썸네일을 보관함 — GeekNews](https://news.hada.io/topic?id=38164) — X 게시글 소개. 게시글 원문은 열지 않았고, 소개된 항목 중 위 문서로 대조한 것만 사실로 적었다

## 관련 문서

- [[Personal-Knowledge-Graph-Privacy|기기 안 개인 지식 그래프 (원본 삭제와 파생 데이터)]]
- [[Security-Incident-Response|보안 사고 대응 (증거 보존)]]
- [[Linux-Host-Security-Checks|Linux 호스트 보안 점검 (로그인 기록과 process accounting)]]
- [[Crypto-Shredding|Crypto-shredding (키 폐기로 지우기)]]
- [[Encrypted-Storage-Authentication|암호화 저장장치의 인증 경계]]
