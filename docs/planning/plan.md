# Personal Publishing System 기획안

이 문서는 Codex/Orca가 읽는 **정식 기획안**입니다. [`docs/planning/mvp-background.md`](./mvp-background.md)는 `/grill-with-docs`와 `/to-spec`에 넣는 배경 자료입니다. 운영 절차의 실행본은 이미 `main`에 merge된 [`docs/ops/README.md`](../ops/README.md), [`docs/ops/checklist.md`](../ops/checklist.md), [`docs/ops/backlog.md`](../ops/backlog.md)를 따릅니다.

2026-12-02 결정 반영본.

## 목차

- [핵심 권고](#핵심-권고)
- [1. 목표와 운영 사이클](#1-목표와-운영-사이클)
- [2. 역할 정의와 R&R](#2-역할-정의와-rr)
  - [구현 워크플로](#구현-워크플로)
- [3. 사이트 IA](#3-사이트-ia)
- [4. 콘텐츠 모델](#4-콘텐츠-모델)
- [5. 학습 기록 수집 방식](#5-학습-기록-수집-방식)
- [6. SEO·분석, KPI, 운영 리듬](#6-seo분석-kpi-운영-리듬)
  - [운영 점검 항목](#운영-점검-항목)
- [7. Firestore 도입 판단 기준](#7-firestore-도입-판단-기준)
- [8. 단계별 로드맵과 구현 입력](#8-단계별-로드맵과-구현-입력)
- [9. 확정된 결정](#9-확정된-결정)
- [참고 자료](#참고-자료)

## 핵심 권고

1. 정적 우선: Next.js App Router + Velite(MDX, GitHub) 로 시작합니다. 댓글은 MVP에서 giscus 로 붙입니다. Firestore 는 [7장](#7-firestore-도입-판단-기준) 기준을 충족할 때만 붙입니다.
2. 콘텐츠 파이프라인은 Velite 로 확정했습니다. `next.config.mjs`에서 Velite를 먼저 빌드하는 공식 연동(Turbopack 호환) 을 쓰고, `@next/mdx` 나 `next-mdx-remote` 는 쓰지 않습니다.
3. 공개 사이트 레포([jieunsse-blog](https://github.com/Jieunsse/jieunsse-blog))와 공개 devlog 레포([devlog](https://github.com/Jieunsse/devlog))를 분리합니다. devlog에는 민감 정보를 올리지 않고 secret scanning을 켭니다. BlogBot 은 draft PR 만 열고, 사용자가 Vercel Preview 로 검토한 뒤 merge 합니다. main 브랜치 보호가 필수입니다.

## 1. 목표와 운영 사이클

목표는 공부와 개발은 사용자가 직접 하고, 그 기록을 커리어 자산(블로그 글, 포트폴리오, 이력서)으로 바꾸는 과정을 BlogBot 이 관리하는 개인 콘텐츠 운영 시스템입니다.

```mermaid
flowchart LR
  learn["학습·개발\n사용자"] --> collect["기록 수집\nBlogBot · 공개 devlog"]
  collect --> draft["콘텐츠 가공\n공개 레포 draft PR"]
  draft --> review["검토·승인\n사용자 + Preview"]
  review -->|"사용자 merge"| publish["게시\nmerge → Vercel 배포"]
  publish --> update["블로그·포트폴리오 갱신"]
  update --> asset["커리어 자산 축적"]
  asset -.->|"다음 학습 주제"| learn
  update -.->|"방문자 데이터 → 개선과제"| draft
```

실행 절차의 요약은 [`docs/ops/README.md`](../ops/README.md)와 같습니다. BlogBot은 draft pull request만 열고 merge하지 않으며, 게시는 사용자만 `main`에 merge합니다.

### 하이브리드 아키텍처: 콘텐츠와 동적 데이터의 생명주기를 분리

```mermaid
flowchart TD
  next["Next.js App Router\nTailwind CSS · Vercel 배포 · 백엔드 없음"]
  mdx["Velite + MDX + GitHub: 정적 콘텐츠\n기술 블로그 · 프로젝트 포트폴리오 · 자기소개·이력서 · 기술 학습 노트"]
  fs["Firestore: 동적 데이터 (필요시 도입)\n게시글 조회수 · 좋아요 · 방문자 방명록 · 사용자별 북마크\n댓글은 먼저 giscus"]
  next -->|"시작부터 (Phase 1)"| mdx
  next -.->|"조건 충족 시 (Phase 3)"| fs
```

- 정적 콘텐츠는 Git 이력이 곧 버전 관리이고, PR 이 곧 검토 절차입니다.
- 동적 데이터는 방문자가 만들고 자주 바뀌므로 배포와 분리해 저장합니다. 댓글은 GitHub Discussions(giscus)로 먼저 해결합니다.

> **운영 원칙.** BlogBot 은 사용자 승인 없이 게시하지 않습니다. 모든 변경은 draft PR 로 올라가고, 사용자가 Vercel Preview 로 확인한 뒤에만 main 에 merge 합니다.

## 2. 역할 정의와 R&R

세 역할은 처음에는 BlogBot 하나가 번갈아 맡고(PM 이 총괄), 업무량이 늘면 별도 에이전트로 분리합니다. 코드 구현은 사용자가 Orca 안의 Codex로 진행하며, BlogBot과 Codex는 연결되어 있지 않습니다.

### Technical Editor (기술 콘텐츠 편집자)

| 구분 | 내용 |
| --- | --- |
| 책임 | 공개 devlog 레포의 학습 기록(dev log, 노트, 링크) 수집·정리. 기술 검증: 공식 문서·버전·코드 동작 확인, 출처 링크 첨부. 블로그 초안(MDX) 작성, 시리즈·태그 설계. 기존 글 업데이트: 버전 변경, 깨진 링크, 검색 성과 하락 글 리프레시 |
| 입력 | 공개 devlog 레포의 일일 기록, 공개 사이트 레포의 GitHub 커밋·PR 로그, 학습 노트, 공식 문서, Webmaster 의 개선과제 |
| 산출물 | 초안 MDX draft PR (`status: draft` → `review`), 검증 체크 결과(`techVerified`), 업데이트 제안서(무엇을 왜 고치는지) |
| 주기 | 주 1회 기록 수집·초안 1~2건, 월 1회 기존 글 점검 |
| 사용자 승인 | 모든 신규 글과 글 수정의 최종 게시(PR merge). BlogBot 은 merge 하지 않음. 글의 주장·톤·공개 범위(회사·고객 정보 포함 여부) |

### Portfolio Manager (커리어 및 포트폴리오 관리자)

| 구분 | 내용 |
| --- | --- |
| 책임 | 프로젝트 성과 추적(지표, 기여도, 기간, 기술 스택). 프로젝트 MDX 갱신, 케이스 스터디 초안. 이력서와 프로젝트 정보의 정합성 관리(단일 출처). 자기소개·이력서 페이지 갱신 제안 |
| 입력 | 프로젝트 레포·PR·릴리스, devlog 의 성과·회고 항목, 현재 이력서 원본 |
| 산출물 | 프로젝트 MDX 변경 PR, `resumeBullets` 기반 이력서 문구 후보, 정합성 점검표(불일치 목록) |
| 주기 | 프로젝트 마일스톤마다, 월 1회 이력서·프로젝트 동기화 점검 |
| 사용자 승인 | 성과 수치와 기여도 표현(과장·오기 방지). 이력서·자기소개의 모든 변경(사용자가 merge) |

### Webmaster (웹사이트 운영 관리자)

| 구분 | 내용 |
| --- | --- |
| 책임 | 배포 관리: Vercel 프로덕션·Preview 배포 상태 확인. QA: 링크·메타데이터·OG 이미지·모바일 점검. 디자인 QA: Vercel Preview와 Figma 디자인을 스크린샷으로 비교하고, 불일치는 개선 백로그에 기록. SEO: sitemap, robots, 구조화 데이터, Search Console 이슈. 성능·방문자 분석: Core Web Vitals, GSC, GA4 리포트. 유지보수: 의존성·보안 업데이트 제안, 개선 백로그 관리 |
| 입력 | GSC·GA4 읽기 권한(Phase 0 부터 부여), Vercel Analytics·Speed Insights, Preview 배포 URL, 라우트별 Figma 프레임 또는 디자인 스크린샷, 빌드·린트 결과, 사용자가 만든 스펙·티켓 |
| 산출물 | 주간·월간 운영 리포트, 개선 백로그(디자인 불일치·우선순위 포함), grill-with-docs 용 배경 문서, 스펙·티켓 정합성 검토 의견 |
| 주기 | 코드 PR마다 Preview·Figma 비교, 주 1회 리포트와 주요 화면 재점검, 월 1회 SEO·성능 점검, 분기 1회 전략 리뷰 |
| 사용자 승인 | 백로그 우선순위와 다음 구현 사이클 착수. 도메인 변경, 분석 도구·개인정보 정책 변경. main 브랜치 보호 규칙 변경 |

| 담당 | 역할 | 하지 않는 일 |
| --- | --- | --- |
| 사용자 | 학습·개발, Orca에서 Codex로 구현, Figma 디자인, Preview 검토, main merge, 정책·계정 결정 | BlogBot에 구현을 위임하지 않음 |
| BlogBot (PM·리서처) | 리서치와 grill-with-docs 용 배경 문서, 스펙·티켓의 기획 정합성 검토, 콘텐츠 초안 PR, PR·Vercel Preview 검토(Figma 비교 포함), 리포트, 백로그, 3개 역할 총괄 | 승인 없는 게시, Orca에서 코드를 직접 구현, main merge |
| Codex (Orca) | 스펙·티켓 기반 TDD 구현, Figma MCP 구현, 로컬 스크린샷과 디자인이 맞을 때까지 반복 (사용자가 실행) | 콘텐츠 판단, 우선순위 결정, 기획안과의 최종 정합성 판정 |

### 구현 워크플로

구현은 사용자가 Orca 안에서 [Matt Pocock 스킬](https://github.com/mattpocock/skills) 을 쓰는 Codex로 진행합니다. BlogBot은 이 환경에 연결되지 않으므로, 배경 자료를 준비하고 결과물을 검토합니다.

```mermaid
flowchart TD
  docs["1. BlogBot이 연구·배경 문서를 준비"] --> grill["2. 사용자가 Orca에서 /grill-with-docs"]
  grill --> spec["3. /to-spec 후 BlogBot이 정합성 검토"]
  spec --> tickets["4. /to-tickets 후 다시 검토"]
  tickets --> impl["5. Figma 디자인, Figma MCP와 TDD로 구현"]
  impl --> qa["6. PR 후 BlogBot이 Preview와 Figma를 비교"]
```

1. **BlogBot이 연구·배경 문서를 준비한다.** 8장 MVP 배경 문서, 공식 문서 링크, 확정된 결정. 이 자료를 `/grill-with-docs` 입력으로 쓴다. 배경 문서의 저장 위치는 [`docs/planning/mvp-background.md`](./mvp-background.md)이다.
2. **사용자가 Orca에서 `/grill-with-docs` 로 결정을 남긴다.** 배경 문서와 공식 문서를 바탕으로 질문하고, 용어·ADR를 남긴다.
3. **`/to-spec` 으로 스펙을 남기고 BlogBot이 정합성을 검토한다.** 스펙이 기획안·확정 결정과 어긋나는지, 빠진 결정이 있는지를 짚는다. 테스트 시임(seams)도 여기서 합의한다.
4. **`/to-tickets` 로 티켓을 나누고 다시 검토한다.** 트레이서 불릿 슬라이스와 블로킹 관계가 기획 범위와 맞는지 확인한다.
5. **Figma에서 디자인하고, Figma MCP와 TDD로 구현한다.** 로컬 브라우저 스크린샷과 Figma 디자인 스크린샷이 맞을 때까지 반복한다.
6. **PR 후 BlogBot이 Vercel Preview와 Figma를 비교한다.** 불일치는 [`docs/ops/backlog.md`](../ops/backlog.md)에 기록하고 PR에 요약한다. 사용자가 수정 또는 merge를 결정한다.

## 3. 사이트 IA

| 경로 | 목적 | 콘텐츠 소스 | 단계 |
| --- | --- | --- | --- |
| `/` | 한 줄 소개, 대표 프로젝트, 최신 글 | pages, projects, posts | MVP |
| `/blog`, `/blog/[slug]` | 글 목록(태그·시리즈 필터)과 본문, 하단 giscus 댓글 | posts + Discussions | MVP |
| `/tags`, `/tags/[tag]` | 주제별 모아보기 | posts, notes | MVP |
| `/series/[slug]` | 연재 글 묶음과 순서 | posts | MVP |
| `/projects`, `/projects/[slug]` | 프로젝트 카드와 케이스 스터디(문제, 역할, 결과) | projects | MVP |
| `/about`, `/resume` | 자기소개와 이력서(프로젝트 `resumeBullets` 에서 생성) | pages, projects | MVP |
| `/notes`, `/notes/[slug]` | 짧은 학습 노트, maturity 표시 | notes | MVP |
| `/privacy` | 개인정보 처리방침(분석·giscus 고지). 쿠키 배너 없음 | 페이지 | MVP |
| `/rss.xml`, `/sitemap.xml`, `/robots.txt` | 구독과 검색엔진 대응 | 생성 | MVP |
| `/guestbook` | 방문자 방명록 | Firestore | Phase 3 (조건부) |

내비게이션은 Blog, Projects, Notes, About 네 개로 단순하게 시작합니다. 글과 프로젝트는 `relatedProject`, `relatedPosts` 로 서로 연결해 포트폴리오에서 블로그로, 블로그에서 포트폴리오로 이동하게 합니다.

## 4. 콘텐츠 모델

### post (글)

```yaml
---
title: "글 제목"
description: "검색 결과·OG 에 쓰이는 한두 문장 요약 (120자 내외)"
date: 2026-12-02
updated: 2026-12-02        # 내용 갱신 시 변경 -> sitemap lastmod 에 사용
status: draft              # draft | review | published | archived
tags: [nextjs, mdx]
series: "series-slug"      # 선택
seriesOrder: 1             # 선택
cover: ./cover.png         # 선택, 없으면 동적 OG 이미지 사용
sources:                   # 이 글의 원천 기록 (BlogBot 이 채움, 공개 devlog 경로)
  - devlog: 2026-12-01
  - pr: "owner/repo#12"
techVerified:              # Technical Editor 검증 결과
  checkedAt: 2026-12-02
  versions: { next: "16.x", node: "22.x" }
  docs: ["https://nextjs.org/docs/app/guides/mdx"]
relatedProject: "project-slug"   # 선택
---
```

### project (프로젝트)

```yaml
---
title: "프로젝트 이름"
slug: "project-slug"
summary: "한 줄 요약"
status: published          # draft | review | published | archived
featured: true
order: 1
period: { start: 2026-03, end: 2026-09 }   # end 생략 시 진행 중
role: "담당 역할"
team: "개인 | N인"
stack: [Next.js, TypeScript, Tailwind CSS]
links: { repo: "", demo: "", writeup: "" }
metrics:                   # 근거가 있는 수치만
  - label: "LCP"
    value: "2.1s -> 1.2s"
    evidence: "Speed Insights 2026-10"
resumeBullets:             # 이력서 문구의 단일 출처
  - "문구 1"
  - "문구 2"
relatedPosts: [post-slug]
updated: 2026-12-02
---
```

### note (노트)

```yaml
---
title: "노트 제목"
date: 2026-12-02
updated: 2026-12-02
status: draft              # draft | review | published | archived
topic: "nextjs"
tags: [rsc, caching]
maturity: seedling         # seedling | growing | evergreen
related: [note-slug]
promoteTo: ""              # 글로 승격될 때 post slug
source: "devlog/2026-12-01"
---
```

### 레포 폴더 구조

```text
# 공개 사이트 레포: Jieunsse/jieunsse-blog
repo-root/
├─ AGENTS.md                      # Codex·BlogBot 공통 작업 규칙
├─ content/
│  ├─ posts/2026/2026-12-02-slug/index.mdx
│  ├─ projects/project-slug/index.mdx
│  ├─ notes/note-slug.mdx
│  └─ pages/about.mdx            # 자기소개 (원본 기록은 두지 않음)
├─ src/
│  ├─ app/
│  │  ├─ (site)/page.tsx, blog/, tags/, series/, projects/, notes/, about/, privacy/
│  │  ├─ sitemap.ts, robots.ts, rss.xml/route.ts, opengraph-image.tsx
│  │  └─ layout.tsx               # GA4, Vercel Analytics, Speed Insights
│  ├─ components/
│  │  ├─ mdx/                    # 인터랙티브 시각화 (use client)
│  │  ├─ mdx-content.tsx         # Velite 컴파일 결과 렌더링
│  │  └─ giscus.tsx              # 글 하단 댓글 (use client)
│  ├─ lib/content.ts             # 콘텐츠 쿼리, status 필터
│  └─ types/
├─ velite.config.ts
├─ next.config.mjs             # Velite 를 dev/build 시 먼저 실행 (Turbopack 호환)
├─ docs/ops/                     # 주간·월간 리포트, 개선 백로그
└─ .github/PULL_REQUEST_TEMPLATE.md

# 공개 devlog 레포: Jieunsse/devlog (원본 학습 기록, 사이트 레포와 분리)
# RULES.md: 회사 코드·내부 정보, 비밀·API 키, 개인 메모 금지. secret scanning 사용
devlog/
├─ README.md
├─ RULES.md
├─ templates/devlog-entry.md
└─ logs/YYYY/MM/YYYY-MM-DD-slug.md
```

### 상태 흐름: draft → review → published

```mermaid
flowchart LR
  draft["draft\nBlogBot 이 초안 draft PR 작성"] -->|"기술 검증 완료"| review["review\nPreview 로 사용자 검토"]
  review -->|"사용자 merge"| published["published\n사용자 merge 후 프로덕션 포함"]
  review -.->|"수정 요청"| draft
  published -->|"폐기"| archived["archived\n목록·sitemap 제외"]
  published -.->|"업데이트 시작"| draft
```

- 프로덕션 빌드는 `status: published` 이고 `date` 가 지나지 않은 글은 제외합니다.
- 글을 고치면 `updated` 를 갱신하고, 이 값이 sitemap 의 lastModified 가 됩니다.
- 사용자만 `status` 를 published 로 바꾸고 main 에 merge 할 수 있습니다. main 브랜치 보호(직접 push 금지, PR·상태 검사 필수)로 강제합니다. 이 규칙은 [`docs/ops/README.md`](../ops/README.md)의 승인 게이트와 같습니다.

## 5. 학습 기록 수집 방식

기록 부담이 크면 사이클이 멈추므로, 사용자 부담이 낮은 순으로 세 단계를 제안합니다. 1단계만으로도 시작할 수 있습니다. 원본 기록은 모두 공개 devlog 레포에 두되, 민감 정보는 올리지 않습니다. 금지 항목과 실수 시 절차는 [`Jieunsse/devlog`의 `RULES.md`](https://github.com/Jieunsse/devlog)를 따릅니다.

| 단계 | 방법 | 사용자 부담 | BlogBot 이 얻는 것 |
| --- | --- | --- | --- |
| 1 | 공개 devlog 레포에 하루 마무리 5분 dev log (아래 템플릿) | 낮음 | 맥락, 막힌 점, 배운 점, 글감 신호 |
| 2 | 커밋·PR 규칙(Conventional Commits, PR 템플릿의 '배운 점' 칸) | 거의 없음 | 변경 이력, 코드 근거, 성과 후보 |
| 3 | 자유 메모·링크 덤프를 같은 공개 devlog 레포에 쌓음 (민감 정보 제외) | 낮음(정리 불필요) | 원자료. BlogBot 이 구조화 |

```markdown
# Dev Log 2026-12-02
- 오늘 한 일 (1~3줄):
- 막혔던 것 / 해결 방법:
- 새로 알게 된 것 (한 줄로 말할 수 있다면):
- 참고한 링크:
- 관련 프로젝트 / 레포:
- 글감 신호: [ ] 글로 쓸만함  [ ] 노트로만  [ ] 포트폴리오 성과
- 수치(전/후, 시간, 규모 등 있으면):
```

경로는 `logs/YYYY/MM/YYYY-MM-DD-slug.md` 입니다. 예: `logs/2026/12/2026-12-02-nextjs-mdx.md`.

- 공개 사이트 레포에는 게시될 MDX만 놓습니다. 원본 dev log 를 `_inbox/` 로 넣지 않습니다.
- BlogBot 은 매주 공개 devlog를 읽고 글감 후보 목록(제목안, 근거 기록, 예상 독자)을 제안하고, 사용자가 고른 것만 jieunsse-blog에 초안 PR 로 만듭니다. 민감 정보는 초안에서 걸러냅니다.
- 민감 정보(회사 내부 정보, 키, 고객 데이터)는 초안 단계에서 걸러내고, 의심 항목은 사용자에게 확인합니다.

## 6. SEO·분석, KPI, 운영 리듬

### 설정 체크리스트

| 영역 | 설정 | 담당 |
| --- | --- | --- |
| 메타데이터 | `generateMetadata` 로 title·description·canonical·openGraph 설정. `metadataBase` 는 `NEXT_PUBLIC_SITE_URL` | 구현 |
| sitemap·robots | `app/sitemap.ts`, `app/robots.ts` (`lastModified` 는 `updated`) | 구현 |
| OG 이미지 | `opengraph-image.tsx` 로 글별 동적 이미지 | 구현 |
| 도메인 | 처음은 `*.vercel.app`. 자체 도메인은 나중 이전([9장 절차](#나중-자체-도메인으로-올릴-때-search-console-주소-변경)) | 사용자, Webmaster 가이드 |
| Search Console | vercel.app URL 속성 등록·소유권 확인, sitemap 제출. BlogBot 에 읽기 권한 부여 | 사용자 계정, Webmaster |
| GA4 | 속성·데이터 스트림 생성 후 `NEXT_PUBLIC_GA_ID` 주입, `GoogleAnalytics` 추가. BlogBot 에 읽기 권한 부여 | 사용자 계정, 구현 |
| Vercel 지표 | Web Analytics 활성화 + `@vercel/analytics`, Speed Insights 추가 | 사용자, 구현 |
| 개인정보 | `/privacy` 처리방침 페이지로 분석·giscus 고지. 쿠키 동의 배너는 두지 않음 | 구현, 사용자 검토 |

GA4 는 브라우저 history 변경으로 페이지뷰를 자동 측정하므로 Next.js 클라이언트 라우팅에서 수동 pageview 전송은 불필요합니다(Enhanced Measurement 의 history 옵션 확인, 수동 전송 시 중복 주의).

### 운영 점검 항목

게시 전 결과 검토는 BlogBot이 진행합니다. 디자인 비교를 위해 사용자는 라우트에 대응하는 Figma 프레임 또는 디자인 스크린샷을 제공합니다. 로컬에서 맞추는 작업은 사용자가 하고, BlogBot은 배포된 Preview를 기준으로 검토합니다.

실행용 체크리스트는 [`docs/ops/checklist.md`](../ops/checklist.md)이며, 불일치는 [`docs/ops/backlog.md`](../ops/backlog.md)에 남깁니다.

| 점검 | 주기 | 방법 | 산출물 |
| --- | --- | --- | --- |
| 디자인 정합성 | 코드 PR마다 | Vercel Preview 스크린샷과 해당 Figma 프레임(디자인 스크린샷)을 비교 | 불일치를 `docs/ops/backlog.md`에 기록하고 PR에 요약 |
| 디자인 드리프트 | 주 1회, 월간 리뷰에서 한 번 더 | 홈·글·프로젝트·About 등 핵심 화면을 다시 비교 | 누적 불일치를 백로그에 갱신 |
| 기본 QA | 코드 PR마다 | 링크, 메타데이터, OG, 모바일, 스펙·티켓 대비 빠진 범위 | PR 검토 의견 |

### KPI

| 영역 | 지표 | 출처 |
| --- | --- | --- |
| 검색 유입 | 노출수, 클릭수, CTR, 평균 순위, 색인된 페이지 수 | Search Console |
| 방문자 | 세션, 참여 세션, 상위 랜딩 페이지, 유입 채널 | GA4 |
| 성능 | LCP, INP, CLS (Core Web Vitals) | Speed Insights |
| 콘텐츠 생산 | 월 게시 글 수, 업데이트 글 수, 초안→게시 소요 일수 | Git 이력 |
| 포트폴리오 | 성과 지표가 채워진 프로젝트 수, 이력서 불일치 건수 | 점검표 |

목표 수치는 처음 4주의 기준선을 측정한 뒤 월간 리뷰에서 사용자와 함께 정합니다. 트래픽 규모를 모르는 지금은 임의의 숫자를 두지 않습니다. BlogBot 은 GSC·GA4 읽기 권한으로 지표를 직접 수집합니다.

### 주간·월간 운영 리듬

| 주기 | BlogBot 활동 | 산출물 | 사용자 할 일 |
| --- | --- | --- | --- |
| PR마다 | Vercel Preview와 Figma 디자인을 스크린샷으로 비교, 기본 QA, 스펙·티켓 대비 빠진 점 확인 | PR 검토 코멘트, 백로그 항목 | 불일치 수정 또는 merge 판단 |
| 주간 | devlog 수집, 글감 후보 제안, 초안 1~2건, GSC·GA4 지표 요약, 주요 화면 디자인 재점검, 백로그 갱신 | 주간 리포트, 초안 PR | dev log 작성, Preview 검토·merge |
| 월간 | 기존 글 점검(버전·링크·성과 하락), 포트폴리오·이력서 동기화, SEO·성능 점검, 핵심 화면 디자인 정합성 재리뷰 | 월간 리포트, 업데이트 PR | 월간 리뷰에서 우선순위 확정 |
| 분기 | 태그·시리즈 전략, KPI 목표 재설정, Firestore 도입 재평가, 자체 도메인 이전 여부 | 전략 리뷰 문서 | 방향 결정 |

개선 백로그는 [`docs/ops/backlog.md`](../ops/backlog.md) 에 항목, 근거(지표 또는 Figma 불일치), 영향도, 노력, 우선순위, 상태를 한 줄씩 기록합니다. 영향도와 노력으로 정렬해 사용자가 승인한 항목만 다음 구현 사이클(grill-with-docs → to-spec → to-tickets) 의 입력으로 넘깁니다.

## 7. Firestore 도입 판단 기준

| 기능 | 먼저 시도할 대안 | Firestore 가 필요한 경우 |
| --- | --- | --- |
| 조회수 | GA4·Vercel Analytics 지표를 운영 리포트에서 확인 | 글에 조회수를 공개 표시할 가치가 생긴 경우 |
| 좋아요 | 없이 시작 | 방문자 반응을 글 단위로 집계해 보여줄 때 |
| 댓글 | giscus (GitHub Discussions, DB 불필요) — MVP에 포함 | GitHub 계정이 없는 방문자의 참여가 반복적으로 요구될 때 |
| 방명록 | 이메일·링크드인 연락 링크 | 비로그인 방문자의 짧은 글을 받고 싶을 때 |
| 북마크 | 브라우저 localStorage | 기기 간 동기화나 사용자별 데이터가 필요할 때(인증 동반) |

도입 전 점검 항목입니다. 하나라도 불명확하면 도입을 미룹니다.

- [ ] 사용자가 실제로 원한다는 신호가 있는가(요청, 방문자 규모, 상호작용 의지) — 현재: 미확인
- [ ] 정적 대안(giscus, localStorage, 분석 지표)으로 해결되지 않는가 — 댓글은 giscus로 먼저 해결
- [ ] 스팸·남용 대응(Security Rules, App Check, 모더레이션)을 설계했는가 — 도입 전 설계 필요
- [ ] 무료 한도 안에서 운영 가능한가: 저장 1 GiB, 읽기 일 50,000, 쓰기 일 20,000, 삭제 일 20,000, 송신 월 10 GiB — Firebase 문서 기준, 무료 DB 는 프로젝트당 1개
- [ ] 예산 알림을 설정했는가(예산은 사용을 막지 않고 알림만 보냄) — 도입 전 설정
- [ ] 개인정보 처리(방문자 데이터 저장) 고지가 준비되었는가 — 도입 전 `/privacy` 갱신

> **권고.** 백엔드 없이 클라이언트에서 Firestore 를 직접 쓰면 보안은 Security Rules 에 달려 있습니다. 이 점이 정적 사이트와 가장 큰 운영 차이이므로, 도입은 별도 설계 문서와 사용자 승인 후 진행합니다.

## 8. 단계별 로드맵과 구현 입력

| 단계 | 범위 | 완료 기준 | 예상 기간 |
| --- | --- | --- | --- |
| Phase 0 · 셋업 | jieunsse-blog + 공개 devlog, RULES.md와 secret scanning, Vercel 프로젝트(vercel.app), main 브랜치 보호, GSC·GA4 속성과 BlogBot 읽기 권한, giscus 앱·Discussions, Orca에 Matt Pocock skills 준비, Figma 파일, dev log 템플릿, AGENTS.md | 빈 사이트가 vercel.app 에 배포되고, PR 없이는 main 에 올릴 수 없음 | 1주 |
| Phase 1 · MVP | 아래 배경 문서를 `/grill-with-docs` 입력으로 쓰고, to-spec → to-tickets → TDD로 구현. Velite, 라우트, SEO, GA4, Vercel 지표, giscus, `/privacy`, Figma 기반 UI | 스펙의 완료 기준 충족, Preview·Figma 검토 완료 | 2~3주 |
| Phase 2 · 운영 | 첫 글 3편과 프로젝트 1~2개 게시, 주간 리포트 시작(GSC·GA4 직접 조회), 백로그 운영, 필요 시 루틴으로 자동화 | 4주 기준선 확보, 월간 리뷰 1회 | 4주~ |
| Phase 3 · 동적 기능·도메인 | 7장 기준 충족 시 Firestore. 필요 시 자체 도메인 + GSC 주소 변경(9장) | 별도 설계서와 사용자 승인 | 조건부 |

예상 기간은 파트타임 기준의 추정치입니다. 아래 문서는 Codex에 붙여 바로 구현시키는 프롬프트가 아니라, 사용자가 Orca에서 `/grill-with-docs` 와 `/to-spec` 을 돌릴 때 쓰는 배경 자료입니다. **저장 위치이자 이 입력의 원본은 [`docs/planning/mvp-background.md`](./mvp-background.md)입니다.** 내용이 달라지면 그 파일을 기준으로 맞춥니다.

### grill-with-docs / to-spec 입력용 MVP 배경 문서

```markdown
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
```

BlogBot은 이 문서를 최신 기획에 맞게 유지하고, 사용자가 만든 스펙·티켓이 기획안과 어긋나지 않는지 검토합니다. 이후 기능 추가는 백로그 항목을 같은 사이클로 나눠 진행합니다.

## 9. 확정된 결정

| 항목 | 결정 | 운영 메모 |
| --- | --- | --- |
| MDX 도구 | Velite | `@next/mdx`, `next-mdx-remote` 대안 경로는 포기. Phase 0에서 Next.js 최신 안정 버전과의 호환을 한 번 확인 |
| 사이트 레포 | Jieunsse/jieunsse-blog (공개). 저장소 이름은 blog이지 site가 아님 | https://github.com/Jieunsse/jieunsse-blog. giscus는 이 공개 레포의 Discussions를 씀 |
| devlog 레포 | Jieunsse/devlog 도 공개 | https://github.com/Jieunsse/devlog. 회사 코드·내부 기밀, 비밀·API 키·토큰, 개인 정보·사적 메모는 올리지 않는다. GitHub secret scanning·push protection과 gitleaks 액션을 켠다. 실수로 올라가면 즉시 삭제·키 교체 후 RULES.md 절차를 따른다 |
| 도메인 | 처음은 기본 `*.vercel.app` | `NEXT_PUBLIC_SITE_URL` 로 분리. 자체 도메인은 나중 이전하며, 아래 주소 변경 절차를 따른다 |
| Git 권한 | BlogBot 은 draft PR 만 생성. 사용자만 merge | main 브랜치 보호(직접 push 금지, PR·상태 검사 필수) 필수 |
| 언어 | 한국어 단일 | html lang은 `ko`, locale 은 `ko_KR`. 이중 언어 필드는 스키마에 두지 않음 |
| 분석 접근 | BlogBot 에 GSC·GA4 읽기 권한을 처음부터 부여 | 주간 리포트는 직접 조회. 쓰기 권한은 부여하지 않음 |
| 개인정보 | `/privacy` 처리방침 페이지만. 쿠키 동의 배너 없음 | GA4·Vercel Analytics·Speed Insights·giscus 사용을 페이지에 명시 |
| 댓글 | 먼저 giscus | Firestore 댓글은 7장 기준을 충족할 때만 재검토 |
| 구현 워크플로 | 사용자가 Orca의 Codex + Matt Pocock 스킬로 구현. BlogBot은 연결되지 않음 | 배경 문서 → grill-with-docs → to-spec → to-tickets → TDD. UI는 Figma가 기준, 구현 후 BlogBot이 Preview와 비교 |

### 나중 자체 도메인으로 올릴 때: Search Console 주소 변경

처음에는 vercel.app 에서 검색·분석을 시작합니다. 자체 도메인으로 옮길 때는 아래 순서로 신호를 유지합니다. 이전할 때까지는 `NEXT_PUBLIC_SITE_URL` 만 가리키게 두었다가, 옮기는 시점에 한꺼번에 바꿉니다.

1. **자체 도메인을 Vercel에 연결하고 canonical 하나를 정한다.** www 또는 apex 중 하나. 나머지 변형은 영구 리디렉션한다.
2. **vercel.app 호스트에서 새 도메인으로 경로를 유지하는 영구(301 또는 308) 리디렉션을 건다.** Vercel Deployment Protection 이 Googlebot 을 막지 않는지 확인한다.
3. **`NEXT_PUBLIC_SITE_URL`·canonical·sitemap·robots·OG 를 새 도메인으로 바꾸고 다시 배포한다.** 사이트가 한 주소만 가리키게 한다.
4. **Search Console에 새 속성을 추가하고 소유권을 확인한다.** 도메인 속성은 DNS TXT 가 편하다. 기존 vercel.app 속성 인증 토큰은 이전이 끝날 때까지 유지한다. 두 속성 모두 같은 Google 계정의 소유여야 한다.
5. **새 속성에 sitemap을 제출한 뒤, 기존 속성에서 주소 변경 알림 도구를 실행한다.** 리디렉션이 살아 있는 뒤에 진행한다. 경로 단위 속성이 아닌, 호스트·도메인 수준 속성에서만 쓸 수 있다.
6. **리디렉션을 적어도 180일 유지하고 검색 트래픽을 감시한다.** Google 검색 트래픽이 기존 주소로 계속 들어오면 더 길게 유지한다. 사이트 이동 가이드는 가능한 한 오래 유지를 권장한다.

자세한 절차는 Search Console 도움말과 사이트 이동 가이드를 따른다.

- https://support.google.com/webmasters/answer/9370220
- https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes

## 참고 자료

MDX 도구는 Velite 로 확정했습니다. Phase 0에서 최신 Next.js 안정 버전과의 호환을 다시 확인합니다.

- [Matt Pocock skills (grill-with-docs, to-spec, to-tickets, tdd)](https://github.com/mattpocock/skills)
- [Velite: Quick Start](https://velite.js.org/guide/quick-start)
- [Velite: Next.js 연동 (Turbopack 호환 방식)](https://velite.js.org/guide/with-nextjs)
- [Velite: MDX 지원](https://velite.js.org/guide/using-mdx)
- [Next.js: 메타데이터 파일 규약](https://nextjs.org/docs/app/api-reference/file-conventions/metadata)
- [Next.js: sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)
- [Next.js: 서드파티 라이브러리 (GA4·GTM)](https://nextjs.org/docs/app/guides/third-party-libraries)
- [Vercel Web Analytics 시작하기](https://vercel.com/docs/analytics/quickstart)
- [Search Console: 사이트 소유권 확인](https://support.google.com/webmasters/answer/9008080)
- [Search Console: 주소 변경 알림 도구](https://support.google.com/webmasters/answer/9370220)
- [Google: URL 변경이 있는 사이트 이동](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Firestore 사용량·한도](https://firebase.google.com/docs/firestore/quotas)
- [giscus](https://giscus.app/ko)
