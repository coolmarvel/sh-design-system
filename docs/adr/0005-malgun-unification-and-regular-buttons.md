---
title: ADR-0005 맑은 고딕 기준 통일과 버튼 굵기 400 정리
created: 2026-12-15
status: accepted
---

# ADR-0005: 맑은 고딕 기준 통일과 버튼 굵기 400 정리

## 상태

Accepted (2026-12-15, 사용자 결정). ADR-0004 에서 예외로 남겨 둔 `font.family.content` 와 `pacsplus` 테마의 굴림을 걷어내고,
버튼 라벨의 기본 굵기를 400(regular)으로 통일한다.

## 맥락

- ADR-0004(2026-10-15)에서 UI 기본 글꼴(`font.family.ui`)은 맑은 고딕으로 바뀌었지만, `font.family.content`(편집기 본문)와
  `pacsplus` 테마에는 굴림이 남아 있었다. 쇼케이스와 화면에서 굴림이 깨져 보였고, 사용자는 맑은 고딕이 선명하므로
  벤치마킹 대상이었던 `pacsplus` 를 포함해 우리 기준은 맑은 고딕 우선으로 맞추길 원했다.
- 버튼(`.sh-btn`)에 `font-weight: 600` (`--sh-font-weight-semibold`)이 기본으로 들어가 있었다. Windows 의 맑은 고딕은
  600 전용 서체가 없어 600 이 사실상 700(Bold)로 그려진다. 사용자는 굵게(Bold)를 기본 UI 가 아니라 제목과 명시적 강조에만
  쓰고, 버튼도 통일감을 위해 400 으로 맞추길 원했다.

## 결정

- `tokens/base/typography.json` 의 `font.family.content` 를 맑은 고딕 우선(`Malgun Gothic`, `맑은 고딕`, `Apple SD Gothic Neo`,
  `Noto Sans CJK KR`, `Noto Sans KR`, `sans-serif`)으로 바꾼다.
- `tokens/themes/pacsplus.json` 의 `font.family.ui` 굴림 덮어쓰기를 제거해 베이스의 맑은 고딕 우선 목록을 그대로 상속한다.
- `components/css/sh-classic.css` 의 `.sh-btn` 굵기를 `--sh-font-weight-regular` (400)로 바꾼다. 주 버튼·위험 버튼·작은 버튼
  모두 400 을 공유한다.
- 제목(타이틀바·패널 제목·대화상자 제목·그룹 박스 `legend`·문서 섹션 `h2`/`h3`)과 선택 강조(활성 세그먼트 `.sh-segment button[aria-checked='true']`)만
  `--sh-font-weight-bold` (700)를 쓴다.
- `font.weight.semibold` (600) 토큰 자체는 소비 프로젝트 호환을 위해 지우지 않고 설명만 갱신한다.

## 근거

- 맑은 고딕은 Regular(400)와 Bold(700) 두 가지 실체 글꼴을 제공해 400 과 700 의 구분이 선명하다.
- 버튼까지 600(실제 Bold)으로 그리면 툴바·대화상자·폼에서 모든 버튼이 제목과 같은 무게를 가져 시선이 분산된다.
  버튼을 400 으로 내리면 입력·메뉴·탭·표 머리글과 같은 무게로 정돈되고, 주 버튼은 채움색(`--sh-color-accent`)으로 구분된다.
- `pacsplus` 는 색상과 크롬 밀도를 벤치마킹한 테마이며, 굴림 비트맵 깨짐까지 따라갈 이유가 없다.

## 결과

- 17개 테마 × 13개 플랫폼의 `dist/` 와 `references/sh-classic/DESIGN.md` 머리말이 재생성된다.
- 소비 프로젝트가 `sh-ds update` 로 v0.1.4 를 받으면 `content` 글꼴과 `pacsplus` 테마 글꼴이 맑은 고딕 우선이 된다.
  (`remote-assist` 등 개별 앱이 굴림을 유지하려면 프로젝트 쪽에서 명시적으로 덮어쓴다.)
