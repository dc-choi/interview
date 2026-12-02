---
tags: [business, revenue, mobile-app, monetization, solo-business]
status: done
verified_at: 2026-10-02
category: "비즈니스&제품(Business&Product)"
aliases: ["App Monetization Models", "앱 수익 모델", "앱 수익화"]
---

# 앱 수익 모델

일반적인 수익 모델 유형과 구독 구조는 [[Business-Model|비즈니스 모델과 수익 구조]]가 다룬다. 이 문서는 그 유형을 모바일 앱의 조건, 즉 스토어 수수료와 심사, 광고 네트워크, 설치 단위 획득 비용과 매각 시장에 맞춰 비교한다.

## Mental model

- **같은 사용자 1만 명도 모델에 따라 가치가 다르다.** 광고는 노출 빈도와 단가, 인앱결제는 결제 전환율과 결제액, 구독은 유지 기간이 가치를 정한다. 사용자 수보다 수익 모델이 요구하는 행동이 일어나는지를 먼저 본다.
- **수익 모델이 감당할 획득 비용을 정한다.** 같은 획득 코호트의 설치당 누적 공헌이익(획득 비용 차감 전)을 설치당 획득 비용(CPI)과 비교한다. 매출에서 스토어와 결제 수수료, 환불, 사용량에 따른 API와 제공 비용을 반영해야 하며, 기대 매출이 CPI보다 크다는 사실만으로 수익성을 판단하지 않는다.
- **구현 난이도와 수익 난이도는 반대로 움직이기 쉽다.** 광고 SDK는 붙이기 쉽지만 트래픽이 적으면 수익이 거의 없고, 구독은 결제 화면과 서버 검증이 필요하지만 소수 사용자로도 매출을 만든다.

## 모델별 비교

| 모델 | 맞는 조건 | 주요 한계 | 운영 부담 |
|---|---|---|---|
| 광고 | 접속 빈도가 높은 게임, 커뮤니티, 뉴스 | 트래픽이 적으면 수익이 미미하고 과다 노출은 이탈을 부른다 | 광고 네트워크 정책, 노출 위치와 빈도 조정 |
| 인앱결제 | 소액 첫 결제를 유도할 수 있는 아이템, 기능 해제 | 스토어 수수료, 소수 고액 결제자 의존 | 상품 설계, 영수증 검증, 환불 대응 |
| 구독 | 반복 효용이 분명한 도구, 콘텐츠, AI 기능 | 결제율보다 해지율과 장기 유지율 관리가 어렵다 | 체험 기간, 갱신 고지, 해지 흐름([[App-Subscription-Paywall-Conversion\|페이월 전환과 실험]]) |
| 유료 앱 | 기능이 명확하고 검색 수요가 있는 유틸리티 | 설치 진입장벽이 높고 추가 매출이 어렵다 | 업데이트 비용이 신규 판매에만 기대게 된다 |
| 커머스 | 실물 상품이나 앱 밖에서 소비하는 서비스 | 배송, 재고, CS 운영 | 결제 대행과 정산 |
| 거래 중개 | 공급자와 수요자를 함께 모을 수 있는 영역 | 양쪽 확보, 분쟁과 정산 | 신뢰와 규칙 운영 |
| 제휴 | 추천 맥락이 자연스러운 정보성 앱 | 제휴사 정책 의존, 이탈 후 구매 추적 누락 | 링크 관리와 정산 확인 |
| B2B | 조직 단위로 반복 쓰는 업무 도구 | 직접 영업, 보안과 맞춤 요구 | 계약, 도입 지원 |
| 콘텐츠 판매 | 재고 없이 반복 판매할 수 있는 강의, 템플릿 | 좋은 콘텐츠 확보 | 저작권과 정산 |
| 앱 매각 | 운영 가능한 앱과 이전할 권리, 사업이면 수익과 트래픽 증빙 | 무매출 자산과 운영 사업의 등록 요건이 다름 | 자산 목록, 도메인, 스토어와 결제 이전 |

실물 상품이나 앱 밖에서 소비하는 서비스는 Apple 인앱결제 대상이 아니며 다른 결제 수단을 써야 한다(App Review Guidelines 3.1.3(e)). 디지털 상품의 결제 시스템과 지역별 규칙은 [[In-App-Purchase|인앱결제]]를 따른다.

## 혼합 모델

하나의 앱이 여러 모델을 조합하는 경우가 많다.

- 게임: 광고와 인앱결제. 광고 시청 보상으로 재화를 주고, 광고 제거를 판매한다.
- AI 앱: 구독과 크레딧. 기본 사용량은 구독에 포함하고 초과분은 크레딧으로 판다.
- 쇼핑 앱: 상품 판매, 광고, 제휴를 함께 쓴다.
- 중개 앱: 거래 수수료, 공급자 구독, 상단 노출 광고를 함께 쓴다.

혼합은 수익원을 늘리지만 각 모델이 요구하는 행동이 충돌할 수 있다. 광고 노출을 늘리면 구독 전환의 근거(광고 없는 경험)는 강해지지만 무료 사용자의 이탈도 늘어난다. 광고주의 지출은 경기에 따라 줄 수 있어 경기 민감도가 다른 수익원을 섞는 것도 혼합의 목적이 된다([[Revenue-Mix-and-Growth-Interpretation#광고에 기대는 매출은 경기 민감도를 함께 본다|광고 의존 매출의 경기 민감도]]).

## 게임형 반복 결제의 상품 유형과 가격 표시

2026-11-03 Apple과 Google 공식 문서, EU CPC Network 원칙과 공동성명, 게임산업법 제33조와 시행령 별표 3의2 대조 기준이다. 무료 게임의 반복 결제에는 대표적인 예로 쓰면 없어져 다시 사는 아이템, 현금으로 충전해 아이템과 바꾸는 게임 내 가상화폐, 정해진 기간에 추가 보상을 여는 시즌 패스가 있다. 자동 갱신 구독, 한 번 사면 계속 쓰는 비소모성 상품과 무작위 아이템도 함께 쓰인다. 게임 설계상 다른 구조여도 스토어 상품 유형이 같을 수 있으므로 따로 확인한다.

| 게임 안 구조 | 스토어 상품 유형 | 확인할 점 |
|---|---|---|
| 목숨, 부스트처럼 쓰면 없어지는 아이템 | 소모성(consumable). Apple은 게임의 목숨과 보석을, Google은 게임 화폐, 추가 목숨과 부스트를 예로 든다 | Google Play에서는 소모 처리(consume)를 해야 같은 상품을 다시 살 수 있다. 소모 처리는 구매 확인도 겸하며, 구매를 3일 안에 확인하지 않으면 자동 환불되고 구매가 취소된다 |
| 코인, 보석 같은 가상화폐 묶음 | 소모성. Apple 심사 지침 3.1.1은 앱 안에서 파는 게임 내 화폐에 인앱결제를 쓰게 하고(지역별 예외는 [[In-App-Purchase|인앱결제]]), 인앱결제로 산 크레딧과 게임 내 화폐는 만료될 수 없다고 적는다 | 화폐로 무엇을 살 수 있고 실제 돈으로 얼마인지 |
| 기간 한정 시즌 패스 | Apple은 HIG에서 비갱신 구독의 예로 게임 배틀패스 이용권을, Business Models 페이지에서 스트리밍 콘텐츠의 시즌 패스를 든다. 확인한 Google 문서는 게임 시즌 패스에 맞는 유형을 따로 정하지 않으며, 자동 갱신되지 않는 구독의 선불 기본 요금제와 일회성 상품을 정한 기간만 쓰게 하는 대여 구매 옵션이 있다 | 기간, 자동 갱신 여부와 시즌이 끝난 뒤 남는 보상 |

무작위 아이템을 팔면 Apple 3.1.1도 구매 전에 아이템 종류별 확률을 공개하게 한다. 국내 표시 의무는 [[App-Store-Launch-Checklist#게임을 낼 때 추가로 확인할 것|게임 출시 확인 항목]]을 따른다.

EU CPC Network가 2025-03-21 낸 게임 내 가상화폐 원칙은 실제 돈으로 살 수 있는 화폐가 대상이며, 게임 플레이로만 얻는 화폐와 암호화폐 같은 가상통화는 제외한다. 새 법이 아니라 기존 EU 소비자법(UCPD, CRD, UCTD)을 어떻게 적용할지 정리한 문서이고, 국가 당국과 집행위원회를 구속하지 않으며 권고를 따랐다고 법 준수가 보장되지도, 따르지 않았다고 자동으로 위법이 되지도 않는다고 스스로 밝힌다. 원칙이 판매자에게 권고하는 내용은 다음과 같다.

- **실제 돈 가격:** 가상화폐로 매긴 디지털 콘텐츠와 서비스의 가격도 실제 돈으로 명확하고 눈에 띄게 표시하고, 수량 할인이나 프로모션을 적용하지 않은 기준으로 환산한다. 실제 돈으로 사는 다른 화폐와 바꿔 주는 화폐에도 실제 돈 가격을 함께 표시한다.
- **비용을 가리지 않기:** 한 게임에 여러 화폐를 섞거나 구매 전에 여러 번 환전하게 해 실제 비용을 알기 어렵게 만들지 않는다.
- **남는 화폐:** 살 수 있는 콘텐츠의 가격과 맞지 않는 묶음으로만 팔아 쓰지 않을 화폐를 사게 하지 않고, 필요한 만큼 구체적인 양을 골라 살 수 있게 한다.
- **계약 전 정보와 약관:** 구매 전에 콘텐츠나 화폐의 주요 특성과 실제 화폐 기준 가격을 알린다. 가상화폐는 디지털 콘텐츠가 아니므로 화폐 구매를 철회권에서 빼거나 쓰지 않은 화폐의 14일 안 철회를 거부하지 말라고 하고, 사업자가 화폐의 가치를 일방적으로 바꿀 수 있게 하는 약관도 피할 약관으로 든다.
- **미성년 이용자:** 성인 전용이 아닌 게임은 이용자의 상당 부분이 18세 미만이라고 예상해야 한다. 연령에 맞는 기본값을 갖춘 보호자 통제를 제공하고(예: 실제 돈 지출을 기본으로 막기), 아이에게 직접 사라고 하거나 어른에게 사 달라고 조르게 하지 않는다.

2026-09-30 CPC Network 공동성명은 이 원칙과 업계 단체와의 대화 뒤에도 많은 게임사가 실질적으로 바꾸지 않았다는 정황을 확인했다고 밝히고, 같은 날 10개 사업자를 상대로 가상화폐 관행을 EU 소비자법에 맞추라고 요구하는 조정 조치 11건을 시작했다. 한국은 확률형 아이템 표시 의무가 있지만(게임산업법 제33조, 시행령 별표 3의2) 그 기준에는 가상화폐 가격을 원화로 함께 표시하라는 요구가 없다. 전자상거래법의 일반 가격 표시 의무가 화폐로 값을 매긴 아이템에 어떻게 적용되는지는 확인하지 않았다.

적용 제안: 화폐 묶음 가격, 아이템의 화폐 가격과 그 실제 돈 환산액을 같은 화면에 두고, 묶음 크기를 주요 아이템 가격에 맞춰 남는 화폐를 줄인다. EU와 EEA 이용자에게 판매할 때는 위 원칙을 출시 점검에 넣는다. 원칙의 적용 여부와 국가별 집행은 판매 국가의 규정과 함께 확인한다.

## 플랫폼별 분기 가설

플랫폼마다 광고와 구독의 적합성이 다를 수 있지만, 운영체제만으로 우세한 수익 모델을 정하지 않는다. 같은 앱의 플랫폼별 결제 전환율, 광고 노출당 수익, 유지율을 직접 측정해 분기 여부를 정한다. 지표 정의는 [[Metrics-Framework|지표 설계]]를 따른다.

## 광고 수익화의 한계

광고 집행비를 회수하려면 같은 코호트의 설치당 누적 광고 공헌이익(획득 비용 차감 전)이 광고비 기준 CPI 이상이어야 한다. 광고 매출은 실제 광고 노출 수와 앱에 귀속되는 노출당 수익으로 계산한다. 광고 요청 모두가 노출되지는 않으므로 광고 충족률(fill rate)과 실제 노출, 유지 기간을 반영하고 사용자당 변동비를 뺀다. 정산 수익에 이미 반영된 광고 네트워크 수수료는 중복 차감하지 않는다. CPI에 포함하지 않은 소재 제작과 대행비 등 획득 비용, 고정비와 현금 회수 시점도 따로 확인한다([[Business-Model#같은 고객군과 비용 범위로 획득 비용을 회수하는가|코호트별 획득 비용 회수]]).

앱 수나 스토어 순위만으로 획득 비용을 회수했다고 판단하지 않는다. 광고 노출을 늘리거나 구독을 더하는 선택도 같은 코호트의 유지율과 누적 공헌이익을 확인하는 실험으로 다룬다.

### 광고 형식과 이용 가능 조건을 함께 비교한다

2026-10-15 Google 공식 문서 부분 대조 기준이다. 새 형식의 존재와 모든 앱에서의 이용 가능성, 수익 개선은 별도로 확인한다.

- **Picture-in-Picture 배너:** 기존 화면 위에 겹치는 정사각형 광고다. 일부 게시자 대상 베타이며, 홈이나 메뉴처럼 상호작용이 적은 화면에 맞는다. 사용자는 광고를 끌어 옮기고 3초 뒤 닫을 수 있다. 반복 터치 구간이나 곧 누를 버튼 위에 배치하면 오클릭을 유발할 수 있고, 전면 광고 위에 계속 남겨서는 안 된다. 화면을 가리지 않는 형식으로 해석하지 않는다.
- **Swipeable interstitial:** iOS 베타 레퍼런스는 스와이프 같은 사용자 지정 닫기 동작을 제어하는 전면 광고 형식을 제공한다. 로드한 광고 소재가 요구하는 최소 화면 유지 시간이 있으므로 언제든 즉시 넘길 수 있다고 약속하지 않는다. 실제 제공 대상과 도입 조건은 해당 SDK와 계정에서 확인한다.
- **도입 판단:** 광고를 닫거나 이동할 수 있다는 기능만으로 사용자 경험과 수익이 함께 좋아진다고 단정하지 않는다. 기존 형식과 비교할 때 실제 노출, 정산 수익, 유지율과 핵심 작업 완료율을 함께 측정한다. 이는 효과가 확인된 결과가 아니라 실험 설계 제안이다.

### 광고 품질 알림의 조건을 운영 비용에 반영한다

2026-10-22 Google AdMob 공식 도움말 부분 대조 기준이다. 광고 수익 모델에는 노출량 관리 외에 부적절한 광고를 찾아 검토하는 운영 비용도 포함한다.

- **저장 대상:** Ad review center의 Saved searches는 지원되는 필터 조합을 저장한다. 광고 상태가 `Unreviewed`여야 하며 `Allowed`나 `Blocked` 상태에서는 저장할 수 없다. 앱, 광고주, 카테고리, 언어, 텍스트 등의 지원 필터를 확인한다.
- **알림 조건:** 알림을 켜고 최소 노출 수와 수신자를 설정한다. 임계값은 검색에 맞는 광고들의 노출 수 합계이며, 도달하면 이메일을 매일 보낸다. 광고 하나가 처음 탐지될 때 즉시 발송되는 경보로 해석하지 않는다.
- **운영 판단:** 저장 검색과 이메일 알림을 검토 착수 신호로 쓰고, 자동 차단 완료로 간주하지 않는다. 알림이 없다는 사실만으로 부적절한 광고가 없다고 판단하지 않고 조건과 임계값도 확인한다(운영 제안).

이 기능만으로 수익이나 유지율이 개선됐다고 단정하지 않는다. 검색 조건의 탐지 범위와 실제 검토 시간을 함께 기록해 운영 부담을 평가한다. 계정 화면에서의 설정이나 알림 수신은 시험하지 않았다.

### ARPU와 당일 매출만으로 광고를 늘리지 않는다

ARPU는 사용자당 매출이며 이익이 아니다. GA4의 ARPU는 활성 사용자를 분모로 사용한다. 광고로 획득한 전체 설치를 분모로 삼는 CPI와 비교하려면 대상 집합과 관찰 기간을 먼저 맞춰야 한다. 최초 실행 코호트의 매출 지표도 설치 계측과 귀속 범위가 같은지 확인하고 사용한다.

가령 광고비 10만원으로 설치 100건을 얻고, 이 설치 코호트에서 관찰 기간의 활성 사용자 20명이 총매출 4만원을 만들었다고 가정하자. 활성 사용자 기준 ARPU는 2,000원으로 CPI 1,000원보다 높지만, 원래 설치 100건당 매출은 400원이다. 변동비를 빼기 전에도 해당 기간에 광고비를 회수하지 못했다. 이는 분모 차이를 설명하는 가상 계산이며 실제 캠페인 성과가 아니다.

- **전체 매출과 신규 획득을 분리한다.** 기존 사용자의 매출로 당일 광고비를 낼 수 있어도 신규 유입 코호트의 수익성이 확인된 것은 아니다. 각 코호트의 누적 공헌이익, 회수 기간과 전체 현금흐름을 함께 본다.
- **관찰 기간을 고정한다.** 설치 뒤 같은 기간의 매출과 유지율을 비교한다. 아직 관찰하지 못한 미래 수익을 확정 회수액에 넣지 않는다.
- **프로모션을 반복 가능한 수익과 분리한다.** Google Ads 크레딧은 제안별 대상, 필요 지출과 기한 등 조건을 충족해야 한다. 현금 환급이 아니며, 크레딧 소진 뒤에도 광고는 계속 비용을 발생시킬 수 있다. 동일 금액의 상시 지급을 가정하지 않고 실제 제안 조건을 확인한다.
- **확대 판단은 보조금 없이도 계산한다.** 크레딧 적용 전 광고비와 실제 현금 지출을 나누어 기록하고, 크레딧 종료 뒤 같은 획득을 반복할 수 있는지 계산한다. 이는 프로모션 효과와 지속 가능한 손익을 구분하기 위한 관리 제안이다.

2026-10-07에 GA4의 ARPU 정의와 Google Ads 프로모션 조건을 공식 도움말로 대조했다. 위 계산과 확대 판단은 그 정의를 적용한 예시와 운영 제안이며, 특정 예산이나 설치 수를 보편적인 성공 기준으로 제시하지 않는다.

### 광고 빈도 실험의 승자와 사업상 채택을 구분한다

2026-11-04 Firebase의 광고 빈도 최적화 공식 가이드 중 실험 목표 설정과 결과 해석을 대조했다. Firebase A/B Testing은 선택한 주지표로 승자를 판단하며, 추가한 보조 지표도 함께 제공한다. 광고 매출을 주지표로 삼더라도 추정 총매출과 유지율을 보조 지표로 추가해 영향을 확인할 수 있다.

- **측정 목표:** 광고 매출 증가가 인앱결제 감소나 재방문 감소와 함께 일어나는지 확인한다. 광고 수익만 개선됐다고 혼합 수익 모델 전체가 좋아졌다고 판단하지 않는다.
- **채택 기준:** 실험 전에 허용할 유지율 하락과 필요한 공헌이익 개선 기준을 정한다. 도구가 고른 승자가 이 기준도 만족하는지 별도로 판단한다.
- **비용 확인:** AI 기능이 있는 앱은 각 실험군의 API 사용 비용도 같은 관찰 기간에 대조한다. 광고 매출 수집만으로 API 비용과 순이익까지 계산됐다고 가정하지 않는다.

위 세 항목은 가이드의 주지표와 보조 지표 구분을 적용한 사업 운영 제안이다. 특정 국가의 결제율, 보편적인 최적 광고 횟수나 실제 수익 개선을 확인한 결과는 아니다. 기존 스토어 조건의 검증일은 유지한다.

AdMob 콘솔 설정으로도 사용자당 노출 상한을 둘 수 있다. 2026-11-15 AdMob 도움말 기준, 빈도 제한(frequency capping, 한국어 도움말 표기는 최대 게재빈도)은 사용자 한 명에게 분, 시간, 일 단위 기간 동안 허용할 노출 수를 정한다. 앱 설정과 광고 단위의 고급 설정 두 수준에서 걸 수 있고, 도움말은 두 수준 모두 전면, 보상형, 앱 오프닝 광고만 언급한다(배너와 네이티브 지원 여부는 확인하지 않았다). 앱 수준 상한은 그 앱의 해당 광고 단위 전체에 적용된다. Google 수요와 서드파티 광고 소스에 모두 적용되고, 사용자가 받는 광고 수는 두 상한 중 먼저 닿은 쪽에 달려 있다. 변경 반영에 최대 24시간이 걸리고 약간의 서버 지연만으로도 상한이 가끔 초과될 수 있다. 상한은 최대치만 정한다는 점에 주의한다(도움말 정의에서 나온 해석). Firebase 빈도 최적화 가이드의 실험군은 광고 단위별 상한이므로, 여러 광고 단위에 합산되는 앱 수준 상한은 같은 실험 조건이 아니다. 적용 뒤에는 실제 사용자당 노출을 확인한다(운영 제안).

## 스토어 조건 (2026-10-02 확인)

- **Apple App Store Small Business Program:** 전년도 모든 앱의 proceeds가 100만 달러 이하인 기존 개발자와 신규 개발자가 신청할 수 있고, 유료 앱과 인앱결제에 15% 수수료가 적용된다. proceeds는 Apple 수수료와 일부 세금, 조정액을 제외한 금액으로 매출 총액과 다르다. 연관 개발자 계정의 proceeds를 합산하며, 당해 100만 달러를 넘으면 이후 판매에는 표준 수수료가 적용되고, 뒤의 어느 해에 다시 기준 아래로 내려가면 그다음 해에 다시 자격을 얻을 수 있다. 자동 적용이 아니라 신청해야 한다. Apple Developer Program의 Account Holder가 App Store Connect에서 최신 Paid Apps agreement(Apple Developer Program License Agreement의 Schedule 2)에 동의하고, 해당하면 연관 개발자 계정을 모두 적어 신청한다. 낮은 수수료는 신청이 승인된 Apple 회계월이 끝나고 15일 뒤부터 proceeds에 반영된다. 공식 예시는 2022-02-10 승인, 2022-03-14부터 조정이다. 그 반영일 전의 판매에 낮은 수수료를 가정하지 않고, 유료 출시 일정에 신청과 반영일을 함께 넣는다(적용 제안).
- **Google Play 신규 개인 개발자 계정:** 2023-11-13 이후 만든 개인 계정은 앱마다 신청 직전 14일 이상 연속으로 참여 중인 테스터 12명 이상의 비공개 테스트를 거친 뒤 프로덕션 접근을 신청한다. 테스트와 출시 준비에 관한 답변을 Google이 심사하며, 숫자 요건 충족만으로 자동 승인되는 것은 아니다. 추가 테스트를 요구받을 수도 있다.
- **Google Play 서비스 수수료:** 새 구조가 아직 적용되지 않은 시장에서는 15% service fee tier에 가입한 개발자의 연 수익 첫 100만 달러까지 15%, 초과분 30%이며 자동 갱신 구독은 15%다. 15% tier는 결제 프로필, 연관 계정을 포함한 Account Group과 약관 동의가 필요하고 계정 그룹의 수익을 합산한다. EEA, 영국, 미국은 2026-06-30, 호주와 일본은 2026-09-30부터 서비스 수수료와 Google Play 결제 수수료를 나눈 새 구조가 적용된다. 새 구조는 설치 시점, 거래 유형과 프로그램 참여에 따라 달라지므로 기존 15%/30%를 그대로 적용하지 않는다. 한국은 2026-12-31 전환 예정이며 현재 대체결제 조건은 [[In-App-Purchase|인앱결제]]를 본다.

## 출구로서의 앱 매각

작은 앱이나 사이트도 매각 시장이 있다. 다만 앱 사용자에게서 반복해서 얻는 매출과 소유권을 넘기고 받는 일회성 매각대금은 다르다. 무매출 작동 제품을 받는 시장도 있지만 등록 가능성이 거래 성사나 가격을 보장하지 않는다.

- 매수자 관점의 시장조사로도 쓸 수 있다. 공개 호가는 실제 체결가와 구분하고, 거래 금액만으로 매출과 순이익을 추정하지 않는다.
- 처음부터 매출, 트래픽, 비용 증빙과 운영 문서를 남긴다. 개인 개발자 계정 전체를 넘길 수 있다고 가정하지 않고 앱, 도메인과 결제의 공식 이전 절차를 확인한다.
- 플랫폼별 무매출 허용 조건, 자산 양도 권한, 실사와 에스크로, 고객 데이터 이전과 후속 지원은 [[Side-Project-Asset-Sale|사이드 프로젝트와 디지털 자산 매각]]에서 다룬다.

## 트레이드오프와 한계

- 모델별 장단점은 경향이다. 카테고리, 국가, 타깃의 결제 습관에 따라 결과가 달라진다.
- 수수료 할인 프로그램은 매출 규모와 계정 구조에 조건이 있어, 여러 계정이나 법인으로 나눈 경우 합산 규칙을 확인한다.
- 매각 가능성을 전제로 한 사업 설계는 단기 지표 꾸미기로 흐를 수 있다. 매수자는 지속성과 이전 가능성을 본다.

## 적용 점검

- 같은 코호트와 관찰 기간의 설치당 공헌이익(획득 비용 차감 전)을 계산했고, CPI와 비교했는가
- 구독이라면 결제 전환율뿐 아니라 첫 갱신율과 월별 유지율을 측정하는가
- 광고라면 충족률, 실제 노출과 정산 수익, 변동비와 유지율을 함께 보는가
- 플랫폼별 분기를 경험칙이 아닌 자기 지표로 결정했는가
- 수수료 프로그램의 가입과 효력 발생일, Google Play 테스트 뒤 프로덕션 접근 심사를 출시 일정에 넣었는가
- 게임 내 화폐를 판다면 아이템의 실제 돈 가격을 구매 화면에 표시하고, 필요한 양만 사거나 아이템 가격에 맞는 묶음을 골라 쓰지 않을 화폐를 사지 않아도 되는가
- 매출, 비용, 트래픽 증빙과 계정 이전 경로를 남기고 있는가

## 출처

스토어 조건과 공헌이익 개념의 대조 기준은 2026-10-02다. 2026-10-07에는 ARPU와 최초 실행 코호트의 분모, 광고 크레딧 조건만 다시 확인했다. 2026-11-03에는 게임형 반복 결제 절의 스토어 상품 유형, 심사 지침 3.1.1, EU 원칙과 CPC 공동성명, 게임산업법 제33조와 시행령 별표 3의2만 대조했다. 2026-12-01에는 Apple Small Business Program의 신청 요건, 재자격과 수수료 반영일만 다시 대조했다.

- [Create new ad units and set up frequency capping in AdMob — Firebase Documentation](https://firebase.google.com/docs/tutorials/optimize-ad-frequency/step-1) — 2026-11-15 실험군이 광고 단위별 상한이라는 점 대조
- [Set up an A/B test in the Firebase console — Firebase Documentation](https://firebase.google.com/docs/tutorials/optimize-ad-frequency/step-2) — 2026-11-04 주지표와 보조 지표 설정 대조
- [Start the A/B test and review the test results in the Firebase console — Firebase Documentation](https://firebase.google.com/docs/tutorials/optimize-ad-frequency/step-4) — 2026-11-04 승자 판단과 보조 지표 검토의 구분 대조
- [App Store Small Business Program — Apple Developer](https://developer.apple.com/app-store/small-business-program/) — 2026-12-01 신청 자격자, Paid Apps agreement, 재자격과 수수료 반영일 재확인
- [App Review Guidelines — Apple Developer](https://developer.apple.com/app-store/review/guidelines/) — 3.1.3(e)는 2026-10-02, 3.1.1의 게임 내 화폐 인앱결제, 만료 금지와 확률 공개는 2026-11-03 대조
- [Business Models and Monetization — Apple Developer](https://developer.apple.com/app-store/business-models/) — 소모성 상품의 목숨과 보석 예시, 비갱신 구독의 스트리밍 시즌 패스 예시
- [Apple In-App Purchase — Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/apple-in-app-purchase) — 비갱신 구독의 게임 배틀패스 예시
- [One-time products — Android Developers](https://developer.android.com/google/play/billing/one-time-products)
- [One-time product purchase lifecycle — Android Developers](https://developer.android.com/google/play/billing/lifecycle/one-time) — 소모 처리, 구매 확인과 3일 기한
- [Understanding subscriptions — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/12154973?hl=en) — 자동 갱신되지 않는 선불 기본 요금제
- [Multiple purchase options and offers for one-time products — Android Developers](https://developer.android.com/google/play/billing/one-time-product-multi-purchase-options-offers) — 대여 구매 옵션
- [게임산업진흥에 관한 법률 제33조 — 국가법령정보센터](https://www.law.go.kr/법령/게임산업진흥에관한법률/제33조) — 확률형 아이템 정보 표시
- [게임산업진흥에 관한 법률 시행령 별표 3의2 — 국가법령정보센터](https://www.law.go.kr/LSW/flDownload.do?flSeq=136417275&bylClsCd=110201) — 2024-01-09 신설. 표시 내용과 방법에 가격 표시 항목이 없음을 대조
- [The Consumer Protection Cooperation Network's Key Principles on In-game Virtual Currencies — European Commission](https://commission.europa.eu/document/download/8af13e88-6540-436c-b137-9853e7fe866a_en?filename=Key+principles+on+in-game+virtual+currencies.pdf) — 2025-03-21 발행. 적용 범위와 비구속 각주, 원칙 1~7 대조
- [Joint Statement of the Consumer Protection Cooperation Network on Stronger Consumer Protection in Video Games across the EU Single Market — European Commission](https://commission.europa.eu/document/download/75ff33d4-77a6-4f14-916a-766a8c6c281c_en?filename=CPC+Network+Joint+Statement+of+the+Consumer+Protection+Cooperation+Network+on+online+games.pdf) — 2026-09-30, 정황 확인과 조정 조치 11건
- [바이브코딩 앱 수익화 — 모바일게임 결제 구조 3가지 — YouTube, 투더제이 TTJ](https://www.youtube.com/watch?v=i1mcEl6gKms) — 2026-10-24 공개, 게임형 반복 결제 절의 세 갈래 구분에만 계기 자료로 사용
- [앱 만들기는 쉬워졌다, 이제 돈 버는 방법 | Google AdMob | Global App Summit 2026 — YouTube, 조코딩 JoCoding](https://www.youtube.com/watch?v=Zt9_SAgsaaw) — 2026-11-05 공개, 광고 빈도 제한 문단의 계기 자료로만 사용하고 내용은 AdMob 도움말로 대조
- [App testing requirements for new personal developer accounts — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
- [Service fees — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/112622?hl=en)
- [Changes to Google Play's service fee in 2021 — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/10632485?hl=en)
- [Understanding Google Play's lower service fees — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en)
- [Getting started FAQs — Google AdMob Help](https://support.google.com/admob/answer/6168758?hl=en)
- [Use Saved searches and alerts in the Ad review center — Google AdMob Help](https://support.google.com/admob/answer/16374191?hl=en)
- [Set frequency caps for apps or ad units — Google AdMob Help](https://support.google.com/admob/answer/6244508?hl=en) — 2026-11-15 단위, 설정 위치, 대상 형식, 적용 수요 범위, 먼저 닿는 상한, 반영 지연과 초과 가능성 대조(한국어 용어는 같은 문서의 hl=ko 판)
- [About Picture-in-Picture banner ads (Beta) — Google AdMob Help](https://support.google.com/admob/answer/17155813?hl=en)
- [GoogleMobileAds (Beta), GADSwipeableInterstitialAd — Google for Developers](https://developers.google.com/admob/ios/api/beta/reference/Classes/GADSwipeableInterstitialAd)
- [Analytics dimensions and metrics — Google Analytics Help](https://support.google.com/analytics/table/13948007?hl=en) — ARPU의 활성 사용자 분모와 최초 실행 코호트 매출 지표
- [How Google Ads promotional offers work with different payment settings — Google Ads Help](https://support.google.com/google-ads/answer/16915411?hl=en) — 제안별 조건, 환급 제한과 크레딧 소진 뒤 과금
- [Principles of Accounting, Volume 2, 3.1 Contribution Margin — OpenStax](https://openstax.org/books/principles-managerial-accounting/pages/3-1-explain-contribution-margin-and-calculate-contribution-margin-per-unit-contribution-margin-ratio-and-total-contribution-margin)
- [Acquire.com](https://acquire.com/)
- [Flippa](https://flippa.com/)
- [Fello](https://www.fello.io/products)

## 관련 문서

- [[Business-Model|비즈니스 모델과 수익 구조]] — 수익 모델 유형, 구독 모델, 공헌이익
- [[In-App-Purchase|인앱결제]] — 결제 시스템과 지역별 수수료 규칙
- [[Metrics-Framework|지표 설계]] — 전환, 유지, 수익 지표 정의
- [[Pricing-Strategy|가격 정책 설계]] — 구독 티어와 가격 심리학
- [[AI-Solo-Software-Business|AI 시대 1인 소프트웨어 사업의 유형과 순서]]
- [[Side-Project-Asset-Sale|사이드 프로젝트와 디지털 자산 매각]]
- [[App-Store-Launch-Checklist|앱 스토어 첫 출시 준비]] — 계정, 정산 정보, 정책 문서, 국내 판매자 정보와 게임 규제
- [[App-Subscription-Paywall-Conversion|구독 앱의 페이월 전환과 실험]] — 매출 구간별 전환, 체험과 결제창 이탈, 실험 횟수, 평생 이용권을 함께 팔 때
