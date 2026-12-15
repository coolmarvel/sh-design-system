---
title: 세션 로그
created: 2026-10-13
updated: 2026-12-15
domain: development
---

# 세션 로그 (최신이 위)

이 파일이 **"언제 무슨 일이 있었나"의 SSOT**다. 세션마다 최상단에 블록 추가.

블록 형식: `## YYYY-MM-DD - 제목` 아래에 **요청/피드백, 수정, 검증, 다음** 순서로 간결하게.

## 2026-12-15 - 맑은 고딕 기준 통일(content·pacsplus)·버튼 굵기 400 정리 (v0.1.4)

- **요청/피드백**: 배포된 쇼케이스(`https://sh-design-system.vercel.app`)의 기본 폰트와 굵기 현황을 파악한 뒤,
  굴림이 깨져 보이므로 벤치마킹 대상인 `pacsplus` 를 포함해 전체 기준을 맑은 고딕 우선으로 통일하고,
  굵게(Bold)는 제목과 강조에만 쓰며 버튼도 통일감을 위해 400(regular)으로 낮춰 재배포.
- **수정**:
  - `tokens/base/typography.json`: `font.family.content` 를 맑은 고딕 우선으로 변경(굴림 제거), `font.weight.*` 설명 갱신(`semibold` 600 은 소비 프로젝트 호환용 유지).
  - `tokens/themes/pacsplus.json`: `font.family.ui` 굴림 덮어쓰기 제거(베이스 맑은 고딕 상속).
  - `components/css/sh-classic.css`: `.sh-btn` 을 `var(--sh-font-weight-regular)` (400)로, 활성 세그먼트(`.sh-segment button[aria-checked='true']`)를 `var(--sh-font-weight-bold)` (700)로 변경.
    검증 중 발견한 선택자 우선순위 버그(`.sh-root button` 이 `.sh-btn`·`.sh-btn--primary`·`.sh-btn--danger`·`.sh-tab` 을 덮어쓰던 문제)를 `:where(...)` 로 수정.
  - `showcase/`: `showcase.css` `.swatch__name` 을 `bold` 로, `index.html` 타이포그래피 안내 문구·데모 툴바 글꼴 옵션(`맑은 고딕`/`바탕`) 갱신, `app.js` 굵기 견본 문구 정리.
  - 계약·문서: `references/sh-classic/DESIGN.md` (§3·§4.1·§4.6·머리말), `docs/adr/0005-malgun-unification-and-regular-buttons.md` 신규,
    ADR-0003·0004 대체 표시, `docs/todo.md` (`pacsplus` 굴림 예외 해소 제거), `docs/changelog.md`. `package.json` 0.1.3 -> 0.1.4.
- **검증**: `npm run format && npm run build && npm run verify` 통과(17개 테마 × 13개 플랫폼 `dist/` 재생성, `dist/` 내 Gulim 값 0건).
  Playwright 1440·390 두 크기에서 `classic`·`pacsplus` 테마 확인 - 가로 넘침 0, 콘솔/네트워크 오류 0, 모든 버튼(패널 제목 안 포함) `fontWeight: 400`,
  주 버튼 글자 `#ffffff`·위험 버튼 `#d42f37` 정상, 제목·활성 세그먼트 `700`. (WSL 에 도커 미설치로 로컬 정적 서버로 확인.)
- **배포**: `npm run deploy:site` 로 Vercel 프로덕션 배포 완료(`https://sh-design-system.vercel.app`, HTTP 200,
  `dist/classic/css/tokens.css`·`dist/pacsplus/css/tokens.css`·`components/css/sh-classic.css` 반영 확인).
- **다음**: 소비 프로젝트(sh-web-editor 등)에 필요 시 `sh-ds update` 로 v0.1.4 반영, todo P1·P2.

## 2026-12-01 (2) - v0.1.3 소비 프로젝트 일괄 적용 (코드·버전 변경 없음)

- **요청**: sh-classic 계열 소비 프로젝트 전체(sh-it-toolkit 제외)에 v0.1.3 적용 - 토큰, 회색 기본 크롬, 맑은 고딕(10px 이상·정수 px),
  데스크톱 두 색 평면 아이콘. 메신저도 Pretendard 대신 맑은 고딕. 검증 뒤 커밋·푸시·배포·인스톨러 전달까지.
- **결과**(각 저장소 session-log 에 상세):
  - sh-form-designer 0.2.9 · sh-econsent 0.2.25 (classic/avalonia): 아이콘 26색을 `ShColorIcon*` 토큰에 연결, sh-updater 게시
  - sh-web-editor 1.0.10 (classic/css): 기본 스킨 회색, 파랑은 `.shwe-skin-blue`, Vercel 운영 배포
  - sh-messenger 0.4.4 (classic+dark/css): Pretendard 제거, 아이콘 49종 재작도, PWA·sh-updater 첫 게시·옛 서버 브리지(HARD), DESIGN.md 재채택
  - sh-video-editor 0.1.12 (dark/css) · sh-compositor 1.2.3 · file-converter 1.5.4 · pdf-editor-live 2.0.3 · pdf-editor 1.8.2 (brand-compositor/css,js)
  - remote-assist 0.1.18 (pacsplus/wpf,avalonia): 굴림 유지(pacsplus 예외), 맥 dmg 는 맥에서
- **계약과 어긋난 점(이 저장소로 되돌릴 것)**: todo 에 옮김 - 다크 바탕의 아이콘 윤곽 대비, CLI 다중 테마, init 이 만드는 DESIGN.md.
- **다음**: todo P1·P2.

## 2026-12-01 - 두 색 아이콘 계약·아이콘 팔레트 토큰, 작은 글자 규칙 (v0.1.3)

- **요청/피드백**(sh-econsent 세션): SH Form Designer 화면이 한글 2024 보다 "너무 안 보이고 흐리다". 사용자 결정: 아이콘을 두 색 컬러로 전면 교체(공수 커도),
  Avalonia 12 로 올림, 글꼴 크기는 같으면 유지.
- **실측**: 한글 2024 리본 라벨 = 맑은 고딕 12px(body 와 같음), 눈금자 숫자 9~10px. 차이는 디자이너 눈금자의 돋움 8px·가는 단색 아이콘·11.3 의 힌팅.
- **수정**: `tokens/base/color.json` 에 `color.icon.*`(7색 × base/dark/light + line·line-light·ink·paper·paper-shade — 실적용 값),
  `tokens/base/size.json` 에 `icon-large` 32px. `references/sh-classic/DESIGN.md` §7 을 두 색 평면 아이콘 기본으로(격자·픽셀 맞춤·색 의미·상태·clean-room),
  §3 에 작은 표시 글자 10px 미만·돋움 금지, 한글 2024 실측, Avalonia 12(힌팅 Full). 0.1.2 → 0.1.3.
- **검증**: `npm run build && npm run verify` 통과(dist 17 테마 × 13 형식 재생성 — Avalonia ShTokens 에 `ShColorIcon*` 52개). 쇼케이스(도커 8083)를
  Playwright 로 1440·390 확인 — 토큰 146개, 아이콘 색 견본 표시, 페이지 가로 넘침 없음, 콘솔 오류 0.
- **배포**: `npm run deploy:site` — Vercel 로그인이 풀려 있어 사용자가 `vercel login`(브라우저 인증) 후 직접 실행(에이전트 실행은 권한 검사가 막음).
  https://sh-design-system.vercel.app 200, `dist/classic/css/tokens.css` 에 `--sh-color-icon-*` 26줄, DESIGN.md §7 "두 색 평면 아이콘" 반영 확인.
  Vercel 이 계정 2FA 설정을 권함(사용자에게 안내).
- **다음**: 아이콘 세트 자체를 이 저장소 공용 자산으로(todo P2). sh-econsent 의 `design-tokens/` 는 `sh-ds init` 으로 다시 받아야 `ShColorIcon*` 가 생긴다
  (지금 두 앱은 아이콘 파일 안에 같은 값의 `Icon*` 브러시를 둔다).

## 2026-10-29 - 하네스 훅 입력 결함 수정 (코드·버전 변경 없음)

- **요청**: project-seed 하네스 감사(2026-10-27, `audits/2026-10-27-harness-audit.md`) P0 를 로컬 프로젝트 전체에 반영. 사용자 지시로 커밋·푸시까지.
- **원인**: 훅이 환경변수 `CLAUDE_TOOL_INPUT` 만 읽었는데 Claude Code 는 입력을 stdin JSON 으로 준다. 늘 빈 값이라 `.env` 편집 차단·`git add -A` 차단이 실제로는 exit 0 으로 통과했다 (합성 입력으로 재현).
- **수정** (`scripts/hooks/`: env-guard.sh, git-add-guard.sh, read-tool-input.py, test-hooks.sh): 공용 `read-tool-input.py` 가 stdin 의 `tool_input` 을 읽는다. git-add-guard 는 명령을 `;`·`&&`·`|`·줄바꿈 구간으로 나눠 `git add` 인자만 검사 (heredoc 본문 오탐 방지, `.env.example .env` 같이 넣기·`cd x && git add -A` 도 차단). 차단 사유는 stderr.
- **검증**: `bash scripts/hooks/test-hooks.sh` 통과 (차단/허용 21건 + 옛 입력 방식 잔존 검사). 옛 훅에 같은 검사를 돌리면 13건 실패하는 것도 확인. 포맷 훅은 compact·pretty JSON 두 형식에서 경로 추출 확인. 제품 테스트·빌드는 훅만 바뀌어 미실행.
- **주의**: 문자열 검사라 셸 우회(변수·eval)는 못 막는다. Claude 훅은 Codex 등 다른 도구에는 적용되지 않는다.

## 2026-10-16 - 쇼케이스를 Vercel 에 공개 배포

- **요청**: 포트폴리오에 개인 프로젝트로 올리면서 쇼케이스를 Vercel 로 배포.
- **수정**: `vercel.json`(빌드 단계 없음, `showcase`·`dist`·`references`·`components` 를 `site/` 로 복사, `/` 를 `/showcase/` 로 넘김, `.md` 는 text/markdown) · `.vercelignore` · `.gitignore`(`site/`·`.vercel/`) · 스크립트 `deploy:site`.
- **검증**: https://sh-design-system.vercel.app 에서 `/` 307, `/showcase/`·`/dist/themes.json`·`/references/sh-classic/DESIGN.md`·부품 CSS 200, `/docs/`·`/package.json` 404(업로드 안 됨).
- **후속(같은 날)**: 쇼케이스를 `/showcase/` 없이 루트에서 열리게 바꿈. 빌드가 `showcase/` 내용을 `site/` 루트로 복사하고 `dist`·`references`·`components` 는 그 옆에 둔다. 쇼케이스의 `../dist` 같은 상대경로는 루트에서 `/dist` 로 풀려 코드 변경이 없다. 예전 주소 `/showcase`·`/showcase/`·`/showcase/*` 는 308 로 루트로. 브라우저에서 토큰 로드·테마 전환·4xx 0 확인. 로컬 도커(nginx)는 그대로 `/showcase/`.
- **다음**: 쇼케이스나 dist 를 바꾸면 푸시와 함께 `npm run deploy:site`.


## 2026-10-15 - UI 글꼴을 맑은 고딕 우선으로 v0.1.2

- **요청**: sh-video-editor 피드백. 12px 굵은 글자(대화상자 제목, 트랙 이름 A1·V1, 패널 머리)가 번져 보인다. 한컴 한글처럼
  클래식하면서 선명하게. 원천(이 저장소)도 바꾸기로 사용자가 확인함.
- **원인**: `font.family.ui` 의 첫 글꼴 돋움은 굵은 글꼴이 없어 Windows 가 굵게를 흉내 낸다.
- **수정**: `tokens/base/typography.json` 의 ui 를 맑은 고딕 우선으로(돋움 제거), ui-skia 는 같은 값으로 호환 유지. pacsplus 테마는
  굴림 그대로 두되 목록을 6개로 맞춰 베이스 꼬리가 섞이던 것(`sans-serif, 'Noto Sans CJK KR', ...`)을 없앰. content(굴림)·mono 그대로.
  부품 CSS 루트에 `font-synthesis: none` 은 넣지 않음(굴림 본문의 사용자 굵게가 사라짐), 대신 DESIGN.md 3절 규칙. ADR-0004 신규,
  ADR-0003 글꼴 행에 대체 표시. DESIGN.md 1·3절, README, 쇼케이스 타이포그래피 안내 문장. `npm run build` 로 17개 테마 13개 플랫폼 재생성.
- **검증**: `npm run build && npm run verify` 통과(대비 포함). 도커가 이 WSL 에 없어 같은 폴더를 `python3 -m http.server 8083` 으로 띄우고
  Playwright 1440·390 에서 타이포그래피·탭·메뉴·대화상자 전후 비교: 굵은 제목이 맑은 고딕 Bold 로, 390 가로 넘침 없음. 리눅스라 ClearType 은
  재현하지 못함. 소비 경로는 빈 폴더에서 `npx -y github:coolmarvel/sh-design-system init --platform css` 와 `update` 로
  확인: sh-ds.json 0.1.2, tokens.css 의 UI 글꼴 맑은 고딕 우선, 프로젝트 DESIGN.md 는 덮어쓰지 않음. `@main` 을 붙이면 아무것도 설치하지 않고 끝남.
- **다음**: sh-video-editor 에서 `update` 로 받아 편집기 덮어쓰기 제거. 다른 소비 앱(SH Compositor 등)도 다음 갱신 때 반영.

## 2026-10-14 - 특수기호 정리 v0.1.1

- **요청**: em-dash 같은 특수기호가 들어간 문장이 AI 티가 난다. 전부 사람 글처럼 고치자.
- **수정**: 소스 전체(문서·주석·토큰 $description·콘솔 문구)에서 em-dash, en-dash, 유니코드 화살표, 줄임표, 원문자, 박스 선,
  제목 이모지, 콘솔 체크 기호를 걷어냈다. 구분은 하이픈이나 콜론, 흐름은 `->`, 글꼴 폴백 같은 열거는 쉼표로 풀어 썼다.
  UI 글리프(메뉴 체크 ✓, 닫기 ✕, 하위 메뉴 ▸)와 가운뎃점·×는 유지. XAML 주석의 `--` 회피 문자를 `- -` 로 변경.
  writing-guide 작성 원칙 8(특수기호 금지) 추가, DESIGN.md 10절 문구 규칙 보강. `npm run build` 로 dist 전체 재생성.
- **검증**: `npm run build && npm run verify` 통과. dist 안에 em-dash·화살표·줄임표 0건, XAML 주석에 `--` 0건.
  쇼케이스는 버튼 라벨 줄임표 한 곳만 바뀌어 Playwright 재확인은 생략.
- **다음**: project-seed 템플릿도 같은 규칙으로 정리해 새 프로젝트가 같은 문체를 물려받게.

## 2026-10-13 - 킥오프 완료: sh-classic v0.1.0

- **요청**: oh-my-design 의 기업 레퍼런스처럼 "내 레퍼런스"를 만들고 싶다. 프로젝트마다 클래식 UI 가 제각각이라 omd 처럼
  정리. 기준은 sh-web-editor + sh-messenger (나머지는 이 둘을 차용). omd 빌더 내보내기(DESIGN.md · Tailwind v4 · CSS 변수 ·
  DTCG JSON)와 색·타이포·간격·부품·지침 구성 스크린샷 4장 첨부(확인 후 삭제). 공개 범위 public.
- **결정**: omd 호환 DESIGN.md + DTCG 토큰 SSOT + Style Dictionary 5.5.5 -> 13개 플랫폼, 쇼케이스 도커 8083 (ADR-0002).
  통합 판정표 (ADR-0003): accent `#2f6fed`, 기본 스킨 gray(사용자 결정, 파랑은 skin-blue), 탭 굵기 불변, 흰 상자 체크, 메뉴 hover toolbar-face 등.
- **수정**: tokens(베이스 5파일 + 테마 16), build(빌드·포맷·omd·check), DESIGN.md 16절, components/css/sh-classic.css,
  showcase(omd 빌더형, 클래식 앱 모양), bin/sh-ds.mjs, README, 문서 일체.
- **검증**: `npm run verify` 통과(prettier + dist 신선도 + DESIGN.md 동기화 + CSS 변수 참조 + 17개 테마 대비).
  대비 검사가 잡은 4건 보정(danger-subtle, brand accent, dark accent·border-strong). Playwright 1440·390 두 크기 확인,
  모바일 가로 넘침 없음. 설치 명령 임시 폴더 시험 통과.
- **추가 결정**: 기본 크롬 스킨을 회색으로 변경(사용자), 파랑은 `skin-blue` 테마. GitHub `coolmarvel/sh-design-system` 공개 저장소 생성·푸시.
  `npx -y github:coolmarvel/sh-design-system init --platform css,avalonia` 를 빈 폴더에서 실행해 설치 확인.
- **다음**: 실제 프로젝트 하나에 `sh-ds init` 적용해 어긋남 찾기.
