<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

Bot de IA para WeChat (repositorio de distribución binaria, sin código fuente).

## Despliegue

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Descarga el `.deb` o `.tar.gz` para tu arquitectura (amd64 / arm64) desde Releases.

## Dos modos de respuesta
- Modo Muse AI: `WXBOT_AI_PROVIDER=muse`, sin clave API; el agente Muse responde mediante `/api/muse/pending` + `/api/muse/reply`.
- Modo clave API: `WXBOT_AI_PROVIDER=api_key`, define `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (compatible con OpenAI).

## Inicio de sesión
Tras arrancar, ejecuta `wxbot login` (en Docker: `docker exec wxbot wxbot login`) y escanea el código QR con WeChat. Envía «退出» o «退出登录» en WeChat para cerrar sesión.

## Descargas
Paquetes más recientes en [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Deja que tu IA lo despliegue

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Para Muse AI

Envía esto a tu Muse:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Para otros agentes de IA

Si usas otro agente de IA, envíale esto:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Aviso legal

Esta es una herramienta no oficial desarrollada a título personal. No está afiliada, respaldada ni vinculada a WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI ni a ninguna otra plataforma o proveedor de IA de terceros. Los nombres y marcas mencionados se usan solo para describir la compatibilidad y pertenecen a sus propietarios.

Este proyecto se ofrece solo con fines de aprendizaje e intercambio técnico, sin garantías de ningún tipo, incluidas disponibilidad, estabilidad o seguridad de la cuenta. Evalúa los riesgos por tu cuenta y cumple los términos de servicio de las plataformas y las leyes aplicables. Cualquier consecuencia del uso, mal uso o imposibilidad de uso (restricciones de cuenta, pérdida de datos o reclamaciones de terceros) es responsabilidad exclusiva del usuario; el autor no asume ninguna responsabilidad.

Al descargar, desplegar o usar este proyecto, aceptas este aviso.
