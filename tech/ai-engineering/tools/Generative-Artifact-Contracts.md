---
tags: [ai, image-generation, html, design, verification]
status: done
verified_at: 2026-11-24
category: "AI엔지니어링(AIEngineering)"
aliases: ["Generative Artifact Contracts", "AesCode", "Krea 3", "Open Intelligent UI", "생성형 UI", "OpenUI", "A2UI", "json-render", "GPT Image 2.6", "Images 2.6"]
---

# 생성형 시각 산출물의 내용, 디자인과 편집 계약

시각 산출물 생성에서는 내용의 정확성, 디자인과 수정 가능성을 별도 계약으로 둔다. 이미지는 스타일과 구도를 전달하기 좋고 HTML/CSS는 문구, 데이터와 구조를 검사하고 편집하기 좋다.

## 참조 이미지는 내용의 정본과 구분한다

AesCode는 참고 이미지에서 미적 단서를 얻어 편집 가능한 HTML/CSS를 생성하는 Microsoft 연구 프로젝트다. 2026-10-16 공식 저장소 대조 기준, **프롬프트가 내용의 정본이고 이미지는 레이아웃과 스타일의 참고**다. 이미지 속 잘못된 숫자나 문구를 그대로 복제하지 않도록 학습 목표를 분리한다.

설계 그래프는 텍스트, 표, 차트와 영역 및 정렬 관계를 표현한다. 실행, 정확한 문구, 경계, 표와 차트 데이터, 의미 배치 및 여백을 개별 검증하고 나머지 시각 속성도 평가한다. 제공 발췌는 HTML 표와 ECharts 차트를 출력해 데이터를 확인하고 수정하는 방식을 설명한다. 이번에 전체 학습과 생성 결과를 재현하지 않았다.

적용 순서는 내용과 데이터를 먼저 확정하고, 참조 디자인을 분리해 전달한 뒤, 브라우저에서 렌더링한 결과와 문구 및 데이터의 원본을 대조하는 것이다. HTML이 유효하다는 것과 읽기 좋은 디자인이라는 것은 다른 합격 조건이다.

## Krea 3의 부분 편집과 피사체 보존

2026-10-16 공식 발표 대조 기준, Krea 3는 상품과 인물의 일관성을 유지하는 이미지 편집을 겨냥한다. 공식 소개 가격은 2K 한 장당 $0.06이고 1K는 $0.03이며 실제 채널별 가격은 사용 전 확인한다. 벤더가 제시한 속도와 일관성은 자체 측정 및 시연이며 모든 입력의 보장은 아니다.

**참조 이미지 수는 공식 발표 기준 최대 6개**다. 제공된 2026-10-16 GeekNews 발췌의 최대 8개와 달라 공식 표기를 우선했다. 발췌의 변경 영역 탐지 후 렌더링, 별도 편집 학습과 색상 코드 지정 설명은 내부 구현 전체를 확인한 내용이 아니다. 이 세부는 기술 문서나 후속 발표로 대조할 항목이다.

모델의 보존 주장을 실제 픽셀 보존과 구분한다. 배경만 바꾸는 작업도 로고, 작은 글씨, 부품과 피사체 경계를 원본과 비교한다. 반복 편집에서는 바로 앞 결과만 기준으로 삼지 않고 최초 승인본과 함께 대조한다.

## 위치 표시 편집과 SVG, GIF 출력은 산출물 계약이 다르다

2026-11-09 OpenAI API 변경 이력, 이미지 생성 가이드와 API 레퍼런스 대조 기준, 2026-11-04 나온 GPT-Image-2.6 Sunburst(세밀한 작업)와 Flare(빠른 반복)는 Image API에서 complexity 설정, 위치 표시(markup) 편집, SVG 출력과 GIF 출력을 지원한다. 같은 날 시스템 카드는 GIF 생성과 사진 위 표시 편집을 ChatGPT와 API에, SVG 출력은 API에 제공한다고 적는다. 이미지 출력 단가는 출력 토큰 100만 개당 30달러다.

- **위치 표시 편집**: `POST /v1/images/edits`에 첫 입력 이미지와 같은 픽셀 크기의 투명 PNG 오버레이를 `markup`으로 보내고, 바꿀 내용은 프롬프트에 적는다. 지원하는 GPT Image 2.5와 2.6 모델에서 쓰고 추가 요금은 없으며, Responses API의 영역 편집은 마스크를 쓴다. 가이드 예시도 표시한 꽃병만 바꾸고 나머지는 유지하며 표시선은 지우라고 프롬프트에 직접 쓴다. 표시는 수정 위치의 안내일 뿐 표시 밖 픽셀의 보존 보장이 아니므로 앞 절처럼 원본과 비교한다.
- **complexity**: 렌더링 전에 계획하는 양을 `low`, `medium`, `high`로 정하고 생략하면 `high`다. 배경이나 간판 하나를 바꾸는 편집은 낮은 값이, 글자가 많거나 객체 관계가 복잡한 구성은 높은 값이 맞을 수 있지만, 높이면 지연이 늘고 원치 않는 변경이 생길 수 있다고 가이드가 함께 적는다. 렌더링 품질은 별도의 `quality`가 정하고 complexity에는 따로 요금이 붙지 않는다.
- **SVG 출력**: generations 엔드포인트에서 `output_format: "svg"`, `n=1`로만 요청하고 스트리밍, 부분 이미지와 압축 설정을 쓸 수 없다. API가 참조 래스터 이미지를 먼저 만들고 별도의 작성 모델이 이를 SVG로 옮기므로, `quality`와 complexity는 참조 이미지에 적용되고 비용도 두 모델의 토큰을 함께 낸다(응답의 `svg_usage`에 작성 모델 사용량이 따로 온다). 결과는 스크립트, 외부 자원과 내장 래스터 이미지가 없는 정적 벡터 문서이며, edits 엔드포인트는 SVG를 출력하지도 입력으로 받지도 않는다.
- **GIF 출력**: generations와 edits에서 `output_format: "gif"`로 요청한다. `frame_count`는 2~16(기본 9), `frame_duration_ms`는 20ms 이상(기본 200)이고 스트리밍, 마스크와 압축 설정을 쓸 수 없다. API 레퍼런스는 선택한 모델의 GIF 프리뷰 접근이 필요하다고 적고, 시스템 카드는 움직임에 담긴 정책 위반을 탐지하기 어렵다고 밝힌다.

SVG는 벡터 편집기에서 경로, 색과 글자를 실제로 고칠 수 있는지와 참조 이미지와의 형태 차이를 보고, GIF는 반복 연결, 프레임 사이 피사체 일관성과 파일 크기를 본다(검수 제안). 이미지 생성과 편집은 실행하지 않았다.

## 기계 설명도는 그림과 동작 모델을 함께 검수한다

2026-10-22 공식 저장소 README 대조 기준, Anatomy는 기술 개념을 작동하는 기계에 빗대어 설명하는 상호작용 등각 그림을 생성하는 Agent Skill이다. SVG를 바탕으로 WebGL 효과와 선택적 3D 표현을 더하며, 독립 HTML, SVG 파일 또는 React 컴포넌트를 산출물로 삼는다. 좌표축과 데이터 계열을 그리는 차트 라이브러리와는 용도가 다르다.

입력에는 설명할 개념, 실제 개수와 임계값, 움직여야 할 부분과 배치할 화면을 함께 적는다. 예를 들어 연결 풀을 기계로 표현할 때는 연결 수, 대기 조건과 반환 시점을 먼저 정한다. 이 예시는 설명도를 검수하는 기준이며 특정 구현의 동작을 재현했다는 뜻은 아니다.

기하 검사는 부품의 연결과 겹침을, 브라우저 캡처는 화면과 움직임을 확인하는 수단이다. 그림이 정상 렌더링돼도 비유가 실제 시스템의 동시성이나 실패 처리를 올바르게 설명하는지는 별도로 대조해야 한다. README는 3D 모드를 beta로 표시하고 검증 사례의 범위를 제한한다. 이번 확인에서는 설치, 생성과 브라우저 실행을 시험하지 않았다.

## 답의 형식을 에이전트가 고르는 생성형 UI

생성형 UI는 에이전트가 요청마다 텍스트 답, 미리 만든 네이티브 컴포넌트, 새로 생성한 상호작용 화면 중 무엇으로 답할지 고르는 방식이다. 2026-10-27 CopilotKit의 Open Intelligent UI 저장소 README(MIT, main 8391a94c1c) 기준 구성과 경계는 다음과 같다.

- **렌더러 선택:** 기본 답변 모델은 OpenAI의 `chat-latest` 별칭이고, 별도의 Jev 라우터(`jev-latest`)가 턴마다 렌더러와 시각화를 고른다. 단순 표는 A2UI로, 차트, 다이어그램, 계산기와 지도는 Open Generative UI로 보낸다. 제공자 호출이 실패하면 다른 라우터나 모델로 조용히 바꾸지 않고 실패를 드러낸다.
- **실행 격리:** 맞춤 화면은 `generateSandboxedUi`가 HTML, CSS와 JavaScript를 격리된 iframe으로 스트리밍한다. 화면 안의 조작은 샌드박스에서 돌고, 사용자가 누른 후속 요청만 검증된 호스트 브리지로 값을 넘겨 새 에이전트 턴을 시작한다. 이전 출력을 고치는 호출 간 패치 API는 없어 각 출력이 별도 산출물로 남는다.
- **데이터 표시:** 예시 화면의 숫자는 실제 업무나 날씨 데이터가 아니고 지도의 연결선은 검증된 경로가 아니라고 README가 밝힌다. 생성한 화면에 출처와 실데이터 여부를 표시하는 일은 화면 생성과 별개의 계약이다.
- **키 처리:** 방문자가 입력한 API 키는 브라우저 메모리에만 두지만 요청은 애플리케이션 서버를 거쳐 각 제공자로 가므로, 운영자를 신뢰할 수 있는 배포에서만 쓰라고 안내한다.
- **검증 범위:** 테스트와 빌드 통과만으로는 모델 접근이나 배포가 검증되지 않아, 출시 절차에 브라우저 검사와 실제 제공자 호출 smoke test를 둔다.

검수할 때는 화면이 렌더링되는지와 별개로 계산 결과와 표의 값을 원본 데이터와 대조하고, 샌드박스 밖으로 나가는 값이 브리지 검증을 거치는지 확인한다(운영 제안). 설치와 실행은 하지 않았다.

### 선언형 UI 형식은 등록한 컴포넌트와 action 안에서 조합하게 한다

위의 샌드박스 방식이 HTML, CSS와 JavaScript를 새로 생성한다면, 선언형 형식은 모델이 개발자가 등록한 컴포넌트, action과 데이터 바인딩 안에서 화면을 기술하게 한다. OpenUI Lang은 여기에 상태 변수, Query와 Mutation 문장, `@Run`, `@OpenUrl` 같은 action까지 담아 모델이 연결을 생성하고 런타임이 실행하므로, 화면 구조만 담는 형식으로 보지 않는다. 2026-11-09 공식 문서와 저장소 대조 기준 세 형식은 다음과 같다.

| 형식 | 관리 주체 | 출력과 스트리밍 | 렌더러 |
|---|---|---|---|
| OpenUI Lang | Thesys(OpenUI, MIT) | `root = Stack([header, chart])`처럼 줄 단위 `identifier = Expression`. 도착한 줄부터 파싱해 구조를 먼저 그리고 데이터를 채운다 | React, Vue, Svelte, Angular 공식 런타임 |
| json-render | Vercel Labs(Apache-2.0) | Zod로 타입을 정한 catalog의 컴포넌트와 action만 쓰는 JSON spec. 스트림 compiler가 chunk마다 patch를 낸다 | React, Vue, Svelte, Solid, React Native 등 |
| A2UI | Google 제작(a2ui.org 기준, 저장소 a2ui-project/a2ui, Apache 2.0) | 평평한 스트리밍 JSON 구조의 선언형 데이터이며 실행 코드가 아니다 | 2026-11-24 SDK 문서 기준 React, Lit, Angular, Flutter, SwiftUI는 v1.0, Jetpack Compose는 v0.9.1까지 |

- **연결 방식:** OpenUI는 컴포넌트 라이브러리 정의에서 system prompt를 생성해 백엔드의 system prompt에 붙이고, 응답 스트림을 `@openuidev/react-lang` 같은 런타임이 파싱해 내 컴포넌트로 렌더링한다. 파서는 검증에 실패한 부분을 버리고 나머지를 보여 주므로, 화면이 떴다는 사실이 모델 출력 전체가 유효했다는 뜻은 아니다.
- **토큰과 지연 수치:** Thesys가 자체 공개한 벤치마크(46개 화면, 6개 모델)는 화면당 평균 출력 토큰을 OpenUI 1,362, A2UI 2,823, json-render 3,258로 제시한다. 저장소 README의 7개 시나리오 tiktoken 합계는 json-render 대비 약 2.1배 차이인데, 같은 README의 비교표는 json-render와 A2UI를 토큰 3배, 60 tok/s 환산 지연 4.9초 대 14.2초로 적고 산출 시나리오를 밝히지 않는다. 4.9초는 가장 차이가 큰 단일 시나리오의 OpenUI 토큰 수와 맞아 전체 합계가 아닌 최선 사례 수치로 보인다(해석). 벤치마크 페이지의 시간도 50 tok/s 기준 환산값이다. 벤더가 설계한 측정이므로 형식 선택 전에는 내 컴포넌트와 모델로 출력 토큰, 첫 렌더 시점과 검증 실패율을 다시 잰다(운영 제안).
- **경계:** 선언형 형식의 안전성은 등록한 컴포넌트와 action의 권한에서 나온다. OpenUI 명세는 custom function을 순수한 동기 함수로 제한하고 프로그램에 적힌 `@Name(...)` 호출만 custom action을 만든다고 정한다. toolProvider는 Renderer 옆 브라우저에서 돌며, architecture 문서는 데이터 접근을 서버에 두려면 도구 함수를 API route나 서버의 MCP로 연결하라고 하고 예시가 인증을 생략해 운영 코드에는 필요하다고 경고한다. 모델이 고를 수 있는 Mutation이나 action이 결제나 삭제를 부른다면 그 API에서 인증과 권한을 확인한다(운영 제안).

OpenUI 문서는 채팅 안의 차트와 폼뿐 아니라 대시보드, CRUD와 모니터링 화면도 대상으로 제시하며, LLM이 화면을 한 번 생성한 뒤에는 Query 재조회도 LLM 호출 없이 도구로 실행하는 모델을 설명한다. 클릭마다 앱 화면 전체를 새로 생성하는 방식은 이와 다른 패턴이다. 그런 시연에서는 깨진 화면과 제공자 rate limit이 반복됐다는 사례가 있으므로, 백엔드와 권한은 고정한 채 화면만 생성하고 생성 실패를 정상 경로로 다루는 구성을 전제로 검토한다(운영 제안). 설치와 실행은 하지 않았다.

### A2UI 1.0의 카탈로그 계약과 추론 형식

Google은 2026-11-11 A2UI 1.0을 첫 안정 버전으로 발표했다. 2026-11-24 공식 문서 기준 현재 프로토콜은 v1.0이고, v0.9.1과 v0.9는 이전 버전, v0.8은 지원 중단(deprecated) 상태다.

- **처리 흐름:** 서버의 에이전트 SDK가 `catalog.json`에서 프롬프트 지침과 문법 규칙을 만들고, 모델 출력을 카탈로그와 대조해 검증한 뒤 `createSurface`, `updateComponents`, `updateDataModel` 메시지로 바꿔 AG-UI, A2A, MCP나 WebSocket으로 보낸다. 클라이언트 렌더러는 평평한 컴포넌트 목록을 트리로 풀어 플랫폼의 네이티브 위젯으로 그린다. 입력 값은 화면의 데이터 모델에만 반영되고 바로 에이전트로 가지 않으며, 버튼 같은 명시적 조작이 `action` 메시지에 데이터 모델의 값을 실어 에이전트에 보낸다.
- **카탈로그:** 컴포넌트(JSON Schema로 적은 속성), 함수와 시스템 프롬프트에 붙는 `instructions`를 담은 에이전트와 렌더러 사이의 계약이다. 렌더러가 `supportedCatalogIds`로 지원 목록을 알리면 에이전트가 화면마다 `catalogId`를 고른다. 기본 카탈로그에는 범용 컴포넌트 18개와 함수 14개(서식, 입력 검증, 논리 연산, URL 열기)가 있고, 자체 카탈로그는 `catalog.json`을 쓰고, 에이전트에 불러오고, 클라이언트에 같은 `catalogId`로 대응하는 위젯을 등록하는 세 단계로 만든다. 작업이나 사용자 역할에 필요 없는 컴포넌트와 함수를 빼면 프롬프트 토큰과 모델이 낼 수 있는 화면 기능이 함께 준다.
- **응답 형태의 범위:** 공식 사이트는 같은 요청이 미리 만든 위젯(모델은 고르고 값만 채운다), 카탈로그 컴포넌트의 조합, 샌드박스 iframe에서 도는 생성 HTML과 JS 가운데 하나로 돌아올 수 있다고 설명한다. 미리 만든 위젯은 예상하지 못한 흐름을 다루지 못하고, 생성 코드는 자유롭지만 앱의 디자인 시스템, 상태와 접근성에서 떨어진다. A2UI는 조합을 중심에 두되 미리 만든 위젯을 카탈로그 컴포넌트나 서버 쪽 매크로로 등록하고, 생성 HTML을 A2UI 화면 안의 MCP App으로 넣을 수 있게 한다.
- **Express와 토큰:** 모델은 wire JSON 대신 `<a2ui>` 태그 안의 위치 인자 표기인 Express로 쓰고 SDK가 이를 wire JSON으로 컴파일한다. TypeScript, Python, Dart 에이전트 SDK의 기본 형식이다. 공식 평가(`core_v1_0` 표본 54개, `gemini-3.8-flash`, temperature 0, 사고 끔)에서 Direct JSON 대비 입력 토큰 중앙값은 10,980에서 6,000(−45.4%), 코드 토큰은 807에서 297(−63.2%)로 줄었고 Pass@1은 둘 다 98.1%였다. 사고를 제한하지 않으면 사고 토큰이 두 형식 모두 약 1,400개라 전체 출력 감소는 22.9%에 그친다. 앞의 Thesys 벤치마크가 A2UI를 어느 형식으로 쟀는지는 확인하지 않았으므로 두 수치를 바로 비교하지 않고, 내 카탈로그와 모델로 다시 잰다(운영 제안).
- **보안 경계:** 카탈로그는 명시적 허용 목록이고 에이전트는 HTML, CSS나 실행 스크립트를 보내지 않는다. v1.0 함수는 `allowedCallers`(기본 `rendererOnly`, `agentOnly`, `rendererOrAgent`)와 `requiresUserActivation`을 선언하며, `openUrl`처럼 사용자 조작이 필요한 함수는 `rendererOnly`여야 하고 렌더러가 실행 시점에 확인해 어긋난 호출을 거부한다. 허용 목록은 무엇을 그릴지만 제한하므로 `Image` 같은 컴포넌트가 참조하는 외부 URL과 화면에 담기는 값은 따로 검증한다(운영 제안). MCP App 안에서는 호스트의 CSP가 허용 목록에 없는 외부 미디어를 막으므로 쓰는 출처를 선언해야 한다.
- **결정을 받는 화면:** 발표 글의 Gemini Notebook 예는 슬라이드를 만들기 전에 발표용과 상세 자료 중 어떤 형식으로 어떤 주제를 다룰지 카드로 먼저 묻고, 형식, 초점과 시각 스타일을 고칠 수 있는 검토 카드를 이어 보여 준다. 에이전트의 긴 텍스트 질문에 사람이 텍스트로 답하는 왕복을 선택 조작으로 바꾸는 쓰임이며, 사람의 판단이 병목이 되는 구조는 [[Agent-Terminal-Workspaces-Human-Bottleneck|사람 병목과 판단 대기열]]이 다룬다.
- **지원 범위와 쓰임:** 공식 렌더러는 React, Lit, Angular, Flutter, SwiftUI, Jetpack Compose이고 Jetpack Compose만 v0.9.1까지 지원한다(발표 글은 v1.0 예정으로 적는다). 에이전트 SDK는 TypeScript, Python, Dart다. 공식 문서는 정적 카드로는 경직되고 iframe 코드로는 브랜드, 접근성이나 보안 경계가 깨지는 다단계 흐름, 한 에이전트 스트림을 여러 플랫폼에 그리는 경우, 실행 코드 대신 선언형 데이터를 보내야 하는 원격, 다중 에이전트나 신뢰 경계 너머의 연동을 쓰임으로 든다.

## 슬라이드는 원본 편집과 내보낸 파일을 따로 확인한다

2026-11-03 OpenAI 공식 Space 안내 대조 기준, ChatGPT Slides는 웹과 데스크톱의 Space에서 텍스트, 이미지, 도형, 표와 차트를 직접 편집하거나 선택한 요소의 수정을 요청할 수 있다. 웹에서는 PowerPoint(`.pptx`), PDF와 Google Slides로 내보낼 수 있다. Space가 활성화된 계정이 전제이며, 이 안내만으로 개별 계정의 사용 가능 여부를 확정하지 않는다.

Space 안에서 요소를 편집할 수 있다는 사실을 내보낸 모든 요소가 같은 방식으로 편집된다는 보장으로 옮기지 않는다. 공식 안내도 내보낸 덱의 내용과 서식을 다시 검토하도록 요구한다. 다음은 이를 적용한 검수 제안이다.

- 입력에 발표 대상, 목적과 분량을 쓰고, 승인된 수치와 참고 디자인을 구분한다. 누락된 예산이나 실적은 생성으로 채우지 않는다.
- 수정 요청 뒤에는 실제 슬라이드의 표와 차트 값을 확인한다. 완료 응답만으로 저장과 반영을 판단하지 않는다.
- 내보낸 파일을 대상 편집기에서 열어 필요한 표 셀, 차트 데이터와 텍스트를 실제로 수정해 보고, 원본과 수치 및 레이아웃을 대조한다.

영상 한 번의 생성 시간과 장수는 일반 성능 기준이 아니다. 여기서는 기능 안내만 대조했으며 파일 생성, 내보내기와 편집 보존은 실행하지 않았다.

**사례: 디자인을 통째로 맡긴 발표에도 내용 계약은 남는다.** The Last Boring Slide는 흰 배경의 평범한 슬라이드에서 시작해 화면 속 커서가 슬라이드를 직접 고치기 시작하는 인터랙티브 3D 발표다(Three.js로 만든 13개 장면, 자동 재생 약 8분). 제작자가 공개한 설명은 AI의 미래와 지능 폭발을 주제로 인상적인 발표를 만들어 달라는 다섯 문장 요청 한 번으로 약 40분 만에 만들었고, 디자인과 장면 구성은 모델에 맡겼으며, 비용은 Opus 5.5 API 요금으로 환산해 약 90달러였다고 적는다. 밝힌 모델 이름(Opus 5.6)은 공식 발표로 확인되지 않았고 시간과 비용도 확인하지 못했다. 디자인을 맡겨도 발표에는 수치와 인용이 많이 들어간다. 이 발표는 METR의 50% 시간 지평 추세, AI 개발 가속을 모델링한 시나리오, 기업 내부의 코드 작성 비율 같은 수치를 싣고, 2027년 7월의 200시간 점은 측정이 아닌 추세 연장의 점선으로 표시한다. 그중 한 모델의 시간 지평 약 40시간(범위 13~2,645시간)이라는 값은 2026-12-01 METR의 시간 지평 페이지에 없으며, 그 페이지는 2026-09-08 이후 적극적으로 갱신하지 않고 16시간이 넘는 측정은 현재 과제 세트로 믿을 수 없다고 적는다. 생성된 발표는 디자인 검수와 별도로 수치마다 출처와 기준일을 확인하고, 측정값, 추세 연장과 시나리오를 화면에서 구분했는지 본다(적용 제안). 발표에 쓰인 도미노와 1도 오차 비유의 가정은 [[AI-Alignment-and-Control#자기 개선과 통제 범위의 변화|AI 목표 정렬과 행동 통제]], 시간 지평을 읽는 조건은 [[AI-Capability-and-Cost-Trends#시간 지평은 AI의 연속 실행 시간이 아니다|시간 지평의 단위]]에 있다.

## 산출물별 검수 기준

| 산출물 | 검수 |
|---|---|
| 대시보드와 슬라이드 HTML | 수치와 단위, 차트 데이터, 잘림과 글자 크기 |
| 상품 이미지 | 형태, 색, 로고, 문구와 보이지 않는 면의 생성 |
| 반복 캠페인 변형 | 기준 이미지와 시리즈의 피사체 일관성 |
| 인쇄용 결과 | 실제 크기, 해상도, 재단과 색상 규격 |
| 생성형 UI 응답 | 렌더러 선택, 계산과 표의 값, 샌드박스와 브리지 경계, 예시 데이터 표시, 선언형 출력의 검증 실패로 버려진 부분 |
| 벡터 로고와 아이콘(SVG) | 편집기에서의 경로, 색, 글자 수정 가능 여부와 참조 이미지와의 형태 차이 |
| 애니메이션 GIF | 반복 연결, 프레임 사이 피사체 일관성, 프레임 수와 재생 시간, 파일 크기 |

이번 확인은 공식 자료 대조다. 이미지 생성과 성능 측정, HTML 렌더링 품질 시험은 수행하지 않았다.

## 출처

- [OpenAI, Get started with ChatGPT Space](https://learn.chatgpt.com/docs/space/getting-started) — 2026-11-03 Slides의 요소 편집, 웹 내보내기와 결과 검토 범위만 대조. 다른 제품 절의 기존 확인일은 유지한다.
- [OpenAI API, Image generation](https://developers.openai.com/api/docs/guides/image-generation) — 2026-11-09 GPT Image 2.6의 complexity, markup 편집, SVG와 GIF 출력, 비용 대조
- [OpenAI API, Create image](https://developers.openai.com/api/reference/resources/images/methods/generate) — 2026-11-09 GIF 프레임 범위와 프리뷰 접근, SVG 작성 모델과 `svg_usage` 대조
- [OpenAI API, Changelog](https://developers.openai.com/api/docs/changelog) — 2026-11-04 GPT-Image-2.6 Sunburst와 Flare 출시, GPT Image 2.5와 2.6의 markup 편집 추가
- [ChatGPT Images 2.6 System Card — OpenAI Deployment Safety Hub](https://deploymentsafety.openai.com/chatgpt-images-2-6) — 2026-11-04, 제공 범위(ChatGPT와 API), 출처 표시와 GIF 안전 평가의 한계
- [AesCode: Aesthetic Code Generation with Decoupled Cross-Modal Rewards — Microsoft](https://github.com/microsoft/AesCode)
- [Introducing Krea 3 — Krea](https://www.krea.ai/blog/introducing-krea-3)
- [Anatomy — GitHub, wheresryan22](https://github.com/wheresryan22/anatomy) — 2026-10-22 출력 형식, 검수 도구와 3D beta 범위 대조
- [The Last Boring Slide](https://thelastboringslide.com/) — 2026-12-01 장면 13개의 구성, 시간 지평 장면의 수치와 범위, 추세 연장 표시 확인. 제작자, 사용 모델, 제작 시간과 비용은 페이지에서 찾지 못함
- [Task-Completion Time Horizons of Frontier AI Models — METR](https://metr.org/time-horizons/) — 2026-12-01 최종 갱신일(2026-09-08), 적극 갱신 중단 안내와 16시간 초과 측정의 한계 확인. 발표에 실린 모델과 약 40시간 값은 이 페이지에 없음
- [The Last Boring Slide - 스스로 고쳐 쓰는 AI 발표 자료 — GeekNews](https://news.hada.io/topic?id=38172) — 학습 계기. 제작자의 공개 게시물과 제작 과정 분석은 이 요약으로만 봄
- 사용자 제공 GeekNews 발췌: 2026-10-14 AesCode, 2026-10-16 Krea 3. 참조 이미지 수의 차이와 미대조 내부 설명을 본문에 남겼다.
- [Open Intelligent UI — GitHub, CopilotKit](https://github.com/CopilotKit/OpenIntelligentUI) — 2026-10-27 README(main 8391a94c1c)로 렌더러 라우팅, 샌드박스와 브리지, 키 처리와 출시 검증 대조
- [OpenUI](https://www.openui.com/) — 2026-11-09 예시 문장과 Thesys 관계 대조
- [OpenUI, OpenUI Lang](https://www.openui.com/docs/openui-lang) — 2026-11-09 줄 단위 파싱, 검증 실패 부분 처리와 prompt 생성 대조
- [OpenUI, OpenUI Lang Specification](https://www.openui.com/docs/openui-lang/specification) — 2026-11-09 상태, Query와 Mutation, action과 custom function 제약 대조
- [OpenUI, OpenUI Lang Architecture](https://www.openui.com/docs/openui-lang/architecture) — 2026-11-09 toolProvider 실행 위치, 인증 생략 경고와 대상 화면 대조
- [OpenUI, Benchmarks](https://www.openui.com/benchmarks) — 2026-11-09 Thesys 자체 측정의 화면 수, 모델 수와 출력 토큰 대조
- [The Weird Future Of User Interfaces — YouTube, Better Stack](https://www.youtube.com/watch?v=AhVHtwh5k3E) — 2026-10-23 공개 영상, 계기 자료와 화면 전체 생성 시연의 실패 사례. 사실은 위 OpenUI 문서, 저장소와 a2ui.org로 대조했고 영상의 토큰과 지연 배수는 옮기지 않았다
- [openui — GitHub, thesysdev](https://github.com/thesysdev/openui) — 2026-11-09 패키지 구성, 지원 런타임, 라이선스와 README 비교표 대조
- [json-render — GitHub, vercel-labs](https://github.com/vercel-labs/json-render) — 2026-11-09 catalog 제한, 스트림 compiler와 렌더러 대조
- [A2UI](https://a2ui.org/) — 2026-11-09 선언형 데이터 형식, 제작 주체와 [렌더러 목록](https://a2ui.org/reference/renderers/)의 v1.0 상태 대조. 2026-11-24 응답 형태의 범위와 라이선스를 다시 확인했고, 렌더러 목록 주소는 아래 SDK 문서로 넘어간다
- [A2UI 1.0: Build delightful, fast, reliable, agentic experiences — Google Developers Blog](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/) — 2026-11-11 게시. 2026-11-24 첫 안정 버전 발표, 공식 렌더러와 Jetpack Compose의 v0.9.1 상태, 에이전트 SDK 언어와 Gemini Notebook 예 대조
- [A2UI, Overview: How A2UI Works](https://a2ui.org/concepts/overview/), [Messages](https://a2ui.org/concepts/messages/), [Catalogs](https://a2ui.org/concepts/catalogs/), [Inference Formats](https://a2ui.org/concepts/inference-formats/), [SDKs](https://a2ui.org/concepts/sdks/), [How to Define a Catalog](https://a2ui.org/guides/defining-a-catalog/), [llms.txt](https://a2ui.org/llms.txt) — 2026-11-24 처리 흐름과 메시지, 기본 카탈로그 구성, 함수 호출 경계, Express 기본값과 토큰 평가, 렌더러별 지원 버전, 프로토콜 버전 상태와 쓰임 대조. MCP App의 CSP 조건은 [Render A2UI Inside an MCP App](https://a2ui.org/guides/a2ui-in-mcp-apps/)으로 확인
- [요즘 구글 폼 좋네 | AI가 응답하는 방식이 바뀝니다 (A2UI) — YouTube, 개발동생](https://www.youtube.com/watch?v=XDIoLsgZs6s) — 2026-11-23 업로드, 2026-11-24 사람이 단 자막 전체 확인. A2UI 1.0 절의 계기 자료이며 사실은 위 공식 문서와 발표 글로 대조했다. 저장소 별 수, 기여자 수, 웹 패키지 주간 다운로드 수, 커뮤니티 렌더러 수, 플레이그라운드와 자작 데모의 시간과 토큰, Google이 이미지 주소를 통한 유출과 숨은 폼 위험을 언급했다는 부분은 1차 출처에서 확인하지 못해 쓰지 않았다
- 사용자 제공 GeekNews 알림 요약(2026-10-16~27): OpenIntelligentUI. 게시물 URL은 확인하지 못했고 위 저장소로 대조했다. [Anatomy](https://news.hada.io/topic?id=35670)도 같은 기간 알림에 다시 올라왔으며 내용은 위 2026-10-22 대조와 같다.

## 관련 문서

- [[Generative-Product-Image-Workflow|생성형 상품 이미지 검수]]
- [[Claude-Design-Handoff|디자인과 구현 인계]]
- [[LLM-Hallucination-Verification|내용의 근거 확인]]
- [[Agent-Terminal-Workspaces-Human-Bottleneck|사람 병목과 판단 대기열]] — 결정을 받는 화면의 쓰임
