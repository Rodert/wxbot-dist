<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

WeChat AI 봇(바이너리 배포 저장소, 소스 코드 없음).

## 배포

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Releases에서 아키텍처에 맞는 `.deb` 또는 `.tar.gz`(amd64 / arm64)를 다운로드하세요.

## 두 가지 응답 모드
- Muse AI 모드: `WXBOT_AI_PROVIDER=muse`, API 키 불필요. Muse 에이전트가 `/api/muse/pending` + `/api/muse/reply`로 응답합니다.
- API 키 모드: `WXBOT_AI_PROVIDER=api_key`, `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` 설정(OpenAI 호환).

## 로그인
시작 후 `wxbot login`(Docker에서는 `docker exec wxbot wxbot login`)을 실행하고 WeChat으로 QR 코드를 스캔하세요. WeChat에서 “退出” 또는 “退出登录”을 보내면 로그아웃됩니다.

## 다운로드
최신 패키지는 [Releases](https://github.com/Rodert/wxbot-dist/releases)에서:

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## AI가 배포하게 하기

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Muse AI용

이 내용을 Muse에 보내세요:

```text
Please deploy the wxbot WeChat bot for me in Muse mode and take over replies. Steps: 1) Download the Linux package matching this machine from https://github.com/Rodert/wxbot-dist/releases (x86_64: wxbot-linux-amd64.tar.gz, ARM64: wxbot-linux-arm64.tar.gz); do not use Docker, run the native binary. 2) Extract it and start with `WXBOT_AI_PROVIDER=muse WXBOT_LISTEN_ADDR=127.0.0.1:17890 ./wxbot serve`; confirm `GET http://127.0.0.1:17890/health/live` returns ok. 3) Call `POST http://127.0.0.1:17890/api/accounts/login/start` to get the login QR code and show it to me to scan; then confirm via `GET /api/accounts` that the account is connected. 4) Poll `GET http://127.0.0.1:17890/api/muse/pending?after_id=<last processed message id>` for new WeChat messages, generate replies yourself, and send them back with `POST http://127.0.0.1:17890/api/muse/reply` (JSON: account_id, to_user_id, text). 5) Use `POST /api/messages/send-text` to send me WeChat reminders when tasks finish. 6) If I send “退出” or “退出登录” in WeChat, the account logs out automatically.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> 다른 AI 에이전트용

다른 AI 에이전트를 사용한다면 이것을 보내세요:

```text
Please deploy the wxbot WeChat bot and take over replies. Packages are at https://github.com/Rodert/wxbot-dist/releases — download the Linux package for this architecture (amd64/arm64 .tar.gz or .deb), or use the Docker image ghcr.io/rodert/wxbot:latest. Start it with `WXBOT_AI_PROVIDER=muse`, listening on 127.0.0.1:17890. Call `POST /api/accounts/login/start` to get the login QR code for me to scan, and confirm via `GET /api/accounts` that the account is connected. Then poll `GET /api/muse/pending?after_id=<id>` for my WeChat messages, generate replies, and send them via `POST /api/muse/reply`; use `POST /api/messages/send-text` for proactive reminders.

지속적인 폴링이 불가능하면 API 키 모드를 사용하세요: `WXBOT_AI_PROVIDER=api_key`와 `WXBOT_AI_BASE_URL`, `WXBOT_AI_API_KEY`를 설정하면 자동으로 응답합니다.
```
