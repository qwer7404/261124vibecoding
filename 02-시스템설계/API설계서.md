# API 설계서

| 항목 | 내용 |
|---|---|
| 문서 ID | API-CH-v0.2 |
| 프로젝트명 | CLOUD HOURS — 나의 말풍선 일기 |
| 작성일 | 2026-11-27 |
| 방식 | 1단계: 브라우저 안 Store 인터페이스 (네트워크 API 없음) / 2단계: supabase-js |

## 1. 개요

### 1.1 목적
화면 코드가 데이터를 읽고 쓰는 약속(인터페이스)을 정의한다. 1단계와 2단계가 같은 인터페이스를 구현한다 (SAD ADR-002).

### 1.2 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 같이 쓰기 기준 RPC(join_diary·add_piece 등) — 보관 |
| 0.2 | 2026-11-27 | [placeholder] | 혼자 쓰기 기준 재작성. 초대·열람 RPC 삭제, Store 인터페이스 중심 |

## 2. 공통 규칙

| 항목 | 규칙 |
|---|---|
| 날짜 | `YYYY-MM-DD` (Asia/Seoul) |
| 오류 | `{ code, message }`. message는 정책서 문구 그대로 |
| 비동기 | 모든 함수는 Promise를 돌려준다 (1단계도 같은 모양) |
| 출력 | 사용자 문자열(title, text)은 화면에서 텍스트로만 출력 |

## 3. 데이터 타입

```ts
type PicKind = 'snowpost'|'noon'|'pond'|'seaside'|'birds'|'calendar'|'meadow'|'stickers';
type Page = { day: string; title: string; pic: { kind: PicKind } | { photo: string }; weather?: string; text?: string; pieces: Piece[]; updatedAt: string };
type Piece = { id: string; kind: 'chat'|'text'|'draw'; body: unknown; starred?: boolean };
type User = { name: string; nick: string; since: string };
```

## 4. Store 인터페이스

| 함수 | 입력 | 출력 | 규칙 | 오류 code |
|---|---|---|---|---|
| `listDays(month)` | `YYYY-MM` | 그 달에 페이지가 있는 날짜 배열 | FR-001 점 표시 | — |
| `getPage(day)` | 날짜 | `Page \| null` | | — |
| `setPic(day, pic)` | 날짜, 기본 그림 키 또는 사진 Blob | `Page` | 빈 날이면 페이지 생성 (BP-PIC-001-2) | `FUTURE_DAY`, `NOT_IMAGE`, `STORAGE_FULL` |
| `setTitle(day, title)` | 날짜, 문자열 | `Page` | 앞뒤 공백 제거, 비면 '제목 없음', 40자 | `TOO_LONG` |
| `addPiece(day, piece)` | 날짜, 조각 | `Piece` | 하루 한도 (BP-PIECE-001-2) | `FUTURE_DAY`, `PAGE_FULL`, `CHAT_TOO_LONG` |
| `deletePiece(day, id)` | | `void` | | — |
| `deletePage(day)` | | `void` | 사진도 삭제 | — |
| `listPages()` | | `Page[]` 최신순 | 모아보기 | — |
| `wipeAll()` | | `void` | 확인은 화면에서 | — |

### 4.1 오류 문구

| code | 문구 |
|---|---|
| `FUTURE_DAY` | (버튼 비활성, 문구 없음) |
| `NOT_IMAGE` | 사진 파일만 넣을 수 있어요. |
| `STORAGE_FULL` | 사진이 너무 커서 저장하지 못했어요. 더 작은 사진으로 해 볼래요? |
| `PAGE_FULL` | 오늘 페이지가 꽉 찼어요. |
| `CHAT_TOO_LONG` | 조금 짧게 골라 주세요. 3,000자까지 붙일 수 있어요. |
| `TOO_LONG` | 제목은 40자까지 쓸 수 있어요. |

## 5. 로그인 인터페이스 (시연용, BP-LOGIN)

| 함수 | 입력 | 출력 | 규칙 |
|---|---|---|---|
| `signIn(name, nick)` | 1~20자 둘 | `User` | 비면 `{code:'EMPTY', message:'이름과 별명을 모두 적어 주세요.'}` |
| `signOut()` | | `void` | `ch-user`만 삭제 |
| `currentUser()` | | `User \| null` | |

## 6. 2단계 (Supabase) 대응

| Store 함수 | supabase-js 호출 |
|---|---|
| `getPage` | `from('pages').select('*, pieces(*)').eq('day', day).maybeSingle()` |
| `setTitle` / `setPic` | `from('pages').upsert({owner, day, ...}, {onConflict:'owner,day'})` |
| `addPiece` | `from('pieces').insert(...)` (한도는 앱에서 먼저 검사, DB 트리거로 한 번 더) |
| 사진 | `storage.from('photos').upload(uid + '/' + day + '.jpg', blob, {upsert:true})` |
| 로그인 | `auth.signInAnonymously()` 후 `profiles.upsert({name, nick})` |

모든 호출은 RLS(데이터베이스설계서 5장)로 본인 데이터만 닿는다. 실패 시 1·2·4초 3회 재시도 (BP-ERROR-001).
