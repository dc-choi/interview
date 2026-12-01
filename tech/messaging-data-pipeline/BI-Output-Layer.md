---
tags: [data-infrastructure, bi, dashboard, embedded-analytics, semantic-layer, power-bi, looker, streamlit]
status: done
verified_at: 2026-12-01
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["BI Output Layer", "Business Intelligence", "BI 도구", "대시보드 도구", "Embedded Analytics", "임베디드 애널리틱스", "Augmented Analytics", "Import와 DirectQuery"]
---

# BI와 분석 결과의 활용: 대시보드, 고객용 분석, 분석 앱과 자연어 질문

웨어하우스, 쿼리 엔진이나 분석 DB가 답을 계산할 수 있게 된 다음에는 그 결과를 누가 어떤 화면에서 쓸지 정해야 한다. 분석가가 SQL을 돌려 결과를 전달하는 방식만으로는 회사의 질문을 다 받지 못한다. BI(Business Intelligence)는 회사의 데이터를 분석해 업무 판단에 쓰도록 돕는 도구와 활동이고, 데이터 인프라 지도의 Output 영역은 결과를 쓰는 방식을 넷으로 나눈다.

| 방식 | 쓰는 사람 | 대표 제품 | 먼저 정할 것 |
|---|---|---|---|
| 사내 대시보드(Dashboards) | 직원과 분석가 | Tableau, Power BI, Looker, Mode, Apache Superset, Metabase | 공통 지표 정의와 갱신 주기 |
| 고객용 분석(Embedded Analytics) | 우리 서비스에 로그인한 고객 | Sisense, Looker 임베딩, Cube와 자체 차트 | 고객별 행 권한과 응답 속도 |
| 분석 앱(App Frameworks) | 특정 업무를 하는 사용자 | Streamlit, Plotly Dash | 입력의 저장과 권한, 유지보수 주체 |
| 자연어 질문(Augmented Analytics) | SQL을 모르는 사용자 | ThoughtSpot | 질문이 가리킬 지표 정의와 답의 검토 |

기능이 겹치는 제품도 있다. 어느 방식이든 저장된 데이터와 사람의 질문을 잇는 역할은 같고, 화면이 여럿이 되면 같은 질문에 같은 숫자가 나오게 하는 일이 먼저 문제가 된다([[Metric-Definition|지표 정의서]]). 저장과 계산 계층의 지도는 [[Data-Infrastructure-Layers|데이터 인프라의 계층과 계약]], 분석 인프라 안에서 BI의 위치는 [[Data-Infrastructure-Workloads|분석과 머신러닝의 데이터 인프라]]를 따른다.

## 대시보드 제품의 초점

담당자가 캠페인을 고르면 상품별 주문이 나오고, 기간을 바꾸면 지난주와 비교되며, 막대를 누르면 포함된 고객과 주문이 보이는 것이 BI 화면의 기본이다. SQL을 매번 고쳐 달라고 요청하는 대신 화면에서 질문을 바꾼다. 아래 제품 설명은 2026-12-01 각 공식 문서와 저장소 기준이다.

- **Tableau:** 필드를 화면에 끌어 놓고 차트 형태를 바꿔 가며 시각적으로 탐색하고, 결과를 대시보드로 공유한다. 추출(extract)은 원본과 따로 저장한 데이터의 부분집합으로 조회를 빠르게 하며, 전체 또는 증분 새로 고침을 해야 원본의 변경이 반영된다.
- **Power BI:** 테이블의 관계와 계산을 시맨틱 모델에 정의하고 그 위에서 보고서를 만든다. Excel 통합 문서로도 모델을 만들 수 있다. DAX는 Analysis Services, Power BI와 Excel Power Pivot의 수식 언어로 측정값, 계산 열, 계산 테이블과 행 수준 보안에 쓴다. 이미 게시한 모델에 live connection으로 붙으면 여러 보고서가 같은 모델을 다시 쓴다.
- **Looker:** LookML로 차원, 집계, 계산과 테이블 관계를 정의하면 Looker가 그 모델로 SQL을 만들어 데이터베이스에 질의한다. SQL 식을 한곳에 한 번 쓰고 재사용하며, LookML 프로젝트는 보통 Git으로 버전을 관리한다.
- **Mode:** SQL, R, Python과 시각화를 이어 분석하고 보고서로 공유한다. Mode 홈페이지는 ThoughtSpot의 Mode 인수를 알린다.
- **Apache Superset(Apache-2.0):** 코드 없이 차트를 만드는 화면, 웹 SQL 편집기, 차원과 지표를 정의하는 가벼운 시맨틱 레이어와 캐싱 계층을 제공한다.
- **Metabase:** 그래픽 질의 편집기와 SQL 편집기 두 방식으로 질문을 만든다.

시각적 탐색, 모델을 만들어 보고서로 공유하는 일, 정해진 항목을 골라 묻는 일 가운데 어디에 무게를 두는지가 다르다. 정의를 BI 모델 안에 둘지 도구 밖의 계층에 둘지는 [[Semantic-Layer#BI 제품의 모델과 도구 밖의 계층|BI 제품의 모델과 도구 밖의 계층]]에서 다룬다.

## 화면이 어느 데이터를 읽는가

모델과 지표를 정했다면 화면이 실제로 어떤 데이터를 읽는지 본다. 연결 방식에 따라 속도와 갱신 방법이 달라진다. 아래는 Microsoft Learn(2026-09-16 갱신본)을 2026-12-01 대조한 Power BI의 두 방식이다.

| 방식 | 동작 | 최신성과 부하 |
|---|---|---|
| Import | 쿼리가 정한 데이터를 시맨틱 모델의 메모리 캐시에 올리고 화면은 캐시만 읽는다 | 새로 고침 전에는 원본 변경이 보이지 않는다. 예약 새로 고침은 Pro가 하루 최대 8회, Premium과 PPU가 하루 최대 48회다 |
| DirectQuery | 데이터를 가져오지 않고 시각화마다 원본에 질의한다 | 응답이 원본 성능에 달리고 사용자 조작마다 질의가 생긴다. 중간 결과 100만 행 제한과 서비스의 질의당 4분 제한이 있다 |

- DirectQuery도 시각화, 타일과 결과 캐시 때문에 새로 고침 전까지 이전 결과를 보여 줄 수 있고, 한 페이지의 시각화가 서로 다른 시각에 실행돼 시점이 어긋날 수 있다.
- DirectQuery 대시보드 타일은 예약 갱신(기본 1시간, 15분에서 주 단위까지)으로 결과를 캐시하며, 행 수준 보안이 있으면 사용자마다 따로 질의한다. 타일 수, 사용자 수와 갱신 빈도를 곱한 만큼 원본 부하가 생긴다.
- 문서는 Import를 기본으로 권하고, 지연이나 크기 제약이 있을 때 hybrid table, Direct Lake, 집계 테이블과 composite model을 DirectQuery보다 먼저 검토하라고 한다. 게시 뒤의 gateway와 자격 증명은 [[Palantir-Power-BI-Publication|Power BI 연결과 게시의 identity]]에 있다.

Kafka와 Flink가 새 기록을 처리해 ClickHouse에 넣었어도 대시보드가 어제 가져온 복사본을 읽으면 최신 숫자는 나오지 않는다. 앞 단계의 처리 주기와 BI의 갱신 주기를 함께 맞추고([[Realtime-Analytics-Pipeline|실시간 분석 파이프라인]]), 숫자 옆에 어느 시점까지 반영했는지와 집계 중인지 마감했는지를 보여 준다. 아직 도착하지 않은 클릭이 있으면 오늘 수치는 나중에 바뀔 수 있다.

## 고객용 분석: 화면, 지표 계층과 계산 DB를 나눈다

광고주가 우리 서비스에 로그인해 자기 캠페인의 성과를 보게 하는 것처럼, 제품 안에 분석 화면을 넣는 것이 임베디드 애널리틱스다. 사용자는 별도 BI 화면으로 옮겨 가지 않는다. 2026-12-01 각 공식 문서 기준이다.

- **완성된 화면을 넣는 방식:** Looker의 signed embedding은 우리 애플리케이션이 사용자를 인증하고, 사용자 ID, 권한과 속성을 비밀 키로 서명한 URL로 iframe에 Looker 콘텐츠를 띄운다. 사용자가 Looker에 직접 로그인하는 private embedding과 구분하며, Looker(Google Cloud core)에서는 Embed edition이 필요하다. Sisense는 SDK(Compose SDK)와 API로 제품 안에 분석을 넣는 임베디드 분석 플랫폼을 내세운다.
- **지표만 받아 화면을 직접 만드는 방식:** Cube는 오픈소스 시맨틱 레이어 위에서 Postgres 호환 SQL, REST와 GraphQL API로 지표를 내준다. 사전 집계(pre-aggregation)를 백그라운드에서 갱신해 두고 맞는 질의를 그쪽으로 보내며, 접근 제어를 시맨틱 레이어에서 실행해 모든 소비자에게 같은 정책을 적용한다.

화면 뒤에는 ClickHouse 같은 분석 DB를 둘 수 있다. 계산과 조회를 맡는 DB, 지표를 내주는 계층, 고객이 보는 화면의 역할을 나눠 본다. 고객마다 자기 데이터만 보게 하는 권한은 질의가 실행되는 계층에서 강제한다. Looker 가이드의 예에서는 사용자 속성(예: 브랜드)을 서명 URL에 넣고 Explore의 `access_filter`로 행을 제한하며, 대시보드 필터는 결과를 좁히는 용도이고 접근은 사용자 속성이 정한다고 구분한다. URL에 미리 채운 필터 값을 고객 분리의 수단으로 쓰지 않는다(보안 판단은 이 문서의 해석).

## 코드로 만드는 분석 앱

정해진 대시보드를 고르는 대신 Python 코드로 필요한 분석 앱을 만들 수 있다. 캠페인을 고르면 주문 내역을 조회하고, 비교 기간을 바꾸면 차트를 다시 그리며, 업무에 맞는 입력과 계산을 더한다. 표와 차트만 배치한 보고서보다 사용자가 조작하며 특정 일을 끝내야 하는 화면에 맞는다.

- **Streamlit(Apache-2.0, 1.67.0 문서 기준):** `st.Page`와 `st.navigation`으로 여러 페이지를 둔다. `st.data_editor`는 표 형태로 데이터를 고치게 하고 고친 데이터를 돌려주지만 저장은 앱이 직접 한다. `st.login`, `st.user`, `st.logout`으로 Google, Microsoft Entra ID, Okta, Auth0 같은 OIDC 공급자의 로그인을 붙이며, 문서는 OIDC가 인증이지 권한 부여가 아니라고 밝힌다. 로그아웃하지 않은 사용자의 신원 쿠키는 30일 뒤 만료되고 이 기간은 바꿀 수 없다.
- **Plotly Dash(MIT):** Plotly.js, React와 Flask 위에서 드롭다운, 슬라이더와 그래프를 Python 분석 코드에 callback으로 잇는다.

캠페인 실적을 본 뒤 같은 앱에서 다음 달 광고 예산을 240만 원에서 320만 원으로 고쳐 저장하는 화면이라면, 누가 어떤 예산을 바꿀 수 있는지와 바뀐 값을 어디에 남길지를 앱이 따로 정해야 한다(적용 판단). BI 기능을 설정해 보고서를 만들지 코드로 업무 앱을 만들지의 차이는 화면 모양보다 누가 어떤 방식으로 만들고 유지하는지에 있다.

## 자연어 질문과 AI가 만드는 화면

ThoughtSpot의 Spotter는 필터와 항목을 고르는 대신 이번 달 키보드 광고의 매출을 보여 달라는 식으로 물어 데이터를 분석하게 하고, 그 아래에 데이터 모델과 시맨틱 레이어(SpotterModel, Spotter semantics)를 둔다. 질문을 말로 바꿔도 환불과 날짜 기준이 정해져 있지 않으면 같은 문제가 생긴다. AI가 묻든 사람이 묻든 지표의 의미가 먼저다.

화면을 만드는 방법도 바뀌고 있다. 기존 dbt 모델과 웨어하우스의 접근 권한을 쓰면서 AI가 만든 HTML을 사내 대시보드로 쓰는 사례와 그 실행 경계는 [[Agent-Data-Analysis-Workflow#생성형 대시보드는 작성 코드를 신뢰하지 않는 실행 경계에 둔다|생성형 대시보드의 실행 경계]]에 있다. 질문하고 탐색하는 제품과 화면 제작을 AI가 돕는 경우는 구분한다. 화면 만들기가 쉬워져도 어떤 숫자를 보여 줄지와 누가 볼 수 있는지는 계속 관리해야 한다.

## 고를 때 확인할 것

- 누가 쓰고 어떤 일을 하는가: 직원의 보고서, 고객의 서비스 화면, 특정 업무 앱, SQL을 모르는 사람의 질문.
- 지표 정의를 어디에 두는가: 한 BI 제품의 모델 안인가, 여러 화면이 함께 쓰는 계층인가.
- 화면이 복사본을 읽는가 원본에 묻는가, 갱신 주기가 앞 단계의 처리 주기와 맞는가.
- 질의가 보는 사람의 권한으로 실행되는가, 고객별 행 제한은 어디서 강제되는가.
- 숫자 옆에 반영 시점과 잠정 또는 확정 상태를 보여 주는가.

## 확인 범위

2026-11-26 공개된 GeekCast 시즌2 EP07의 11분 45초 영상에서 사람이 단 한국어 자막 전체를 2026-12-01 읽었다. 네 가지 활용 방식, 같은 숫자를 위한 정의, 연결 방식, 고객용 분석과 분석 앱, 자연어 질문의 구성은 영상을 따랐고 제품 동작은 위 공식 문서와 저장소로 대조했다. Power BI의 새로 고침 횟수, 타일 갱신과 질의 제한, Looker의 행 분리, Streamlit의 인증 한계는 영상에 없는 내용을 공식 문서에서 더했다. Tableau의 탐색 강점과 Mode의 인수는 제품 소개 수준으로만 확인했고 Sisense와 ThoughtSpot은 공식 사이트와 문서 첫 화면의 설명만 확인했다. 제품을 설치하거나 실제 데이터로 질의해 보지 않았고 가격과 라이선스 조건은 대조하지 않았다. 다음 편 예고인 데이터 품질과 계보, 카탈로그와 권한은 추가 학습 후보다.

## 출처

- [GeekCast, 최신 데이터 인프라 이해하기 시즌2, EP07 BI와 지표 정의: Tableau, Power BI, Looker로 같은 숫자 읽기](https://www.youtube.com/watch?v=YcaYuReFKwE) — 2026-11-26 공개, 2026-12-01 한국어 수동 자막 전체 확인
- [Microsoft Learn, DirectQuery in Power BI](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about) — 2026-09-16 갱신본, Import와 DirectQuery의 동작, 새로 고침 횟수와 질의 제한
- [Microsoft Learn, Semantic models in the Power BI service](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand)
- [Microsoft Learn, DAX overview](https://learn.microsoft.com/en-us/dax/dax-overview)
- [Tableau Help, Extract Your Data](https://help.tableau.com/current/pro/desktop/en-us/extracting_data.htm)
- [Looker, Introduction to LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml)
- [Looker, Signed embedding](https://docs.cloud.google.com/looker/docs/signed-embedding)
- [Looker, Implementing row-level segmentation for embedded Looker content](https://docs.cloud.google.com/looker/docs/implementing-row-level-segmentation-in-embeds)
- [Cube, Introduction](https://docs.cube.dev/docs/introduction)
- [Sisense 홈페이지 — Sisense](https://www.sisense.com/) — 2026-12-01 임베디드 분석과 Compose SDK 설명만 확인
- [Apache Superset README — apache](https://github.com/apache/superset)
- [Metabase, Questions](https://www.metabase.com/docs/latest/questions/introduction)
- [Mode 홈페이지 — Mode](https://mode.com/) — 2026-12-01 제품 설명과 ThoughtSpot 인수 안내 확인
- [Streamlit, Overview of multipage apps](https://docs.streamlit.io/develop/concepts/multipage-apps/overview)
- [Streamlit, st.data_editor](https://docs.streamlit.io/develop/api-reference/data/st.data_editor) — 1.67.0 문서
- [Streamlit, User authentication and information](https://docs.streamlit.io/develop/concepts/connections/authentication)
- [Dash README — plotly](https://github.com/plotly/dash)
- [ThoughtSpot, ThoughtSpot Cloud Documentation](https://docs.thoughtspot.com/cloud/latest/) — 2026-12-01 Spotter와 SpotterModel 설명만 확인

## 관련 문서

- [[Metric-Definition|지표 정의서]] — 세는 대상, 행의 단위, 기준 날짜, 환불과 귀속 기준
- [[Semantic-Layer|시맨틱 레이어]]
- [[Realtime-Analytics-Pipeline|실시간 분석 파이프라인]]
- [[Data-Infrastructure-Workloads|분석과 머신러닝의 데이터 인프라]]
- [[Data-Infrastructure-Layers|데이터 인프라의 계층과 계약]]
- [[Agent-Data-Analysis-Workflow|에이전트 데이터 분석과 보고서의 실행 경계]]
- [[Palantir-Power-BI-Publication|Power BI 연결과 게시의 identity]]
- [[Query-Engine-Execution|쿼리 엔진]]
- [[ClickHouse|ClickHouse]]
