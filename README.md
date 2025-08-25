# 현금/카드 퍼센트 계산기 (PWA)

간단한 퍼센트 계산 웹앱입니다. (현금 3.2%, 카드 1%, 사용자 지정 %)

## 사용 방법

- `index.html`을 브라우저로 열면 바로 사용 가능
- GitHub Pages 배포 방법
  1. GitHub에 새 저장소를 만들고 이 폴더 전체를 업로드
  2. **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main`/`master` 의 `/ (root)`로 설정
  3. 몇 분 후 발급된 URL로 접속

## 개발 메모
- PWA를 위해 `manifest.webmanifest`와 `sw.js`(Service Worker)를 포함
- 아이콘은 `icons` 폴더에 192/512px 제공 (maskable)
- 오프라인 캐시는 `sw.js`의 `ASSETS` 목록을 참고해 필요 시 수정하세요.
