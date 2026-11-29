---
tags: [ai, productivity, employment, product-engineering, evaluation]
status: done
category: "AI엔지니어링(AIEngineering)"
aliases: ["AI Work Output and Employment", "AI 코드 생산과 제품 성과 및 고용"]
---

# AI 코드 생산과 제품 성과 및 고용

코드 작성, 검토, 배포와 사용자의 문제 해결은 연결된 단계지만 같은 산출이 아니다. 코드량 증가를 제품 성과나 인력 대체의 증거로 쓰기 전에 각 단계의 처리량, 대기와 실패를 나눠 확인한다.

## 생산성은 전체 흐름에서 잰다

| 층위 | 확인할 결과 |
|---|---|
| 작성 | 코드, 커밋과 PR이 얼마나 생성됐는가 |
| 검토 | 검토 시간, 수정 요청과 재작업이 어떻게 바뀌었는가 |
| 전달 | 요구사항이 배포되고 실제로 동작하는가 |
| 고객 성과 | 업무 시간, 오류와 반복 사용이 개선됐는가 |
| 조직 | 인건비, 운영비와 고용이 어떻게 바뀌었는가 |

작성 용량만 늘면 검토 대기열이 길어질 수 있다. 검토 생략으로 병목을 없애기보다 변경 크기, 완료 조건과 실행 가능한 검증을 조정한다. 코드 줄 수는 유지할 부담이기도 하므로 기능과 결함 해결의 크기를 함께 본다.

AI 사용률은 위 표의 어느 층위의 결과도 아니다([[AX-Transformation#문화와 시스템이 AI 효과를 좌우하는 조건|채택 신호와 KPI의 구분]]). McKinsey의 2025년 글로벌 설문(2025-06-25~07-29, 105개국 1,993명, 응답자 국가의 세계 GDP 비중으로 가중)에서 소속 조직이 최소 한 업무 기능에서 AI를 정기적으로 쓴다는 응답은 88%였다. 반면 전사 확산을 시작했다는 응답은 약 3분의 1, 전사 EBIT에 영향이 있다는 응답은 39%였다. 기업 수가 아니라 응답자 비율이며, 2025년에 사용의 정의를 도입에서 정기 사용으로 바꿨으므로 전년 수치(78%)와의 비교에는 정의 차이가 섞인다(2026-10-26 보고서 본문, Exhibit 1 각주와 조사 개요 대조).

아낀 시간도 재작업을 빼고 본다. Workday가 2026-01-14 공개한 조사(Hanover Research가 2025년 11월 수행, 매출 1억 달러 이상 조직의 AI 사용자 3,200명)에서 AI로 아낀 시간의 약 40%는 결과물을 고치는 재작업에 쓰였고, 분명한 순이익을 일관되게 얻는다는 직원은 14%였다. 응답자의 85%는 주당 1~7시간을 아낀다고 답했고 조직의 89%는 역할의 절반 미만만 갱신했다. HR 소프트웨어 회사가 의뢰한 설문의 자기 보고이며 작업 시간을 실측한 값이 아니다(2026-11-17 보도자료 대조).

## 산출이 늘면 병목은 다음 단계로 옮겨 간다

2026년 10~11월 공개된 사례들은 AI로 작성이나 결함 발견이 늘어난 뒤 어느 단계가 먼저 막혔는지 보여 준다. Anthropic의 세 사례는 해당 조직의 자체 보고이며 원자료는 공개되지 않았다. PostgreSQL 사례의 원인 분석은 커미터 한 명의 개인 회고이고, 되돌린 기능은 공개 릴리스 공지로 확인할 수 있다. Tano 사례는 엔지니어 한 명의 개인 에세이다. 구현이 싸질 때 병목이 결정과 승인 대역폭으로 옮겨 가는 원리는 [[Developer-Role-AI-Era#구현이 싸질 때 옮겨 가는 병목 — 결정과 승인 대역폭|결정과 승인 대역폭]]에서 다룬다.

| 옮겨 간 병목 | 사례 | 읽을 때의 경계 |
|---|---|---|
| 사람의 주의 | Anthropic 사내 고용 보고서(2026-10-16): 엔지니어 1인당 코드 커밋이 6개월 전의 5배였고, 8월에는 직원이 지시한 대화형 에이전트의 실행 시간이 직원 근무시간 추정치의 6배였다. Claude 세션 시간의 약 80%는 사람의 입력을 기다리는 대기였으며, 보고서는 이 가속으로 사람의 주의가 에이전트 산출의 병목이 됐다고 본다 | 커밋의 정의(병합 여부)는 본문에 없다. 도입자와 미도입자 비교(사람과 달력 월의 고정효과)에는 도입이 무작위가 아니고 도입자가 이미 가파른 상승 추세였다는 단서가 붙는다. 근무시간은 인원에 주 40시간을 곱한 가정치다 |
| 개발 인프라 | Anthropic Scion(2026-10-13, 10-15 갱신): 사내 모노레포 병합이 5월 하루 약 2,500건에서 9월 30,000건 이상으로 늘고 CI 체크아웃이 하루 약 2,500만 회에 이르자, 병목이 사람 규모로 만든 source control, 빌드와 CI로 옮겨 갔다고 봤다. 7명이 Scion과 사내 코드 리뷰 도구를 만들고 5개월 만에 모노레포를 Git에서 옮겼다 | 일반 Git 대체가 아니라고 스스로 밝힌다. 세부는 [[Server-Centric-Version-Control\|서버 중심 버전 관리]] |
| 리뷰 | Claude Code 팀(2026-10-15): 6~9월 병합 PR이 두 배 넘게 늘고 되돌린 PR 비율은 상대적으로 40% 넘게 줄었다. 사람 승인 수를 변경의 위험 등급으로 나눴다 | 되돌림 건수와 장애 지표는 공개하지 않았다. 세부는 [[Code-Review-AI-Agent-Operations\|에이전트 시대 코드 리뷰 운영]] |
| 수정 용량 | PostgreSQL 19: 베타 중 LLM 보조 리뷰와 퍼징이 경계 조건 결함을 빨리 드러냈고, 구조적 결함과 보안 수정에 시니어 개발자가 몰린 기간 같은 다른 요인과 겹쳐, LLM 보조 리뷰가 성숙하기 전에 작성된 19의 주요 기능 약 8~10개가 되돌려졌다 | 원인의 조합이 기능마다 다르다고 본 커미터의 개인 회고다. 세부는 [[AI-Code-Delegation-Review-Fix-Capacity#AI 리뷰가 결함을 더 빨리 찾으면 수정 용량이 병목이 된다\|AI 리뷰와 수정 용량]] |
| 사람의 주의와 공유 맥락 | Tano(The Pragmatic Engineer에 실린 2026-11-03 에세이): 한 엔지니어의 월 병합 PR이 PostHog 시절의 약 11배, 월 200건 이상이 됐다. 코딩 에이전트와 함께 기능 전체를 혼자 맡는 소유 방식, 선택적 사람 리뷰, PM 없이 엔지니어가 정하는 제품 결정이 바뀌었다. 승인 대기는 줄었지만 피로, 반응형 수정으로 생긴 잦은 전환과 한 사람에게만 남는 맥락(bus factor)이 새 병목이 됐다 | 한 사람의 자기 비교이고 PostHog 시절 수치는 AI 도입 전이며 월별 값은 차트로만 제시됐다. 편집자는 반복 속도만으로는 의미가 없고 제품 시장 적합성, 매출과 단위 경제성을 함께 봐야 하며, 잘 돌아가는 조직은 도구와 절차를 더 신중히 바꾸라고 덧붙였다. 리뷰 운영은 [[Code-Review-AI-Agent-Operations#사람 리뷰 없이 병합하면 사고를 리뷰어의 검사 항목으로 되돌린다\|사람 리뷰 없는 병합]] |

이 사례들은 작성 용량이나 발견 속도가 늘 때 주의, 인프라, 리뷰와 수정 중 어디가 먼저 막히는지 측정하라는 근거로 쓴다. PostgreSQL 사례에서 늘어난 것은 작성한 코드가 아니라 고쳐야 할 발견이다. 한 조직의 커밋 배수나 병합량을 다른 조직의 기대 생산성으로 옮기지 않는다. 같은 고용 보고서의 주니어 채용 비율 변화와 해석 경계는 [[Developer-Role-AI-Era-Employment#사례: AI를 깊이 쓰는 한 회사의 사내 데이터|견습 사다리 사례]]에 있다(2026-10-27 고용 보고서, Scion 글과 Claude Code 팀 글 원문 대조).

현장의 체감도 같은 방향이다. 한 현업 개발자는 2026-11 공개한 영상에서 일이 편해진 것이 아니라 더 치열해졌다고 말했다. 다른 직군의 일정 때문에 못 한다는 사유가 통하지 않고 그 일까지 가져와 해내기를 기대받으며, 일정 때문에 미뤄 두던 문제들이 한꺼번에 풀어야 할 일로 돌아왔다는 것이다. 서버, 프런트엔드, 기획의 경계가 흐려진다는 관찰도 함께 나왔다. 한 사람과 주변 팀의 경험담이며 조직 전반의 측정값이 아니다.

플랫폼 전체 수치도 작성 쪽 증가를 보여 준다. GitHub Octoverse 2026(2026-10-28 게시, 11-06 갱신, 집계 기간 2025-10-01~2026-09-30)에 따르면 2026년 9월 GitHub PR의 40% 이상이 에이전트의 첫 초안에서 시작했다(3월 17%). 에이전트 시작 PR은 9월 한 달만 약 1억 1,000만 건으로 3월의 약 6배다. 에이전트가 시작한 PR은 약 87%가 여러 파일을 바꿔, 감지된 에이전트 개입이 없는 PR(79%)보다 비율이 높았다. 2주 안에 병합된 비율은 에이전트가 관여한 PR(agent-involved, 용어집에 정의 없음)이 2월 83%에서 9월 90%로 올랐고, 감지된 에이전트 개입이 없는 비교군은 두 시기 모두 약 86%였다. GitHub 자체 플랫폼 집계이며 원자료는 공개되지 않았다. 에이전트 시작 PR은 GitHub이 감지할 수 있는 코딩 에이전트의 초안만 센다. 텔레메트리에서 관찰한 신호(예: 에이전트가 연 PR)로 센다고만 밝히고 구체적인 감지 기제와 대상 에이전트 목록은 밝히지 않았다. 용어집은 에이전트 신호가 모든 사용을 잡지 못하는 하한이라고 적는다. 별도 표기가 없으면 공개와 비공개 저장소를 포함한다는 일반 방법론은 있지만 이 수치에 대한 명시는 없다(2026-11-12 원문 대조).

2주 내 병합률은 처리 속도의 지표일 뿐 결함률, 되돌림이나 리뷰의 충실도를 보여 주지 않는다. 그래서 병합률이 비교군보다 높다는 사실을 코드 품질 향상이나 리뷰가 충분하다는 근거로 쓰지 않는다. 플랫폼 PR 수의 증가도 어느 단계가 막히는지는 알려 주지 않으므로, 위 사례처럼 자기 조직의 리뷰 대기, CI 용량과 되돌림을 따로 잰다(이 문서의 해석).

## 연구 사례: 작성량과 제품 산출의 차이

Chen과 Stratton(Harvard)의 작업 논문은 엔지니어링 분석 플랫폼 Jellyfish의 655개 기업, 근로자 720,542명의 업무 이벤트 4억 4,500만 건(GitHub 코드 활동, Jira 이슈와 Google Calendar, 2021년 1월~2026년 8월)으로 AI 코딩 보조(GitHub Copilot, Cursor)와 에이전트 두 세대의 효과를 따로 추정한다. 연구 활용에 동의하고 Jira와 GitHub 자료를 함께 낸 고객사가 표본이며, 중대형의 자리 잡은 기업이 대부분이고 작고 새로운 기업은 빠졌다. 기업별 도입 시점 차이를 쓴 시차 차분의 차분이며 무작위 실험은 아니다. 아래는 2026-11-19 판의 도입 12개월 뒤 기준값 대비 변화다.

에이전트 도입 뒤 커밋(36.0%)과 연 PR(35.7%)은 유의하게 늘었고 코드 줄 수(44.0%)는 유의 경계에 조금 못 미쳤다. 최종 산출인 완료 Jira 이슈(13.7%)와 epic(18.0%)의 증가도 결과 절 기준 둘 다 유의 경계에 조금 못 미쳤고(서론은 이슈 효과를 경계선에서 유의하다고 적는다) 각각 30.7%와 41.5%를 넘는 증가는 배제됐다. 예측한 이슈 크기와 버그 보고에는 유의한 변화가 없었다. 병목은 리뷰였다. PR 제출에서 병합까지가 1.99일(기준 3.56일의 56.1%) 늘었고, 댓글이 달린 PR에서 리뷰 대기(59.9%)와 실제 리뷰 시간(58.5%)이 함께 늘었으며 PR당 리뷰 댓글은 38.6% 늘었다. PR 크기는 유의하게 변하지 않았고, 도입 뒤 추가로 연 PR 가운데 병합된 비율은 62.7%로 기준 86.1%보다 낮았다. 2026년 7월 AI 코드 리뷰 도구를 쓴 기업은 79.1%였지만 리뷰 댓글 중 AI가 쓴 것은 23.3%였다. 산출 증가가 작았던 보조 도구는 리뷰 지표에도 유의한 효과가 없었다.

고용은 두 세대 모두 유의한 변화를 확인하지 못했고(에이전트 -2.6%이며 -15.6%~10.5% 범위 밖의 효과는 배제) LinkedIn 기준 주니어 채용 감소도 나타나지 않았다. 저자들의 모형 추정에서 에이전트는 코딩 생산성을 73.7% 올리고 리뷰 생산성을 7.0% 낮추며, 기업은 코딩 노동을 22.7% 줄이고 리뷰 노동을 43.4% 늘린다. 같은 모형은 제품 수요 탄력성 2.27에서 산출 16.1% 증가와 고용 13.2% 감소를, 2031년까지는 리뷰 생산성이 그대로면 산출 57.8% 증가와 고용 10.3% 감소를, 리뷰 생산성도 코딩만큼 오르면 산출 341.4% 증가와 고용 76.2% 감소를 낸다. 관측치가 아니라 가정에 기댄 예측이다.

2026-08-04 판은 718개 기업, 약 3억 건, 2026년 3월까지의 자료로 코드 줄 수 30%, PR 제출에서 병합까지 49% 증가를 보고했다. 같은 논문도 판마다 표본, 기간과 추정이 바뀌므로 판 날짜와 함께 인용한다. 이는 효과가 정확히 0이라거나 모든 팀에서 AI가 쓸모없다는 결과가 아니다. 식별 가정, 표본 구성과 지표의 한계가 있고, 이후 모델과 도구 개선은 이 관찰 기간의 결과로 검증되지 않는다. 개별 해고 일화가 있다는 사실과 표본 평균에서 고용 효과를 확인하지 못한 결과도 양립할 수 있다.

## 연구 사례: 숙련도와 과업에 따라 갈리는 효과

Brynjolfsson, Li, Raymond의 학술지 게재판(QJE 2025, 140권 2호)은 미국 중소기업용 업무 소프트웨어를 파는 Fortune 500 기업의 자료를 분석했다. 이 회사의 고객 지원 상담원 5,172명의 자료로 GPT-3 기반 대화 보조 도구의 단계적 도입을 분석했다. 시간당 해결 건수는 평균 15% 늘었다. 경험이 적고 숙련도가 낮은 상담원은 시간당 해결 건수가 30% 늘었고 속도와 품질이 함께 좋아졌다. 가장 숙련된 상담원은 속도가 조금 오르고 품질이 조금 떨어졌다. 도구를 쓴 근속 2개월 상담원은 도구를 쓰지 않은 근속 6개월 초과 상담원만큼 성과를 냈다. 상담원 5,179명, 평균 14%, 신입과 저숙련 34%는 2023년 NBER 작업 논문판의 수치다(2026-10-26 학술지 초록과 서론, NBER 초록 대조).

Dell'Acqua 등의 사전 등록 실험(Organization Science 2026, 37권 2호)은 Boston Consulting Group의 지식 노동자 758명을 AI 없음, GPT-4, GPT-4와 프롬프트 작성 안내의 세 조건에 무작위로 배정했다. AI 능력 안쪽의 현실적 과업 18개에서 AI 사용자는 과업을 12.2% 더 많이 끝냈고 25.1% 빨랐으며 품질도 유의하게 높았다. 능력 밖으로 고른 복잡한 경영 과업에서는 AI 사용자가 정답을 낼 가능성이 더 낮았다. 게재판 초록은 그 차이를 19%로 적지만, 이전 작업 논문을 인용한 2차 자료는 19퍼센트포인트로 적어 단위는 본문으로 확인해야 한다. 같은 업무 흐름 안에서도 AI가 돕는 과업과 해치는 과업의 경계가 고르지 않다는 뜻에서 이를 jagged technological frontier라 부른다(2026-10-26 Crossref 등록 초록 대조).

두 연구는 각각 한 회사의 특정 직무에서 GPT-3와 GPT-4 시기 도구로 얻은 결과다. 고객 지원 연구의 상담원은 80%가 필리핀에서 일했다. 하위 숙련자의 큰 개선은 주로 도구를 쓰는 동안의 성과다. 저자들은 도구가 상담원의 학습을 돕고 영어 유창성을 높인다는 근거도 함께 제시했지만, 도구 없이 독립적으로 수행하는 능력의 변화는 이 성과 수치만으로 판단하지 않는다. 그 구분은 [[Expertise-Formation-AI|AI 시대 전문성 형성]]이 다룬다. 능력 밖 과업에서 정답률이 떨어진 결과는 작성 속도와 별개로 결과를 검증할 단계가 필요하다는 근거로 읽는다(추론).

## 연구 사례: 청년 고용의 상대 격차와 채용 경로

Canaries in the Coal Mine의 2026-08-12 개정판은 2026년 6월까지 미국 ADP 급여 자료의 수백만 근로자를 분석했다. AI 노출 직업의 22~25세 고용은 노출이 적은 동년배의 추세를 따랐을 경우보다 19% 낮았다. 19%는 청년 전체의 실업률도, 해당 집단 고용의 절대 감소율도 아니다. 전체 경제의 광범위한 일자리 대체 증거는 확인하지 못했다(2026-11-03 공식 연구 소개 대조).

조정은 주로 청년의 이직이나 해고 증가보다 채용 감소에서, 기본급보다 고용에서 나타났다. 대체 용도로 AI를 쓰는 직업에 감소가 집중됐고, 보완 용도가 중심인 직업은 특히 경력자에서 고용이 유지되거나 늘었다. 이는 직업별 사용 유형과 고용 추세의 관계이며 개별 회사가 특정 용도를 선택했을 때의 인과 효과를 직접 추정한 결과는 아니다.

기술기업과 컴퓨터 직업 제외, 금리와 원격근무 노출 통제에서도 패턴이 남았다. 그러나 교육을 통제하면 약해지고 생성형 AI 이전의 추세 차이도 일부 존재하며, ADP 분석 표본에서 전국 조사보다 패턴이 더 강했다. 연구진은 이를 초기 기술통계 신호로 규정한다. 다른 설명 일부를 배제한 것을 AI의 인과 효과가 확정됐다는 뜻으로 확대하지 않는다.

EBS 11강은 이전 16%와 갱신된 19%를 비교하고, 청년의 명시적 지식이 문서에 덜 남은 경력자의 암묵지보다 대체되기 쉽다는 가설을 제시했다. 이 설명은 연구 기제의 후보이지 연령 그 자체가 역량이나 AI 저항성을 정한다는 증명이 아니다. 같은 강의의 신입 상담원 생산성 30~40% 표현도 위 QJE 게재판의 30%와 이전 작업논문판의 34%를 분리해 읽는다.

한국 자료로는 한국은행 이슈노트 「청년고용 위축, AI 탓인가?」(2026-08-18)가 있다. 국민연금 사업장 가입자 자료 기준으로 2022년 6월부터 2026년 6월까지 청년층 일자리는 28.5만 개 줄었고 그 가운데 26.8만 개(94.0%)가 AI 고노출 업종에서 나왔다. 같은 기간 50대 일자리는 23.0만 개 늘었고 17.3만 개(75.2%)가 고노출 업종이었다. 94%는 기준선과 함께 읽는다. 2022년에 이미 청년층 일자리의 62.4%, 50대의 50.5%가 고노출 업종에 있었다. 저자들은 청년고용 부진을 곧바로 AI의 영향으로 해석하는 데 신중해야 하며 팬데믹 이후 과잉 채용의 정상화와 경력직 중심 채용 같은 요인이 함께 작용했을 수 있다고 적었다. 한국은행의 공식 견해가 아니라 집필자 개인의 견해라고 밝힌 자료다(2026-11-26 원문 대조).

대중 방송에서는 기업이 개발자 신규 채용을 거의 멈췄다거나, 업무 도메인을 아는 경력자가 AI로 직접 코딩하면 신입이 필요 없어진다는 전망이 나온다(2026-11 예능 방송의 뇌과학자, AI 연구자 발언). 이를 읽을 때는 연구가 보인 것과 구분한다. 위 연구가 보인 것은 노출 직업 청년층 고용의 상대 격차와 채용 감소 경로이지 신규 채용의 전면 중단이 아니다. 도메인 경력자가 신입 몫을 대신한다는 설명은 위 암묵지 가설과 같은 계열의 후보 기제이며, 개발 직군에서 검증된 인과는 아니다. 도구 사용법만으로는 차별화가 어렵다는 주장은 판단과 검증 역량이 남는다는 [[Developer-Role-AI-Era|AI 시대 개발자 역할]]의 논지와 겹친다. 초등학생 세대의 취업이 확실히 어렵다는 식의 단정은 근거가 제시되지 않은 예측이다.

## 대체, 보완과 숙련 형성을 함께 평가한다

반복 과업을 자동화해 현재의 비용을 줄이는 선택과 사람이 이전에 못 하던 일을 가능하게 하는 선택은 인력, 품질과 분배에 다른 영향을 줄 수 있다. Turing trap은 사람을 그대로 모방하는 목표에만 집중하면 노동자의 경제적 교섭력과 정치적 영향력이 약해질 수 있다는 경제적 경고다. 모든 자동화가 해롭다거나 보완 도구가 모든 노동자의 임금을 올린다는 보장은 아니다.

대체 가능성은 분석 단위에 따라 크게 달라진다. Frey와 Osborne(2013)은 미국 702개 직업의 컴퓨터화 확률을 추정해 전체 고용의 약 47%가 고위험이라고 보고했고, 2018년에는 이 수치가 기술적으로 자동화할 수 있다는 뜻일 뿐 일자리가 얼마나 빨리 실제로 사라질지는 추정하지 않았다고 밝혔다. 같은 직업 안에서도 사람마다 맡은 과업이 다르다는 점을 반영한 Arntz, Gregory와 Zierahn(2016)의 과업 기반 추정에서 OECD 21개국의 자동화 가능 일자리는 평균 9%(한국 6%, 오스트리아 12%)였고, 저자들은 직업 단위 접근이 위험을 과대 추정할 수 있다고 봤다. 두 숫자 모두 기술적 가능성이며 고용 감소의 예측이 아니다. 직업 이름보다 과업과 실제 결정 과정을 보는 이유는 아래 직무 폐지와 기술적 대체의 구분과 같다.

진입 업무가 사라질 때는 향후 숙련자를 만드는 경로도 따로 설계한다. 채용을 줄이는 단기 효율과 5~10년 뒤 경력 인력의 공급은 다른 문제다. AI를 교육에 쓰더라도 도구를 사용하는 동안의 성과와 도구 없이 할 수 있는 업무를 구분한다. Sal Khan의 EBS 6강이 제시한 운전과 콜센터 자동화 일화도 전환기의 재교육과 사회적 불안정에 관한 문제 제기이며 일반 고용 손실률의 실증 근거로 쓰지 않는다.

평가를 AI 단독 성능에서 사람과 AI의 협업 성과로 넓힐 수 있다. Centaur evaluation은 참여자의 숙련도, 상호작용 인터페이스, 채점과 자원 예산을 명시하고 사람이 AI와 함께 문제를 풀게 한다. 사람 단독, AI 단독, 협업 조건을 같은 과업에서 비교해야 협업의 추가 가치를 알 수 있다. 정답률 외에 사람 시간, 비용, 오류와 이해 가능성도 함께 측정한다. 협업이 우월하다는 결론은 비교 결과로 확인할 대상이다(2026-11-03 Haupt와 Brynjolfsson의 논문 정의 대조).

EBS 12강의 문제 정의 → 실행 → 평가 틀은 위임 범위를 나누는 데 쓸 수 있다. 실행을 맡기기 전에 질문, 성공 조건과 제약을 정하고, 결과를 평가해 필요하면 질문까지 고친다. 사람의 질문과 평가에 비교우위가 커질 것이라는 설명은 역할 설계의 제안이며, 그 두 활동이 영구히 자동화되지 않는다는 예측이나 특정 직군의 고용 보장은 아니다.

## 직무 폐지와 기술적 대체를 구분한다

기업이 더 싼 수단으로 버틸 수 있다고 믿어 인력을 줄이는 결정과, 그 수단이 모든 업무를 같은 품질로 수행하는 것은 다르다. 해고의 원인을 분석할 때 예산, 사업 전망, 위험 감수와 실제 업무 성능을 각각 확인한다. AI를 감원 사유로 내세운 발표를 과잉 채용의 정리, 사업 구조의 통합과 AI를 전제로 한 재설계로 나눠 읽는 사례(Block, 2026)와 미국 감원 사유 집계에서 AI가 차지한 비중은 [[AI-Delayering-and-Layoffs#AI를 핑계로 쓴 감원인가|AI를 내세운 계층 축소와 감원]]에 있다.

2026-10-11 Fable took my jorb 에세이는 마지막 엔지니어의 해고 경험을 전하며, AI가 직무 폐지에 기여한 것과 엔지니어를 완전히 대체한 것을 구분한다. 경영진이 인수합병까지 버틸 수 있다고 판단했다는 해석, 제품 안목과 장기 운영 비용의 한계, 감독 아래 이식 작업의 성과가 함께 나온다. 당사자의 경험과 해석이며 회사 결정의 독립 기록이나 일반 고용률을 입증하지 않는다. 사용자의 경력 사실로 옮기지 않는다.

## 제품 엔지니어링과 AI Product Engineer 공고

구현만 맡는 역할과 책임 범위가 다른 제품 엔지니어링의 조건, We are all Product Engineers now 에세이의 장기 전망이 기대는 두 가정, 국내 AI Product Engineer 공고 세 건의 요건과 경력 표기, 직함의 유래와 규모에 관한 주장의 확인 수준은 [[AI-Work-Output-and-Employment-Product-Engineer|제품 엔지니어링의 조건과 AI Product Engineer 공고]]에 둔다.

## 좋은 소프트웨어가 보이는 방식

AI의 효과가 있다면 기존 제품 개선, 비공개 내부 도구, 개인의 일회성 작업에도 나타날 수 있다. 공개 신규 제품 수만 세면 이런 성과를 놓칠 수 있다. 반대로 보이지 않는 성과가 있을 것이라는 추측도 전체 생산성 향상의 증거가 아니다.

Where is all the new, good software? 에세이는 공개 제품의 부족에 대해 기존 제품 개선, 비공개 도구, 조직의 병목 등 아홉 가지 가설을 제시한다. 각각 가능한 설명이며 검증된 원인 목록이 아니다. 확인하려면 신규 제품 수와 별도로 배포 주기, 사용 완료율과 내부 도구의 실제 사용을 측정한다.

## 체감 역량의 차이를 다루는 법

같은 모델이라도 채팅만 하는 환경과 코드, 실행 도구 및 검증 경로가 있는 환경은 경험이 다르다. 비교할 때 모델 이름 외에 접근 등급, 과제 규모, 기간, 도구와 검증 가능성을 기록한다. 한 분야의 성과를 다른 분야에 자동으로 확대하지 않는다.

개인 추산으로 나눈 AI 사용자의 층을 보급률 통계로 취급하지 않는다. 사용 여부, 유료 접근, 에이전트 활용과 업무 성과는 다른 변수다. 인구 추산의 반올림 수치를 합쳐 남은 비율을 별도 집단으로 해석하거나, 개발자 수에 설문 비율을 곱해 전문 사용자의 규모를 계산하려면 먼저 모집단과 정의가 일치해야 한다.

### 이용 규모를 비교할 때의 분모

아래는 2026-10-26 확인한 공개 자료다. 서로 다른 지표이므로 하나의 사용자 계층표로 합산하지 않는다.

| 지표 | 공개된 수치와 기준 | 비교의 경계 |
| --- | --- | --- |
| 특정 서비스의 주간 이용자 | OpenAI의 2026-10-07 발표: ChatGPT 주간 이용자 12억 명 이상 | 회사 발표 수치이며 무료 이용자만의 수나 전체 생성형 AI 이용자 수가 아님 |
| 세계 생산가능인구의 이용 비율 | Microsoft Global AI Diffusion Q2 2026: 2026년 6월 15~64세의 18.8% | 익명 집계 원격 측정을 운영체제와 기기 점유율, 인터넷 보급률과 인구로 보정한 추정치. 포함하지 못한 도구가 있어 다음 측정에서는 특히 중국 등의 수치가 높아질 수 있다고 설명 |
| 개발자의 에이전트 사용 응답 | Stack Overflow 2025 설문: 에이전트 문항 응답자 31,877명 | 2025-05-29~06-23에 주로 자사 채널에서 모집한 설문. 전체 개발자의 무작위 표본이나 인구 추계가 아님 |
| 한 플랫폼에서 나타난 사용 분야 | Anthropic 2026-03 보고서: 2026-02-05~02-12 표본에서 Claude.ai 대화의 35%가 컴퓨터와 수학 직군 관련 과업 | 사람 수가 아닌 대화 비율이며, 한 회사 플랫폼의 사용 분포 |

서비스 이용자 수가 커도 그 사람들이 같은 모델, 도구와 과업을 경험했다고 볼 수 없다. 반대로 특정 플랫폼에서 코딩 비중이 높아도 모든 직무의 능력이나 생산성 효과가 그 비율로 설명되지는 않는다. 업무 적용에서는 접근 등급과 함께 실제 과업, 검토 비용과 완료 품질을 기록한다(측정 제안).

보급률은 모집단 조사로 따로 확인한다. 과학기술정보통신부와 한국지능정보사회진흥원의 2025 인터넷이용실태조사(2025-10-17~12-12, 전국 22,500가구 방문 면접, 국가승인통계)에서 생성형 AI 서비스 경험률은 44.5%로 전년보다 11.2%p 높았다(2026-03-31 발표, 경험률 분모의 연령 범위는 확인하지 못했다). 경험 여부를 묻는 지표이므로 사용 빈도, 숙련도와 업무 성과는 따로 확인한다.

## 출처

- [코드.. 이제 사람이 못 봐요.. AI 정착 후 생존 경쟁이 되어버린 판교 IT 회사 분위기 — YouTube, 판교 뚜벅쵸](https://www.youtube.com/watch?v=2-CvcwEVhRQ) — 2026-11-22 업로드, 2026-11-23 음성 인식 전사 확인. 05:31~08:03의 업무 강도와 직군 경계에 관한 경험담
- [EBS, 에릭 브린욜프슨, 탄광 속의 카나리아](https://www.ebssw.kr/edc/cultursens/cultursensMvpView.do?alctcrSn=59337&cntntsSn=33478&stepSn=58322&lctreSn=1879176&pageIndex=1) — 넥스트 비전 11강, 2026-11-03 전체 음성 전사 확인
- [EBS, 에릭 브린욜프슨, AGI 시대, 어떻게 살아남을 것인가](https://www.ebssw.kr/edc/cultursens/cultursensMvpView.do?alctcrSn=59337&cntntsSn=33479&stepSn=58322&lctreSn=1879177&pageIndex=1) — 넥스트 비전 12강, 2026-11-03 전체 음성 전사 확인
- [EBS, 살만 칸, 새로운 시대의 역량](https://www.ebssw.kr/edc/cultursens/cultursensMvpView.do?alctcrSn=59337&cntntsSn=33466&stepSn=58322&lctreSn=1879154&pageIndex=1) — 넥스트 비전 6강, 전환기 고용과 재교육 문제 제기
- [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence — Stanford Digital Economy Lab](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) — 2026-08-12 개정판, 2026-11-03 연구 소개의 수치, 채용 경로와 비인과 해석 대조. 원자료 재분석은 하지 않음
- [BOK 이슈노트 제2026-19호, 청년고용 위축, AI 탓인가? 변화하는 경력 사다리와 대응 과제 — 한국은행](https://www.bok.or.kr/fileSrc/portal/8556c4f683b6428d82b8026c525a7fac/1/eac25f02fbe34654ac8216c63e1f2ede.pdf) — 2026-08-18 발간. 2026-11-26 원문에서 기간, 연령별 일자리 증감과 고노출 업종 기여율, 2022년 기준 비중, 해석의 단서 대조
- [The Turing Trap: The Promise & Peril of Human-Like Artificial Intelligence — Stanford Digital Economy Lab, Erik Brynjolfsson](https://digitaleconomy.stanford.edu/publication/the-turing-trap-the-promise-peril-of-human-like-artificial-intelligence/) — 2026-11-03 논지와 적용 범위 대조
- [AI Should Not Be An Imitation Game: Centaur Evaluations — Stanford Digital Economy Lab, Andreas Haupt와 Erik Brynjolfsson](https://digitaleconomy.stanford.edu/publication/ai-should-not-be-an-imitation-game-centaur-evaluations/) — 2025 논문, 2026-11-03 참여자, 인터페이스와 채점의 정의 대조
- [The Future of Employment: How susceptible are jobs to computerisation? — Oxford Martin School, Carl Benedikt Frey와 Michael A. Osborne](https://www.oxfordmartin.ox.ac.uk/publications/the-future-of-employment) — 2013-09-01 작업 논문(Technological Forecasting and Social Change 114권 254~280쪽 게재). 2026-11-24 초록의 702개 직업과 약 47% 대조
- [Automation and the future of work: understanding the numbers — Oxford Martin School](https://www.oxfordmartin.ox.ac.uk/opinion/view/404) — 2018-04-13 저자들의 해설. 2026-11-24 기술적 가능성일 뿐 실제 자동화 규모와 속도의 추정이 아니라는 서술 대조
- [The Risk of Automation for Jobs in OECD Countries: A Comparative Analysis — ZEW, Melanie Arntz, Terry Gregory, Ulrich Zierahn](https://www.zew.de/PU78037) — 2016, OECD Social, Employment and Migration Working Papers 189호. 2026-11-24 초록의 과업 기반 접근, 21개국 평균 9%와 국가별 범위 대조
- [당신의 일자리는 안녕하십니까? — 브런치, sellsecret](https://brunch.co.kr/@sellsecret/2) — 2017-07 발행, 직업별 자동화 확률 연구를 인용한 칼럼. 직업별 순위 수치와 언론 분석의 출처는 대조하지 못해 쓰지 않았다

- [Artificial Intelligence in the Firm: Bottlenecks in Software Production — Fiona Chen and James Stratton](https://fion.ac/jellyfish.pdf) — 2026-08-04 판을 2026-10-16 부분 대조. 같은 주소의 2026-11-19 판(첫 판 2026-01-07)을 2026-11-21 초록, 서론, 표본 조건, 산출, 리뷰, 고용과 결론 절로 대조. 부록 그림과 모형 추정 절차는 읽지 않음
- 사용자 제공 GeekNews 알림(2026-11-19): AI 코딩 에이전트 도입 뒤 코드 작성량과 리뷰 시간에 관한 Harvard 연구. 학습 계기이며 게시물 번호는 확인하지 못했다
- [Fable took my jorb — Cendyne](https://cendyne.dev/posts/2026-10-11-fable-took-my-jorb.html)
- [Where is all the new, good software? — Nate Meyvis](https://www.natemeyvis.com/where-is-all-the-new-good-software/)
- [LLM의 능력에 대한 인식 격차가 커지고 있다 — GeekNews](https://news.hada.io/topic?id=35202) — 소셜 게시물 기반 추산, 원 인구 자료 미확인
- [The state of AI in 2025: Agents, innovation, and transformation — McKinsey & Company](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) — 2025-11 보고서, 2026-10-26 본문 3쪽, Exhibit 1 각주와 About the research 대조
- [Generative AI at Work — The Quarterly Journal of Economics, Erik Brynjolfsson 외](https://academic.oup.com/qje/article/140/2/889/7990658) — 2025-02-04 온라인 게재, 140권 2호 889~942쪽. 2026-10-26 초록과 서론 대조
- [Generative AI at Work — NBER, Erik Brynjolfsson 외](https://www.nber.org/papers/w31161) — 작업 논문 w31161(2023-04 발행, 2023-11 개정), 이전 판본의 초록 수치만 대조
- [Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality — Organization Science, Fabrizio Dell'Acqua 외](https://doi.org/10.1287/orsc.2025.21838) — 2026-03, 37권 2호 403~423쪽. 2026-10-26 Crossref 등록 초록만 대조, 본문과 성과 수준별 수치는 미대조
- [2025년 인터넷이용실태조사 최종보고서 — 한국지능정보사회진흥원](https://nia.or.kr/site/nia_kor/ex/bbs/View.do?bcIdx=29198&cbIdx=99870) — 2026-03-31 게시, 조사 개요와 생성형 AI 서비스 경험률 대조
- [국민 44.5% 생성형 AI 경험, 전년 대비 11.2%p 증가 — KDI 경제정보센터, 과학기술정보통신부](https://eiec.kdi.re.kr/policy/materialView.do?num=278744) — 과학기술정보통신부 2026-03-31 보도자료, 2026-10-26 생성형 AI 경험률 대조
- [YouTube, 조코딩 JoCoding, AI 리터러시 특강 4강: AI 시대, 우리는 무엇을 준비해야 할까?](https://www.youtube.com/watch?v=R1klN8XsPG4) — 2026-10-19, 도입률과 하위 숙련자의 생산성 효과를 다룬 계기. 수치는 위 1차 출처로 대조
- [GPT-6 and Intelligent UI for everyone — OpenAI](https://openai.com/index/gpt-6-for-everyone/) — 2026-10-07, 주간 사용자 12억 명 이상 표현 대조
- [Global AI Diffusion: Q2 2026 Trends and Insights — Microsoft AI Economy Institute](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/09/Microsoft-AI-Diffusion-Report-2026-Q2.pdf) — 2026-09, 측정 정의, 18.8%와 측정에 넣지 못한 도구의 한계 대조
- [2025 Developer Survey: AI — Stack Overflow](https://survey.stackoverflow.co/2025/ai) — AI 에이전트 사용 빈도 문항과 응답자 수 대조
- [2025 Developer Survey: Methodology — Stack Overflow](https://survey.stackoverflow.co/2025/methodology) — 조사 기간 대조
- [Anthropic Economic Index report: Learning curves — Anthropic](https://www.anthropic.com/research/economic-index-march-2026-report) — 2026-03-24, 표본 기간과 Claude.ai 대화 35% 대조
- [99.8%는 아직 진짜 AI를 써보지 못했습니다 — YouTube, 커리어해커 알렉스](https://www.youtube.com/watch?v=5AqT9njBbI0) — 2026-10-20, AI 이용 규모를 비교한 계기. 반영한 지표는 위 1차 출처로 대조
- [유퀴즈 온 더 블럭, AI에게 일자리를 뺏긴 개발자들, 카이스트 교수가 말하는 AI 시대의 취업 현실 — YouTube, tvN D ENT](https://www.youtube.com/watch?v=sfJhIXQ2TRM) — 2026-11-04 방송 클립, 김대식 교수 출연. 신규 채용 중단과 도메인 경력자 대체 전망은 발언으로만 반영하고 위 연구와 구분했다
- [How employment is changing at Anthropic — Anthropic](https://www.anthropic.com/research/employment-at-anthropic) — 2026-10-16, 2026-10-27 커밋 배수, 세션 대기 비율, 주의 병목 서술과 도입자 비교 방법 대조
- [Redesigning source control at Anthropic — Anthropic Engineering](https://www.anthropic.com/engineering/redesigning-source-control) — 2026-10-13 게시, 10-15 갱신. 2026-10-27 병합량, CI 체크아웃, 팀 규모와 기간, 병목 서술 대조
- [How the Claude Code team does code review — claude.dev, Addy Osmani, Morgan Westlee Lunt, Qing Wang](https://claude.dev/blog/solving-code-review-at-anthropic/) — 2026-10-15, 병합 PR과 되돌림 비율을 2026-10-27 대조
- [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents — The GitHub Blog](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) — 2026-10-28 게시, 11-06 갱신. 2026-11-12 에이전트 시작 PR의 비율과 건수, 다중 파일 비율, 2주 내 병합률, 감지 정의와 집계 범위 대조
- [The reverts will continue until morale improves — Peter Eisentraut](https://peter.eisentraut.org/blog/2026/10/09/the-reverts-will-continue-until-morale-improves) — 2026-10-09 개인 회고, 2026-10-27 되돌림 규모와 원인 서술 대조
- [PostgreSQL 19 Beta 4 Released! — PostgreSQL](https://www.postgresql.org/about/news/postgresql-19-beta-4-released-3386/) — 2026-09-24, 되돌린 기능 목록을 2026-10-27 대조
- [How software engineering is changing: a tale of two eras — The Pragmatic Engineer, Neil Kakkar](https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing) — 2026-11-03 에세이, 2026-11-09 PR 배수, 바뀐 운영 방식, 새 병목과 편집자의 단서 대조
- 사용자 제공 GeekNews 알림 요약(2026-10-16~27): Anthropic 신규 기술직 채용의 주니어 비율과 에이전트 작업 시간, [Scion으로 Git 교체](https://news.hada.io/topic?id=35309), [Claude Code 팀의 코드 리뷰 방식](https://news.hada.io/topic?id=35495), [Postgres 19 출시 지연](https://news.hada.io/topic?id=35488). 위 원문으로 대조했다
- [New Workday Research: Companies Are Leaving AI Gains on the Table — Workday Newsroom](https://newsroom.workday.com/2026-01-14-New-Workday-Research-Companies-Are-Leaving-AI-Gains-on-the-Table) — 2026-01-14 보도자료, 2026-11-17 재작업 비중, 순이익을 얻는 직원 비율, 절감 시간 분포, 역할 갱신 비율과 조사 개요 대조

## 관련 문서

- [[AI-Work-Output-and-Employment-Product-Engineer|제품 엔지니어링의 조건과 AI Product Engineer 공고]] — 제품 엔지니어링의 책임 범위, 국내 공고 세 건의 요건과 경력 표기
- [[General-Purpose-Technology-Productivity|범용 기술의 생산성 지연과 J커브]]
- [[AI-Tutoring-and-Mastery-Learning|AI 튜터링과 완전학습]]
- [[Developer-Role-AI-Era|AI 시대 개발자 역할]]
- [[AI-Delayering-and-Layoffs|AI를 내세운 계층 축소와 감원]] — AI 사유 감원 발표의 근거 구분과 1인당 지표의 분모 효과
- [[Software-Productivity-Measurement|소프트웨어 생산성 측정]]
- [[AI-Code-Delegation-Review|AI 구현 위임과 코드 리뷰]]
- [[AI-Slop-Quality-Gate|AI 산출물의 품질 경계]]
- [[Citizen-Development-AI|AI 시민 개발]]
- [[Server-Centric-Version-Control|서버 중심 버전 관리]] — 에이전트 규모의 병합과 체크아웃
- [[Code-Review-AI-Agent-Operations|에이전트 시대 코드 리뷰 운영]]
