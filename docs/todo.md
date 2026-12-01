---
title: TODO
created: 2026-10-13
updated: 2026-12-01
domain: development
---

# TODO (미해결·향후 작업만, 완료분은 session-log 로)

우선순위: **P1** 다음 릴리스에서 다뤄야 함 · **P2** 가까운 로드맵 · **P3** 품질 · **P4** 아이디어.

## P1 - 다음 릴리스에서 다뤄야 함

- [ ] §7 다크 테마 아이콘 규칙: 아이콘 팔레트가 테마와 상관없이 같아서 `-dark` 윤곽·`line`·`ink` 가 #2a2c32 같은 다크 바탕에서 거의 안 보인다.
      sh-video-editor(DESIGN.md §7: 큰 면은 `-light`, 기본색은 3:1 이상만)·sh-messenger(모든 그림에 밝은 면)가 각자 규칙을 만들었다 - 계약으로 올리기
- [ ] `sh-ds` CLI 다중 테마: 지금 한 테마만 설치된다. sh-messenger 는 classic + dark 가 필요해 `dist/dark/css/tokens.css` 를 손으로 복사했다
- [ ] `sh-ds init` 이 DESIGN.md 가 없는 저장소에 레퍼런스 원본을 그대로 복사한다 - file-converter 에서 다른 테마의 강조색(#2f6fed)·웹 규칙이 들어와
      다시 썼다. 테마 값이 들어간 짧은 시작본을 만들거나 만들지 않게

## P2 - 가까운 로드맵

- [ ] WPF·Avalonia 부품 스타일 레퍼런스(`components/wpf`, `components/avalonia`) - 지금은 토큰만
- [ ] 두 색 아이콘 세트(16/32 격자 XAML DrawingImage, 지금 SH Form Designer `Styles/Icons.axaml`·`ViewerIcons.axaml` 와 SH e-Consent 에 복사본)를
      이 저장소의 공용 자산으로 옮기기 — `components/avalonia/icons` + 쇼케이스 아이콘 견본(SVG 변환). 지금 팔레트만 토큰
      웹 쪽도 각자 그렸다(2026-12-01): sh-web-editor `src/ui/icons.ts`, sh-messenger `components/Icon.tsx`,
      sh-compositor·file-converter `components/icons.tsx`(같은 파일), pdf-editor-live 툴바, sh-video-editor `shell/icon-palette.ts` - 공용 SVG 세트 후보
- [ ] pacsplus 테마의 굴림 예외: remote-assist 0.1.18 은 굴림 유지(ADR-0007). 사용자가 화면을 보고 맑은 고딕으로 바꿀지 결정
- [ ] project-seed 위저드 디자인 단계에 sh-classic 선택지 추가 (발사대 유지보수 모드에서 사용자 요청 시)
- [ ] ADR-0003 판정 중 사용자 확인이 필요한 항목 재확인: 대화상자 제목 13px, 스크롤바 12px

## P3 - 품질

- [ ] 테마 토큰의 배열 값이 베이스 배열과 칸 단위로 합쳐짐(pacsplus 글꼴에서 발견). 배열은 통째로 덮어쓰게 빌드 병합 규칙 수정 (`build/build.mjs`)
- [ ] `npx -y github:coolmarvel/sh-design-system@main init ...` 이 출력 없이 아무것도 설치하지 않고 끝남(접미사 없이는 정상). 원인 확인 또는 README 에 경고 (`bin/sh-ds.mjs`)
- [ ] 쇼케이스 도커가 WSL 에 없으면 `showcase:up` 이 실패. 정적 서버 대안을 스크립트로 (`package.json`)
- [ ] dark 테마에서 종이(`sh-paper`)도 어둡게 그려짐 - 문서 스테이지 종이는 항상 흰색이어야 하는지 결정

## P4 - 아이디어

- [ ] 쇼케이스에 "프로젝트 미리보기" - 테마를 고르면 실제 앱 골격 여러 개(편집기·목록·서명)를 나란히
- [ ] 출력 포맷 추가: Qt QSS, WinUI, Figma Variables
