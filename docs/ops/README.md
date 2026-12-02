# 운영 문서

이 저장소(`Jieunsse/jieunsse-blog`)의 콘텐츠·사이트 운영 규칙입니다. 원본 학습 기록은 공개 레포 [`Jieunsse/devlog`](https://github.com/Jieunsse/devlog)에 둡니다.

## 역할

BlogBot이 아래 세 역할을 총괄합니다. 구현은 사용자가 Orca의 Codex로 진행하며, BlogBot과 Codex는 연결되어 있지 않습니다.

### Technical Editor (기술 콘텐츠 편집자)

- 학습 기록 수집, 기술 검증, 블로그 초안 작성, 기존 글 업데이트
- 산출물: 초안 MDX가 담긴 draft pull request

### Portfolio Manager (커리어 및 포트폴리오 관리자)

- 프로젝트 성과 추적, 포트폴리오 업데이트, 이력서와 프로젝트 정보의 정합성 관리

### Webmaster (웹사이트 운영 관리자)

- 배포·QA·SEO·성능 모니터링, 방문자 분석, 유지보수
- Vercel Preview와 Figma 디자인을 스크린샷으로 비교하고, 불일치는 [개선 백로그](./backlog.md)에 기록

자세한 점검 항목은 [운영 체크리스트](./checklist.md)를 따릅니다.

## 운영 사이클

1. 사용자가 학습·개발하고, 공개 devlog에 기록을 남긴다. 민감 정보는 올리지 않는다.
2. BlogBot이 기록을 수집해 글·포트폴리오 초안으로 가공하고, draft pull request를 연다.
3. 사용자가 Vercel Preview로 검토한 뒤 merge한다.
4. 사이트(블로그·포트폴리오)가 갱신되고 커리어 자산이 쌓인다.

구현 작업은 사용자가 Orca에서 Matt Pocock 스킬로 진행합니다. BlogBot은 `grill-with-docs`용 배경 문서를 준비하고, 스펙·티켓의 기획 정합성을 검토한 다음, PR과 Vercel Preview를 검토합니다.

## 승인 게이트

- BlogBot은 draft pull request만 연다. merge하지 않는다.
- 게시(프로덕션 반영)는 사용자만 `main`에 merge한다.
- `main`은 직접 push를 막고, pull request와 상태 검사 통과를 필수로 보호한다.
- 콘텐츠 `status`를 `published`로 바꾸는 merge도 사용자만 한다.

## 관련 문서

- [운영 체크리스트](./checklist.md)
- [개선 백로그](./backlog.md)
- [MVP 배경 문서 (grill-with-docs / to-spec 입력)](../planning/mvp-background.md)
