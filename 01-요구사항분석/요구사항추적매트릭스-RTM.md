# 요구사항 추적 매트릭스 (RTM)

## 문서 정보

| 항목 | 내용 |
|------|------|
| 문서 ID | RTM-CH-v0.2 |
| 프로젝트명 | CLOUD HOURS — 나의 말풍선 일기 |
| 작성일 | 2026-11-27 |
| 버전 | 0.2 |

## 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 같이 쓰기 기준 (보관) |
| 0.2 | 2026-11-27 | [placeholder] | 혼자 쓰기 기준 재작성. 시안(`prototype/meadow-paper.html`)에 이미 동작하는 항목은 "시안 반영"으로 표시 |

## 1. 목적
서비스기획서의 MVP 항목과 정책 규칙이 요구사항 → 설계 → 구현 모듈 → 테스트 케이스까지 빠짐없이 이어지는지 확인한다.

## 2. 추적 범위
MVP-001~015, BP-* 규칙, FR-001~023, NFR 16개. 정식 구현(Next.js)과 테스트 실행은 과제 제출 이후라 "미시작/미실행"이다. 단일 HTML 시안에서 동작을 눈으로 확인한 항목은 따로 표시한다(테스트 통과로 세지 않는다).

## 3. 상태 정의

### 3.1 요구사항 상태

| 상태 | 의미 |
|---|---|
| 설계완료 | 요구사항·설계 문서에 반영, 구현 전 |
| 시안 반영 | 단일 HTML 시안에서 동작 확인 (정식 구현 아님) |
| 구현완료 / 검증완료 | 코드 완료 / 연결 TC 모두 통과 |

### 3.2 매핑 상태

| 표시 | 의미 |
|---|---|
| ✔ | 연결됨 |
| — | 해당 없음 |
| 미실행 | TC는 있으나 실행 전 |

## 4. 기능 요구사항 추적 매트릭스

| FR | MVP | 정책 규칙 | UC | 화면 | 설계 참조 | 구현 모듈 (예정) | 테스트 케이스 | 상태 |
|---|---|---|---|---|---|---|---|---|
| FR-001 달력·날짜 고르기 | MVP-001 | BP-PAGE-001-3~5 | UC-001 | SCR-CAL | DDS 5.1 | `features/calendar`, `lib/date.ts` | TC-FN-CAL-001~005 | 시안 반영 (달 넘기기 제외) |
| FR-002 하루 페이지·작성 가능한 날 | MVP-001 | BP-PAGE-001-1·2, 002 | UC-001 | SCR-CAL | DDS 5.1 | `lib/date.ts`, `store` | TC-FN-PAGE-001~004 | 설계완료 |
| FR-003 제목 | MVP-005 | BP-PAGE-003 | UC-003 | SCR-CAL, SCR-OPEN | DDS 5.2 | `features/page/Title.tsx` | TC-FN-TITLE-001~004 | 시안 반영 |
| FR-004 기본 그림 | MVP-004 | BP-PIC-001 | UC-002 | SCR-CAL | DDS 5.2 | `features/page/PicPicker.tsx` | TC-FN-PIC-001~003 | 시안 반영 |
| FR-005 내 사진 | MVP-004 | BP-PIC-002 | UC-002 | SCR-CAL | SAD ADR-003, DDS 5.3 | `lib/photo.ts`, `store/photoStore.ts` | TC-FN-PHOTO-001~004, TC-SC-005 | 시안 반영 (localStorage) |
| FR-006 크게 펼치기 | MVP-006 | BP-PIECE-004-3 | UC-006 | SCR-OPEN | DDS 5.4 | `features/open` | TC-FN-OPEN-001~003, TC-AC-002 | 시안 반영 |
| FR-007 대화 → 말풍선 | MVP-002 | BP-PIECE-002 | UC-004 | SCR-WRITE | DDS 5.5 | `lib/chatParser.ts` | TC-FN-CHAT-001~004 | 설계완료 |
| FR-008 말풍선 지우기 | MVP-002 | BP-PIECE-003, BP-PRIV-002-1 | UC-004 | SCR-WRITE | DDS 5.5 | `features/chat` | TC-FN-BUB-001~002 | 설계완료 |
| FR-009 글 조각 | MVP-003 | BP-PIECE-004 | UC-005 | SCR-WRITE | DDS 5.6 | `features/text` | TC-FN-TEXT-001~002 | 설계완료 |
| FR-010 조각 공통 | — | BP-PIECE-001, BP-PAY-001 | UC-004·005 | SCR-WRITE | DDS 5.6 | `lib/limits.ts` | TC-FN-PIECE-001~002 | 설계완료 |
| FR-011 브라우저 저장 | MVP-007 | BP-ERROR-003 | — | SCR-SET | SAD ADR-002 | `store/localStore.ts` | TC-FN-LOCAL-001~002 | 시안 반영 |
| FR-012 입력 보존 | — | BP-ERROR-002 | UC-005 | SCR-WRITE | DDS 5.6 | `lib/draft.ts` | TC-FN-KEEP-001~002 | 설계완료 |
| FR-013 오늘 도장 | — | BP-PARTY | UC-004·005 | SCR-CAL | DDS 5.7 | `features/stamp` | TC-FN-STAMP-001~002 | 설계완료 (ISS-003 시안 필요) |
| FR-014 쓴 날·모아보기 | MVP-010 | BP-STAT | UC-007 | SCR-WORK | DDS 5.8 | `features/work` | TC-FN-STAT-001~003 | 시안 반영 |
| FR-015 하늘 장면 | — | DESIGN.md 5장 | UC-009 | SCR-HOME | DDS 5.9 | `features/sky` | TC-FN-SKY-001~004, TC-AC-003 | 시안 반영 |
| FR-016 시연용 로그인 | MVP-014 | BP-LOGIN | UC-008 | SCR-PROFILE | SAD ADR-004, DDS 5.10 | `features/login` | TC-FN-LOGIN-001~005 | 시안 반영 |
| FR-017 연락처 확인 | — | BP-PRIV-002-2 | UC-004 | SCR-WRITE | DDS 5.5 | `lib/contactCheck.ts` | TC-FN-CONTACT-001 | 설계완료 |
| FR-018 지우기 | — | BP-PRIV-003 | UC-010 | SCR-SET, SCR-CAL | DDS 5.11 | `store` | TC-FN-DEL-001~002 | 설계완료 |
| FR-019 그림 조각 | MVP-008 | BP-PIECE-005 | UC-005 | SCR-WRITE | DDS 5.6 | `features/draw` | TC-FN-DRAW-001~002 | 설계완료 |
| FR-020 오늘의 주제 | MVP-009 | BP-PROMPT | — | SCR-CAL | DDS 5.1 | `lib/prompts.ts` | TC-FN-PROMPT-001~002 | 설계완료 |
| FR-021 레전드 | MVP-011 | BP-PIECE-002-5 | — | SCR-WORK | DB pieces.starred | `features/legend` | TC-FN-LEGEND-001 | 설계완료 |
| FR-022 요금제 한도 | MVP-013 | BP-PAY | — | SCR-SET | DDS 5.6 | `lib/limits.ts` | TC-FN-PAY-001 | 설계완료 |
| FR-023 기기 간 백업 | MVP-012 | BP-ERROR-001, BP-PRIV-001-3 | — | SCR-SET | SAD ADR-002, DB, API 4 | `store/supabaseStore.ts`, RLS | TC-FN-SYNC-001~002, TC-SC-002 | 설계완료 (2단계) |

## 5. 비기능 요구사항 추적

| NFR | 설계 참조 | 테스트 케이스 | 상태 |
|---|---|---|---|
| NFR-P01 LCP | SAD 6.1 | TC-PF-001 | 미실행 |
| NFR-P02 장면 프레임 | DDS 5.9 | TC-PF-002 | 미실행 |
| NFR-P03 사진 줄이기 시간 | DDS 5.3 | TC-PF-003 | 미실행 |
| NFR-S01 다른 사람 접근 | SAD ADR-002, DB RLS | TC-SC-002, TC-SC-003 | 미실행 |
| NFR-S02 입력 출력 | DDS 7.5 | TC-SC-001 | 미실행 (시안은 텍스트 출력·이스케이프 적용) |
| NFR-S03 시연용 로그인 | SAD ADR-004 | TC-SC-004 | 미실행 |
| NFR-S04 HTTPS | 배포계획서 | TC-SC-004 | 미실행 |
| NFR-S05 EXIF 제거 | DDS 5.3 | TC-SC-005 | 미실행 |
| NFR-A01 WCAG AA | DESIGN.md | TC-AC-001, TC-AC-002 | 미실행 |
| NFR-A02 동작 줄이기 | DDS 5.4, 5.9 | TC-AC-003 | 미실행 |
| NFR-A03 터치 44px | 화면설계서 | TC-AC-004 | 미실행 |
| NFR-C01 브라우저 | — | TC-CP-001 | 미실행 |
| NFR-C02 화면 폭 | 화면설계서 1.3 | TC-CP-002 | 미실행 |
| NFR-M01 한도 상수 | DDS 7.3 | 코드 검토 | — |
| NFR-M02 색 토큰 | DESIGN.md | 코드 검토 | — |
| NFR-D01 정적 배포 | 배포계획서 | TC-RG-005 | 미실행 |

## 6. 커버리지 요약

| 구간 | 연결 | 비율 |
|---|---|---|
| MVP → FR | MVP-001~013 → FR (MVP-014 → FR-016, MVP-015 → NFR-D01) | 15/15 (100%) |
| FR → 설계 | 23/23 | 100% |
| FR → TC | 23/23 | 100% |
| TC 실행 | 0 | 0% |

## 7. 갭 분석

### 7.1 발견된 갭

| ID | 내용 | 조치 |
|---|---|---|
| GAP-01 | 시안에 달 넘기기(FR-001 (5)) 없음 | 정식 구현에서 추가 |
| GAP-02 | 시안은 사진을 localStorage에 저장 (약 5MB 한계) | 구현 시 IndexedDB (ISS-005) |
| GAP-03 | Diary 목차가 All과 같은 목록 | 의미 결정 필요 (ISS-006) |
| GAP-04 | 오늘 도장 연출 시안 없음 | ISS-003 |

### 7.2 삭제된 추적 (같이 쓰기 v0.1)
FR-007(열람·완성), FR-014(초대), FR-015(기기 연결 링크), FR-016(볼펜 색), FR-018(나가기), FR-021(여러 다이어리), FR-023(반응 스티커)은 DEC-008로 삭제. 이전 RTM은 `00-기획/이전안-같이쓰기/01-요구사항분석/`에 있다.
