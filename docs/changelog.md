---
title: 체인지로그
created: 2026-10-13
updated: 2026-12-15
domain: development
---

# 체인지로그 (릴리스 단위)

사람용 요약 - 릴리스(버전 승격·배포) 단위로만 기록한다. 세부 이력은 `session-log.md`.

## v0.1.4 (2026-12-15, 쇼케이스 배포)

- **맑은 고딕 우선 통일**: 편집 콘텐츠(`font.family.content`)와 `pacsplus` 테마의 굴림을 걷어내고 전체 기준을 맑은 고딕 우선으로 맞췄다 (ADR-0005).
- **버튼 기본 굵기 400 통일**: 모든 버튼(`.sh-btn`)을 600 에서 400(regular)으로 낮추고, 굵게(700)는 제목(타이틀바·패널·대화상자·legend·문서 제목)과 명시적 강조(활성 세그먼트 등)에만 쓰도록 정리했다.
- **부품 CSS 선택자 우선순위 수정**: `.sh-root button` 등 상속 리셋을 `:where(...)` 로 감싸 `.sh-btn`·`.sh-btn--primary`·`.sh-btn--danger`·`.sh-tab` 의 굵기와 글자색이 덮어씌워지지 않게 수정했다.

## v0.1.3 (2026-12-01, 쇼케이스 배포)

- **두 색 평면 아이콘이 데스크톱 앱 기본** — 16 격자(+ 리본 큰 버튼 32 격자 그림), 1px 윤곽 픽셀 맞춤, 색 면 + 같은 색 진한 윤곽.
  팔레트 토큰 `color.icon.*`(파랑·초록·주황·빨강·보라·청록·노랑 × 기본/진한/옅은 + 윤곽·보조선·글자·종이) 52개 출력, 크기 `size.icon-large`(32px).
  SH Form Designer·SH e-Consent 에 실적용(DESIGN.md §7).
- 작은 표시 글자(눈금자 숫자 등)도 10px 미만·돋움 금지, 한글 2024 실측(맑은 고딕 12px = body), Avalonia 는 12 이상(힌팅 Full) — §3.

## v0.1.2 (2026-10-15)

- UI 글꼴을 맑은 고딕 우선으로: 굵은 글자가 흉내 낸 굵게로 번지지 않고 실제 Bold 로 그려짐 (ADR-0004)
- pacsplus 테마 글꼴 목록에 베이스 글꼴이 섞여 나오던 것 정리

## v0.1.0 (2026-10-13)

- sh-classic 첫 판: omd 0.1 형식 DESIGN.md(16절) + DTCG 토큰 + 테마 16종
- 13개 플랫폼 출력: CSS · SCSS · LESS · JS/TS/JSON · Tailwind v3/v4 · DTCG · WPF · Avalonia · iOS · Android · Compose · Flutter
- 웹 부품 CSS, 쇼케이스(도커 http://localhost:8083), 설치 명령 `sh-ds`
