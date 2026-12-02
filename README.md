# 임하윤 포트폴리오 (정적 사이트)

노션 내보내기 파일을 바탕으로 만든, 노션에 의존하지 않는 순수 HTML/CSS/JS 정적 사이트입니다.

## GitHub Pages 배포
1. GitHub에서 새 저장소를 만들고 이 폴더의 **내용 전체**를 저장소 루트에 올립니다. (`index.html`이 루트에 있어야 합니다.)
2. 저장소 **Settings → Pages → Build and deployment** 에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)` 로 선택합니다.
3. 몇 분 뒤 `https://<아이디>.github.io/<저장소명>/` 에서 확인합니다.

모든 링크는 상대 경로라서 저장소 이름 하위 경로에서도 정상 작동합니다.

## 구조
- `index.html` : 홈(프로젝트 카드, 학습 기록, 갤러리, 소개)
- `pages/*.html` : 노션 하위 페이지 15개
- `assets/img/` : webp로 변환한 원본(최대 가로 1600px)과 썸네일
- `assets/files/` : 첨부파일(micro:bit .hex)
