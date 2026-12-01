---
tags: [web, frontend, email, html-email, react, agent, testing]
status: done
verified_at: 2026-12-01
category: "웹&네트워크(Web&Network)"
aliases: ["HTML Email Rendering", "HTML 이메일 렌더링", "이메일 템플릿", "Email Template", "이메일 클라이언트 호환성", "Hyper Elements"]
---

# HTML 이메일 렌더링: 클라이언트 차이와 한 디자인의 여러 출력

HTML 이메일은 브라우저가 아니라 메일 클라이언트가 그린다. 클라이언트마다 읽는 HTML과 CSS의 범위, 다크 모드 처리와 계정 종류별 동작이 달라서 웹 페이지의 레이아웃을 그대로 보내면 받는 쪽에서 깨질 수 있다. 그래서 이메일은 표(table) 기반 레이아웃과 인라인 스타일을 기본으로 만들고, 클라이언트별 결과를 따로 확인한다.

## 클라이언트가 바꾸는 것: Gmail의 공개 기준

Gmail은 지원하는 CSS를 개발자 문서로 공개한다. 2026-12-01 문서 기준이다.

- `<style>`은 `<head>` 안의 것만 읽고 `<body>` 안의 것은 지운다. 모든 `<style>` 블록을 합쳐 16,384자를 넘을 수 없고, CSS 문법 오류가 있는 블록은 버린다. `<link>`, `@import`, `@font-face`도 지운다.
- 미디어 쿼리는 소문자 `all`과 `screen` 유형만 지원한다. `prefers-color-scheme`처럼 지원하지 않는 기능을 쓴 쿼리는 지운다. `(width >= 500px)` 같은 범위 문법이나 `:is()` 같은 새 선택자는 파싱에 실패해 `<style>` 블록 전체가 사라진다.
- 지원 목록에 없는 속성은 지운다. `position`, `flex`, `grid`, `gap`, `box-shadow`, `transform`, CSS 사용자 정의 속성(`--*`)이 여기에 든다. 가상 클래스는 `:hover`만 남는다.
- 모바일 앱에 등록한 Gmail이 아닌 계정(IMAP, POP, Exchange)은 인라인 `style` 속성만 지원한다. 웹, Android, iOS, 계정 종류와 테마 설정에 따라 결과가 다르다고 문서가 직접 밝힌다.
- 다크 테마에서는 `prefers-color-scheme`과 `color-scheme`을 지우고, 모바일 앱은 색을 반전할 수 있다. 메일이 길면 잘려 보일 수 있으므로 핵심 레이아웃과 글은 인라인 스타일로 둔다.

Windows의 classic Outlook은 Word의 레이아웃 규칙으로 메일을 그린다는 점이 또 다른 차이로 꼽힌다(아래 에뮬레이터 문서의 설명이며 Microsoft 문서로는 대조하지 않았다).

설계 기준: flex, grid와 사용자 정의 속성 같은 웹 레이아웃 기법 대신 표와 인라인 스타일로 만들고, `<style>`이 사라져도 핵심 내용이 읽히는지 확인한다. HTML과 같은 내용의 일반 텍스트 본문도 함께 만든다.

## 한 디자인을 여러 출력으로

영수증, 인보이스, 랜딩 페이지와 소셜 카드처럼 같은 내용과 스타일을 이메일, 웹 페이지, PDF와 이미지로 내야 할 때 출력마다 템플릿을 따로 두면 문구와 브랜드 색이 어긋난다. 디자인을 한 번 쓰고 출력별 마크업은 렌더러가 만드는 방식이 있다.

Hyper Elements(MIT)는 이 방식을 React 컴포넌트로 구현한 라이브러리다. 아래는 2026-12-01 저장소 README와 공식 문서 기준이다.

| 루트 요소 | 용도 | 출력 |
|---|---|---|
| `<Email>` | 영수증, 뉴스레터, 거래 메일 | 표 기반 이메일 HTML과 일반 텍스트(`render()`) |
| `<Page>` | 랜딩 페이지, 이메일의 웹 버전 | 반응형 HTML(`render()`) |
| `<Document>` | 인보이스, 보고서 | 인쇄용 HTML 또는 PDF(`renderPdf()`) |
| `<Canvas>` | 소셜 카드, Open Graph 이미지, 배너 | PNG 또는 SVG(`renderImage()`) |

- 색, 글꼴, 크기와 요소 스타일을 테마에 한 번 정의하면 그 테마를 쓰는 모든 출력이 따른다.
- 서버에서 브라우저, 호스팅 서비스나 API 키 없이 렌더링하며 결과 HTML에는 클라이언트 JavaScript가 필요 없다. React 18 이상이 필요하고, PDF와 이미지 렌더러는 Node.js에서 별도 import와 선택 의존성을 쓴다.
- 대상 출력이 표현할 수 없는 기능은 진단으로 알린다.

## 에이전트가 읽을 수 있는 피드백

생성된 HTML을 사람이나 에이전트가 직접 읽어 문제를 찾기는 어렵다. 같은 라이브러리는 확인 단계를 텍스트로 돌려준다.

- `validate()`는 코드, 심각도, 디자인 안의 위치와 고칠 방법을 담은 진단을 돌려준다.
- `outline()`은 HTML 대신 레이아웃을 텍스트로 보여 준다. 예를 들어 `Email 600px` 아래 `Heading h1 536px "Thanks, Ada."`처럼 요소, 폭과 문구가 나열되므로 빠진 내용이나 잘못된 폭을 렌더링 전에 찾는다.
- CLI(`@hyper-elements/cli`)의 `check`, `outline`, `render`, `preview`로 스크립트 없이 같은 확인을 한다. 디자인에 오류가 있으면 종료 코드 1을 돌려주므로 CI에 붙일 수 있다.
- 디자인 작성, 이메일 검사, 팀 템플릿용 에이전트 skill을 배포하고, 패키지에 든 `GUIDE.md`와 `REFERENCE.md`는 설치한 버전의 요소 정의에서 생성된다.

이 구성은 [[Design-System-Lint|디자인 시스템 lint]]처럼 진단을 AI 수정 입력으로 쓰는 루프의 한 예다.

## 기존 HTML 이메일을 로컬에서 검사한다

`@hyper-elements/email-clients`는 MJML, React Email이나 직접 쓴 HTML을 받아 classic Outlook, Outlook.com과 new Outlook, Outlook for Mac, Gmail(웹과 앱), Apple Mail, Yahoo Mail과 AOL Mail의 표시를 흉내 낸 미리보기를 만든다. React가 필요 없고 메일을 보내거나 업로드하지 않는다. 미리보기마다 그 클라이언트가 지우거나 바꾼 것(둥근 모서리, `rgba()` 색, `<style>` 규칙)과 Gmail이 메일을 자르는 위치를 보여 준다. CLI의 `--findings`는 Chrome, Edge 또는 Playwright의 Chromium으로 미리보기를 그려 문제를 모은다.

문서는 평균 98% 정확도(classic Outlook 97%, Outlook.com, Gmail 웹과 Yahoo Mail 99%)를 제시하지만 공급사 자체 측정이다. 에뮬레이터는 실제 엔진이 아니고, 다크 모드는 일부 클라이언트만 미리 보며 classic Outlook의 다크 모드는 측정하지 않았고, Outlook 앱과 Samsung Email 같은 클라이언트는 다루지 않는다고 함께 밝힌다. 중요한 발송 전에는 실제 클라이언트나 스크린샷 서비스로 대표 메일을 확인한다(운영 제안).

## 벤치마크 수치를 읽는 법

공급사가 공개한 이메일 벤치마크는 비밀번호 재설정, 제품 출시, 주문 영수증, 뉴스레터와 행사 초대의 다섯 요청을 방식마다 실행했다(표의 분모 16이 방식당 총 실행 수인지 요청별 반복 수인지는 벤치마크 페이지에서 다시 확인하지 못했다). headless Chromium에서 800px와 375px 폭으로 문구, 링크, 버튼, 이미지, 표 레이아웃(600px 폭, flex와 grid 금지)과 휴대폰의 가로 스크롤을 검사하고, 통과할 때까지의 시간과 출력 토큰을 중앙값으로 비교했다.

| 방식 | 통과까지 시간 | 출력 토큰 | 첫 검사 통과 |
|---|---|---|---|
| Hyper Elements 0.3 | 33초 | 1,831 | 16/16 |
| MJML 5.4.1 | 43초 | 2,762 | 16/16 |
| 직접 쓴 HTML | 60초 | 4,903 | 6/16 |
| React Email components 1.0.12 | 86초 | 6,215 | 12/16 |

한 에이전트와 한 모델로 짧고 완전히 지정된 요청을 처리한 결과이고 출력 토큰만 셌다(전체 사용량이나 비용이 아니다). Hyper Elements 프로젝트만 에이전트 지침 파일에서 패키지 가이드를 불러온 설정 차이도 문서가 밝힌다. 다른 에이전트, 모호한 요청이나 긴 메일에서는 결과가 달라질 수 있으므로 도구 선택의 보조 근거로만 쓴다.

## 선택할 때 확인할 것

- 출력이 이메일 하나뿐이면 이미 쓰는 MJML이나 React Email로 충분할 수 있다. 같은 내용을 웹, PDF와 이미지로도 내야 할 때 다중 출력 렌더러의 이점이 커진다(적용 판단).
- 템플릿을 새 라이브러리의 요소로 옮기면 그 라이브러리에 묶인다. 기존 템플릿에는 검사 도구만 먼저 붙여 볼 수 있다.
- 미리보기 통과는 발송 성공과 다르다. 수신 거부, 반송과 발신자 인증은 [[SES-Suppression-and-Subscription|SES 수신 거부와 구독 관리]] 같은 발송 측 계약에서 따로 확인한다.
- 0.x 버전의 라이브러리이므로 API와 지원 클라이언트 목록이 바뀔 수 있다. 도입 전 설치할 버전의 문서를 다시 대조한다.

## 출처

- [Hyper Elements README — hyper-elements](https://github.com/hyper-elements/hyper-elements) — 2026-12-01 출력 종류, 테마, 진단과 CLI, 에이전트 skill 대조
- [Hyper Elements, Test HTML emails in Outlook and Gmail locally](https://hyperelements.dev/docs/email-client-emulator) — 2026-12-01 지원 클라이언트, 정확도 주장과 한계 대조
- [Hyper Elements, Agent benchmark](https://hyperelements.dev/docs/benchmark) — 2026-12-01 요청 수, 실행 횟수, 검사 조건과 버전 대조
- [Google for Developers, CSS support in HTML emails](https://developers.google.com/workspace/gmail/design/css) — 2026-12-01 `<style>` 처리, 미디어 쿼리, 속성 목록, 계정별 차이와 다크 테마 대조
- [Hyper Elements - React 컴포넌트로 이메일, 웹페이지, PDF, 이미지를 만드는 라이브러리 — GeekNews](https://news.hada.io/topic?id=38091) — 정리의 계기

## 관련 문서

- [[Design-System-Lint|디자인 시스템 lint]] — 진단을 AI 수정 입력으로 쓰는 루프
- [[Code-Driven-Motion-Graphics|코드 기반 모션 그래픽과 영상 출력]] — 코드로 만드는 다른 산출물과 출력 검수
- [[SES-Suppression-and-Subscription|SES 수신 거부와 구독 관리]] — 발송 측 계약
- [[Storybook|Storybook]] — 컴포넌트의 상태별 렌더링 확인
