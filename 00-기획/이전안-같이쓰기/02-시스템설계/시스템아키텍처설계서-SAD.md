# 시스템 아키텍처 설계서 (SAD)

## 1. 문서 개요

### 1.1 목적
CLOUD HOURS를 어떤 구조로 만들지, 왜 그렇게 정했는지를 기록한다.

### 1.2 범위
1단계(기기 저장 시연)와 2단계(Supabase 공유) 웹앱 전체. 결제·푸시·관리자 화면은 범위 밖(SRS 1.2).

### 1.3 참조 문서
SRS v0.1, 비즈니스정책서 v0.3, DESIGN.md, 데이터베이스설계서, API설계서.

### 1.4 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|---|---|---|---|
| 0.1 | 2026-11-26 | [placeholder] | 초안 |

### 1.5 용어 정의

| 용어 | 정의 |
|---|---|
| RLS | Row Level Security. Postgres가 행마다 읽기·쓰기 허용 여부를 검사하는 정책 |
| 익명 인증 | Supabase가 이메일 없이 기기마다 사용자 ID를 발급하는 로그인 방식 |
| 저장소 어댑터 | 화면 코드가 1단계(localStorage)와 2단계(Supabase)를 같은 함수로 부르게 하는 얇은 층 |

## 2. 아키텍처 개요

### 2.1 아키텍처 스타일 선택

| 항목 | 선정 | 근거 |
|---|---|---|
| 패턴 | 클라이언트 중심 SPA + BaaS(Supabase) | 1인·단기 과제. 별도 서버 코드를 만들지 않는다 |
| 통신 | supabase-js(REST) + DB 함수(RPC) | 토큰 검사·동시성은 DB 함수 한 곳에서 처리 |
| 배포 | Vercel(정적·서버 컴포넌트) + Supabase 클라우드 | 무료, Next.js 공식 지원 |

### 2.2 아키텍처 원칙
1. **규칙은 데이터 가까이.** 열람·정원·만료처럼 속이면 안 되는 규칙은 RLS와 DB 함수에서 강제한다. 화면 검사는 편의일 뿐이다.
2. **화면은 저장소를 모른다.** 저장소 어댑터 하나로 1단계·2단계를 바꾼다.
3. **상수는 한 곳.** 요금제 한도는 `lib/limits.ts`, 색은 `app/globals.css`.
4. **만들지 않는 것을 지킨다.** 실시간 동기화, 서버 API 라우트, 상태관리 라이브러리를 쓰지 않는다.

### 2.3 시스템 컨텍스트 다이어그램

```mermaid
flowchart LR
    U[멤버<br/>브라우저] -->|HTTPS| V[Vercel<br/>Next.js 웹앱]
    U -->|supabase-js HTTPS| S[(Supabase<br/>Auth · Postgres · Storage)]
    U -.->|초대 링크 복사| K[메신저]
    V -->|Google Fonts CSS| G[fonts.googleapis.com]
```

### 2.4 컨테이너 다이어그램

| 컨테이너 | 책임 | 기술 |
|---|---|---|
| 웹앱 | 화면, 하늘 장면, 대화 변환, 그림판, 파티 모드 | Next.js App Router, TypeScript, Canvas |
| Supabase Auth | 기기별 익명 세션 | 익명 로그인 |
| Supabase Postgres | 다이어리·멤버·페이지·조각, RLS, RPC | Postgres 15+ |
| Supabase Storage | 그림 PNG | 비공개 버킷 + RLS |

### 2.5 컴포넌트 다이어그램

```mermaid
flowchart TB
    subgraph 웹앱
        UI[화면 컴포넌트<br/>SkyScene · DayPage · Composer · Calendar · Settings]
        F[기능 로직<br/>chatParser · reveal · limits · date · prompts]
        ST[저장소 어댑터<br/>Store 인터페이스]
        LS[LocalStore<br/>1단계]
        SS[SupabaseStore<br/>2단계]
        Q[syncQueue<br/>재시도·임시 보관]
    end
    UI --> F
    UI --> ST
    ST --> LS
    ST --> SS
    SS --> Q
    SS --> DB[(Supabase)]
    LS --> L[(localStorage)]
```

## 3. 기술 스택 선정

### 3.1 선정 기준 매트릭스

| 기준 | 가중치 | 설명 |
|---|---|---|
| 하루 안에 익힐 수 있는가 | 높음 | 과제 일정 |
| 무료인가 | 높음 | 비용 0원 |
| 규칙을 서버에서 강제할 수 있는가 | 높음 | 열람 규칙이 핵심 |
| AI 코딩 도구 자료가 많은가 | 중간 | 바이브코딩 |

### 3.2 프론트엔드 기술 선정
Next.js(App Router) + TypeScript strict. 스타일은 CSS Modules + 전역 토큰(`app/globals.css`). 하늘 장면·그림판·파티 모드는 Canvas 2D. 지원 브라우저는 SRS NFR-C01.

### 3.3 백엔드 기술 선정
별도 백엔드 없음. 서버 쪽 로직은 Postgres 함수(RPC)와 RLS 정책.

### 3.4 데이터베이스 기술 선정
Supabase Postgres. 이유: 관계형 데이터(다이어리-멤버-페이지-조각)와 "그날 내가 썼는가" 같은 조건을 SQL 정책으로 표현할 수 있다.

### 3.5 인프라 기술 선정
Vercel(GitHub 연결 자동 배포), Supabase 클라우드. 둘 다 무료 요금제.

### 3.6 대안 기술 및 불채택 사유

| 대안 | 불채택 사유 |
|---|---|
| Firebase | 문서형 DB라 "그날 내가 쓴 조각이 있어야 다른 사람 조각을 읽는다"를 보안 규칙으로 쓰기 번거롭다 (DEC-002) |
| 자체 서버(Express 등) | 1인·단기에 서버 운영 부담 |
| 실시간 구독(Supabase Realtime) | 하루 한 장 리듬에 실시간이 필요 없다. 화면 포커스 시 다시 읽기로 충분 |
| 모바일 앱 | 웹 링크 공유가 빠르다(서비스기획서 5.5) |

## 4. 배포 아키텍처

### 4.1 배포 다이어그램

```mermaid
flowchart LR
    GH[GitHub 저장소] -->|push| VC[Vercel 빌드]
    VC --> PV[Preview URL<br/>브랜치마다]
    VC --> PR[Production URL<br/>main]
    PR --> SB[(Supabase 프로젝트)]
    PV --> SBD[(Supabase 개발 프로젝트)]
```

### 4.2 환경 구성

| 환경 | 용도 | 저장소 | URL |
|---|---|---|---|
| Local | 개발 (`npm run dev`) | 1단계: localStorage / 2단계: Supabase 개발 프로젝트 | localhost:3000 |
| Preview | 브랜치 확인 | Supabase 개발 프로젝트 | Vercel 미리보기 URL |
| Production | 테스트 참여자 사용 | Supabase 운영 프로젝트 | [placeholder: 배포 후 확정] |

### 4.3 CI/CD 파이프라인
GitHub push → Vercel 빌드 → (main이면) 운영 배포. 빌드 전 `npm run lint`, `npm run test`(단위), Playwright E2E는 Preview URL 대상으로 수동 실행. 에이전트 세션에서는 `npm run build`를 실행하지 않는다(AGENTS.md).

### 4.4 인프라 코드(IaC) 전략
DB 스키마·RLS·함수는 `supabase/migrations/*.sql`로 관리한다. 콘솔에서 직접 바꾸지 않는다.

## 5. 아키텍처 결정 기록 (ADR)

### 5.1 ADR 템플릿
원 템플릿 5.1(컨텍스트 / 결정 / 근거 / 결과)을 따른다.

### 5.2 ADR 목록

| ID | 제목 | 상태 |
|---|---|---|
| ADR-001 | Next.js + TypeScript | 승인 |
| ADR-002 | 저장소 어댑터로 1·2단계 분리 | 승인 |
| ADR-003 | 열람 규칙을 RLS로 강제 | 승인 |
| ADR-004 | 회원 가입 대신 익명 인증 + 초대 링크 | 승인 |
| ADR-005 | 실시간 동기화 없이 "다시 읽기" | 승인 |
| ADR-006 | 하늘 장면은 Canvas 2D 한 장 | 승인 |

### 5.3 ADR 상세

#### ADR-001: Next.js + TypeScript
- **컨텍스트:** 과정 AGENTS.md가 Next.js·TypeScript를 기준으로 한다.
- **결정:** App Router, TypeScript strict.
- **근거:** 과정 규칙과 일치, Vercel 배포가 가장 단순.
- **결과:** 개발 중 `npm run dev`만. 서버 컴포넌트는 정적 껍데기에만 쓰고 데이터는 클라이언트에서 읽는다.

#### ADR-002: 저장소 어댑터로 1·2단계 분리
- **컨텍스트:** 1단계는 서버 없이 시연, 2단계는 공유. 화면을 두 번 만들 수 없다.
- **결정:** `Store` 인터페이스(getPage, savePiece, deletePiece, setSky …)와 `LocalStore`·`SupabaseStore` 두 구현.
- **근거:** 같은 화면·같은 테스트로 두 단계를 검증한다.
- **결과:** 1단계의 "예시 멤버"는 `LocalStore`가 미리 넣은 데이터다.

#### ADR-003: 열람 규칙을 RLS로 강제
- **컨텍스트:** "내가 쓰기 전에는 다른 멤버 칸이 안 보인다"가 서비스 핵심(H-002). 화면에서만 가리면 개발자 도구로 보인다.
- **결정:** `pieces` 조회 정책을 `작성자가 나` **또는** `그 페이지에 내 조각이 1개 이상 있음`으로 건다. 개수·종류도 숨기기 위해, 쓴 여부는 별도 함수 `page_status()`가 멤버별 참/거짓만 돌려준다.
- **근거:** 규칙을 데이터 가까이(원칙 1). SRS NFR-S02.
- **결과:** 조각 저장 직후 다시 읽으면 바로 열린다. 테스트는 다른 세션으로 직접 쿼리해 0건인지 본다(TC-SC-002).

#### ADR-004: 회원 가입 대신 익명 인증 + 초대 링크
- **컨텍스트:** EX-007(회원 가입 제외). 그래도 "누가 누구인지"는 서버가 알아야 한다.
- **결정:** 기기마다 Supabase 익명 세션. 다이어리 참여는 초대 토큰으로, 다른 기기 이동은 1회용 기기 연결 링크로.
- **근거:** 가입 화면 없이 링크 하나로 시작. BP-MEMBER-003.
- **결과:** 브라우저 데이터를 지우면 그 기기에서 접속을 잃는다(설정 화면에 안내). 익명 사용자 남용 대비로 Supabase 익명 로그인 속도 제한을 켠다.

#### ADR-005: 실시간 동기화 없이 "다시 읽기"
- **컨텍스트:** 하루 한 장, 몇 시간 간격으로 쓰는 서비스.
- **결정:** 페이지를 열 때, 창에 다시 포커스될 때, 내가 저장한 직후에 다시 읽는다.
- **근거:** 실시간 구독은 연결 관리·비용·테스트 부담만 늘린다.
- **결과:** 친구가 방금 쓴 조각은 다음 갱신 때 보인다(UC-003 4단계).

#### ADR-006: 하늘 장면은 Canvas 2D 한 장
- **컨텍스트:** 눈·비·꽃잎 수백 개와 마우스 반응.
- **결정:** `<canvas>` 하나, requestAnimationFrame, 화면 밖·탭 숨김 시 정지, 동작 줄이기 시 한 장만.
- **근거:** DOM 요소 수백 개보다 가볍다. 기준 화면(`prototype/meadow-paper.html`)에서 이미 검증한 방식.
- **결과:** 접근성 정보는 캔버스가 아닌 HTML 기호 버튼에 둔다.

## 6. 비기능 요구사항 대응 설계

### 6.1 성능 (Performance)
- 첫 화면: 글꼴 `display=swap`, 캔버스는 첫 그리기 후 애니메이션 시작, 입자 수를 화면 면적에 비례.
- 저장: 조각 1건 insert + 페이지 상태 재조회 1회.
- 그림: 800×600 → 400×300 PNG로 줄여 저장.

### 6.2 보안 (Security)
- 모든 테이블 RLS ON. 멤버 확인 함수 `is_member(diary_id)`.
- 초대·기기 토큰: `gen_random_bytes(16)` 16진수, 만료·사용 여부는 RPC 안에서 검사.
- 키: 브라우저에는 anon 키만. service_role 키는 쓰지 않는다.
- 분석 도구: 조각 내용을 보내는 분석 도구를 넣지 않는다(NFR-S05).

### 6.3 확장성 (Scalability)
과제 규모에서 고려하지 않는다. 인덱스는 데이터베이스설계서 6.4.

### 6.4 가용성 (Availability)
무료 요금제, SLA 없음. 저장 실패 시 기기 임시 보관(FR-017)으로 입력 손실을 막는다.

## 7. 통합 패턴

### 7.1 API Gateway 패턴
해당 없음 — Supabase가 단일 진입점이다.

### 7.2 메시지 큐 패턴
해당 없음. 브라우저 안 `syncQueue`가 재시도만 담당한다.

### 7.3 이벤트 버스 패턴
해당 없음.

## 부록

### A. 다이어그램 목록
2.3 컨텍스트, 2.5 컴포넌트, 4.1 배포.

### B. 기술 스택 요약

| 영역 | 기술 |
|---|---|
| 프론트엔드 | Next.js App Router, TypeScript, CSS Modules, Canvas 2D |
| 저장 | localStorage(1단계), Supabase Postgres·Storage(2단계) |
| 인증 | Supabase 익명 인증 |
| 배포 | Vercel |
| 테스트 | 단위: Vitest(예정) / E2E: Playwright 1.65 / 브라우저 조작 확인: Playwright MCP 0.0.85 |

### C. 관련 문서 링크
`../01-요구사항분석/요구사항명세서-SRS.md`, `데이터베이스설계서.md`, `API설계서.md`, `화면설계서.md`.
