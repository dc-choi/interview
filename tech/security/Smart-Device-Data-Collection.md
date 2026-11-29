---
tags: [security, privacy, iot, smart-tv, acr, consent, wearable]
status: done
category: "보안(Security)"
aliases: ["Smart Device Data Collection", "스마트 기기의 데이터 수집", "Automatic Content Recognition", "ACR", "자동 콘텐츠 인식", "스마트 TV 시청 추적", "Bystander Privacy", "주변인 프라이버시", "스마트 안경 탐지", "AI 안경 부정행위"]
---

# 스마트 기기의 데이터 수집과 거부의 범위

TV, 스트리밍 기기, 몸에 지니는 녹음 기기와 스마트 안경은 사용자가 기능을 직접 쓰지 않을 때도 화면, 소리와 주변 네트워크의 정보를 서버로 보낼 수 있다. 판단할 것은 세 가지다. 누가 무엇을 수집하는가, 설정에서 끄면 무엇이 남는가, 설정을 바꿀 수 없는 사람은 어떻게 보호되는가.

아래 업체 답변은 The Verge가 TV와 스트리밍 기기 업체 11곳에 보낸 예/아니요 형식의 질문 17개에 대한 답을 2026-11-16 GeekNews 요약으로 확인한 것이다. 원문 기사는 도입부(초대한 업체, 미응답 업체, 거부 뒤 관측 연구의 인용)만 대조했고 질문별 답변 전체는 대조하지 않았다. 답변은 각 업체의 자기 설명이며 독립 검증 결과가 아니다. Panasonic, Sony, Vizio는 질문에 답하지 않았고 Hisense는 응답하지 않았으며, Apple과 TCL은 여러 질문에 직접 답하지 않았다.

## 자동 콘텐츠 인식(ACR)

ACR은 TV가 지금 보는 콘텐츠를 식별해 맞춤 광고, 시청자 지표와 콘텐츠 추천에 쓰는 기능이다. 화면을 캡처하지 않는 구현도 있다. LG는 스피커나 마이크가 아니라 TV 내부 사운드보드의 콘텐츠 오디오로 만든 오디오 지문을 쓰며, 제3자 스트리밍 앱 안에서는 작동하지 않는다고 답했다.

- **수집 주체가 둘일 수 있다:** TV 제조사와 운영체제 제공자가 각각 수집할 수 있다. Google은 Google TV 운영체제 자체는 ACR을 쓰지 않지만 하드웨어 제조사가 별도 ACR 소프트웨어를 설치할 수 있다고 답했고, TCL은 지원 모델의 ACR을 운영체제나 제3자 소프트웨어 제공자가 제공하며 그 제공자의 개인정보 설정에서 끈다고 답했다. 끄는 메뉴가 제조사, 운영체제와 ACR 제공자로 나뉠 수 있다(해석).
- **기본값과 동의의 단위가 다르다:** Samsung은 ACR을 포함한 Viewing Information Services가 기본으로 꺼져 있다고, LG는 음성 인식, ACR과 관심사 기반 광고가 각각 별도 동의이고 기본으로 꺼져 있다고 답했다. Roku는 화면의 콘텐츠를 식별하는 Smart TV Experience가 미국에서 기본으로 꺼져 있다고 답했다. Google은 초기 설정에서 사용 및 진단 공유, 맞춤 추천과 광고, Web & App Activity가 사용자가 거부하지 않으면 켜진다고 답했다. Apple은 Apple TV 4K가 ACR을 쓰지 않는다고 답했다.
- **시청 밖의 정보:** 메뉴 조작과 버튼 입력 같은 사용 정보, IP로 판단한 대략적 위치도 함께 다뤄진다. LG는 ACR이 켜지면 주변 Wi-Fi의 MAC 주소와 신호 세기도 위치 추정에 쓸 수 있다고 답했다.

## 끈 뒤에도 남는 전송

- **전부 끌 수는 없다:** Amazon, Google, Roku, Samsung은 서비스와 보안에 필요한 데이터나 필수 원격 측정 때문에 모든 전송을 거부할 수는 없다고 답했다. Google은 기기 모델, OS 버전, 활성화 상태와 보안 업데이트를 그 예로 든다.
- **거부 뒤의 관측과 업체 설명을 나눠 읽는다:** 기사가 인용한 Northeastern University 연구에서는 수집을 거부한 뒤에도 Vizio의 데이터 전송이 계속됐고, Samsung과 Roku의 통신은 줄었지만 멈추지 않았다(기사를 거친 재인용, 연구 원문 미열람). Vizio는 17개 질문과 별도로 기자에게 그 데이터가 ACR이 아니라 서비스 운영 데이터라고 밝혔다. 통신이 계속된다는 관측만으로 시청 데이터라고 단정할 수 없고, 업체 설명만으로 시청 데이터가 아니라고 확인할 수도 없다(해석).
- **오프라인 버퍼:** 인터넷을 끊으면 서버 전송은 멈추지만, Amazon, Google과 TCL은 오류나 진단 기록을 기기에 두었다가 다시 연결되면 보낸다고 답했다. Roku는 일부 사용 데이터를 연결이 복구되거나 기기가 꺼질 때까지 잠시 보관할 수 있고, Samsung은 켠 기능과 기기 연식에 따라 다르다고 했다. LG는 나중에 보내려고 오프라인 중 정보를 저장하지 않는다고 답했다.
- **같은 네트워크의 다른 기기:** Google TV는 mDNS, SSDP, Matter와 Thread로 주변 Cast 기기와 스마트홈 기기를 찾고 탐색과 연결 로그를 보낸다고 답했다. LG는 호환 기기 확인에 필요하면 주변 기기 정보를 제3자 서비스 제공자에게 보낼 수 있다고 했고, Samsung은 연결 기기 목록을 얻으려고 홈 네트워크를 스캔하지 않는다고 했다.
- **삭제와 연결 끊기:** Samsung은 Viewing Information Services를 끄면 기존 ACR 데이터를 서버에서 지우고, 광고 ID를 재설정하면 이전 ACR 데이터를 그 기기와 연결할 수 없다고 답했다. LG는 동의를 철회하면 기존 데이터를 보관과 삭제 정책에 따라 지우거나 익명화한다고 했다.
- **암호화의 범위:** Google은 서버가 음성 명령과 추천 요청을 처리하려면 복호화해야 하므로 일반 요청과 원격 측정에는 종단 간 암호화를 적용하지 않는다고 답했다. LG는 음성의 텍스트 변환 결과가 암호화 없이 저장될 수 있다고 했다.

## 음성: 호출어 감지와 그 뒤의 저장

응답한 업체 대부분은 버튼이나 호출어로 음성 기능이 켜지고 호출어 감지는 기기 안에서 한다고 답했다. 갈리는 곳은 켜진 뒤의 저장이다. Google은 계정의 Voice & Audio Activity를 켰을 때만 음성과 변환 텍스트를 저장하며 이 설정은 기본으로 꺼져 있다고 했고, Samsung은 기기에는 저장하지 않지만 요청 처리와 개선을 위해 서버에 저장한다고 했다. Roku는 리모컨 음성 명령을 보관할 수 있고 계정의 개인정보 설정에서 거부할 수 있다고 했다. Amazon은 마이크가 있는 모든 Fire TV 스마트 TV에 마이크를 끄는 물리 버튼이나 스위치가 있다고 답했다.

## 설정을 바꿀 수 없는 사람

기기 설정은 계정 주인이 바꾼다. TV의 시청 기록에는 같은 집 사람의 시청이 섞이고, 몸에 지니는 녹음 기기는 주변 사람의 대화를 담는다(해석).

EFF는 2026-11-13 글에서 Meta와 Google의 스마트 안경, Apple Watch의 Audio Intelligence, Amazon Bee, 펜던트와 반지형 기기처럼 주변 대화를 기록하거나 요약하는 기기를 들어 다음을 주장한다(출처의 주장).

- 맞춤 개인정보 설정, 얼굴 흐림 처리와 사용자가 늘 통제한다는 설명은 사용자 본인만 보호하고, 기기를 쓰지 않는 사람을 위한 기술적 보호는 없다.
- 원음을 요약한 뒤 버린다고 해도 마이크로 원음을 받는 이상 사실상 상시 녹음 기기로 다뤄야 한다.
- 약관에 타인을 녹음하지 말라는 조항을 둬도 주변인이 동의할 실질적인 방법이 없다. 주변인에게 녹음 알림을 보내는 방식도 받은 사람이 무엇을 해야 할지 모른다는 한계가 있다.
- 데이터가 남으면 수사기관이 접근하려 할 수 있고, 제품마다 이를 막는 정도가 다르다.

## 스마트 안경: 겉모양으로 가려지지 않는 기기

스마트 안경은 주변인 프라이버시뿐 아니라 시험처럼 외부 도움을 막아야 하는 자리에서도 문제가 된다. 겉모양이 일반 안경에 가까워 눈으로 가려내기 어렵기 때문이다.

- **안에 든 부품과 착용자만 보는 화면:** iFixit의 2025-10-08 Meta Ray-Ban Display 분해 기준으로 오른쪽 다리에 Snapdragon AR1 칩, 32GB 플래시 저장공간과 2GB LPDDR4X RAM이, 왼쪽 다리에 배터리, 마이크와 스피커가 있다. 화면은 오른쪽 다리의 LCoS 프로젝터가 낸 빛을 렌즈 속 부분 반사 거울들(반사형 도파관)이 착용자의 눈 쪽으로 보내는 구조라 마주 앉은 사람이 내용을 보기 어렵다. 2026-09-23 Meta 발표의 Ray-Ban Meta 3세대는 1,200만 화소 카메라, 3K 영상 촬영과 마이크 6개를 갖췄다.
- **신호로 찾기:** 2026-02 공개된 Android 앱 Nearby Glasses는 BLE 광고 패킷의 제조사 식별자(Bluetooth SIG가 배정한 company ID)를 읽어 Meta(0x01AB, 0x058E), Luxottica(0x0D53), Snap(0x03C2) 기기가 정한 신호 세기(기본 -75dBm) 이상으로 가까우면 알린다. 기기 이름이나 UUID에 기대지 않으며, Help Net Security에 따르면 앱은 사용자 데이터를 수집하지 않고 원격 측정도 보내지 않는다. 다만 같은 회사의 VR 헤드셋 같은 다른 블루투스 제품에도 반응하고, 몸과 장애물에 신호가 약해지면 놓칠 수 있으며, 제조사 식별자를 읽는 방식이라 근처에 있다는 것만 알 뿐 촬영 중인지는 알 수 없다(해석).
- **제조사 쪽 장치:** Meta는 촬영 표시등이 물리적으로 훼손되거나 파괴된 것을 감지하면 카메라를 끄도록 안경을 업데이트한다고 밝혔다. 표시등을 가린 경우까지 포함한다는 서술은 보도의 표현이다. 2026-07-07 보도 기준 처음 적용할 대상은 2세대 제품이며, 출시 시점은 보도에 없다. 착용자가 촬영을 숨기는 것을 막는 장치이지 화면에 답을 띄우는 사용까지 막지는 않는다(해석).
- **규정으로 막기:** 2026-11-09 교육부 발표 기준 2027학년도 수능은 AI 스마트안경을 포함한 모든 전자기기의 반입을 금지한다. 가져왔으면 1교시 전 수거 시간에 내야 하고, 내지 않고 가지고 있다 적발되면 부정행위로 그 시험이 무효가 된다. AI 안경을 시험 중 착용하면 다음 해 수능 응시 자격까지 박탈된다. 수험생은 감독관의 스마트안경 확인에 협조해야 한다.

시험장 적용(운영 제안): 수능 규정처럼 1교시 전에 전자기기를 거둬 두면, 시험 중 착용 여부를 판단하는 대신 반입과 미제출이라는 확인하기 쉬운 사실로 다룰 수 있다. BLE 탐지는 후보를 좁히는 수단이고 눈으로 보는 확인(두꺼운 다리, 카메라 구멍과 표시등 자리)과 함께 쓴다. 전파를 막는 장치는 그 구역의 다른 통신까지 함께 끊으므로 안경만 겨냥한 대책이 되지 못한다. 시험 부정행위를 확인 비용과 신호의 신뢰로 보는 관점은 [[Signaling-Screening#시험 부정행위와 확인 비용|신호와 선별]]에 있다.

## 점검

- **쓰는 쪽(운영 제안):** 초기 설정에서 시청 정보(ACR), 맞춤 광고, 사용 및 진단과 음성 기록을 각각 확인하고, 제조사와 운영체제 메뉴가 나뉘면 양쪽을 본다. 광고 ID 재설정과 삭제 요청 경로를 확인한다. TV와 IoT 기기를 별도 네트워크에 두면 주변 기기 탐색의 범위를 줄일 수 있다.
- **만드는 쪽:** ETSI EN 303 645 V3.1.3의 5.11-1은 사용자가 기기의 사용자 데이터를 간단히 지울 수 있게 하도록 요구하고(shall), 5.11-2는 연관 서비스의 개인 데이터도 기기에서 간단히 지울 수 있게 하라고 권고한다(should). 선택 기능은 기능별 동의로 나누고 기본값을 끄며, 동의 철회 뒤의 삭제나 익명화와 오프라인 버퍼의 재전송 정책을 알린다(운영 제안).
- **녹음 기기를 쓰는 사람:** 주변에 사용 사실을 분명히 알리고, 동의가 있을 때와 적절한 상황에서만 쓴다(EFF의 권고).

## 출처

- [스마트 TV는 사용자를 어떻게 추적하나? 11개 업체에 던진 17가지 질문 — GeekNews](https://news.hada.io/topic?id=36994) — 2026-11-16 요약으로 업체별 답변 확인
- [스마트 TV 데이터 수집에 관한 11개 업체 질의(원문 제목 미확인) — The Verge](https://www.theverge.com/tech/1012372/tv-privacy-acr-questions) — 2026-11-11 게시, 2026-11-16 도입부만 대조(질문별 답변은 미대조)
- [Tech Companies Are Trying to Shift the Entire Concept of Privacy (Again) — EFF, Thorin Klosowski](https://www.eff.org/deeplinks/2026/11/tech-companies-are-trying-shift-entire-concept-privacy-again) — 2026-11-13 게시, 비사용자 보호, 동의와 알림의 한계 확인
- [There's Groundbreaking Waveguide Tech Inside Meta's $800 AR Glasses But Don't Count on Fixing Them — iFixit, Elizabeth Chamberlain](https://www.ifixit.com/News/113543) — 2025-10-08 게시, 칩, 메모리, 배터리 위치와 반사형 도파관 확인
- [Introducing Ray-Ban Meta Audio and More AI Glasses Styles — Meta Newsroom](https://about.fb.com/news/2026/09/introducing-ray-ban-meta-audio-glasses-new-styles-plus-muse/) — 2026-09-23 게시, 3세대 카메라, 영상과 마이크 수 확인
- [Android app uses Bluetooth signals to detect nearby smart glasses — Help Net Security, Anamarija Pogorelec](https://www.helpnetsecurity.com/2026/02/27/nearby-glasses-android-app-detect-smart-glasses/) — 2026-02-27 게시, 탐지 방식, company ID, 오탐과 데이터 처리 확인
- [Meta will disable the camera on AI smart glasses if you tamper or cover the indicator light — Digital Trends, Nadeem Sarwar](https://www.digitaltrends.com/wearables/meta-will-disable-the-camera-on-ai-smart-glasses-if-you-tamper-or-cover-the-indicator-light) — 2026-07-07 게시, Meta 발언 인용과 적용 대상 확인
- [수능 당일 스마트안경 착용하면 내년까지 시험자격 박탈 — 대한민국 정책브리핑, 교육부](https://www.korea.kr/news/policyNewsView.do?newsId=148975290) — 2026-11-09 게시, 반입 금지, 제출 시점과 제재 대조
- [IT기술사가 말하는 AI 안경 부정행위 막는 가장 현실적인 방법 — YouTube, 기술노트with 알렉](https://www.youtube.com/watch?v=-76WwXXssNE) — 2026-11-17 업로드, 스마트 안경 절의 계기. 사실은 위 출처로 대조했고 화면 빛 누출 비율처럼 대조하지 못한 수치는 넣지 않았다
- [ETSI, EN 303 645 V3.1.3](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf) — 2026-11-16 5.11-1, 5.11-2 대조

## 관련 문서

- [[IoT-Device-and-Firmware-Security|IoT 기기 인증과 펌웨어 보안]] — 클라우드 의존 기기의 신뢰 부트스트랩과 로컬 동작
- [[Personal-Knowledge-Graph-Privacy|기기 안 개인 지식 그래프와 추론 데이터의 프라이버시]]
- [[Privacy-Operations-for-Small-Business|대표의 개인정보 운영]] — 동의, 처리방침과 삭제 요청
- [[GDPR-Scope-and-Data-Subject-Rights|GDPR 적용 범위와 정보주체 권리]]
- [[보안(Security)|보안 인덱스]]
