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
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Per altri agenti IA

Se usi un altro agente IA, inviagli questo:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Avviso legale

Questo è uno strumento non ufficiale sviluppato a titolo personale. Non è affiliato, approvato o collegato a WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI né ad altre piattaforme o fornitori di IA di terze parti. Nomi e marchi citati servono solo a descrivere la compatibilità e appartengono ai rispettivi proprietari.

Questo progetto è fornito solo per apprendimento e scambio tecnico, senza garanzie di alcun tipo, incluse disponibilità, stabilità o sicurezza dell'account. Valuta i rischi in autonomia e rispetta i termini di servizio delle piattaforme e le leggi applicabili. Qualsiasi conseguenza dell'uso, dell'abuso o dell'impossibilità d'uso (restrizioni dell'account, perdita di dati o rivendicazioni di terzi) è responsabilità esclusiva dell'utente; l'autore non assume alcuna responsabilità.

Scaricando, distribuendo o usando questo progetto, accetti questo avviso.
