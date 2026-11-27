# 요구사항 추적 매트릭스 (RTM)

## 문서 정보

| 항목 | 내용 |
|------|------|
| 문서 ID | RTM-CH-v0.1 |
| 프로젝트명 | CLOUD HOURS — 우리의 말풍선 일기 |
| 작성일 | 2026-11-26 |
| 버전 | 0.1 |

## 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 설계·테스트 케이스 ID까지 연결한 초안. 구현·실행 결과는 미실행 |

## 1. 목적
서비스기획서의 MVP 항목과 정책 규칙이 요구사항 → 설계 → 구현 모듈 → 테스트 케이스까지 빠짐없이 이어지는지 확인한다.

## 2. 추적 범위
MVP-001~014, BP-* 규칙, FR-001~023, NFR 16개. 구현과 테스트 실행은 과제 제출(2026-11-27) 이후라 해당 칸은 "미시작/미실행"이다.

## 3. 상태 정의

### 3.1 요구사항 상태

| 상태 | 의미 |
|---|---|
| 설계완료 | 요구사항·설계 문서에 반영, 구현 전 |
| 구현중 / 구현완료 | 코드 작성 중 / 완료 |
| 검증완료 | 연결된 TC 모두 통과 |

### 3.2 매핑 상태

| 표시 | 의미 |
|---|---|
| ✔ | 연결됨 |
| — | 해당 없음(사유를 비고에) |
| 미실행 | TC는 있으나 실행 전 |

## 4. 기능 요구사항 추적 매트릭스

| FR | MVP | 정책 규칙 | UC | 화면 | 설계 참조 | 구현 모듈 (예정) | 테스트 케이스 | 상태 |
|---|---|---|---|---|---|---|---|---|
| FR-001 하루 페이지 | MVP-001 | BP-PAGE-001·002 | UC-009 | SCR-DAY-001 | DDS 5.1, DB pages | `lib/date.ts`, `features/page` | TC-FN-PAGE-001~004 | 설계완료 |
| FR-002 대화 변환 | MVP-002 | BP-PIECE-002 | UC-001 | SCR-CHAT-001 | DDS 5.2 | `lib/chatParser.ts` | TC-FN-CHAT-001~006 | 설계완료 |
| FR-003 말풍선 지우기 | MVP-002 | BP-PIECE-003, BP-PRIV-002-1 | UC-001 | SCR-CHAT-001, SCR-DAY-001 | DDS 5.2 | `features/chat` | TC-FN-BUB-001~004 | 설계완료 |
| FR-004 글 조각 | MVP-003 | BP-PIECE-004 | UC-002 | SCR-TEXT-001 | DDS 5.3 | `features/text` | TC-FN-TEXT-001~003 | 설계완료 |
| FR-005 그림 조각 | MVP-004 | BP-PIECE-005 | UC-002 | SCR-DRAW-001 | DDS 5.3 | `features/draw` | TC-FN-DRAW-001~003 | 설계완료 |
| FR-006 조각 공통 | — | BP-PIECE-001, BP-PAY-001 | UC-001·002 | SCR-DAY-001 | DDS 5.4 | `lib/limits.ts` | TC-FN-PIECE-001~003 | 설계완료 |
| FR-007 열람·완성 | MVP-005 | BP-REVEAL-001·002 | UC-003·004 | SCR-DAY-001 | SAD ADR-003, DB RLS, API 4.3 | `lib/reveal.ts`, RLS 정책 | TC-FN-REVEAL-001~006, TC-SC-002 | 설계완료 |
| FR-008 파티 모드 | MVP-005 | BP-PARTY | UC-004 | SCR-DAY-001 | DDS 5.5 | `features/party` | TC-FN-PARTY-001~004 | 설계완료 (표현은 ISS-003 시안 필요) |
| FR-009 기기 저장 | MVP-006 | BP-ERROR-003 | — | SCR-HOME-001 | SAD ADR-002 | `store/localStore.ts` | TC-FN-LOCAL-001~002 | 설계완료 |
| FR-010 오늘의 하늘 | — | — (DESIGN.md 5장) | UC-005 | SCR-HOME-001, SCR-DAY-001 | DDS 5.6 | `features/sky` | TC-FN-SKY-001~004, TC-AC-003 | 설계완료 (ISS-001 가정) |
| FR-011 오늘의 주제 | MVP-007 | BP-PROMPT | — | SCR-DAY-001 | DDS 5.1 | `lib/prompts.ts` | TC-FN-PROMPT-001~002 | 설계완료 |
| FR-012 달력 | MVP-008 | BP-STAT-002-3 | UC-009 | SCR-CAL-001 | API 4.3 | `features/calendar` | TC-FN-CAL-001~002 | 설계완료 |
| FR-013 함께 쓴 날 | — | BP-STAT-001·002 | UC-004 | SCR-DAY-001 | DB diaries.together_count | `lib/reveal.ts` | TC-FN-STAT-001~002 | 설계완료 |
| FR-014 만들기·초대·참여 | MVP-009 | BP-MEMBER-001·002 | UC-006·007 | SCR-NEW-001, SCR-JOIN-001 | API 5.1~5.3, DB invites | RPC `create_invite`, `join_diary` | TC-FN-INVITE-001~006 | 설계완료 |
| FR-015 기기 접속 | MVP-009 | BP-MEMBER-003 | UC-007 | SCR-SET-001 | API 4.1 | RPC `create_device_link`, `use_device_link` | TC-FN-DEVICE-001~002 | 설계완료 |
| FR-016 볼펜 색 | MVP-012 | BP-INK | UC-008 | SCR-SET-001, SCR-JOIN-001 | DB members.pen | `features/pen` | TC-FN-INK-001~004 | 설계완료 |
| FR-017 저장 실패·보존 | — | BP-ERROR-001·002 | UC-002 | SCR-DAY-001 | DDS 5.7 | `store/syncQueue.ts` | TC-FN-SAVE-001~003 | 설계완료 |
| FR-018 나가기 | — | BP-PRIV-003 | UC-010 | SCR-SET-001 | API 4.2 | RPC `leave_diary` | TC-FN-LEAVE-001~002 | 설계완료 |
| FR-019 연락처 확인 | — | BP-PRIV-002-2 | UC-001 | SCR-CHAT-001 | DDS 5.2 | `lib/contactCheck.ts` | TC-FN-PRIV-001 | 설계완료 |
| FR-020 요금제 | MVP-014 | BP-PAY | — | SCR-PLAN-001, SCR-SET-001 | DB diaries.plan | `lib/limits.ts` | TC-FN-PAY-001~003 | 설계완료 |
| FR-021 여러 다이어리 | MVP-013 | BP-MEMBER-001-2 | — | SCR-DAY-001 | API 4.2 | `features/switcher` | TC-FN-MULTI-001 | 설계완료 |
| FR-022 레전드 | MVP-011 | BP-PIECE-002-5 | — | SCR-LEGEND-001 | DB pieces.starred | `features/legend` | TC-FN-LEGEND-001~002 | 설계완료 |
| FR-023 반응 스티커 | MVP-010 | — (정책 미정) | — | SCR-DAY-001 | DB reactions | `features/reaction` | TC-FN-STICKER-001 | 설계완료 (정책 보완 필요) |

## 5. 비기능 요구사항 추적 매트릭스

| NFR | 설계 참조 | 구현/설정 | 테스트 케이스 | 상태 |
|---|---|---|---|---|
| NFR-P01 LCP | SAD 6.1 | 폰트 `display=swap`, 캔버스 지연 시작 | TC-PF-001 | 설계완료 |
| NFR-P02 30fps | SAD 6.1, DESIGN 5장 | 화면 밖 정지 | TC-PF-002 | 설계완료 |
| NFR-P03 저장 1초 | SAD 6.1 | 단건 insert | TC-PF-003 | 설계완료 |
| NFR-S01 멤버 외 차단 | SAD ADR-003, DB 3장 RLS | RLS `is_member()` | TC-SC-001 | 설계완료 |
| NFR-S02 열람 전 노출 금지 | DB 3장 RLS | RLS `can_read_page()` | TC-SC-002 | 설계완료 |
| NFR-S03 토큰 | API 2장 | `gen_random_bytes(16)` | TC-SC-003 | 설계완료 |
| NFR-S04 HTTPS | SAD 4장 | Vercel 기본 | TC-SC-004 | 설계완료 |
| NFR-S05 내용 분석 금지 | SAD 6.2 | 분석 도구 미사용 | TC-SC-005 (검토) | 설계완료 |
| NFR-A01 WCAG AA | 화면설계서 6장, DESIGN 2장 | 토큰 대비 | TC-AC-001·002 | 설계완료 |
| NFR-A02 동작 줄이기 | DESIGN 5.6 | `matchMedia` | TC-AC-003 | 설계완료 |
| NFR-A03 터치 44px | 화면설계서 1.2 | CSS | TC-AC-004 | 설계완료 |
| NFR-C01 브라우저 | SAD 3.2 | — | TC-CP-001 | 설계완료 |
| NFR-C02 360~1920px | 화면설계서 1.3 | 반응형 CSS | TC-CP-002 | 설계완료 |
| NFR-M01 한도 상수 | DDS 5.4 | `lib/limits.ts` 한 곳 | 코드 리뷰 | 설계완료 |
| NFR-M02 색 토큰 | DESIGN 10장 | `app/globals.css` | 코드 리뷰 | 설계완료 |
| NFR-AV01 가용성 | 운영가이드 | — | — (SLA 없음) | 해당 없음 |

## 6. 커버리지 요약

| 항목 | 전체 | 매핑됨 | 미매핑 | 커버리지 |
|---|---|---|---|---|
| MVP → FR | 14 | 14 | 0 | 100% |
| FR → 설계 | 23 | 23 | 0 | 100% |
| FR → 테스트 케이스 | 23 | 23 | 0 | 100% |
| FR → 구현 | 23 | 0 | 23 | 0% (구현 전) |
| TC → 실행 결과 | 전체 | 0 | 전체 | 0% (미실행) |

## 7. 미매핑 항목 관리

### 7.1 미매핑 항목 목록

| 항목 | 내용 | 조치 | 기한 |
|---|---|---|---|
| FR-023 반응 스티커 | 정책서에 규칙이 없다 | BP-REACT 규칙 추가 필요 | 2단계 착수 전 |
| FR-010 오늘의 하늘 | 정책 규칙이 없다(디자인 기준만) | ISS-001 결정 후 BP-PAGE에 규칙 추가 | 1단계 착수 전 |
| 전체 구현·실행 | 과제 이후 | 구현 시 이 표 갱신 | — |

### 7.2 미매핑 항목 관리 규칙
미매핑 항목은 담당·기한과 함께 7.1에 남기고, 해당 단계 게이트 전에 0건이어야 한다(해당 없음은 사유 기록).

### 7.3 단계별 확인 기준

| 게이트 | 기준 |
|---|---|
| G1 | MVP → FR 100% |
| G2 | FR → 설계 100% |
| G4 | FR → 구현 100% (P1은 1단계 전) |
| G5 | P1 FR의 TC 실행 100%, 통과 기준은 테스트계획서 5.4 |

## 8. RTM 갱신 절차

### 8.1 갱신 주기
문서 변경 시마다, 구현 중에는 기능 단위 완료 시마다.

### 8.2 변경 영향 분석 체크리스트
- [ ] 바뀐 정책 규칙이 걸린 FR을 찾았는가
- [ ] 그 FR의 화면·설계·TC를 함께 고쳤는가
- [ ] 요금제 수치 변경이면 BP-PAY-001 한 곳만 고쳤는가

## 부록: RTM ID 체계

| 접두사 | 의미 | 예 |
|---|---|---|
| MVP- / EX- | 서비스기획서 포함·제외 | MVP-005 |
| BP- | 비즈니스 규칙 | BP-REVEAL-001-1 |
| FR- / NFR- | 요구사항 | FR-007, NFR-S02 |
| UC- | 유스케이스 | UC-003 |
| SCR- | 화면 | SCR-DAY-001 |
| ADR- | 아키텍처 결정 | ADR-003 |
| TC-FN / PF / SC / AC / CP / RG | 기능·성능·보안·접근성·호환·회귀 테스트 | TC-FN-REVEAL-001 |
