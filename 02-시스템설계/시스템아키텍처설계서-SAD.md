# 시스템 아키텍처 설계서 (SAD)

## 1. 문서 개요

### 1.1 목적
CLOUD HOURS를 어떤 구조로 만들지, 왜 그렇게 정했는지를 기록한다.

### 1.2 범위
1단계(서버 없는 브라우저 저장 웹앱)와 2단계(Supabase 기기 간 백업). 결제·푸시·관리자 화면은 범위 밖(SRS 1.2).

### 1.3 참조 문서
SRS v0.2, 비즈니스정책서 v0.4, DESIGN.md, 데이터베이스설계서 v0.2, API설계서 v0.2.

### 1.4 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 같이 쓰기 기준 (보관) |
| 0.2 | 2026-11-27 | [placeholder] | 혼자 쓰기 기준 재작성. 1단계는 서버 없음, 2단계 Supabase는 백업 용도. 시연용 로그인, Vercel 정적 배포 |

### 1.5 용어 정의

| 용어 | 정의 |
|---|---|
| 저장소 어댑터(Store) | 화면 코드가 1단계(브라우저)와 2단계(Supabase)를 같은 함수로 부르게 하는 얇은 층 |
| RLS | Row Level Security. 행마다 읽기·쓰기 허용 여부를 DB가 검사 |
| 정적 배포 | 서버 코드 없이 HTML·JS·CSS 파일만 호스팅 |

## 2. 아키텍처 개요

### 2.1 아키텍처 스타일 선택

| 항목 | 선정 | 근거 |
|---|---|---|
| 패턴 | 클라이언트 전용 SPA (1단계) + BaaS 백업 (2단계) | 혼자 쓰는 일기는 서버 없이도 핵심 기능이 성립한다. 1인·단기 과제 |
| 저장 | localStorage(글·설정) + IndexedDB(사진) | 서버 비용 0원, 오프라인 동작 |
| 배포 | Vercel 정적 배포 | 빌드 없이 파일만 올려도 동작, 무료, HTTPS 기본 |

### 2.2 아키텍처 원칙
1. **데이터는 기본적으로 기기 밖으로 나가지 않는다.** 1단계는 네트워크 요청이 글꼴뿐이다.
2. **화면은 저장소를 모른다.** Store 어댑터 하나로 1단계·2단계를 바꾼다.
3. **상수는 한 곳.** 요금제 한도는 `lib/limits.ts`, 색은 `app/globals.css`.
4. **만들지 않는 것을 지킨다.** 서버 API 라우트, 상태관리 라이브러리, 실시간 동기화를 쓰지 않는다.

### 2.3 시스템 컨텍스트 다이어그램

```mermaid
flowchart LR
    U[작성자<br/>브라우저] -->|HTTPS| V[Vercel<br/>정적 파일]
    U --> B[(브라우저 저장소)]
    U -.->|2단계| S[(Supabase<br/>Auth · Postgres · Storage)]
    V -->|CSS| G[Google Fonts]
```

### 2.4 컨테이너 다이어그램

| 컨테이너 | 책임 | 기술 |
|---|---|---|
| 웹앱 | 화면, 하늘 장면, 달력, 대화 변환, 그림판, 사진 줄이기 | Next.js(정적 내보내기) + TypeScript + Canvas. 과제 시안은 단일 HTML |
| 브라우저 저장소 | 페이지·조각·설정·로그인 정보, 사진 | localStorage, IndexedDB |
| Supabase (2단계) | 익명 계정, 백업 테이블, 사진 파일 | Auth, Postgres + RLS, Storage 비공개 버킷 |

### 2.5 컴포넌트 다이어그램

```mermaid
flowchart TB
    subgraph 웹앱
        UI[화면 컴포넌트<br/>SkyScene · Calendar · DayPanel · OpenDialog · WorkGrid · Composer · ProfileStrip]
        F[기능 로직<br/>date · chatParser · limits · photo · prompts · contactCheck]
        ST[Store 인터페이스]
        L[LocalStore]
        R[SupabaseStore 2단계]
    end
    UI --> F
    UI --> ST
    ST --> L
    ST -.-> R
```

## 3. 기술 스택

| 영역 | 선택 | 버전 정책 |
|---|---|---|
| 프레임워크 | Next.js App Router (`output: 'export'`) | 출시 2주 지난 안정 버전 고정 |
| 언어 | TypeScript strict | |
| 스타일 | CSS 변수(DESIGN.md 토큰) + CSS Modules | 라이브러리 없음 |
| 테스트 | Vitest(단위), Playwright 1.65.0(E2E), axe | 버전 고정 |
| 백업(2단계) | supabase-js | 버전 고정 |
| 배포 | Vercel | |

## 4. 아키텍처 결정 기록 (ADR)

### ADR-001 단일 페이지 + 섹션 스크롤
- **결정:** Home · Work · Calendar를 한 페이지에서 스크롤로 이동하고 위쪽 메뉴가 현재 구역을 따라간다.
- **이유:** 시안에서 확정된 경험. 라우팅·페이지 전환 코드가 필요 없다.
- **결과:** 딥링크는 해시(`#calendar`)로만.

### ADR-002 Store 어댑터 (1단계 로컬, 2단계 Supabase)
- **결정:** `Store` 인터페이스(`listPages`, `getPage`, `savePage`, `deletePage`, `addPiece`…)를 두고 1단계는 `LocalStore`, 2단계는 `SupabaseStore`가 구현한다. 2단계에서도 로컬이 원본이고 서버는 백업이다.
- **이유:** 혼자 쓰는 일기는 오프라인에서도 써져야 한다. 화면 코드를 바꾸지 않고 백업을 붙인다.
- **결과:** 충돌 규칙이 필요하다 → 페이지 단위 `updated_at` 최신 우선 (DDS 5.12).

### ADR-003 사진은 브라우저에서 줄여 IndexedDB에
- **결정:** FileReader → Image → Canvas로 긴 변 900px JPEG(0.82)로 줄이고 IndexedDB에 Blob으로 저장한다. 원본·EXIF는 저장하지 않는다.
- **이유:** localStorage는 약 5MB 한계라 사진 몇 장이면 찬다. Canvas 다시 그리기로 위치 정보도 사라진다.
- **결과:** 과제 시안은 단순화를 위해 localStorage(Data URL)에 저장한다 (GAP-02).

### ADR-004 시연용 로그인은 로컬 저장만
- **결정:** 이름·별명을 localStorage `ch-user`에 저장해 "로그인됨/로그아웃됨"만 보여준다. 비밀번호·서버 검증 없음.
- **이유:** 과제 시연 요구(작성자 요청). 외부 OAuth(시안 이전안: OpenRouter)는 일기 서비스와 관계없고 외부 의존을 만든다.
- **결과:** 보안 기능이 아님을 문서·배포 안내에 명시. 2단계에서 Supabase 익명 계정으로 교체하고 별명은 프로필 표시용으로 남긴다.

### ADR-005 Vercel 정적 배포
- **결정:** 빌드 결과(시안은 `index.html` 한 개)를 Vercel 정적 사이트로 배포한다. `vercel.json`에 보안 헤더 2개.
- **이유:** 무료, HTTPS 기본, 명령 한 줄(`npx vercel`).
- **결과:** 서버 기능이 필요하면(2단계) Supabase가 맡는다.

### ADR-006 디자인 토큰 한 곳
- **결정:** DESIGN.md "Meadow Paper" 토큰을 CSS 변수로만 쓴다. 계절(`body[data-season]`)이 토큰 값을 바꾼다.
- **이유:** 계절 5종 × 라이트/다크 조합을 컴포넌트마다 다루지 않기 위해.

## 5. 보안 아키텍처

| 위협 | 대응 |
|---|---|
| 사용자가 쓴 제목·글이 HTML로 실행 (XSS) | 텍스트로만 출력(`textContent`, React 기본 이스케이프). `innerHTML`에 사용자 문자열을 넣을 때는 이스케이프 함수 필수 |
| 다른 사람이 내 일기를 봄 | 1단계: 데이터가 기기 밖으로 나가지 않음. 2단계: RLS `owner = auth.uid()` |
| 사진 위치 정보 노출 | Canvas 다시 그리기로 EXIF 제거 |
| 시연용 로그인을 보안으로 오해 | 화면·문서에 "이 브라우저에만 기억돼요, 비밀번호 없음" 명시 |
| 전송 구간 | Vercel HTTPS, `X-Content-Type-Options: nosniff`, `Referrer-Policy` |

## 6. 품질 속성

### 6.1 성능
- 첫 화면은 정적 글자 먼저, 하늘 장면은 그다음 시작. 장면은 화면 밖이면 멈춘다(IntersectionObserver).
- 글꼴은 필요한 굵기만 불러온다.

### 6.2 접근성
- `prefers-reduced-motion`이면 장면 정지, 카드 뒤집기·연출 생략.
- 달력 날짜·썸네일·버튼은 모두 `<button>`이고 화면 낭독기 이름을 갖는다.

### 6.3 유지보수성
- Store 어댑터, 한도 상수, 토큰 한 곳 (2.2).

## 7. 배포 아키텍처

```mermaid
flowchart LR
    D[작성자 PC<br/>deploy/cloud-hours] -->|npx vercel --prod| V[Vercel CDN]
    V -->|HTTPS| U[사용자 브라우저]
```

상세 절차는 배포계획서와 `deploy/배포방법.md`.

## 8. 위험과 대응

| 위험 | 영향 | 대응 |
|---|---|---|
| 브라우저 데이터 삭제로 일기 유실 | 높음 | 첫 방문·설정 안내, 2단계 백업 |
| localStorage 용량 초과(사진) | 중간 | IndexedDB, 저장 실패 시 기존 데이터 유지 |
| 카카오톡 복사 형식 변경 | 중간 | 형식 못 찾으면 "이름 없음" 한 덩어리로 받기 |
