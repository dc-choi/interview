---
tags: [os, power-management, shutdown, firmware, acpi, windows, crash-dump]
status: done
verified_at: 2026-12-01
category: "OS - 기초"
aliases: ["Power Button Forced Shutdown", "전원 버튼 강제 종료", "Power Button Override", "Long Power Button Hold", "LPBH", "MANUALLY_INITIATED_POWER_BUTTON_HOLD", "Bug Check 0x1C8"]
---

# 전원 버튼과 강제 종료: OS의 종료 요청, 펌웨어의 강제 차단과 그 사이의 덤프

오늘날 PC의 전원 버튼은 전원을 직접 끊는 스위치가 아니라 OS에 보내는 입력 신호다. 짧게 누르면 OS가 전원 관리 설정에 따라 절전이나 종료를 진행하고, OS가 응답하지 않을 때를 위해 길게 누르면 펌웨어가 OS를 거치지 않고 전원을 끄는 강제 경로가 따로 있다. 정상 경로는 요청이고 강제 경로는 요청을 처리할 주체가 멈췄을 때의 안전장치라는 구조는 프로세스의 [[Graceful-Shutdown|Graceful Shutdown]]과 같다.

## 스위치에서 신호로

물리 스위치가 전력을 바로 끊으면 OS가 버퍼를 디스크에 쓰고 정상 종료할 시간이 없다. 그래서 전원 버튼은 OS에 종료 준비를 요청하는 신호가 되었다. OS가 정리를 마치면 전원 공급장치에 명령해 최소 전력 상태로 들어가고, 버튼이 다시 눌리는지 기다린다. 비행기의 플라이 바이 와이어처럼 버튼과 전력 사이에 소프트웨어가 들어선 구조다.

Intel NUC 12 사양 문서의 표가 두 경로를 보여 준다. 작동 중(ACPI G0)에 4초 미만 누르면 OS의 전원 관리 설정에 따라 소프트 오프나 대기(G1)로 가고, 6초 넘게 누르면 펌웨어가 안전 강제 종료로 소프트 오프(G2) 상태를 만든다.

## 강제 경로는 OS 밖에서 동작한다

ACPI 규격은 OS의 이벤트 처리기가 전원 버튼에 응답하지 못할 때 시스템을 무조건 소프트 오프 상태로 보내는 power button override를 백업 메커니즘으로 둔다(ACPI 6.5 4장, 검색 발췌로만 확인). 메인보드 펌웨어나 하드웨어가 처리하므로 OS가 멈춰 버튼 입력을 처리하지 못해도 작동한다.

강제 차단까지 눌러야 하는 시간은 기기와 펌웨어마다 다르다.

| 출처 | 강제 차단 시점 |
|---|---|
| Intel NUC 12 사양 | 6초 초과 |
| Microsoft Learn(전원 버튼으로 강제 크래시 만들기) | UEFI 재설정 10초, 펌웨어 강제 종료 시한은 보통 약 10초. ARM64 노트북 등 일부는 더 짧다 |
| The Old New Thing(2023-02-14) | Windows가 7초에 길게 누름을 인식하고 UEFI가 10초에 강제로 끈다 |
| The Old New Thing(2026-10-29) | 12초를 누르면 OS에 알리지 않고 하드웨어 수준에서 꺼진다 |

흔히 4초로 알려진 값은 ACPI의 power button override와 Intel PCH 데이터시트의 기본값(작동 상태에서 4초 넘게 누르면 무조건 꺼짐)에서 온 것으로 보이며, 위 표의 6, 10, 12초는 플랫폼이 이 시간을 늘려 설정한 값으로 읽힌다(조건부 해석, ACPI 원문과 데이터시트를 대조하지 못했다). 실제 값은 장비별 제조사 문서로 확인한다.

## Windows는 강제 차단 직전에 덤프를 남긴다

Windows는 길게 누름을 알아챈 뒤 펌웨어가 전원을 끊기 전 남은 몇 초를 진단에 쓴다.

- **진단용 버그 체크:** `HKLM\SYSTEM\CurrentControlSet\Control\Power`의 `PowerButtonBugcheck`를 1로 두면, 전원 버튼을 7초 누르고 10초의 UEFI 재설정 전에 떼었을 때 Bug Check 0x1C8(MANUALLY_INITIATED_POWER_BUTTON_HOLD)로 덤프를 만든다. 이때 블루스크린 대신 검은 화면에 "Please release the power button. We just need a few more seconds to shut down."이라는 문구와 진행률이 나온다. 계속 누르면 펌웨어 강제 종료 시한에 걸려 덤프가 완성되지 않거나 손상될 수 있다. Windows 10 1809와 Windows Server 2019 이후 기능이며, GPIO 방식 전원 버튼과 전원 이벤트를 Windows 전원 관리자로 넘기는 펌웨어가 필요하다.
- **재부팅 없는 라이브 덤프:** `PowerButtonLiveDump`를 켜면 길게 누름(LPBH)으로 재부팅 없이 라이브 덤프(0x11C8)를 만든다. 두 설정을 함께 켜면 버그 체크가 우선한다.
- **덤프의 쓰임:** The Old New Thing(2026-10-29)은 8초 동안 버튼이 눌리면 커널이 강제 종료 시도를 알아채고, 다음 부팅 때 Windows Error Reporting으로 올릴 수 있는 커널 덤프를 빠르게 만든다고 설명한다. 남은 4초로는 덤프가 불완전할 때가 있어 Windows Insider 빌드는 정보를 더 모으도록 버튼에서 손을 떼 달라는 메시지를 보이고, 이런 덤프는 내부적으로 LPBH 실패로 분류된다. 어떤 빌드와 기기에서 이 수집이 기본으로 켜지는지는 확인하지 못했다.

## 사례: 0%에서 멈춘 종료 화면

한 Microsoft 노트북 사용자는 키보드가 작동하지 않아 평소처럼 강제 재부팅하려고 전원 버튼을 길게 눌렀다가, 손을 떼라는 안내와 "0% complete"가 거의 두 시간 동안 그대로인 화면을 만났고, 결국 버튼을 다시 길게 눌러 재부팅했다. 화면 문구는 Microsoft Learn이 0x1C8 진단 화면으로 적은 문구와 같다. 그 기기에서 이 기능이 어떤 설정으로 켜졌는지와 두 시간 동안 멈춘 원인은 확인하지 못했다(개인 문의 기록과 이를 소개한 블로그 기준).

읽는 기준(해석):

- 강제 경로는 멈춘 구성요소에 기대지 않아야 하는데, 손을 떼라는 요청은 차단 시점을 다시 OS에 맡긴다. OS가 덤프 도중 멈추면 사용자는 안내와 반대로 다시 강제 경로를 써야 한다. 진단 수집에도 자체 시한을 두고 시한이 지나면 강제 차단으로 넘어가야 한다. 컨테이너에서 SIGTERM 뒤 유예 시간이 지나면 SIGKILL로 넘어가는 구조와 같다([[Graceful-Shutdown#terminationGracePeriodSeconds와의 관계|terminationGracePeriodSeconds]], [[Container-Entrypoint-Signals|컨테이너 엔트리포인트와 시그널]]).
- 진행률이 0%에 머물면 사용자는 진행이 없는 것인지 진행을 재지 못하는 것인지 구분할 수 없다. 오래 멈출 수 있는 진행 화면에는 경과 시간과 빠져나가는 방법을 함께 보여 준다.
- 사용자 대응: 손을 떼라는 화면이 몇 분이 지나도 그대로면 버튼을 다시 길게 눌러 강제 종료한다. 이때 덤프는 남지 않거나 불완전할 수 있다.

## 체크포인트

- 짧게 누름과 길게 누름은 각각 누가 처리하는가(OS, 펌웨어)?
- 우리 장비의 강제 차단 시간과 Windows의 길게 누름 인식 시간을 제조사와 Microsoft 문서로 확인했는가?
- 종료 직전 진단 수집이 강제 경로를 무기한 막지 않도록 시한이 있는가?

## 출처

- [Microsoft Learn, Forcing a System Crash with the Power Button](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/forcing-a-system-crash-with-the-power-button) — 2026-12-01 레지스트리 값, 7초와 10초, ARM64의 짧은 시한, 지원 버전, LPBH 라이브 덤프와 장치 요건 대조
- [Microsoft Learn, Bug Check 0x1C8 MANUALLY_INITIATED_POWER_BUTTON_HOLD](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x1c8--manually-initiated-power-button-hold) — 2026-12-01 검은 화면 문구와 진행률, 매개변수 대조
- [The support case of a customer who said that all they could see was a black screen — The Old New Thing, Raymond Chen](https://devblogs.microsoft.com/oldnewthing/20261029-00/?p=112808) — 2026-10-29 게시. 8초와 12초, WER 업로드, Insider 빌드의 안내와 LPBH 분류 확인
- [Why are the Windows chassis hardware button hotkeys so strange? — The Old New Thing, Raymond Chen](https://devblogs.microsoft.com/oldnewthing/20230214-00/?p=107827) — 2023-02-14 게시. 7초 인식과 10초 UEFI 강제 종료 확인
- [Intel, Intel NUC 12 Extreme / Pro X Technical Product Specification, ACPI](https://edc.intel.com/content/www/us/en/publications/specification-nuc12dcm-nuc12edb/acpi/) — 2026-12-01 누름 시간별 동작 표 확인
- [UEFI Forum, ACPI Specification 6.5, 4. ACPI Hardware Specification](https://uefi.org/specs/ACPI/6.5/04_ACPI_Hardware_Specification.html) — power button override 문장은 검색 발췌로만 확인했고 원문 페이지는 이 환경에서 열리지 않았다
- [This message has been on the screen for almost two hours now. — Unsung, Marcin Wichary](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/) — 2026-11-27 게시. 사례와 전원 스위치의 변화
- [이 메시지가 화면에 거의 두 시간째 떠 있습니다 — GeekNews](https://news.hada.io/topic?id=38079)

## 관련 문서

- [[Graceful-Shutdown|Graceful Shutdown (요청, 유예 시간과 강제 종료)]]
- [[Container-Entrypoint-Signals|컨테이너 엔트리포인트와 시그널]]
- [[Battery-State-of-Charge|배터리 잔량 추정과 시스템 종료]]
- [[Linux-System-Boot-Composition|Linux 시스템 구성과 부팅 경로]]
- [[OS기초(OSFundamentals)|OS 기초]]
