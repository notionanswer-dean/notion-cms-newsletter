# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

Notion을 CMS로 활용하는 개인 뉴스레터 아카이빙 사이트. 공개 읽기 전용 사이트로 인증 기능 없음.
비개발자가 Notion에서 콘텐츠를 관리하고, 사이트에 자동 반영되는 것이 핵심 목적.

## 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack)
- **Runtime**: React 19.1.0 + TypeScript 5
- **Styling**: TailwindCSS v4 + shadcn/ui (new-york style, neutral base color)
- **CMS**: Notion API (`@notionhq/client`) + `notion-to-md` + `react-markdown`
- **Theme**: next-themes (다크모드)
- **Linting**: ESLint (next/core-web-vitals + prettier) + Prettier + Husky + lint-staged

## 명령어

```bash
npm run dev           # 개발 서버 (Turbopack)
npm run build         # 프로덕션 빌드 (Turbopack)
npm run lint          # ESLint 검사
npm run lint:fix      # ESLint 자동 수정
npm run format        # Prettier 포맷팅
npm run format:check  # Prettier 검사
npm run typecheck     # TypeScript 타입 체크
npm run check-all     # typecheck + lint + format:check 통합 실행

npx shadcn@latest add [component]  # shadcn/ui 컴포넌트 추가
```

## 아키텍처

### 페이지 구조 (2페이지 MVP)

- **홈페이지** (`/`): 뉴스레터 카드 그리드, 카테고리 필터, 텍스트 검색, 페이지네이션
- **상세 페이지** (`/newsletter/[slug]`): Notion 블록 → 마크다운 본문 렌더링, 이전/다음 글 네비게이션

### 소스 구조

- `src/app/` - App Router 페이지 (page.tsx, layout.tsx, loading.tsx, error.tsx)
- `src/components/ui/` - shadcn/ui 기본 컴포넌트 (직접 수정 지양)
- `src/components/layout/` - 헤더, 푸터, 컨테이너 등 레이아웃
- `src/components/navigation/` - 메인/모바일 네비게이션
- `src/components/sections/` - 페이지별 섹션 컴포넌트
- `src/components/providers/` - React Context 프로바이더 (테마 등)
- `src/lib/` - 유틸리티, 환경변수 검증, API 클라이언트

### 경로 별칭

`@/*` → `./src/*` (tsconfig.json). 상대 경로 대신 항상 `@/` 사용.

### Notion CMS 연동

- Notion API Rate Limiting: 3req/s → ISR 캐싱 전략 필수 (홈 1시간, 상세 2시간)
- 환경변수: `NOTION_API_KEY`, `NOTION_DATABASE_ID`
- 데이터 흐름: Notion DB → `@notionhq/client` → `notion-to-md` → `react-markdown` 렌더링

### 스타일링

- TailwindCSS v4: 설정파일 없는 새 엔진, `globals.css`에서 `@import 'tailwindcss'`로 임포트
- CSS 변수 기반 테마: `globals.css`의 `:root` / `.dark`에 oklch 색상 정의
- 조건부 클래스: `cn()` 유틸리티 (`clsx` + `tailwind-merge`) 사용
- 인라인 스타일 사용 금지, Tailwind 유틸리티 클래스만 사용

## 컨벤션

- 파일명: kebab-case (`user-profile.tsx`)
- 컴포넌트명: PascalCase, named export 기본 (페이지는 default export)
- 폴더명: kebab-case 소문자
- 응답/주석/커밋: 한국어
- 변수명/함수명: 영어
- import 순서: 외부 라이브러리 → `@/` 내부 경로 → 상대 경로
- 파일 크기: 300줄 이하 권장

## 개발 문서

- `docs/PRD.md` - 프로젝트 요구사항 (기능 명세 F001~F009)
- `docs/ROADMAP.md` - 개발 로드맵 (Phase 1~4, Task 001~013)
- `docs/guides/project-structure.md` - 폴더 구조 및 네이밍
- `docs/guides/styling-guide.md` - TailwindCSS v4 + shadcn/ui 스타일링
- `docs/guides/component-patterns.md` - 컴포넌트 작성 패턴
- `docs/guides/nextjs-15.md` - Next.js 15.5.3 App Router 가이드

## 작업 완료 체크리스트

```bash
npm run check-all   # 모든 검사 통과 확인
npm run build       # 빌드 성공 확인
```
