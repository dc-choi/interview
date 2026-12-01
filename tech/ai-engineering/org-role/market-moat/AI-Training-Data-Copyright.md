---
tags: [ai, copyright, training-data, litigation, fair-use, data-provenance]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["AI Training Data Copyright Litigation", "AI 학습 데이터 저작권 소송", "섀도 라이브러리와 AI 학습", "Shadow Library Training Data", "학습 데이터 출처 관리"]
---

# AI 학습 데이터 저작권 소송 — 학습, 취득, 배포를 나눠 읽는다

AI 학습 데이터를 둘러싼 저작권 분쟁은 한 덩어리의 질문이 아니다. 저작물로 모델을 학습시키는 복제가 허용되는가, 그 저작물을 어디서 어떻게 얻었는가, 얻은 사본을 남에게 넘겼는가는 서로 다른 쟁점이고, 미국 법원의 판단도 이 층에 따라 갈려 왔다. 학습이 공정 이용으로 인정돼도 해적판 취득이나 배포의 책임은 따로 남을 수 있다. 데이터 출처 관리가 법무 문서의 문제가 아니라 엔지니어링 기록의 문제가 되는 이유다.

이 문서는 미국 연방법원 사건만 다룬다. 국내 저작권법의 공정이용 조항과 텍스트, 데이터 마이닝 예외 논의는 다루지 않았다.

## 세 층으로 나눈 쟁점

| 층 | 묻는 것 | 지금까지의 판단 예 | 남는 확인 사항 |
|---|---|---|---|
| 학습 | 학습을 위한 복제가 공정 이용인가 | 2025-06 Anthropic 사건과 Meta 사건에서 생성형 모델의 학습 목적 이용을 공정 이용으로 봤다. 반면 Thomson Reuters v. Ross Intelligence(D. Del., 2025-02)는 경쟁 제품을 만드는 비생성형 AI 학습에 공정 이용을 인정하지 않았고 3순회 항소법원에 중간 항소로 올라갔다(판결문 미대조) | 모델 출력이 원작을 대신하는지, 비슷한 글이 쏟아져 원작 시장을 묽게 만드는지(시장 희석)에 대한 증거 |
| 취득 | 학습용 사본을 어디서 얻었는가 | Anthropic 사건은 해적판으로 영구적인 범용 중앙 도서관을 만든 일을 공정 이용으로 보지 않았다. Meta 사건은 섀도 라이브러리 사용이 악의와 관련될 수 있다고 하면서도 그 사건의 결론은 바꾸지 않았다 | 데이터셋마다 출처, 취득 경로와 권리 상태 |
| 배포 | 얻은 사본을 남에게 넘겼는가 | Meta 사건의 공정 이용 판단은 토렌트 배포 청구를 다루지 않았다. NVIDIA 사건은 2026-11 토렌트 업로드와 협력사 제공을 소장에 더했다 | 다운로드 도구의 업로드 설정, 제3자에게 넘긴 데이터의 범위 |

섀도 라이브러리는 저작권과 무관하게 책과 논문을 무료로 내려받게 하는 온라인 저장소를 말한다. LibGen, Z-Library, Sci-Hub과 이들을 모아 둔 Anna's Archive가 이 분야의 소장과 보도에 자주 등장한다.

## 판단 사례

### Anthropic 사건: 학습은 공정 이용, 해적판 도서관은 아니었다

Bartz v. Anthropic에서 William Alsup 판사는 2025-06(보도 기준) 저작물로 AI 모델을 학습시키는 일을 공정 이용으로 봤다. 사서 스캔한 책은 문제 삼지 않았지만, 해적 사이트(LibGen, Pirate Library Mirror)에서 내려받아 보관한 책으로 영구적인 중앙 도서관을 만든 일은 공정 이용이 아니라며 재판으로 넘길 수 있다고 했다. Anthropic은 재판 대신 합의를 택했고, 저작물당 약 3,000달러, 약 50만 건 규모의 15억 달러 합의는 Alsup 판사가 퇴임한 뒤 Araceli Martínez-Olguín 판사가 2026-07-20 최종 승인했다(보도 기준). 합의로 끝나 항소심 판단이 없으므로 이 결론은 한 지방법원의 판단에 머문다.

### Meta 사건: 시장 희석 증거가 없어 공정 이용, 배포 청구는 남았다

Kadrey v. Meta Platforms(N.D. Cal. 2025, Vince Chhabria 판사)에서 원고는 섀도 라이브러리에서 토렌트로 받은 책 데이터로 Llama를 학습시킨 것을 문제 삼은 작가 13명이었다. 법원은 학습 목적의 이용이 매우 변형적이라고 보고, 섀도 라이브러리 사용은 악의와 관련될 수 있지만 이 사건의 결론을 바꾸지는 않는다고 했다. 시장 영향에서는 Llama가 원작을 의미 있는 분량으로 출력하지 않아 직접 대체가 없고, 학습용 라이선스 시장을 원고가 독점할 권리도 없다고 봤다. 경쟁하는 비침해 글이 쏟아져 원작 시장을 묽게 만드는 간접 대체(시장 희석)는 이런 분쟁에서 매우 중요한 논점이 될 수 있다고 하면서도 이 사건에서는 증거가 부족했다며 Meta의 공정 이용 항변을 받아들였다(미국 저작권청 판례 요약 기준). 같은 판단은 토렌트로 책을 배포했다는 청구를 다루지 않아 그 쟁점은 남았다. Meta 엔지니어가 시딩을 막는 스크립트를 썼지만 다운로드 중 업로드가 일어나는 리칭 단계까지는 막지 못한 것으로 보인다는 증거가 있다는 보도도 있다(1차 기록 미대조).

### NVIDIA 사건: 2026-11 수정 소장에 더해진 토렌트 업로드와 협력사 제공

Nazemian v. NVIDIA(N.D. Cal., 4:24-cv-01454-JST, Jon S. Tigar 판사)는 2024-03 초 제기된 집단소송으로(정확한 제기일은 도켓 미대조), 처음에는 The Pile에 포함된 Books3 데이터셋 사용을 문제 삼았다. 법원은 2026-11-23 원고의 일정 변경과 두 번째 수정 소장 제출을 허가했고, 원고는 이튿날 두 번째 통합 수정 소장을 냈다. 아래는 소장의 주장이며 법원이 사실로 인정한 것이 아니다.

- **토렌트 업로드:** NVIDIA가 Anna's Archive, LibGen과 다른 섀도 라이브러리에서 명령줄 다운로드 도구 aria2c와 토렌트를 대신 받아 주는 클라우드 서비스 put.io로 책을 내려받았다. BitTorrent에서는 설정에 따라 내려받는 동안에도 받은 조각을 다른 사용자에게 올리게 되는데, NVIDIA는 다운로드가 끝나기 전 조각을 업로드했고 시딩을 일부 제한했을 뿐 완전히 막지 않았다는 주장이다. 원고의 책이 내려받은 자료에 들어 있었다는 점은 단정하지만, 그 책이 실제로 업로드됐다는 부분은 원고가 직접 확인한 사실이 아니라 정보와 믿음(information and belief)에 근거한 주장이다.
- **협력사 제공:** Adobe와의 PDF Extraction Project에는 일부를 섀도 라이브러리에서 확보한 2억 5천만 페이지가 들어갔다는 주장이다. 소장이 인용한 목적은 PDF에서 토큰을 뽑아 차별화된 모델을 만들고 NeMo 파이프라인에 PDF 추출을 넣는 것이었고, Adobe는 Document Cloud 제품(Acrobat)에 NVIDIA의 언어 모델을 쓰기로 했다고 적는다. Cohere, Imbue와의 협력에도 기본 학습 데이터 공유와 섀도 라이브러리 책 제공이 포함됐다고 한다. 원고의 책이 세 회사에 실제로 넘어갔다는 부분도 정보와 믿음에 근거한다.
- **청구:** 직접 침해, 기여 침해와 대위 침해다.

허가 명령에서 확인되는 사실은 범위가 좁다. 원고는 2026-05-20 NVIDIA의 보충 답변으로 aria2c와 put.io 사용을 알았고, 2026-06-19 제출된 코드로 업로드를 끄지 않았다고 판단했다. aria2c와 put.io가 데이터를 올리는지는 설정에 달려 있다는 데 양측이 동의했다. 법원은 추가 증거개시가 공정 이용 항변에 필요한 증거개시와 겹칠 것이라고 보면서, 피고가 작품을 어떻게 썼는지(상업 목적으로 배포했는지까지)가 공정 이용 항변과 관련될 것이라는 같은 법원의 다른 사건 판시를 인용했다. NVIDIA의 답변 기한이 12월이라는 것은 보도 기준이다.

## 엔지니어링과 사업 판단에 옮기는 질문

아래는 위 사건들에서 끌어낸 적용 제안이며 법률 자문이 아니다.

- **데이터셋 출처 기록:** 데이터셋마다 출처, 취득 경로, 권리 상태와 수집에 쓴 도구를 남겼는가. 공개 데이터셋이라도 구성 요소의 출처를 확인했는가. Books3처럼 큰 공개 데이터셋 안에 섀도 라이브러리 유래 자료가 섞인 사례가 있다.
- **도구 설정도 증거가 된다:** P2P 프로토콜은 내려받는 동안의 업로드가 기본 동작일 수 있다. 시딩만 막는 설정과 업로드 자체를 끄는 설정은 다르며, 어떤 설정으로 돌렸는지가 코드와 로그로 남는다.
- **넘기는 데이터의 권리:** 협력사와 학습 데이터를 주고받는 계약이 그 데이터의 권리 상태와 맞는가. 학습이 허용돼도 사본을 넘기는 일은 배포의 문제로 따로 다뤄질 수 있다.
- **판결을 읽는 법:** 공정 이용 판단은 사건마다 제출된 증거(특히 시장 희석)에 따라 갈린 지방법원의 결론이고, 합의는 선례가 아니다. 소장의 주장, 법원의 허가 명령과 판결을 구분해 읽는다.

## 한계

- 미국 지방법원 단계의 사건이고 항소심 판단은 없다. 이 문서의 시점(2026-12-01) 이후 판결과 합의로 바뀔 수 있다.
- Bartz 사건의 학습과 취득 판단, Anthropic 합의의 금액과 승인 경과, Meta 사건의 배포 청구가 남았다는 점(2차 정리 기준, 판결문 미대조), Meta 사건의 시딩 방지 스크립트, NVIDIA의 답변 기한은 보도로만 확인했다.
- NVIDIA 사건은 소장과 허가 명령만 읽었고 NVIDIA의 답변서와 이전 판결문은 보지 않았다.

## 출처

- [Nazemian v. NVIDIA, Order on Motion to Modify the Scheduling Order and for Leave to Amend and Motions for Relief from Nondispositive Order of Magistrate Judge — N.D. Cal., Case No. 4:24-cv-01454-JST, ECF No. 496](https://torrentfreak.com/images/nazemian-nvidia-leave.pdf) — 2026-11-23 발령. TorrentFreak이 올린 사본으로 2026-12-01 허가 범위, 원고가 도구와 코드를 알게 된 날짜, 설정 의존에 대한 양측 합의, 공정 이용 관련 인용과 7일 제출 기한 확인
- [Nazemian v. NVIDIA, Second Consolidated Amended Complaint — N.D. Cal., Case No. 4:24-cv-01454-JST, ECF No. 499](https://torrentfreak.com/images/nazemian-nvidia-sac.pdf) — 2026-11-24 제출. 같은 경로의 사본으로 2026-12-01 토렌트 업로드와 시딩 주장, 정보와 믿음에 근거한 부분, PDF Extraction Project와 Cohere, Imbue 주장, 세 청구 확인
- [NVIDIA Seeded Pirated Books and Shared Them With Adobe, Authors Allege — TorrentFreak, Ernesto Van der Sar](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) — 2026-11-25 보도. 법원 문서의 출처, Meta 사건과의 비교, 답변 기한
- [Kadrey v. Meta Platforms, Inc., 788 F. Supp. 3d 1026 (N.D. Cal. 2025) — U.S. Copyright Office Fair Use Index](https://www.copyright.gov/fair-use/summaries/Kadrey-v-Meta-Platforms-Inc-788-F-Supp-3d-1028-ND-Cal-2025.pdf) — 미국 저작권청의 판례 요약. 2026-12-01 사실관계, 네 요소의 판단과 시장 희석 논점 확인. 판결문 원문은 보지 않았고, 배포 청구가 남았다는 점은 Authors Guild와 법률 회사 정리 기준
- [Anthropic's landmark $1.5B copyright settlement is approved — TechCrunch, Kirsten Korosec](https://techcrunch.com/2026/07/20/anthropics-landmark-1-5b-copyright-settlement-is-approved/) — 2026-07-20 보도. 최종 승인 판사, 합의 규모, 해적 사이트 출처, Alsup 판사의 학습과 취득 판단, 선례가 되지 않는다는 점
- [NVIDIA 저작권 소송에 불법 복제 도서의 토렌트 배포와 Adobe 제공 의혹 추가 — GeekNews](https://news.hada.io/topic?id=38077) — 학습 계기

## 관련 문서

- [[AI-Market-and-Moat|AI 시장 구도와 해자]]
- [[Data-Flywheel-Moat|데이터 플라이휠과 제품 해자]] — 데이터 자체보다 합법적인 접근 권한과 권리 거버넌스가 해자의 조건이라는 점
- [[AI-Frontier-Regulation-Debate|프론티어 AI 규제 논쟁]]
- [[Open-Source-License-Review|오픈소스 라이선스 검토]] — 오픈 웨이트와 라이선스 조건의 확인
- [[Competitive-Analysis|경쟁사 분석]] — 국내 저작권법의 보호 대상(표현과 아이디어의 구분)
- [[Agent-Reverse-Engineering|에이전트 역공학]] — 국내 저작권법의 프로그램코드역분석 요건
