# Notion CMS 뉴스레터 아카이브

Notion을 CMS로 활용하는 개인 뉴스레터 아카이빙 사이트입니다.
비개발자도 Notion에서 콘텐츠를 쉽게 관리하고, 사이트에 자동으로 반영됩니다.

## 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack)
- **Language**: TypeScript 5, React 19
- **Styling**: TailwindCSS v4 + shadcn/ui
- **CMS**: Notion API + notion-to-md + react-markdown
- **Deploy**: Vercel (ISR 캐싱)

## 시작하기

### 환경 변수 설정

`.env.local` 파일을 생성하고 다음 값을 설정하세요:

```env
NOTION_API_KEY=your_notion_api_key
NOTION_DATABASE_ID=your_database_id
```

### 개발 서버 실행

```bash
npm install
npm run dev
```

[http://localhost:3000](http://localhost:3000)에서 확인할 수 있습니다.

### 주요 명령어

```bash
npm run dev         # 개발 서버 (Turbopack)
npm run build       # 프로덕션 빌드
npm run check-all   # 타입체크 + 린트 + 포맷 검사
```

## 페이지 구조

| 페이지 | 경로 | 설명 |
|--------|------|------|
| 홈 | `/` | 뉴스레터 카드 그리드, 카테고리 필터, 검색, 페이지네이션 |
| 상세 | `/newsletter/[slug]` | Notion 블록 기반 본문 렌더링, 이전/다음 글 네비게이션 |

## 배포

Vercel에 연결하면 자동 배포됩니다. 환경 변수(`NOTION_API_KEY`, `NOTION_DATABASE_ID`)를 Vercel 프로젝트 설정에 추가하세요.
