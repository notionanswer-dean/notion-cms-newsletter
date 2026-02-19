# Development Guidelines

## 프로젝트 개요

### 목적

- Notion을 CMS로 활용하는 공개 읽기 전용 뉴스레터 아카이빙 사이트
- 비개발자가 Notion에서 콘텐츠를 관리하고, 사이트에 자동 반영하는 것이 핵심

### 기술 스택

| 카테고리  | 기술                                             | 버전/설정                          |
| --------- | ------------------------------------------------ | ---------------------------------- |
| Framework | Next.js (App Router + Turbopack)                 | 15.5.3                             |
| Runtime   | React + TypeScript                               | 19.1.0 + 5                         |
| Styling   | TailwindCSS v4 + shadcn/ui                       | new-york style, neutral base color |
| CMS       | @notionhq/client + notion-to-md + react-markdown | -                                  |
| Theme     | next-themes                                      | 다크모드                           |
| Linting   | ESLint + Prettier + Husky + lint-staged          | -                                  |

### 현재 개발 상태

- **Phase 1 미착수**: 스타터킷 보일러플레이트 상태
- **정리 필요**: `/login`, `/signup` 페이지, `login-form.tsx`, `signup-form.tsx`, `hero.tsx`, `features.tsx`, `cta.tsx`, `form.tsx`, `react-hook-form`, `@hookform/resolvers` 제거 예정
- **구현 필요**: Notion API 연동, 뉴스레터 목록/상세 페이지, 카테고리 필터, 검색, 페이지네이션

---

## 프로젝트 아키텍처

### 디렉토리 구조

```
src/
├── app/                          # App Router 페이지
│   ├── layout.tsx                # 루트 레이아웃 (ThemeProvider, 전역 메타데이터)
│   ├── page.tsx                  # 홈페이지 (/)
│   ├── globals.css               # 전역 CSS (TailwindCSS v4 + oklch 테마 변수)
│   └── newsletter/[slug]/        # 상세 페이지 (예정)
│       └── page.tsx
├── components/
│   ├── ui/                       # shadcn/ui 컴포넌트 (자동 생성, 직접 수정 금지)
│   ├── layout/                   # 헤더, 푸터, 컨테이너
│   ├── navigation/               # 메인/모바일 네비게이션, 페이지네이션
│   ├── sections/                 # 페이지별 섹션 컴포넌트
│   ├── providers/                # React Context 프로바이더
│   └── theme-toggle.tsx          # 테마 토글 컴포넌트
└── lib/
    ├── utils.ts                  # cn() 유틸리티 (clsx + tailwind-merge)
    ├── env.ts                    # 환경변수 Zod 스키마 검증
    ├── types/                    # TypeScript 타입 정의 (예정)
    ├── constants.ts              # 상수 정의 (예정)
    └── api/                      # Notion API 클라이언트 (예정)
```

### 페이지 구조 (2페이지 MVP)

| 페이지      | 경로                 | 기능                                                           |
| ----------- | -------------------- | -------------------------------------------------------------- |
| 홈페이지    | `/`                  | 뉴스레터 카드 그리드, 카테고리 필터, 텍스트 검색, 페이지네이션 |
| 상세 페이지 | `/newsletter/[slug]` | Notion 블록 → 마크다운 본문 렌더링, 이전/다음 글 네비게이션    |

### 데이터 흐름

```
Notion Database
  → @notionhq/client (API 호출)
    → notion-to-md (블록 → 마크다운 변환)
      → react-markdown + remark-gfm + rehype-raw (렌더링)
```

### ISR 캐싱 전략

| 페이지      | revalidate   | 이유                |
| ----------- | ------------ | ------------------- |
| 홈페이지    | 3600 (1시간) | 목록 갱신 빈도      |
| 상세 페이지 | 7200 (2시간) | 본문 변경 빈도 낮음 |

---

## 코드 표준

### 네이밍 규칙

| 대상            | 규칙              | 예시                                      |
| --------------- | ----------------- | ----------------------------------------- |
| 파일명          | kebab-case        | `newsletter-card.tsx`, `notion-client.ts` |
| 폴더명          | kebab-case 소문자 | `components/sections/`, `lib/api/`        |
| 컴포넌트명      | PascalCase        | `NewsletterCard`, `CategoryFilter`        |
| 변수명/함수명   | camelCase (영어)  | `fetchNewsletters`, `categoryList`        |
| 타입/인터페이스 | PascalCase        | `Newsletter`, `ApiResponse`               |
| 상수            | UPPER_SNAKE_CASE  | `PAGE_SIZE`, `REVALIDATE_HOME`            |

### 언어 규칙

- 주석: **한국어**로 작성
- 커밋 메시지: **한국어**로 작성
- 코드 내 문자열 (UI 텍스트): **한국어**
- 변수명/함수명/타입명: **영어**

### Export 규칙

- **named export**: 모든 컴포넌트, 유틸리티 함수, 타입에 기본 사용
- **default export**: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`에만 사용

### Import 순서

1. 외부 라이브러리 (`react`, `next`, `lucide-react` 등)
2. `@/` 내부 경로 (`@/components/`, `@/lib/` 등)
3. 상대 경로 (같은 디렉토리 내 파일, 최소화)

### Prettier 설정 (자동 적용)

- 세미콜론 없음 (`semi: false`)
- 작은따옴표 (`singleQuote: true`)
- 탭 너비 2 (`tabWidth: 2`)
- 후행 쉼표 ES5 (`trailingComma: "es5"`)
- 줄 너비 80 (`printWidth: 80`)
- 화살표 함수 괄호 회피 (`arrowParens: "avoid"`)

### 파일 크기 제한

- 단일 파일: **300줄 이하**
- 300줄 초과 시 반드시 컴포넌트/유틸리티 분리

---

## 기능 구현 표준

### 컴포넌트 작성

- Server Component를 기본으로 사용
- `'use client'`는 상태(useState), 이벤트 핸들러, 브라우저 API가 필요한 경우에만 추가
- 데이터 패칭은 반드시 Server Component에서 수행
- 클라이언트 컴포넌트는 별도 파일로 분리하여 서버/클라이언트 경계를 명확히 유지
- Props 인터페이스를 반드시 정의하고 `className?: string` prop을 포함

### Next.js 15.5.3 필수 패턴

- `params`와 `searchParams`는 **Promise 타입**으로 처리 (`await params`, `await searchParams`)
- `cookies()`, `headers()`도 **await** 필수
- ISR: 페이지 파일 내 `export const revalidate = <숫자>` 또는 `fetch` 옵션의 `next.revalidate` 사용

### Notion API 연동 (구현 시)

- `src/lib/api/notion-client.ts`에 Notion 클라이언트 초기화 집중
- `src/lib/api/newsletter-api.ts`에 목록/상세 조회 함수 구현
- `src/lib/api/notion-mapper.ts`에 Notion 속성 → TypeScript 타입 변환 유틸리티 구현
- Rate Limiting (3req/s) 대응을 위해 ISR 캐싱 전략 필수 적용
- 에러 핸들링: Rate Limit, 인증 실패, 네트워크 오류 모두 처리

### 환경변수 관리

- `src/lib/env.ts`에 Zod 스키마로 환경변수 검증
- 새 환경변수 추가 시 `env.ts`의 스키마에 반드시 추가
- 필수 환경변수: `NOTION_API_KEY`, `NOTION_DATABASE_ID`

---

## 프레임워크/라이브러리 사용 표준

### TailwindCSS v4

- `globals.css`에서 `@import 'tailwindcss'`로 임포트 (설정파일 없음)
- `@theme inline` 블록에서 CSS 변수 매핑
- oklch 색상 시스템 사용 (`:root`와 `.dark`에 정의)
- **시맨틱 색상 변수** 사용 필수: `bg-background`, `text-foreground`, `text-muted-foreground`, `bg-primary` 등
- 하드코딩 색상 (`bg-white`, `text-gray-900`, `bg-blue-500` 등) **절대 사용 금지**
- `cn()` 유틸리티로 조건부 클래스 조합 (문자열 연결 금지)
- 인라인 스타일 (`style={}`) **절대 사용 금지**
- 모바일 우선 반응형: 기본 → `md:` (768px) → `lg:` (1024px) → `xl:` (1280px)

### shadcn/ui

- **설치**: `npx shadcn@latest add [component]` 명령어로만 추가
- `src/components/ui/` 디렉토리 파일은 **직접 수정 금지** (shadcn CLI가 관리)
- 컴포넌트 확장 시 `src/components/ui/` 외부에서 래핑하여 확장
- `components.json` 설정: `style: "new-york"`, `rsc: true`, `baseColor: "neutral"`
- 아이콘: `lucide-react` 라이브러리 사용

### next-themes

- `ThemeProvider`는 `src/components/providers/theme-provider.tsx`에 정의
- `layout.tsx`에서 `<html>` 태그에 `suppressHydrationWarning` 필수
- `attribute="class"`, `defaultTheme="system"`, `enableSystem`, `disableTransitionOnChange` 설정 유지

### react-markdown (구현 시)

- `remark-gfm` 플러그인으로 GFM 지원
- `rehype-raw` 플러그인으로 HTML 렌더링 지원
- `@tailwindcss/typography`의 `prose` 클래스로 본문 타이포그래피 스타일링
- 다크모드: `prose dark:prose-invert` 클래스 적용

---

## 워크플로우 표준

### 개발 워크플로우

1. `docs/ROADMAP.md`에서 현재 진행 상태와 다음 작업 확인
2. `/tasks` 디렉토리에 작업 파일 생성 (형식: `XXX-description.md`)
3. 기능 구현 및 단계별 작업 파일 진행 상황 업데이트
4. API/비즈니스 로직 구현 시 Playwright MCP로 E2E 테스트 수행
5. 완료 후 `docs/ROADMAP.md` 업데이트

### 검증 체크리스트

- `npm run typecheck` — TypeScript 타입 검사 통과
- `npm run lint` — ESLint 검사 통과
- `npm run format:check` — Prettier 포맷 검사 통과
- `npm run check-all` — 위 3개 통합 실행
- `npm run build` — 프로덕션 빌드 성공

### Git 커밋

- Husky pre-commit 훅이 `lint-staged` 자동 실행
- lint-staged: `*.{js,jsx,ts,tsx}` → ESLint fix + Prettier, `*.{json,css,md}` → Prettier
- 커밋 메시지는 한국어로 작성

---

## 핵심 파일 상호작용 표준

### 동시 수정 필수 파일 쌍

| 수정 대상                                             | 함께 수정해야 하는 파일                                 | 이유                             |
| ----------------------------------------------------- | ------------------------------------------------------- | -------------------------------- |
| `src/components/navigation/main-nav.tsx`의 `navItems` | `src/components/navigation/mobile-nav.tsx`의 `navItems` | 데스크톱/모바일 메뉴 항목 동기화 |
| `globals.css`의 `:root` 색상 변수                     | `globals.css`의 `.dark` 색상 변수                       | 라이트/다크 테마 색상 쌍 유지    |
| `src/lib/env.ts` 환경변수 스키마                      | `.env.local` 및 `.env.example`                          | 환경변수 일관성                  |
| `components.json`의 `aliases`                         | `tsconfig.json`의 `paths`                               | 경로 별칭 동기화                 |
| `src/lib/types/` 타입 정의                            | 해당 타입을 사용하는 API 함수 및 컴포넌트               | 타입 일관성                      |
| `src/app/layout.tsx` 메타데이터                       | `src/app/page.tsx` 등 개별 페이지 메타데이터            | SEO 일관성                       |
| `package.json` 의존성 추가/제거                       | `npm install` 실행 후 `package-lock.json` 갱신          | 의존성 동기화                    |

### 새 페이지 추가 시 체크리스트

1. `src/app/<경로>/page.tsx` 생성 (default export)
2. `src/app/<경로>/loading.tsx` 생성 (스켈레톤 UI)
3. `src/app/<경로>/error.tsx` 생성 (`'use client'` 필수)
4. 네비게이션 메뉴에 링크 추가 (`main-nav.tsx` + `mobile-nav.tsx` 동시)
5. `docs/ROADMAP.md` 업데이트

### 새 컴포넌트 추가 시 배치 규칙

| 용도               | 배치 위치                           |
| ------------------ | ----------------------------------- |
| shadcn/ui 기본 UI  | `src/components/ui/` (CLI로만 추가) |
| 페이지 레이아웃    | `src/components/layout/`            |
| 네비게이션 관련    | `src/components/navigation/`        |
| 페이지 섹션        | `src/components/sections/`          |
| Context 프로바이더 | `src/components/providers/`         |
| 유틸리티/헬퍼      | `src/lib/`                          |
| 타입 정의          | `src/lib/types/`                    |
| API 클라이언트     | `src/lib/api/`                      |

---

## AI 의사결정 표준

### 컴포넌트 배치 결정

```
새 컴포넌트 생성 시:
├── 순수 UI (비즈니스 로직 없음)?
│   └── YES → shadcn/ui에 있는가?
│       ├── YES → `npx shadcn@latest add` 사용
│       └── NO → `src/components/ui/` 외부에 생성
├── 페이지 구조/래퍼?
│   └── YES → `src/components/layout/`
├── 메뉴/페이지네이션/브레드크럼?
│   └── YES → `src/components/navigation/`
├── 특정 페이지 섹션?
│   └── YES → `src/components/sections/`
└── 전역 상태 프로바이더?
    └── YES → `src/components/providers/`
```

### Server vs Client 컴포넌트 결정

```
컴포넌트 구현 시:
├── useState, useEffect, 이벤트 핸들러 필요?
│   ├── YES → 'use client' 추가
│   └── NO → Server Component 유지
├── 브라우저 API (localStorage, window 등) 사용?
│   └── YES → 'use client' 추가
├── 서드파티 라이브러리가 client-only?
│   └── YES → 'use client' 추가
└── 데이터 패칭만 수행?
    └── YES → Server Component 유지 (async 함수 사용)
```

### 스타일링 결정

```
스타일 적용 시:
├── 색상 지정 → 시맨틱 변수 사용 (bg-background, text-foreground 등)
├── 조건부 클래스 → cn() 유틸리티 사용
├── 반응형 → 모바일 우선 (기본 → md: → lg: → xl:)
├── 컴포넌트 확장 → className prop + cn()으로 병합
└── 새 컴포넌트 → shadcn/ui 컴포넌트 기반으로 확장
```

### 기능 요구사항 우선순위

- `docs/PRD.md`의 기능 명세 (F001~F009) 참조
- `docs/ROADMAP.md`의 Phase/Task 순서 준수
- 현재 Phase 완료 후 다음 Phase 진행

---

## 금지 사항

### 절대 금지

- **인증 기능 추가 금지**: 로그인, 회원가입, 세션 관리 등 (공개 읽기 전용 사이트)
- **Pages Router 사용 금지**: `pages/` 디렉토리 생성, `getServerSideProps`, `getStaticProps` 사용
- **`src/components/ui/` 직접 수정 금지**: shadcn/ui CLI가 관리하는 파일
- **인라인 스타일 사용 금지**: `style={{}}` 속성
- **하드코딩 색상 사용 금지**: `bg-white`, `text-gray-900`, `bg-blue-500` 등 직접 색상 클래스
- **상대 경로 import 금지**: `../../../` 대신 `@/` 경로 별칭 사용 (같은 디렉토리 내 `./` 제외)
- **CSS Modules / styled-components 사용 금지**: TailwindCSS 유틸리티 클래스만 사용
- **`react-hook-form`, `@hookform/resolvers` 사용 금지**: 폼 기능 불필요
- **동기식 params/searchParams 접근 금지**: Next.js 15에서 Promise 타입 (반드시 `await`)
- **`!important` 남용 금지**: Tailwind의 `!` 접두사 최소화
- **`any` 타입 사용 금지**: 명시적 타입 정의 필수

### 지양 사항

- `'use client'` 불필요한 사용 (상태/이벤트 없는 컴포넌트)
- 깊은 폴더 중첩 (4단계 이상)
- 300줄 이상의 단일 파일
- Props 10개 이상의 컴포넌트 (분리 필요)
- 의미 없는 폴더명 (`misc/`, `common/`, `shared/`)
- default export와 named export 혼재 (같은 컴포넌트)

---

## 참고 문서 경로

| 문서              | 경로                                | 용도                       |
| ----------------- | ----------------------------------- | -------------------------- |
| 프로젝트 요구사항 | `docs/PRD.md`                       | 기능 명세 F001~F009        |
| 개발 로드맵       | `docs/ROADMAP.md`                   | Phase 1~4, Task 001~013    |
| 폴더 구조 가이드  | `docs/guides/project-structure.md`  | 네이밍 컨벤션              |
| 스타일링 가이드   | `docs/guides/styling-guide.md`      | TailwindCSS v4 + shadcn/ui |
| 컴포넌트 패턴     | `docs/guides/component-patterns.md` | Server/Client 분리         |
| Next.js 15 가이드 | `docs/guides/nextjs-15.md`          | App Router, async params   |
| 개발 지침         | `CLAUDE.md`                         | 메인 개발 지침             |
