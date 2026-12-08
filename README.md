<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

A WeChat AI bot (binary distribution repository, no source code).

## Deployment

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Download the `.deb` or `.tar.gz` for your architecture (amd64 / arm64) from Releases.

## Two reply modes
- Muse AI mode: `WXBOT_AI_PROVIDER=muse`, no API key needed; the Muse agent replies via `/api/muse/pending` + `/api/muse/reply`.
- API key mode: `WXBOT_AI_PROVIDER=api_key`, set `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (OpenAI-compatible).

## Login
After starting, run `wxbot login` (in Docker: `docker exec wxbot wxbot login`) and scan the QR code with WeChat. Send “退出” or “退出登录” in WeChat to log out.

## Downloads
Get the latest packages from [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Let your AI deploy it for you

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> For Muse AI

Send this to your Muse:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> For other AI agents

If you use another AI agent (one that can run commands and call local HTTP APIs), send it this:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Disclaimer

This is an unofficial, personally developed tool. It is not affiliated with, endorsed by, or connected to WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI, or any other third-party platform or AI provider. Product names and marks mentioned are used only to describe compatibility and belong to their respective owners.

This project is provided for learning and technical exchange only, without warranties of any kind, including availability, stability, or account safety. Assess the risks yourself before use and comply with the relevant platforms' terms of service and applicable laws. Any consequences arising from the use, misuse, or inability to use this project (including account restrictions, data loss, or third-party claims) are solely the user's responsibility; the author accepts no liability.

By downloading, deploying, or using this project, you agree to this disclaimer.
