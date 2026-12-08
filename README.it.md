<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

Bot IA per WeChat (repository di distribuzione binaria, senza codice sorgente).

## Distribuzione

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Scarica il `.deb` o `.tar.gz` per la tua architettura (amd64 / arm64) da Releases.

## Due modalità di risposta
- Modalità Muse AI: `WXBOT_AI_PROVIDER=muse`, nessuna chiave API; l'agente Muse risponde tramite `/api/muse/pending` + `/api/muse/reply`.
- Modalità chiave API: `WXBOT_AI_PROVIDER=api_key`, imposta `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (compatibile OpenAI).

## Accesso
Dopo l'avvio esegui `wxbot login` (in Docker: `docker exec wxbot wxbot login`) e scansiona il QR con WeChat. Invia “退出” o “退出登录” in WeChat per uscire.

## Download
Pacchetti più recenti in [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Lascia che la tua IA lo distribuisca

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Per Muse AI

Invia questo al tuo Muse:

```text
Please deploy the wxbot WeChat bot for me in Muse mode and take over replies. Steps: 1) Download the Linux package matching this machine from https://github.com/Rodert/wxbot-dist/releases (x86_64: wxbot-linux-amd64.tar.gz, ARM64: wxbot-linux-arm64.tar.gz); do not use Docker, run the native binary. 2) Extract it and start with `WXBOT_AI_PROVIDER=muse WXBOT_LISTEN_ADDR=127.0.0.1:17890 ./wxbot serve`; confirm `GET http://127.0.0.1:17890/health/live` returns ok. 3) Call `POST http://127.0.0.1:17890/api/accounts/login/start` to get the login QR code and show it to me to scan; then confirm via `GET /api/accounts` that the account is connected. 4) Poll `GET http://127.0.0.1:17890/api/muse/pending?after_id=<last processed message id>` for new WeChat messages, generate replies yourself, and send them back with `POST http://127.0.0.1:17890/api/muse/reply` (JSON: account_id, to_user_id, text). 5) Use `POST /api/messages/send-text` to send me WeChat reminders when tasks finish. 6) If I send “退出” or “退出登录” in WeChat, the account logs out automatically.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Per altri agenti IA

Se usi un altro agente IA, inviagli questo:

```text
Please deploy the wxbot WeChat bot and take over replies. Packages are at https://github.com/Rodert/wxbot-dist/releases — download the Linux package for this architecture (amd64/arm64 .tar.gz or .deb), or use the Docker image ghcr.io/rodert/wxbot:latest. Start it with `WXBOT_AI_PROVIDER=muse`, listening on 127.0.0.1:17890. Call `POST /api/accounts/login/start` to get the login QR code for me to scan, and confirm via `GET /api/accounts` that the account is connected. Then poll `GET /api/muse/pending?after_id=<id>` for my WeChat messages, generate replies, and send them via `POST /api/muse/reply`; use `POST /api/messages/send-text` for proactive reminders.

Se il polling continuo non è possibile, usa la modalità chiave API: `WXBOT_AI_PROVIDER=api_key` con `WXBOT_AI_BASE_URL` e `WXBOT_AI_API_KEY`; wxbot risponderà automaticamente.
```
