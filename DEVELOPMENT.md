# 웹·서버 개발

React + Vite 프론트엔드와 FastAPI + SQLite 백엔드를 함께 쓰는 영단어/TOEFL 학습 앱.
FastAPI가 `/api/*` REST API, `/uploads/*` 정적 업로드, Vite 빌드 산출물(`dist/`)을 단일 프로세스로 서빙한다.

- **데이터 저장소**: SQLite (`vocaloop.db`, 기본 `DATABASE_URL=sqlite:///./vocaloop.db`)
- **업로드 저장소**: 로컬 디스크 (`uploads/`, 기본 `UPLOADS_ROOT=./uploads`)

AI 기본 provider는 서버의 Codex CLI이며 FastAPI `/api/ai/codex`가 `codex exec -m gpt-5.3-codex-spark`를 호출한다.
Gemini, OpenAI, Claude는 레거시/대체 provider로 남아 있으며, 이 경우에만 브라우저에서 사용자의 API 키로 provider API를 직접 호출한다.
현재 지원 provider와 모델 설정은 계정 설정 화면과 `/api/settings`에 저장된다.
Firebase Auth/Firestore/Storage와 Express `server.js`는 현재 런타임이 아니다. 오래된 문서에 남아 있어도 레거시 기록으로 취급한다.

## 기술 스택 및 주요 파일

| 항목 | 내용 |
|------|------|
| 빌드 도구 | Vite 7 |
| UI | React 19 + Tailwind CSS 4 |
| 백엔드 | FastAPI + SQLAlchemy |
| DB | SQLite (`vocaloop.db`) |
| 인증 | 자체 이메일/비밀번호 + 쿠키 세션 (네이티브는 Bearer 토큰) |
| 업로드 | FastAPI static mount + 로컬 `uploads/` |
| AI | Codex CLI 기본값 (`gpt-5.3-codex-spark`), Gemini/OpenAI/Claude 대체 provider |
| 서버 | Uvicorn (`backend.app.main:app`) behind PM2 |

### 주요 파일

AI 탭이 있는 브랜치에서는 `src/hooks/useAiAssistant.js`와 `backend/app/routes/ai_conversations.py`를 대조한다. 대화·메시지는 SQLite에 저장한다. 파일 추출은 `backend/app/file_vocabulary.py`와 `backend/app/codex_cli.py`를 거친다. 채팅 구조는 agent-chat-framework의 thread/thread-list를 따른다.

- `src/App.jsx` - 메인 앱 상태, SPA 라우팅, 로그인 후 초기 데이터 로딩
- `src/services/apiClient.js` - `/api` 호출 공통 래퍼 (`credentials: include`)
- `src/services/authApi.js` - 로그인/회원가입/로그아웃/세션 확인
- `src/services/wordApi.js` - 단어 CRUD
- `src/services/folderApi.js` - 폴더 CRUD/정렬
- `src/services/settingsApi.js` - 프로필/AI provider/model/API key 설정
- `src/services/uploadApi.js` - 프로필 이미지 업로드
- `src/services/aiModelService.js` - Codex CLI 백엔드 호출, Gemini/OpenAI/Claude 직접 호출 및 모델 목록
- `src/services/geminiService.js` - 단어 분석 프롬프트와 JSON 파싱
- `src/components/AccountSettings.jsx` - 프로필, 통계, 폴더, 데이터, 계정 설정
- `src/components/ToeflReadingTaskQuiz.jsx` - TOEFL Reading task practice
- `src/components/ToeflReadingMockTest.jsx` - TOEFL Reading mock test
- `src/services/toeflService.js` - TOEFL 문제 생성, Reading mock 라우팅/채점 보조
- `src/services/toeflReadingStats.js` - Reading practice localStorage 통계
- `backend/app/main.py` - FastAPI 앱, `/api/health`, 업로드 mount, SPA/static serving
- `backend/app/models.py` - SQLAlchemy 모델
- `backend/app/db.py` - DB engine/session/bootstrap, SQLite legacy column 보정
- `backend/app/routes/*.py` - auth/settings/ai/account/folders/uploads/words API
- `backend/tests/*.py` - 백엔드 pytest
- `ecosystem.config.cjs` - PM2 설정 (운영 포트 3050)
- `.github/workflows/deploy.yml` - CI/CD 파이프라인

### 로컬 실행

프론트엔드 개발 서버:

```bash
npm run dev
```

FastAPI 프로덕션형 실행:

```bash
npm run build
python3 -m uvicorn backend.app.main:app --host 0.0.0.0 --port 3050
```

`package.json`의 `npm start`와 운영 PM2 설정은 모두 `3050` 포트를 사용한다.
운영 기준을 확인할 때는 `ecosystem.config.cjs`와 `pm2 describe voca-loop`를 우선한다.

### 테스트/검증

```bash
npm run build
npm test
pytest backend/tests -q
```

GitHub Actions의 필수 게이트는 `npm run build`와 `pytest backend/tests -q`다.
Vitest(`npm test`)는 로컬 변경 폭이 프론트엔드 UI/서비스 테스트에 닿을 때 함께 실행한다.

`VITE_API_BASE_URL`이 비어 있으면 같은 origin의 `/api/*`를 호출한다.
`VITE_*_API_KEY`는 레거시/대체 direct API provider의 로컬 fallback 용도다.
기본 Codex CLI provider는 브라우저 API 키를 요구하지 않는다.

`AUTH_SECRET_KEY`가 없으면 `AUTH_SECRET_FILE` 또는 기본 `.auth_secret` 파일을 사용/생성한다.
실제 secret, API key, DB 파일, 업로드 파일은 커밋하지 않는다.

### AI 실행 정책

- 기본 provider는 Codex CLI이며 모델은 `gpt-5.3-codex-spark`다.
- Codex CLI는 서버의 Codex 인증/설정을 사용하므로 계정별 API 키 입력이 필요 없다.
- Gemini/OpenAI/Claude를 대체 provider로 선택할 때만 계정별 API 키를 프로필 탭에서 설정한다.
- 서버 공용 DEFAULT_GEMINI_API_KEY fallback은 사용하지 않는다.
- direct API provider에서 키가 없으면 단어 분석, AI 채점, TOEFL 문제 생성 기능은 사용할 수 없다.
- provider별 모델 목록과 키 저장은 계정 설정 화면에서 관리한다.
