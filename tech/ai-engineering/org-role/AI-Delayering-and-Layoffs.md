---
tags: [ai, organization, management, layoffs, org-design]
status: done
category: "AI엔지니어링(AIEngineering)"
aliases: ["AI Delayering and Layoffs", "AI 계층 축소와 감원", "중간관리층 축소", "AI 감원", "AI Washing"]
---

# AI를 내세운 계층 축소와 감원

관리 계층이 하던 정보 전달과 조정을 AI가 맡게 됐다는 이유로 관리 계층을 줄이고(delayering) 인원을 줄이는 결정을 다룬다. 이런 발표에는 성격이 다른 세 주장이 섞인다. 정보를 무엇이 나르는가(구조), 몇 명이 남아야 하는가(규모), 감원 뒤의 숫자가 무엇을 증명하는가(해석)다. 근거가 각각 다르므로 따로 확인한다. 사례는 Square와 Cash App의 모회사 Block이 2026년에 한 감원과 CEO Jack Dorsey의 발언이며, 회사 공시, 당사자 발언, 보도와 이 문서의 해석을 구분해 적는다.

## 관리 계층을 정보 전달 장치로 보는 가설

Dorsey와 Sequoia의 Roelof Botha는 2026-03-31 공동 글에서 위계를 한 리더가 효과적으로 관리할 수 있는 3~8명이라는 한계에 맞춘 정보 전달 규약으로 본다. 로마 군단의 중첩된 통제 범위와 프로이센 참모 장교(용어가 생기기 전의 중간 관리)를 예로 든다. 2026-04-02 공개된 Sequoia 대담에서 Dorsey는 원격 우선 회사에서 일하며 남는 산출물(Slack 메시지, 이메일, PR, 문서, 녹화한 회의)에 지능 계층을 올려 모델로 만들면, 사람이 위아래로 나르던 정보를 누구나 직접 질의할 수 있다고 설명했다. 회사를 하나의 미니 AGI처럼 다룬다는 표현도 썼다.

- **세 역할**: IC, DRI, 플레이어 코치의 정의는 [[Developer-Role-AI-Era#구현이 싸질 때 옮겨 가는 병목 — 결정과 승인 대역폭|AI 시대 개발자 역할]]에 있다. 대담에서는 플레이어 코치가 지금은 보고선이지만 앞으로는 보고 관계가 아니라 IC나 DRI에 붙는 배정이 될 것이라고 했고, 자신과 리더십 팀은 세 역할을 모두 맡는다고 했다.
- **계층 깊이**: 대담 당시 CEO에서 가장 먼 직원까지는 최대 다섯 단계 정도였고, 그해 안에 두세 단계로 줄이는 것이 목표였다. 가장 이상적인 경우는 중간층 없이 약 6,000명 전원이 CEO에게 보고하는 구조라고 했다. 그전에도 GM 구조를 기능 구조로 바꾸고 계층을 CEO 아래 네 단계로 제한하는 변화를 했다고 말했다.
- **이 문서의 해석**: 이 가설은 관리자의 일 가운데 정보 전달만 떼어 낸다. 코칭, 평가와 보상, 채용과 해고, 갈등 조정과 책임 귀속은 따로 남는다. [[Developer-Role-AI-Era#위임의 4분면|위임의 4분면]]에서 사람이 소유한다고 본 신뢰와 책임 영역이다. 보고선을 줄이면 결정이 어디로 모이는지도 함께 본다. 보고가 한 사람에게 모이면 승인 대역폭의 병목이 그 사람에게 옮겨 갈 수 있다.

## 위계를 없애 본 선례와 결과

| 조직 | 바꾼 것 | 결과 | 출처의 성격 |
|---|---|---|---|
| HubSpot | 창업 4년쯤 조직도와 직함을 없앴다 | 구성원이 크게 반발했고 약 9개월 뒤 되돌렸다 | 공동 창업자 Brian Halligan이 위 대담의 진행자로서 한 회고 |
| Spotify | 교차 기능 squad와 짧은 스프린트를 대중화했다 | 규모가 커지며 전통적 관리로 돌아갔다 | Dorsey와 Botha 글의 서술 |
| Zappos | Holacracy를 도입했다 | 상당한 이탈이 있었다 | 같은 글 |
| Valve | 평평한 구조로 알려진 운영 방식을 썼다 | 수백 명 이상으로 넓히기 어려웠다 | 같은 글 |
| Square | 창업 1년쯤 모든 직함을 lead로 통일했다 | 지금까지 유지한다 | Dorsey의 자기 보고(대담) |

- 결과는 셋으로 갈린다. HubSpot과 Spotify는 되돌렸고, Zappos와 Valve는 이탈과 확장의 한계를 겪었으며, 직함만 통일한 Square는 유지했다.
- 직함을 없애는 변화와 보고선을 없애는 변화는 다르다. Square는 직함만 통일했고 HubSpot은 조직도까지 없앴다.
- Halligan은 당시 없던 것이 신호를 모아 결정을 돕는 지능형 시스템이었다고 해석했다. HubSpot의 되돌림을 정보 전달 수단의 부재로 설명하는 것은 당사자의 해석이며, 역할 경계, 평가와 보상, 경력 경로 같은 다른 원인을 배제한 분석은 아니다. 규모가 커질 때의 친밀도와 안전감은 [[Org-Scaling-Culture-Dilution|조직 급성장과 인재 밀도의 희석]], 인원 구간별 운영 구조는 [[Hiring-Under-Uncertainty#팀 규모의 임계점에서 한 명의 가치가 달라진다|팀 규모의 임계점]]을 본다.

## 감원 규모를 정하는 세 질문

Block은 2025년 4분기 실적을 발표한 2026-02-26에 1만 명 남짓이던 인원을 6,000명 바로 아래로 줄인다고 밝혔다(약 4,000명, 40%). 실적 발표문이 든 근거는 지능 도구가 회사를 만들고 운영하는 방식을 바꿨고, 훨씬 작은 팀이 회사가 만드는 도구를 써서 더 많이, 더 잘할 수 있다는 것이다. Dorsey는 대담에서 규모를 정한 과정을 이렇게 설명했다.

1. 서비스를 100% 유지하려면 최소 몇 명이 필요한가
2. 규제 당국의 요건을 완전히 지키려면 최소 몇 명이 필요한가(규제가 강한 금융업이라 특히 중요하다고 했다)
3. 시장에 한 약속을 지키며 성장하고 회사를 지능 중심으로 다시 짓는 데 최소 몇 명이 필요한가

- 대략 그렇게 나온 숫자에 실수에 대비한 여유를 더했고 실제로 실수가 있었다고 했다. 어떤 실수였는지는 밝히지 않았다. 검토부터 실행까지 3주가 걸리지 않았다.
- 출발점은 2025년 12월 모델이 시제품 수준을 넘어 크고 오래된 코드베이스까지 다루게 된 변화였다. 연휴 뒤 경영진에게 지금 도구로 회사를 다시 만든다면 이 규모와 구조이겠느냐고 물었고 모두 아니라고 답했다고 한다.
- 한 번에 크게 줄인 이유로는 해마다 10~20%씩 감원하는 회사가 가장 사기를 꺾는다는 점을 들었다. 감원을 알리며 쓴 글에서도 반복된 감원이 사기와 집중, 신뢰를 해친다고 썼다(The Register 인용). 주주서한의 재무 절도 앞으로 몇 달, 몇 년에 걸쳐 머뭇거리기보다 지금 결단한다고 적었다.

적용할 때의 점검(이 문서의 제안):

- 세 질문은 하한을 묻는다. 하한은 남는 일을 도구가 맡는다는 가정 위에 서 있으므로, 남은 사람의 실제 작업 흐름에서 그 가정을 확인한다.
- 여유분을 둘 때 오류를 알아챌 신호도 함께 정한다. 장애, 규제 대응의 누락, 고객 지원 대기와 남은 인원의 업무량이 후보다.
- 한 번의 큰 조정이 마지막이라는 보장은 없다. Block은 2026-11 고객 운영, 위험 운영, 학습과 콘텐츠 운영 조직을 다시 줄였고 대상 인원은 알려지지 않았다(내부 메일을 인용한 보도).
- 같은 비율의 삭감을 되풀이할 때의 비용은 [[Startup-Financial-Discipline#어떤 비용을 줄이고 어떤 투자를 지킬 것인가|스타트업 재무 규율]]이 다룬다.

## 결과를 읽는 지표

### 1인당 매출총이익은 분모부터 본다

COO Amrita Ahuja가 Fortune(2026-03-21)에 밝힌 직원 1인당 매출총이익은 2019년 약 50만 달러였고 인원이 약 1만 3,000명까지 느는 동안 제자리였다가 2024년 75만 달러, 2025년 100만 달러가 됐다. 2026년 가이던스를 달성하면 약 200만 달러가 된다는 값은 기사가 가이던스로 계산한 것이다. Dorsey는 200만 달러 이상을 목표로 제시하며 2019~2024년이 약 50만 달러에 머물렀다고 말한 것으로 전해졌다(Fortune 2026-03-04). 같은 지표의 2024년 값이 발언자마다 다르게 전해지므로 출처와 기준 시점을 함께 적는다. 2025년 4분기 주주서한(2026-02-26)에는 1인당 매출총이익 수치나 목표가 나오지 않으므로(서한의 1인당 지표는 Cash App 이용자당 유입액과 Financial Solutions 매출총이익이고 직원 1인당 지표는 없다), 200만 달러는 회사 공시 수치가 아니라 보도된 계산값과 발언으로 다룬다.

이 지표는 매출총이익을 인원으로 나눈다. 2025년 매출총이익 103억 6천만 달러와 2026년 첫 가이던스 122억 달러(18% 증가)에 인원을 약 1만 명에서 약 6,000명으로 바꿔 넣으면 1.18 ÷ 0.6 ≈ 1.97배다. 두 배 가까운 상승의 대부분은 분모에서 나온다(이 문서의 계산). 그래서 이 지표는 비용 구조의 변화를 보여 줄 뿐, AI가 사람의 일을 대신했는지는 따로 확인해야 한다.

### 감원 뒤의 실적과 현장 증언

- **실적**: 2026년 3분기(11-03 발표) 매출총이익은 32억 4천만 달러로 1년 전보다 22% 늘었다. 연간 매출총이익 가이던스는 세 분기 연속 올라 126억 3천만 달러가 됐고, 조정 영업이익 9억 2,300만 달러는 분기 최고였다. 제품 개발비는 2월 감원을 반영해 11% 줄었다. 감원 뒤 세 분기 동안 사업이 꺾이지 않았다는 근거는 되지만, 대출과 은행 기능 같은 제품의 성장과 AI의 업무 대체 효과를 이 숫자로 나눌 수는 없다(해석).
- **현장 증언**: The Guardian(2026-03-08)은 현직과 감원된 직원 7명을 만났다. 한 현직 직원은 약 3개월 전 기준으로 AI가 만든 코드 변경의 약 95%가 사람의 손질을 거쳐야 했다고 말했다. 경영진은 실적 발표에서 9월 이후 엔지니어 1인당 운영 환경에 배포한 코드가 40% 넘게 늘었다고 했다. AI 사용이 권장에서 의무로 바뀌어 평가에 들어갔고 남은 사람의 업무량이 크게 늘었다는 증언도 나왔다. Block은 기사에 입장을 내지 않았다. 대부분 익명 증언이라 회사 전체의 측정값으로 쓰지 않는다.

## AI를 핑계로 쓴 감원인가

- **집계**: Oxford Economics의 2026-01-07 브리핑(Fortune 보도)은 Challenger, Gray & Christmas 집계에서 2025년 1~11월 미국 감원 가운데 AI가 사유로 언급된 것이 약 5만 5천 건, 전체의 4.5%라고 봤다. 시장과 경제 여건을 든 감원(약 24만 5천 건)은 그 네 배쯤이다. 일부 기업이 과잉 채용 같은 문제 대신 기술 변화를 내세워 감원을 좋은 소식처럼 포장한다고 의심했고, AI가 대규모로 노동을 대체한다면 생산성 증가가 빨라져야 하는데 대체로 그렇지 않다고 봤다.
- **Block의 설명**: Dorsey는 X에서 코로나 시기의 과잉 채용을 인정했고(Gizmodo 인용), 그 문제는 2년 전에 바로잡았다고 했다(Fortune 2026-03-04 전언). 실적 발표 질의응답에서는 사실상 두 회사를 안에 둔 회사를 운영해 왔다고 했고, 대담에서는 Square와 Cash App에 CEO를 따로 둔 구조가 지주회사처럼 문화와 실행 수준을 갈라놓았다고 돌아봤다. COO는 비대함의 문제가 아니라고 말했다(Fortune 2026-03-21). Dorsey는 이 도구로 모두가 10배 생산적이 된다는 추상이 아니라 구조를 바꿀 문제라고 했다.
- **비판**: Block의 전 홍보 책임자는 NYT 기고에서 정책과 다양성 조직의 감축이 AI를 전제로 한 재설계보다 통상의 우선순위 조정과 비용 관리에 가깝다고 봤다(Gizmodo 보도).
- **읽는 법(해석)**: 한 발표 안에 과잉 채용의 정리, 사업 구조의 통합, AI를 전제로 한 업무 재설계가 함께 들어 있을 수 있고, 각각 필요한 근거가 다르다. 기술적 대체와 직무 폐지의 구분은 [[AI-Work-Output-and-Employment#직무 폐지와 기술적 대체를 구분한다|AI 코드 생산과 제품 성과 및 고용]]을 따른다.

## 작은 조직에 옮길 때

- Dorsey는 100명 회사라면 위계가 두세 단계를 넘지 않을 것이라고 봤고, 위계가 꼭 필요한지 지금 물어야 한다고 했다. 일하며 남는 정보를 모아 질의할 수 있게만 해도 사람의 전달에 기대던 때보다 회사를 훨씬 잘 이해하게 된다고 주장했다(의견이며 측정치가 아니다).
- 작은 조직은 계층이 이미 얕으므로 계층 수보다 맥락과 결정이 한 사람에게 몰리지 않는지를 먼저 본다(적용 제안). 작은 팀이 빠른 팀이 아니라 취약한 팀이 되는 조건은 [[Org-Scaling-Culture-Dilution#작은 규모는 전략이자 제약이다|작은 규모는 전략이자 제약이다]]를 본다.

## 점검 질문

- 관리자가 하던 일 가운데 정보 전달, 조정, 코칭, 평가와 책임을 각각 무엇이 대신하는가
- 정보를 나를 모델과 데이터가 지금 있는가, 계획인가
- 최소 인원을 정한 질문마다 근거와 오류를 알아챌 지표가 있는가
- 1인당 지표의 변화를 분자와 분모로 나눠 봤는가
- 과잉 채용 정리, 구조 통합, AI 대체를 각각 어떤 근거로 주장하는가
- 남은 사람의 업무량, 검토 부담과 이탈을 따로 재는가

## 출처

- [AI 구조조정, 잭 도시 '6천 명 전원이 나한테 보고'… 중간관리자 없앤 회사의 지금 — YouTube, AI 사업일지](https://www.youtube.com/watch?v=xYQZDIb2ZuI) — 2026-11-23 업로드, 2026-11-29 사람이 단 자막 전체 확인. 정리의 계기이며 수치와 발언은 아래 1차 출처로 대조했다. 설명란의 원화 환산은 쓰지 않았다
- [Jack Dorsey: Every Company Can Now Be a Mini-AGI — YouTube, Sequoia Capital](https://www.youtube.com/watch?v=YTVSwOY19Qs) — 2026-04-02 업로드 Long Strange Trip 대담(진행 Brian Halligan, Roelof Botha 동석). 사람이 단 자막이 없어 2026-11-29 YouTube 자동 자막(영어 원어)으로 계층 깊이, 세 역할, HubSpot과 Square 사례, 2025년 12월의 계기, 최소 인원 질문, 3주, 반복 감원, 100명 회사의 계층 구간을 확인했다
- [From Hierarchy to Intelligence — Sequoia Capital, Roelof Botha, Jack Dorsey](https://sequoiacap.com/article/from-hierarchy-to-intelligence) — 2026-03-31 게시. 2026-11-29 통제 범위, 로마 군단과 참모 장교, Spotify, Zappos, Valve 서술과 저자들의 단서 대조
- [Block, Q4 2025 Prepared Remarks](https://s29.q4cdn.com/628966176/files/doc_financials/2025/q4/Q4-2025-Prepared-Remarks-Block.pdf) — 2026-02-26 실적 발표문. 2026-11-29 감축 규모, 근거 문장, 2025년 매출총이익과 2026년 가이던스 대조
- [Block, Q4 2025 Shareholder Letter](https://s29.q4cdn.com/628966176/files/doc_financials/2025/q4/Q4-2025-Shareholder-Letter_Block.pdf) — 2026-02-26 주주서한(33쪽). 2026-11-29 감축 규모와 지금 결단한다는 재무 절 문장 대조, 본문 검색으로 직원 1인당 지표가 없음을 확인
- [Block (XYZ) Q4 2025 Earnings Call Transcript — The Motley Fool](https://www.fool.com/earnings/call-transcripts/2026/02/27/block-xyz-q4-2025-earnings-call-transcript) — 2026-02-27 게시 녹취. 두 회사를 안에 둔 회사라는 답변 확인. 과잉 채용과 1인당 지표는 녹취에 없었다
- [Block rallies after Dorsey slashes 40% of workforce in AI-native reset as earnings top estimates — SiliconANGLE](https://siliconangle.com/2026/02/26/block-rallies-dorsey-slashes-40-workforce-ai-native-reset-earnings-top-estimates/) — 2026-02-26, 감원 인원과 4분기 실적 대조
- [Block ditches 4,000 staff, because AI can do their jobs — The Register](https://www.theregister.com/2026/02/27/block_q4_2025_ai_layoffs/) — 2026-02-27, 반복 감원에 관한 Dorsey의 글 인용 대조
- [3 questions every CEO needs to ask about the AI jobs doom loop in the wake of Jack Dorsey's dramatic 40% layoffs at Block — Fortune, Diane Brady](https://fortune.com/2026/03/04/block-layoffs-jack-dorsey-ai-jobs-outlook-for-ceos/) — 2026-03-04, 과잉 채용 인정과 1인당 목표에 관한 전언. X 원문은 열람하지 못했다
- [Why Block's COO is tracking 'gross profit per employee'—and how AI is on track to double it to $2 million — Fortune, Sheryl Estrada](https://fortune.com/2026/03/21/block-coo-amrita-ahuja-ai-layoffs-gross-profit-per-employee/) — 2026-03-21, 연도별 1인당 매출총이익과 가이던스 기반 계산 대조
- [Current and former Block workers say AI can't do their jobs after Jack Dorsey's mass layoffs: 'You can't really AI that' — The Guardian, Sanya Mansoor (Yahoo Finance 게재본)](https://finance.yahoo.com/news/current-former-block-workers-ai-120020547.html) — 2026-03-08, 인터뷰 인원, 95% 증언, 경영진의 40% 발언과 회사 무응답 대조
- [The Curious Case of the Block 'AI Layoffs' — Gizmodo, AJ Dellinger](https://gizmodo.com/the-curious-case-of-the-block-ai-layoffs-2000730673) — 2026-03-06, 과잉 채용을 인정한 X 게시물 인용과 전 홍보 책임자의 NYT 기고 요지 대조. 게시물과 기고 원문은 열람하지 않았다
- [Block shares rise after third-quarter beat and a third straight guidance raise — SiliconANGLE](https://siliconangle.com/2026/11/03/block-shares-rise-after-third-quarter-beat-and-a-third-straight-guidance-raise/) — 2026-11-03, 3분기 매출총이익, 가이던스, 조정 영업이익과 제품 개발비 대조
- [Block Cuts Jobs Again as Jack Dorsey Pushes Further Operational Restructuring — Tekedia](https://www.tekedia.com/block-cuts-jobs-again-as-jack-dorsey-pushes-further-operational-restructuring/) — 2026-11-06, Business Insider가 본 내부 메일을 인용한 감원 조직과 알려지지 않은 대상 인원 대조. 영상 설명란의 Fast Company 기사는 열람하지 못했다(HTTP 403)
- [AI layoffs are looking more and more like corporate fiction that's masking a darker reality, Oxford Economics suggests — Fortune, Nick Lichtenberg](https://fortune.com/2026/01/07/ai-layoffs-convenient-corporate-fiction-true-false-oxford-economics-productivity/) — 2026-01-07, 브리핑의 집계와 생산성 논리 대조. 브리핑 원문은 열람하지 않았다

## 관련 문서

- [[Developer-Role-AI-Era|AI 시대 개발자 역할]] — 세 역할(IC, DRI, 플레이어 코치)과 결정 대역폭의 병목
- [[AI-Work-Output-and-Employment|AI 코드 생산과 제품 성과 및 고용]] — 직무 폐지와 기술적 대체의 구분
- [[AX-Transformation|AX 조직 전환]]
- [[AI-Leverage-Small-Teams|AI 시대 작은 팀의 구조적 레버리지]]
- [[Org-Scaling-Culture-Dilution|조직 급성장과 인재 밀도의 희석]]
- [[Hiring-Under-Uncertainty|불확실성 속 스타트업 채용]] — 인원 구간과 관리 구조
- [[Startup-Financial-Discipline|스타트업 재무 규율과 단위 경제]] — 일괄 삭감의 비용
- [[Distribution-As-Moat|도달력이 새 해자다]] — 같은 대담의 배포와 주목에 관한 견해
