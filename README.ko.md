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
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> 다른 AI 에이전트용

다른 AI 에이전트를 사용한다면 이것을 보내세요:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## 면책 조항

이 프로젝트는 개인이 개발한 비공식 도구입니다. WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI 및 기타 제3자 플랫폼이나 AI 제공업체와 제휴, 보증 또는 관련이 없습니다. 언급된 제품명과 상표는 호환성 설명만을 위한 것이며 각 소유자에게 권리가 있습니다.

이 프로젝트는 학습 및 기술 교류 목적으로만 제공되며 가용성, 안정성, 계정 안전을 포함한 어떤 보증도 없습니다. 사용 전 위험을 스스로 평가하고 플랫폼 이용약관과 관련 법규를 준수하세요. 사용, 오용 또는 사용 불가로 인한 모든 결과(계정 제한, 데이터 손실, 제3자 청구 포함)는 사용자 책임이며 작성자는 책임지지 않습니다.

이 프로젝트를 다운로드, 배포 또는 사용하면 본 면책 조항에 동의한 것으로 간주됩니다.
