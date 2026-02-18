# Notion CMS 뉴스레터 아카이빙 사이트 개발 로드맵

비개발자도 Notion에서 콘텐츠를 쉽게 관리할 수 있는 개인 뉴스레터 아카이브 사이트 MVP

## 개요

Notion CMS 뉴스레터 아카이빙 사이트는 1인 콘텐츠 크리에이터를 위한 공개 읽기 전용 아카이브 사이트로 다음 기능을 제공합니다:

- **뉴스레터 목록 조회 (F001)**: Notion 데이터베이스와 연동된 카드 그리드 목록
- **뉴스레터 상세 조회 (F002)**: Notion 블록을 마크다운으로 변환하여 본문 렌더링
- **카테고리 필터링 (F003)**: 카테고리/태그별 뉴스레터 필터링
- **텍스트 검색 (F004)**: 제목, 요약 기반 검색
- **페이지네이션 (F005)**: 10개 단위 페이지 분할
- **SEO 최적화 (F006)**: 동적 메타 태그, Open Graph, JSON-LD, Sitemap
- **Notion CMS 연동 (F007)**: ISR 캐싱 전략 기반 자동 동기화
- **반응형 디자인 (F008)**: 모바일/태블릿/데스크톱 최적화
- **다크모드 (F009)**: next-themes 기반 테마 전환

## 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack)
- **Runtime**: React 19.1.0 + TypeScript 5
- **Styling**: TailwindCSS v4 + shadcn/ui (new-york style)
- **CMS**: Notion API (@notionhq/client) + notion-to-md + react-markdown
- **Theme**: next-themes (다크모드)
- **Deploy**: Vercel (ISR)

## 개발 워크플로우

1. **작업 계획**
   - 기존 코드베이스를 학습하고 현재 상태를 파악
   - 새로운 작업을 포함하도록 `ROADMAP.md` 업데이트
   - 우선순위 작업은 마지막 완료된 작업 다음에 삽입

2. **작업 생성**
   - 기존 코드베이스를 학습하고 현재 상태를 파악
   - `/tasks` 디렉토리에 새 작업 파일 생성
   - 명명 형식: `XXX-description.md` (예: `001-setup.md`)
   - 고수준 명세서, 관련 파일, 수락 기준, 구현 단계 포함
   - API/비즈니스 로직 작업 시 "## 테스트 체크리스트" 섹션 필수 포함 (Playwright MCP 테스트 시나리오 작성)
   - 예시를 위해 `/tasks` 디렉토리의 마지막 완료된 작업 참조

3. **작업 구현**
   - 작업 파일의 명세서를 따름
   - 기능과 기능성 구현
   - API 연동 및 비즈니스 로직 구현 시 Playwright MCP로 테스트 수행 필수
   - 각 단계 후 작업 파일 내 단계 진행 상황 업데이트
   - 구현 완료 후 Playwright MCP를 사용한 E2E 테스트 실행
   - 테스트 통과 확인 후 다음 단계로 진행
   - 각 단계 완료 후 중단하고 추가 지시를 기다림

4. **로드맵 업데이트**
   - 로드맵에서 완료된 작업을 완료로 표시

---

## 개발 단계

### Phase 1: 애플리케이션 골격 구축

> 전체 라우트 구조, 타입 시스템, 공통 레이아웃의 골격을 먼저 완성하여 이후 Phase에서 병렬 개발이 가능하도록 기반을 마련합니다.

- **Task 001: 프로젝트 정리 및 라우트 구조 설정** - 우선순위
  - 불필요한 페이지 제거 (`/login`, `/signup`) 및 관련 컴포넌트 제거 (`login-form.tsx`, `signup-form.tsx`)
  - 불필요한 섹션 컴포넌트 제거 (`hero.tsx`, `features.tsx`, `cta.tsx`)
  - 불필요한 패키지 제거 (`react-hook-form`, `@hookform/resolvers`, `form.tsx` 관련)
  - 필수 패키지 설치 (`@notionhq/client`, `notion-to-md`, `react-markdown`, `remark-gfm`, `rehype-raw`)
  - `@tailwindcss/typography` 개발 의존성 설치
  - 홈페이지 (`/`) 빈 껍데기 재구성
  - 상세 페이지 (`/newsletter/[slug]/page.tsx`) 빈 껍데기 생성
  - `loading.tsx`, `error.tsx`, `not-found.tsx` 골격 파일 생성
  - `next.config.ts`에 Notion 이미지 도메인 허용 설정

- **Task 002: 타입 정의 및 데이터 모델 설계**
  - `src/lib/types/newsletter.ts`: Newsletter 타입 인터페이스 정의 (id, title, date, category, thumbnail, summary, slug, content)
  - `src/lib/types/api.ts`: Notion API 응답 타입 및 페이지네이션 타입 정의
  - `src/lib/types/index.ts`: 타입 re-export 배럴 파일
  - `src/lib/env.ts` 업데이트: `NOTION_API_KEY`, `NOTION_DATABASE_ID` 환경변수 스키마 추가
  - `src/lib/constants.ts`: 페이지 사이즈(10), ISR revalidate 값(3600/7200), 사이트 메타데이터 상수 정의

- **Task 003: 공통 레이아웃 재구성**
  - `header.tsx` 수정: 사이트명 변경, 로그인 버튼 제거, 검색 바 자리 확보, 다크모드 토글 유지
  - `footer.tsx` 수정: 뉴스레터 사이트에 맞는 푸터 내용으로 변경
  - `main-nav.tsx` 수정: 불필요한 네비게이션 메뉴 제거, 홈 링크 중심으로 단순화
  - `mobile-nav.tsx` 수정: 모바일 메뉴 단순화
  - `layout.tsx` 수정: 메타데이터 업데이트 (타이틀, 설명 변경), 공통 Header/Footer 레이아웃 적용
  - `src/app/globals.css`: 마크다운 본문 타이포그래피 커스텀 스타일 기반 준비

### Phase 2: UI/UX 완성 (더미 데이터 활용)

> 하드코딩된 더미 데이터로 모든 페이지의 UI를 완성합니다. 이 Phase 완료 시 전체 앱 플로우를 시각적으로 체험할 수 있습니다.

- **Task 004: 더미 데이터 및 뉴스레터 전용 컴포넌트 구현**
  - `src/lib/dummy-data.ts`: 더미 뉴스레터 데이터 10-15개 생성 (다양한 카테고리, 날짜, 썸네일 포함)
  - `src/components/sections/newsletter-card.tsx`: 뉴스레터 카드 컴포넌트 (shadcn/ui Card 기반, 썸네일/제목/날짜/카테고리/요약 표시)
  - `src/components/sections/newsletter-grid.tsx`: 카드 그리드 레이아웃 (반응형: 모바일 1열, 태블릿 2열, 데스크톱 3열)
  - `src/components/sections/category-filter.tsx`: 카테고리 필터 버튼 그룹 (Badge 컴포넌트 활용, 다중 선택)
  - `src/components/sections/search-bar.tsx`: 검색 입력 컴포넌트 (Input + 검색 아이콘)
  - `src/components/navigation/pagination.tsx`: 페이지네이션 컴포넌트 (이전/다음 + 페이지 번호)
  - `src/components/sections/newsletter-skeleton.tsx`: 카드 스켈레톤 로딩 UI

- **Task 005: 홈페이지 UI 완성**
  - 홈페이지(`/`) 전체 레이아웃 구성: 검색 바 + 카테고리 필터 + 뉴스레터 그리드 + 페이지네이션
  - 카테고리 필터 클라이언트 사이드 토글 동작 (더미 데이터 필터링)
  - 검색 바 입력 시 더미 데이터 필터링 (제목/요약 기준)
  - 페이지네이션 UI 동작 (더미 데이터 기반 페이지 분할)
  - 뉴스레터 카드 클릭 시 `/newsletter/[slug]` 라우팅
  - `loading.tsx`: 스켈레톤 UI 적용
  - `error.tsx`: 에러 상태 UI 구현
  - 빈 결과 상태 UI (검색/필터 결과 없음)
  - 반응형 디자인 검증 (모바일/태블릿/데스크톱 브레이크포인트)

- **Task 006: 상세 페이지 UI 완성**
  - 상세 페이지(`/newsletter/[slug]`) 레이아웃 구성: 메타 정보 영역 + 본문 영역 + 네비게이션 영역
  - 메타 정보 표시: 제목, 발행 날짜, 카테고리 배지, 썸네일 이미지
  - 마크다운 본문 렌더링 영역 (`react-markdown` + `remark-gfm` + `rehype-raw` 설정)
  - `@tailwindcss/typography` prose 클래스 적용 및 다크모드 대응 (`prose-invert`)
  - `src/components/navigation/article-nav.tsx`: 이전 글/다음 글 네비게이션 컴포넌트
  - 홈으로 돌아가기 버튼
  - `loading.tsx`: 상세 페이지 스켈레톤 UI
  - `error.tsx`: 상세 페이지 에러 UI
  - 더미 마크다운 콘텐츠로 타이포그래피 스타일 검증 (제목, 리스트, 코드 블록, 인용문, 이미지, 표)
  - 반응형 본문 레이아웃 검증

### Phase 3: 핵심 기능 구현

> 더미 데이터를 실제 Notion API로 교체하고, SEO 최적화를 적용합니다. 각 Task 완료 시 Playwright MCP로 통합 테스트를 수행합니다.

- **Task 007: Notion API 클라이언트 및 데이터 계층 구현** - 우선순위
  - `src/lib/api/notion-client.ts`: Notion API 클라이언트 초기화 (`@notionhq/client`)
  - `src/lib/api/newsletter-api.ts`: 뉴스레터 목록 조회 함수 (필터, 정렬, 페이지네이션 쿼리 빌더)
  - `src/lib/api/newsletter-api.ts`: 뉴스레터 상세 조회 함수 (페이지 메타데이터 + 블록 조회)
  - `src/lib/api/notion-mapper.ts`: Notion 속성 → TypeScript 타입 변환 유틸리티 (title, date, multi_select, rich_text, files 파싱)
  - `src/lib/api/markdown.ts`: notion-to-md 기반 블록 → 마크다운 변환 파이프라인
  - Notion API 에러 핸들링 (Rate Limiting, 인증 실패, 네트워크 오류)
  - Playwright MCP를 활용한 API 응답 구조 검증 테스트

- **Task 008: 홈페이지 Notion API 연동**
  - 홈페이지를 서버 컴포넌트로 전환, ISR 적용 (`revalidate: 3600`)
  - 더미 데이터를 Notion API 목록 조회로 교체
  - 카테고리 필터링: Notion API `multi_select` 필터 쿼리 구현
  - 텍스트 검색: Notion API `title`/`rich_text` 검색 쿼리 구현
  - 커서 기반 페이지네이션: Notion API `start_cursor` + `page_size` 활용
  - URL 쿼리 파라미터 연동 (카테고리, 검색어, 페이지를 URL로 관리)
  - 빈 데이터베이스 및 API 오류 시 폴백 UI
  - Playwright MCP를 활용한 홈페이지 E2E 테스트 (목록 렌더링, 필터링, 검색, 페이지네이션)

- **Task 009: 상세 페이지 Notion API 연동**
  - 상세 페이지 서버 컴포넌트로 구현, ISR 적용 (`revalidate: 7200`)
  - Notion 페이지 조회 → 메타데이터 렌더링
  - Notion 블록 조회 → notion-to-md 변환 → react-markdown 렌더링
  - `generateStaticParams`: 빌드 시 주요 페이지 사전 생성
  - 이전 글/다음 글 네비게이션 데이터 연동 (발행일 기준 정렬)
  - 존재하지 않는 slug 처리 (`notFound()`)
  - Notion 이미지 URL 처리 (만료 대응 전략)
  - Playwright MCP를 활용한 상세 페이지 E2E 테스트 (본문 렌더링, 네비게이션, 404 처리)

- **Task 010: SEO 최적화 구현**
  - 홈페이지 동적 메타데이터: `generateMetadata` 함수 구현
  - 상세 페이지 동적 메타데이터: 뉴스레터 제목/요약/썸네일 기반 Open Graph 태그
  - `src/app/sitemap.ts`: Notion 데이터베이스 기반 동적 Sitemap 생성
  - `src/app/robots.ts`: robots.txt 설정
  - JSON-LD 구조화 데이터: Article 스키마 (상세 페이지), WebSite 스키마 (홈페이지)
  - 시맨틱 HTML 검증 (`<article>`, `<nav>`, `<main>`, `<header>`, `<footer>`)
  - Playwright MCP를 활용한 메타 태그 및 구조화 데이터 검증 테스트

- **Task 011: 핵심 기능 통합 테스트**
  - Playwright MCP를 사용한 전체 사용자 플로우 테스트 (홈 방문 → 필터링 → 검색 → 카드 클릭 → 상세 페이지 → 이전/다음 글 → 홈으로)
  - API 연동 안정성 검증 (Notion API Rate Limiting 시나리오)
  - 에러 핸들링 및 엣지 케이스 테스트 (빈 데이터, 잘못된 slug, 네트워크 오류)
  - 반응형 레이아웃 테스트 (모바일/태블릿/데스크톱 뷰포트)
  - 다크모드 전환 테스트
  - 접근성 기본 검증 (키보드 네비게이션, 스크린 리더 호환)

### Phase 4: 고급 기능 및 최적화

> 성능 최적화, 접근성 개선, 배포 환경을 구성하여 프로덕션 품질을 달성합니다.

- **Task 012: 성능 최적화 및 접근성 개선**
  - Next.js `<Image>` 컴포넌트 적용: 썸네일 이미지 최적화 (width, height, placeholder, priority)
  - Notion 이미지 리사이징 및 캐싱 전략 수립
  - 번들 사이즈 분석 및 최적화 (`@next/bundle-analyzer`)
  - Core Web Vitals 측정 및 최적화 (LCP, FID, CLS)
  - Lighthouse 성능 점수 90점 이상 달성
  - WCAG 2.1 AA 접근성 준수 검증 (색상 대비 4.5:1, 키보드 네비게이션, aria 속성)
  - 시맨틱 HTML 최종 검증
  - 크로스 브라우저 테스트 (Chrome, Safari, Firefox, Edge)

- **Task 013: Vercel 배포 및 운영 환경 구성**
  - Vercel 프로젝트 생성 및 Git 연동
  - 환경변수 설정 (`NOTION_API_KEY`, `NOTION_DATABASE_ID`, `NEXT_PUBLIC_APP_URL`)
  - 프로덕션 빌드 검증 (`npm run build` 성공 확인)
  - ISR 동작 검증 (Vercel 환경에서 revalidate 확인)
  - 커스텀 도메인 연결 (선택사항)
  - Vercel Analytics 활성화 (선택사항)
  - 배포 후 전체 기능 스모크 테스트

---

## 현재 프로젝트 상태

### 이미 완료된 설정

- Next.js 15.5.3 + React 19.1.0 + TypeScript 5 프로젝트 초기화
- TailwindCSS v4 + shadcn/ui (new-york style) 설정
- ESLint + Prettier + Husky + lint-staged 설정
- ThemeProvider (next-themes) 설정
- 기본 레이아웃 컴포넌트 (header, footer, container)
- 기본 네비게이션 컴포넌트 (main-nav, mobile-nav)
- shadcn/ui 컴포넌트: button, card, input, badge, skeleton, dialog, dropdown-menu, sheet, separator, select, alert, avatar, checkbox, label, navigation-menu, progress, sonner

### 정리 필요 항목

- 불필요한 페이지: `/login`, `/signup` (인증 기능 없음)
- 불필요한 컴포넌트: `login-form.tsx`, `signup-form.tsx`, `hero.tsx`, `features.tsx`, `cta.tsx`, `form.tsx`
- 불필요한 패키지: `react-hook-form`, `@hookform/resolvers` (폼 불필요)
- 메타데이터 업데이트 필요: 현재 "NextJS Starter" 타이틀
- 환경변수 추가 필요: `NOTION_API_KEY`, `NOTION_DATABASE_ID`

---

## 참고 문서

- `docs/PRD.md` - 프로젝트 요구사항 정의서 (F001~F009)
- `docs/guides/project-structure.md` - 폴더 구조 및 네이밍 가이드
- `docs/guides/styling-guide.md` - TailwindCSS v4 + shadcn/ui 스타일링 가이드
- `docs/guides/component-patterns.md` - 컴포넌트 작성 패턴 가이드
- `docs/guides/nextjs-15.md` - Next.js 15.5.3 App Router 가이드
- `CLAUDE.md` - 개발 지침 메인 문서
