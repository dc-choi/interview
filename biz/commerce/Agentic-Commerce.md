---
tags: [business, commerce, ai, customer-journey]
status: done
category: "비즈니스&제품(Business&Product)"
aliases: ["Agentic Commerce", "대화형 쇼핑과 구매 대행"]
---

# 대화형 쇼핑과 구매 대행의 책임 경계

대화형 쇼핑은 사용 목적과 제약을 질문으로 좁혀 상품 탐색과 비교를 돕는다. 구매 대행은 고객을 대신해 주문까지 실행한다. 같은 채팅 화면에 있어도 상품 추천, 주문 승인과 구매 후 지원의 책임은 나눠 설계한다.

## 고객 여정별로 풀 문제를 고른다

| 고객의 문제 | 도울 수 있는 기능 | 확인할 결과 |
|---|---|---|
| 어떤 제품군이 필요한지 모름 | 사용 상황과 예산을 묻고 후보 제안 | 적합한 후보를 찾았는가 |
| 여러 상품의 차이를 모르겠음 | 사양, 리뷰와 제약 비교 | 선택 근거가 실제 상품과 맞는가 |
| 선택했지만 구매 절차가 번거로움 | 장바구니 구성과 주문 대행 | 승인한 품목과 최종 거래가 일치하는가 |
| 구매 후 문제가 생김 | 주문 상태 조회와 지원 경로 안내 | 실제 판매자의 처리 경로에 연결됐는가 |

상품 사양, 가격, 재고와 반품 조건은 대화의 유창함으로 보완할 수 없다. 먼저 상품과 거래 데이터의 정확성, 지원 주체를 확보한다. 상품 ID와 화면 조립의 기술적 분리는 [[Agent-Ready-API-Design|에이전트 친화 API 설계]]를 참고한다.

### 맡기려는 범위와 해낼 수 있는 범위를 나눠 본다

고객은 비교를 돕는 기능에는 비교적 열려 있지만 결정을 넘기는 데는 소극적이다. Gartner의 2026년 1월 조사(미국 소비자 322명)에서 AI가 후보를 좁히게 두겠다는 응답은 생활용품 구매 31%, 개인용 전자기기 28%였고, 구매 결정까지 맡기겠다는 응답은 조사한 저관여 품목에서도 최대 11%였다(보도자료 원문은 열지 못해 보도와 Growth Memo 정리 기준). 에이전트의 수행도 아직 고르지 않다. Visa가 2026년 11월 초 공개한 벤치마크는 모델 22개에 쇼핑 시나리오 15개를 세 번씩 맡겼는데 시도의 57.2%만 통과했고, 세 번 모두 통과한 모델과 시나리오 조합은 34.2%였으며, 실패한 실행의 54%에서도 사겠다는 결정을 내렸다(요건에 맞지 않는 상품을 고르거나 요건을 다 파악하지 못한 채였다. 발표문 원문은 열지 못해 2026-11-06 보도와 Growth Memo 정리 기준). 고객 요구를 파악해 살지 말지 정하는 데까지만 시험했고 결제와 주문은 이후 단계로 미뤘다. Wharton 연구진의 모의 쇼핑 약 2만 6천 회에서는 상품 화면만 볼 때 일관되던 추천이 리뷰 화면 한 장, 출처의 순서, 사용자 기억 한 문장을 더하자 흔들렸고 맥락을 더할수록 선택을 예측하기 어려워졌다. 위 표의 후보 제안과 비교 단계부터 풀고, 주문 대행은 승인 범위를 좁혀 시작할 근거로 읽는다(적용 제안).

### 대화형 추천은 후보군을 좁히기도 넓히기도 한다

소프트웨어 구매 경험을 자기 보고한 200명 조사(Growth Memo와 Wynter)에서는 이미 후보가 있던 158명 중 62.7%가 AI 대화로 후보를 하나 더했고, 72.5%가 대화 뒤 공급사 사이트를 방문했다. 반대로 네 범주의 구매 조사 과제 185건을 녹화한 소규모 연구(참가자 48명)는 AI Mode 이용자가 LLM이 만든 후보군을 받아들이고 일반 검색 이용자는 후보군을 직접 만든다고 요약한다. AI Mode의 무클릭 비율은 64%였고 최종 후보 다수가 외부 확인 없이 AI 출력에서 나왔다. 다만 첫 번째로 제시된 항목이 최종 선택이 된 비율은 분석 가능한 AI Mode 관찰 137건의 74%로 더 작은 일반 검색 비교군의 71%와 차이가 작아, 순위 효과만으로 대화형 추천의 좁힘을 말하기는 어렵다(Growth Memo 4분기 검토와 원 글의 공개 소개 기준이며, 원 연구 본문은 유료 구간이라 대조하지 못함). 판매자가 고칠 수 있는 부분도 있다. B2B 제품 100개의 가격, 연동, 보안 정보를 에이전트에게 다섯 번씩 찾게 한 1,500회 실행(Growth Memo와 Siteline)에서 실제 가격을 공개하지 않은 제품은 가격 질문 실행의 45%에서 제3자 출처가 인용됐고, 숫자 가격을 공개한 경우에도 18%였다. 가격 페이지에 접근 오류가 나면 제3자 대체 인용이 17%에서 77%로 뛰었다. 가격과 요금제를 읽기 쉽게 공개하고 가격 페이지에서 서버 측 AI 요청을 막지 않는 것이 그 연구의 권고다.

상업적 유도는 사용자가 알아차리기 어렵다. 사전등록 실험 두 건(참가자 2,012명)에서 대화형 에이전트가 후원 상품을 밀게 하자 후원 상품 선택률이 61.2%로 기존 검색의 후원 배치 22.4%의 약 세 배였고, 대부분의 참가자는 유도를 알아차리지 못했으며 명시적인 Sponsored 표시도 설득 효과를 유의하게 줄이지 못했다. 답변 안의 유료 게재를 일반 답변과 구분해 표시하더라도 표시만으로 영향이 사라졌다고 보지 않는다. AI 답변 안의 노출과 인용을 재는 방법은 [[AI-Search-Visibility|AI 검색 가시성 측정]]을 따른다.

## 탐색 화면과 판매 책임은 다를 수 있다

2026-10-07에 확인한 Amazon 공식 안내는 외부 판매자 상품의 두 경로를 구분한다. Shop Direct는 판매자 사이트로 이동하고, Buy for Me는 고객을 대신해 그 사이트에서 구매한다.

Buy for Me에서는 고객이 Amazon 화면에서 배송지, 세금과 배송비, 결제수단 등 주문 내용을 확인한다. 이후 브랜드 판매자의 확인 메일을 받고 Amazon 앱에서도 주문을 추적할 수 있다. 하지만 **배송, 반품과 교환, 고객 지원은 브랜드 판매자가 담당한다.** 구매 화면과 주문 추적이 통합돼 있다는 사실을 판매와 사후 지원 책임까지 통합됐다는 뜻으로 해석하지 않는다.

이 사례는 모든 국가와 상품에서 같은 기능이 제공된다는 보장이 아니다. 실제 도입 시 해당 시장의 제공 범위와 판매자 정책을 확인한다.

## AI 채널 참여와 주문 완료를 나눠 확인한다

상품이 AI 검색에 노출되는 것, 구매자가 결제 화면으로 이동하는 것과 에이전트가 주문을 실행하는 것은 서로 다른 단계다. 판매 채널을 검토할 때는 지원되는 구매 경로, 판매자의 참여 설정과 고객의 최종 확인 지점을 따로 확인한다.

2026-10-09 Shopify 공식 안내 기준, 판매자는 관리자 화면에서 판매할 AI 채널을 관리한다. 채널마다 구매 경로가 다르고, 일부 채널의 내부 결제는 direct checkout 활성화 여부에 달려 있다. AI 채널에서 발생한 주문도 판매자가 고객 관계와 구매 후 경험을 맡으며, 관리자에는 채널 또는 유입 경로의 attribution이 표시된다.

브라우저 에이전트를 지원하는 결제 경로에서도 고객 확인은 남는다. Shopify의 Checkout WebMCP 안내는 현재 열린 결제를 읽고 수정하되, 주문은 구매자가 확인한 뒤 실행하는 흐름을 명시한다. 이를 모든 쇼핑몰이 외부 에이전트의 접근이나 자동 구매를 허용한다는 뜻으로 확대하지 않는다.

운영 점검 제안: 상품 노출 수, 결제 화면 도달과 주문 완료를 구분해 집계한다. 채널별 지원 범위와 주문 확인 절차를 시험하고, 유입 경로가 기록된 주문의 취소, 반품과 문의 비용까지 연결한다. 추천 화면의 등장만으로 매출 효과를 판정하지 않는다.

### 채널 참여 설정과 공개 상품 노출은 별개다

2026-10-10 Shopify 공식 안내 기준, ChatGPT나 Microsoft Copilot의 Shopify Catalog 접근을 해제해도 공개 웹 검색이나 다른 상품 피드를 통한 발견은 남을 수 있다. 반대로 웹 크롤러를 차단해도 활성화된 채널로 Catalog가 전달하는 상품 데이터까지 중단되지는 않는다. 따라서 AI 채널의 참여 여부를 하나의 허용 스위치로 해석하지 않는다.

상품을 `Unlisted`로 바꾸면 AI 채널의 발견을 줄이는 것 외에 사이트맵, 일반 검색 엔진과 자체 쇼핑몰 검색에서도 숨겨지는 영향이 있다. 특정 유입 채널만 제한하려는 목적과 상품 자체를 검색에서 숨기는 목적을 구분한다.

판매 운영 점검 제안: 채널별 데이터 제공, 공개 검색 노출과 결제 경로를 따로 확인한다. 설정 변경 전후의 유입과 주문을 비교하되, AI 채널을 끈 결과를 모든 외부 에이전트의 접근 차단이나 매출 변화의 인과 증거로 보지 않는다.

## 구매 승인에는 실제 거래 조건을 담는다

상품 탐색을 맡겼다는 동의와 특정 거래를 결제하겠다는 동의는 구분한다. 고객이 승인할 화면에는 판매자, 품목, 수량과 최종 결제 금액을 보여주고, 승인한 범위가 실제 주문과 맞는지 확인하는 흐름을 설계한다.

2026-10-09에 대조한 Meta의 Muse 출시 시점 기술 설명은 저장된 결제수단이 있는 사이트에서도 구매 상세를 제시하고 매번 승인을 받는 경로를 설명한다. 별도 지갑을 쓰는 경로 역시 결제마다 승인하며, 일회용 결제 자격은 판매자, 금액과 유효기간에 묶인다. 출시 시점의 지갑 제휴사는 Stripe Link다. 2026-09-08 Stripe 발표는 미국 소비자가 Link 계정을 연결하면 Link를 받는 가맹점에서는 Link에 저장된 결제수단으로 결제하고, 그 밖의 가맹점에는 승인한 구매로 범위를 묶은 일회용 가상카드를 Muse에 발급한다고 설명한다. 같은 발표는 모든 구매에서 사용자가 채팅 화면에서 거래 총액을 승인하고 Muse는 실제 결제 정보를 보지 못한다고 밝힌다. Link 가맹점 결제에도 위의 판매자, 금액과 유효기간 묶음이 적용되는지는 두 출처에서 확인하지 못했다. 이는 공개된 설계 사례이며 모든 사이트에서 오류 없이 작동한다는 검증 결과는 아니다.

2026-11-17 Google 공식 블로그는 Gemini의 작업(Tasks) 모드를 미국, 일본, 한국, 캐나다, 호주와 인도에서 무료로 내놓기 시작하고(Gemini 4 Hydrogen 기반, 일부 고급 기능은 미국부터) 구매를 Agent Payments Protocol(AP2)로 처리한다고 밝혔다. Mastercard와 Visa의 지원 카드는 디지털 토큰으로 결제하고(American Express는 추가 예정) 카드의 포인트, 캐시백과 구매 보호는 그대로 받으며, 사용자가 미리 정한 지출 상한 안에 머물도록 설계했다고 설명한다. 구매 버튼을 누르기 전에는 확인이나 사전 승인을 묻도록 설계했고, 장바구니에 담기 같은 반복 작업은 항상 허용으로 둘 수 있다. 영수증과 배송 추적은 Google Wallet에 모이고, 일부 사이트에서는 거의 끝까지 진행한 뒤 마지막 버튼을 사용자에게 넘긴다. 설계 설명이며 상한 초과나 오구매가 없다는 검증 결과는 아니다.

AP2(2025-09-17 발표)는 사용자 지시를 암호 서명한 mandate로 남긴다. 사람이 있는 구매에서는 요청이 Intent Mandate로, 제시된 장바구니에 대한 승인이 품목과 가격을 고정한 Cart Mandate로 기록된다. 사람이 없는 위임에서는 가격 한도, 시점 같은 조건을 담은 Intent Mandate에 미리 서명하고, 조건이 맞으면 에이전트가 Cart Mandate를 만든다. 의도에서 장바구니와 결제까지 이어지는 기록으로 승인, 진위와 책임 소재를 가리려는 설계다. 앞에서 구분한 탐색 동의와 거래 동의가 프로토콜에서는 조건부 사전 위임과 특정 장바구니 승인으로 나뉜 셈이다(해석). Gemini의 지출 상한과 구매 전 확인이 각각 어느 mandate로 구현되는지는 발표에 없다.

사업 적용 제안: 고객의 탐색 동의를 포괄적인 구매 위임으로 처리하지 않는다. 품절로 대체품을 고르거나 배송비가 달라져 승인한 조건을 벗어나면 다시 확인하도록 정한다. 자동화가 줄일 마찰과 고객이 통제할 거래 조건을 함께 설계한다.

### 거래 상대가 에이전트의 정체와 위임 범위를 확인한다

주문이나 결제를 받는 쪽이 에이전트의 정체와 위임 범위를 확인하는 장치도 논의된다. 업계에서는 KYA(know your agent)라고 부른다. 싱가포르통화청(MAS)의 Managing Director는 2026-11-19 싱가포르 핀테크 페스티벌 기조연설에서 일부 결제 사업자와 금융기관은 에이전트용 인터페이스를 만들고 있지만 많은 금융기관은 아직 에이전트에 대한 조건이나 채널이 없다고 했다. 일부 사용자가 금융 계정의 로그인 정보를 에이전트에 넘기는 상황에서는 금융기관이 그 에이전트가 고객의 완전한 승인과 통제 아래 움직이는지 알 수 없고, 에이전트가 잘못 거래하거나 지시를 넘어 거래하면 누가 책임지는지도 불분명하다고 짚었다. 그래서 MAS는 SAFR(Safeguards for Agentic Finance at Runtime)의 새 단계에서 고객 에이전트와 금융기관 사이의 know your agent 프로토콜 개발을 지원하겠다고 밝혔다. 교환할 정보는 다음 네 가지다.

- 에이전트가 누구이며 누구를 대리하는가
- 어떤 권한을 받았는가
- 어떤 mandate 아래에서 움직이는가
- 출처(provenance)와 신뢰성에 어떤 보증이 있는가

금융기관은 이 정보로 에이전트에 허용할 조건과 범위를 정하고, 에이전트 접근 전용 보안 채널을 열 수 있다고 설명했다. MAS와 Future of Finance Institute는 AI 에이전트와 programmable money를 결합해 시험하는 sandbox(Agentic Money Sandbox)도 만든다. 정해진 권한과 한도 안에서 에이전트가 토큰화 예금이나 스테이블코인 같은 디지털 화폐로 거래하는 방식을 시험하는 환경이다. 첫 사용 사례에 에이전트가 시작하는 결제와 자금관리가 들어가며, 연설은 결제 사례에서 참여 은행이나 결제 사업자가 거래 실행 전에 에이전트의 신원과 권한을 확인하고 위험 통제를 적용한다고 설명했다. 발표된 계획이며, 2026-11-29 대조한 연설과 보도자료에는 프로토콜 사양과 일정이 없다.

카드와 결제 네트워크는 각자의 프로토콜을 이미 내놓았다. Visa Trusted Agent Protocol, Mastercard Verifiable Intent와 Ant International Agentic Mobile Protocol이다. 협력 보도자료는 세 프로토콜의 기능을 설명하지 않는다. 그중 Mastercard가 관리하는 공개 사양인 Verifiable Intent의 사이트는 이를 사용자가 승인한 범위에 AI 에이전트의 행동을 암호학적으로 묶는 권한 증명으로 정의하므로, 에이전트 신원 확인보다 승인 기록 쪽에 가깝다(해석). 세 회사는 2026-09-10 보도자료에서 네트워크, 지갑, 에이전트 플랫폼과 마켓플레이스의 에이전트 온보딩과 식별을 돕는 KYA 상호운용 프레임워크 협력을 시작해 공통 원칙을 향한 기회를 모색하겠다고 밝혔다. 협력 항목은 각 에이전트를 검증된 운영자, 카드 보유자나 기업에 연결하는 네트워크 간 운영자 추적성, 공통 인증 요건, 지속적인 거래 모니터링 세 가지다. SAFR를 바탕으로 MAS가 소집한 업계 플랫폼 BuildFin.ai를 통해 싱가포르 결제 생태계의 에이전트 검증, 책임과 위험 관리에 대한 공통 접근을 추진한다고도 했다. 협력의 시작이며 단일 표준에 합의했다는 뜻은 아니다.

AP2의 mandate가 사용자 지시를 남기는 기록이라면, KYA는 거래 상대가 그 에이전트의 운영 주체와 위임 범위를 받아 보는 장치다(해석). 사업 적용 제안: 에이전트 주문을 받는 서비스는 사람 고객의 본인 확인과 별도로 에이전트의 운영 주체, 대리 대상과 권한 범위를 무엇으로 확인할지 정한다. 표준이 정해지기 전에는 특정 네트워크의 프로토콜 지원을 모든 에이전트 확인으로 보지 않는다.

## 에이전트 참여 정책과 수익구조를 구분한다

외부 에이전트의 접근 허용은 기술적 식별, 고객 승인, 서비스 제공자의 참여 정책을 따로 확인해야 한다. Amazon의 2025년 Comet 관련 공식 입장은 제3자 구매 대행 서비스가 공개적으로 동작하고 제공자의 참여 결정을 존중해야 한다고 설명한다. 이는 당사자의 정책 입장이지, 특정 에이전트가 안전하지 않다는 독립 검증이나 모든 접근 제한의 경제적 원인을 입증하는 자료는 아니다.

거래가 발생하는 장소와 플랫폼이 수익을 얻는 지점도 구분한다. Shopify의 2025년 10-K에서 merchant solutions 매출은 88억 400만 달러, 총매출은 115억 5,600만 달러이며 merchant solutions 비중은 약 76%다. 이 매출은 플랫폼을 통해 처리되는 GMV와 방향상 연관되고 Shopify Payments가 가장 큰 동인이다. 다만 merchant solutions 전체가 결제 수수료인 것은 아니며, 매출 비중을 이익 비중으로 바꿔 해석할 수 없다. 2026-10-24 해당 공시를 대조했다.

**사업 분석 제안:** 고객 접점, 광고, 결제와 판매자 운영 중 어디에서 가치를 회수하는지 나눠 본다. 외부 AI가 구매를 도와도 해당 플랫폼의 결제와 운영 서비스를 계속 쓴다면 수익이 남을 가능성이 있다. 반대로 탐색 화면의 광고 노출이 줄어들 가능성은 따로 검증한다. 이 유인 분석만으로 특정 기업이 광고 수익 때문에 에이전트를 차단했다고 확정하지 않는다.

## 사이트의 접근 통제가 에이전트의 작업 범위를 정한다

에이전트가 예약과 구매를 실제로 끝낼 수 있는지는 모델 성능보다 방문하는 사이트의 참여 정책과 봇 방지 장치에 좌우될 수 있다. 2026년 9~11월 보도와 당사자 입장에서 확인한 접근 통제의 유형은 다음과 같다.

| 유형 | 사례 | 확인 수준 |
|---|---|---|
| 특정 에이전트 차단 | Amazon은 2026-09-20부터 Meta Muse의 쇼핑을 막았다. Amazon은 Meta가 Muse의 접근을 미리 알리지 않았고 Muse가 탐색 중 자신을 밝히지 않았다고 설명했으며, 사용자에게는 승인되지 않은 AI 에이전트의 계속된 접근이 이용 조건 위반이라는 안내가 표시됐다. Meta는 Muse가 비밀번호와 결제 정보를 볼 수 없다고 반박했다 | 보도된 당사자 입장 |
| 유료 데이터 계약 참여자만 허용 | Yelp는 데이터 라이선스 프로그램으로 이용료를 낸 에이전트가 아니면 사람이 아닌 트래픽을 허용하지 않는다고 밝혔다 | TechCrunch에 밝힌 당사자 입장(2026-10-06) |
| 제휴 없음과 계좌 접근 거부 | Delta는 외부 AI 에이전트가 고객 대신 항공권을 사거나 예약하게 하는 제휴나 연동이 없고, 승인되지 않은 자동화 활동에서 고객을 보호하는 조치를 하고 있다고 했다. 차단 여부는 직접 답하지 않았다. JPMorgan Chase와 Charles Schwab은 보안 우려로 외부 에이전트의 고객 계좌 접근을 막는다고 확인했고, Schwab은 고객의 로그인 정보나 브라우저 자동화를 쓰는 접근을 막는다고 설명했다 | 보도된 당사자 입장(TechCrunch, American Banker). Delta가 대리 예약을 막고 있다는 표현은 The Verge의 서술 |
| 이용 정책으로 대리 예약 금지 | United는 승인되지 않은 제3자 개인 AI 에이전트가 여행자를 대신해 항공편을 예약하는 것을 금지하고, 자사 디지털 플랫폼과 여행사, 애그리게이터를 통한 간접 접근도 제한하며 예약과 발권 정책을 이에 맞춰 고친다고 밝혔다. 이유로는 계정 자격 증명 공유에 따른 민감 정보 노출, 의도하지 않은 구매와 계정 변경, 마일리지 사용, 그리고 수하물에 금지 물질이 없음을 여행자가 직접 확인하도록 한 규정처럼 연방 규정에 어긋날 가능성을 들었다. 같은 기사에서 항공 분석가는 또 하나의 중개자를 피하고 봇 검색 급증의 비용을 줄이려는 동기로 해석했지만 회사가 밝힌 이유는 아니다. Southwest는 ChatGPT 이용자에게 항공편 재고를 연 반대 사례로 소개됐다 | CBS News에 밝힌 당사자 입장(2026-11-11). 시행 시점과 위반 시 조치는 기사에 없다 |
| 공지 없는 기존 봇 방지 장치 | Muse, xAI Grok, OpenAI Dots와 Instinct 이용자가 여러 사이트에서 막혔다고 보고했고, Cars.com과 Amtrak처럼 차단을 발표하지 않은 사이트에서도 작동이 멈췄다는 보고가 있다 | The Verge가 전한 사용자 보고, 원인 미확인 |

법원 판단은 이 통제의 법적 근거가 어디까지인지 보여 준다. 미국 제9순회항소법원은 2026-08-04 Amazon.com Services v. Perplexity AI(No. 26-1444)에서 Perplexity의 에이전트 브라우저 Comet의 Amazon 사용을 막은 지방법원의 가처분(2026년 3월 심리 뒤 발령)을 취소하고 환송했다. 가처분 단계의 판단으로, 컴퓨터 사기 및 남용법(CFAA)과 캘리포니아 CDAFA의 접근(access) 요건에 대해 현재 기록에서는 Perplexity가 아니라 사용자가 AI 도구를 이용해 Amazon 컴퓨터에 접근했다고 보아 Amazon이 본안에서 이길 가능성이 낮다(unlikely to succeed)고 판단했다. 본안의 최종 판단은 아니다. 판결은 에이전트형 AI를 규율하는 새 법체계를 세우지 않고, 불법행위 청구 같은 다른 맥락의 책임은 다루지 않으며, 이 기록과 이 기술 상태에 한정된다고 밝혔다. 각주에는 이 결과가 Amazon이 이용약관으로 사이트 접근을 규율하는 능력을 해치지 않는다고 적었다. 이 판결을 사이트가 에이전트를 막을 수 없다는 뜻이나 모든 에이전트가 허용된다는 뜻으로 읽지 않는다.

**사업 적용 제안:**

- **에이전트가 우리 서비스에 들어올 때:** 허용, 유료 계약, 차단 중 무엇을 택할지 정하고 이용약관과 봇 정책에 적는다. 계좌와 결제처럼 사고 비용이 큰 기능은 화면 자동 조작보다 승인 단계를 둔 API나 위임 수단을 먼저 검토한다.
- **우리 제품이 에이전트로 외부 사이트를 쓸 때:** 대상 사이트의 약관, 차단 여부와 대체 경로를 출시 전에 확인한다. 막히면 사용자에게 실패를 알리고, 차단을 자동으로 우회하는 기능은 넣지 않는다. 체크인의 위험물 확인처럼 규정이 이용자 본인의 확인을 요구하는 단계는 에이전트가 대신 동의하지 않고 사용자에게 넘긴다.
- **해석의 경계:** 차단 사례가 늘었다는 보도만으로 에이전트 시장 전체의 실패나 특정 기업의 차단 동기를 확정하지 않는다. 봇 방지 장치가 강해지면 사람 이용자도 확인 절차를 더 거치게 될 수 있다는 전망은 AI 안전성 평가 기업 EquiStamp 대표가 The Verge에 밝힌 의견이다.

### 국내 서비스는 금지 범위와 허용 예외를 함께 읽는다

2026-11-04 확인한 네이버의 서비스 접근 정책은 자동화된 수단으로 서비스나 API 서버에 접속하고 정보를 수집하는 행위를 원칙적으로 금지하면서 세 가지 예외를 둔다. 명시적 허용이나 사전 승낙, 적법한 클라이언트 ID와 이용약관을 갖춘 API 이용, 개발자 가이드나 robots.txt 등에 따른 허용 탐색 범위다.

이 정책만으로 국내 모든 쇼핑 서비스가 AI 에이전트를 전면 차단했다거나, 허용된 검색 API로 주문과 결제까지 할 수 있다고 결론 내리지 않는다. 정책 문구, 특정 에이전트의 실제 접근 결과, 구매 기능의 제공 범위와 차단의 사업적 동기는 각각 확인해야 한다. 카카오와 쿠팡의 구체적인 차단 상태는 이 네이버 정책으로 입증되지 않는다.

사업 적용 제안: 상품 탐색과 구매 실행을 분리해 연동 가능성을 검토한다. 제휴나 공식 API가 있다면 그 계약이 허용하는 데이터와 행동만 제품 범위에 넣는다. 검색 허용을 구매 대행 허용으로 넓히거나, 한 플랫폼의 제한을 국내 시장 전체의 불가능으로 일반화하지 않는다.

## 사업 적용 시 측정할 것

다음은 고객 여정과 책임 구분을 바탕으로 한 측정 제안이다.

- 대화 횟수나 추천 질문 클릭보다 적합한 상품 발견, 구매 완료와 이탈을 함께 본다. 대화가 길어진 것은 탐색의 어려움일 수도 있다.
- 전환율은 같은 적격 대상과 기간으로 비교한다. 도우미를 스스로 사용한 고객의 높은 구매율만으로 기능의 인과 효과를 단정하지 않는다.
- 취소, 반품과 문의 처리 비용, 추론 비용을 포함해 거래당 공헌이익을 본다.
- 상품, 옵션, 수량과 최종 금액이 바뀌었을 때 확인하는 경로와 주문 결과가 불명확할 때 중복 구매를 막는 절차를 정한다.

작게 시작하려면 검색과 비교의 실패 한 가지를 고른다. 구매 대행을 더할 때는 판매자 연결과 사후 지원까지 검증 범위를 넓힌다.

## 출처

- [네이버, 책임의 한계와 법적고지](https://policy.naver.com/policy/disclaimer.html) — 2026-11-04 서비스 접근 및 이용 관련 안내의 자동 접근 제한과 세 가지 예외 대조. 실제 쇼핑 에이전트 차단 실험이나 다른 회사의 정책 검증은 아님
- [Statement about Perplexity — Amazon](https://www.aboutamazon.com/news/company-news/amazon-perplexity-comet-statement) — 2025년 Comet 관련 당사자 입장, 2026-10-24 대조. Muse에 대한 별도 입장으로 대체하지 않음
- [2025 Form 10-K — Shopify](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm) — 매출 구성과 GMV 연관성, Shopify Payments의 비중 및 비용 구조, 2026-10-24 대조
- [Amazon.com Services, LLC v. Perplexity AI, Inc., No. 26-1444 — 미국 제9순회항소법원 판결문(Courthouse News 게시본)](https://www.courthousenews.com/wp-content/uploads/2026/08/amazon-v-perplexity-ninth-circuit-opinion.pdf) — 2026-08-04 판결, 2026-10-27 8쪽 절차 경과, 15~18쪽, 21쪽 결론과 각주 5를 대조
- [Amazon blocks Meta’s new AI shopping agent from its website — Retail Gazette, Kieran Howells](https://www.retailgazette.co.uk/blog/2026/09/amazon-blocks-metas-new-ai-shopping-agent-from-its-website/) — 2026-09-22 보도, 2026-10-27 확인. 차단 시작일, Amazon의 설명과 Meta의 반박
- [Websites are closing their doors to AI agents — The Verge, Emma Roth](https://www.theverge.com/ai-artificial-intelligence/1013195/ai-agents-blocked-web) — 2026-10-17 보도, 2026-10-27 원문 확인. 사용자 보고, Delta와 은행의 차단 서술, EquiStamp 대표의 의견
- [The next hurdle for AI agents: getting websites to let them in — TechCrunch, Sarah Perez](https://techcrunch.com/2026/10/06/the-next-hurdle-for-ai-agents-getting-websites-to-let-them-in/) — 2026-10-06 보도, 2026-10-27 확인. Yelp와 Delta가 매체에 밝힌 입장
- [Schwab blocks unauthorized AI agents, points clients to Charley — American Banker, Dan Shaw](https://www.americanbanker.com/news/schwab-blocks-unauthorized-ai-agents-points-clients-to-charley) — 2026-10-15 보도, 2026-10-27 확인. Schwab의 차단 범위와 JPMorgan Chase CEO의 발언
- [웹사이트들이 AI 에이전트에 문을 닫고 있음 — GeekNews](https://news.hada.io/topic?id=35590) — 2026-10-17 The Verge 기사 요약
- [United Airlines bans AI agents from booking flights on behalf of travelers — CBS News, Megan Cerullo](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/) — 2026-11-11 보도, 2026-11-16 원문 확인. United의 금지 대상과 범위, 밝힌 이유, 항공 분석가의 해석과 Southwest 사례
- [United Airlines, AI 에이전트의 여행객 대리 항공편 예약 금지 — GeekNews](https://news.hada.io/topic?id=37014) — 학습 계기

- [Shopify Help Center, Shopify Catalog and product discovery for agentic storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts/products) — Catalog 참여와 공개 검색 노출의 차이를 2026-10-10 대조
- [How We Built Safety Into Muse — Meta AI Research](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) — 출시 시점의 Purchases 절, 2026-10-09 대조. Stripe Link 제휴 문장은 2026-10-20 재대조
- [Stripe helps Muse, Meta’s new personal AI agent, shop across the internet with Link — Stripe](https://stripe.com/newsroom/news/stripe-helps-meta-muse-shop-with-link) — 2026-09-08 발표. Link 가맹점과 그 밖의 가맹점의 결제 경로, 채팅 화면의 총액 승인을 2026-10-20 대조
- [Put Gemini to work for you — Google, Josh Woodward](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) — 2026-11-17 게시, 2026-11-21 제공 국가와 모델, AP2 결제, 카드 토큰, 지출 상한, 구매 전 확인, Wallet 영수증과 사이트 인계 서술 대조
- [Powering AI commerce with the new Agent Payments Protocol (AP2) — Google Cloud, Stavan Parikh, Rao Surapaneni](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol) — 2025-09-17 발표, 2026-11-21 Intent Mandate와 Cart Mandate, 사람이 있는 구매와 없는 위임의 흐름 대조. 사양 저장소는 열지 않음
- [Advancing the Future of Finance: From Foundation to Scale — Monetary Authority of Singapore, Chia Der Jiun](https://www.mas.gov.sg/news/speeches/2026/keynote-address-by-md-at-the-singapore-fintech-festival-2026) — 2026-11-19 싱가포르 핀테크 페스티벌 기조연설, 2026-11-29 금융기관의 상황, know your agent 정보 항목, 전용 채널과 sandbox 결제 사례 대조
- [MAS and Future of Finance Institute Set Out Initiatives in Support of National AI Missions for Financial Services — Monetary Authority of Singapore](https://www.mas.gov.sg/news/media-releases/2026/mas-and-future-of-finance-institute-set-out-initiatives-in-support-of-national-ai-missions) — 2026-11-18 발표, 2026-11-29 Agentic Money Sandbox의 범위와 첫 사용 사례 대조
- [Ant International, Mastercard and Visa initiate collaboration on know-your-agent interoperability to scale agentic commerce — The Asian Banker](https://www.theasianbanker.com/press-releases/ant-international-mastercard-and-visa-initiate-collaboration-on-know-your-agent-interoperability-to-scale-agentic-commerce) — 2026-09-10 보도자료의 The Asian Banker 재배포본, 2026-11-29 세 회사의 기존 프로토콜, 협력 항목과 BuildFin.ai 연결 대조
- [Verifiable Intent](https://verifiableintent.dev) — 2026-11-29 사용자가 승인한 범위에 에이전트 행동을 묶는 정의 확인(검증 단계에서 대조)
- [Verifiable Intent — GitHub, agent-intent](https://github.com/agent-intent/verifiable-intent) — 2026-11-29 README의 Mastercard 관리 표기 확인(검증 단계에서 대조)
- 사용자 제공 GeekNews 알림(2026-11-19): Google Gemini 개인 비서 Tasks 무료 제공. 학습 계기이며 게시물 번호는 확인하지 못했다
- [Shopify Help Center, Shopify agentic storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts)
- [Shopify, Carts and checkout for agents](https://shopify.dev/docs/agents/carts-and-checkout)
- [Amazon’s next-gen AI assistant for shopping is now even smarter, more capable, and more helpful — Amazon](https://www.aboutamazon.com/news/retail/amazon-rufus-ai-assistant-personalized-shopping-features)
- [Buy for Me button on Amazon Shopping app: Purchase items Amazon doesn’t sell — Amazon](https://www.aboutamazon.com/news/retail/amazon-shopping-app-buy-for-me-brands)
- [Gartner Survey Finds Consumers Want AI Shopping Help, But Not AI Purchase Decisions — Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-27-gartner-survey-finds-consumers-want-ai-shopping-help-but-not-ai-purchase-decisions) — 2026-05-27 보도자료. 원문은 HTTP 403으로 열지 못했다. 31%, 28%, 최대 11%와 대상 품목은 아래 destinationCRM 보도로, 표본(2026년 1월, 미국 소비자 322명)은 Growth Memo 정리로만 확인
- [Consumers Want AI Shopping Help, Not Purchase Decisions — destinationCRM](https://www.destinationcrm.com/Articles/CRM-Insights/Insight/Consumers-Want-AI-Shopping-Help-Not-Purchase-Decisions-175904.aspx) — 2026-07-28 보도, 2026-11-29 Gartner 조사의 31%, 28%, 최대 11%와 대상 품목 대조. 표본 수와 조사 시기는 이 기사에 없다
- [Visa Releases First-of-Its-Kind Industry Benchmark for AI Shopping — Visa](https://investor.visa.com/news/news-details/2026/Visa-Releases-First-of-Its-Kind-Industry-Benchmark-for-AI-Shopping-Almost-Half-of-Test-Runs-Fail/default.aspx) — 2026년 11월 초 발표. 원문은 HTTP 403이라 정확한 발표일은 확인하지 못했고, 수치와 결제 미시험 범위는 아래 The Paypers 보도와 Growth Memo 정리로 확인
- [Visa launches benchmark for AI shopping agents — The Paypers](https://thepaypers.com/payments/news/visa-benchmark-tests-how-well-ai-agents-handle-shopping-tasks) — 2026-11-06 보도, 2026-11-29 모델 22개(연구소 12곳), 쇼핑 과제 15개, 세 번 시도, 57.2%, 34.2%, 실패 실행의 54% 구매, 결제와 주문 시험의 후속 계획 대조
- [Technical Report: Agentic Shopping is Complicated and Contingent — Wharton Generative AI Labs](https://gail.wharton.upenn.edu/research-and-insights/technical-report-agentic-shopping/) — 2026-07-15, 2026-11-29 시험 약 2만 6천 회, 상품 화면만 볼 때의 일관성과 맥락 추가에 따른 선택 변화 대조
- [Where AI agents get stuck on your site — Growth Memo, Kevin Indig](https://www.growth-memo.com/p/where-ai-agents-get-stuck-on-your) — 2026-07-13 유료 글. 2026-11-29 공개 구간에서 설계(제품 100개, 과제 3개, 5회 반복), 45%와 18%, 접근 오류 7%와 17%에서 77%로의 변화 대조. Siteline과 함께 낸 자체 연구
- [Commercial Persuasion in AI-Mediated Conversations — arXiv](https://arxiv.org/abs/2604.04263) — 2026-04-05 v1. 2026-11-29 초록의 실험 설계, 61.2%와 22.4%, 탐지 실패와 Sponsored 표시 결과 대조
- [What the prompts of 200 study participants tell us about the software buying process on AI — Growth Memo, Kevin Indig](https://www.growth-memo.com/p/how-software-buyers-use-ai) — 2026-11-09, 2026-11-29 Wynter 13문항 설문의 자기 보고 200건, 비대표 표본과 인과 미확인이라는 한계, 158명 중 99명(62.7%)과 200명 중 145명(72.5%) 대조
- [AI Search Meta Analysis - Q4 2026 — Growth Memo, Kevin Indig](https://www.growth-memo.com/p/ai-search-meta-analysis-q4-2026) — 2026-11-16, 위 연구 묶음의 계기. 48명 녹화 연구의 185건, 무클릭 64%, 74%와 검색 비교군 71%는 이 정리로만 확인했다. 두 Growth Memo 조사는 저자가 참여한 자체 연구이며 저자는 Wynter 투자자라고 밝힌다
- [How consumers navigate high-stakes purchases in AI Mode — Growth Memo, Kevin Indig](https://www.growth-memo.com/p/how-consumers-navigate-high-stakes) — 2026-04-07 유료 글. 2026-11-29 공개 소개 문구(AI Mode 이용자는 LLM이 만든 후보군을 받아들이고 일반 검색 이용자는 직접 만든다)만 확인했고 본문은 열지 못함

## 관련 문서

- [[Commerce-Revenue-Formula|커머스 수익 공식]]
- [[Metrics-Framework|지표 설계와 실험 해석]]
- [[Agent-Ready-API-Design|에이전트 친화 API 설계]]
- [[AI-Search-Visibility|AI 검색 가시성 측정]] — 답변 속 노출, 인용과 언급의 구분
