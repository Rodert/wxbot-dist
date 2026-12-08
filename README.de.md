<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

WeChat-KI-Bot (Binärverteilungs-Repository, ohne Quellcode).

## Bereitstellung

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Laden Sie das `.deb` oder `.tar.gz` für Ihre Architektur (amd64 / arm64) aus den Releases herunter.

## Zwei Antwortmodi
- Muse-AI-Modus: `WXBOT_AI_PROVIDER=muse`, kein API-Schlüssel nötig; der Muse-Agent antwortet über `/api/muse/pending` + `/api/muse/reply`.
- API-Schlüssel-Modus: `WXBOT_AI_PROVIDER=api_key`, `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` setzen (OpenAI-kompatibel).

## Anmeldung
Nach dem Start `wxbot login` ausführen (in Docker: `docker exec wxbot wxbot login`) und den QR-Code mit WeChat scannen. Mit „退出“ oder „退出登录“ in WeChat abmelden.

## Downloads
Neueste Pakete unter [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Lassen Sie Ihre KI die Bereitstellung übernehmen

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Für Muse AI

Senden Sie dies an Ihr Muse:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Für andere KI-Agenten

Wenn Sie einen anderen KI-Agenten nutzen, senden Sie ihm dies:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Haftungsausschluss

Dies ist ein inoffizielles, persönlich entwickeltes Werkzeug. Es ist nicht mit WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI oder anderen Drittanbieter-Plattformen oder KI-Anbietern verbunden, von ihnen unterstützt oder gebilligt. Genannte Produktnamen und Marken dienen nur der Beschreibung der Kompatibilität und gehören ihren jeweiligen Eigentümern.

Dieses Projekt wird nur zum Lernen und technischen Austausch bereitgestellt, ohne jegliche Gewährleistung, einschließlich Verfügbarkeit, Stabilität oder Kontosicherheit. Bewerten Sie die Risiken selbst und halten Sie die Nutzungsbedingungen der Plattformen sowie geltende Gesetze ein. Alle Folgen der Nutzung, des Missbrauchs oder der Nichtnutzbarkeit (einschließlich Kontoeinschränkungen, Datenverlust oder Ansprüchen Dritter) trägt allein der Nutzer; der Autor übernimmt keine Haftung.

Mit dem Herunterladen, Bereitstellen oder Nutzen dieses Projekts stimmen Sie diesem Haftungsausschluss zu.
