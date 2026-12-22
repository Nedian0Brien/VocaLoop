# 배포와 장애 대응

운영 배포와 재실행은 대상·영향을 밝히고 승인을 받은 뒤 진행한다. 배포 전에 서버에만 남은 변경을 확인한다. 워크플로 원본은 `.github/workflows/deploy.yml`이다.
- **서버 경로**: `ubuntu@<host>`, `/home/ubuntu/project/VocaLoop`
- **도메인**: `https://vocaloop.lawdigest.kr`
- **Node 버전**: v20 (nvm, GitHub Actions도 Node 20)
- **Python 버전**: GitHub Actions 기준 Python 3.12
- **프로세스 관리**: PM2 (`/home/ubuntu/.pm2`)
- **운영 프로세스**: `voca-loop`
- **운영 포트**: `3050` (`ecosystem.config.cjs` 기준)

- 운영 상태를 확인할 때는 코드 추측보다 실제 PM2, 헬스체크, 공개 도메인 응답을 우선한다.
- 자동 배포를 진행한 경우 `gh run list`/`gh run view` 또는 동등한 방법으로 Actions 결과를 확인하고, 공개 도메인과 `/api/health` 응답까지 확인한 뒤 완료로 보고한다.

## 배포 방법

### 정상 배포 (권장)
`main` 브랜치에 push하면 GitHub Actions가 빌드, 백엔드 테스트, 서버 배포, Discord 알림까지 처리한다.

GitHub Actions 워크플로우 (`.github/workflows/deploy.yml`) 흐름:
1. Build job: checkout -> Node 20 설정 -> Python 3.12 설정 -> `npm install`
2. Backend deps 설치: `python -m pip install -r backend/requirements.txt`
3. Frontend build: `npm run build`
4. Backend tests: `pytest backend/tests -q`
5. Deploy job: SSH 접속 -> `cd ~/project/VocaLoop`
6. 서버 checkout 강제 동기화: `git fetch origin main` -> `git reset --hard origin/main`
7. 서버 의존성/빌드: `npm install` -> `npm run build:clean` -> `python3 -m pip install --user -r backend/requirements.txt`
8. PM2 재시작: `pm2 startOrRestart ecosystem.config.cjs --only voca-loop --update-env`
9. Discord 채널에 성공/실패 알림

주의: deploy job은 서버 checkout에서 `git reset --hard origin/main`을 실행한다.
운영 서버에서 직접 수정한 파일은 커밋/푸시하지 않으면 배포 시 사라진다.


## 배포 시 주의사항

### root로 직접 빌드 절대 금지
GitHub Actions는 `ubuntu` 유저로 SSH 접속해 `npm run build:clean` (= `rm -rf dist && vite build`)을 실행한다.
root로 직접 빌드하면 `dist/` 파일 소유권이 root가 되어 ubuntu 유저가 삭제하지 못하고 배포가 실패할 수 있다.

만약 긴급하게 로컬에서 빌드/배포해야 한다면:
```bash
# 빌드 후 반드시 소유권 복구
export HOME=/home/ubuntu && export NVM_DIR=/home/ubuntu/.nvm && . /home/ubuntu/.nvm/nvm.sh && nvm use 20
npm run build
chown -R ubuntu:ubuntu /home/ubuntu/project/VocaLoop/dist/
```

### PM2 데몬 유의사항
- PM2는 `ubuntu` 유저 환경(`/home/ubuntu/.pm2`)에서 실행되어야 함
- `root` 유저로 PM2를 띄우면 GitHub Actions 배포 시 `pm2 restart voca-loop`가 ubuntu 데몬을 못 찾아 실패
- 실제 운영 프로세스 확인:
  ```bash
  export HOME=/home/ubuntu
  export PM2_HOME=/home/ubuntu/.pm2
  pm2 describe voca-loop
  ```
- PM2가 죽었을 때 재시작 방법:
  ```bash
  export HOME=/home/ubuntu && export NVM_DIR=/home/ubuntu/.nvm && . /home/ubuntu/.nvm/nvm.sh && nvm use 20
  export PM2_HOME=/home/ubuntu/.pm2
  cd /home/ubuntu/project/VocaLoop
  pm2 start ecosystem.config.cjs
  pm2 save
  ```
- node v20 환경에 pm2가 없을 경우 먼저 설치:
  ```bash
  npm install -g pm2
  ```

### 헬스체크와 공개 URL 확인
`/api/health`는 GET으로 확인한다. `curl -I`처럼 HEAD 요청을 쓰면 404가 나올 수 있다.
업로드와 긴 AI 요청을 지원하는 서버 블록에서 `client_max_body_size 100m`과 `proxy_read_timeout 300`을 확인한다.
기존 nginx 설정은 `/etc/nginx/sites-enabled/lawdigest-kr-services`의 `vocaloop.lawdigest.kr` 서버 블록에서 `http://127.0.0.1:3050`으로 프록시한다.
루트의 `nginx.conf`는 템플릿/레거시일 수 있으므로 공개 라우팅을 판단할 때는 `sudo nginx -T`와 실제 응답을 우선한다.

```bash
curl -fsS http://127.0.0.1:3050/api/health
curl -fsS https://vocaloop.lawdigest.kr/api/health
curl -I -sS https://vocaloop.lawdigest.kr/
```

PM2가 온라인이어도 잘못된 cwd/포트로 떠 있을 수 있으니, 장애 시에는 먼저 `pm2 describe voca-loop`의 `exec cwd`, `script args`, `PM2_HOME`을 확인한다.


### GitHub Actions 로그 확인
우선 `gh run list`, `gh run view --log`를 사용한다.
