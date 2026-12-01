---
tags: [web, network]
status: index
category: "웹&네트워크(Web&Network)"
aliases: ["웹&네트워크(Web&Network)", "Web & Network"]
---

# 웹&네트워크(Web&Network)

## 목차

- [[Internet-vs-Web|인터넷과 웹]] — 인터넷 인프라와 웹 응용 시스템의 차이, Tier 분류와 상호접속 주체, 웹의 탄생 배경, 1989년 요구사항이 만든 설계(저장과 표시 분리, URL, 단방향 링크와 끊긴 링크), 이름의 유래, 첫 구현의 세 요소, 초기 문서 뷰어 모델과 개방 표준, TCP/IP를 특허 없이 공개한 이유
- [[Web-Technology-Evolution|웹 기술의 진화와 퇴장 패턴]] — 플러그인, 브라우저 종속과 표준화가 기술 수명에 미치는 영향, 표준 API로 만드는 개인 웹 앱과 브라우저 저장의 한계
- [[Web-Service-Structure|웹 서비스의 구조]] — HTML, CSS, JavaScript 역할 분리, 정적과 동적 서버, 상태 저장 위치(DB, 세션, 쿠키), 브라우저 세 엔진과 WPT 적합성(Ladybird 사례), CSR과 SSR 판별(첫 문서 응답과 실행 후 DOM), 정적 문서에서 SPA까지의 진화 단계
- [[tech/web/frontend/프론트엔드(Frontend)|프론트엔드]] — React Learn/Reference, Next.js, React Native Guides/Components/APIs/Architecture, UI/state, DOM, 라우터, 캐시와 배포
- [[tech/web/http/HTTP|HTTP & API]] — HTTP 진화, 메서드 의미, Status, Content-Type, REST, GraphQL, gRPC와 Protobuf 인코딩, Rate Limit, Cookie, 분할 전송
- [[tech/web/network/네트워크(Network)|네트워크 (Network)]] — TLS, OSI 계층과 캡슐화(소켓 식별과 역다중화, 스트림과 메시지 경계, MTU/MSS, DPI), IP 헤더, LAN과 WAN, 토폴로지 유형, L2 스위치 계층과 업링크, 라우팅과 NAT, 응용 프로토콜(DHCP, DNS, SSH, 메일), 패킷 캡처와 Wireshark, TCP(헤더, 핸드셰이크, 흐름/오류 제어), 지연과 단절을 견디는 DTN, Loopback, Browser URL Flow
- [[tech/web/realtime/실시간(Realtime)|실시간 (Realtime)]] — SSE, WebSocket, STOMP, 채널 응답 매칭과 대기 종료, 채팅 아키텍처(메시지 전달 경로, 오프라인 알림, 이력 저장소), Web SDK 책임 경계
- [[Mobile-App-Architectures|모바일 앱 개발 방식 4유형]] — 네이티브, 모바일 웹, 웹 앱(SPA), 하이브리드(웹뷰), 다중 버전 공존과 API 호환, 코드 공유 전제의 재평가, 스토어 심사 대기의 꼬리와 출시 일정
- [[Android-WebView-JavaScript-Bridge|Android WebView와 JavaScript 브리지]] — WebView 도입 장단점, addJavascriptInterface와 addWebMessageListener 비교, requestId 응답 매칭, 브리지 보안 체크리스트
- [[Expo|Expo]] — Home/Guides/EAS/Reference/Learn 전체, SDK API, Expo UI, native 확장과 배포

## 추가 주제

- [x] [[Mobile-Network-Continuity|이동 환경의 통신 연속성]] — 주소 공간, 이동성, 오류 정정과 중계 자원의 구분
- [x] [[Wireless-Multiple-Access|무선 다중접속과 공간 다중화]] — OFDMA, MIMO와 링크 적응의 역할 구분
- [x] [[Self-Organizing-Network|SON과 무선 자원 관리]] — 망 자동 설정과 최적화, 수락 제어와 핸드오버, IP 유지 조건의 구분
- [x] [[Private-5G-Network|5G 특화망 (이음5G)]] — 비공중망 형태, 코어와 UPF 배치, 산업단지 코어 공유, 할당과 지정 절차
- [x] [[Game-State-Authority-and-Prediction|게임 상태 판정과 예측]] — 서버 권위, 재시뮬레이션, 명령 공유와 결정성의 조건
- [x] [[Game-Loop-Frame-Timing|게임 루프의 프레임 시간]] — 델타 타임, 고정 시간 간격과 보간, lockstep의 고정 dt 조건
- [x] [[Unity-UI-Canvas-Batching|Unity UI 캔버스 배칭과 분할]] — 캔버스 전체 재구성, 갱신 주기별 분할과 드로우콜 증가의 균형
- [[Satellite-Direct-to-Device|위성 직접 연결]] — LTE와 NTN 방식, 도플러와 서비스 지원 조건
- [[WebGPU-Cross-Runtime|WebGPU 코드 공유]]
- [[Web-3D-Adoption|웹 3D 채택의 장벽과 AI 코딩 이후의 변화]]
- [[Cross-Platform-Keyboard|플랫폼별 키보드 입력]]
- [[URL-Embedded-Documents|URL에 담긴 문서]]
- [x] [[HTML-Document-Structure-and-Forms|HTML 기초]] — 문서 골격, 의미 요소와 랜드마크, GET 폼과 제약 검증의 한계
- [x] [[CSS-Selectors-Cascade-and-Inheritance|CSS 기초]] — 선택자, 캐스케이드와 명시도, 상속과 초기값의 구분
- [x] [[Bootstrap-6-Migration|Bootstrap 6 전환]] — alpha 기준 클래스와 Sass, JavaScript 로딩과 브라우저 조건
- [x] [[Responsive-Web-Layout|반응형 웹 레이아웃]] — 좁은 화면의 정보 보존, 하단 바와 모달 메뉴의 접근성
- [x] [[Swiper-Carousel|Swiper 이미지 슬라이드]] — CSS와 JavaScript 구성, 상호작용 뒤 재생과 접근성 제어
- [x] [[Agent-Friendly-Websites|에이전트 친화적 웹사이트]] — 의미 있는 HTML, 접근성 정보와 시각적 표현의 일치
- [x] [[UI-Behavior-Primitives|UI 동작 프리미티브]] — 동작을 조합한 접근 가능한 컴포넌트, APG 포커스 계약과 검사의 층
- [x] [[Streaming-Markdown-Rendering|스트리밍 Markdown 렌더링]] — 확정 경계와 증분 갱신, 미완성 문법 보정, AI 응답 출력의 신뢰 경계
- [x] [[Performance-Budget-and-Design-Decisions|성능 예산과 디자인 결정]] — 디자인 요소가 쓰는 방문자의 시간, LCP 리소스 우선순위와 제한한 첫 로드 측정
- [x] [[Design-System-Lint#토큰 생성, 정적 검사와 화면 검증을 나눈다|디자인 토큰과 화면 검증]] — 기준값 생성, 실측 생략 표시, 일반 텍스트와 큰 텍스트의 대비 기준
- [x] [[HTTP-2#바이너리 프레이밍과 요청 스머글링|HTTP/2의 요청 스머글링 경계]] — 가변 길이 프레임, 필드 검증과 HTTP/1.1 변환
- [x] [[Frontend-Rendering-Models|프런트엔드 렌더링과 상호작용 모델]] — hydration, islands, resumability와 서버 HTML 조각 교체의 실행 비용
- [x] [[Fine-Grained-Reactivity|세밀한 반응성: 시그널 그래프와 비동기]] — 식 단위 갱신, Solid 2.0의 비동기 보류, 낙관적 갱신, 서버 함수와 진단 코드
- [x] [[Application-Layer-Protocols#SMTP 수락과 최종 배달은 다르다|SMTP 성공의 경계]] — 수신자 수락, 본문 수락과 배달 실패 반송
- [x] [[HTML-Email-Rendering|HTML 이메일 렌더링]] — Gmail의 CSS 처리 기준, 표와 인라인 스타일, 한 디자인의 다중 출력과 로컬 클라이언트 미리보기의 한계
- [x] [[HTTP-3#스트림별 멀티플렉싱 (HOL 블로킹 제거)|QUIC의 손실 격리 범위]] — 여러 스트림을 담은 패킷, 공유 제어와 QPACK 대기
- [x] [[Foldable-Web-Layout|폴더블 웹 레이아웃]] — Device Posture, 구획 수와 CSS 환경 변수, 미지원 환경의 기본 화면
- [x] [[HTTP-Status-Code#HTTP 성공과 업무 완료를 구분한다|HTTP 성공과 업무 완료]] — 200 응답과 결제 상태, 421의 의미, 결과 미확인과 재시도 경계
- [x] [[tech/web/http/versions/versions|HTTP/1.1, HTTP/2, HTTP/3 (진화, 멀티플렉싱, HPACK, QUIC, HOL 차이)]]
- [x] [[Content-Negotiation|Content Negotiation]] — 기존 보강: [[HTTP-Content-Type#요청 vs 응답|Accept와 Content-Type의 기본 관계]]
- [x] [[tech/web/http/Idempotency|Idempotent / Safe Method]]
- [x] [[API-Versioning|API Versioning]] — 기존 보강: [[API-Conventions-Operations#Versioning|URL, Header, Query 버저닝]], [[Mobile-App-Architectures#백엔드 관점: 클라이언트 유형이 서버에 미치는 영향|다중 클라이언트 버전 공존]]
- [x] [[API-Conventions-Response#페이지네이션|Pagination]] / [[API-Conventions-Response#필터링, 정렬, 검색|Filtering, Sorting, Search]]
