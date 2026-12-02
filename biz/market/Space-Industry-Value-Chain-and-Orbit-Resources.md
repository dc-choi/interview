---
tags: [business, market, space, satellite, value-chain]
status: done
verified_at: 2026-12-02
category: "비즈니스&제품(Business&Product)"
aliases: ["Space Industry Value Chain", "우주산업 가치사슬", "궤도 자원", "Orbit Resources"]
---

# 우주산업의 가치사슬과 궤도 자원

우주산업은 발사체와 위성을 만들어 올리는 일만 뜻하지 않는다. 위성을 운영하고 그 신호와 데이터로 지상의 서비스를 만드는 활동까지 이어지는 가치사슬이다. 또 위성이 쓸 수 있는 궤도와 주파수는 국제 절차로 배분되는 한정된 자원이라, 사업 판단에는 제조 능력과 함께 궤도와 주파수 확보 절차가 들어간다.

## 가치사슬: 상류, 하류와 파생 활동

OECD의 우주경제 측정 지침(2판, 2022)은 우주경제를 세 구간으로 나눈다.

| 구간 | 지침의 정의 | 해당 활동의 예 |
|---|---|---|
| 상류(upstream) | 우주 프로그램의 과학기술 기반과 우주 인프라의 제조, 생산 | 연구, 부품, 위성과 발사체 및 지상 시스템의 설계와 제조, 통합, 발사 |
| 하류(downstream) | 우주 인프라의 일상 운영과, 위성 기술, 신호나 데이터가 있어야 존재하고 작동하는 지상 활동 | 위성 관제와 지상국 운영, 위성 영상 분석, 위성 통신과 항법 서비스 |
| 파생 활동 | 다른 산업이 우주 분야에서 나온 기술을 옮겨 쓴 활동 | 우주 기술을 이전받은 타 산업의 제품 |

지상국 운영 같은 중간 구간을 미드스트림으로 따로 부르는 분류도 있지만, OECD 지침은 이를 하류에 넣는다. 그래서 우주 시장 규모나 성장률 수치를 비교할 때는 어느 구간까지 셌는지부터 맞춘다. 상류 제조만 센 수치와 위성 통신, 항법 서비스까지 센 수치는 같은 시장의 크기가 아니다. 지역과 분모를 맞추는 방법은 [[Revenue-Mix-and-Growth-Interpretation|매출 구성과 성장률 해석]]과 같다.

## 위성의 크기와 질량

큐브위성은 규격화된 소형 위성이다. NASA의 CubeSat 101은 1U를 한 변 10cm인 정육면체, 질량 약 1~1.33kg으로 설명한다. 현행 Cal Poly CubeSat 설계 규격(Rev. 14.1, 2022-02)은 1U의 통상 최대 질량을 2.00kg으로 두고(3U 6kg, 6U 12kg, 12U 24kg), 더 무거운 경우는 임무별로 검토한다. 오래된 자료의 1.33kg을 현재 상한으로 옮겨 적지 않는다.

위성의 크기는 임무 장비가 요구하는 전력, 부피와 질량에서 정해진다. 고해상도 광학계나 전력을 많이 쓰는 장비를 실으면 태양전지판과 구조물이 커지므로, 작은 위성이 모든 임무를 대신한다고 일반화하지 않는다(분석).

## 주요 궤도 유형과 사업상 의미

ESA의 궤도 유형 설명 기준이다. ESA는 아래 외에도 전이궤도(GTO), 고타원궤도(HEO), 라그랑주 점과 태양 중심 궤도를 함께 설명한다.

| 궤도 | 고도와 성질 | 사업상 의미(분석) |
|---|---|---|
| 저궤도(LEO) | 고도 2,000km 아래, 보통 180km 아래로는 운용하지 않는다 | 지구와 가까워 관측 해상도와 통신 지연에 유리하지만 한 위성이 같은 지역을 보는 시간이 짧다 |
| 극궤도 | 대개 고도 200~1,000km에서 극 지방을 지난다 | 지구 전역을 차례로 지나간다 |
| 태양동기궤도(SSO) | 매일 같은 현지 시각에 같은 지점 위를 지난다 | 조명 조건이 비슷한 영상끼리 시간에 따른 변화를 비교하기 쉽다 |
| 여명황혼궤도 | SSO의 한 종류로, 늘 새벽이나 황혼 경계를 따라 돈다 | ESA는 가능한 한 일정한 조명과 그림자를 이유로 들고, 이 궤도의 위성은 지구 그림자에 들어가는 각도에 놓이지 않는다고 설명한다. 다만 ESA의 PROBA2는 11~1월 약 80일 동안 궤도마다 식을 겪으므로, 전력 설계 값은 임무 사양으로 확인한다 |
| 중궤도(MEO) | 저궤도와 정지궤도 사이의 넓은 범위 | ESA는 Galileo 같은 항법 위성이 흔히 쓴다고 설명한다 |
| 정지궤도(GEO) | 고도 35,786km에서 지구 자전과 같은 주기로 돈다 | 지상에서 보면 한 자리에 머물러 넓은 지역 방송과 통신에 쓴다 |

국제우주정거장(ISS)은 고도 약 415km의 저궤도에 있다. NASA는 2030년까지 운용하고 그 뒤 미국 궤도 이탈 비행체로 내리는 계획을 밝혔다.

저궤도 위성 한 기는 같은 지역 위를 자주 지나가지 못한다. 재방문 간격을 줄이려면 여러 위성을 궤도에 나눠 배치하는 군집(constellation)이 필요하다. 재방문 주기, 해상도와 지연 중 무엇이 고객 가치인지가 궤도와 위성 수를 정한다(분석). 군집 위성이 배치를 유지하려고 추진 장치를 싣는지는 위성마다 다르므로 사양에서 확인한다.

## 궤도와 주파수는 국제 절차로 확보한다

ITU 헌장 제44조는 무선 주파수와 정지궤도를 포함한 관련 궤도를 한정된 천연자원으로 보고, 각국이 공평하게 접근할 수 있도록 합리적이고 효율적이며 경제적으로 쓰도록 정한다. 위성망은 ITU 절차를 거쳐 국제주파수등록원부(MIFR)에 등록된다. 조정 대상인 위성망은 2016-07-01부터 사전 공표 정보(API)를 따로 낼 수 없고, 조정 요청을 내면 ITU가 그 기본 특성을 같은 접수일의 사전 공표로 게재한 뒤 조정과 통보를 거친다. 조정 대상이 아닌 일부 비정지궤도 위성망은 API를 낸 뒤 통보한다.

조정의 우선순위는 ITU가 완전한 조정 요청을 접수한 날짜를 기준으로 한 선착순이다. 그래서 조정 요청이 늦은 사업자는 먼저 접수된 위성망과의 간섭 조정 부담을 진다.

서류만 내고 실제로 쏘지 않는 이른바 페이퍼 위성이 궤도와 주파수를 묶어 두는 문제도 있다. 2019년 세계전파통신회의(WRC-19)의 결의 35는 결의가 나열한 고정, 이동, 방송 위성 업무의 특정 주파수 대역(10.7~51.4GHz 범위)을 쓰는 비정지궤도 시스템에 배치 이정표를 두었다. 7년의 운용 개시 기한이 끝난 뒤 2년 안에 신고한 위성 수의 10%, 5년 안에 50%, 7년 안에 100%를 배치했는지 보고해야 한다. ITU FAQ는 이 기간을 최초 신고 기준처럼 간단히 적지만 기산점은 결의 본문을 따른다. 이정표를 놓치면 신고 전체가 사라지는 것이 아니라 신고한 위성 수가 줄어든다. 2023년 개정판(Rev.WRC-23)도 같은 대역표와 이정표를 유지한다. ITU 자료는 이 규칙의 목적을 궤도와 주파수의 창고화와 페이퍼 위성 방지로 설명한다.

따라서 해당 대역의 군집 사업 일정에는 위성 제작과 발사 일정뿐 아니라 조정 요청 시점과 이정표 기한이 함께 들어간다. 신고 수만으로 실제 배치 능력이나 사업 진척을 판단하지 않는다.

## 발사 단가는 사업성 계산의 입력이다

발사 비용은 위성 사업 원가의 한 항목이다. 발사 단가가 내려가거나 같은 임무를 더 가벼운 위성으로 수행하면 이전에는 수지가 맞지 않던 사업이 성립할 수 있다. 다만 단가 효과의 크기는 그 사업의 원가에서 발사비가 차지하는 비중에 달려 있으므로, 단가 하락이라는 뉴스만으로 하류 서비스의 사업성을 결론 내리지 않는다(분석).

발사 단가와 예약 가능 여부는 사업자의 공개 안내와 계약 조건에 따라 바뀐다. 계획에 쓸 단가는 확인 시점의 사업자 공시나 견적으로 다시 확인한다.

## 항법 위성과 국가 수요

위성항법은 미국의 GPS 외에도 러시아 GLONASS, 유럽연합 Galileo, 중국 BeiDou가 운영되고, 인도 NavIC과 일본 QZSS 같은 지역 체계도 있다. GPS는 미국 체계의 이름이고 일반 명칭은 GNSS다.

한국은 2024-05-27 우주항공청을 열었다. 우주항공청의 2025-09-30 발표 기준으로 한국형 위성항법시스템(KPS)은 경사 지구동기궤도 5기와 정지궤도 3기, 모두 8기로 구성하며, 첫 위성은 2029년 9월 발사, 전체 구축은 2035년까지 마칠 계획이다. 계획 일정이므로 실제 발사 결과는 따로 확인한다.

누리호 5차 발사는 2026-10-07에 이뤄졌다. 초소형군집위성 2~6호 5기와 큐브위성 10기, 모두 15기를 실었고, 그중 14기가 분리돼 궤도에 들어갔으며 큐브위성 1기는 사출되지 않았다. 탑재 수와 실제 궤도 투입 수가 다를 수 있으므로 실적은 발사 뒤 발표로 확인한다.

이런 국가 사업은 발사체, 위성 제작과 지상국 기업의 초기 수요가 된다. 다만 국가 수요가 있다는 사실이 개별 기업의 수익성이나 해외 수주 능력을 증명하지는 않는다(분석).

## 판단 체크포인트

- 인용한 시장 규모가 상류, 하류, 파생 활동 중 어디까지를 셌는가?
- 고객이 원하는 가치가 해상도, 재방문 주기, 통신 지연, 넓은 지역 방송 중 무엇이고, 그에 맞는 궤도는 무엇인가?
- 결의 35가 적용되는 대역과 업무의 군집이라면 조정 요청 시점과 배치 이정표를 일정에 넣었는가?
- 발사 단가 근거는 언제, 어떤 계약 조건의 값인가? 원가에서 발사비 비중은 얼마인가?
- 국가 계획의 일정과 실제 발사 결과를 구분했는가?

## 출처

- [OECD, OECD Handbook on Measuring the Space Economy, 2nd Edition (2022)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/07/oecd-handbook-on-measuring-the-space-economy-2nd-edition_041ea015/8bfef437-en.pdf) — 상류, 하류와 파생 활동의 정의
- [ESA, Types of orbits](https://www.esa.int/Enabling_Support/Space_Transportation/Types_of_orbits) — 저궤도, 극궤도, 태양동기궤도, 여명황혼궤도, 중궤도와 정지궤도
- [ESA, Polar and Sun-synchronous orbit](https://www.esa.int/ESA_Multimedia/Images/2020/03/Polar_and_Sun-synchronous_orbit) — 여명황혼궤도 위성과 지구 그림자
- [ESA, About PROBA2](https://www.cosmos.esa.int/web/proba-2/about-proba2) — 여명황혼궤도의 계절별 식 기간
- [NASA, International Space Station Transition Plan FAQs](https://www.nasa.gov/faqs-the-international-space-station-transition-plan/) — ISS 고도와 2030년까지 운용
- [NASA Selects International Space Station US Deorbit Vehicle — NASA](https://www.nasa.gov/news-release/nasa-selects-international-space-station-us-deorbit-vehicle/)
- [NASA, CubeSat 101: Basic Concepts and Processes for First-Time CubeSat Developers](https://www.nasa.gov/wp-content/uploads/2017/03/nasa_csli_cubesat_101_508.pdf)
- [Cal Poly, CubeSat Design Specification Rev. 14.1](https://www.cubesat.org/s/CDS-REV14_1-2022-02-09.pdf) — 규격별 통상 최대 질량
- [ITU, Constitution of the International Telecommunication Union](https://www.itu.int/en/council/Documents/basic-texts/Constitution-E.pdf) — 제44조
- [ITU, FAQs on ITU Satellite Filings (March 2025)](https://www.itu.int/en/ITU-R/Documents/FAQs%20on%20ITU%20satellite%20Fillings-March%202025.pdf) — 신고 유형과 이정표 미달 시 위성 수 축소
- [ITU, Radio Regulatory Framework for Space Services](https://www.itu.int/en/ITU-R/space/snl/Documents/ITU-Space_reg.pdf) — 조정 대상별 절차와 조정 요청 접수일 기준 우선순위
- [ITU, Circular Letter CR/415](https://itu.int/dms_pub/itu-r/md/00/cr/cir/R00-CR-CIR-0415!!PDF-E.pdf) — 2016-12-09, 조정 대상 위성망의 API 단독 접수 중단
- [ITU, Resolution 35 (WRC-19)](https://www.itu.int/dms_pub/itu-r/oth/0C/0A/R0C0A00000F0017PDFE.pdf) — 적용 대역과 업무, 비정지궤도 배치 이정표
- [ITU, Resolution 35 (Rev.WRC-23)](https://www.itu.int/en/ITU-R/space/Documents/RES35(REV.%20WRC-23).pdf)
- [Key Outcomes of WRC-19: Space Non Plan — ITU, Cessy Karina](https://www.itu.int/en/ITU-R/seminars/rrs/2021-Asia-Pacific/Presentations/2.%20Tuesday%2012-10/P6.%20WRC-19%20Outcomes_non-Plan.pdf) — 창고화와 페이퍼 위성 방지 목적
- [Other Global Navigation Satellite Systems (GNSS) — GPS.gov (archive)](https://archive.gps.gov/systems/gnss/)
- [이주호 대통령 권한대행, 제1회 우주항공의 날 기념식 참석 — 우주항공청](https://www.kasa.go.kr/prog/bbsArticle/BBSMSTR_000000000010/view.do?bbsId=BBSMSTR_000000000010&nttId=B000000001783Sn6rV6) — 2024-05-27 개청에 따른 우주항공의 날 지정
- [한국형 위성항법시스템(KPS) 1호 위성 스페이스X와 발사계약 체결 — 우주항공청](https://www.kasa.go.kr/bbs/BBSMSTR_000000000010/view.do?nttId=B000000002149Mg2gZ8) — 2025-09-30, 위성 구성과 일정
- [누리호 5차 발사 성공, 초소형 위성 5기 첫 동시 투입 — 대한민국 정책브리핑](https://www.korea.kr/news/policyNewsView.do?newsId=148973163) — 2026-10-07 발사와 궤도 투입
- [누리호 5차 발사 결과 검토회의 개최 — 대한민국 정책브리핑](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156789790) — 2026-11-18, 탑재 15기와 미사출 1기
- [저궤도, 정지궤도, 여명황혼궤도 우주 명당 선점해야 하는 이유 — 티타임즈TV](https://www.youtube.com/watch?v=HnA3S89Dpo4) — 2026-11-20, 정리의 계기. 화자가 전한 기업 상장과 투자 규모, 발사 단가와 예약 중단, 군집위성의 추진 장치 탑재, 여명황혼궤도의 상시 발전 주장은 1차 출처로 확인하지 못해 쓰지 않음

## 관련 문서

- [[Regulatory-Market-Entry|규제와 시장 진입]]
- [[Strategy-Analysis-Frameworks|전략 분석 프레임워크]]
- [[Satellite-Direct-to-Device|위성 직접 연결]]
