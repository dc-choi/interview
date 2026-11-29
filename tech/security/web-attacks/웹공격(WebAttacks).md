---
tags: [security, web-attacks]
status: index
category: "Security - 웹 공격"
aliases: ["Web Attacks"]
---

# 웹 공격(Web Attacks)

CORS, CSRF, XSS, SQL Injection, Command Injection, 파일 업로드, IDOR, SSRF — 웹 기반 공격과 방어.

## 목차

- [x] [[Archive-Parser-Differentials|아카이브 파서 해석 차이]] — 검사/설치 결과 불일치, tar 상태와 형식 계열 고정
- [x] [[JSON-Parser-Differentials|JSON 파서 해석 차이]] — 중복 이름과 대소문자 매칭, CouchDB 권한 상승 사례, Go encoding/json v1과 v2의 기본값과 마이그레이션

- [x] [[Compressed-Input-Decoder-Security|압축 입력 디코더 보안]] — Brotli의 내장 사본, 도달 가능성, 상류 수정과 실제 재배포의 구분
- [x] [[Regex-Engine-Attack-Surface|정규식 엔진의 공격면]] — ReDoS와 엔진 메모리 손상의 구분, 사용자 문자열이 패턴이 되는 경로와 리터럴 대안, Ruby 정규식과 대소문자 변환 결함 7건, CVE 없이 GHSA로 나온 런타임 권고
- [[Signed-Payload-Deserialization|서명된 페이로드 역직렬화]] — 세션 서명과 pickle의 신뢰 경계
- [x] [[CORS|CORS]]
- [x] [[CSRF|CSRF Protection]]
- [x] [[XSS|XSS (Stored/Reflected/DOM, 컨텍스트별 인코딩, CSP, HttpOnly 한계)]]
- [x] [[SQL-Injection|SQL Injection (유형, 주석을 이용한 로그인 우회, prepared statement, TypeORM 바인딩)]]
- [x] [[Command-Injection|Command Injection (셸 없는 인자 배열, 허용 목록, 인자 인젝션과 --)]]
- [x] [[File-Upload-Security|파일 업로드 보안 (웹셸, 확장자 허용 목록, 시그니처 한계, 서버 생성 파일명, 별도 도메인 제공)]]
- [x] [[Security-Headers|Security Headers (CSP, HSTS, X-Frame-Options, Helmet)]]
- [x] [[Business-Logic-Vulnerabilities|비즈니스 로직 취약점 (클라이언트 값 신뢰, 음수 수량, 할인 조건 변경, 쿠폰 limit overrun, 결제 성공 리다이렉트와 승인 API, 배포 전 점검 질문)]]
- [x] [[IDOR|IDOR / Broken Access Control (부적절한 인가, 인증 vs 인가, 소유 조건 조회와 404 응답)]]
- [x] [[SSRF|SSRF (서버 측 요청 위조, 클라우드 메타데이터, 화이트리스트)]]
- [x] [[Third-Party-Script-Compromise|서드파티 스크립트 침해 (페이지 권한으로 실행되는 외부 코드, CSP 허용 목록과 SRI, 버전 고정, 샌드박스 iframe의 경계, 공급자 설정 코드 주입과 결제 입력의 교차 출처 분리, 데스크톱 런처가 받는 CDN 스크립트 변조)]]
- [x] [[Capability-URL-Exposure|공유 링크(Capability URL)의 노출 경로 (Referer와 로그, 호스트 이름과 패시브 DNS, 만료와 폐기)]]
