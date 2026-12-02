# 문서 성격: grill-with-docs / to-spec 입력용 배경 문서

이 문서는 Orca 안의 Codex에 붙여 바로 구현을 시키는 프롬프트가 아니다.
사용자가 Matt Pocock 스킬(https://github.com/mattpocock/skills) 의 /grill-with-docs 에 넣는 연구·배경 자료다.
그릴링으로 결정을 남긴 뒤 /to-spec 으로 스펙을 남기고, /to-tickets 로 트레이서 불릿 티켓으로 나눈다. 구현은 /implement 또는 /tdd 로 테스트 먼저 진행한다.
UI의 기준은 Figma 디자인이다. 구현은 Figma MCP 를 쓰고, 로컬 브라우저 스크린샷과 Figma 디자인 스크린샷이 맞을 때까지 반복한다.
BlogBot과 Orca Codex는 연결되어 있지 않다. BlogBot은 스펙·티켓이 이 기획안과 맞는지 검토하고, PR의 Vercel Preview와 Figma를 비교해 불일치를 백로그에 남긴다.

# 작업: Personal Publishing System MVP 구현

## 목표
개인 포트폴리오와 기술 블로그를 통합한 정적 사이트. 백엔드 없음. Vercel 배포. 언어는 한국어 단일(<html lang="ko">).

이 작업의 대상은 공개 사이트 레포(https://github.com/Jieunsse/jieunsse-blog)만이다. 원본 학습 기록은 별도의 공개 devlog 레포(https://github.com/Jieunsse/devlog)에 두며, 사이트 레포에 _inbox/ 를 만들지 말 것. devlog에는 회사 코드·내부 정보, 비밀·API 키, 개인 메모를 올리지 말 것.

## 스택
- Next.js (App Router, 최신 안정 버전), TypeScript, Tailwind CSS
- 콘텐츠 파이프라인: Velite (공식 문서 기준). @next/mdx, next-mdx-remote 는 사용하지 말 것
- 분석: GA4(@next/third-parties/google 의 GoogleAnalytics), @vercel/analytics, @vercel/speed-insights
- 댓글: giscus (GitHub Discussions). Firestore·인증·조회수·좋아요·방명록·북마크는 범위 아님

## Velite 연동
- velite 는 devDependency. package.json 에 "type": "module"
- next.config.mjs 에서 dev/build 시 Velite를 먼저 실행한다. Turbopack과 호환되는 공식 방식(top-level await)을 쓸 것. Webpack 플러그인 방식은 쓰지 말 것.
  문서: https://velite.js.org/guide/with-nextjs

const isDev = process.argv.indexOf('dev') !== -1
const isBuild = process.argv.indexOf('build') !== -1
if (!process.env.VELITE_STARTED && (isDev || isBuild)) {
  process.env.VELITE_STARTED = '1'
  const { build } = await import('velite')
  await build({ watch: isDev, clean: !isDev })
}

- tsconfig 경로 별칭: @/.velite → ./.velite
- .gitignore 에 .velite, public/static 추가
- velite.config.ts 에 strict: true. 스키마 검증 실패, slug 중복, 필수 필드 누락 시 빌드 실패
- MDX 코드는 s.mdx() 로 컴파일하고, components/mdx-content.tsx 에서 렌더링 (공식 Velite MDX 가이드 그대로). MDX 안에서 컴포넌트를 import 하지 않고, 공유 컴포넌트는 MDXContent 에 주입

## Velite 컬렉션·스키마 (velite.config.ts)
컬렉션 4개: posts (content/posts/**/*.mdx), projects (content/projects/**/*.mdx), notes (content/notes/**/*.mdx), pages (content/pages/**/*.mdx).

Velite s (확장 Zod) 를 쓰고, slug 는 s.slug('컬렉션이름') 또는 s.path() 로 유일하게. 날짜 필드는 s.isodate(). 커버 이미지는 s.image().optional(). 본문은 code: s.mdx().

post 필수: title, description, date, updated, status (draft | review | published | archived), tags(문자열 배열, 기본 []). 선택: series, seriesOrder, cover, sources, techVerified, relatedProject.

project 필수: title, slug, summary, status, featured, order, period.start, role, team, stack, updated. 선택: period.end, links(repo/demo/writeup), metrics[{label,value,evidence}], resumeBullets, relatedPosts.

note 필수: title, date, updated, status, topic, tags, maturity (seedling | growing | evergreen). 선택: related, promoteTo, source.

pages: about 등 정적 페이지용. title, description, updated, code.

언어/번역 필드(lang, translationOf) 는 두지 말 것. 콘텐츠는 한국어만.

## 라우트
/, /blog, /blog/[slug], /tags, /tags/[tag], /series/[slug],
/projects, /projects/[slug], /notes, /notes/[slug], /about, /resume(또는 /about 내 섹션),
/privacy, /rss.xml, /sitemap.xml, /robots.txt

내비게이션: Blog, Projects, Notes, About. 푸터에 개인정보 처리방침 링크.
글과 프로젝트는 relatedProject, relatedPosts 로 서로 연결.

## 콘텐츠 필터·프리뷰
- src/lib/content.ts 에서 status === "published" 이고 date <= 오늘 인 항목만 프로덕션에 포함
- Preview 배포(VERCEL_ENV=preview 또는 CONTENT_PREVIEW=true) 와 로컬 dev 에서는 draft·review 를 포함하되, 목록에 상태 배지를 보여 주기
- archived 는 어느 환경에서도 목록·sitemap·RSS에서 제외. 직접 URL 접근 시 404

## MDX UX
- 코드 하이라이트(shiki 등), 목차, 헤딩 앵커, 외부 링크 처리
- components/mdx 에 인터랙티브 샘플 1개 (use client, 차트 또는 단계별 시각화)
- 이미지는 next/image 최적화, alt 필수

## SEO·메타데이터
- NEXT_PUBLIC_SITE_URL(초기값: https://<project>.vercel.app) 을 metadataBase·canonical·sitemap·robots·OG URL 의 유일 출처로 씀
- generateMetadata 로 페이지별 title/description/canonical/openGraph. 한국어 locale: "ko_KR"
- app/sitemap.ts: published URL만, lastModified 는 frontmatter updated
- app/robots.ts: 전 경로 허용, sitemap 위치 지정
- opengraph-image.tsx 로 글·프로젝트별 동적 OG 이미지 (커버 없을 때)
- 글에 JSON-LD (BlogPosting), 필요 시 프로젝트는 CreativeWork
- Search Console 소유권 확인은 DNS 또는 메타 태그를 환경변수로 삽입할 수 있게 구조. 태그를 쓰는 경우 환경변수로 제어

## 분석
- NEXT_PUBLIC_GA_ID 가 있을 때만 GoogleAnalytics 를 루트 레이아웃에 붙임. 수동 pageview 전송 금지(검색 중복). Enhanced Measurement 의 history 기반 페이지 변경을 설명에 기록
- @vercel/analytics 의 Analytics, @vercel/speed-insights 의 SpeedInsights 를 루트 레이아웃에 추가
- 주요 이벤트: 외부 링크 클릭, 이력서 다운로드, 프로젝트 데모 클릭
- 쿠키 동의 배너는 만들지 말 것. 분석 도구 사용 내용은 /privacy 페이지에 한국어로 명시 (GA4, Vercel Analytics, Speed Insights, giscus/GitHub)

## giscus
- /blog/[slug] 하단에만 표시. data-lang="ko", data-mapping="pathname"
- 환경변수: NEXT_PUBLIC_GISCUS_REPO, NEXT_PUBLIC_GISCUS_REPO_ID, NEXT_PUBLIC_GISCUS_CATEGORY, NEXT_PUBLIC_GISCUS_CATEGORY_ID. 값이 없으면 위젯을 렌더링하지 않음 (셋업 안내를 깨지 않음)
- Discussions가 켜진 공개 레포가 필요함. README에 giscus 앱 설치·카테고리 생성 절차를 적음
- 테마는 사이트 라이트/다크 모드에 맞추거나 preferred_color_scheme

## 브랜치 보호·PR·Preview
- main 직접 push 금지, PR 필수, 상태 검사(lint·타입체크·빌드) 통과 후 merge. merge 권한은 사용자만. README와 AGENTS.md에 이 규칙을 적고, 레포 설정 화면에서 켜는 가이드를 남김
- BlogBot는 브랜치를 만들고 draft PR만 연다. status: draft 면 draft PR, status: review 가 되면 Ready for review로 올림 (사용자 또는 BlogBot가 표시만 변경, merge 는 사용자)
- AGENTS.md: status를 published로 바꾸지 말 것, 비밀·키를 커밋하지 말 것, 콘텐츠는 한국어, 원본 devlog 내용을 공개 레포에 그대로 두지 말 것
- .github/PULL_REQUEST_TEMPLATE.md: Preview URL, status, 검토 항목, 민감 정보 여부
- docs/ops/ 에 weekly.md, monthly.md, backlog.md 템플릿

## 완료 기준
- Lighthouse 모바일 Performance/SEO/Accessibility 90+ (측정값 보고)
- 샘플 post 2, project 1, note 1, about, privacy 로 전 라우트 동작. 글 하단 giscus 컨테이너가 환경변수 있을 때 보임
- 린트·타입체크·빌드 통과, Vercel Preview URL 제공. Preview에서 draft 글이 보이고 프로덕션 빌드에서는 숨길 것
- README: 로컬 실행, 콘텐츠 추가 방법, 환경변수 목록, Velite 연동, 브랜치 보호, giscus 셋업, 초기 도메인은 vercel.app 임을 적음

## 하지 말 것
- Firestore·인증·조회수·좋아요·방명록·북마크 구현
- @next/mdx 또는 next-mdx-remote 도입
- 쿠키 동의 배너, 한·영 이중 언어, 자체 도메인 강제
- 불필요한 UI 라이브러리 추가
- 사용자 승인 없이 status를 published 로 바꾸거나 main 에 직접 push
