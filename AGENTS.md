# VocaLoop

- `ios/project.yml`이 있으면 SwiftUI 앱이다. 진입점은 `ios/VocaLoop/App/VocaLoopApp.swift`다. `npm run ios:gen`으로 Xcode 프로젝트를 생성하고 `npm run ios:test`로 검사한다. `ios/App`과 ios:sync 스크립트가 있는 Capacitor 브랜치는 `npm run ios:sync` 후 `npm run ios:open`을 쓴다.
- 웹은 React·Vite, 서버는 FastAPI·SQLite다. `npm run dev`로 개발하고 `npm run build`, `npm test`, `pytest backend/tests -q`로 확인한다. [모듈과 설정](DEVELOPMENT.md)에 API·AI 공급자·로컬 실행법이 있다.
- DB·업로드·인증 정보는 Git에 넣지 않는다. main 푸시는 운영 배포와 서버 체크아웃 강제 동기화를 유발한다. 운영 반영 승인을 먼저 받는다. [운영 절차](OPERATIONS.md)의 PM2 사용자, GitHub Actions, 공개 URL과 GET 헬스체크를 모두 확인한다.
