# API 설계서

| 항목 | 내용 |
|---|---|
| 문서 ID | API-CH-v0.1 |
| 프로젝트명 | CLOUD HOURS — 우리의 말풍선 일기 |
| 방식 | Supabase (supabase-js): 테이블 조회 + Postgres 함수(RPC) |
| 인증 | Supabase 익명 세션 (Bearer access token, supabase-js가 자동 첨부) |
| 작성일 | 2026-11-26 |
| 적용 단계 | 2단계. 1단계는 같은 이름의 함수를 `LocalStore`가 구현한다(SAD ADR-002) |

## 1. API 설계 원칙

### 1.1 RESTful 설계 규칙
자체 REST 서버를 만들지 않는다. **읽기**는 Supabase가 만든 테이블 REST(RLS 적용), **규칙이 걸린 쓰기**는 모두 RPC로 한다(DBS 1.3-2). 이유: 한도·기간·정원·완성 같은 규칙이 함수 하나에 모여 빠뜨릴 일이 없다.

### 1.2 버저닝 전략
RPC 이름에 버전을 붙이지 않는다. 바꿔야 할 때는 새 함수(`add_piece_v2`)를 만들고, 화면이 모두 옮겨간 뒤 옛 함수를 지운다.

### 1.3 네이밍 규칙
RPC는 `동사_명사` 소문자 스네이크(`add_piece`, `join_diary`). 매개변수는 `p_` 접두사.

### 1.4 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 초안 |

## 2. 인증/인가

### 2.1 인증 방식
처음 방문 시 `supabase.auth.signInAnonymously()`로 기기별 사용자 ID를 받는다. 세션은 브라우저에 저장된다. 회원 가입·비밀번호 없음(EX-007).

### 2.2 JWT 토큰 구조
Supabase 기본 access token. `sub` = 익명 사용자 ID. 직접 다루지 않는다.

### 2.3 OAuth 2.0 소셜 로그인 플로우
해당 없음 (EX-007).

### 2.4 인가 (Authorization)
모든 권한은 RLS와 RPC 내부 검사로 정한다(DBS 3.8). 역할은 "멤버" 하나뿐이다(BP-MEMBER-004).

## 3. 공통 규격

### 3.1 요청 포맷
supabase-js 호출. RPC 매개변수는 JSON.

### 3.2 응답 포맷
RPC는 JSON 하나를 돌려준다: `{"ok": true, "data": {…}}` 또는 `{"ok": false, "code": "…", "message": "…"}`. 이유: 화면이 `code`로 문구를 고르고, 문구는 정책서 예시 문장을 그대로 쓴다.

### 3.3 에러 응답 포맷
```json
{ "ok": false, "code": "PIECE_LIMIT", "message": "오늘 칸이 꽉 찼어.", "limit": 5, "plan": "free" }
```

### 3.4 HTTP 상태 코드 사용 규칙
RPC 업무 오류는 200 + `ok:false`로 돌려준다(화면 분기 단순화). 인증 없음·권한 없음은 Supabase 기본(401/403), 네트워크·서버 오류는 5xx → 화면은 FR-017 재시도.

## 4. API 엔드포인트 목록

### 4.1 인증·기기

| 호출 | 설명 | 규칙 |
|---|---|---|
| `auth.signInAnonymously()` | 기기 익명 세션 | ADR-004 |
| RPC `create_device_link()` | 10분·1회용 기기 연결 토큰 | BP-MEMBER-003-2 |
| RPC `use_device_link(p_token)` | 다른 기기에서 같은 사용자로 접속 | BP-MEMBER-003-2 |

### 4.2 다이어리·멤버

| 호출 | 설명 | 규칙 |
|---|---|---|
| select `diaries`, `members` | 내 다이어리 목록, 멤버(이름·색) | RLS is_member |
| RPC `create_diary(p_name, p_my_name)` | 새 다이어리 + 내 멤버 | BP-MEMBER-001, BP-INK-001-3 |
| RPC `create_invite(p_diary)` | 초대 토큰 | BP-MEMBER-002 |
| RPC `peek_invite(p_token)` | 참여 전 다이어리 이름·멤버·빈 색 보기 (로그인 직후, 멤버 아님) | BP-MEMBER-002-4 |
| RPC `join_diary(p_token, p_name, p_pen)` | 참여 | BP-MEMBER-001·002, BP-INK-001 |
| RPC `set_pen(p_diary, p_pen)` | 볼펜 색 변경 | BP-INK-002 |
| RPC `leave_diary(p_diary)` | 나가기 | BP-PRIV-003 |
| RPC `set_plus_preview(p_diary, p_on)` | 시연용 플러스 스위치 (개발용) | BP-PAY-003-5 |

### 4.3 페이지·조각

| 호출 | 설명 | 규칙 |
|---|---|---|
| select `pages` (diary, 기간) | 페이지·하늘·완성 여부 (달력은 한 달치) | RLS |
| RPC `page_status(p_page)` | 멤버별 썼는지 여부만 | BP-REVEAL-001-2 |
| select `pieces` (page) | 조각 — RLS가 "내가 썼을 때만" 다른 멤버 조각을 돌려준다 | BP-REVEAL-001-1 |
| RPC `add_piece(p_diary, p_day, p_kind, p_body)` | 조각 저장 + 완성 검사 | BP-PAGE-002, BP-PIECE, BP-REVEAL-002 |
| RPC `remove_line(p_piece, p_index)` | 말풍선 하나 지우기 | BP-PIECE-003 |
| RPC `rename_line(p_piece, p_index, p_name)` | 말풍선 이름 표시 바꾸기 | BP-PIECE-003-3 |
| RPC `delete_piece(p_piece)` | 내 조각 삭제 | BP-PIECE-001-3·4 |
| RPC `set_star(p_piece, p_on)` | 레전드 별 | BP-PIECE-002-5 |
| RPC `set_sky(p_diary, p_day, p_sky)` | 오늘의 하늘 | FR-010 (ISS-001) |
| insert `party_views` | 축하 본 기록 | BP-PARTY-001-1 |
| upsert `reactions` | 반응 스티커 | FR-023 |
| Storage `drawings/` 업로드 | 그림 PNG (`add_piece` 전에 올리고 경로를 body에) | BP-PIECE-005-3 |

## 5. API 상세 명세

### 5.1 RPC create_diary

| 매개변수 | 타입 | 규칙 |
|---|---|---|
| p_name | text | 1~20자, 비면 '우리 노트' |
| p_my_name | text | 1~10자, 공백만 불가 |

성공: `{"ok":true,"data":{"diary_id":"…","member_id":"…","pen":"blue"}}`
오류: `NAME_EMPTY`, `DIARY_LIMIT`(무료 3개 초과)

### 5.2 RPC create_invite
성공: `{"ok":true,"data":{"token":"<32hex>","expires_at":"…"}}` → 화면이 `https://<도메인>/join#<token>` 링크를 만든다(토큰을 쿼리 문자열이 아닌 해시에 둬 서버 로그에 남지 않게 한다).
오류: `NOT_MEMBER`, `DIARY_FULL`

### 5.3 RPC join_diary

| 매개변수 | 타입 | 규칙 |
|---|---|---|
| p_token | text | 존재, 미만료, 미철회 |
| p_name | text | 1~10자, 다이어리 안 유일 |
| p_pen | text | 8색 중 빈 색, null이면 남은 첫 색 |

처리 순서: 다이어리 행 잠금 → 토큰 검사 → 정원 검사 → insert → 정원 도달 시 invites 전체 `revoked_at` 기록.
오류 코드 → 화면 문구:

| code | 문구 (정책서 그대로) |
|---|---|
| INVITE_EXPIRED | 이 초대장은 기한이 지났어. 새 링크를 부탁해줘. |
| DIARY_FULL | 이 노트는 자리가 꽉 찼어. |
| NAME_TAKEN | 이 노트에 같은 이름이 있어. 다른 이름을 적어줘. |
| NAME_EMPTY | 이름을 한 글자 이상 적어줘. |
| PEN_TAKEN | 방금 다른 사람이 골랐어. 다른 색을 골라줘. |

### 5.4 RPC add_piece

| 매개변수 | 타입 | 규칙 |
|---|---|---|
| p_diary | uuid | 내가 멤버 |
| p_day | date | `seoul_today()-2` ~ `seoul_today()` |
| p_kind | text | chat / text / draw |
| p_body | jsonb | DBS 3.6 모양, 한도 이내 |

성공: `{"ok":true,"data":{"piece_id":"…","first_of_day":true,"done":false,"together_count":23}}`
- `first_of_day`가 참이면 화면이 다른 멤버 칸을 다시 읽어 가림막을 걷는다.
- `done`이 참이면 파티 모드.

오류: `DAY_CLOSED`(기간 지남), `DAY_FUTURE`, `PIECE_LIMIT`, `TOO_LONG`, `TOO_MANY_LINES`, `EMPTY`

### 5.5 Storage 그림 업로드
경로 `drawings/<diary_id>/<uuid>.png`, 400×300 PNG, 최대 1MB. 버킷 비공개, 읽기 정책은 pieces와 같다(해당 조각을 읽을 수 있을 때만).

## 6. 에러 코드 테이블

### 6.1 인증/인가 에러

| code | 의미 |
|---|---|
| NOT_MEMBER | 이 다이어리의 멤버가 아님 |
| NOT_OWNER | 내 조각이 아님 (지우기·고치기) |
| LINK_USED / LINK_EXPIRED | 기기 연결 링크 사용됨 / 만료 |

### 6.2 유효성 검증 에러
NAME_EMPTY, NAME_TOO_LONG, EMPTY, TOO_LONG, TOO_MANY_LINES

### 6.3 비즈니스 로직 에러
PIECE_LIMIT, DIARY_FULL, DIARY_LIMIT, INVITE_EXPIRED, NAME_TAKEN, PEN_TAKEN, DAY_CLOSED, DAY_FUTURE

### 6.4 시스템 에러
네트워크·5xx → 화면에서 `syncQueue` 재시도(1·2·4초) → "저장이 안 됐어. 인터넷 연결을 확인하고 다시 눌러줘."

## 7. Rate Limiting 정책

### 7.1 전체 정책
Supabase 기본 제한 + 익명 로그인 속도 제한(IP당 시간당 30회, Supabase 설정).

### 7.2 엔드포인트별 제한
`create_invite`: 다이어리당 시간당 20회(함수 안 검사). 나머지는 기본값.

### 7.3 Rate Limit 응답 헤더
Supabase 기본 동작을 따른다.

## 8. API 변경 관리

### 8.1 버저닝 정책
1.2절.

### 8.2 Breaking Change 정의
RPC 매개변수·응답 키 삭제나 의미 변경, 오류 code 변경.

### 8.3 Non-Breaking Change
응답 키 추가, 새 오류 code 추가.

### 8.4 API 변경 로그

| 날짜 | 변경 |
|---|---|
| 2026-11-26 | 초안 |

## 부록

### A. API 문서 자동화
해당 없음 (RPC 목록은 이 문서와 마이그레이션 파일이 기준).

### B. Postman/Bruno 컬렉션
해당 없음. RLS·RPC 검증은 테스트 케이스 TC-SC-001~003에서 supabase-js 스크립트로 한다.

### C. 참조 문서
DBS 3.8·3.9, SAD ADR-003·004.
