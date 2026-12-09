# 케미체크119 백엔드

화학사고 신고를 접수하는 Spring Boot 서버

상황실이 승인한 전사 버전을 기준으로 물질 분석을 요청하고 사건별 대응 기록을 PostgreSQL에 저장

ClawOps 게이트웨이가 신고자 발화를 전송하면 [전사 접수 API](src/main/java/com/c2guard/bff/phone/)에서 담당 사건에 연결

## 아키텍처

![신고 전화가 백엔드를 거쳐 상황실 화면에 표시되는 구조](docs/architecture/repository.png)

## 주요 기술

**Spring Boot** Java 17 기반의 사건별 API 제공

**Spring Security** 서명된 세션에서 담당자 소속을 확인한 뒤 사건 접근 허용

**Spring JDBC** 현장 확인 이력을 PostgreSQL에 트랜잭션 단위로 저장

**Flyway** 데이터베이스 스키마 변경 이력 관리

## 신고 처리 흐름

**접수** 게이트웨이에서 받은 중간 전사를 담당 사건의 상황실 화면에 SSE로 전송

**검토** 통화 종료 후 담당자가 승인한 최종 전사로만 모델 API 호출

**현장 확인** 사고 물질의 CAS 번호를 확인한 뒤 시설 물질까지 확인하면 CAMEO 조합 규칙 조회

**기록** 조회 근거를 대응 기록에 첨부하고 사건별로 보관

## 공모전 검증 기록

10월 2일 배포 후보에 합성 통화 이벤트를 입력해 실제 모델 서비스 호출

중간 전사 승인을 거부하고 최종 전사도 검토 전에는 분석 요청을 차단하는 동작 확인

승인한 버전으로 분석한 뒤 대응 기록을 저장하고 다시 조회하는 과정 확인

실제 전화망에서 브라우저까지 이어지는 전체 통화 경로는 미검증

CI에서 PostgreSQL 16 통합 테스트를 수행한 뒤 Docker 이미지 기동 확인

[10월 2일 합성 신고 검증 기록](https://github.com/chemicheck119-lab/back/blob/5a90da9ef8471ad149e0ff78bb49607363a531e8/docs/clawops-gateway-runbook.md#L117-L129)　[전사 버전 통합 테스트](src/test/java/com/c2guard/bff/phone/PhoneTranscriptReviewIntegrationTest.java)

## 후속 설계

신고 등록 후 상황실에서 승인한 최신 인계문을 현장에 전달하는 기능 구상

**`com.c2guard.reporting.report`** 신고별 승인 이력을 관리할 패키지　정정안 작성 중에는 기존 승인본을 표시하고 담당자가 정정을 승인하면 최신본 교체

**`com.c2guard.reporting.handoff`** 사건의 최신 승인본을 바탕으로 현장 인계문을 구성할 패키지

[합성 신고 재생](src/main/java/com/c2guard/bff/intake/)　[사고 분석](src/main/java/com/c2guard/bff/incident/)　[접근 제어](src/main/java/com/c2guard/security/)

## 기술 문서

[대시보드 API 계약](contracts/dashboard-bff-v1.openapi.json)　[데이터 저장 설계](docs/DATABASE_PERSISTENCE_ADR.md)　[스테이징 배포 기록](docs/CLOUD_RUN_STAGING.md)

[구버전 API 명세](docs/legacy/API_명세서_반응성판정.md)에 수록된 `POST /api/compatibility/check` 경로는 현재 `410 Gone` 반환
